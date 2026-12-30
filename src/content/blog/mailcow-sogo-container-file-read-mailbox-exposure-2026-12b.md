---
title: "Update mailcow to 2026-12b Now: Actively Exploited SOGo Bug Can Expose Every Mailbox"
description: "mailcow 2026-12b patches an actively exploited unauthenticated file-read flaw in SOGo that leaks internal Dovecot master credentials. Learn how to upgrade, rotate DOVECOT_MASTER_PASS, or apply Nginx workarounds."
date: 2026-12-30
category: "Hosting & DevOps"
draft: false
image: "/images/blog/mailcow-sogo-container-file-read-mailbox-exposure-2026-12b.webp"
imageAlt: "Tactile 3D editorial illustration of a midnight-navy self-hosted mail server cabinet and slate-blue webmail container linked to mailbox drawers, shielded by a glowing amber reverse-proxy lock blocking malformed path traversal shards on warm cream."
---

If you self-host email with **mailcow** (`mailcow-dockerized`), install release **`2026-12b`** immediately. The project issued an urgent security warning after receiving reports of active attacks exploiting an unauthenticated file-read vulnerability in **SOGo**, the webmail and groupware container enabled by default.

Even if you already updated to `2026-12` (December 16) or `2026-12a` (December 17), **neither build contains the fix**—and checking the SOGo version string alone will mislead you.

---

## Why One Webmail Flaw Exposes Every Mailbox

In a default mailcow stack, SOGo authenticates against **Dovecot** (which stores user mailboxes) using an internal Dovecot master credential. By exploiting a path/URL-handling bug in SOGo's underlying **SOPE** framework, an unauthenticated attacker can read files inside the `sogo-mailcow` container, extract that master credential, and potentially open **any mailbox on the server**.

Both vulnerable and patched builds report **SOGo `5.12.14`**, so you must check the **Docker image tags** rather than the app version:

| Service | Vulnerable Through `2026-12a` | Patched in `2026-12b` |
| :--- | :--- | :--- |
| **`sogo-mailcow`** | `ghcr.io/mailcow/sogo:5.12.14-1` | **`ghcr.io/mailcow/sogo:5.12.14-2`** |
| **`dovecot-mailcow`** | `ghcr.io/mailcow/dovecot:2.3.21.1-6` | **`ghcr.io/mailcow/dovecot:2.3.21.1-7`** |

*(Note: Upstream SOGo maintainer Alinto had not shipped a new release beyond `5.12.14` at the time of mailcow's alert, even though the SOPE patches appeared on GitHub on December 9—leaving non-mailcow SOGo deployments without an official upstream release.)*

---

## Immediate Remediation & Mitigation Steps

### 1. Upgrade to `mailcow 2026-12b`
From your `mailcow-dockerized` directory, run the standard updater:

```bash
cd /opt/mailcow-dockerized
./update.sh
```

In `2026-12b`, mailcow applies the two SOPE path/URL-decoding fixes and locks down Dovecot so the **auto-generated internal master credential is accepted only from `localhost` and the SOGo container**. Auto-generated credentials also reset automatically on Dovecot restart.

### 2. Rotate Manual `DOVECOT_MASTER_PASS` Values
Check `mailcow.conf`. If you explicitly configured `DOVECOT_MASTER_PASS` by hand, **it retains wider network reach and does not auto-rotate**. Change it immediately after updating and recreate the stack:

```bash
docker compose up -d
```

### 3. Temporary Workarounds if You Cannot Update Right Away
If maintenance constraints block an immediate update, mailcow documents two temporary mitigations:
- **Disable SOGo completely**: Set `SKIP_SOGO=y` in `mailcow.conf` and run `docker compose up -d` (note: disables webmail, CalDAV, CardDAV, and ActiveSync).
- **Apply Nginx Reverse-Proxy Path Rules**: Create `data/conf/nginx/site.sogo-workaround.custom` with the official rules from the release notes and run `docker compose restart`:

```nginx
if ($request_uri ~* "^[^?]*(\x5c|%5c|%255c|%00)") { return 403; }
if ($request_uri ~* "^[^?]*(/|%2f|%252f)(\.|%2e|%252e){2}(/|%2f|%252f|;|\?|$)") { return 403; }
if ($request_uri ~* "^/*[^/?]*(%2f|%252f)") { return 403; }
```

---

## Primary Sources & References

- **mailcow Release Notes**: [`mailcow-dockerized` Release `2026-12b`](https://github.com/mailcow/mailcow-dockerized/releases/tag/2026-12b) & [PR #7866](https://github.com/mailcow/mailcow-dockerized/pull/7866)
- **mailcow Documentation**: [Updating mailcow](https://docs.mailcow.email/maintenance/update/) & [Dovecot Static Master Passwords](https://docs.mailcow.email/manual-guides/Dovecot/u_e-dovecot-static_master/)
- **The Hacker News**: [mailcow Warns of Attacks Targeting SOGo Flaw That Can Expose Every Mailbox on a Server](https://thehackernews.com/2026/12/mailcow-warns-of-attacks-targeting-sogo.html)

---

## Keeping Self-Hosted Mail Infrastructure Hardened

Self-hosted mail servers concentrate high-value credentials behind public webmail endpoints. Pinning container image digests, restricting master-user authentication scopes, and keeping reverse-proxy rules tight reduce the blast radius when upstream webmail frameworks lag behind public commits.

If you need help managing mailcow, hardening Dockerized Linux servers, or automating container updates, explore my [DevOps & Infrastructure Services](/services/devops/) or [contact me directly](/contact/).
