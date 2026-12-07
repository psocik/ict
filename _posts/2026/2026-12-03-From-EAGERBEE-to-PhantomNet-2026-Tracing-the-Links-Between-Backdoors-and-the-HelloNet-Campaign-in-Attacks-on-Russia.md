---
title: From EAGERBEE to PhantomNet 2026 - Tracing the Links Between Backdoors and the HelloNet Campaign in Attacks on Russia
date: 2026-12-03
categories: [CYBERSECURITY]
tags: [EAGERBEE,PHANTOMNET,HELLONET,CYBERSECURITY,BACKDOORS]
---

## From EAGERBEE to PhantomNet 2026

While analyzing telemetry from dozens of infected hosts in Russia and Belarus, we discovered a previously undocumented **EAGERBEE** plugin that supports more than 50 commands. Further research showed that in about a third of cases, the attackers deployed the **ShadowRelay** modular implant alongside EAGERBEE. As we continued to study **HelloNet** activity, we found that the campaign used a new version of the **PhantomNet** modular backdoor to install EAGERBEE and ShadowRelay.

The initial infection vector remains unknown. The attackers placed EAGERBEE in the following paths and registered it as a service: The file `C:\Windows\System32\imsman.dll` was compiled on May 8, 2023, at 03:29:39 UTC. It appeared on the infected hosts in November 2025 and used the `top.arg[ship] gis[.]com` domain as its C2 server. The library exports the **ServiceMain** function and is protected with **VMProtect**, which obfuscates WinAPI calls and the control flow. A closer analysis of the telemetry showed that the attackers had used EAGERBEE to launch a previously unknown plugin, which we named **EAGERBEE HiveMind**.

We found the new HiveMind DLL plugin in the memory of the `C:\Windows\System32\svchost.exe -k netsvcs -s Irmon` process. The module name is `puredllHM2x64.dll`, and its build timestamp is April 26, 2022, 02:33:18 UTC. The plugin is a DLL that exports the **b** and **Transfile** functions. The plugin's main code is in the **Transfile** function, which implements a full-featured, previously undocumented backdoor that supports more than 50 commands, most of which have three or four subcommands each.

The plugin is transmitted over **TLS**, and the plugin body itself is additionally encrypted. Decryption uses the following XOR-based algorithm: Decompression uses **zlib**. Once decrypted, the plugin is reflectively loaded into memory, and its entry point is invoked. To do this, EAGERBEE uses the **MemoryLoadLibrary** function from the open-source **MemoryModule** project. The implant then gets the address of the **Transfile** exported function through **MemoryGetProcAddress** and starts the interaction process.

The plugin supports 49 main commands: 0, 1, 2, 3, 4, 12, 13, 14, 16, 17, 18, 19, 20, 21, 22, 24, 25, 26, 27, 28, 29, 30, 34, 35, 36, 37, 38, 40, 41, 42, 43, 44, 45, 46, 506, 507, 508, 509, 510, 511, 512, 513, 514, 515, 516, 517, 518, 519, 520 - or 52 in total if you count the three auxiliary commands. The most notable main commands are: **Lateral movement** (513, 514, 520): remote code execution on other hosts through **WMI** and **Task Scheduler**, the legacy **AT** mechanism, and a one-time service. Command 45 collects certificate information from the **MY**, **CA**, **ROOT**, and **SPC** stores. Command 28 is a mini-shell with its own commands for navigating the file system and loading DLLs. Command 3 provides covert, slow exfiltration with delays; if access is denied, raw data is read from disk clusters into the `%TEMP%\~raXXXX.tmp` file. Command 34 handles library and process operations, and command 519 provides a **SOCKS** proxy that relays traffic between the C2 server and the target host through the compromised system.

To read the complete article see: [Read full article](https://securelist.com/eagerbee-phantomnet-2026-backdoors-hellonet/122145/) 
