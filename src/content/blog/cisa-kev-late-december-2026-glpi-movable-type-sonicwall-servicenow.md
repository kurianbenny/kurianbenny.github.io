---
title: "CISA KEV Late-December 2026 Alerts: GLPI, Movable Type, SonicWall SMA1000, ServiceNow AI, and Nu.Validator"
description: "Between December 22 and December 29, 2026, CISA added actively exploited flaws in GLPI (CVE-2026-52728, CVE-2020-15175), Movable Type (CVE-2026-139968), SonicWall SMA1000 (CVE-2026-152654), ServiceNow AI Platform (CVE-2026-138442), and Nu.Validator (CVE-2026-161211)."
date: 2026-12-30
category: "Hosting & DevOps"
draft: false
image: "/images/blog/cisa-kev-late-december-2026-glpi-movable-type-sonicwall-servicenow.webp"
imageAlt: "Tactile 3D editorial illustration of midnight-navy IT ticketing, CMS publishing, and VPN gateway nodes connected by slate-blue conduits, guarded by a glowing amber CISA verification badge and forensic shield on warm cream."
---

Following its mid-month batch of web and edge alerts, the U.S. Cybersecurity and Infrastructure Security Agency (**CISA**) added **11 more actively exploited vulnerabilities** to its **Known Exploited Vulnerabilities (KEV) Catalog** between **December 22 and December 29, 2026**.

