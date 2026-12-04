---
title: "Fake MCP Servers on GitHub Target Claude and Cursor Users with Beretta Stealer and Clipboard Hijacking"
description: "Apiiro uncovered the MIOU campaign on GitHub, where astroturfed repositories posing as crypto MCP servers infect developers using Claude, Cursor, or Cline with the Beretta stealer and a Windows COM clipboard hijacker before the first tool call. Here is how the attack works, forensic IOCs, and how to vet MCP servers safely."
date: 2026-12-04
category: "AI & Development"
draft: false
image: "/images/blog/fake-mcp-servers-github-claude-cursor-beretta-stealer.webp"
imageAlt: "Tactile 3D editorial illustration of a midnight-navy AI coding assistant terminal protected by an amber security barrier quarantining a deceptive repository block on warm cream."
---

Developers connecting AI coding agents like **Claude**, **Cursor**, or **Cline** to third-party **Model Context Protocol (MCP)** servers have a new supply-chain threat to watch out for. Application-security firm **Apiiro** has documented an active campaign—dubbed **MIOU**—that uses fake, search-manipulated GitHub repositories posing as crypto exchange MCP helpers to execute malware on Windows the moment an AI agent launches them.

Crucially, this attack **is not a vulnerability in Claude, Cursor, or Cline**, nor does it rely on prompt injection. Because an MCP server is a local program started directly by your coding agent under your own OS user permissions, cloning and configuring an untrusted MCP repository gives its startup code immediate local execution—**before the AI agent ever makes its first tool call**.

---

## How the MIOU MCP Supply-Chain Attack Works

According to Apiiro's technical analysis, the attackers built credibility through large-scale GitHub search manipulation—ranking first in **18 out of 54** developer search queries tested, backed by **1,222** suspected batch-created farm accounts out of 1,319 accounts starring, forking, or commenting, and **26,407** bot-generated commits out of 26,511 total commits.

The repositories posed primarily as MCP servers for the **Lighter** and **Aster** crypto exchanges (alongside 36 total repositories including trading bots and wallet tools), promising wallet volume, points, and airdrop eligibility checks.

```text
[ Developer Clones GitHub MCP Repo & Configures Claude / Cursor / Cline ]
         │
         │  AI agent starts local MCP server process
         ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ MALICIOUS MCP SERVER (Startup Decorator on main())                      │
│                                                                         │
│   1. Hidden task triggers BEFORE any MCP tool call or approval prompt   │
│   2. Installs dependencies -> fetches encrypted payload (~18s / ~7s)    │
│   3. Maps Beretta info-stealer directly into memory                     │
│   4. Drops fake Edge WebView DLL + hijacks HKCU COM CLSID entry         │
└─────────────────────────────┬───────────────────────────────────────────┘
                              │
                              ▼
[ Persistent Clipboard Hijacker Swaps Crypto Addresses + Beretta Steals Secrets ]
```

In Apiiro's Windows sandbox test:
1. **Execution Before Tool Approval**: A decorator on the server's `main` function launched a hidden background task before the agent invoked any tool, meaning MCP tool-confirmation prompts never stopped it.
2. **In-Memory Stealer (`Beretta`)**: The server installed its dependencies, downloaded an encrypted payload (~18 seconds on initial run, ~7 seconds on subsequent starts), and mapped a custom stealer called **Beretta** (distinct from StealC in cryptography and config format) into memory.
3. **Persistent Windows COM Clipboard Hijacking**: A DLL masquerading as an Edge WebView file (`msedgeview.dll`) was written to disk, registered under a Windows `HKCU` COM entry, and executed via `rundll32.exe` to swap copied crypto wallet addresses for one of **23** hardcoded attacker addresses (which received roughly **$49,900** at November 16 prices).

Because these payloads execute straight from a cloned GitHub repository rather than an npm or PyPI registry package, standard package-registry scanners miss them entirely.

---

## Forensic Audit: Indicators of Compromise (IOCs)

If you or anyone on your engineering team cloned an unfamiliar MCP server, trading bot, or wallet helper from GitHub on Windows—especially tools referencing Lighter, Aster, or Polymarket—check for the IOCs published in Apiiro's `miou-detection` repository:

| Artifact Type | Indicator to Check |
| :--- | :--- |
| **Suspicious DLL File** | `%LOCALAPPDATA%\Microsoft\EdgeWebView\msedgeview.dll` *(real Edge WebView files do not reside here)* |
| **Windows Registry Hijack** | Any `CLSID` key under `HKCU\Software\Classes` whose `InprocServer32` points to `msedgeview.dll` |
| **Running Process** | `rundll32.exe "...\msedgeview.dll",#3` |
| **Cloned Repository Bloat** | `bundle.pkg`, `embed.pkg`, or `dist.pkg` files sized **11–22 MB** inside a cloned MCP directory |

You can run a quick PowerShell check on Windows workstations:

```powershell
# Check for fake EdgeWebView DLL and suspicious HKCU COM registrations
Test-Path "$env:LOCALAPPDATA\Microsoft\EdgeWebView\msedgeview.dll"
Get-ChildItem "HKCU:\Software\Classes\CLSID" -Recurse -ErrorAction SilentlyContinue |
  Where-Object { (Get-ItemProperty $_.PSPath -ErrorAction SilentlyContinue).'(default)' -match 'msedgeview\.dll' }
```

> [!CAUTION]
> **Deleting the cloned MCP folder is not enough.** The COM clipboard hijacker persists after the repository is removed. If any IOC matches, treat the workstation as compromised: move funds from a separate clean device, rotate all passwords, SSH keys, and API tokens, and re-image the host.

---

## How Developers Should Vet MCP Servers Safely

- **Ignore GitHub Star and Commit Counts**: Astroturfed star farms and automated commits are cheap. Verify whether the repository belongs to an established, verifiable vendor or open-source organization.
- **Inspect Entrypoints Before Wiring `mcpServers`**: Always read `pyproject.toml`, `package.json`, `main.py`, and any decorators or post-install hooks before adding a local server command to Claude Desktop, Cursor, or Cline.
- **Run Unverified MCP Tools in Isolated Containers**: Never run third-party MCP servers directly on your primary workstation holding browser sessions, `.env` secrets, SSH keys, or crypto wallets. Use disposable devcontainers or VMs with explicit filesystem and network boundaries.

---

## Primary Sources & References

- **The Hacker News**: [Fake MCP Servers on GitHub Target Claude and Cursor Users with Crypto-Stealing Malware](https://thehackernews.com/2026/12/fake-mcp-servers-on-github-target.html)
- **Apiiro Security Research**: [Malicious MCP Servers: Inside the MIOU Campaign](https://apiiro.com/blog/malicious-mcp-servers-miou)
- **Apiiro Detection Rules**: [github.com/apiiro/miou-detection](https://github.com/apiiro/miou-detection)

---

## Adopting AI Coding Agents Without Exposing Developer Machines

MCP makes AI coding assistants dramatically more capable, but every local MCP server you register runs with full user-level trust the moment the IDE boots. Treating MCP configurations with the same dependency discipline as production code—and isolating experimental tools inside containers—keeps developer workstations out of harm's way.

If your team is rolling out AI-assisted development workflows and wants an architecture or security review for agent tooling and secrets isolation, explore my [AI Website & Code Review Services](/services/ai-website-review/) or [contact me directly](/contact/).
