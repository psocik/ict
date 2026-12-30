---
title: Iphone Stealer Hides Server List Using Logos
date: 2026-12-29
categories: [CYBERSECURITY]
tags: [IPHONE,MALWARE,SECURITY,DATA-THEFT]
---

## Iphone Stealer Hides Server List Using Logos

🚨 **iVerify** is tracking an active campaign that utilizes stolen images of well-known logos to conceal the command-and-control (C2) servers of an iPhone data stealer. The **P7 iPhone stealer** captures saved passwords, cryptocurrency wallet data, and WeChat messages, sending them to these C2 servers.

Earlier versions had the server address hardcoded, but the new version downloads a logo from public cloud storage and retrieves the current list of C2 servers from data hidden within its pixels. This same infrastructure also collects data from a second stealer targeting older iPhones, which report iOS versions 13 to 17. We assess with high confidence that this exploit originates from **Coruna**, the iOS exploit kit that Google described in March 2026.

The **P7 iPhone stealer** now conceals its server list inside logos from **Nike**, **Facebook**, and **Telegram** across 25 cloud storage buckets. This allows the operator to change servers simply by replacing an image. We have decoded three of these images: a Nike swoosh, a Facebook logo, and a Telegram logo. Each logo corresponds to a different channel or customer account of the same **DarkSword-derived** exploit kit. Report URI has decoded lists from 33 additional channels, bringing the total to 36, all stored in the same set of 25 buckets at **Amazon**, **Alibaba**, and **Tencent**. Blocking today's servers is insufficient, as the operator can replace every C2 server by uploading a new picture.

AWS has disabled its six buckets, but the remaining 19 at Alibaba and Tencent were still operational at the time of publication. The stealer carries 25 encrypted bucket addresses and does not include a server address. It randomly selects a bucket, downloads a 512 by 512 pixel PNG, and falls back to other buckets if the first does not respond. To anyone monitoring the network, this appears as a phone fetching a valid image from a reputable cloud provider. The code extracts the lowest bit of every red, green, and blue value, combining these bits together. Altering that bit changes a color too subtly to be noticed.

The stealer operates within **SpringBoard**, the process responsible for rendering the iPhone home screen, and continues running until the phone restarts. It begins collecting data without waiting for a command, targeting items such as the keychain (which stores saved passwords and tokens), data from cryptocurrency wallets (verified against a list of 62 app identifiers), **Apple Notes**, and photo thumbnails if a wallet app is installed. It also collects WeChat message databases, images from WeChat, WhatsApp, and Telegram, along with the list of installed apps.

Security teams are advised to block the listed domains and specific bucket hostnames. Users should update to **iOS 27.3.1**, or to **iOS 18.7.13** on iPhones that cannot run iOS 18. The oldest supported iPhones, which cannot run iOS 18, require **iOS 16.7.16** or **iOS 15.8.8**. Apple addressed vulnerabilities exploited by Coruna on those devices in March 2026.

For more details, [Read full article](https://www.iverify.com/blog/iphone-stealer-hides-server-list-nike-facebook-telegram-logos).