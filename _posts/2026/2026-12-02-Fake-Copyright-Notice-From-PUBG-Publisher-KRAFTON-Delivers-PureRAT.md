---
title: Fake Copyright Notice From PUBG Publisher KRAFTON Delivers PureRAT
date: 2026-12-02
categories: [CYBERSECURITY]
tags: [MALWARE,PUBG,KRAFTON,CYBERSECURITY,PURERAT]
---

## Fake Copyright Notice from KRAFTON Delivers PureRAT 🚨

A Korean-language email posing as a copyright notice from KRAFTON, the publisher of PUBG, directs recipients to a Google Drive download that can install malware on Windows. Cybersecurity researchers at Sublime Security traced the file to **PureRAT**, a remote access trojan that lets attackers control an infected computer.

The sender claimed KRAFTON was checking whether the recipient's company had used its images, interfaces, or other game assets. The message came from a free email account and included the password for the ZIP archive it linked to. A filter would need that password to inspect the files inside.

Although the email presented the download as part of a copyright review, the file meant to be opened was a renamed copy of a legitimate PDF reader. Launching it caused the reader to load a malicious component bundled alongside it. The download also contained a decoy PDF unrelated to the copyright claim.

Sublime's report shared with Hackread.com found that PureRAT and its final loader ran only in memory. Earlier stages still left files on the computer and created a scheduled task that could restart part of the malware.

**PureRAT** can give attackers remote control of an infected PC, record what the victim types, and take screenshots. Those features can expose passwords entered during a session, private messages, and other information visible on screen.

The researchers also found that PureRAT contacted a server with a hostname made to look like Microsoft's, though the domain did not belong to Microsoft. The report did not identify who sent the email, say how many people received it, or what, if anything, was stolen in the KRAFTON campaign.

[Read full article](https://hackread.com/fake-copyright-notice-pubg-publisher-krafton-purerat/) 