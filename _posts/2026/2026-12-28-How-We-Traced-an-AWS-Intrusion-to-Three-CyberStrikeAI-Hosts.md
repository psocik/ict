---
title: How We Traced an AWS Intrusion to Three CyberStrikeAI Hosts
date: 2026-12-28
categories: [CYBERSECURITY]
tags: [AWS,CYBERSECURITY,INTRUSION,CYBERSTRIKEAI]
---

## How We Traced an AWS Intrusion to Three CyberStrikeAI Hosts

**Source:** Elastic Security Labs  
**Date Published:** December 28, 2026  

Elastic Threat Command has followed up its earlier report on an AWS intrusion in which tooling fired **56 AWS API calls in 141 milliseconds**. The starting point was a single IP, `43.240.29.11`, reported for enumerating EC2 user data. It led researchers to three Hong Kong hosts in `43.240.29.0/24` (AS133199, SonderCloud Limited) running agentic offensive frameworks.

The hosts ran **CyberStrikeAI**, a Go red-team platform; **ARTEX**, whose original repository was removed in October and which was the subject of an FBI FLASH on November 13; and **PentAGI**, which runs autonomous pentest agents in Docker sandboxes. Two custom Chinese-language LLM chat interfaces were also found. CyberStrikeAI bundles an optional **Pacu integration** whose EC2 user-data module matches the requests seen, although Elastic notes the calls alone don't identify the tool.

To link the hosts, Elastic set aside framework defaults such as self-signed certificate issuers and JARM values. It pivoted instead on shared SSH key fingerprints, a certificate hash seen on four hosts, matching HTML hashes, **49 shared passive DNS domains**, and four domains registered within the same second in October 2025.

Elastic is clear about the limits. The banners show the consoles were live, but not which one sent the AWS requests or how many accounts were affected. It also warns that these open-source frameworks are effective in the hands of skilled and less experienced operators alike.

[Read full article](https://www.elastic.co/security-labs/threat-command/cyberstrikeai-aws-intrusion-infrastructure)