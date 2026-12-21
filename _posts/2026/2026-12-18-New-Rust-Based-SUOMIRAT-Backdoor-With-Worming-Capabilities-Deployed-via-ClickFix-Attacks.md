---
title: New Rust-Based SUOMIRAT Backdoor With Worming Capabilities Deployed via ClickFix Attacks
date: 2026-12-18
categories: [CYBERSECURITY]
tags: [MALWARE,RUST,BACKDOOR,CLICKFIX,CYBERSECURITY]
---

## New Rust-Based SUOMIRAT Backdoor 🚨

A new Rust-based backdoor called **SUOMIRAT** has been deployed via ClickFix attacks, utilizing social engineering lures served on compromised WordPress sites. This malicious loader DLL decrypts, decompresses, and manually maps an embedded Rust agent into memory. 

### Key Features of SUOMIRAT:
- **Browser Profile Manipulation**: Facilitates manipulation of browser profiles.
- **Command-and-Control Communication**: Establishes communication with command-and-control agents.
- **Watchdog Component**: Installs a watchdog component that manages child processes and ensures only one instance of the malware runs at a time.
- **Worming Module**: Incorporates a unique worming capability for lateral movement across networks.

### Attack Chain Overview:
The attack begins with **KongTuke** delivering ClickFix lures through compromised WordPress sites. These sites are compromised through a supply chain attack, altering JavaScript files to inject malware that serves the ClickFix lure. If a visitor is logged in as a WordPress administrator, the malware installs a malicious plugin that can inject arbitrary JavaScript code into every visitor's browser.

### Persistence and Execution:
Once launched, SUOMIRAT fingerprints the host and communicates with its C2 server to fetch and execute tasks. Supported tasks include:
- Command execution
- PowerShell operations
- Process creation
- File operations
- Screenshots
- Loading and running a Beacon Object File
- Worm tasks
- Persistence management

The worm module is particularly notable, as it allows for significant lateral movement capabilities, enabling operators to discover hosts and shares, stage files, and create startup launchers.

### Detection and Monitoring:
Elastic Security Labs has registered three sinkhole domains based on the DGA algorithm used by the malware, detecting beacon traffic from 170 unique IP addresses across 10 countries.

For more details, check out the full article: [Read full article](https://thehackernews.com/2026/12/new-rust-based-suomirat-backdoor-with.html) 
