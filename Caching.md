<!--
wiki:
  project: dsh-chatgpt-siwc
  repo: calisweetleaf/dsh-siwc-native
  lang: en
  source_commit: 883ad1c5403b1ff1b03eebc0b35a3c4d456d2b53
  updated: 2026-12-02
  translations:
    zh-CN: Caching-zh-CN.md
  publish_as: Caching.md
Translate prose and table text. Keep code, commands, paths, keys, and numbers unchanged.
-->

# Caching

**English** | [简体中文](Caching-zh-CN)

[Home](Home) · [Models and Overrides](Models-and-Overrides) · [Troubleshooting](Troubleshooting)

`store: false` means the full conversation history is re-sent on every request. The cache is what makes that affordable — so this plugin makes the cache **deterministic instead of lucky**.

## The four mechanisms

```text
prompt_cache_key = sessionId                     (sha256 when longer than 64 chars)
session-id header  = prompt_cache_key            (same value; the backend routes affinity on the header)
replay key         = sha256(client_id, subject, model)[:32]
instructions       = leading system messages only (later ones become in-place developer items)
```

### 1. Affinity is on the header, not the body key

Sending `prompt_cache_key` in the body and assuming the backend routes on it is the usual approach, and it does not work. The backend pins cache affinity on the **`session-id` request header**. This plugin sends the same value in both places:

```ts
...(body.prompt_cache_key !== undefined ? { 'session-id': body.prompt_cache_key } : {}),
```

One session, one cache route. Without a session id, no header is sent — nothing is invented.

### 2. The system prompt stops rewriting itself

Folding every system message into `instructions` rewrites message 0 on each turn and invalidates the whole cached prefix. Instead the adapter declares:

```ts
systemPromptUpdate: 'in-history'
```

Only **leading** system messages become `instructions`; later ones stay in place as developer items.

### 3. Encrypted reasoning is replayed, not re-reasoned

With `store: false` and no replay, the model re-reasons from scratch on every tool round trip. Instead the request asks for:

```ts
include: ['reasoning.encrypted_content']
```

and completed reasoning items are re-inserted **before their tool calls**, only when the replay key matches. The key is `sha256(client_id, subject, model).slice(0, 32)` — account plus model, never a token or email.

### 4. The prefix is observable

A prefix-cache fingerprint logger records a stable fingerprint of the cached prefix alongside the provider's reported `cached_tokens`, so a miss is observable instead of inferred (`src/prefix-fingerprint.ts`).

Cached tokens are reported per request in the usage chunk (`cacheReadTokens`), and kept in a local per-account spend meter that is never sent anywhere.

## Evidence

Measured results only. Anything not measured is labelled as such.

| Metric | Value | Setup |
| --- | --- | --- |
| Prompt-cache affinity, independent bench | Body `prompt_cache_key` alone: **0.00 cached in 6/6 runs**. With `session_id` header: **0.91–0.98 in 6/6 runs**, two models. The body key made no measurable difference once the header was present | [Kogen Bench round `chatgpt-session-cache-1`](https://bench.kogen.dev/rounds/chatgpt-session-cache-1/), synthetic 8-turn conversation on the ChatGPT-subscription Responses route (`api.openai.com/v1/responses`) — the same route this plugin uses |
| Prompt-cache hit rate, **this plugin live** | **Not yet measured** | No live turn has run on the 2.1.0 tree. The live probe is operator-gated |
| Cache with `include` + `prompt_cache_key` accepted by a plan token | **Unverified** | If the first live turn answers 400, drop `include` first |
| Code contract | 591 / 591 tests across 33 files, including round-trip through the host's own `AssistantStreamAccumulator` and `BlockAssembler`, plus 40 golden fixtures pinning the wire bytes | `npm ci && npm test` on `release/2.1.0`, Node 24.22.1, 2026-12-02 |

The Kogen bench is **not** a measurement of this build. It is independent evidence for the header mechanism this plugin implements.

## Known limits

- Full tool schemas are re-sent on every request, and the host loop injects per-request context (time-context, runtime-context, skill catalog). If any of that sits in the cached prefix, the hit rate drops no matter what the adapter does. The decisive test is byte-diffing two consecutive requests in the same turn — **not yet run live**.
- Reasoning items are sent without `id`.
- The live cache probe has not been run; measuring `cached_tokens` over one real session is the next operator-gated step.

## Related

- The wire builder that enforces all of this by omission: `packages/siwc-core/src/core/wire/request.ts`.
- The header is built in `packages/siwc-core/src/core/engine/client.ts` (`buildRequestInit`).
- Tests: `tests/prompt-cache.test.ts`, `tests/prefix-fingerprint.test.ts`, `tests/golden-capture.test.ts`.

---

<sub>Verified on the `release/2.1.0` working tree, 2026-12-02 (Node 24.22.1). Translations: [简体中文](Caching-zh-CN).</sub>