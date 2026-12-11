---
title: Nvidia GPU Driver Flaw Blamed for Breach at South Korea's NHN Cloud Gwangju Data Center
date: 2026-12-08
categories: [CYBERSECURITY]
tags: [NVIDIA,GPU,BREACH,NHN,CLOUD,CYBERSECURITY]
---

## Nvidia GPU Driver Flaw Blamed for Breach at South Korea's NHN Cloud Gwangju Data Center

🚨 South Korean cloud provider NHN Cloud has disclosed a significant breach at its Gwangju National AI Data Center. On **November 29**, external attackers exploited a vulnerability in Nvidia GPU drivers, planting malware in a container environment. This attack managed to break through container isolation and reached the hypervisor layer, with some customer virtual servers showing signs of outbound communications. However, no personal information or customer data leaks have been confirmed.

The company confirmed the incident on **December 5**, reported it to the Korea Internet & Security Agency (KISA), and issued a public notice on **December 6**. They took immediate action by blocking the attacking IPs, shutting down the affected API, isolating relay devices, and revoking potentially compromised credentials.

### Key Details of the Incident:
- The first intrusion attempt occurred around **5:25 a.m.** local time on **November 29**.
- Attackers used a specific Nvidia GPU driver vulnerability to enter the container environment and plant malware.
- Investigation records indicate that the intrusion was not confined within container isolation; traces of outbound communications were found under the compromised hypervisor.

A hypervisor is crucial software that runs on a single physical server and manages multiple virtual servers. Once compromised, all customer workloads hosted on it may be affected.

As of now, NHN Cloud has confirmed that no personal information leaks have occurred, nor has it confirmed whether customer data has leaked. After discovering the incident, NHN Cloud launched emergency response measures, including:
- Blocking the external server IP addresses used in the attack.
- Shutting down the operations-management tool API confirmed to have been compromised.
- Powering down and isolating devices acting as attack relay nodes.
- Revoking potentially leaked access credentials and applying security patches to systems.

The company is notifying affected customers individually and urging them to check communications records with the two external IP addresses: **84.32.70.155** and **66.165.226.43**. They have also opened a customer claims window and advise customers running services through the Gwangju data center to review firewall and network traffic logs after **November 29**.

NHN Cloud stated that after verifying the facts and the scope of impact, it will provide affected customers with separate guidance on follow-up handling and remediation. They are thoroughly investigating the cause and extent of the damage and are committed to improving their security systems to prevent similar issues in the future.

Notably, NHN Cloud's disclosure is the first in this wave of South Korean cyberattacks to point directly to an Nvidia GPU driver vulnerability.

[Read full article](https://finance.biggo.com/news/0b63e2d5-56de-4c37-8558-2b709a8297b5)