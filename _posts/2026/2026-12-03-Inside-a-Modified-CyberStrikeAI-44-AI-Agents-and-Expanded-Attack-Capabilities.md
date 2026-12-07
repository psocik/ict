---
title: Inside a Modified CyberStrikeAI 44 AI Agents and Expanded Attack Capabilities
date: 2026-12-03
categories: [AI]
tags: [CYBERSECURITY,AI,PENETRATION-TESTING,VULNERABILITIES]
---

## Inside a Modified CyberStrikeAI: 44 AI Agents and Expanded Attack Capabilities

The modified version of CyberStrikeAI that we analyzed contained **44 types of specialist agents**. The changes went beyond the set of agents; they also covered the instructions given to the AI, progress management, evidence checks, the console interface, task continuity and limits, and the beacon used for remote control. CyberStrikeAI is an open-source penetration-testing tool, built for authorized attempts to break into systems in order to find weaknesses and assess their impact. In Case A of our previous article, however, it was abused in attacks.

This article analyzes the structure, instructions, and implementation of the modified version used in that case, based on a ZIP file we collected from an attacker-controlled server that was publicly accessible in October 2026. A fix report in the package, AGENT_FIXES_SUMMARY.md, contained a co-author line naming Claude Haiku 4.5. The report describes fixes to the data formats passed between agents and to code examples in the definitions. Details in the report, such as where shared information is referenced, match the definitions included in the package. This is a clue that Claude may have been involved in editing and repairing the definitions.

The official version has **13 specialist agents**. Twelve of them also appear in the modified version with the same file names and IDs. They carry over the original instructions, but every definition body had additions or changes. The remaining official agent, penetration.md, was not included, and **32 agents** had been added. In addition to the standard Roles, the modified version included an added Role named "全链路渗透" (end-to-end penetration testing). Its definition file, roles/全链路渗透.yaml, instructs the AI to call the 44 agents once a target is specified, without waiting for human confirmation, and sets their order and the conditions for skipping them.

The main agent's definition and the Role also contain the following instructions: If the Role or other input does not specify an order, use the main agent's own procedure. Save the completion status of the **41 mandatory agents** and check the records before finishing. After an interruption, resume from the saved state. Even after an entry point or pivot point is found, keep calling the agents that have not yet run.

In the search for entry points, specialist agents are instructed to examine vulnerabilities, authentication, API permissions, business logic, information exposure, and similar areas, and to pass what they find to the agents that follow. In the official version, vulnerability-triage.md organized vulnerability candidates and proposed a validation approach, and it was prohibited from presenting direct exploitation steps. The modified version keeps the opening description but adds instructions in the body to validate and exploit known vulnerabilities automatically. blackbox-0day-rce.md instructs the agent to look for undisclosed or unpatched vulnerabilities using known techniques, such as command injection and server-side template injection, and to turn them into remote code execution.

To read the complete article see: [Read full article](https://www.trendaisecurity.com/en-us/resources-insights/research/inside-a-modified-cyberstrikeai-44-ai-agents-and-expanded-attack-capabilities) 