# Changelog

## 2026.12.0

# 🚀 Stable Release v2026.12.0

## 🔒 Security

This release fixes several security issues. Upgrading is recommended for every install. Thanks to everyone who reported them privately; credits are in each advisory.

- [GHSA-3wc3-pjc7-wg3m](https://github.com/wizarrrr/wizarr/security/advisories/GHSA-3wc3-pjc7-wg3m) (High): the passkey second factor is now enforced at admin sign-in.
- [GHSA-v33j-6g6w-3hj4](https://github.com/wizarrrr/wizarr/security/advisories/GHSA-v33j-6g6w-3hj4) (High): the legacy single-admin password no longer stays valid after a password change or account deletion, and no longer skips the passkey.
- [GHSA-6hqr-cjjg-c9v7](https://github.com/wizarrrr/wizarr/security/advisories/GHSA-6hqr-cjjg-c9v7) (High): invitations that create LDAP users can no longer change an existing directory user.
- [GHSA-gp3h-2wx6-9ccw](https://github.com/wizarrrr/wizarr/security/advisories/GHSA-gp3h-2wx6-9ccw) (Medium): the password step of invitations that combine Plex with other servers checks that the invitation is still valid and that the Plex step was completed.
- [GHSA-h8cr-rj4j-rpq6](https://github.com/wizarrrr/wizarr/security/advisories/GHSA-h8cr-rj4j-rpq6) (Medium): "Protect Wizard Access" no longer relies on the Referer header.
- [GHSA-f9hm-ffvh-rwhh](https://github.com/wizarrrr/wizarr/security/advisories/GHSA-f9hm-ffvh-rwhh) (Medium): a single-use invitation can no longer be redeemed more than once by simultaneous sign-ups.
- [GHSA-6j3h-58m7-49xc](https://github.com/wizarrrr/wizarr/security/advisories/GHSA-6j3h-58m7-49xc) (Medium): changing an admin password or deleting an admin account ends that admin's other sessions and remember-me cookies.
- [GHSA-5g2j-gfgj-8575](https://github.com/wizarrrr/wizarr/security/advisories/GHSA-5g2j-gfgj-8575) (Low): requests to admin-supplied URLs are hardened: http/https only, link-local and cloud metadata addresses refused, no redirects to another host or port, upstream response bodies not shown.
- [GHSA-gw9v-5c74-gwmr](https://github.com/wizarrrr/wizarr/security/advisories/GHSA-gw9v-5c74-gwmr) (Critical, fixed in 2026.9.0, disclosed now): media server tokens were exposed in image-proxy and cinema poster URLs. If you ran a version from 2025.10.0 up to 2026.9.0, rotate your Plex token and your Jellyfin, Emby, Komga and Audiobookshelf API keys.
- Dependencies: brotli >= 1.2.1 / brotlicffi >= 1.2.1.0 (GHSA-9v8h-qqgm-4m35), thanks to @Paskooter (#1502).

Also new: CSRF protection on every state-changing request, rate limits on by default, SameSite cookies (Secure automatically on HTTPS), and the last admin account can no longer be deleted.

## ⬆️ Upgrade notes

- [ ] Everyone signs in again once after upgrading; reload any admin tab that was open.
- [ ] Behind a reverse proxy, set `TRUST_PROXY_HEADERS=true` so rate limits count each visitor separately (the dashboard shows a notice when it looks needed). `RATELIMIT_ENABLED=false` turns rate limits off.
- [ ] LDAP admin sign-in now requires an Admin Group DN in the LDAP settings.
- [ ] Passkeys are pinned to the address of the first passkey sign-in unless `WEBAUTHN_RP_ID` and `WEBAUTHN_ORIGIN` are set.
- [ ] Server, companion and notification URLs must use http or https; link-local and cloud metadata addresses are refused.
- [ ] Sessions end after 7 days without activity and "Remember me" lasts 30 days (`PERMANENT_SESSION_LIFETIME`, `REMEMBER_COOKIE_DURATION`). Other new settings: `RATELIMIT_STORAGE_URI`, `SESSION_FILE_THRESHOLD`, `SESSION_COOKIE_SECURE` / `REMEMBER_COOKIE_SECURE` (default `auto`). See the reverse proxy page in the docs.
- [ ] Installs that only had the old single-admin login get a regular admin account automatically.

## What's Changed

### 🚀 Features
- apply content restrictions from the invitation

### 🐛 Bug Fixes
- require patched brotli and update virtualenv
- harden sign-in, invitations, LDAP and outbound requests
- make the create invite modal work on mobile
- keep a user whose expiry disable failed, don't delete it
- build the server-type picker from the client registry

### ♻️ Code Refactoring
- remove dead invitation and wizard helpers

### 🧪 Tests
- find the API key row by name, not by its hash
- use admin_client in the invite modal swap test
- restore checks that the cleanup lost, hash the admin password once
- remove duplicate and no-op tests, parametrize copies
- delete unused test files and share admin fixtures
- patch the Navidrome ping request instead of an import location

### 👷 CI/CD
- fix the chore entries and the compare link in release notes

### 🧹 Chores
- add the pr skill for PR bodies
- remove the .claude/agents folder


**Full Changelog**: https://github.com/wizarrrr/wizarr/compare/v2026.10.1...v2026.12.0

## 📋 All Commits Included (16 commits)

<details>
<summary>Click to expand commit list</summary>

```
d2fc1dce9 ci(release): fix the chore entries and the compare link in release notes
01799cf88 fix(deps): require patched brotli and update virtualenv
e0618fad8 fix(security): harden sign-in, invitations, LDAP and outbound requests
58818c440 test: find the API key row by name, not by its hash
fd9b03012 test: use admin_client in the invite modal swap test
27d527f92 test: restore checks that the cleanup lost, hash the admin password once
3d6962cc1 refactor: remove dead invitation and wizard helpers
5e521945f test: remove duplicate and no-op tests, parametrize copies
af166ce44 test: delete unused test files and share admin fixtures
68a55f3de fix: make the create invite modal work on mobile
5dc7ba406 feat(plex): apply content restrictions from the invitation
9e54bc17d fix: keep a user whose expiry disable failed, don't delete it
f0ad1c8b1 chore: add the pr skill for PR bodies
4e73c15d2 chore: remove the .claude/agents folder
80b7b8bfa test: patch the Navidrome ping request instead of an import location
dacacb3e4 fix: build the server-type picker from the client registry
```
</details>

