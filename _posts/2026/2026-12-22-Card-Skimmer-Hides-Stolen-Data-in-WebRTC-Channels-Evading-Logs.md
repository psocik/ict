---
title: Card Skimmer Hides Stolen Data in WebRTC Channels, Evading Logs
date: 2026-12-22
categories: [CYBERSECURITY]
tags: [MALWARE,WEBRTC,CARD-SKIMMER,INFOSECURITY]
---

## Card Skimmer Hides Stolen Data in WebRTC Channels, Evading Logs 🚨

One operator's card skimmer has infiltrated online checkouts through at least 15 routes, successfully returning stolen payment data over WebRTC, a browser channel that does not record request logs. Jscrambler's Gareth Bowker detailed this card skimming campaign in a blog post on December 21, tracing it from late November to December 17. WebRTC is a browser technology designed for real-time communication, allowing data to be transmitted without a standard web request. As a result, the card data bypassed request logs, browser developer tools, and standard Content Security Policy rules.

### Key Findings:
- The routes included a retailer's own code, a restaurant ordering service, accessibility tools, and other third-party scripts.
- One notable instance involved a tampered UserWay accessibility widget that affected up to 16 sites, primarily checkout and payment pages.
- The skimming kit operated in three stages: a small function added to trusted code pulled in a loader, which checked if the site was a target and opened a WebRTC data channel after two ordinary HTTPS requests. This roughly 42 to 44 KB loader then received the skimmer itself over the channel.
- In the versions recovered by Jscrambler, the skimmer waited for a shopper to click to store a card, validated the card details, encrypted them, and sent them back.

### Challenges in Cleanup:
Cleanups did not always hold; one restaurant chain was reinfected through another tag-manager slot. Bowker warned that "cached copies of a modified file can keep running after it is replaced under the same name." Jscrambler linked the cases through identical code markers and control infrastructure. On December 9, eight names appeared as enrolled on the operator's server: Jscrambler's own retailer case, four brands identified by other researchers, a grocer, and two firms with no signs of infection. Jscrambler noted that enrollment indicated preparation rather than confirmed infection, as some sites remained listed even after being cleaned up. They also tracked two other, unconnected WebRTC skimming kits this year.

### Recommendations:
Jscrambler advised limiting every script that reads payment forms, including first-party code, to approved network destinations and avoiding broad vendor permissions. They also recommended blocking WebRTC on payment pages that do not require it, using the CSP webrtc directive, loading runtime protections first, and checking CDN and third-party files against build output and vendor releases. After cleanup, they advised closing the access used to make the change and redeploying clean code under fresh file names. Bowker emphasized, "Treat a new vendor or destination on a payment page as an incident until it is explained."

For further details, read the full article here: [Read full article](https://www.infosecurity-magazine.com/news/jscrambler-webrtc-card-skimmer/) 