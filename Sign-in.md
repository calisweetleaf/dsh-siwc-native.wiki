<!--
wiki:
  project: dsh-chatgpt-siwc
  repo: calisweetleaf/dsh-siwc-native
  lang: en
  source_commit: 883ad1c5403b1ff1b03eebc0b35a3c4d456d2b53
  updated: 2026-12-02
  translations:
    zh-CN: Sign-in-zh-CN.md
  publish_as: Sign-in.md
Translate prose and table text. Keep code, commands, paths, keys, and numbers unchanged.
-->

# Sign-in

**English** | [简体中文](Sign-in-zh-CN)

[Home](Home) · [Install](Install) · [Troubleshooting](Troubleshooting)

## The flow

Sign in from the plugin's card (**Sign in with ChatGPT**) or from a terminal:

```bash
dsh-chatgpt-siwc login [--no-browser] [--new]
```

| Flag | Effect |
| --- | --- |
| `--no-browser` | Print the authorization URL instead of opening it |
| `--new` | Force a fresh dynamic client registration instead of reusing this host's |

The steps, in order:

1. **Discovery** against the pinned issuer (`auth.openai.com`), with documented fallback endpoints.
2. **Dynamic client registration** — the app name shown to ChatGPT is `agentNameHint` (default `DSH SIWC`).
3. **PKCE authorization** in the browser, returning to a loopback callback on `127.0.0.1`.
4. **Token exchange**, then **JWKS verification of the ID token**.
5. The account is persisted to an owner-only file in the Harness home.

Approve both the app **and ChatGPT plan access** in the browser. Returning to the card, it shows *Connected* and the model picker lists ChatGPT models.

## Sign-in is not authorization

A successful login is an identity, not a permission to spend. The usage gate is the granted scope:

```text
chatgpt.tokens.use.direct
```

Without it, model calls are refused even though the account is signed in. Plan usage is a grant you can review or revoke any time in ChatGPT settings (**Manage usage**), which also carries the per-application usage limit.

Requests count toward your ChatGPT plan limits.

## Where the tokens live

- An owner-only accounts file in the Harness home (`chatgpt-siwc/accounts.json` by default; override with `storePath`).
- Writes go through a cross-process lock (`accounts.json.lock`).
- The bearer token only ever travels to `https://api.openai.com` or an exact loopback host. `src/api-origin.ts` rejects look-alike suffixes, userinfo tricks, trailing dots, non-default ports, plaintext to the public origin, and the Codex backend — all with `INVALID_CONFIG`.
- No token, email, or secret is printed by any command or discovery surface. `doctor`, `status`, and `discover` (plus the `siwc_discover` DSH tool) are token-free and PII-free by construction.

## Refresh

Refresh is coordinated, not naive:

- A rotating refresh token is exchanged **exactly once** across in-process callers, separate store instances, and separate OS processes. A failed exchange leaves the stored set intact.
- The ID token is **re-verified on refresh**, not only at first sign-in.
- `earliestRefreshAt` gating prevents a refresh storm against a gated endpoint; a gated refresh surfaces as retryable `SERVER` with a `providerRetryAfterMs` hint.
- Terminal refresh codes end the loop and require re-authentication rather than another exchange: `invalid_grant`, `invalid_token`, `invalid_refresh_token`, `token_expired`, `refresh_token_expired`, `refresh_token_invalidated`, `refresh_token_reused`.
- A **401 on a model call** means the plan token was refused server-side even though it was locally fresh. The adapter forces one refresh and retries the request once before surfacing `AUTH`. A 401 is a definite refusal, so this retry cannot duplicate usage.

A failed fetch that never returned headers is different: its fate is unknown, so it is **never retried**. See [Caching](Caching) and [Troubleshooting](Troubleshooting).

## Sign out

```bash
dsh-chatgpt-siwc logout [--purge]
```

Revokes at the discovery revocation endpoint, then clears local tokens. `--purge` also removes the account record. An unconfirmed revocation is reported after retries, and the local sign-out still completes.

## Hard boundaries

- SIWC public flow only. Never `~/.codex/auth.json`, Codex backend endpoints, or Codex app credentials.
- No pooling, no shared-token services. One account's client id only ever travels with that account's tokens.
- A real OAuth login or revocation is never run as an automated test. The test suite uses isolated stores and injected fetch/callback seams, plus loopback listeners.

## If sign-in stops

The card names the step it stopped at (for example *exchanging the approval for access*) together with a machine code. Run:

```bash
dsh-chatgpt-siwc doctor
dsh-chatgpt-siwc discover --json
dsh-chatgpt-siwc status
```

Then see [Troubleshooting](Troubleshooting).

---

<sub>Verified on the `release/2.1.0` working tree, 2026-12-02 (Node 24.22.1): `tests/oauth.test.ts` (47), `tests/security.test.ts` (57), `tests/jwt.test.ts` (12), `tests/login-recovery.test.ts` (4). Translations: [简体中文](Sign-in-zh-CN).</sub>