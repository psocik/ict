---
title: A Malicious Script Was On Restaurant Ordering Pages Built On Lunchbox
date: 2026-12-23
categories: [CYBERSECURITY]
tags: [MALWARE,RESTAURANT,SECURITY,JAVASCRIPT]
---

## A Malicious Script Found on Restaurant Ordering Pages Built on Lunchbox

🚨 **Source Defense researchers** have discovered a **malicious JavaScript file** that was loaded on restaurant ordering pages built on **Lunchbox**, an online-ordering platform. This issue was identified on **December 9 and December 11, 2026**. An archived page from **December 4** had a tag for a different file in the same position. Fortunately, the script was no longer present on any of the pages checked on **December 23**.

The Lunchbox pages examined that day also included code that blocks **WebRTC**, a browser technology used in this campaign to deliver card skimmers and transmit stolen data. The script's code contained a list of **84 ordering websites**, with **82** of them running the same Lunchbox storefront.

### Key Findings:
- The script is the same loader documented in the **WebRTC skimming campaign** reported earlier this month.
- It activates only on phones and small touch screens, ensuring it targets vulnerable devices.
- The malicious address blends in with legitimate requests to `features.lunchbox.io/api/frontend`.
- The script identifies itself as **"quickfetch" version 1.3.0**, previously used against KÜHL, Penn Station, and Spectrum.

### Security Measures:
All **82 listed Lunchbox sites**, along with **catering.hawaiianbros.com**, now have two protections:
- A script at the top of the page that disables the browser's **WebRTC functions**.
- A **Content Security Policy** that includes `webrtc 'none'`.

These protections were not present in the archived order.alidoronyc.com page from **December 11**. The earliest copies with the blocking script are from **December 20**. None of the pages loaded on **December 23** contained the tags `jehowo[.]com` or `mamann-static`.

For more detailed information, you can read the full article here: [Read full article](https://sourcedefense.com/resources/sd-research/a-malicious-script-was-on-restaurant-ordering-pages-built-on-lunchbox/)