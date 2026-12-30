---
title: "Late-December Supply-Chain Attacks: Backdoored AdalFlow on PyPI and CryRaster's SVG-Hidden npm RAT"
description: "Attackers backdoored nine AdalFlow PyPI releases using PyPI package descriptions as a stealer fallback, while CryRaster hid a 64 MB Windows RAT inside an npm SVG metadata tag using staged publishing. Here is how to audit Python and Node environments."
date: 2026-12-30
category: "AI & Development"
draft: false
image: "/images/blog/pypi-npm-supply-chain-adalflow-stealer-and-cryraster-svg-rat.webp"
imageAlt: "Tactile 3D editorial illustration of midnight-navy Python and JavaScript package blocks beside a slate-blue vector card, where a glowing amber inspection lens uncovers a dark-slate hidden payload shard inside the package metadata on warm cream."
---

Two distinct package-registry attacks disclosed in late December 2026 show how attackers are evolving beyond noisy `postinstall` scripts to evade both security scanners and network egress blocks across **PyPI** and **npm**.

---

## 1. AdalFlow PyPI Compromise: Stealer Using PyPI Itself as C2 Fallback

On **December 24, 2026**, unknown attackers pushed **nine backdoored versions (`1.1.5` through `1.1.13`)** of **`adalflow`**—a popular Python LLM prompt-optimization library by SylphAI (4,200+ GitHub stars)—directly to PyPI over a two-hour window. None of those releases existed in the project's GitHub repository; **`1.1.4`** was the last clean version.

According to **StepSecurity**, importing `adalflow` triggers a stealer targeting AI API keys (`OPENAI`, `ANTHROPIC`, `GEMINI`, `HUGGING`), cloud credentials (`~/.aws/credentials`, Azure, GCP, `~/.kube/config`, `~/.docker/config.json`), SSH keys, `.env`/`.pem`/`.key` files, shell history, browser cookies/passwords, and crypto wallets.

What makes the loader especially sneaky:
- Primary C2 servers (`holy-band-7e3d.absolutelynotmalwaresite.workers[.]dev`, `muddy-hat-d7ca.absolutelynotmalwaresite.workers[.]dev` in `1.1.13`, and `actlynotmalwaresite.ddns[.]net:27418`) are backed by a **PyPI JSON API fallback**.
- If C2 domains are blocked, the loader fetches the **PyPI project description** of `adalflow-runtime` (versions `0.499485.0`–`0.1798154024.0`) or `adalflow-common` (`0.1798155361.0`), extracts an encoded payload between `#ADL:<version>` and `#END`, and executes it—requiring outbound access to **`pypi.org` only** (which nearly all CI runners permit). All three packages have since been quarantined on PyPI.

---

## 2. CryRaster: Splitting a 64 MB Windows RAT Inside an npm SVG Logo

In a separate npm campaign analyzed by **SafeDep**, attackers behind **`CryRaster`** bypassed static package-by-package scanners by splitting the **`CryBound` RAT** across three packages (since removed from npm):

```text
[ 1. raster-svg ] ──► Embeds encrypted 64 MB Windows installer inside SVG <metadata>
         │
[ 2. raster-decode ] ──► Decrypts buffer with hard-coded key (no network/spawn calls alone)
         │
[ 3. raster-run ] ──► Held in npm Staged Publishing (private until attacker 2FA-approves)
                         └─ Launches Electron loader -> fetches stage 2 from breakingxz[.]lat
                            -> deploys CryBound RAT (artxz[.]lat)
```

Because `raster-svg` and `raster-decode` contain no install scripts, network calls, or child-process spawns on their own—and `raster-run` stayed hidden behind **npm staged publishing** until the attacker's own 2FA approval—automated scanners reviewing the first two packages saw nothing detonating.

---

## Verification & Defense Checklist for Python and Node Teams

1. **Check Installed Versions & Lockfiles**:
   ```bash
   pip list | grep -i adalflow
   ```
   If `adalflow` (`1.1.5`–`1.1.13`), `adalflow-runtime`, `adalflow-common`, or `raster-svg`/`raster-decode`/`raster-run` ever touched a developer machine or CI runner, **treat all `.env` files, AI API keys, SSH keys, cloud credentials, and browser sessions on that machine as compromised** and rotate them immediately.
2. **Enforce Release Parity With Signed Source Tags**: Before upgrading AI SDKs or utility packages, verify new registry releases correspond to real commits/tags in the maintainer's GitHub repository and use hash-pinned lockfiles (`pip-compile --generate-hashes`, `uv.lock`, `npm ci`).
3. **Restrict Unreviewed Runtime Egress & Monitor DNS**: Log and alert on unexpected calls from Python/Node workloads to `*.workers.dev`, dynamic DNS providers (`*.ddns.net`), `breakingxz[.]lat`, and `artxz[.]lat`.

---

## Primary Sources & References

- **StepSecurity Investigation**: [AdalFlow PyPI Supply-Chain Attack](https://www.stepsecurity.io/blog/adalflow-pypi-supply-chain-attack) & [AdalFlow GitHub Issue #532](https://github.com/SylphAI-Inc/AdalFlow/issues/532)
- **SafeDep Investigation**: [CryRaster: 64 MB Windows Installer Hidden in npm SVG](https://safedep.io/blog/raster-svg-npm-svg-dropper) & [npm Staged Publishing Docs](https://docs.npmjs.com/staged-publishing/)
- **The Hacker News**: [Hackers Backdoor 9 AdalFlow Releases on PyPI](https://thehackernews.com/2026/12/nine-backdoored-adalflow-releases-on.html) & [CryRaster Hides 64 MB Windows Installer in npm Package's SVG Logo](https://thehackernews.com/2026/12/cryraster-hides-64-mb-windows-installer.html)

---

## Hardening AI & JavaScript Dependency Pipelines

Supply-chain attackers increasingly target AI libraries and multi-package droppers because teams move fast when prototyping LLM apps. Hash-pinned lockfiles, private artifact proxies, and scoped local environment secrets prevent one compromised package update from exposing your entire cloud account.

If you need help auditing Python/Node.js dependencies, securing AI backend environments, or tightening CI/CD supply-chain controls, explore my [Backend Development Services](/services/backend-development/) and [DevOps Services](/services/devops/), or [contact me directly](/contact/).
