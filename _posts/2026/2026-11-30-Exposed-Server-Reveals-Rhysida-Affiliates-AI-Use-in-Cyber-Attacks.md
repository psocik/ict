---
title: Exposed Server Reveals Rhysida Affiliate's AI Use in Cyber-Attacks
date: 2026-11-30
categories: [CYBERSECURITY]
tags: [RHYSIDA,AI,CYBER-ATTACKS,RANSOMWARE,SECURITY]
---

## Exposed Server Reveals Rhysida Affiliate's AI Use in Cyber-Attacks

An exposed staging server belonging to an affiliate of the Rhysida ransomware group has revealed an extensive part of the operator's attacking infrastructure. The server, discovered by CloudSEK security researchers, also unveiled the use of **OpenCode**, an open-source AI coding agent, to run parts of the operation. Victims of this affiliate are located across Brazil, Europe, India, Indonesia, and the US. According to CloudSEK, their Threat Research and Information Analytics Division (CloudSEK TRIAD) published these findings on November 29, identifying the exposed open directory.

This asset revealed many elements of the infrastructure used by the operator, including custom command-and-control (C2) tools and environment, mass-exploitation tooling, Rhysida-branded encryptor builds, the **CriticalBreachDetected.pdf** ransom note, and operating notes written in Russian. The investigation showed some typical techniques used by the affiliate. These include a custom C2 framework called **Athena** that disguises encrypted tasking as routine web asset requests, the systematic targeting of victim organizations' backups before encryption, and the exploitation of a single Metabase flaw (CVE-2026-72898) that gave the operator administrator access to business databases across multiple countries. The affiliate also engaged in large-scale exploitation and password-spraying campaigns run in parallel. The researchers also found data stolen from targeted organizations in the education and healthcare sectors, which includes identity documents, banking details, subscriber credentials, API tokens, and internal network documentation.

CloudSEK researchers identified the extensive use of AI coding agents to support ransomware operations, particularly for reconnaissance, tooling, and maintaining operational continuity. The affiliate leveraged OpenCode's local session data, saved outputs, and project files to preserve context across agent sessions. The findings also highlighted a division of labor in which AI agents handle operational tasks while human operators retain control over targeting, scope, and sensitive actions.

Rhysida is a ransomware-as-a-service (RaaS) operation that emerged in May 2023 and has targeted organizations worldwide. While the group has a strong focus on US-based victims (42% of overall claimed victims), it has targeted a multitude of organizations across other geographies, including several high-profile attacks like those against the British Library in 2023 and the Berlin city administration in 2026.

[Read full article](https://www.infosecurity-magazine.com/news/exposed-server-reveals-rhysida/)  🚀