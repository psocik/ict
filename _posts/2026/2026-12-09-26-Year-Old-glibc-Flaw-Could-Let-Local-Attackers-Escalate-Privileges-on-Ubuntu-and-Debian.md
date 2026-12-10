---
title: 26-Year-Old glibc Flaw Could Let Local Attackers Escalate Privileges on Ubuntu and Debian
date: 2026-12-09
categories: [SECURITY]
tags: [GLIBC,UBUNTU,DEBIAN,SECURITY,VULNERABILITY]
---

## 26-Year-Old glibc Flaw Could Let Local Attackers Escalate Privileges on Ubuntu and Debian

A flaw in the GNU C Library (glibc) that has existed since November 2000 could allow a local attacker to gain elevated privileges through setuid programs, the library's maintainers disclosed yesterday. Tracked as CVE-2026-136270 (CVSS score: 7.8), the issue affects glibc versions 2.2 through 2.44. The library fails to remove the OUTPUT_CHARSET environment variable from the environment passed to programs that Linux runs in secure-execution mode (AT_SECURE). Setuid binaries are the familiar example: they run with their owner's privileges instead of the user's.  

To exploit the flaw, an attacker must already have access to the machine, control a program's environment, and be able to run standard setuid programs. Because the flaw is in glibc itself, distributions built on a different C library, such as Alpine Linux with musl, are not affected unless they also install the vulnerable library. It carries the highest severity score of the four flaws the project disclosed in a set of security advisories, and is credited to Ozgun Kultekin of Wakefield, a company that finds and patches software vulnerabilities.  

The bug sits in how glibc handles translated text. OUTPUT_CHARSET selects the character encoding for translated messages, and in affected versions a value set by the user survives into secure-execution programs. Corgea's tests show how the injection works: converting two katakana characters to the ISO-2022-JP encoding produced bytes that read as %s%s, and a test snippet that passed the converted text to printf consumed two injected arguments. The tests did not include an actual attack: no setuid program was targeted, and "We found no public exploit," the firm said. The technique also needs a translated message to reach printf as a format string, and an OUTPUT_CHARSET that is not ASCII-compatible. No public reports of the flaw being exploited in the wild had surfaced as of publication.  

Security company Corgea, which published a technical analysis of the flaw, advises rebooting after the update because running processes keep the old library loaded. For systems that cannot update yet, its fallback is to run untrusted CI jobs in containers or virtual machines that have no setuid binaries. Ubuntu published a security notice the same day with fixed libc6 packages for four releases, and said a standard system update applies the changes. Debian has shipped fixes for two of its releases through a Debian advisory and an LTS update.  

[Read full article](https://thehackernews.com/2026/12/26-year-old-glibc-flaw-could-let-local.html)