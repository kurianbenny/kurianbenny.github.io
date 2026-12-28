---
title: "Patch Adminer 6.3.4 Immediately: Critical Pre-Auth RCE (GHSA-ppcf-545x-q33p) and Official Docker Image Tag Lag"
description: "Adminer 6.3.4 fixes a CVSS 9.8 pre-authentication RCE via pdo_pgsql NUL-byte injection and OpenSSL library loading (GHSA-ppcf-545x-q33p), while the official Docker image's latest tag still pointed to 6.3.2 at disclosure. Here is how to verify and lock down deployments."
date: 2026-12-28
category: "Backend & APIs"
draft: false
image: "/images/blog/patch-adminer-pre-auth-rce-and-docker-image-lag.webp"
imageAlt: "Tactile 3D editorial illustration of a midnight-navy database management console connected to slate-blue PostgreSQL and MySQL cylinders inside a container block, shielded at the login gate by an amber firewall barrier blocking malformed dark-slate tokens on warm cream."
---

On December 25, 2026, **Adminer** released version **6.3.4** to patch a critical **CVSS 9.8** pre-authentication remote code execution (RCE) vulnerability tracked as **`GHSA-ppcf-545x-q33p`** (**`PKSA-spqx-vywz-bqz9`** on Packagist). The flaw allows an unauthenticated visitor hitting Adminer's login page to execute arbitrary code on the web server—even if your database uses strong passwords, and **even if your team only uses Adminer for MySQL**.

There is an added operational catch for container users: at the time the advisory went live, the official Docker Hub `adminer:latest` tag still pointed to **`6.3.2`**, a vulnerable build with over 100 million total pulls. Simply running `docker compose pull` without checking the underlying version left containers exposed.

---

## How the Pre-Auth RCE Works (`GHSA-ppcf-545x-q33p`)

Adminer connects to the user-supplied database server **before** verifying login credentials—passwords are checked by the database server only during that connection attempt. By targeting the PostgreSQL PDO driver (`pdo_pgsql`), an attacker can abuse connection-string truncation:

1. **NUL-Byte Truncation in `db` Parameter**: Adminer `6.3.1` added a NUL-byte check to the plain `pgsql` driver, but missed the **PDO (`pdo_pgsql`)** code path—and a request parameter lets any visitor select PDO whenever both drivers exist. Sending a NUL byte (`%00`) in the database name truncates PHP's connection string before its closing quote.
2. **Username Interpreted as Libpq / OpenSSL Options**: With the quote lost, text entered in the username field is parsed as PostgreSQL connection parameters—including an option instructing **OpenSSL 3.x** (with engine support) to load a shared library from the server's temporary directory, uploaded in the same HTTP request.
3. **Why MySQL Teams Are Still at Risk**: Exposure depends on whether **`pdo_pgsql` is installed in the PHP runtime**, not which database you actually manage. Both official `6.x` Docker images install `pdo_pgsql` by default, and the advisory confirmed working exploitation on `6.3.3`, `6.3.2`, `5.4.2`, and `5.0.6` images as well as Debian 13 under Apache `mod_php` and Nginx + PHP-FPM.

> [!CAUTION]
> **Code runs as the web server (`adminer`) account, which owns the web directory in the official Docker image.** An attacker who exploits the flaw can modify Adminer's own PHP files to harvest plaintext database credentials entered by administrators later.

Adminer **6.3.4** also resolves **`GHSA-g58q-jvwr-x3pg`**, a separate vulnerability where importing a crafted database dump could execute attacker-controlled SQL from a table row as the administrator on MySQL and MariaDB.

---

## Affected Versions & Remediation Checklist

Every Adminer release **through `6.3.3`** (including the `5.x` line, which had no fixed `5.x` release at disclosure time) is affected when `pdo_pgsql`, outbound network access to an attacker-controlled host, an executable temp directory, and OpenSSL 3.x engine support are present.

### 1. Upgrade to Adminer 6.3.4+ and Remove Stale Copies
- Replace single-file PHP deployments (`adminer.php` or renamed copies like `db-admin.php`) with **Adminer `6.3.4` or later** from [adminer.org](https://www.adminer.org/).
- Search your web roots for forgotten older Adminer files left under custom names.
- Note that Adminer's built-in `login-ip` plugin **does not stop** this attack.

### 2. Verify Running Docker Containers Directly
Do not assume `adminer:latest` is patched without checking the version inside the container:

```bash
# Inspect the running Adminer version inside your container
docker exec -it <adminer-container> php -r 'echo file_exists("adminer.php") ? shell_exec("grep -m1 \"VERSION\" adminer.php") : "check webroot\n";'
```

Wait for the official Docker manifest to roll out `6.3.4`, build a custom Dockerfile pulling `adminer-6.3.4.php` directly, or take the container offline until rebuilt.

### 3. Restrict Access at the Network / Proxy Layer
Adminer should **never** sit directly on the public internet:
- Place it behind a **VPN**, **SSH tunnel**, **Zero Trust Access** gate (e.g., Cloudflare Access), or **Nginx HTTP Basic Auth** (`auth_basic`) so unauthenticated internet scanners cannot reach the PHP login handler at all.
- While upgrading, block requests whose query string contains `%00` at your WAF or reverse proxy as defense-in-depth.

### 4. Hunt Web Logs and Rotate Credentials
Search web access logs for requests where the `db` parameter contains `%00` alongside `sslkey` in the username field. If Adminer was publicly reachable, compare deployed files against known-good checksums and rotate database credentials used through that instance.

---

## Primary Sources & References

- **Adminer Security Advisory**: [GHSA-ppcf-545x-q33p (Pre-Auth RCE via pdo_pgsql)](https://github.com/vrana/adminer/security/advisories/GHSA-ppcf-545x-q33p)
- **The Hacker News**: [Adminer Fixes Critical Pre-Auth RCE Flaw, But Official Docker Image Still Ships Vulnerable Version](https://thehackernews.com/2026/12/adminer-fixes-critical-pre-auth-rce.html)
- **Packagist Advisories**: [vrana/adminer Security Advisories](https://packagist.org/packages/vrana/adminer/advisories)
- **Official Site & Docker Tags**: [Adminer](https://www.adminer.org/) & [Docker Hub `adminer` Tags](https://hub.docker.com/_/adminer/tags)

---

## Locking Down Database Admin Tools in Production

Browser-based database consoles like Adminer and phpMyAdmin pack enormous privilege behind a single PHP endpoint. Keeping them off the public internet—accessible only over an SSH tunnel or authenticated private network—eliminates pre-authentication attack surfaces before they can be exploited.

If you need help auditing PHP or Docker web stacks, securing PostgreSQL/MySQL infrastructure, or automating clean container builds, explore my [Backend Development Services](/services/backend-development/) and [DevOps Services](/services/devops/), or [contact me directly](/contact/).
