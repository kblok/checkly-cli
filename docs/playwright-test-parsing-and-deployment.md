# Playwright Test Parsing and Cloud Deployment

This document explains how the Checkly CLI discovers Playwright tests, parses
their dependency graphs, packages them for upload, and deploys them to the
Checkly platform — including the safety and security measures applied at each
step.

---

## Overview

The pipeline has four major stages:

```
1. Discovery  →  2. Parsing & Validation  →  3. Bundling  →  4. Upload & Deploy
```

Each stage feeds the next. A failure in any stage aborts the deploy with a
descriptive error before anything reaches the cloud.

---

## Stage 1 — Test Discovery

**Entry point:** `packages/cli/src/services/project-parser.ts:127`

When you run `npx checkly deploy`, the CLI loads your `checkly.config.ts` and
reads three types of glob patterns:

| Config key | Purpose |
|---|---|
| `checks.checkMatch` | Finds `.check.{js,ts}` construct files |
| `checks.browserChecks.testMatch` | Finds standalone browser check files |
| `checks.playwrightConfigPath` | Points to a `playwright.config.{js,ts}` |

For Playwright projects the CLI instantiates `PlaywrightConfig`
(`packages/cli/src/services/playwright-config.ts:38`), which reads your
`playwright.config` file and extracts:

- `testDir` — root directory where tests live
- `testMatch` patterns (default: `**/*.@(spec|test).?(c|m)[jt]s?(x)`)
- `projects` — browser/device configurations
- `snapshotDir` — visual regression baseline images

The `PlaywrightConfigExpander`
(`packages/cli/src/services/check-parser/playwright-config-expander.ts`)
then expands the config's `testMatch` globs against `testDir` to produce the
concrete list of test file paths.

---

## Stage 2 — AST Parsing and Dependency Resolution

**Entry point:** `packages/cli/src/services/check-parser/parser.ts:235`

### 2a. Building the import graph

For each discovered test file the `Parser` class reads the file and builds an
AST to extract every `import` and `require` statement. Two parsers are used
depending on the file extension:

- **JavaScript** (`.js`, `.mjs`): `acorn` with
  `allowImportExportEverywhere: true` and `ecmaVersion: 'latest'`
- **TypeScript** (`.ts`, `.tsx`): `@typescript-eslint/typescript-estree`,
  with JSX enabled only for `.tsx`/`.jsx` files

The visitor walks four node types:

```
ImportDeclaration        →  import foo from './foo'
ExportNamedDeclaration   →  export { bar } from './bar'
ExportAllDeclaration     →  export * from './baz'
CallExpression (require) →  require('qux')  /  module.require('qux')
```

Dynamic `require(variable)` calls — where the argument is not a string literal
— are silently skipped rather than crashing the parse.

### 2b. Resolving local dependencies

After the imports of a file are collected, `PackageFilesResolver`
(`packages/cli/src/services/check-parser/package-files/resolver.ts`)
classifies each import as one of:

| Category | Example | Action |
|---|---|---|
| `builtin` | `node:path` | Allowed if on the allowlist |
| `local` | `./helpers/login` | File added to the BFS queue |
| `external` | `@playwright/test` | Validated against supported modules list |
| `missing` | a resolved path that doesn't exist | Immediately fatal |

The parser uses **breadth-first search** to traverse the full dependency graph:
it starts from the entry point (each test file), resolves imports, enqueues
newly discovered local files, and repeats until no new files are found. All
files discovered this way are added to the bundle.

### 2c. Validation — what can fail here

Before any code leaves your machine the `Collector`
(`packages/cli/src/services/check-parser/collector.ts:46`) calls `validate()`
which throws a `DependencyParseError` if any of the following are true:

- **Missing files** — an import resolves to a path that does not exist on disk
- **Parse errors** — a file has a syntax error that the AST parser cannot handle
- **Unsupported npm modules** — a module is imported that is not on the
  supported runtime allowlist

Only if validation passes does execution continue to bundling.

