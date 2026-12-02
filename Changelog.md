<!--
wiki:
  project: dsh-chatgpt-siwc
  repo: calisweetleaf/dsh-siwc-native
  lang: en
  source_commit: 883ad1c5403b1ff1b03eebc0b35a3c4d456d2b53
  updated: 2026-12-02
  translations:
    zh-CN: Changelog-zh-CN.md
  publish_as: Changelog.md
Translate prose and table text. Keep code, commands, paths, keys, and numbers unchanged.
-->

# Changelog

**English** | [简体中文](Changelog-zh-CN)

[Home](Home) · [Install](Install) · [Caching](Caching)

The full entry with file-level pointers is [`CHANGELOG.md`](https://github.com/calisweetleaf/dsh-siwc-native/blob/main/CHANGELOG.md) in the repo. This page is the reader's summary.

## 2.1.0 — 2026-12-02

The first published release built from the `0.2.1-rc.5` engine line. The `2.0.x` releases on npm shipped the rc.5 *source* under a 2.0 label; the engine work below had never been published. 2.1.0 ports that finished tree onto `main`, extracts the host-free engine into a bundled `siwc-core` package, and adds the one reliability behaviour from 2.0.0 that 2.0.2 had reverted.

### Reliability

- Prompt-cache affinity sent on the `session-id` **header**, not just the body key.
- The system prompt stops rewriting itself mid-conversation (`systemPromptUpdate: 'in-history'`).
- Encrypted reasoning replayed instead of re-reasoned, keyed to account + model.
- Provider context-overflow failures map to the canonical `CONTEXT_WINDOW_EXCEEDED`.
- An unsupported configured default effort is omitted; an explicit per-request effort stays strict.
- Stream idle watchdog with a `300000` ms fallback, honoring `streamIdleTimeoutMs`.
- Retry policy and retryable-code classification; a gated refresh surfaces `SERVER` with a `providerRetryAfterMs` hint.
- Prefix-cache fingerprint logger, so a cache miss is observable.
- **Pre-header admission deadline** (ported from 2.0.0, reverted by 2.0.2): the wait for HTTP headers is bounded; a pre-header failure is `TIMEOUT` or `TRANSPORT` and is never retried. A 2xx with no body is `MALFORMED_RESPONSE`; an abort arriving as a socket rejection finishes `ABORTED`.

### Auth hardening

- Callback state and argv hardening on the loopback sign-in path.
- The ID token is re-verified on refresh.
- Terminal refresh codes end the retry loop and require re-authentication.
- `earliestRefreshAt` gating prevents a refresh storm.
- A rotating refresh token is exchanged exactly once across processes; a failed exchange leaves the stored set intact.
- Token origin allow-list (`https://api.openai.com` or exact loopback only).
- Plan usage is a grant: the `chatgpt.tokens.use.direct` scope is the usage gate.
- Vault platform injection keeps credential storage on the host's own mechanism.

### Model catalog

- Live `GET /v1/models` discovery per account, cached locally with an offline fallback. No static list, no invented efforts.
- Catalog TTL (5 minutes), ETag revalidation, and freshness handling.
- Raw catalog rows retained for capacity and visibility decisions.
- Per-model `modelOverrides` for context window and advertised efforts.
- Quota, empty-response, and medium classification into the host taxonomy.

### UX

- Thinking smoother for reasoning display.
- Local per-account spend meter (never sent anywhere).
- Settings card and account panel render failures in the current locale with retry, and cancel a pending sign-in before unmounting.
- Bilingual CLI, `doctor`, and `discover` output (`--lang zh|en`, else locale environment).
- Attachment projection is host policy; refusals stay explicit.

### Discovery & plugin readiness

- Package discovery metadata in `package.json` (`icon: "./visual/icon.svg"`, `exports["./discover"]`, `dsh.manifestVersion: 1`, `dsh.bundle.listedByDefault: true`, `dsh.bundle.patch`, `dsh.client`) and bilingual descriptions in `locale/{en,zh}.json`.
- Host-free `src/discover.ts` (`discoverSiwc`, `createSiwcDiscoveryTool`, `SIWC_DISCOVERY_TOOL_NAME`) registering the token-free & PII-free `siwc_discover` DSH tool optionally via `ctx.inject(['tools'], ...)` in `src/index.ts` (keeping `inject = ['llm']` unchanged).
- CLI `dsh-chatgpt-siwc discover [--refresh] [--json] [--store <path>] [--lang zh|en]` (`src/bin.ts`, `src/locales/cli.ts`), plus stale `src/index.ts` comment reconciliation (`siwc-dsh-core`, `300000 ms (300 seconds)`).

### Live probe

- An operator-gated wire probe capturing response headers and unknown SSE events, raw and redacted.
- **Excluded from the published tarball** and enforced by test. **No live run has been performed.**

### Core extraction (`siwc-core`)

- The engine is now `packages/siwc-core`, with **zero host imports and zero `node:*` imports**, enforced by an import-boundary test.
- The host wires real platform mechanisms in **by reference**, not by reimplementation.
- 40 golden fixtures pin the wire bytes and stream chunks; all byte-identical across the extraction.
- Semantic request IR, Responses wire builder, stable stream-event model, SSE translator, engine client, account session, error/i18n closure, and contract types all moved into the core. Host copies deleted, not shimmed.
- A portable pure-TS SHA-256, byte-identical to `node:crypto`, injectable via `setHasher`.
- Inline image carriage exists in the core (`SiwcInlineImage` → `input_image`), with the refusal guard narrowed rather than removed. **The host mapper does not hydrate it yet, so 2.1.0 stays text-only on the wire.**

### Packaging and release

- Version **2.1.0** (npm `latest` is 2.0.2, so a lower version could not publish as `latest`).
- `bundleDependencies: ["siwc-core"]` ships `node_modules/siwc-core` inside the tarball; the core is not on npm.
- The core is now `private: true`, so only the plugin is publishable. The product stays `dsh-chatgpt-siwc`: one Cordis row (`id`/`name` `dsh-chatgpt-siwc`, provider `siwc-dsh-core`) and one `bin`.
- `homepage` / `repository` / `bugs` now point at `calisweetleaf/dsh-siwc-native`. Package name and `bin` unchanged.
- Release boundary enforced by test: no laboratory path, edit journal, archive, or patch directory in the shipped tree.
- `engines` unchanged.

### Verified

Local run on `release/2.1.0`, Node 24.22.1, 2026-12-02:

| Gate | Result |
| --- | --- |
| `npm ci` | exit 0 |
| `npm run typecheck` | exit 0 (core + server + client) |
| `npm test` | 604 / 604 pass, 34 files |
| Discovery & schema checks (R4) | `npm run build` exit 0; `discover --json` / `--lang zh` exit 0; DSH schema checks pass; `tests/discovery.test.ts` (10), `tests/package-metadata.test.ts` (6), `tests/plugin.test.ts` (12), `tests/i18n.test.ts` (123) pass |
| `npm pack` | 165 files (68 under `node_modules/siwc-core`, no probe); `335.3 kB` packed, `1.3 MB` unpacked |
| Installed-tarball import | plugin entry (`apply` a function; root exports 48 runtime symbols), `./discover`, browser bundle, and six `siwc-core` subpaths all import; isolated `DSH_HOME` qualification passes |
| `npm publish --dry-run` | exit 0 |

### Known limits and open items

- Image and file input is still text-only on the wire.
- The live cache probe has not been run; this build's prompt-cache hit rate is unmeasured.
- Live Ultra inference has not been tested.
- The package name still carries the ChatGPT mark (`dsh-chatgpt-siwc`); renaming is a separate operator-gated decision.
- `store: false` re-sends the full history every request.

## 2.0.2 — 2026-11-11

Cache-affinity and reasoning fixes on the 2.0.x label. Reverted the 2.0.0 adapter additions: bilingual `providerMessage()`, the `stream()` / `streamRequest()` split, the pre-header admission deadline, and the `SIWC_RESPONSE_HEADER_TIMEOUT` / `SIWC_RESPONSE_TRANSPORT` / `SIWC_RESPONSE_NO_BODY` codes with their six locale keys.

## 2.0.1 — 2026-11-10

Published to npm. Does not contain the rc.5 engine line.

## 2.0.0 — 2026-11-10

Published to npm. Added the pre-header admission deadline and bilingual provider messages (both reverted in 2.0.2; the deadline is ported forward in 2.1.0).

## v0.2.1-rc.3 — 2026-11-09

Details-panel packaging repair (`meta.detail` as a file path). The native picker showed Ultra for GPT-6.1 Terra; live Ultra inference was not tested.

## v1.0.0 — 2026-11-08

Official public release.

---

<sub>Verified on the `release/2.1.0` working tree, 2026-12-02 (Node 24.22.1). Translations: [简体中文](Changelog-zh-CN).</sub>