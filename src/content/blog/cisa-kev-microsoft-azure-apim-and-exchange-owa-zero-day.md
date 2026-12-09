---
title: "CISA KEV Microsoft Alerts: Azure APIM Secret Exposure (CVE-2026-139934) and Exchange OWA Zero-Day (CVE-2026-145693)"
description: "CISA added two actively exploited Microsoft vulnerabilities to its KEV catalog in early December 2026: a CVSS 9.8 Azure API Management authorization flaw requiring credential rotation, and a CVSS 9.3 Exchange Server OWA XSS zero-day with a December 10 BOD 26-04 deadline."
date: 2026-12-09
category: "Hosting & DevOps"
draft: false
image: "/images/blog/cisa-kev-microsoft-azure-apim-and-exchange-owa-zero-day.webp"
imageAlt: "Tactile 3D editorial illustration of a midnight-navy cloud API gateway arch and an email server tower protected by an interlocking amber security shield and policy filter deflecting malicious geometric shards on warm cream."
---

In early December 2026, the U.S. Cybersecurity and Infrastructure Security Agency (**CISA**) added two high-impact **Microsoft** vulnerabilities to its **Known Exploited Vulnerabilities (KEV) Catalog**—one targeting cloud **Azure API Management (APIM)** gateways and the other exploiting an unpatched zero-day in on-premises **Exchange Server Outlook Web Access (OWA)**.

Because both flaws enable silent session or credential takeover without authentication, cloud engineering and infrastructure teams running Microsoft stacks should verify mitigations and rotate exposed keys immediately.

---

## 1. Azure API Management Classic (`CVE-2026-139934`, CVSS 9.8)

Added to CISA's KEV catalog on **December 4, 2026** (with a federal due date of **December 7, 2026**), **`CVE-2026-139934`** is an incorrect authorization vulnerability (`CWE-863`) affecting **Azure API Management (APIM) Classic tiers** (Developer, Basic, Standard, and Premium).

- **Impact**: An unauthenticated remote attacker sending specially crafted requests to an affected APIM Classic instance could perform unauthorized administrative actions—including **secrets-management operations** to access stored named values, subscription keys, tokens, and backend credentials.
- **Platform Mitigation Already Applied**: Microsoft identified exploitation in the wild and deployed a platform-side fix on **November 19, 2026**, notifying impacted tenants via Azure Service Health under tracking ID **`MZK9-GH0`**.

> [!CAUTION]
> **Platform patching does not revoke previously stolen secrets.** If an attacker queried your APIM Classic instance before Microsoft's November 19 mitigation, any API keys, OAuth client secrets, named values, or backend credentials stored there remain valid until you rotate them at the issuing services.

### Required Actions for Azure APIM Teams
1. **Check Azure Service Health (`MZK9-GH0`)**: Confirm whether any of your subscriptions received an impacted-resource notice for APIM Classic.
2. **Rotate All APIM-Stored Secrets**: Rotate every subscription key, named value, backend API credential, certificate, and identity provider secret referenced by Classic APIM instances.
3. **Audit Azure Activity Logs**: Inspect management-plane and APIM logs prior to November 19 for anomalous administrative or secret-read operations.

---

## 2. Exchange Server OWA Zero-Day (`CVE-2026-145693`, CVSS 9.3)

Added to CISA's KEV catalog on **December 7, 2026** under **BOD 26-04** with an urgent remediation deadline of **December 10, 2026**, **`CVE-2026-145693`** is an actively exploited cross-site scripting (XSS) / spoofing zero-day (`CWE-79`) in **Outlook on the Web (OWA)**.

| Attribute | Details |
| :--- | :--- |
| **Affected Versions** | **Exchange Server Subscription Edition (SE)** (all update levels) |
| **Unsupported / Unpatched** | **Exchange Server 2016 & 2019** (end of support; Microsoft advises treating them as permanently vulnerable) |
| **Not Affected** | **Exchange Online** (Microsoft 365 cloud) |
| **Patch Status** | **No permanent patch released yet** (including in December 2026 Patch Tuesday); emergency CSP mitigation required |

