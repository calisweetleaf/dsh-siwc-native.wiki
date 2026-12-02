<!--
wiki:
  project: dsh-chatgpt-siwc
  repo: calisweetleaf/dsh-siwc-native
  lang: en
  source_commit: 883ad1c5403b1ff1b03eebc0b35a3c4d456d2b53
  updated: 2026-12-02
  translations:
    zh-CN: Install-zh-CN.md
  publish_as: Install.md
Translate prose and table text. Keep code, commands, paths, keys, and numbers unchanged.
-->

# Install

**English** | [简体中文](Install-zh-CN)

[Home](Home) · [Sign-in](Sign-in) · [Troubleshooting](Troubleshooting)

## Prerequisites

- Node `^22.19.0 || >=24.0.0`
- DeepSeek Harness `>=0.2.2-rc.1 <0.3.0`
- The machine must reach `auth.openai.com` (discovery, token, JWKS) and `api.openai.com` (models, Responses) over HTTPS.
- The browser used for sign-in must run on the **same machine** as DSH — the OAuth callback is a loopback listener on `127.0.0.1`.

## From the web client

Plugins → install by package name, Git URL, tarball, or local path → restart when DSH asks → open the plugin's card → **Sign in with ChatGPT**.

## From a terminal

The profile must precede pnpm arguments:

```bash
dsh plugin --profile web add dsh-chatgpt-siwc              # npm (2.0.2 until 2.1.0 is published)
dsh plugin --profile web add ./dsh-chatgpt-siwc-2.1.0.tgz  # a packed tarball (bundles siwc-core)
dsh plugin --profile web why dsh-chatgpt-siwc              # inspect linkage & resolved version
dsh web --dump-config                                      # confirm siwc-dsh-core route config
```

Install the packed tarball or the npm package, **not a source directory**: the published `lib/` needs no build step on the host. `dsh plugin` invokes `pnpm` under the hood, so ensure `pnpm` is on `PATH` (for example via `corepack enable pnpm` if `spawn pnpm ENOENT` occurs).

### Why the tarball carries `node_modules/siwc-core`

`siwc-core` is a private workspace package holding the host-free engine. It is **not published to npm**. `package.json` therefore declares:

```json
"dependencies": { "siwc-core": "0.0.0" },
"bundleDependencies": ["siwc-core"]
```

`bundleDependencies` ships the dependency's installed tree inside the tarball, so `siwc-core/*` resolves from within the installed plugin without a registry entry. Without it, every install would fail at import time. This is enforced by `tests/package-metadata.test.ts`.

The bundled core is private to the plugin: a consumer's own root cannot `import 'siwc-core'`, and that is expected.

## Check that it worked

```bash
dsh-chatgpt-siwc doctor          # token-free JSON: loaded build + path, accounts file, registrations, lock, port
dsh-chatgpt-siwc discover --json # token-free & PII-free report: plugin, readiness, models, capabilities
npm pack --dry-run               # expected: includes node_modules/siwc-core, lib/discover.js, locale/*.json, visual/icon.svg
```

A stale copy of this package elsewhere on Node's module path — for example an old symlink in an ancestor `node_modules` — can shadow the installed one. The plugin logs `dsh-chatgpt-siwc <version> loaded from <path>` at startup, and `doctor` / `discover` print the same. **Check it after every install.**

## Development install

```bash
git clone https://github.com/calisweetleaf/dsh-siwc-native.git
cd dsh-siwc-native
npm ci
npm run typecheck
npm test
```

The repository is an npm workspace with two packages: the plugin root (`dsh-chatgpt-siwc`) and `packages/siwc-core`. `npm run build` builds the core first, then the server, then the browser bundle.

The gates CI runs on every pull request and every `main` push (Node 22 and 24):

```bash
npm ci
npm run typecheck
npm test
npm pack --dry-run
```

## What is not in the tarball

- The live wire probe (`src/probe.ts`, `lib/probe.*`) — excluded by `files` negations and enforced by test.
- Any edit journal, archive, patch directory, or private laboratory path — enforced by `tests/release-artifact.test.ts`.

## Next

[Sign-in](Sign-in) → then pick a model and chat. If anything looks wrong, start with [Troubleshooting](Troubleshooting).

---

<sub>Verified on the `release/2.1.0` working tree, 2026-12-02 (Node 24.22.1). Translations: [简体中文](Install-zh-CN).</sub>