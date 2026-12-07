---
title: SSH Bots Targeting AI Agents' Passwords
date: 2026-12-02
categories: [CYBERSECURITY]
tags: [SSH,BOTS,AI,SECURITY,PASSWORDS]
---

## SSH Bots Targeting AI Agents' Passwords 🚀

People who set up an AI agent on a Linux server in 2026 may have created a local account for it using the account name from a setup guide. Bots that guess SSH passwords on port 22 have been trying two of those usernames, **claude** and **openclaw**, far more often than before. ISC publishes the top 100 usernames that DShield sensors recorded in SSH and Telnet login attempts this year. As of December 2, **claude** was 20th on that list, and **openclaw** was 84th.

DShield sensors recorded just about 100 login attempts for the username **claude** on January 2, 2026, then saw a spike to about **32,000** the next day. Bots from over **2,000 IPs** tried the username on January 3, nearly **50 times** as many as the day before. The numbers decreased after five days but remained high from March through November.

My SSH honeypot observed repeated login attempts that included **claude** and **openclaw** every day from November 6 to December 2. Bots from at least **44 IPs** used the same list of usernames and passwords. The bots tried **11 passwords** for **claude**, including **claude**, **claude123**, **password**, and **123456**. They tried **six** for **openclaw**, including **openclaw**, **1**, and **123456**.

Guides for setting up AI agents on Linux often advise setting up dedicated user accounts for the agents, suggesting the agent's name as the username. They also give the account **sudo access**, which allows it to run privileged commands on the system. The bots that logged into my SSH honeypot often tried to use **sudo** for the user account that they logged in with. Unfortunately, only two of the five guides included steps for disabling SSH password logins. If the account also has sudo access, a bot that manages to SSH into the AI agent's system will be able to gain privileged access on it.

Look for local accounts named after the AI agents that you run on Linux servers. Besides **claude** and **openclaw**, the bots' list of **421 usernames** has other names tied to AI tools: **clawdbot**, **claw**, **cursor**, **codex**, **hermes**, **aiuser**, **agent**, **ai**, **bot**, and **nvidia**. For the accounts you find, disable password-based authentication, if practical, or set up a long, complex password. If the agent only works locally, remove SSH access from its account altogether. While you're at it, check whether you can remove sudo privileges from the AI agents' accounts. And check your SSH logs for anomalous logins.

[Read full article](https://isc.sans.edu/forums/diary/SSH%20Bots%20Are%20Guessing%20Passwords%20for%20AI%20Agents'%20Accounts/33570/) 