### 2d. Supported Node.js built-ins allowlist

The parser maintains an explicit allowlist of permitted Node.js core modules
(`packages/cli/src/services/check-parser/parser.ts:44`):

```
node:assert   node:buffer   node:crypto   node:dns    node:fs
node:path     node:querystring            node:readline
node:stream   node:string_decoder        node:timers  node:tls
node:url      node:util     node:zlib
```

Any import of a core module not in this list is rejected. This prevents test
code from, for example, spawning child processes or opening raw sockets in the
Checkly runner environment.

### 2e. Restricted mode

`Parser` defaults to `restricted: true`
(`packages/cli/src/services/check-parser/parser.ts:165`). In this mode only
three file extensions are accepted for parsing and dependency resolution:

- `.js`
- `.mjs`
- `.ts`

Any import that resolves to a file with a different extension (e.g. a binary,
an image, a compiled `.node` addon) gets `fileOps = 0` and is silently skipped
rather than included in the bundle. Non-restricted mode additionally allows
`.json`, `.jsx`, `.tsx`, and other TypeScript-flavoured extensions, but it is
not used for Playwright checks.

---

## Stage 3 — Bundling

**Entry point:** `packages/cli/src/services/check-parser/bundler.ts`

### 3a. Workspace cache hash

`Bundler.createForWorkspace()`
(`packages/cli/src/services/check-parser/bundler.ts:255`) computes a
deterministic cache hash from the workspace's `package.json` dependency tree
via `computeWorkspaceCacheHash`. This hash is later embedded in the deployment
payload so the Checkly backend can skip re-installing dependencies when nothing
has changed.

### 3b. File registration

As each check is bundled (`project.bundle(bundler)`,
`packages/cli/src/constructs/project.ts:178`), it registers its files with the
shared `Bundler` instance. Physical files (files that exist on disk) are
preferred over virtual files (generated in memory). De-duplication is handled
by a `Map<filePath, File>`.

### 3c. Creating the archive

`bundler.finalize()` (`packages/cli/src/services/check-parser/bundler.ts:300`)
creates a temporary directory with the prefix `cli-` using `os.tmpdir()`.  The
real path is resolved (macOS `/var` symlink workaround) and a
`playwright-project.tar.gz` file is created inside it.

Files are sorted lexicographically by path before being added to the archive,
producing deterministic output regardless of filesystem ordering.

Each file entry is added with mode `0o755`.  Physical files are streamed
directly from disk; virtual files are appended as in-memory buffers.

The archiver uses **gzip level 9** compression (maximum). The CLI supports both
the standard `archiver` npm package and Checkly's custom fork that exports a
`TarArchive` class directly.

Path stripping: the workspace root is used as a `stripPrefix` so that the
archive contains relative paths, not absolute host paths. This prevents
host-specific directory structures from leaking into the cloud environment.

---

## Stage 4 — Upload and Deployment

### 4a. Uploading the code bundle

`FinalizedBundleArchive.store()`
(`packages/cli/src/services/check-parser/bundler.ts:162`) streams the
`playwright-project.tar.gz` to the Checkly storage API:

```
POST /next/checkly-storage/upload-code-bundle
Content-Type: application/octet-stream
content-length: <archive size in bytes>
```

(`packages/cli/src/rest/checkly-storage.ts:18`)

The file is streamed — not loaded into memory — using `createReadStream`. The
`content-length` header lets the server validate that the full archive was
received. On success the API returns a storage `key`; this key is embedded in
the deployment payload so the backend knows which archive to unpack when
running checks.

### 4b. Uploading visual regression snapshots

If browser checks include baseline snapshot images, they are uploaded
separately via `uploadSnapshots()` before the main deploy call. Each snapshot
is stored as an asset and referenced by key in the check's bundle.

### 4c. Synthesizing the deployment payload

`projectBundle.synthesize()`
(`packages/cli/src/constructs/project-bundle.ts`) converts every check,
group, alert channel, and dashboard into a flat array of resource descriptors:

