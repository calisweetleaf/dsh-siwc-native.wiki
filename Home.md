<!--
wiki:
  project: dsh-chatgpt-siwc
  repo: calisweetleaf/dsh-siwc-native
  lang: en
  source_commit: 883ad1c5403b1ff1b03eebc0b35a3c4d456d2b53
  updated: 2026-12-02
  translations:
    zh-CN: Home-zh-CN.md
  publish_as: Home.md
  release_note: 2.1.0 facts verified on the release/2.1.0 working tree (typecheck exit 0, 604/604 tests across 34 files, npm pack 165 files / 335.3 kB with node_modules/siwc-core bundled, and isolated DSH_HOME qualification). Live cache hit rate still unmeasured.
Translate prose and table text. Keep code, commands, paths, keys, and numbers unchanged.
-->

# dsh-chatgpt-siwc

**English** | [简体中文](Home-zh-CN)

A [DeepSeek Harness](https://github.com/deepseek-ai) (DSH) plugin that serves model calls from **your own ChatGPT Plus/Pro plan** through the official **Sign in with ChatGPT (SIWC)** flow: dynamic OAuth registration, then the public Responses API with the issued OAuth access token.

Not an API key. Not a Codex login. Not a shared-token service. Your subscription, your account, your machine.

| | |
| --- | --- |
| Status | 2.1.0 prepared for release (2026-12-02), branch `release/2.1.0` |
| npm | [`dsh-chatgpt-siwc`](https://www.npmjs.com/package/dsh-chatgpt-siwc) — latest published is 2.0.2; 2.1.0 is the prepared successor |
| Runtime | TypeScript, Node `^22.19.0 \|\| >=24.0.0`, DSH host `>=0.2.2-rc.1 <0.3.0` |
| License | MIT |
| Repo | [calisweetleaf/dsh-siwc-native](https://github.com/calisweetleaf/dsh-siwc-native) |

## Pages

| Page | Answers |
| --- | --- |
| [Install](Install) | How do I get it into DSH, and how do I know the right build loaded? |
| [Sign-in](Sign-in) | How does the OAuth flow work, what authorizes spending, and how do I sign out? |
| [Models and Overrides](Models-and-Overrides) | Where does the model list come from, and how do I change efforts or context windows? |
| [Caching](Caching) | Why does this plugin send a `session-id` header, and what makes the cache deterministic? |
| [Troubleshooting](Troubleshooting) | Something failed — what does the code mean and what do I run first? |
| [Changelog](Changelog) | What changed in 2.1.0? |

The full engineering reference — components, API surface, evidence table, roadmap, glossary — lives in the repo at [`docs/WIKI.md`](https://github.com/calisweetleaf/dsh-siwc-native/blob/main/docs/WIKI.md).

## What it does differently

The plan route is treated as a contract enforced in code, not a vibe:

- **Live model discovery & DSH `siwc_discover` tool.** `GET /v1/models` per account, cached locally with an offline fallback. Reasoning efforts come from the catalog entry and are never invented. `dsh-chatgpt-siwc discover` and the optional `siwc_discover` tool (`ctx.inject(['tools'], ...)`) expose token-free readiness and models, backed by `dsh` manifest metadata (`icon`, `dsh.manifestVersion: 1`, `dsh.bundle.listedByDefault: true`, `locale/*.json`).
- **Deterministic prompt caching.** A `session-id` header carrying the same value as `prompt_cache_key`, a system prompt that stops rewriting itself mid-conversation, and encrypted reasoning replayed instead of re-reasoned. See [Caching](Caching).
- **Sign-in is not authorization.** The granted `chatgpt.tokens.use.direct` scope is the usage gate. A successful login alone enables nothing.
- **A host-free engine.** The portable half lives in `packages/siwc-core` with zero host imports and zero `node:*` imports, enforced by an import-boundary test. It ships inside the plugin tarball via `bundleDependencies`.

## How a call flows

```text
DSH loop -> adapter.stream() -> serializeRequest() -> POST /v1/responses (store:false, stream:true)
  -> SSE stream -> translator -> harness chunks (text / reasoning / tool calls / usage)
  -> next turn replays history + encrypted reasoning, same session-id header
```

The wire builder enforces the plan contract **by omission**: the request carries only what the plan route allows, and anything the route forbids is never sent — not sanitised, not defaulted, just absent. `store: false` and `stream: true` on every request; never `max_output_tokens`, `temperature`, `top_p`, `prompt_cache_retention`, `truncation`, `metadata`, or `user`.

## Boundaries

These are not negotiable, and they are enforced in code and tests:

- SIWC public Responses API only. Never `~/.codex/auth.json`, Codex backend endpoints, or Codex app credentials.
- No account pooling and no shared-token services. One account's client id only ever travels with that account's tokens.
- The bearer token only ever travels to `https://api.openai.com` or an exact loopback host. Look-alike hosts, userinfo tricks, trailing dots, non-default ports, and plaintext to the public origin are rejected with `INVALID_CONFIG`.
- Tokens and secrets never appear in logs, CLI output, tests, docs, or public artifacts. `dsh-chatgpt-siwc doctor` and `dsh-chatgpt-siwc discover` (plus `siwc_discover`) are token-free and PII-free by construction.
- Your sign-in stays on this computer: an owner-only file in the Harness home.

## Not affiliated

Not affiliated with or endorsed by OpenAI or DeepSeek. "ChatGPT" is a mark of OpenAI; the package name carries it descriptively and is unchanged in 2.1.0.

## License

MIT. See [LICENSE](https://github.com/calisweetleaf/dsh-siwc-native/blob/main/LICENSE).

---

<sub>Facts checked against `main` at `883ad1c5403b1ff1b03eebc0b35a3c4d456d2b53` and the `release/2.1.0` working tree on 2026-12-02 (Node 24.22.1). Translations: [简体中文](Home-zh-CN).</sub>