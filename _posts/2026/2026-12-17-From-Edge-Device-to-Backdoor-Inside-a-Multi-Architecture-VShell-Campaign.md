---
title: From Edge Device to Backdoor Inside a Multi-Architecture VShell Campaign
date: 2026-12-17
categories: [CYBERSECURITY]
tags: [MALWARE,VSHELL,CYBERSECURITY,THREATS]
---

## From Edge Device to Backdoor: Inside a Multi-Architecture VShell Campaign

🚨 **FortiGuard Labs** has recently uncovered a sophisticated operation that exploits vulnerabilities CVE-2025-9387 and CVE-2023-30135 to compromise DCN DCME-720 gateways and Tenda AC18 routers. This operation installs **VShell**, a remote access trojan written in Go, targeting sectors across **Vietnam, Brazil, India, South Africa, and Indonesia**. The affected sectors include technology, manufacturing, construction, government, MSSPs (managed security service providers), healthcare, transportation and logistics, and agriculture.

### Attack Methodology

The attackers utilized two command-injection vulnerabilities to deliver VShell. They first exploited CVE-2025-9387 on the DCN DCME-720, then transitioned to CVE-2023-30135 on the Tenda AC18. The latter vulnerability arises from an unsanitized deviceName parameter in the setUsbUnload function. The downloader, **"canary.sh,"** is retrieved from snowgirl[.]zki[.]lol. It identifies the victim's system architecture and creates a test file named **".wtest"** to check if /dev/shm is writable. If not, it resorts to /tmp/var.

Next, it downloads the VShell build that corresponds to the victim's architecture, saving it as the hidden file **".m12"** and executing it. To ensure persistence, **"canary.sh"** appends a command to /etc/rc.local, which downloads **"canary.sh"** again from the TFTP server at 5[.]161[.]217[.]124 upon boot.

### VShell Functionality

VShell supports builds for i386, x86_64, ARM, and ARM64 architectures, while MIPS devices receive a separate backdoor named **"m12-agent."** It collects the device's MAC address and CPU and memory usage from /proc/stat and /proc/meminfo, sending this information to the C2 server **"ingest[.]zki[.]lol:8802"** over TLS. The malware then parses the C2 response for commands, executes them as arbitrary shell commands via /bin/sh, and exfiltrates the output back to the server.

### Obfuscation Techniques

VShell is written in Go, but its function names are not easily recognizable. Analysis indicates that the binary has been obfuscated with **Garble**. Notably, the Go version is absent, and the pcHeader shows a modified magic value of **0xd589a0b9**. The binary also contains a 20,480-byte encrypted configuration, with the first 16 bytes serving as both the AES-128 key and IV, while the remaining bytes are AES-CBC ciphertext.

In listener mode, VShell waits for the C2 server to connect, while in reverse mode, it initiates the connection. The configuration parameter **"l"** determines the mode: if **"l"** is true, VShell runs in listener mode; otherwise, it operates in reverse mode. In both scenarios, VShell collects information about the victim host, including OS name, hostname, process name, username, and local IP address.

For further details, you can read the complete article here: [Read full article](https://www.fortinet.com/blog/threat-research/from-edge-device-to-backdoor-inside-multi-architecture-vshell-campaign)