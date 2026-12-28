---
title: "CISA KEV December Web & Infrastructure Alerts: Next.js Middleware, Drupal JSON:API, Vite, Acronis cPanel, and Edge Firewalls"
description: "CISA added actively exploited vulnerabilities across Next.js (CVE-2025-29927), Drupal Core (CVE-2026-154269), Vite (CVE-2026-140097), Acronis Backup for cPanel/WHM (CVE-2026-152070 & CVE-2026-152079), Barracuda ESG (CVE-2026-151754), and Cisco ASA/FTD (CVE-2026-131524) in mid-December 2026."
date: 2026-12-28
category: "Hosting & DevOps"
draft: false
image: "/images/blog/cisa-kev-december-2026-nextjs-drupal-vite-acronis-edge-alerts.webp"
imageAlt: "Tactile 3D editorial illustration of midnight-navy web framework blocks, a CMS node, and a perimeter firewall arch linked by slate-blue conduits, protected by a glowing amber CISA verification gate and lock badge on warm cream."
---

Between **December 11 and December 18, 2026**, the U.S. Cybersecurity and Infrastructure Security Agency (**CISA**) added a significant batch of web-stack, hosting, and perimeter vulnerabilities to its **Known Exploited Vulnerabilities (KEV) Catalog**—including active exploitation warnings for **Vercel Next.js**, **Drupal Core**, **Vite**, **Acronis Backup for cPanel & WHM**, **Barracuda Email Security Gateway (ESG)**, and **Cisco Secure Firewall ASA/FTD**.

For web agencies, SaaS teams, and hosting operators, several of these entries represent core production dependencies rather than obscure enterprise software.

---

## Mid-December 2026 CISA KEV Web & Infrastructure Summary

| CVE Identifier | Vendor / Product | Vulnerability & Impact | CISA KEV Added | Forensic Triage |
| :--- | :--- | :--- | :--- | :--- |
| **`CVE-2025-29927`** | **Vercel Next.js** | **Middleware Authorization Bypass (`CWE-285`)**: Attackers can bypass authorization checks enforced solely inside Next.js middleware (`GHSA-f82v-jwr5-mffw`). | Dec 16, 2026 | Yes |
| **`CVE-2026-154269`** | **Drupal Core** | **JSON:API Missing Authorization (`CWE-862`)**: Unauthenticated remote attackers can access and disclose restricted data via JSON:API (`SA-CORE-2026-020`). | Dec 17, 2026 | No |
| **`CVE-2026-140097`** | **Vite** | **Improper Encoding / Escaping (`CWE-116`)**: Unauthenticated remote code execution via crafted module identifiers (`GHSA-p4f5-76q4-ffq7`). | Dec 11, 2026 | Yes |
| **`CVE-2026-152070` & `CVE-2026-152079`** | **Acronis Backup (cPanel & WHM)** | **Improper Authorization & OS Command Injection (`CWE-863`, `CWE-78`)**: Local privilege escalation in system log collection and plugin execution (`SEC-12765`, `SEC-12778`). | Dec 18, 2026 *(due Jan 1, 2027)* | No |
| **`CVE-2026-151754`** | **Barracuda ESG** | **Unauthenticated OS Command Injection (`CWE-78`, CVSS 9.2)**: Log-injection RCE to **root** via web interface; Barracuda advises **replacing** compromised appliances. | Dec 17, 2026 | Yes |
| **`CVE-2026-131524`** | **Cisco Secure Firewall ASA & FTD** | **VPN Web Server Heap Buffer Overflow (`CWE-122`, CVSS 10.0)**: Pre-auth remote code execution as **root** via crafted HTTP requests. | Dec 16, 2026 | Yes |

*(Note: CISA also added older widely exploited web/DevOps flaws on December 16—including **Grafana `CVE-2025-4123`**, **Argo CD `CVE-2024-37152`**, **Apache HTTP Server `CVE-2024-38474`**, and **Apache Tomcat `CVE-2023-45648`**—reinforcing the importance of clearing legacy backlog.)*

