---
title: RMM Abuse Threat Hunting
date: 2026-12-29
categories: [CYBERSECURITY]
tags: [RMM,MALWARE,CYBERCRIME,ESPIONAGE,THREAT_HUNTING]
---

## RMM Abuse Threat Hunting 🚀

**Source:** Unit42  
**Date Published:** December 29, 2026  

Across campaigns ranging from financially motivated cybercrime to espionage, we have observed attackers deploying remote monitoring and management (RMM) clients to obtain the same control as a remote access Trojan (RAT). An RMM tool is legitimate for authorized use. It is signed by a reputable vendor, its traffic is typically allowed by organizations, and it behaves the same way whether operated by an IT team or an attacker. This makes abuse with RMMs difficult to detect in practice, but a consistent analytical method we have developed allows defenders to tell the two apart.

First, we investigated an active, financially motivated campaign, tracked as CL-CRI-1313. The attackers behind this cluster of activity distribute trojanized downloads of popular software that silently install a rogue RMM client. The attackers used a rogue RMM client to deploy Digger, a previously unknown RAT that manages cryptominers and steals credentials. In a second intrusion, we identified an activity cluster tracked as CL-UNK-1332 where attackers compromised a government web server in Southeast Asia and installed an RMM client as a fallback channel into the network.

To identify malicious misuse of legitimate RMM software, we analyzed our telemetry using a four-layer model: Context, Delivery, Hiding, and Impact. An isolated anomaly on one layer is common, but simultaneous anomalies on multiple layers rarely are. Our model helps to reveal, correlate, and assess these layered threats.

Since January 2026, the attackers behind CL-CRI-1313 have been operating a fake-download scheme that has infected hundreds of victims globally, to deploy a previously unknown mining-focused RAT we named Digger. The attackers misused RMM clients extensively for persistence and payload deployment. The attackers operate more than 100 look-alike domains impersonating about 40 popular utilities.

While hunting for suspicious RMM activity, we identified a recurring pattern: a rogue ScreenConnect client masquerading as Microsoft Visual C++ runtime tools dropping ZIP archives into temporary directories. The MSI installs a genuine ScreenConnect client configured for the attacker's relays. The installation is disguised as a Microsoft component by using a folder such as C:\Program Files (x86)\Microsoft Visual C++ 2017\ and registering its service under a name that resembles a Visual C++ version number, such as 14.16.27012.6.

The RMM client binary also carries the operator's configuration inside its Authenticode signature block. This technique, known as Authenticode stuffing, retains a vendor signature while carrying the attacker's settings. This code allows the attackers to silently set up a connection to their command-and-control server over ScreenConnect, while keeping the RMM client's signature and validity. Shortly after each new connection, the operator pushes a two-step PowerShell script through ScreenConnect. The first step weakens the host's defenses and adds persistence through a Run key and a scheduled task. The second step downloads the payload and launches it through a one-time scheduled task.

To read the complete article see: [Read full article](https://unit42.paloaltonetworks.com/rmm-abuse-threat-hunting/)  
