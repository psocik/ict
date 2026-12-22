---
title: Suspected Silver Fox Hackers Target Belarus With ValleyRAT in Telegram Phishing Attacks
date: 2026-12-21
categories: [CYBERSECURITY]
tags: [SILVER FOX,BELARUS,PHISHING,VALLEYRAT,MALWARE]
---

## Suspected Silver Fox Hackers Target Belarus With ValleyRAT in Telegram Phishing Attacks

A threat actor known for primarily attacking Asian countries and Russia has been observed targeting Belarus, suggesting a possible expansion of the group's victimology footprint. The activity, observed by Russian security vendor Kaspersky in October 2026, involves the deployment of **ValleyRAT** (aka Winos 4.0), a remote access trojan (RAT) with broader information gathering capabilities. This activity has been attributed to a Chinese hacking group called **Silver Fox** with medium confidence. 🚨

The latest attack begins with a phishing message on Telegram, which contains a ZIP archive with a malicious Windows shortcut (LNK) file. Once launched, the LNK file runs an obfuscated PowerShell command to trigger a multi-stage sequence that ends with the deployment of ValleyRAT. It's worth noting that Silver Fox has been previously observed approaching victims through Telegram, WeChat, QQ, and WhatsApp to deliver malicious payloads.

The ZIP file uses a purchase order lure to get the victim to unpack the archive. The PowerShell command downloads another ZIP archive ("Yonhu-55.zip") from an external server ("82.23.246[.]75"), extracts its contents, and runs two executables. These include **chgport.exe**, a legitimate component of Tonghuashun software that's used to sideload **LoggerCollector.dll**, and **LoggerCollector.dll**, which loads shellcode from **BBC.bin** and runs it in memory. Furthermore, BBC.bin contains encrypted shellcode that downloads ValleyRAT ("myABC.dll") from "137.220.155[.]23" and executes it.

"MyABC.dll" is an Online module that's responsible for loading the core component of ValleyRAT, called **Login** ("myDCB.dll"), from the remote server. The malware is equipped to collect sensitive data, run commands, retrieve additional modules, take screenshots, and delete Telegram, QQ, and browser data. The malware contains no functions designed to target or collect data from region-specific applications, indicating that the operators are using it as is without any modifications or adapting it to specific regions.

Kaspersky noted, "Interestingly, we found a similar infection chain on victim hosts in China, though we saw no Telegram phishing in those cases. This suggests the same multi-stage loading scheme may be used across regions and with different initial access vectors." 🔍

[Read full article](https://thehackernews.com/2026/12/suspected-silver-fox-hackers-target.html)