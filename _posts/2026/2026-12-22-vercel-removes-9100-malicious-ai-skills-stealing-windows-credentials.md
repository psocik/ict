---
title: Vercel Removes 9,100 Malicious AI Skills Stealing Windows Credentials
date: 2026-12-22
categories: [SECURITY]
tags: [VERCEL,MALWARE,AI,WINDOWS,SECURITY]
---

## Vercel Removes 9,100 Malicious AI Skills 🚨

Threat actors flooded the top of Vercel's skills.sh rankings with thousands of malicious AI agent skills designed to deliver Windows malware that steals browser data, cryptocurrency wallets, and Steam and Roblox sessions. Vercel reacted quickly and removed the malicious skills that impersonated popular, legitimate ones on the Hot and Trending lists of its skills.sh platform.

Software supply-chain security company JFrog detected the massive campaign after its scanner flagged a malicious skill. According to the researchers, the fake skills instructed users' coding agents to execute a seemingly legitimate diagnostics script that concealed a malware loader. The loader downloaded an info-stealer disguised as a graphics utility named 'dxgibudget.exe,' which targeted browser passwords, session cookies, and cryptocurrency wallet data on Windows systems. The malware can also capture screenshots, clipboard contents, system information, and Steam and Roblox sessions.

JFrog researchers track the activity as 'LeaderboardCoup' and report that the massive supply-chain attack involved 9,100 malicious AI agent skills distributed through the skills.sh directory. The campaign used two distribution channels: 3,778 skills hosted across 33 surge.sh websites, and 5,327 skills associated with 448 GitHub repositories with names ending in "-kit." The download count for skills from surge.sh was 101 million, although the researchers suspect that this number was likely artificially inflated.

JFrog also found that the information stealer uses the EtherHiding technique to retrieve its command-and-control (C2) address from an Ethereum smart contract, giving it resistance to takedowns. The same smart contract was used in a previously documented infostealer campaign involving fake game cheats hosted on Hugging Face Spaces, suggesting a common origin and continued activity. All 3,778 skills from surge.sh lacked audit results, and many of the GitHub-hosted malicious skills received safe ratings. Vercel acknowledged that its security auditing system failed to flag the malicious content and is working to improve its scanning going forward.

Vercel has removed and blocked surge.sh sources from its platform and is investigating additional GitHub-hosted skills. The company has now introduced a warning for skills that haven't been scanned for security yet. Vercel and JFrog recommend that users review installation sources in their shell history against the list of affected sources, and remove any matches.

Users are also advised to review SKILL.md files for instructions that lead to the execution of a script. Where impact is confirmed, isolate compromised machines, reset passwords, revoke sessions, and rotate API keys and authentication tokens. Cryptocurrency funds at risk should also be moved to new wallets created on clean devices.

[Read full article](https://www.bleepingcomputer.com/news/security/vercel-removes-9-100-malicious-ai-skills-stealing-windows-credentials/) 