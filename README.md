# 🛠️ End-to-End Remediation of a Critical PHP Security Vulnerability

## 📖 Overview
This project documents the identification, troubleshooting, and remediation of a **critical security vulnerability** on a self-hosted WordPress website.  

The incident began with an **EOL PHP version (7.4.33)** that exposed the server to known exploits. An attempted upgrade to PHP 8.3 resulted in catastrophic site failure. Through systematic troubleshooting, I restored the site to full functionality, ensuring it now runs securely on the latest PHP version.

This project demonstrates **real-world incident response**: diagnosing failures across the stack, navigating hosting restrictions, repairing corrupted environments, and implementing sustainable remediation.

---

## 🚨 The Problem
WordPress displayed a warning:  
> *“Your site is running on an outdated version of PHP (7.4.33). It no longer receives security updates.”*  

### Risk:
Running EOL software leaves systems **vulnerable to CVEs** with no available patches. This significantly increases the likelihood of:  
- Malware injection  
- Site takeover  
- Data breach via automated attacks  

---

## 🎯 Goal
Upgrade the server’s PHP version from **7.4.33 → 8.3**, while maintaining **100% site functionality and content integrity**.

---

## ⚙️ Technical Environment
- **Web Server:** Apache (cPanel/Bluehost)  
- **CMS:** WordPress  
- **Initial PHP Version:** 7.4.33 (EOL)  
- **Target PHP Version:** 8.3  
- **Hosting:** Shared Hosting (cPanel/WHM)  
- **Tools Used:** cPanel File Manager, phpMyAdmin, FTP (FileZilla), Debug Logs, Apache error logs  

---

## 🔧 Methodology & Steps Taken

### 1. Pre-Upgrade Preparation
- Acknowledged EOL security risk.  
- Generated **full website + database backup** via cPanel.  

### 2. Upgrade Attempt & Immediate Failure
- Upgraded PHP → 8.3.  
- Result: **HTTP 500 Critical Error** (site offline).  

### 3. Initial Diagnosis
- Rolled back to 7.4 to restore uptime.  
- Enabled WP_DEBUG → analyzed `debug.log`.  
- Identified plugin + theme compatibility issues with PHP 8.x.  

### 4. Disk Quota Barrier
- phpMyAdmin blocked by **disk quota exceeded**.  
- Action: Downloaded 9GB backup via FTP, cleared `/restore/` folder, restored access.  

### 5. File Restoration & Permissions
- Corrected invalid nested directories causing **403 Forbidden**.  
- Standardized file permissions:  
  - Directories → `755`  
  - Files → `644`  
- Removed conflicting `.htaccess.*` files, deployed clean baseline rules.  

### 6. Database Restoration
- Host restrictions blocked `DROP DATABASE`.  
- Used **cPanel MySQL tool** to rebuild DB + re-import `.sql` backup via phpMyAdmin.  

### 7. Core File Repair
- Final blocker: missing `plugin.php` in corrupted `wp-admin`.  
- Action: Downloaded clean WordPress core → replaced **wp-admin + wp-includes**, preserved wp-content.  

✅ **Result:** Site successfully restored & upgraded to PHP 8.3.  

### 8. Phase VI: Final Restoration and Validation
**Challenge:** The site core was functional, but the custom theme was missing and plugins were deactivated, causing raw content to display. The live `wp-content` directory was an incomplete or incorrect version.  

**Solution:** Restored the complete `wp-content` directory from the original backup archive using FTP for a reliable transfer. This directory contained all custom themes, plugins, and media uploads.  

**Result:** Upon final restoration, the website loaded completely. All functionality, design, and content were verified to be operating correctly on the secure PHP 8.3 environment. The security warning was eliminated, and site performance improved.  

**Final Outcome:** ✅ Success — The project goal was achieved: the site was successfully upgraded to a secure, modern PHP version with zero data loss and minimal downtime.  

---

## 🛡️ Security Lessons Learned
- **Patch Management:** Never run unsupported software in production.  
- **Tested Backups = Survival:** Backups are only valuable if verified and restorable.  
- **Logs > Guesswork:** Server & application logs are the fastest route to root cause.  
- **Know the Environment:** Hosting providers enforce hidden restrictions—adapt strategies accordingly.  
- **Tool Choice Matters:** FileZilla > cPanel for bulk restores.  

---

## 🌐 Why is PHP Cybersecurity Important?

PHP applications are a major component of the web ecosystem and are frequently targeted by attackers. Without proper security measures, outdated or misconfigured PHP environments are vulnerable to:

- **Unauthorized Access** — Attackers can gain entry into admin panels or backends.  
- **Data Breaches & Corruption** — Sensitive customer or business data may be stolen, altered, or destroyed.  
- **Website Defacement** — Public-facing sites can be altered to damage reputation or spread misinformation.  
- **Full Server Compromise** — Exploiting unpatched PHP vulnerabilities can give attackers complete control of the host server.  

👉 This case study underscores that upgrading PHP isn’t just a compatibility task — it’s a **critical security measure** to protect data, users, and infrastructure.

---

## 👨‍💻 Skills Demonstrated
- **System Administration:** PHP versioning, Apache config, file permissions.  
- **Troubleshooting:** Root cause analysis across server + CMS layers.  
- **Database Management:** MySQL recovery under hosting restrictions.  
- **Security Hygiene:** Eliminating EOL software vulnerabilities.  
- **Incident Response:** Structured recovery under production outage.  

---

**php-security-remediation**  
![Error Log](https://github.com/antwoinecollins/Home-Cybersecurity-Lab/blob/main/HOME%20LAB3.1.jpeg?raw=true)
---

## 🔗 Author
**Antwoine Collins**  
📌 Cybersecurity Professional | Penetration Tester | SOC Analyst | System Admin  
📅 Date: September 2025  

---

👉 This repo is built to showcase **practical incident response + system hardening** skills for **SOC, Pen Testing, and IT Security roles**.