Nearly all of these entries carry **BOD 26-04 Forensic Triage requirements** and tight year-end remediation deadlines (**December 31, 2026** and **January 1, 2027**)—including widely deployed IT asset/helpdesk tools (**GLPI**), CMS platforms (**Movable Type**), enterprise remote-access gateways (**SonicWall SMA1000**), and **Nu.Validator** (the W3C HTML checker flaw behind last week's W3C breach).

---

## Late-December 2026 CISA KEV Additions

| CVE Identifier | Vendor / Product | Vulnerability & Impact | CISA KEV Added / Due | Forensic Triage |
| :--- | :--- | :--- | :--- | :--- |
| **`CVE-2026-52728`** | **pluginsGLPI GenericObject** | **PHP Code Injection (`CWE-94`)**: Injects PHP into generated locale files; chained with an auth weakness for unauth RCE (`GHSA-6r3j-74pf-v7q5`). | Dec 29 / **Jan 1, 2027** | Yes |
| **`CVE-2020-15175`** | **Teclib GLPI** | **Exposed Files (`CWE-552`)**: `pluginimage.send.php` deletes `.htaccess` protecting `files/`, exposing logs and admin session credentials (`GHSA-rm52-jx9h-rwcp`). | Dec 29 / **Jan 1, 2027** | Yes |
| **`CVE-2026-161211`** | **Validator Nu.Validator** | **Arbitrary Command Execution (`CWE-94`)**: Crafted schema against the HTML checker web service yields RCE (`GHSA-h42g-x9f9-rgvr`). | Dec 29 / **Jan 1, 2027** | Yes |
| **`CVE-2026-152654`** | **SonicWall SMA1000** | **REST API Auth Bypass (`CWE-288`, CVSS 9.8)**: Unauth attacker reads config, alters security settings, and can take over the OS if SSH is reachable (`SNWLID-2026-0024`). | Dec 28 / **Dec 31, 2026** | Yes |
| **`CVE-2026-139968`** | **Six Apart Movable Type** | **Perl Code Injection (`CWE-94`, CVSS 9.3)**: Unauthenticated remote Perl execution (joins Dec 23 KEV flaws **`CVE-2026-125615`** in `mt-wizard.cgi` & **`CVE-2026-144980`**). | Dec 28 / **Dec 31, 2026** | Yes |
| **`CVE-2026-155261`** | **Rocket TE Web** | **Missing Auth (`CWE-306`, CVSS 7.0)**: Unauth WebSocket TCP proxy to internal hosts; update to `10.3.1.5` and rotate mainframe credentials. | Dec 28 / **Dec 31, 2026** | No |
| **`CVE-2026-138442`** | **ServiceNow AI Platform** | **Unsafe Reflection (`CWE-470`)**: Unauthenticated sandbox bypass and RCE (`KB3241765`). | Dec 22 / Dec 25, 2026 | Yes |
| **`CVE-2026-156441` & `CVE-2026-156442`** | **Quantum CatDV Server** | **Missing Auth & SQLi**: Unauthenticated admin account creation + SQL injection. | Dec 23 / Dec 26, 2026 | Yes |

*(CISA also added **Apple iOS/iPadOS MobileBackup `CVE-2026-145459`** on Dec 22 and **CAREL boss Supervisors weak credentials `CVE-2026-149358`** on Dec 29.)*

---

## Priority Checks for Web, IT, and Hosting Teams

1. **GLPI & `GenericObject` Instances**: If you run **GLPI** for IT ticketing or asset management, verify both core GLPI (`GHSA-rm52-jx9h-rwcp`) and the **`GenericObject`** plugin (`GHSA-6r3j-74pf-v7q5`) are patched, confirm `files/.htaccess` (or Nginx deny rules for `/files/`) is intact, and invalidate active administrator sessions.
2. **Movable Type CMS (`9.3.3`)**: Apply Six Apart's December 22 security updates (`MT 9.3.3` and corresponding supported-branch releases) to close `CVE-2026-139968`, `CVE-2026-125615`, and `CVE-2026-144980`, and verify `mt-wizard.cgi` is removed or blocked on production sites.
3. **SonicWall SMA1000 Appliances**: Apply `SNWLID-2026-0024` patches immediately, restrict management console and SSH interfaces away from the public internet, and review appliance configuration diffs and admin logs for unauthorized changes.
4. **Self-Hosted Nu HTML Checker (`Nu.Validator`)**: Following the December 19–20 W3C incident, CISA officially moved `CVE-2026-161211` into KEV on December 29. Upgrade self-hosted `validator` instances to release **`26.12.22`** or later immediately.

---

## Primary Sources & References

- **CISA KEV Catalog & Alerts**: [CISA Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) & [CISA Dec 28 KEV Alert](https://www.cisa.gov/news-events/alerts/2026/12/28/cisa-adds-three-known-exploited-vulnerabilities-catalog)
- **The Hacker News & BleepingComputer**: [CISA Warns of Active Attacks Exploiting SonicWall, Movable Type, and Rocket Software Flaws](https://thehackernews.com/2026/12/cisa-warns-of-active-exploitation-of.html) & [BleepingComputer Security News](https://www.bleepingcomputer.com/news/security/)
- **Vendor Advisories**: [GLPI `GHSA-rm52-jx9h-rwcp`](https://github.com/glpi-project/glpi/security/advisories/GHSA-rm52-jx9h-rwcp), [GenericObject `GHSA-6r3j-74pf-v7q5`](https://github.com/pluginsGLPI/genericobject/security/advisories/GHSA-6r3j-74pf-v7q5), [Nu.Validator `GHSA-h42g-x9f9-rgvr`](https://github.com/validator/validator/security/advisories/GHSA-h42g-x9f9-rgvr), [SonicWall `SNWLID-2026-0024`](https://psirt.global.sonicwall.com/vuln-detail/SNWLID-2026-0024), [Movable Type `9.3.3`](https://movabletype.org/news/2026/12/mt-933-released.html), [Rocket TE Web Advisory](https://community.rocketsoftware.com/rocket-host-access-24/cve-2026-155261-rocket-te-web-rte-web-and-rocket-web-deployment-manager-wdm-security-vulnerabilities-update-36712), & [ServiceNow `KB3241765`](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3241765)

---

## Closing Year-End Patch Gaps Cleanly

Year-end KEV additions often target long-lived internal apps—ticketing portals, legacy CMS installs, and remote-access appliances—that teams assume are low-risk until scanners automate exploits against them.

If you need help auditing web portals, securing self-hosted PHP/Perl applications, or locking down management interfaces behind VPN/Zero Trust gates, explore my [DevOps & Infrastructure Services](/services/devops/) or [contact me directly](/contact/).
