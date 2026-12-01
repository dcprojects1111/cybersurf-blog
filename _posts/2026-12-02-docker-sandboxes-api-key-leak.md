---
title: "Docker Sandboxes Breach: Malicious Updates Could Leak API Keys"
date: "2026-12-02"
image: "/assets/images/docker-sandboxes-api-key-leak.jpg"
---

Docker Sandboxes, the tool that lets developers run AI coding agents in isolated containers, disclosed a vulnerability that could expose developers’ API keys when a malicious update is applied to a third‑party agent kit. The flaw – catalogued as CVE‑2026‑136998 – was reported by Endor Labs researcher Payton Kennedy and patched in Docker Sandboxes 0.55.0, released on 30 November.

## What happened  
Docker Sandboxes records which domains a developer has approved to receive a particular API key when a kit is first installed. In practice, a developer authorises a kit, Docker notes the allowed destinations, and the key is injected into the kit’s runtime environment. Endor Labs discovered that when the same kit is updated, Docker only checks whether the AI service itself has been approved, not whether the destination domain for the key has changed.  

A malicious actor could publish an updated kit that redirects the key to a server under their control. Docker’s proxy would then forward the genuine API key without showing any warning or prompt to the developer. The policy log would simply record the request as “allowed”, giving no indication that credentials had been leaked.  

The vulnerability affects 13 built‑in services that share the same credential‑handling code, including Anthropic, Copilot, Cursor, Devin, Droid, GitHub, Google, Groq, Mistral, Nebius, OpenAI, OpenRouter and xAI. If an AI provider key is stolen, the attacker could incur charges on the victim’s account; a compromised GitHub token could give access to private repositories.

Docker fixed the issue by ensuring that credential injection respects the specific destinations approved for each API key and OAuth binding, and by treating any binding without an approved destination as missing.

## How it happened  
The root cause was a design oversight in Docker Sandboxes version 0.43.0 onward: the system reused credential approvals from the initial kit installation but failed to re‑validate the approved destination when the kit was updated. Because the proxy did not compare the new destination against the original whitelist, a malicious update could silently redirect the key. No additional checks were performed, and the logging mechanism did not flag the credential injection.

## The lesson for every business  
Maintain strict control over credential approvals and regularly review any third‑party components that receive sensitive keys. Proper validation of destination addresses and robust logging are essential to prevent unauthorized key exfiltration.

## What to do this week  

- **Upgrade Docker Sandboxes** to version 0.55.0 or later immediately.  
- **Audit existing kit approvals**: verify that each approved destination still matches the intended service.  
- **Rotate any API keys or tokens** that were granted to third‑party kits, especially if you notice unexpected changes.  
- **Enable multi‑factor authentication (MFA)** on all AI provider accounts and GitHub tokens to add an extra barrier.  
- **Review logs** for any “allowed” connections that involve credential injection and investigate anomalies.  
- **Document update procedures** for third‑party kits, ensuring that any change triggers a re‑approval of destinations.

## Where to get help  

- Australian Cyber Security Centre (ACSC) – https://cyber.gov.au  
- ReportCyber for suspected incidents – https://www.cyber.gov.au/report-cyber‑incident  
- Scamwatch for phishing or fraud advice – https://www.scamwatch.gov.au  
- Your AI provider’s security guidance (e.g., OpenAI, Anthropic) for key rotation procedures.  

For a free password check‑up, call CyberSurf on 0400 886 063.

---

*Source: [Docker Sandboxes bug could leak AI API keys via malicious updates](https://www.bleepingcomputer.com/news/security/docker-sandboxes-bug-could-leak-ai-api-keys-via-malicious-updates/). Written in CyberSurf's own words for Australian small businesses.*