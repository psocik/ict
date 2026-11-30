---
title: Microsoft Store App Found Delivering Vinci RAT Capable of Remote System Control
date: 2026-11-27
categories: [CYBERSECURITY]
tags: [MICROSOFT,MALWARE,CYBERSECURITY,VINCI-RAT]
---

## Microsoft Store App Found Delivering Vinci RAT Capable of Remote System Control

Cybersecurity researchers have disclosed details of a cyber attack in which a threat actor leveraged a Microsoft Store application to deliver a remote access trojan (RAT) called **Vinci RAT**. 🚨 The intrusion, according to eSentire, begins with a redirection to a bogus site for a sniping tool ("snipp.codes-team[.]com"), from where a Microsoft-signed installer called **"Snipping-Tool.exe"** is downloaded. Executing the binary leads to the installation of **Setup Assistant**, an Electron-based application published on the Microsoft Store by ETPS Ltd.

The application was heavily obfuscated, maintained communication with C2 (command-and-control) infrastructure, monitored the victim's Downloads folder, and supported execution of C2-supplied PowerShell and JavaScript. Once installed, Setup Assistant acts as a backdoor and is designed to run obfuscated JavaScript that allows it to contact the C2 server at **"setup[-]assistant[.]co[m]"** and retrieve arbitrary PowerShell or JavaScript code, ultimately resulting in the deployment of the RAT by means of a stager.

### Features of Vinci RAT

Vinci RAT is equipped to:
- Fingerprint the host
- Enumerate installed security tools
- Facilitate remote and reverse shell access
- Deliver files
- Execute shellcode, DLL, EXE, and PowerShell payloads

The arbitrary PowerShell or JavaScript execution is triggered by monitoring for file names in the victim's Downloads directory by matching them against a predefined list specified in a C2-retrieved configuration (e.g., **"MSTeamsSetup.exe"** and **"Reader_install.exe"**). If a match is found, it sends an HTTP POST request to the C2 server and executes the response.

The C2 server can also initiate an update action via the URL **"setup[-]assistant[.]co[m]/api/update-status?device=&lt; victim_id>"**.

### Stager Functionality

The Vinci RAT stager is responsible for running a PowerShell command that disables the Windows Antimalware Scan Interface (AMSI), generates a unique victim identifier, establishes communication with a C2 server (**"monkeysholder[.]inf[o]/api.php"**), sets up persistence via a scheduled task that runs every 10 minutes, and downloads the RAT payload.

Further analysis of the root domain **"codes[-]team[.]com"** has identified additional sub-domains that suggest that the threat actors are spoofing software download pages for legitimate applications like Microsoft Teams and Roblox, including:
- **roblx[.]codes[-]team[.]com**
- **teams[.]codes[-]team[.]com**
- **teamsmac[.]codes[-]team[.]com**
- **teams[-]bing.codes[-]team[.]com**

As of writing, Setup Assistant is no longer accessible on Microsoft Software. It was first released on **June 1, 2026**, while the **"codes[-]team[.]com"** domain was registered in late March 2026. It remains unclear whether the threat actors themselves took down the app in response to the public disclosure or whether Microsoft removed it, as eSentire noted that the tech giant had failed to take action despite reporting the app through its abuse form on **November 10, 2026**, responding that it was **"not a violation of our terms."**

The campaign highlights how attackers are combining search-engine redirection, fake software download pages, obfuscated Electron applications, and trusted software distribution channels to gain persistent access to victim environments. 🔍

[Read full article](https://thehackernews.com/2026/11/microsoft-store-app-found-delivering.html)