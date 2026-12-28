---
title: "Unmerged Pull Requests and CI Bot Breaches: Lessons from the Gemini CLI, Preview Build, PyMilvus, and Adoptium Incidents"
description: "In late December 2026, unmerged fork pull requests harvested CI secrets from Gemini CLI and preview builds, while compromised release bots hit PyMilvus 3.0.6 and Eclipse Adoptium. Here is how to lock down GitHub Actions, Vercel/Netlify previews, and package verification."
date: 2026-12-28
category: "AI & Development"
draft: false
image: "/images/blog/fork-pull-requests-and-ci-pipeline-secret-theft-gemini-cli-pymilvus.webp"
imageAlt: "Tactile 3D editorial illustration of a midnight-navy code repository hub receiving slate-blue fork pull request branches through a glowing amber approval gate that quarantines rogue build scripts away from a golden secrets vault on warm cream."
---

Two weeks after the HashiCorp CI bot breach, late December 2026 brought a coordinated wave of software supply-chain attacks aimed squarely at open-source maintainers, AI developer tooling, and preview deployment pipelines.

Between **December 19 and December 25, 2026**, security researchers at **SafeDep**, **StepSecurity**, and **OX Security** documented four closely related incidents:
1. **Unmerged Fork Pull Requests Executing in Privileged CI & Preview Builds** (hitting **Gemini CLI**, **Genesis**, **Supabase**, **tRPC**, **Chakra UI**, and **Material UI**).
2. **PyMilvus `3.0.6` PyPI Compromise**: A credential stealer targeting cloud keys, `.env` vars, and AI coding CLI configs (`Claude Code`, `Gemini CLI`, `OpenCode`, `OpenClaw`) pushed via `sre-ci-robot`.
3. **Eclipse Adoptium Bot Compromise**: Compromised bots leaked CI secrets as decimal numbers in public Actions logs and briefly pointed a Temurin 17 marketplace listing at an external host.
4. **Redis Incident Update**: Following its mid-December GitHub token breach, Redis confirmed leaked credentials were later used for unauthorized access (now restricted) and instructed Linux users to rotate `packages.redis.io` signing keys.

---

## 1. How Unmerged Fork PRs Bypassed GitHub's `pull_request_target` Block

On **December 2, 2026**, GitHub blocked legacy `pull_request_target` behavior by default on public repositories. Yet two waves of throwaway accounts (`massimotest2028` and `nespresso2020`) opened **34 benign-looking PRs**—and closed them within minutes—still executing attacker code across **9 of 11** first-wave targets without anything ever being merged:

```text
[ Attacker opens fork PR with modified build/install script, then closes in ~1 min ]
         │
         ├──► Chained GitHub workflow_run (e.g., Gemini CLI E2E job)
         │      └─ Checked out fork code + ran with GEMINI_API_KEY -> uploaded RSA-encrypted artifact
         │
         ├──► Python custom build backend during pip install (Genesis Nyx Plugin)
         │      └─ Read private plugin repo files & env vars -> uploaded 11.7 MB encrypted artifact
         │
         └──► Vercel / Netlify Preview Builds (Supabase, tRPC, Chakra UI, etc.)
                └─ Executed PR build command before approval -> probed process memory & cloud metadata
```

Notably, `svelte.dev` (Vercel fork protection enabled) and `nodejs.org` (only public variables in preview env) emerged unscathed—proving that **platform guardrails work only when configured strictly**.

---

## 2. Compromised AI & Java Release Bots (PyMilvus `3.0.6`, Adoptium, Redis)

