---
title: "WordPress Mass-Scanning and 'SyncPress': Securing File-Upload Plugins Against AI-Assisted Attacks"
description: "Censys uncovered an AI-assisted WordPress campaign scanning 351,000+ sites across 14 file-upload plugin flaws via a hijacked university firewall, alongside Dark Reading's 'SyncPress' report blending credential theft, ClickFix lures, and checkout skimming. Here is how to lock down WordPress uploads."
date: 2026-12-28
category: "Web Development"
draft: false
image: "/images/blog/wordpress-plugin-mass-scanning-and-syncpress-attacks.webp"
imageAlt: "Tactile 3D editorial illustration of a midnight-navy WordPress modular stack with a slate-blue media upload conduit guarded by an amber execution lock and plugin inspector blocking malicious geometric scripts on warm cream."
---

Two separate reports published just ahead of the year-end holidays show how aggressively threat actors are automating WordPress exploitation:

1. On December 25, **Censys** researchers **Andrew Northern and Mark Ellzey** disclosed an **AI-assisted mass-exploitation campaign** operated out of a compromised Indonesian university OPNsense firewall (`103.69.197[.]43` and `103.69.197[.]44`). Starting December 22, the attacker scanned **over 351,000 WordPress sites** for vulnerable file-upload plugins—dropping persistent **Alfa Team** web shells and exfiltrating site details over Telegram.
2. On December 23, **Dark Reading** detailed **"SyncPress,"** a multi-pronged WordPress campaign combining **credential-stealing malware**, **ClickFix** fake-verification lures, and **payment skimming** to monetize compromised sites across administrators, visitors, and online shoppers alike.

---

## Inside the 351,000-Site File-Upload Campaign

Rather than relying on a single zero-day, the operator bundled **14 recent 2026 plugin vulnerabilities** (plus zero-CVE bugs) into compiled scanners—seven of which contained temporary build paths linked to the **OpenCode** AI coding agent, alongside 424 Python scripts showing rapid iterative versioning.

The highest-volume plugin targets included:
- **Drag and Drop Multiple File Upload for Contact Form 7** (`CVE-2026-5718`) — **351,000+ sites scanned**
- **Forminator** (`CVE-2026-15748`) — **54,029 sites scanned**
- **File Manager** (no CVE) — **24,995 sites scanned**
- **Other targeted plugins & core flaws**: Ninja Forms File Uploads (`CVE-2026-0740`), Elementor Pro (`CVE-2026-32475`), Drag and Drop File Upload for Elementor Forms (`CVE-2026-18351`), Hash Form (`CVE-2026-81780`), Sneeit Framework (`CVE-2026-106125`), Poodle Podcast Publisher (`CVE-2026-13001`), WordPress Core (`CVE-2026-87902`), Bricksforge, Locate and Filter, Product Input Fields for WooCommerce, and WP Event Aggregator.

Two persistence tricks make this campaign especially important for WordPress administrators:
- **Secondary Copies Outside Cleanup Paths**: Even when plugins ran hourly temporary-upload cleanups, the attacker duplicated the web shell into `/wp-content/` or re-uploaded it automatically.
- **`.htaccess` PHP Re-Activation**: On Contact Form 7 targets, the operator uploaded a custom **`.htaccess`** file inside the upload directory specifically to **re-enable PHP execution** where a host or security plugin had restricted it.

---

## Hardening WordPress Against Upload RCE and SyncPress

1. **Patch All Form, Builder, and File-Manager Plugins Immediately**:
   Audit every site for Contact Form 7 add-ons, Forminator, Elementor/Elementor Pro, Ninja Forms, WooCommerce input-field extensions, and File Manager plugins. Remove unused upload plugins altogether.
2. **Disable PHP Execution at the Web Server Level (Not Just `.htaccess`)**:
   If an attacker can write `.htaccess` into `wp-content/uploads/`, Apache `AllowOverride All` lets them turn PHP execution back on. Enforce PHP blocking in your **Nginx server block** or main **Apache VirtualHost** config (`AllowOverride None` on `/wp-content/uploads/`):
   ```nginx
   # Block PHP execution inside WordPress uploads at the Nginx level
   location ~* ^/wp-content/uploads/.*\.php$ {
       deny all;
   }
   ```
3. **Check `wp-content/` and Upload Folders for Unexpected Files**:
   Verify core checksums (`wp core verify-checksums`), scan `/wp-content/` and `/wp-content/uploads/` for rogue `.php` files or newly modified `.htaccess` files, and inspect Nginx/Apache logs for traffic from `103.69.197[.]43` and `103.69.197[.]44`.
4. **Protect Admin Logins & Checkout Integrity**:
   Enforce 2FA on all WordPress administrator accounts, train staff never to paste commands from browser "ClickFix" CAPTCHA/update popups, and monitor checkout templates for unauthorized JavaScript injections.

---

## Primary Sources & References

- **Censys Research**: [Operator Mass Exploits WordPress File Upload Plugins via University Firewall](https://censys.com/blog/operator-mass-exploits-wordpress-file-upload-plugins-university-firewall/)
- **The Hacker News**: [Attacker Abuses University's Firewall in WordPress Campaign That Scanned Over 351,000 Sites](https://thehackernews.com/2026/12/attacker-abuses-universitys-firewall-in.html)
- **Dark Reading**: ['SyncPress' Campaign Kicks Off WordPress Attackapalooza](https://www.darkreading.com/application-security/syncpress-campaign-wordpress-attackapalooza)

---

## Moving WordPress Beyond Reactive Plugin Patching

Automated scanners now test hundreds of thousands of WordPress sites within hours of a plugin flaw going public. Pairing timely plugin updates with web-server-level upload isolation ensures that even an overlooked file-upload bug cannot turn into a persistent PHP web shell.

If you manage WordPress or WooCommerce sites and want help hardening Nginx/Apache upload rules, auditing installed plugins, or cleaning up legacy sites, explore my [Web Application Services](/services/web-applications/) or [contact me directly](/contact/).
