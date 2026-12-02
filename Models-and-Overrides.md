<!--
wiki:
  project: dsh-chatgpt-siwc
  repo: calisweetleaf/dsh-siwc-native
  lang: en
  source_commit: 883ad1c5403b1ff1b03eebc0b35a3c4d456d2b53
  updated: 2026-12-02
  translations:
    zh-CN: Models-and-Overrides-zh-CN.md
  publish_as: Models-and-Overrides.md
Translate prose and table text. Keep code, commands, paths, keys, and numbers unchanged.
-->

# Models and Overrides

**English** | [简体中文](Models-and-Overrides-zh-CN)

[Home](Home) · [Install](Install) · [Caching](Caching) · [Troubleshooting](Troubleshooting)

## No static model list

There is no hardcoded model array and no hardcoded tier rule. The index comes from the account:

```text
GET /v1/models   (per account, with the plan access token)
```

- The first picker load fetches the account's catalog; later loads read the local index.
- Raw catalog rows are retained, so capacity and visibility decisions use what the provider actually said.
- An offline fallback keeps the picker usable when the catalog cannot be reached.
- Models the catalog marks as not available in the API are filtered out.

Rebuild and inspect it without credentials:

```bash
dsh-chatgpt-siwc models          # prints model IDs, names, advertised effort IDs
dsh-chatgpt-siwc discover --json # token-free readiness + cached models (add --refresh for live /v1/models)
```

## DSH discovery tool (`siwc_discover`)

When DSH mounts its optional `tools` service (`ctx.inject(['tools'], ...)` in `src/index.ts`, keeping `inject = ['llm']` unchanged), the plugin registers `siwc_discover` from host-free `src/discover.ts` (also exported as `discoverSiwc` / `createSiwcDiscoveryTool` from `dsh-chatgpt-siwc` and `dsh-chatgpt-siwc/discover`):

- **Arguments:** `action` (`"all" | "status" | "models"`, default `"all"`), `refresh` (`boolean`, default `false` — cache-only unless `true`), `lang` (`"en" | "zh"`, default `"en"`).
- **Concurrency & safety:** `isConcurrencySafe` returns `refresh !== true`; output (`plugin`, `auth`, `models`, `capabilities`, `diagnostics`, `summary`) is strictly token-free and email/PII-free.

## Freshness

The local index is revalidated, not trusted forever:

| Mechanism | Value | Where |
| --- | --- | --- |
| Catalog TTL | `CATALOG_TTL_MS = 5 * 60 * 1000` (5 minutes) | `packages/siwc-core/src/constants.ts` |
| ETag revalidation | Conditional request when the index is stale | `src/oauth.ts` |
| Explicit refresh | `refreshModelCatalog()` | `src/adapter.ts` |

Signing out or clearing tokens empties the index — a catalog belongs to an account, not to the machine.

## Reasoning efforts

Efforts come from the model's catalog entry (`supported_reasoning_levels`), never invented. Where advertised, the picker can show `minimal`, `low`, `medium`, `high`, `xhigh`, `max`, `ultra`.

- The selected effort is preserved **exactly**. An unsupported model/effort pair fails upstream; it is never silently downgraded.
- A configured **default** effort the model does not support is omitted, so the model uses its own default. An explicit **per-request** effort stays strict.
- `reasoning.summary: 'auto'` is requested unless the effort is `none`.

Set a default in config:

```yaml
reasoningEffort: high
```

## Per-model overrides

`modelOverrides` lets you correct what the catalog advertises for a specific model, without touching the discovery path:

```yaml
modelOverrides:
  some-model-slug:
    contextWindow: 200000
    efforts: [low, medium, high]
```

| Key | Type | Effect |
| --- | --- | --- |
| `contextWindow` | number | Overrides the context window used for overflow classification |
| `efforts` | string[] | Overrides the advertised effort list for that model |

Defined in `src/index.ts`; covered by `tests/plugin.test.ts`.

## Configuration reference

| Key | Default | Effect |
| --- | --- | --- |
| `provider` | `siwc-dsh-core` | The provider route id the plugin registers; renaming it re-registers the route atomically |
| `agentNameHint` | `DSH SIWC` | The name shown to ChatGPT during dynamic registration |
| `apiBaseUrl` | `https://api.openai.com` | Only `https://api.openai.com` or an exact loopback host is accepted |
| `reasoningEffort` | unset | Sent as the Responses `reasoning.effort` when set |
| `modelOverrides` | unset | Per-model context window and effort overrides |
| `storePath` | Harness home `chatgpt-siwc/accounts.json` | Accounts file override |
| `streamIdleTimeoutMs` | `300000` | Byte-idle watchdog for the Responses stream, and the same budget for the wait for HTTP headers |

Config fields are volatile: a committed change applies without a restart.

Language for human CLI output is **not** a config key: `--lang zh|en`, else `LC_ALL` → `LC_MESSAGES` → `LANG` (`zh_*` selects Chinese).

## Input modalities in 2.1.0

The wire is **text-only**. Image and file blocks are projected to text by the host mapper, and anything the route cannot carry is refused locally with `UNSUPPORTED_CONTENT` rather than silently dropped.

The portable core can already render resolved inline image bytes (`SiwcInlineImage`) to an `input_image` content part in its exact position among text and tool outputs. The host mapper does not yet hydrate those bytes, so nothing binary is sent in 2.1.0. Hosted tools are unsupported on the plan route.

---

<sub>Verified on the `release/2.1.0` working tree, 2026-12-02 (Node 24.22.1): `tests/oauth.test.ts`, `tests/plugin.test.ts`, `tests/reliability.test.ts`, `tests/unsupported-content.test.ts`, `tests/core-image-carriage.test.ts`. Translations: [简体中文](Models-and-Overrides-zh-CN).</sub>