- **PyMilvus `3.0.6` (`pymilvus`)**: On **December 22, 2026**, a compromised `sre-ci-robot` commit injected 160+ lines into `pymilvus/__init__.py` and published **`3.0.6`** to PyPI via Trusted Publishing for ~30 minutes. While an implementation bug caused the stealer to crash before exfiltrating to `131.162.125[.]176:8080`, teams must purge `3.0.6` (and `3.1.0rc122` on TestPyPI), pin **`3.0.5`**, and rebuild from clean caches.
- **Eclipse Adoptium (`temurin`)**: On **December 24**, compromised `eclipse-temurin-bot` and `adoptium-bot` accounts printed secrets into public GitHub Actions logs as decimal arrays (evading GitHub's literal secret masking) and altered a Linux x64 Temurin 17 marketplace URL to `93ymtz.dnslog[.]cn` for four minutes. Adoptium rotated secrets and took its download API offline for verification; StepSecurity advised pausing `packages.adoptium.net` `apt` updates until repository verification concludes.
- **Redis (`packages.redis.io`)**: Redis confirmed no software packages were altered, so **no rollback is required**, but APT/RPM users must remove the old `packages.redis.io` signing key and install the replacement key before updating.

---

## Hardening Checklist for CI/CD, Preview Builds, and AI Pipelines

1. **Audit `workflow_run` Triggers in GitHub Actions**: Never check out untrusted PR head commits inside a `workflow_run` job that holds repository secrets or artifact-upload permissions without an explicit maintainer label or environment approval gate.
2. **Enforce Fork Protection on Vercel & Netlify**: Verify that **Vercel Fork Protection** and **Netlify Untrusted Deploys** require team-member approval on every repository—especially older projects created before Netlify's November 16, 2026 default policy change. Keep sensitive backend/cloud secrets out of preview build environments entirely.
3. **Require Signed Commits & Environment Approvals for Release Bots**: Lock release credentials (PyPI Trusted Publishers, Docker Hub, signing keys) behind protected GitHub Environments with mandatory human reviewers, and restrict bot tokens to single repositories rather than org-wide write access.
4. **Block Egress & Hunt IOCs on Build Runners**: Monitor CI DNS/proxy logs for `*.dnslog.cn`, `93ymtz.dnslog[.]cn`, `131.162.125[.]176:8080`, `ntfy.sh`, and `webhook.site`, and audit developer machines for rogue `pymilvus==3.0.6` installs.

---

## Primary Sources & References

- **The Hacker News**: [Attackers Run Malicious Code in Gemini CLI and Other Builds via Unmerged Pull Requests](https://thehackernews.com/2026/12/attackers-run-malicious-code-in-gemini.html), [Hackers Abuse PyMilvus Release Pipeline](https://thehackernews.com/2026/12/hackers-abuse-pymilvus-release-pipeline.html), [Leaked Adoptium Key Used to Sign Temurin 17 Marketplace Listing](https://thehackernews.com/2026/12/leaked-adoptium-key-used-to-sign.html), & [Redis Confirms Stolen Credentials Were Used](https://thehackernews.com/2026/12/redis-confirms-stolen-credentials-were.html)
- **Researcher Analyses**: [SafeDep: Fork PR Secret Theft](https://safedep.io/blog/fork-pull-request-secret-theft-gemini-cli-supabase), [SafeDep: PyMilvus Compromise](https://safedep.io/blog/pymilvus-pypi-compromise), [StepSecurity: Adoptium CI Compromise](https://www.stepsecurity.io/blog/adoptium-ci-compromise-bot-accounts-release-secrets-azure-temurin), & [OX Security: Fork PRs & AWS Credentials](https://www.ox.security/blog/fork-pull-requests-build-secrets-aws-credentials/)
- **Platform Guidance**: [GitHub `pull_request_target` Changelog](https://github.blog/changelog/2026-11-02-pull_request_target-blocked-by-default-december-2), [Vercel Security Settings](https://vercel.com/docs/project-configuration/security-settings), [Netlify Untrusted Deploys Policy](https://www.netlify.com/changelog/2026-11-16-untrusted-deploys-policy/), & [Redis Incident Update](https://redis.io/blog/security-incident-redis-development-systems-122026/)

---

## Securing Automated Pipelines and AI Developer Environments

Modern CI/CD pipelines and AI SDKs sit directly on top of your production cloud keys. Treating fork PR workflows, preview deployments, and dependency pinning as first-class security boundaries prevents a one-minute unmerged PR from exposing your infrastructure.

If you need help hardening GitHub Actions workflows, auditing Vercel/Netlify preview permissions, or securing Python and AI backends, explore my [DevOps & Infrastructure Services](/services/devops/) or [contact me directly](/contact/).