---

## Priority Remediation Actions by Stack

### 1. Next.js & Vite Applications (`CVE-2025-29927`, `CVE-2026-140097`)
- **Upgrade Next.js**: Verify your production `next` package matches a patched release per `GHSA-f82v-jwr5-mffw`. Equally important, **never rely exclusively on `middleware.ts` for authentication or authorization**—always re-verify sessions and permissions inside Server Actions, Route Handlers, and data-access layers.
- **Audit Vite Tooling**: Ensure dev servers are never bound publicly (`--host 0.0.0.0` on exposed cloud instances or preview boxes) and update `vite` across all monorepos and container images per `GHSA-p4f5-76q4-ffq7`.

### 2. Drupal Core & Shared Hosting Servers (`CVE-2026-154269`, `CVE-2026-152070`, `CVE-2026-152079`)
- **Patch Drupal Core**: Apply **`SA-CORE-2026-020`** immediately if your Drupal site exposes the **JSON:API** module, and review access logs for unexpected anonymous queries against restricted entity endpoints.
- **Update Acronis cPanel/WHM Extensions**: Following the earlier `CVE-2026-87887` alert, hosting providers running the Acronis Backup plugin on cPanel & WHM must apply the fixes referenced in **`SEC-12765`** and **`SEC-12778`** before the January 1, 2027 deadline—a local privilege escalation bug on multi-tenant shared hosting lets a single compromised cPanel account escalate across the node.

### 3. Edge Gateways: Barracuda ESG & Cisco ASA/FTD (`CVE-2026-151754`, `CVE-2026-131524`)
As Dark Reading reported on December 18, both edge flaws permit **pre-authentication root RCE**:
- **Cisco ASA / FTD**: Upgrade immediately to fixed releases from Cisco advisory `cisco-sa-asaftd-vpn-rce-r4rHZ4QV` (originally patched in September, with exploitation observed in November). No permanent workaround exists.
- **Barracuda ESG**: Apply patch **`BNSF-40690`** on `9.2`–`9.4` (or upgrade EOL `9.1` and earlier to `9.4.0.033`), restrict the ESG Web interface to trusted management networks, and follow Barracuda's guidance to **replace** any appliance showing signs of compromise—since attackers installed persistent files and wiped logs.

---

## Primary Sources & References

- **CISA KEV Catalog**: [Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)
- **Dark Reading**: [Max-Severity Cisco, Barracuda Edge Device Flaws Under Attack](https://www.darkreading.com/perimeter/max-severity-cisco-barracuda-edge-device-flaws-under-attack)
- **Vendor Advisories**: [Next.js GHSA-f82v-jwr5-mffw](https://github.com/vercel/next.js/security/advisories/GHSA-f82v-jwr5-mffw), [Drupal SA-CORE-2026-020](https://www.drupal.org/sa-core-2026-020), [Vite GHSA-p4f5-76q4-ffq7](https://github.com/vitejs/vite/security/advisories/GHSA-p4f5-76q4-ffq7), [Acronis SEC-12765](https://security-advisory.acronis.com/advisories/SEC-12765), [Acronis SEC-12778](https://security-advisory.acronis.com/advisories/SEC-12778), [Barracuda CVE-2026-151754](https://trust.barracuda.com/security/cve-2026-151754), and [Cisco ASA/FTD Advisory](https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-asaftd-vpn-rce-r4rHZ4QV)

---

## Keeping Production Dependencies Ahead of Active Exploitation

CISA's December additions show attackers relentlessly targeting the layers teams trust most: framework middleware, headless CMS APIs, shared-hosting backup extensions, and internet-facing VPN/mail appliances.

If you need help auditing Next.js, Drupal, or Vite applications, hardening cPanel/VPS servers, or verifying patch coverage across your stack, explore my [Web Application Services](/services/web-applications/) and [DevOps Services](/services/devops/), or [contact me directly](/contact/).
