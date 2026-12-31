---
title: Fake IT Support Hackers Move 44 GB of Data to the Cloud in 80 Minutes
date: 2026-12-30
categories: [CYBERSECURITY]
tags: [MALWARE,DATA-EXFILTRATION,CYBERSECURITY,SYNKLOADER]
---

## Fake IT Support Hackers Move 44 GB of Data to the Cloud in 80 Minutes 🚨

An attacker using variants of the **SynkLoader malware** in fake IT support campaigns exfiltrated more than **43GB of data** from a single organization in about **80 minutes**. The threat actor targeted employees through external chats and voice calls, tricking them into running remote support tools, various malicious payloads, and shell commands.

Researchers at **Unit 42**, Palo Alto Networks' threat intelligence and incident response division, observed the activity between **November 20 and December 10**. They confirmed three intrusions at one organization, while systems at two others connected to or looked up the attacker's staging hosts and command-and-control (C2) infrastructure.

### Intrusion Details 🔍

In one intrusion on **November 20**, a shell command downloaded from Azure storage a script called **DefenderUpdate.bat**, which unpacked a portable copy of Python into a randomly named, nine-character folder under `%LOCALAPPDATA%`. After installing multiple packages, the script silently launched the **SynkLoader backdoor** under the name **nn.py** using the official Windows executable **pythonw.exe**. The attacker then added scheduled tasks with random names and used hidden shells to list directories.

In another intrusion on **December 10**, the researchers found that the attacker used **msiexec.exe** after the remote-support session to run a malicious installer that calls itself **FactAuth (wmbupd.msi)**, which launched the **SynkLoader**. This version also queried a public Ethereum test network, **Sepolia**, through a legitimate service.

### Data Collection Process 📊

According to Unit 42 researchers, in two intrusions on **November 27 and December 10**, the attacker ran an identical command using **AzCopy**, Microsoft's utility for moving data to and from Azure storage. The data collection process targeted **28 files** modified since **January 1, 2019**, across a pool of **28 file extensions** associated with Outlook mailboxes, Office documents, database backups, QuickBooks files, and AutoCAD drawings. In about **80 minutes**, the attacker uploaded about **43.8 GB of data** to Azure cloud storage.

**SynkLoader** was documented in August by cybersecurity company **Expel**, after an attacker used Microsoft Teams to pass off an installer as a "PowerShell Cleaner". Unit 42's brief report on the **SynkLoader** incidents includes a set of indicators of compromise (IoCs) for the malware droppers, cloud storage endpoints used for staging and exfiltration, details about C2 servers, and file names used.

[Read full article](https://www.bleepingcomputer.com/news/security/fake-it-support-hackers-moved-44-gb-of-data-to-the-cloud-in-80-minutes/) 
