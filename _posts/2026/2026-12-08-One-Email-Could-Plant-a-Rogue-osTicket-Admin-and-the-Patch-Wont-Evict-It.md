---
title: One Email Could Plant a Rogue osTicket Admin, and the Patch Won't Evict It
date: 2026-12-08
categories: [CYBERSECURITY]
tags: [OSTICKET,VULNERABILITY,CYBERSECURITY,EMAIL,XSS]
---

## One Email Could Plant a Rogue osTicket Admin, and the Patch Won't Evict It

A single email to an osTicket help desk could allow an unauthenticated attacker to plant code in a support ticket and use a staff member's session to create a rogue administrator account that remains active even after the malicious ticket is deleted, according to research shared exclusively with CSO. 🚨

The vulnerability, tracked as **CVE-2026-144337**, is a stored cross-site scripting (XSS) flaw involving collaborator names extracted from the "to" and "cc" fields of incoming emails. The vulnerability affects osTicket versions **1.9.3 through 1.17.8** and **1.18.0 through 1.18.4**, according to an advisory published on December 4 by VulnCheck, the CVE Numbering Authority that coordinated the disclosure. An attacker needs no helpdesk account, but a staff member must preview the poisoned ticket, the advisory said. VulnCheck rated the flaw **8.6 High** under CVSS 4.0, and the CVE record lists **9.3 Critical** under CVSS 3.1. osTicket released fixed versions **1.18.5** and **1.17.9** on GitHub on December 2.

"Every helpdesk has to accept email from strangers. Here, one email to that public address was enough to plant code that later ran with an administrator's access," independent cybersecurity researcher **Rahul Karne** told CSO. osTicket can add anyone copied on an incoming email as a ticket collaborator, a setting Karne said is on by default. The software cleans a collaborator's display name and then decodes it, undoing the cleaning, so a Cc name carrying double-encoded HTML is stored as live code and rendered in the staff ticket preview, the VulnCheck advisory said. osTicket's fix, published on GitHub, escapes collaborator names where the previews and the reply form display them. The line in osTicket's code that cleans and then decodes names is unchanged in version **1.18.5**, the project's source code shows.

Karne said he tested osTicket **1.18.4** in a local Docker environment, not on a live helpdesk. After he opened the poisoned ticket's preview as an administrator, his script created an active administrator account, which survived deletion of the ticket and worked from a separate browser, he said. Karne advised upgrading to **1.18.5** or **1.17.9** or, where that is not possible, switching off automatic collaborator adding. "Upgrading stops new attacks. It does not remove a name that was already planted or an admin account that was already created, so check for both," he said. He recommended checking collaborator records for HTML or encoded markup and reviewing administrator accounts for unauthorized additions.

For more details, you can read the full article [here](https://www.csoonline.com/article/4257936/one-email-could-plant-a-rogue-osticket-admin-and-the-patch-wont-evict-it.html).