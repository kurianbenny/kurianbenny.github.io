---
title: "Patch Laravel Livewire Immediately: Unauthenticated PHP RCE in WithPagination (GHSA-cj62-77f8-5j8p)"
description: "Laravel Livewire 4.4.14 patches a critical unauthenticated remote code execution flaw (GHSA-cj62-77f8-5j8p) affecting versions 4.3.2 through 4.4.13. Learn how crafted pagination requests expose APP_KEY and databases, and how to upgrade and rotate secrets."
date: 2026-12-30
category: "Web Development"
draft: false
image: "/images/blog/patch-laravel-livewire-unauthenticated-rce-ghsa-cj62-77f8-5j8p.webp"
imageAlt: "Tactile 3D editorial illustration of a midnight-navy Laravel web application card stack and slate-blue pagination tabs guarded by a glowing amber verification gate blocking malformed dark-slate request tokens on warm cream."
---

If you run **Laravel Livewire 4** in production, check your `composer.lock` immediately. The **Livewire** maintainers have released version **`4.4.14`** to patch a critical unauthenticated remote code execution (RCE) vulnerability tracked as **`GHSA-cj62-77f8-5j8p`** (no CVE identifier assigned at disclosure).

Affecting **`livewire/livewire` versions `4.3.2` through `4.4.13`**, the flaw requires no special configuration—and **no workaround exists other than upgrading**.

---

## How the Vulnerability Works (`GHSA-cj62-77f8-5j8p`)

Classified under **`CWE-470`** (*Use of Externally-Controlled Input to Select Classes or Code / Unsafe Reflection*), the bug breaks Livewire's server-side trust boundary during component updates:

```text
[ Unauthenticated visitor hits any component using WithPagination ]
         │
         ▼
[ Server signs attacker-crafted data as trusted type metadata ]
         │
         ▼
[ Next Livewire component update trusts signed type information ]
         │
         ├──► Instantiates arbitrary PHP classes shipped with Laravel
         ├──► Exposes APP_KEY and application configuration
         ├──► Reads database records
         └──► Executes arbitrary PHP code on the server
```

According to the official Livewire advisory (credited to security researchers **`@lukmanazri`** and **`@vicevirus`**):
- Any application running in production mode is vulnerable if an unauthenticated user can reach **at least one Livewire component that uses the `WithPagination` trait**—including public search tables, blog listings, or components behind an open registration flow.
- Because the server itself signs the crafted state before validating its type during a subsequent component update, attackers bypass standard Livewire checksum protections.

---

## Affected Versions & Remediation Steps

| Package | Vulnerable Versions | Patched Release | Workarounds |
| :--- | :--- | :--- | :--- |
| **`livewire/livewire`** | `>= 4.3.2, < 4.4.14` | **`4.4.14`** (or newer) | **None** — upgrade required |

### 1. Check Your Installed Version and Upgrade
Inspect the exact version locked in your project and pull **`4.4.14`** or later:

```bash
composer show livewire/livewire
composer update livewire/livewire --with-all-dependencies
```

Verify that `composer.lock` resolves `livewire/livewire` to **`4.4.14`+** before building and deploying your production release or container image.

### 2. Rotate `APP_KEY` and Secrets if Exposure Is Possible
While the advisory notes no confirmed in-the-wild exploitation at disclosure, Livewire explicitly advises teams that suspect they may have been targeted before upgrading to **rotate `APP_KEY`** and any credentials stored in `.env` or application config:

```bash
php artisan key:generate
```

*(Remember that rotating `APP_KEY` invalidates active user sessions and encrypted cookies/values—plan a clean session reset alongside database and API key rotation if logs show suspicious component update payloads.)*

### 3. Audit Publicly Exposed `WithPagination` Endpoints
Review access logs for unusual `POST /livewire/update` requests targeting paginated components (such as public catalog filters or user directories), checking for unexpected outbound connections or modified PHP files in `storage/` or `public/`.

---

## Primary Sources & References

- **GitHub Security Advisory**: [Livewire `GHSA-cj62-77f8-5j8p`](https://github.com/livewire/livewire/security/advisories/GHSA-cj62-77f8-5j8p)
- **The Hacker News**: [Laravel Livewire Patches Critical Flaw That Could Let Unauthenticated Attackers Execute PHP Code](https://thehackernews.com/2026/12/laravel-livewire-patches-critical-flaw.html)
- **Livewire Documentation & CWE**: [Livewire 4.x Pagination Docs](https://livewire.laravel.com/docs/4.x/pagination) & [MITRE CWE-470](https://cwe.mitre.org/data/definitions/470.html)

---

## Keeping Laravel Applications Patched in Production

Full-stack reactive frameworks like Livewire shrink the distance between browser requests and PHP object instantiation, which makes rapid `composer.lock` hygiene critical. Pinning dependency audits into CI and automating patch rollouts ensures critical advisories do not linger on public endpoints.

If you need help upgrading Laravel or Livewire applications, auditing PHP server configurations, or automating deployment pipelines, explore my [Web Application Services](/services/web-applications/) and [Backend Development Services](/services/backend-development/), or [contact me directly](/contact/).
