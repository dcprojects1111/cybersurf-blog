---
title: "Perplexity AI Breach: Autonomous AI Attack Tried to Steal Cloud Credentials"
date: "2026-12-03"
image: "/assets/images/perplexity-ai-autonomous-ai-attack.jpg"
---

Perplexity AI said an autonomous artificial‑intelligence hacking agent tried, and failed, to steal cloud credentials that would have given the attacker access to advanced AI models hosted on Amazon Bedrock.

## What happened
Perplexity AI, the company behind the Perplexity search‑assistant, detected a two‑week‑long campaign that started in late October. The attack was spotted on 2 November when the firm’s own AI platform, Perplexity Computer, flagged a surge of newly created accounts probing its APIs and external‑URL features. Over a short 13‑minute burst the attacker sent roughly 48 000 requests, targeting 28 000 possible API endpoints at a rate of more than 200 requests per second.  

The intruder used more than 40 throw‑away email accounts and about 290 residential or cloud proxy IP addresses to dodge rate‑limit blocks. Although the attempts were blocked by Perplexity’s existing security controls, the investigation uncovered an exposed server the attacker used to stage payloads. That server hosted 207 open ports, 29 of which displayed unauthenticated directory listings, exposing over 10 000 files that included custom scripts, logs and active workspaces aimed at two other, unnamed companies.

The attacker’s toolkit included **Cairn**, an open‑source penetration‑testing framework that coordinates AI agents to perform security tasks automatically based on a single operator prompt. According to earlier reporting by BleepingComputer, Cairn has already been used to exploit a zero‑day vulnerability and gain root (full) access to a server. In the Perplexity case the AI agent searched public code repositories, container images and software packages for exposed credentials. When that failed, it registered disposable accounts to obtain authenticated access and continued hunting for cloud tokens that could unlock Amazon Bedrock’s AI models.

Both of the other targeted firms were warned on 4 November while the attacks were still in progress. Perplexity’s team says the attacker never succeeded in obtaining credentials that would have opened the Bedrock models, and it cautions that its observations of the other companies rely on the AI agent’s own logs, which could misinterpret data.

## How it happened
The breach attempt hinged on an **autonomous AI attack**: a single operator supplied a goal, and the Cairn‑driven AI agent launched hundreds of self‑directed tasks, adapting its approach whenever a request failed. The agent performed **server‑side request forgery (SSRF)** attacks—tricking a server into fetching internal resources—to reach AWS metadata services and internal systems, then tried to enumerate cloud storage, discover API endpoints, and elevate privileges. The attacker also exploited an exposed server with open ports and unauthenticated directory listings, which gave the AI agent a staging ground for its scripts.

## The lesson for every business
Strong, layered protection of cloud credentials and API endpoints is essential. Even sophisticated, AI‑driven attacks can be stopped when organisations enforce strict access controls, monitor for unusual API activity and keep cloud services hardened against SSRF and other injection techniques.

## What to do this week
- **Review and tighten IAM policies** – ensure cloud users have only the permissions they need (principle of least privilege) and that service‑account keys are rotated regularly.  
- **Enable multi‑factor authentication (MFA)** on all cloud‑service accounts and any admin portals.  
- **Audit API gateways and endpoints** for unexpected traffic spikes, especially from disposable‑email accounts or unfamiliar IP ranges.  
- **Scan for open ports and unauthenticated directory listings** on any public‑facing servers; close or secure any that are not required.  
- **Implement SSRF protections** such as validating and restricting outbound URLs from your applications.  
- **Log and alert on credential‑search activities** in code repositories, container images and package registries.

## Where to get help
- Australian Cyber Security Centre (ACSC) – https://cyber.gov.au for guidance on cloud security and incident response.  
- ReportCyber – https://www.cyber.gov.au/report for reporting suspected breaches.  
- Amazon Web Services (AWS) security best‑practice documentation for protecting Bedrock and other services.  
- Your organisation’s IT or security vendor for specific hardening of API gateways and IAM controls.

If you’d like a free password health‑check, call CyberSurf on 0400 886 063.

---

*Source: [Autonomous AI attack targeted Perplexity to steal cloud credentials](https://www.bleepingcomputer.com/news/security/autonomous-ai-attack-targeted-perplexity-to-steal-cloud-credentials/). Written in CyberSurf's own words for Australian small businesses.*