### How Exploitation Works—and Why Previously Patched Servers May Be Exposed
An unauthenticated attacker sends a specially crafted email; when a user views it in OWA and meets certain interaction conditions, attacker-controlled JavaScript runs inside the victim's authenticated webmail session—allowing the attacker to **read or send email as that user**.

Microsoft re-enabled the **exact same Content Security Policy (CSP) mitigation** originally created for **`CVE-2026-42897`** in May 2026. The catch: after releasing the July 2026 security update, Microsoft instructed administrators to remove—and optionally block—that mitigation. Any server where the mitigation was removed or blocked, or that runs a pre-June 2026 build without automatic **Exchange Emergency Mitigation (EM) Service** updates, must be checked manually.

### How to Verify and Apply the OWA Mitigation
Run the following Exchange Management Shell check across all servers:

```powershell
# Inspect whether the mitigation is applied or explicitly blocked
Get-ExchangeServer | Format-List Name,MitigationsApplied,MitigationsBlocked
```

- Run Microsoft's **Exchange Health Checker** (`aka.ms/ExchangeHealthChecker`) to verify EM Service status.
- For disconnected environments or servers where EM Service cannot pull the update, run the **Exchange On-premises Mitigation Tool (EOMT)** (`aka.ms/UnifiedEOMT`) with the original May CVE flag:

```powershell
.\EOMT.ps1 -CVE "CVE-2026-42897"
```

Keep two important limitations in mind:
1. **Browser Gap**: The CSP mitigation **does not protect Internet Explorer or Microsoft Edge in IE mode**, because neither supports the Content Security Policy header used by the fix.
2. **Known Functional Side Effects**: Enabling the CSP mitigation breaks OWA calendar printing, may block inline images in messages, causes published calendars to return HTTP 500 errors, and may mark the `OWACalendar.Proxy` health check unhealthy until the permanent security update ships.

---

## Primary Sources & References

- **CISA Known Exploited Vulnerabilities Catalog**: [KEV Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)
- **CISA Alerts**: [Dec 4 KEV Alert (CVE-2026-139934)](https://www.cisa.gov/news-events/alerts/2026/12/04/cisa-adds-three-known-exploited-vulnerabilities-catalog) & [Dec 7 KEV Alert (CVE-2026-145693)](https://www.cisa.gov/news-events/alerts/2026/12/07/cisa-adds-one-known-exploited-vulnerability-catalog)
- **Microsoft MSRC Advisories**: [CVE-2026-139934 (Azure APIM)](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-139934) & [CVE-2026-145693 (Exchange Server)](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145693)
- **Microsoft Exchange Team Blog**: [Addressing the Exchange Server December 2026 Vulnerability (CVE-2026-145693)](https://techcommunity.microsoft.com/blog/exchange/addressing-the-exchange-server-december-2026-vulnerability-cve-2026-145693/4579588)
- **Dark Reading**: [CISA Adds Critical Azure API Flaw to KEV Catalog](https://www.darkreading.com/vulnerabilities-threats/cisa-adds-critical-azure-api-flaw-kev-catalog)
- **BleepingComputer**: [CISA Orders Feds to Mitigate Exploited Exchange Flaw by Thursday](https://www.bleepingcomputer.com/news/security/cisa-orders-feds-to-mitigate-exploited-exchange-flaw-by-thursday/)
- **The Hacker News**: [New Microsoft Exchange Zero-Day CVE-2026-145693 Under Active Attack](https://thehackernews.com/2026/12/new-microsoft-exchange-zero-day-cve.html)

---

## Reducing Secret Blast Radius Across API Gateways and Email Servers

Both incidents highlight a consistent operational lesson: API gateways centralize high-value secrets, and legacy on-premises mail servers carry disproportionate session-hijacking risk. Isolating API credentials with short-lived tokens, monitoring cloud audit logs, and retiring unsupported on-premises services reduces the damage when a zero-day hits.

If your team needs help hardening cloud API gateways, rotating compromised credentials, or auditing server exposure, explore my [DevOps & Infrastructure Services](/services/devops/) or [contact me directly](/contact/).
