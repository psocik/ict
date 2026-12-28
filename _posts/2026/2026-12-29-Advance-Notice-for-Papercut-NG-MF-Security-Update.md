---
title: Advance Notice for Papercut NG/MF Security Update
date: 2026-12-29
categories: [SECURITY]
tags: [PAPERCUT,SECURITY,UPDATE,VULNERABILITY]
---

## Advance Notice for Papercut NG/MF Security Update 🚨

We are giving advance notice of an important security-focused release of **PaperCut NG/MF 26.0.8** and **25.0.15** on **Tuesday, 29 December 2026** at **10:00 AM AEDT** (23:00 UTC on Monday, 28 December).

If you administer PaperCut NG/MF, please ensure you are in a position to update promptly after the release, even if you have upgraded after the December 10th bulletin. Here are three things you should do now:
- Consider taking internet-facing servers off the internet until the fix is released.
- Check for signs of compromise using the list on this page.
- Get ready to upgrade on Tuesday, 29 December.

We have received confidential briefings from security intelligence groups and Anthropic's security research lab, indicating that complex AI-generated multi-step attacks are currently being developed and used against PaperCut NG/MF. We are aware of targeted exploitation of servers that can be reached from the internet. We have developed fixes for the complex exploit chains found by both Anthropic's security research lab and external security experts.

It is likely that this attack is deliberately timed at this time of year to take advantage of low staffing. We are aware that attackers across the industry are using advanced AI techniques to reverse engineer patches, so it is important that customers stay up to date with releases in a timely manner. The industry is finding that within 24 to 48 hours, automated bots are reverse engineering and weaponizing fixes.

### Recommendations for Customers 🔍
We recommend all customers conduct a quick review for indicators of compromise. Look for:
- PaperCut administrators or user accounts you don't recognize.
- App log entries indicating accounts were created and later deleted.
- Unexpected changes to administrator rights.
- Scan actions, Site Servers, or configuration changes that your team didn't make.

Additional indicators include:
- Plugin files you didn't install in `[install dir]/server/lib-ext/`.
- A `server.log` file that is missing, cut short, or edited.
- Unexplained service restarts.
- Network logs showing outbound connections from the Application Server to unfamiliar addresses.
- Alerts from your endpoint protection or network monitoring tools that involve the PaperCut Application Server.

Anthropic's security researchers, via their own detection mechanisms, became aware of problematic activity and investigated. With the assistance of Claude, they were able to identify potential exploits and reproduce them in their own lab environment. They provided this information to us under their Coordinated Vulnerability Disclosure Policy to accelerate our response process.

The attack chain is sophisticated and complex, chaining multiple CVEs. We will also be disclosing additional CVEs that have been identified during the internal security uplift and perimeter and adjacency review.

If you suspect your server has been compromised, we recommend securing current server backups, completely wiping and rebuilding the Application Server, and restoring a clean backup taken before any suspicious behavior was detected. Additionally, you should activate your organization's security response procedures and follow standard incident protocols.

For more details, please read the complete article here: [Read full article](https://www.papercut.com/kb/Main/advance-notice-papercut-ng-mf-security-update-scheduled-for-tuesday-29-december-2026/) 
