# Gehrmann Solutions fork of Vaultwarden

This fork exists to run one upstream change that is not merged yet:
[dani-garcia/vaultwarden#7749](https://github.com/dani-garcia/vaultwarden/pull/7749) ("SSO config to skip 2FA on
login based on ACR and AMR", author kowalski7cc).

- **Branch `gs/v1.38.0-sso-2fa-amr`** = tag `1.38.0` plus the net diff of PR #7749 (6 files, +163/-6), applied
  unchanged, plus one hardening commit from the review: skip only for already linked SSO identities of accounts with
  Vaultwarden 2FA, log every skip, empty default for `SSO_2FA_AMR`, `pwd` rejected.
- **Image:** `ghcr.io/gehrmannsolutions/vaultwarden:1.38.0-gs.2` (Debian, linux/amd64), built by
  `.github/workflows/gs-image.yml` with provenance and SBOM. (`1.38.0-gs.1` = the PR without the hardening.)
- **Licence:** AGPL-3.0, like upstream. This repository is the corresponding source for the modified build.
- **Upstream first:** as soon as upstream ships an equivalent feature, this fork goes back to the official image.
- **Review:** findings, deployment conditions and residual risks are in [`GS-REVIEW.md`](GS-REVIEW.md).

The `main` branch mirrors upstream; nothing is changed there.