```json
{
  "logicalId": "homepage-check",
  "type":      "CHECK",
  "physicalId": "<uuid or null>",
  "payload":   { ... }
}
```

`testOnly: true` checks are filtered out of the payload before synthesis;
they run locally but are never sent to the cloud.

### 4d. Gzip-compressing the payload

The JSON payload is gzip-compressed using `compressJSONPayload`
(`packages/cli/src/rest/util.ts`), which streams through `json-stream-stringify`
then `zlib.createGzip()` and sets `Content-Encoding: gzip`. This reduces wire
size for large projects.

### 4e. Authentication and request headers

Every API request goes through the Axios interceptor at
`packages/cli/src/rest/api.ts:71`, which injects:

| Header | Value | Purpose |
|---|---|---|
| `Authorization` | `Bearer <CHECKLY_API_KEY>` | Authenticates the caller |
| `x-checkly-account` | `<CHECKLY_ACCOUNT_ID>` | Scopes the request to one account |
| `x-checkly-source` | `CLI` | Identifies the client |
| `x-checkly-ci-name` | detected CI system name | Telemetry / audit |
| `x-checkly-operator` | detected operator mode | Audit trail |

Credentials are read from environment variables (`CHECKLY_API_KEY`,
`CHECKLY_ACCOUNT_ID`) or from the local login session; they are never written
into the archive or the payload.

Authentication is validated before the deploy starts: the CLI calls
`accounts.get(accountId)` and aborts with a clear message if the credentials
are wrong, rather than uploading anything unnecessarily.

### 4f. Sending the deploy request

```
POST /next-v2/projects/deploy?dryRun=false&scheduleOnDeploy=true
Content-Encoding: gzip
Authorization: Bearer ...
x-checkly-account: ...
```

(`packages/cli/src/rest/projects.ts:211`)

The backend reconciles the incoming resource list against the account's
existing resources and returns a diff describing which checks were created,
updated, or deleted.

The `--preview` (`-p`) flag sends `dryRun=true`, which causes the backend to
compute and return the diff without persisting anything. The full upload
pipeline still runs so that the preview accurately reflects what would be
deployed.

---

## End-to-end data flow

```
checkly.config.ts
      │
      ▼
 Project Parser  ──── reads playwright.config ──► PlaywrightConfigExpander
      │                                               │
      │                                          test file paths
      │                                               │
      ▼                                               ▼
 Parser (AST)  ◄──────────────────────────── BFS dependency walk
      │
      │  [validate: no missing files, no banned modules, no parse errors]
      │
      ▼
 Bundler.registerFiles()
      │
      ▼
 BundleArchive.create()  ──► tmp dir  ──► playwright-project.tar.gz (gzip-9)
      │
      ▼
 FinalizedBundleArchive.store()
      │  POST /next/checkly-storage/upload-code-bundle  (octet-stream)
      │
      ▼
 RemoteBundleArchive { key }
      │
      ▼
 projectBundle.synthesize()  ──► gzip JSON payload
      │
      ▼
 api.projects.deploy()
      │  POST /next-v2/projects/deploy  (Bearer token, account header)
      │
      ▼
 Cloud: unpack archive, schedule checks
```

---

## Security summary

| Concern | Mitigation |
|---|---|
| Malicious imports | Allowlist of 15 Node.js builtins; all others rejected at parse time |
| Non-JS file inclusion | Restricted mode blocks non-`.js`/`.mjs`/`.ts` file extensions |
| Missing dependency sneaking through | `Collector.validate()` throws before bundle is created |
| Host path disclosure | `stripPrefix` removes absolute paths from the archive |
| Credential leakage | API key injected via Axios interceptor only; never written to files |
| Account cross-contamination | `x-checkly-account` header scopes every request |
| Wire eavesdropping | HTTPS + `Content-Encoding: gzip` on all API calls |
| Accidental production deploy | `--preview` flag performs a dry run; user confirmation prompt before real deploy |
| testOnly leakage | `testOnly` checks are filtered from the payload before synthesis |
