---
title: The TCP RCE The Remote Write Missing from the Patch Notes
date: 2026-12-24
categories: [RESEARCH]
tags: [TCP,RCE,LINUX,SECURITY,VULNERABILITY]
---

## The TCP RCE: The Remote Write Missing from the Patch Notes

Researcher **Hyunwoo Kim** has published what he describes as the first public demonstration of remote code execution against a plain Linux TCP listener with KASLR enabled. His proof of concept achieves pre-authentication command execution as root against **nginx** in its default configuration on a **Debian** kernel. 🚀

The chain exploits a race condition in how TCP request sockets handle IPv4 options (fixed in commit c92e8c02fe66) to cause a use-after-free vulnerability. To defeat KASLR, it relies on the 2019 IP-ID side channel (CVE-2019-10639): the attacker sends partial fragments from a /24 they control and reads the IP-ID values in the ICMP replies until only one kernel slide candidate remains. A hijacked RCU callback then executes attacker-chosen kernel code. 🔍

This attack is not trivial. It requires a kernel built with network namespaces, an attacker who controls a /24 and receives the ICMP replies, and knowledge of the target kernel's own addresses. Success is probabilistic. Kim also identifies four other remotely triggerable kernel bugs where he verified remote triggering but not code execution. ⚠️

His broader point is that patch notes can omit the remote path to a bug, which he discovered only by tracing object lifetimes before and after each fix. He advises checking whether long-lived Linux systems, such as internal routers, still run vulnerable kernels. 🔒

To read the complete article see: [Read full article](https://v4bel.github.io/linux/2026/12/24/the-tcp-rce.html)\n