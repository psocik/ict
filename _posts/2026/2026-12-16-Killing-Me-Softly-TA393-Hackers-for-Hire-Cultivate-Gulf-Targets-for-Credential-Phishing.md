---
title: Killing Me Softly TA393 Hackers-for-Hire Cultivate Gulf Targets for Credential Phishing
date: 2026-12-16
categories: [CYBERSECURITY]
tags: [TA393,CREDENTIAL PHISHING,GULF TARGETS,HACKERS FOR HIRE]
---

## Killing Me Softly: TA393 Hackers-for-Hire Cultivate Gulf Targets for Credential Phishing

Since November 2025, Proofpoint Threat Research has tracked a cluster of espionage-motivated activity called **TA393**, which primarily targets government, investment, and energy organizations in the United Arab Emirates and Saudi Arabia, along with consultancies, law firms, and advisory institutions that work with them.

TA393 uses benign conversation-starter messages without links or attachments to establish contact before delivering a credential phishing link after the target responds. This activity likely aligns with an actor operating out of the UTC+3 timezone. The group is suspected to be a hacker-for-hire group operating on behalf of one or more unidentified clients. TA393 overlaps with a hacker-for-hire group publicly reported by Bellingcat as **Bahamut** and activity reported by Lookout, with roots dating back to at least 2016.

Gulf government and sovereign investment institutions can be high-value targets for espionage-motivated phishing activity. These entities work on regional foreign policy, energy export strategy, and large investment decisions within a relatively small sector and among a limited set of individuals. Mailbox access and subsequent credential harvesting can satisfy most collection requirements against a diplomatic or investment target; it delivers communications, contacts, and attachments without the operational overhead of maintaining malware on a managed device.

TA393 often sends benign conversation-starter emails to establish contact, validate recipient engagement, and collect basic telemetry such as message-open activity and client metadata. This serves to build a rapport with the target prior to sending a phishing link or attachment.

In campaigns containing URLs, the infection chain terminated in a credential harvesting page built on **EvilGinx** - an adversary-in-the-middle framework that proxies the target's request session to the legitimate Microsoft login flow in real time, including the MFA prompt. The landing pages were protected by server-side browser fingerprinting and geofencing, and the actor varied the delivery path to make the initial link appear more credible. In January 2026, TA393 routed the phishing link through an open redirect on a government digital identity, so the delivery URL began on that platform.

In addition to desktop targeting of corporate mailboxes, several campaigns targeted personal devices. In March 2026, TA393 sent a device authentication lure by SMS to a geofenced page aiming to harvest Apple credentials. Another webpage hosted a Signal device-pairing QR code that, if scanned, would pair the target's messaging app to an actor-controlled device, giving persistent read access without capturing credentials. These Apple- and Signal-themed harvesting pages are also documented in public reporting by Lookout and Access Now.

Examining the text in phishing emails shows that the operators likely have no native Arabic capability. The message bodies contained leftovers of Google Translate's own DOM attributes around every Arabic string, including Google internal tracking tokens. The operators likely translated their lures to Arabic in a browser, pasted the results into the mail composer, and shipped it with the markup attached. Long-form lures were written in polished, professional English likely copied from real templates, while the operators' own follow-up messages are informal and prone to errors.

For more detailed insights, check out the full article: [Read full article](https://www.proofpoint.com/us/blog/threat-insight/killing-me-softly-ta393-hackers-hire-cultivate-gulf-targets-credential-phishing)