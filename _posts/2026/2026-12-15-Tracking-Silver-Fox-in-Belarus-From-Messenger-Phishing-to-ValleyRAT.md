---
title: Tracking Silver Fox in Belarus From Messenger Phishing to ValleyRAT
date: 2026-12-15
categories: [CYBERSECURITY]
tags: [SILVER FOX,BELARUS,VALLEYRAT,PHISHING,CYBERSECURITY]
---

## Tracking Silver Fox in Belarus: From Messenger Phishing to ValleyRAT

In October 2026, while monitoring active threat groups, we spotted a suspicious infection chain: phishing over Telegram followed by the deployment of **ValleyRAT**, a remote access Trojan typically linked to the Silver Fox group. What stands out is where the victim is located. Earlier Silver Fox campaigns hit several Asian countries and Russia; this time, the victim was in **Belarus**.  

The infection starts with a phishing message on Telegram. The message contains a ZIP archive with a malicious shortcut (LNK) file. When opened, the shortcut runs an obfuscated PowerShell command that kicks off the first stage of the infection. The initial payload then gains persistence in the compromised system and starts a multi-stage download process that ends with ValleyRAT being deployed.  

In the case we investigated, the infection began when the victim opened a malicious archive received on Telegram, named "срочный заказ на закупку.zip" ("urgent purchase order.zip"). The archive contained a malicious LNK file that, when opened, runs obfuscated PowerShell code to download and install the initial payload. The PowerShell code downloads the malicious archive **Yonhu-55.zip** from the C2 server at **82[.]23.246[.]75**, extracts it to `$env:APPDATA\Adobe\`, and runs these executables: **chgport.exe** and **vmtoolsd.exe**.  

The attackers use **chgport.exe** to sideload the malicious **LoggerCollector.dll** module (MD5 C49E92F2C497DF4D60E9C20077A0124A), a malicious module that loads shellcode from the **BBC.bin** file and executes it in memory. Meanwhile, **vmtoolsd.exe** is used to sideload the malicious **gmodule-2.0.dll** (MD5 BAE3B3B21B3BC5D97D8EC37E2D897379), which sets up persistence for **LoggerCollector.dll** by adding **chgport.exe** to autorun.  

When **chgport.exe** runs, it loads **LoggerCollector.dll** into memory. The library then loads shellcode from **BBC.bin**, decrypts it using XOR with the key **0x14**, and injects it into **rundll32.exe** through process hollowing. When executed, the shellcode first resolves API functions from **Ntdll.dll** and **Ws2_32.dll** by hash, then connects to **137[.]220.155[.]23** on port **8088**. The shellcode sends a short handshake request **32\0** to the C2 server and then downloads exactly **307,214 bytes** of data. It skips the first **14 bytes**, XOR-decrypts the rest with the key **0x9d**, and runs the result. Once decrypted, the data turns out to be second-stage shellcode.  

The payload downloaded from the C2 server is a shellcode with an embedded PE file. The shellcode extracts and loads this PE file. In our case, the file was **myABC.dll**, the initial ValleyRAT module. **myABC.dll** downloads shellcode from a remote server and runs it; the shellcode contains an executable named **myDCB.dll**. This is the main module of ValleyRAT, an espionage backdoor. Its capabilities match previously documented versions of ValleyRAT, with no significant differences, including collecting system information, communicating with the C2 server, taking screenshots, and deleting Telegram, QQ, and browser data.  

We identified the following IP addresses controlled by the attackers: **82[.]23.246[.]75** (Singapore) and **134[.]122.128[.]145** (Japan) for initial payload delivery; and **137[.]220.155[.]23** (Hong Kong) and **134.122.130[.]202** (Japan) as ValleyRAT C2 servers.  

This activity is another example of ValleyRAT being deployed through a multi-stage infection chain. ValleyRAT is used by multiple groups, but several aspects of this particular activity match previously reported Silver Fox operations, so we attribute it to Silver Fox with medium confidence. The choice of victim is notable. Silver Fox mainly targets Asian countries, and we have previously reported on its campaigns against Russia. This time, the target was an organization in Belarus, which may signal that the attackers' interests are shifting toward Eastern Europe.  

[Read full article](https://securelist.com/tr/valleyrat-targets-belarus/122281/)  
