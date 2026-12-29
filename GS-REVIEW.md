# Security review: Vaultwarden 1.38.0 + PR #7749 (Gehrmann Solutions build)

Status: 2026-12-29. **This is an AI-assisted review (two independent Claude agents), not a professional audit.**
Findings were checked against the code at the cited lines. No end-to-end test against an identity provider has
been run yet.

## What is reviewed

| Part | Source | Trust |
|---|---|---|
| Base | upstream tag `1.38.0` (d9c15a57) | upstream release, unchanged |
| Patch | net diff of [PR #7749](https://github.com/dani-garcia/vaultwarden/pull/7749), head bb5cf2c5 (6 files, +163/-6), commit 0fd72383 | open PR, AI-assisted by its author, no maintainer review |
| Hardening | commit "GS hardening of PR #7749 after review" (4 files) | this fork |
| Build | `.github/workflows/gs-image.yml` | this fork |

The patch adds three settings:

| Setting | Meaning |
|---|---|
| `SSO_2FA_SKIP` | `false` (default), `auto`, `true` |
| `SSO_2FA_ACR` | exact `acr` value |
| `SSO_2FA_AMR` | list of exact `amr` values |

In `auto` mode, an SSO login whose verified ID token carries a matching `acr`, or any listed `amr` value, does not
ask for Vaultwarden's own two-step login.

## Verified fine

- **Claim source.**
  - `amr` and `acr` are read only from the ID token (`src/sso.rs`), after signature, issuer, audience, expiry and
    nonce checks (`src/sso_client.rs`). They are never read from userinfo or the access token.
  - The values belong to the current code exchange. A stored copy is reused only when the same authorization is
    retried after a 2FA prompt, with PKCE checked again. The row is deleted on redeem and expires after 10 minutes.
- **Matching.**
  - Matching is exact and case-sensitive, with no substrings. The list is trimmed and empty entries are dropped.
  - The default mode is `false`. Unknown modes are rejected at startup and when settings are saved in the admin
    panel. An IdP that sends no `amr`/`acr` gets no skip.
  - There are no panics on IdP input.
- **Other login paths are unchanged.** The skip lives at one call site, in the SSO login. Password, passkey, API key
  and refresh logins, remember tokens, recovery codes and emergency access behave as in 1.38.0.
- **Storage.** No database migration: the claims live inside an existing JSON text column. Rows written before the
  upgrade carry no claims, so they cause no skip. Going back to the official image needs no data change.
- **CI on this branch:** upstream test suite on both toolchains and all DB feature sets, `clippy -D warnings` and
  `fmt`, all green.

## Findings

| ID | Severity | Finding | Status in this fork |
|---|---|---|---|
| H1 | High (deployment) | The meaning of `amr` depends on the IdP's flows. Some flows emit `mfa` or a passkey value without two real factors (see below). Vaultwarden accepts any listed value as is. | IdP conditions below |
| M2 | Medium | The skip also applied to the **first** SSO login that links an existing account by email (`SSO_SIGNUPS_MATCH_EMAIL`). Someone with an IdP account carrying the victim's verified email could take over the server session of an unlinked account. | **Fixed:** skip only when the SSO identity is already linked |
| M3 | Medium (deployment) | IdP admins can bypass Vaultwarden 2FA through impersonation: authentik keeps the admin's own login methods in the token. Anyone who can edit scope mappings can inject `amr`/`acr`. | IdP conditions below |
| L4 | Low | With the skip, the organization "require two-step login" check (`enforce_2fa_policy`) did not run for accounts without Vaultwarden 2FA. | **Fixed:** skip only for accounts that have Vaultwarden 2FA |
| L5 | Low | Clearing `SSO_2FA_AMR` in the admin panel fell back to the env value or the built-in list `mfa,otp,fido2,webauthn,hwk`. | **Mitigated:** the default is now empty. Set values only via env |
| L6 | Low | A skipped 2FA left no log entry. | **Fixed:** info log with user, `amr` and `acr` |
| L7 | Low | The built-in list held values that are single-factor at many IdPs, and `pwd` was accepted. | **Mitigated:** default list emptied; `pwd` is rejected |

**H1 details (verified in authentik 2026.11.1 source):**
- authentik adds `mfa` when MFA devices were part of the login event. An MFA-only flow or a passwordless validation
  stage still produces it.
- A passkey login through the identification stage yields `user`. User verification is enforced only if the stage is
  set to `required`; the default is `preferred`, which lets a security key pass with a touch and no PIN.
- With `not_configured_action=skip`, a user without MFA devices logs in with the password alone. With `configure`, a
  person who only knows the password of an account without devices can enroll their own device.

**Info:**
- authentik always sends `acr = goauthentik.io/providers/oauth2/default`. Setting `SSO_2FA_ACR` to that value would
  skip 2FA for everyone, so leave it empty.
- Never use `SSO_2FA_SKIP=true`: it skips 2FA even for password-only IdP logins.
- `amr` describes the IdP session's original login, not this authorization.
  `SSO_AUTHORIZE_EXTRA_PARAMS=max_age=<seconds>` limits how old that login may be.
- `.env.template` in the PR points to a `docs/SSO-2FA.md` that does not exist.

## Deployment conditions (authentik)

**Vaultwarden, set via env only** (check that `config.json` does not override them):

```
SSO_2FA_SKIP=auto
SSO_2FA_AMR=mfa,user
SSO_2FA_ACR=
```

**authentik, for every flow that can authenticate users of this Vaultwarden:**
- Passkey stages, including the identification stage's `webauthn_stage`, use `webauthn_user_verification=required`.
- No MFA-only flows, and no passwordless flow without user verification.
- Every user who uses SSO with Vaultwarden has an MFA device enrolled before access. Alternatively, the MFA stage
  denies users without devices.
- Impersonation is off.
- No scope mapping on the Vaultwarden provider emits `amr` or `acr`, or dumps user attributes.
- `email_verified=true` only for addresses users cannot change themselves; no open enrollment, no social sources.

## Residual risks (with no code bugs)

- **The IdP is the only gate for SSO logins.** Its admins, database, signing key and flow configuration decide who
  gets a Vaultwarden session. Upstream's threat model puts attacks through a compromised SSO provider out of scope.
- **A skipped login still returns the encrypted user key, the KDF settings and the salt.** That is the material for
  an offline attack on the master password. Vaultwarden's own 2FA used to stand in front of it.
- **Some actions need no decryption and become possible after the IdP login alone:**
  - deleting items;
  - organization admin actions for owners and admins;
  - sending device-approval requests to the user's other devices.
- **With trusted-device encryption, the IdP session lifetime becomes the effective re-login interval** on trusted
  devices.
- **Organization owners on a shared server lose the guarantee** that their members see a Vaultwarden 2FA prompt at
  SSO login.

## Build and supply chain

- **Actions:** pinned by commit SHA (the same versions as upstream `release.yml`). `GITHUB_TOKEN` gets
  `packages: write` for the one job only, and checkout does not keep credentials.
- **Image:** provenance (`mode=max`) and an SBOM are attached. The image is public at
  `ghcr.io/gehrmannsolutions/vaultwarden`.
- **Base images:** `web-vault` and `xx` are pinned by digest. `rust:1.100.1-slim-trixie` and `debian:trixie-slim` are
  pinned by tag only, as upstream does.
- **AGPL-3.0:** this public repository is the corresponding source of the modified build.
- **Maintenance:** rebase on every upstream release, security releases first. Go back to the official image as soon as
  upstream ships an equivalent feature.
