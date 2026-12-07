---
title: JPCERT/CC Eyes CJDoor A Backdoor Abusing cjdns
date: 2026-12-04
categories: [CYBERSECURITY]
tags: [MALWARE,BACKDOOR,CJDNS,JPCERT]
---

## JPCERT/CC Eyes CJDoor: A Backdoor Abusing cjdns

While investigating servers used to distribute malware associated with UAT-7810, JPCERT/CC identified a distinctive Linux malware sample known as **CJDoor**. This malware operates as a passive backdoor using an encrypted overlay network. 

### Key Features of CJDoor
- **Architecture**: The CJDoor sample is an ELF file for the 64-bit MIPS architecture.
- **Communication**: Unlike conventional backdoors that initiate connections to an attacker-controlled C2 server, CJDoor listens for inbound connections to join the cjdns network.

### What is cjdns?
cjdns is open-source software that uses public-key cryptography to identify nodes and build an encrypted IPv6 mesh network. Each node has a public-private key pair, and the IPv6 address derived from the public key falls within the fc00::/8 range, providing both an address and an identity for the node.

These IPv6 addresses are not globally routable on the public Internet and are used for communication between nodes within the overlay network built by cjdns. Communication is encrypted and mutually authenticated using a protocol called **CryptoAuth**.

### Operating Modes of CJDoor
CJDoor implements several operating modes. The `--init` option initializes CJDoor as follows:
```bash
./CJDoor --init https://[IP]:[Port]/[Path]
```
In `--init` mode, CJDoor generates a public/private key pair and collects information about the device on which it is running, including system information, network interface names, IP addresses, and MAC addresses. This information is saved in `sys.dat` and `netd.dat`.

After initialization, CJDoor is started with a configuration file:
```bash
./CJDoor --conf netd.dat
```
CJDoor reads the configuration from `netd.dat`, deletes `sys.dat`, `netd.dat`, and its executable file, and begins listening for UDP traffic on the randomly selected port.

### Conclusion
Using the information gathered, the attacker connects to the target device and establishes a peer connection, allowing the target device to join the attacker's cjdns network and communicate over it.

For more details, you can read the complete article [here](https://blogs.jpcert.or.jp/en/2026/12/cjdoor.html). 🚀