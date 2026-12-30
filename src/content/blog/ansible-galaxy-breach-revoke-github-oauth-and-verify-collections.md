---
title: "Ansible Galaxy Breach: Revoke GitHub OAuth Access, Preserve CI Mirrors, and Verify Collections"
description: "Attackers exploited a zero-day in Ansible Galaxy's import worker to steal server secrets and query users' GitHub OAuth tokens, taking the registry offline. Follow this DevOps remediation checklist to revoke access and audit December collection installs."
date: 2026-12-30
category: "Hosting & DevOps"
draft: false
image: "/images/blog/ansible-galaxy-breach-revoke-github-oauth-and-verify-collections.webp"
imageAlt: "Tactile 3D editorial illustration of a midnight-navy automation registry hub and slate-blue deployment playbook blocks where a glowing amber OAuth revocation lock severs compromised token conduits and verifies clean release packages on warm cream."
---

If your infrastructure team uses **Ansible**, **Ansible Galaxy** (`galaxy.ansible.com`) was taken offline after security researchers at **Lava Security** discovered and reported a critical zero-day compromise—later analyzed in detail by **StepSecurity**.

While the malicious payloads executed on **Ansible Galaxy's import servers** rather than directly inside downstream user machines, the attackers queried Galaxy's database for **users' GitHub OAuth tokens**, forcing urgent credential revocation and supply-chain verification steps for DevOps teams.

---

## What Happened Inside Ansible Galaxy

According to Lava Security and StepSecurity's investigation of public mirror records:

```text
[ Dec 7, 2026 (09:11–09:22 UTC): 14 rogue collections uploaded (exfilpoc / exfilprobe) ]
         │
         ▼
[ Galaxy import worker runs `ansible-doc` (default: run_ansible_doc = True) ]
         │  └─ `ansible-doc` imports Python modules inside uploaded collections
         │
         ├──► Early payloads harvest AWS keys, K8s tokens, cloud metadata, env vars
         ├──► Final payload connects to Galaxy DB -> selects users' GitHub OAuth tokens
         │    + admin password hash
         └──► Exfiltrates results inside deliberate import error messages shown to uploader
```

- **Outage & Official Response**: Red Hat and the Ansible Community team took `galaxy.ansible.com` offline, rotated internal credentials, ended active Galaxy sessions, and switched off `run_ansible_doc` in the `galaxy_ng` deployment template (delaying Ansible `15.2.0` and `community.general 14.2.0` releases).
- **What Public Mirrors Showed**: StepSecurity inspected **1,026 collection versions across 318 collections** published between December 7 and the shutdown. While **374** matched maintainers' git release tags file-for-file and **652** showed routine changes, **`os_migrate.vmware_migration_kit 2.4.0`** shipped compiled binaries that could not be traced to source, and **9 of 16** same-version replacements (including **`artis3n.tailscale 1.2.1`**) could not be recovered from mirrors for verification.

---

## Immediate Remediation Checklist for DevOps Teams

### 1. Revoke Ansible Galaxy's GitHub OAuth Access
Even if you did not download collections in December, anyone who **ever signed in to Ansible Galaxy with GitHub** should revoke the OAuth grant immediately:
1. Open **GitHub → Settings → Applications → Authorized OAuth Apps**.
2. Locate **Ansible Galaxy** and click **Revoke**.

*(Galaxy's session reset did not state whether standing GitHub OAuth tokens were invalidated at the GitHub level—revoking it directly guarantees the token stops working.)*

### 2. Rotate Galaxy Publishing API Tokens
If your CI/CD workflows push collections to Galaxy, rotate your **Galaxy API publishing tokens** in repository secrets, Vault, or CI runners once the service returns.

### 3. Preserve—Do Not Purge—CI Caches and Mirrors
**Do not wipe Artifactory, Nexus, Private Automation Hub, or CI runner caches.** Those cached tarballs may be your only forensic record of the exact artifact your pipelines actually installed between **December 7** and the outage.

### 4. Verify December Downloads Against Git Tags (Not Galaxy)
Map every Ansible collection downloaded by build servers or developer laptops since **December 7, 2026**—including re-downloads of pinned versions. Compare installed files directly against upstream **GitHub releases or signed git tags** (note that simple archive repackaging changes tarball checksums, so diff the actual file contents). If an unexplained mismatch appears, treat every host provisioned by that playbook as compromised and rotate all reachable secrets.

### 5. Harden Self-Hosted `galaxy_ng` / Private Automation Hub
If you operate your own `galaxy_ng` or Red Hat Private Automation Hub instance:
- Set **`run_ansible_doc = False`** in `/etc/galaxy-importer/galaxy-importer.cfg`.
- Audit all collection imports since **December 7** and rotate import-worker and database credentials.

---

## Primary Sources & References

- **StepSecurity Investigation**: [Ansible Galaxy Compromise: What We Verified and How to Check Exposure](https://www.stepsecurity.io/blog/ansible-galaxy-compromise-what-we-verified-how-to-check-exposure)
- **Lava Security Disclosure**: [Ansible Galaxy Compromise Advisory](https://lava.security/blog/ansible-galaxy-compromise)
- **The Hacker News & BleepingComputer**: [Hackers Breached Ansible Galaxy and Planted Code Targeting Users' GitHub OAuth Tokens](https://thehackernews.com/2026/12/hackers-breached-ansible-galaxy-and.html) & [BleepingComputer Security News](https://www.bleepingcomputer.com/news/security/)
- **Ansible Forum & GitHub Docs**: [Ansible Forum Outage Thread](https://forum.ansible.com/t/galaxy-ansible-com-currently-down/47041), [galaxy_ng Deployment Fix](https://raw.githubusercontent.com/ansible/galaxy_ng/8dc9a6b/openshift/clowder/clowd-app.yaml), & [GitHub Reviewing Authorized OAuth Apps](https://docs.github.com/en/apps/oauth-apps/using-oauth-apps/reviewing-your-authorized-oauth-apps)

---

## Securing Configuration Management & CI/CD Credentials

Automation registries hold the keys to your servers, and OAuth integrations quietly accumulate long-lived tokens across developer accounts. Mirroring verified git sources internally and pruning unused OAuth grants keeps a single upstream registry incident from cascading into production infrastructure.

If you need help auditing Ansible automation pipelines, locking down GitHub OAuth and CI secrets, or securing server provisioning workflows, explore my [DevOps & Infrastructure Services](/services/devops/) or [contact me directly](/contact/).
