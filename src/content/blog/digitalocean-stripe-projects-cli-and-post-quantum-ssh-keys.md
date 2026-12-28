---
title: "DigitalOcean December Updates: Provision Infrastructure via Stripe CLI and Post-Quantum SSH Keys in the Droplet Console"
description: "DigitalOcean shipped two notable developer and security updates in mid-December 2026: provisioning Droplets, App Platform, Managed Postgres, and AI agents directly from the Stripe CLI via Stripe Projects, plus mldsa44-ed25519 SSH keys and hybrid ML-KEM key exchange in the Droplet Console."
date: 2026-12-28
category: "Hosting & DevOps"
draft: false
image: "/images/blog/digitalocean-stripe-projects-cli-and-post-quantum-ssh-keys.webp"
imageAlt: "Tactile 3D editorial illustration of a midnight-navy developer terminal plinth linked by slate-blue pipelines to cloud server nodes and a database cylinder, secured by a glowing amber post-quantum SSH key ring and spend-limit dial on warm cream."
---

In mid-December 2026, **DigitalOcean** shipped two practical platform releases covering both ends of modern cloud workflows: **provisioning cloud resources and AI agents straight from the Stripe CLI**, and **hardening SSH access against quantum "harvest now, decrypt later" attacks**.

---

## 1. Host Apps, Databases, and Agents from the Stripe CLI (`Stripe Projects`)

Announced on **December 15, 2026**, DigitalOcean joined **Stripe Projects**, letting developers—and their coding agents—discover, provision, and pay for DigitalOcean services directly from the terminal without manually clicking through sign-up forms or copying dashboard tokens into `.env`.

### Supported Services & Commands
After installing the Stripe Projects plugin (`stripe plugin install projects` and `stripe projects init`), teams can provision five core products:

```bash
# Compute, Apps, and Managed Databases
stripe projects add digitalocean/droplets:shared-cpu
stripe projects add digitalocean/apps:simple-service
stripe projects add digitalocean/apps:simple-static-site
stripe projects add digitalocean/apps:advanced
stripe projects add digitalocean/dbaas:postgres

# AI Inference and Managed Agents
stripe projects add digitalocean/gen-ai-serverless:mak
stripe projects add digitalocean/managed-agents:token
```

Connection details are written directly into your project's `.env`, while billing stays on your existing Stripe payment method with CLI spend tracking (`stripe projects spend`) and enforceable monthly limits:

```bash
stripe projects billing update --limit 50 --provider digitalocean
```

### Clean Identity Isolation for AI Agents
Crucially, DigitalOcean **does not make the AI agent the team owner**. Instead:
- Provisioning creates a new DigitalOcean team tied to your Stripe-verified email and invites you as **Owner**.
- The coding agent receives its **own separate identity** with a narrow, scoped token—it cannot modify team members, alter billing settings, view unrelated tokens, or delete the team.
- Disconnecting DigitalOcean from Stripe Projects revokes the agent's token while leaving your team and running infrastructure intact.

---

## 2. Post-Quantum SSH Keys (`mldsa44-ed25519`) and Droplet Console PQ KEX

Following up on its early-December cryptography roadmap, DigitalOcean announced on **December 18, 2026** two concrete SSH upgrades across accounts and the browser-based **Droplet Console**:

1. **Account Support for `mldsa44-ed25519` SSH Public Keys**:
   You can now generate a hybrid post-quantum key (requiring **OpenSSH 10.6+**, released October 2026) and upload it to your DigitalOcean account via the Control Panel or API:
   ```bash
   ssh-keygen -t mldsa44-ed25519 -C "you@example.com"
   ```
   **Important caveat**: Current Linux distribution images on DigitalOcean do not yet package OpenSSH 10.6 by default, so always attach a classical **Ed25519** key alongside your post-quantum key when creating a Droplet unless you compile OpenSSH 10.6+ yourself.
2. **Hybrid Post-Quantum Key Exchange in the Droplet Console**:
   Browser console sessions now prefer **`mlkem768x25519-sha256`** on **Ubuntu 26.04**, **Debian 13**, and **Fedora 44/45** Droplets (with automatic fallback on older images like Ubuntu 24.04). DigitalOcean also upgraded the console's temporary signing key from ECDSA P-256 to **P-384** and stopped accepting new legacy **DSA (`ssh-dss`)** keys.

You can verify whether your browser console session negotiated post-quantum key exchange by checking the connection log banner for:

```text
[dotty-ssh] PQ KEX: yes
```

---

## Primary Sources & References

- **DigitalOcean Blog (Dec 15, 2026)**: [Host apps and agents on DigitalOcean from the Stripe CLI](https://www.digitalocean.com/blog/digitalocean-stripe-projects-announcement)
- **DigitalOcean & Stripe Docs**: [DigitalOcean Stripe Projects Docs](https://docs.digitalocean.com/platform/stripe-projects/) & [Stripe Projects CLI Docs](https://docs.stripe.com/cli/projects)
- **DigitalOcean Blog (Dec 18, 2026)**: [Post-quantum progress: SSH keys and post-quantum key exchange in the Droplet Console](https://www.digitalocean.com/blog/post-quantum-ssh-keys-droplet-console)
- **OpenSSH Reference**: [OpenSSH Post-Quantum Cryptography](https://www.openssh.org/pq.html)

---

## Streamlining Cloud Provisioning Without Compromising Access Controls

Combining Stripe-backed spend caps and scoped agent identities with modern Ed25519/ML-KEM SSH defaults lets teams move fast with automated deployments while keeping root access and billing firmly under human ownership.

If you are building applications on DigitalOcean and Stripe—or tightening SSH, IAM, and deployment workflows—explore my [DevOps & Infrastructure Services](/services/devops/) or [contact me directly](/contact/).
