---
title: "Latitude.sh Breach: Unauthorized Access to Database Hits 20 Servers"
date: "2026-12-10"
image: "/assets/images/latitude-sh-breach-database-20-servers.jpg"
---

Latitude.sh, a global cloud infrastructure provider that offers bare‑metal (physical) servers, virtual machines and Kubernetes services, confirmed a cyber‑attack that disrupted its management platform and gave attackers access to a back‑office database containing customer information. The breach was disclosed in an update on 9 December 2026; of roughly 13 000 customer servers examined, unauthorised access was found on 20 physical servers, and five of those were fully compromised. The method the attackers used to gain entry has not been disclosed.

## What happened  
Latitude.sh reported that forensic investigators identified unauthorised activity on a back‑office database that stores customer data. The breach affected a small subset of its customers – 20 physical servers showed signs of unauthorised access, with five confirmed as compromised. A further review of about 3 000 additional servers is still underway, meaning more affected accounts could be discovered.  

Megaport, the Australian technology group that acquired Latitude.sh in November 2025 for US$300 million, filed an ASX notice to shareholders and told the Australian Cyber Security Centre (ACSC) about the incident. Megaport said its core network services remain separate from Latitude.sh and are not impacted. As a precaution, it reset all user authentication keys and credentials, suspended API (application programming interface – the software bridge customers use to control their resources) and virtual‑machine access, and enhanced internal monitoring. By 05:47 UTC on 9 December, the API and customer portal were back online with limited functionality, though restoration of the affected virtual machines had not yet begun.

## How it happened  
Latitude.sh has not disclosed the specific technique the attackers used to reach the back‑office database. No information about a vulnerability, mis‑configuration, phishing or stolen credentials has been released, and no threat actor has claimed responsibility.

## The lesson for every business  
When a breach stems from an unknown entry point, the safest defence is a layered security approach that includes strong, regularly‑changed passwords, multi‑factor authentication (MFA) and continuous monitoring of privileged accounts. Even if an attacker bypasses one control, other safeguards can limit the damage.

## What to do this week  

- **Reset all privileged credentials** – change root (administrator) passwords on servers and any cloud‑service accounts.  
- **Review and prune SSH keys** – SSH (Secure Shell) keys grant remote access; remove any that are unknown or no longer needed.  
- **Rotate secrets** – replace API keys, certificates and other stored credentials with fresh values.  
- **Enable multi‑factor authentication** for all accounts that support it, especially admin and API users.  
- **Activate logging and alerts** on critical systems to detect unauthorised log‑ins or unusual activity.  
- **Back up essential data** and verify that backups are intact and can be restored without the compromised environment.

## Where to get help  
- Australian Cyber Security Centre (ACSC) – guidance and incident‑reporting at cyber.gov.au.  
- ReportCyber – Australia’s national cyber‑crime reporting portal.  
- Office of the Australian Information Commissioner (OAIC) – advice on data‑breach notifications.  
- Your cloud provider’s security documentation – many vendors publish step‑by‑step hardening guides.  

For a free password health‑check, call CyberSurf on 0400 886 063.

---

*Source: [Bare metal host Latitude.sh breach led to customer server hacks](https://www.bleepingcomputer.com/news/security/bare-metal-host-latitudesh-breach-led-to-customer-server-hacks/). Written in CyberSurf's own words for Australian small businesses.*