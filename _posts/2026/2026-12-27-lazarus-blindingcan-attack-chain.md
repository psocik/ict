---
title: Lazarus Blindingcan Attack Chain
date: 2026-12-27
categories: [CYBERSECURITY]
tags: [LAZARUS,BLINDINGCAN,CYBERATTACK,MALWARE]
---

## Lazarus Blindingcan Attack Chain 🚨

In November 2026, Gen Threat Labs observed a **Lazarus intrusion** on a machine in Japan, capturing almost the entire toolchain: a service-hosted stager, the backdoor it loads, and the loaders, plugins, and tools the backdoor deployed.

The final payload is a new generation of **BLINDINGCAN**. It retains the command set and response formats of earlier builds, but its code is rewritten from scratch, now utilizing **X25519 key agreement**, **ChaCha20 encryption**, **LZMA compression**, and **libcurl** for transport with indirect system calls.

The backdoor operates inside a **svchost.exe** service, where it is downloaded and loaded into memory by a service-hosted stager. The stager keeps its configuration in files disguised as Windows code-page tables (C_27098.NLS-C_27102.NLS) and moves itself out of **lsass.exe** into the **WMI service host** when installed as an LSA package.

### Key Observations 🔍
- The earliest malicious code observed ran inside **svchost.exe -k netsvcs -p -s WmdmPmSp**. This component is a reduced version of the backdoor, sharing its string encryption, configuration files, and network protocol, but implementing only four commands. Its purpose is to stay connected to the C2 and load the full backdoor when the operator sends it.
- On November 11, a memory scan recorded the stager's reflective loader calling **VirtualProtect** on a region of memory, capturing the backdoor's body the following day.
- When installed as an LSA security package, its DLL is loaded by **lsass.exe** at boot. The stager checks whether it is running inside **lsass.exe** and, if so, does not connect to the C2 from there.

### Session Initiation 🔑
Each session starts with a key exchange:
- The stager sends command **0x51** and expects **0x51** with no data in return.
- It generates a random **X25519 private key** and sends it encrypted with a hardcoded **ChaCha20 key**.
- The server replies with its own public key, and both sides compute the shared secret for the rest of the session.

The main payload is a **64-bit DLL** that the stager maps into the **WmdmPmSp** service process. It was captured from that process twice on November 12, with the operator changing the sleep interval in the configuration from 30 to 60 minutes between captures.

For more detailed insights, check out the full article here: [Read full article](https://www.gendigital.com/blog/insights/research/lazarus-blindingcan-attack-chain)\n