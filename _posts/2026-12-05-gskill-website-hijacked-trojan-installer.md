---
title: "G.SKILL Breach: Website Hijacked to Distribute Trojanized Installer"
date: "2026-12-05"
image: "/assets/images/gskill-website-hijacked-trojan-installer.jpg"
---

G.SKILL’s official website (gskill.com) was compromised on Friday, with threat actors altering software‑download links so they point to a separate domain (gskill.cfd). The altered links deliver a malicious installer that creates a backdoor on Windows computers.

## What happened  
BleepingComputer received a tip that the download buttons on G.SKILL’s site no longer delivered the legitimate lighting‑control utility but instead redirected users to an external server in Hungary (IP 91.219.238.66). The redirected files are ZIP archives that contain an unsigned MSI installer. When run, the installer places a folder called **TechMaxliteTechSoft** on the PC and automatically launches the program.  

Security researchers confirmed the installer is a trojan. It disguises itself as G.SKILL’s “Trident Z Lighting Control” software but actually uses a signed executable from Twake Desktop, a legitimate cloud‑file‑sync application. The malicious code replaces a JavaScript file inside Twake’s resources, allowing the attackers to run their own code whenever Twake.exe starts.  

Once active, the malware registers itself to start each time the user logs into Windows, generates a unique identifier for the infected machine, and contacts a command‑and‑control (C2) server at **privatel11ayer.com**. It sends the computer name, Windows username, the generated identifier and a campaign tag (“gskill03”). Every three minutes the malware checks the C2 server for new commands, which can include additional payloads or remote execution of JavaScript.  

At present G.SKILL has not responded to inquiries, and the company has not disclosed when the breach occurred or how many users may have downloaded the malicious files.  

## How it happened  
The incident was caused by a website compromise that let attackers change the URLs behind the software‑download buttons. By pointing visitors to an external domain they controlled, the attackers were able to serve a trojanised installer. No further technical details about the initial intrusion (e.g., stolen credentials, vulnerable CMS) have been released.  

## The lesson for every business  
Control the source of any software you install. Even trusted brands can be targeted, and a compromised website can turn a routine download into a malware infection. Verifying the authenticity of download links and using reputable distribution channels are fundamental safeguards against this type of attack.  

## What to do this week  

- **Stop using the G.SKILL download page** until the company confirms it is safe.  
- **If you installed the lighting‑control software**, treat the machine as compromised: disconnect it from the internet, run a full anti‑malware scan, and consider a clean Windows reinstall.  
- **Change all passwords** from a known‑good device, especially for accounts that use the same credentials on the affected PC.  
- **Enable multi‑factor authentication (MFA)** on any online services that support it; MFA blocks attackers even if passwords are stolen.  
- **Back up critical data** to an offline or cloud location you control, so a clean reinstall does not result in data loss.  
- **Verify software signatures**: right‑click the installer, view its properties and check that the publisher is the expected vendor and that the file is digitally signed.  

## Where to get help  

- Australian Cyber Security Centre (ACSC) – cyber.gov.au for advice on handling compromised devices.  
- ReportCyber – reportcyber.gov.au to notify authorities of the incident.  
- Your antivirus or endpoint‑protection vendor for on‑demand scanning and remediation tools.  
- G.SKILL’s own support channels for official statements and clean download links once they are available.  

If you need a quick check of your password health, call CyberSurf on **0400 886 063** for a free Password Check‑Up.

---

*Source: [G.SKILL website hacked to distribute malware in software downloads](https://www.bleepingcomputer.com/news/security/gskill-website-hacked-to-distribute-malware-in-software-downloads/). Written in CyberSurf's own words for Australian small businesses.*