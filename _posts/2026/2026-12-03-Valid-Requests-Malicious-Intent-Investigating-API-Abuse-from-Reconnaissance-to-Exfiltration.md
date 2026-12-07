---
title: Valid Requests, Malicious Intent Investigating API Abuse from Reconnaissance to Exfiltration
date: 2026-12-03
categories: [CYBERSECURITY]
tags: [API,ABUSE,SECURITY,INVESTIGATION]
---

## Valid Requests, Malicious Intent: Investigating API Abuse from Reconnaissance to Exfiltration

Across multiple anonymized investigations, incident responders observed a recurring pattern: threat actors mapped public applications, targeted authentication and recovery workflows, abused accepted tokens, crossed object and function boundaries, changed application state, and collected or transferred data through legitimate API functions. 🚨

The requests were often well-formed and encrypted. Source IP addresses, countries, and User-Agent strings changed, but the route sequence and target remained consistent. 

### Why are so many APIs exposed in a way that helps an attacker?
- The application ships its own map. The JavaScript the browser downloads names the routes and shows how login and recovery work.
- Login is checked, ownership often is not. The API confirms who the caller is, not whether the record is theirs (Broken Object Level Authorization, OWASP API1).
- Defenses watch the wrong thing. A web application firewall looks for malicious payloads, but an API attack can be entirely well-formed requests.

The attacker starts with plain web requests. A modern site ships its own instructions to every visitor, and those files often describe the API: where it lives, what it accepts, how login works. 

A token is a short-lived credential issued after login. Whoever holds a valid one is treated as the account owner, so it is the most valuable item in the attack. There are four ways to get one:
- Have the system issue it. Guess OTPs, abuse password recovery, or request tokens in bulk. We saw 34,313 OTP attempts from 21,387 IP addresses, and hundreds of token requests in about five minutes from a script.
- Steal an exposed one. Wiz notes a heap dump can contain JWTs and session cookies.
- Steal it from a person or partner. Okta session tokens in support files (HAR files) were used to hijack five customers' sessions. Google reported compromised Salesloft Drift OAuth tokens used to pull data from many Salesforce customers.

A valid token proves who the caller is, not that the record is theirs. When the API skips that second check, the flaw is Broken Object Level Authorization (BOLA, also called IDOR): the attacker changes the identifier and watches what returns. 

T-Mobile told the SEC that a bad actor obtained data through a single API without authorization from about 25 November 2022 until detection on 5 January 2023, covering about 37 million accounts. In the Drift campaign, the actor first ran counts of accounts, users, and cases, then retrieved records, up to 10,000 cases per query.

Changing the system is worse than reading it: it lets the attacker stay and act as the victim. With a low-privilege token, they test whether an ordinary account can call an administrator function (Broken Function Level Authorization) and whether the API accepts fields it should not, such as a role.

The attacker uses functions the application already offers: search and list calls, reports, export jobs, bulk queries, downloads, and storage reads.
- **Collection:** the attacker gathers data, by repeated reads or by asking the application to assemble it.
- **Staging:** the data is written somewhere convenient, such as an export file, an archive, or a storage bucket.
- **Exfiltration:** the data leaves the organization's control.

The Drift actor systematically exported large volumes of data then searched it for AWS keys, passwords, and Snowflake tokens, so stolen data seeded the next intrusion. T-Mobile's single API returned data on about 37 million accounts before it was found. 

Source addresses change throughout, deliberately. One dataset held 15,030 addresses; 4,404 had country data, spanning 45 countries, and most appeared only a few times, consistent with a commercial residential-proxy network.

[Read full article](https://www.sophos.com/en-us/blog/valid-requests-malicious-intent-investigating-api-abuse-from-reconnaissance-to-exfiltration)