---
title: ShadowWraith & FrostyMorph Reverse Engineering Secret Blizzard's .NET Arsenal
date: 2026-12-11
categories: [CYBERSECURITY]
tags: [SHADOWWRAITH,FROSTYMORPH,BLIZZARD,MALWARE,ESPIONAGE]
---

## ShadowWraith & FrostyMorph: Reverse Engineering Secret Blizzard's .NET Arsenal

According to the report, the Russian state actor **Secret Blizzard** extensively uses sophisticated custom .NET-based espionage frameworks that incorporate modular architectures, layered communications, and custom obfuscation to maintain persistence and increase the complexity of analysis and detection. 🚀  

The researchers analyzed Secret Blizzard's .NET malware tooling, including the backdoor **ShadowWraith**, the multi-component framework **FrostyStash** (also known as STOCKSTAY), and a custom obfuscator dubbed **FrostyMorph** (also known as K1MORPHER). ShadowWraith is used by **Storm-2453**, who Microsoft assesses with moderate confidence is a sub-cluster of Secret Blizzard that mainly focuses on networks in Asia and the Middle East. FrostyStash, meanwhile, is used by Secret Blizzard's **Kazuar** sub-cluster, which primarily targets networks in Europe, Asia, and South America. Both sub-clusters actively target networks in **Ukraine**, where a significant portion of Secret Blizzard's current operations are concentrated.  

### ShadowWraith Overview  
ShadowWraith is a 64-bit Windows executable written in .NET designed for flexibility and stealth. This multi-stage backdoor is capable of dynamically compiling and executing .NET source code, making it a highly adaptable tool for espionage and command-and-control (C2) operations. For the technical deep dive, the researchers focused on the sample with the SHA-256 **c215f5a83d31fcf0e4c09866676c553a934c0885aed6914c41cbce9b56bc7f16**.  

ShadowWraith uses dynamic in-memory compilation to execute operator-supplied .NET code in two ways: on-demand execution and persistent module loading. Upon execution, ShadowWraith either reads an XML configuration file from a predefined path or uses an embedded encrypted configuration. The embedded configuration is decrypted through AES using the .NET AesCryptoServiceProvider with default settings. For the key and salt, hard-coded values are used. Each configuration contains multiple C2 entries in a single config. Furthermore, each C2 request is protected through two layers of protection: a general cryptographic layer and a C2-specific layer.  

### FrostyStash Framework  
FrostyStash is a .NET-based multi-component framework consisting of a network, system, and bridge component. Each component encapsulates a distinct part of the backdoor's functionality and communicates with the other components through the bridge over inter-process communication. In FrostyStash's case, certain components such as the network component appear less suspicious because they contain only a limited subset of the backdoor's functionality.  

Google Threat Intelligence Group first publicly exposed this malware in June 2026. The analysis focuses on the samples with the SHA-256 hashes **2af7b513c05e76d7da5f75bb0a223c894a706c99ef2c2ddfe4eae542f95a08e0** for the bridge component, **dfd5cb91d06b9649d4cab500343af80ad1144a9e46641cc406f43dd169003c22** for the network component, and **e1d16fb635060d23e889b0617d77f0cf06d00cc19b43a2c8b5ac53ac027ac722** for the system component. FrostyStash separates its core functions across three cooperating processes: the bridge, network, and system components. The bridge is the central coordinator. It loads the configuration, maintains shared state in an SQLite database, and directs the other two components through local messages.

[Read full article](https://www.microsoft.com/en-us/security/blog/2026/12/11/shadowwraith-frostymorph-reverse-engineering-secret-blizzards-net-arsenal/) 