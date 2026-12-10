---
title: Caspian Raven Targets Energy and Defense Across the Caucasus
date: 2026-12-09
categories: [CYBERSECURITY]
tags: [CASPIAN,RAVEN,CYBER,ESPIONAGE,ENERGY,DEFENSE]
---

## Caspian Raven Targets Energy and Defense Across the Caucasus

According to Check Point Research, **Caspian Raven** conducts cyber espionage against government entities and organizations in the energy, defense, and aviation sectors. The activity focuses on the broader Caspian region, with observed targets in Armenia, Kazakhstan, Uzbekistan, Türkiye, Georgia, and Azerbaijan. 🚀  

Caspian Raven uses reverse SSH tunnels to gain interactive remote access to targeted machines and later deploys Cloudflare Tunnel on Windows to maintain that access. The actor also scans internal networks for SMB services. Check Point Research assesses that Caspian Raven's primary objective is to collect email from Microsoft Exchange mailboxes. The actor likely uses compromised email accounts to send follow-on phishing emails carrying malicious documents. Furthermore, the actor targets internet-facing Fortinet FortiGate firewalls and SSL VPN gateways to gain initial access to victim networks.  

We observed that Caspian Raven relies primarily on password spraying, spear-phishing, and legitimate tunneling tools. The actor targets internet-facing edge devices and Outlook Web Access servers with password spraying and uses tunnels to execute commands remotely and move laterally within compromised networks. Evidence found on Caspian Raven's virtual private servers suggests a link to a Russian-speaking operator. The timing of observed activity is consistent with Monday through Friday working hours in the UTC+3 time zone. Caspian Raven demonstrated strong operational security by routing connections through three VPS hops before accessing a target network. Some connections originated from Starlink IP ranges geolocated to Bulgaria.  

In one Caspian Raven intrusion, a spear-phishing email carried a Word document with an embedded VBA macro (MD5: 5dfa47b84bb4738e7ec7b38c9bf853bb). Forensic artifacts from affected hosts showed that they were running an Office 16.0 build released in July 2021. That build predates Microsoft's 2022 rollout of a change that blocked macros by default in documents marked as coming from the internet. Under the earlier defaults, Word could display a yellow security warning and allow the recipient to run the macro by selecting **Enable Content**.  

Once active, the macro saves a copy of the document as a template in Word's startup folder. Word loads the template each time it starts, allowing the macro to run again without the recipient reopening the attachment. A few seconds after the next Word launch, the macro builds a list of 96 hostnames resembling news outlets, including regiontoday[.]com. It then tries the hosts in sequence for roughly one minute. Each HTTP request includes the lure identifier in its headers, along with the computer name, username, screen resolution, system language, operating system version, and processor count.

[Read full article](https://research.checkpoint.com/2026/caspian-raven-targets-energy-and-defense-across-the-caucasus/) 