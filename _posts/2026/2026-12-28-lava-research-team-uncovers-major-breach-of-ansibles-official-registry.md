---
title: Lava Research Team Uncovers Major Breach of Ansible's Official Registry
date: 2026-12-28
categories: [SECURITY]
tags: [ANSIBLE,BREACH,SECURITY,VULNERABILITY,LAVA]
---

## Major Breach of Ansible's Official Registry 🚨

Researchers at Lava have uncovered a significant security breach involving Ansible Galaxy, the official registry for sharing Ansible collections and roles. An attacker exploited a zero-day vulnerability to compromise the production infrastructure of Galaxy.

The attack occurred on **December 7**, and Lava discovered it on **December 26**, promptly reporting it to Red Hat Product Security the same day. On **December 28**, Red Hat acknowledged the report, and the Ansible Community team confirmed the security incident affecting Galaxy. As a precaution, Galaxy has been taken offline during the investigation.

Lava is currently withholding technical details while coordinating disclosure with Red Hat. The extent of the breach is still unclear, including whether any collections were altered. This situation poses a serious risk, as Ansible automation often operates with high privileges across servers, network devices, and storage. A tampered collection could inherit that access, leading to severe consequences.

Lava advises organizations to identify every collection pulled from Galaxy since **December 7**, including those accessed through CI/CD pipelines, mirrors, and caches. It is crucial to maintain build logs and archives, checking each against the SHA-256 checksum or signature recorded at the time of the release approval, rather than against a fresh download. If discrepancies arise that cannot be explained, treat the systems as potentially compromised and rotate the credentials that the automation could access.

For further details, you can read the complete article here: [Read full article](https://lava.security/blog/ansible-galaxy-compromise) 
