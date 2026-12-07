---
title: Lawmakers Investigate Data Security at ID Verification Firms
date: 2026-12-02
categories: [DATA SECURITY]
tags: [LAWMAKERS,DATA SECURITY,ID VERIFICATION,DATA BREACH,PRIVACY]
---

## Lawmakers Investigate Data Security at ID Verification Firms

Lawmakers in the House and Senate are investigating the data security and privacy practices of leading ID verification companies, following the recent data breach at IDScan.net that exposed digital scans of more than 153 million drivers' licenses from people in the United States and Canada. 🚨

Meanwhile, a study examining more than two dozen vendors in the ID verification kiosk market finds many do not publish information about their image handling and retention policies, leaving these decisions often up to commercial customers and system integrators.

In a letter sent last week to IDScan.net, Clear Secure, Intellicheck, ID.me, and Persona Identities, a bipartisan group of legislators from both houses of Congress quizzed executives on their data security, sharing, and retention practices. "This breach's scale warrants additional attention to the data-handling practices of companies like yours," the letter reads. **"Companies like yours should reduce these risks by employing zero-trust architectures, proactively examining vulnerabilities in their systems, and minimizing overall data exposure through limited retention, collection, and sharing of PII where possible."**

On September 1, 2026, KrebsOnSecurity broke the news that a breach at IDScan.net was powering a new identity theft service on the darknet dubbed "Nexus" that sold digital scans of identity documents on more than 170 million people in North America. Among the records for sale included drivers' license scans for high-ranking U.S. government officials such as Defense Secretary Pete Hegseth and the assistant director of the FBI. The proprietor of Nexus used my Virginia driver's license as a freebie in their initial sales thread advertising the service, and the sample included infrared and ultraviolet scans of my license. These are covert security features that document readers check, and experts warned that a stolen set of these images could function as a template for crafting license forgeries calibrated to defeat automated authentication. That report prompted the FBI to announce it had launched an investigation into the incident, causing IDScan.net to admit several days later that **"an unauthorized third party gained access to a portion of our cloud environment between April 4, 2026, and September 2, 2026."**

Many of the questions lawmakers asked IDScan.net can be answered by reading the company's published documentation, which states that **"the default setting for new customers is to retain all records in our secure cloud,"** and that this setting cannot be changed in the Basic tier. The ability to limit how long scanned images are retained is only available in the company's more expensive Premium, Enterprise, and ID Authentication tiers, which can be set to periodically erase scanned license data and even tokenize the information so that zero information is stored from each scanned ID. Craig Allen Keefner, an analyst with The Industry Group, said the IDScan.net exposure is not a story about one badly run company. **"It is a story about an architectural default that pervades the ID-capture layer of kiosks, counters, and check-in systems: the scan is treated as a record to be archived rather than a transient input to a yes/no decision,"** Keefner said.

[Read full article](https://krebsonsecurity.com/2026/12/lawmakers-probe-data-security-at-id-verification-firms/) 