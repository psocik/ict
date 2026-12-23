---
title: QuickFetch Supply Chain Attacks Target DigiCert and Barnes & Noble
date: 2026-12-22
categories: [CYBERSECURITY]
tags: [QUICKFETCH,SUPPLY CHAIN,MALWARE,DIGICERT,BARNES AND NOBLE]
---

## QuickFetch Supply Chain Attacks Target DigiCert and Barnes & Noble 🚨

On **December 21**, attackers modified a script running on **Barnes & Noble's** website. The following day, **December 22**, a card skimmer was discovered on **DigiCert's** shopping cart. Both incidents were part of supply chain attacks orchestrated by **QuickFetch**, a group that has been placing card skimmers on various webshops since at least **June 2026**. They shifted to supply chain attacks in **October**, targeting large retailers and ticket sellers by **December**. The group derives its name from the loader it has utilized since **November**.

### Profile of QuickFetch
- **Active Since:** June 2026
- **Oldest Known Server:** gop4y.xyz, registered on March 26
- **Goal:** To obtain card and customer details from checkout pages
- **Targets:** Software vendors, large US retailers, and ticket sellers
- **Previous Targets:** Small PrestaShop and OpenCart stores
- **Method:** Inserting a line or block in legitimate JavaScript files
- **Tools:** A card skimmer with a fixed RSA key and a loader script that retrieves the skimmer from the attacker's server.

### Attack Methodology
Since **October**, the group has been employing a short line of code that loads a script from a server named after the victim or mimicking one of its files. This script, known as the loader, checks the page address and activates only on the checkout pages of targeted stores. It establishes a **WebRTC** connection to the attacker's server, which then sends the card skimmer through that connection, executing it without appearing as a file. The skimmer encrypts card details with the RSA key and sends them back in the same manner.

### Evasion Techniques
WebRTC traffic does not constitute an HTTP request, making it invisible to tools that monitor only HTTP requests. A **Content Security Policy** dictates which servers a page may contact, but its connect-src rule does not block WebRTC connections. The attacks are linked through a shared RSA key, a server, or a batch of domains registered in quick succession.

### Recent Developments
In **October**, the group began its supply chain attacks by injecting code into scripts hosted by software vendors for their clients. For instance, a script hosted by **NextBee** for **UWorld** contained the group's code on **October 14**. On **December 21**, the group altered two scripts hosted by **Clarip**, affecting **Barnes & Noble**, **SparkNotes**, **Paper Source**, **Music & Arts**, and **Musician's Friend**. Both scripts were reported and cleaned up the same day. **DigiCert** provides the certificates that websites use for **HTTPS**. On **December 22**, a QuickFetch card skimmer was identified.

For more details, you can read the full article [here](https://sansec.io/research/quickfetch-supply-chain-attacks).