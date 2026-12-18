---
title: Trading Trouble Ghostbroker Roots Android Devices and Darkswordbroker Targets iOS
date: 2026-12-17
categories: [CYBERSECURITY]
tags: [GHOSTBROKER,DARKSWORDBROKER,MALWARE,ANDROID,IOS]
---

## Trading Trouble: Ghostbroker Roots Android Devices and Darkswordbroker Targets iOS

🚨 **ESET researchers have uncovered two new mobile malware families**: GhostBroker for Android and DarkSwordBroker for iOS, while investigating the fraudulent online investment platform, AuroraEx. 

### GhostBroker: Android Malware
GhostBroker is bundled with **133 exploit profiles** targeting various device models and firmware builds. After successfully exploiting the kernel, it gains root privileges, allowing it to access sensitive functionalities without user interaction. 

This malware misuses legitimate tools such as **scrcpy** to live-stream the victim's screen and a modified version of the open-source **vitRemote** project to remotely control the device. It exploits two local privilege escalation vulnerabilities: **CVE-2026-43499 (GhostLock)** and **CVE-2026-43284 (Dirty Frag)**. Notably, GhostBroker is the first documented Android malware to target GhostLock. 

### DarkSwordBroker: iOS Malware
DarkSwordBroker masquerades as a free VPN app named **AuraTunnel**. It aims to collect keychain data after kernel exploitation and targets over **150 cryptocurrency wallet apps**. Both malware families utilize recent exploitation research, with GhostBroker being distributed before the November 2026 Android Security Bulletin. 

### Financial Motivation
The campaign appears to be financially motivated, with GhostBroker's distribution starting at the end of October 2026. AuroraEx is believed to be part of a fraudulent cryptocurrency investment scheme known as **pig butchering**. These malicious apps could allow threat actors to access funds beyond those deposited into the fraudulent platform. 

The Android app has never been available on Google Play, detected by ESET as **Android/GhostBroker**. 

For more details, [Read full article](https://www.eset.com/blog/en/research/trading-trouble-ghostbroker-roots-android-devices-darkswordbroker-targets-ios/)!