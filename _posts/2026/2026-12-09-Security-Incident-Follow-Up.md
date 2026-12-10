---
title: Security Incident Follow Up
date: 2026-12-09
categories: [SECURITY]
tags: [SECURITY,INCIDENT,VULNERABILITY,HEX.PM]
---

## Security Incident Follow Up

On **November 24**, we reported that someone had exploited a vulnerability in hex.pm and run commands on our web servers. At the time, we didn't know who it was or what they had done, and we wrote that we couldn't rule out that account data had been read. We now know who it was, we have their logs, and we have compared those logs with ours. This post covers what we found, what is still unknown, and what we have improved. 🚀  

The requests came from a security researcher's AI agent, which was meant to test a local copy of hex.pm and ran against the real one. The commands it ran printed configuration and parts of some secrets and wrote a test page. We found no command that touched the database or user data. On **November 23** at **19:07 UTC**, 51 minutes after the first exploit request, we received a vulnerability report from a security researcher describing the same bug. The next day they confirmed that it was: an AI agent they were running to prepare the proof of concept for the report had run it against hex.pm, from a server they rent.  

We matched their logs against our load balancer logs and error reports. Every exploit request is accounted for. Each of the **69 exploit requests** in our logs matches a command in their server's journal, by the port the remote shell connected back to and by time, within **48 seconds**. The commands looked at the system and its configuration. They identified the system, listed the names of our configuration variables, and printed the database address with the password masked. They printed one secret in full, the cookie our servers use to talk to each other, and the first characters of three others. They wrote a test page into the website's static files, which was publicly reachable from **18:27:28 UTC** until we replaced the servers a few minutes later. No command queried the database, read files in bulk, requested a cloud access token, or uploaded anything from our servers.  

We found no evidence that user data was read, and the evidence we have rules out a bulk read. None of the **69 logged commands** reads from the database. The database's own counters show no full table scan. Between **18:14 and 18:38 UTC** on **November 23**, they show no full scan of the tables that hold accounts, emails, API keys, sessions, or audit logs, and index reads stayed inside the range of the three hours before. We found no unexplained changes. We restored a copy of the database from **18:13:59 UTC** and compared every row with the live database. Every difference is explained by our audit log, our background jobs, or our own actions.  

Three things can't be recovered. The agent's conversation wasn't kept, so we have its commands but not its reasoning. The output of the commands wasn't kept either. And nothing recorded what was typed in the **76-second shell**. A read of a few individual records in that shell can't be excluded, so the advice from our first post stands: if you haven't changed your hex.pm password and replaced your two-factor authentication secret, please do.  

To read the complete article see: [Read full article](https://hex.pm/blog/security-incident-follow-up)  
