<!--
wiki:
  project: dsh-chatgpt-siwc
  repo: calisweetleaf/dsh-siwc-native
  lang: en
  source_commit: 883ad1c5403b1ff1b03eebc0b35a3c4d456d2b53
  updated: 2026-12-02
  translations:
    zh-CN: Troubleshooting-zh-CN.md
  publish_as: Troubleshooting.md
Translate prose and table text. Keep code, commands, paths, keys, and numbers unchanged.
-->

# Troubleshooting

**English** | [简体中文](Troubleshooting-zh-CN)

[Home](Home) · [Install](Install) · [Sign-in](Sign-in) · [Caching](Caching)

## Run this first

```bash
dsh-chatgpt-siwc doctor
dsh-chatgpt-siwc discover --json
```

`doctor` prints **token-free JSON**: the loaded build and its path, the accounts file, registrations, the lock, and the port. `discover` prints a token-free and PII-free summary (or `--json` report) covering plugin identity, plan-usage readiness, cached/live models (`--refresh`), and callback diagnostics. They are the first checks after any install, because a stale copy of the package elsewhere on Node's module path can shadow the installed one. The plugin also logs `dsh-chatgpt-siwc <version> loaded from <path>` at startup.

Then (plus DSH linkage checks):

```bash
dsh-chatgpt-siwc status                     # token-free public view of the account
dsh-chatgpt-siwc models                     # rebuild and print the account's model index
dsh plugin --profile web why dsh-chatgpt-siwc
dsh web --dump-config
```

Human output language: `--lang zh|en`, else `LC_ALL` → `LC_MESSAGES` → `LANG`.

## Error codes

| Code | Meaning | What to do |
| --- | --- | --- |
| `AUTH` | Sign-in missing, expired, or the plan token was refused. Also covers a refused forced refresh | `dsh-chatgpt-siwc login`, and approve **ChatGPT plan** access in the browser |
| `INVALID_CONFIG` | `apiBaseUrl` is not `https://api.openai.com` or an exact loopback host | Fix the config. Look-alike hosts, userinfo, trailing dots, non-default ports, and plaintext to the public origin are rejected by design |
| `QUOTA` | The account quota or balance is exhausted, or a subscription-sharing limit was hit | Review **Manage usage** in ChatGPT settings |
| `RATE_LIMIT` | Rate limited by the provider; carries `providerRetryAfterMs` when the provider sent `retry-after` | Wait for the hint, then retry |
| `SERVER` | 5xx / 408, or a gated refresh | Retryable; the host retry policy routes on it |
| `TIMEOUT` | The stream was idle past the watchdog, **or** the wait for HTTP headers expired | Check connectivity. The message names which, and the header timeout names its budget in ms |
| `TRANSPORT` | The socket died mid-body, or the connection failed before any header arrived | Retry. A pre-header failure is never retried automatically, because the POST's fate is unknown |
| `MALFORMED_RESPONSE` | The provider accepted the request and returned no stream body, or a tool call was malformed | Not retryable; retrying could duplicate plan usage |
| `CONTEXT_WINDOW_EXCEEDED` | The request exceeded the model's context window | Shorten the history, or correct `modelOverrides.contextWindow` |
| `UNSUPPORTED_CONTENT` | Image or file input the plan route cannot carry | 2.1.0 is text-only on the wire; see [Models and Overrides](Models-and-Overrides) |
| `ABORTED` | The caller aborted | Nothing to fix |
| `STORE_LOCKED` | The accounts file lock is held | See below |
| `INVALID_CATALOG` | The model catalog response was not usable | `dsh-chatgpt-siwc models` to rebuild |
| `INVALID_CREDENTIAL` / `MISSING_CREDENTIAL` | ID token / identity / client-id mismatch, or no account | Sign in again |

A pre-header `TIMEOUT` or `TRANSPORT` is **never retried automatically**. A POST that never returned headers may already have spent plan usage, and a second send could spend it twice. The one exception is a definite **401**, which proves refusal without consumption: that forces one refresh and one retry.

## Plugin CLI fails with `spawn pnpm ENOENT`

`dsh plugin --profile web ...` delegates package installation and inspection to `pnpm`. If `dsh plugin --profile web why dsh-chatgpt-siwc` or `add` fails with `spawn pnpm ENOENT`, `pnpm` is missing or broken on `PATH`:

```bash
which pnpm && pnpm --version
corepack enable pnpm   # if Corepack is installed with Node but pnpm shims are missing
```

## Orphan lock

A process killed while holding `accounts.json.lock` leaves an orphan lock that blocks writers until it is removed (the `dsh-atomic-write` policy).

The plugin **reports it safely in both languages and does not delete it**. The message tells you to stop every DSH process before removing the lock yourself. That is deliberate: deleting a lock another live process holds would corrupt the accounts file.

## Sign-in stopped mid-flow

The card names the step it stopped at — for example *exchanging the approval for access* — with a machine code. Common causes:

- The browser and DSH are on **different machines**. The callback is a loopback listener on `127.0.0.1`; they must be the same machine.
- Plan access was not approved. Sign-in alone is not authorization: the granted `chatgpt.tokens.use.direct` scope is the usage gate.
- A terminal refresh code (`invalid_grant`, `refresh_token_expired`, `refresh_token_reused`, …) means the stored credentials are no longer usable. Sign in again rather than retrying.

See [Sign-in](Sign-in).

## The picker is empty or stale

```bash
dsh-chatgpt-siwc models
```

The index is per account and revalidated after a 5-minute TTL with ETag conditioning. Signing out empties it. If the catalog cannot be reached, an offline fallback keeps the picker usable.

## The cache does not seem to hit

Read `cacheReadTokens` in the per-request usage chunk. Then read [Caching](Caching) — in particular the known limit about host-injected per-request context sitting in the cached prefix. **The live hit rate of this build has not been measured**, so do not treat a low number as a regression without byte-diffing two consecutive requests in the same turn.

## Reporting a problem

Include the `doctor` output (it is token-free), the version and load path it names, the machine code, and the step. **Never include a token, an authorization header, or your accounts file.**

---

<sub>Verified on the `release/2.1.0` working tree, 2026-12-02 (Node 24.22.1): `tests/admission-deadline.test.ts`, `tests/reliability.test.ts`, `tests/security.test.ts`, `tests/release-boundaries.test.ts`. Translations: [简体中文](Troubleshooting-zh-CN).</sub>