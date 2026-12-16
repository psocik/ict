---
title: Apple iOS 27.3 Brings Back iCloud Private Relay Bug Exposing Real IP Addresses
date: 2026-12-15
categories: [TECHNOLOGY]
tags: [APPLE,IOS,SECURITY,PRIVACY,BUG]
---

## Apple iOS 27.3 Brings Back iCloud Private Relay Bug 🚨

Apple has reintroduced the iCloud Private Relay IP address leak bug with the latest release of iOS. The iPhone maker, on Monday, shipped iOS 27.3 with numerous security fixes, along with an improved Siri AI, a revamped Health app, and new features to Safari, including an Adaptive Dark Mode and a new Global Privacy Control option that allows the browser to ask websites users visit not to sell or share their personal information. Unfortunately, the update has also brought back a bug that Apple addressed with the release of iOS 26.6.1 and macOS 26.6.2 earlier this August, and remained so until iOS 27.2.1.

Security researchers Talal Haj Bakry and Tommy Mysk have described the situation as a "regression" that causes iCloud Private Relay to leak a device's real IP address through WebTransport. iCloud Private Relay is designed to limit IP address-based tracking on Apple devices. Bundled as part of the iCloud+ subscription, the feature makes use of two separate relays so that no single party, including Apple, can link a user's IP address to a website they visit. In August, the researchers flagged three different ways through which a user's real IP address is leaked even when iCloud Private Relay was enabled: DNS prefetching, WebAuthn Related Origin Requests, and WebTransport.

The WebKit information disclosure issue, assigned the CVE identifier CVE-2026-65352 (CVSS score: 4.3), was subsequently addressed by Cupertino with improved state management. The security researchers, in an X post published following the official release of iOS 27.3, noted major changes to WebTransport in WebKit, as part of which Apple appears to have revived the bug. Prior to these changes, WebTransport bypassed proxy configurations entirely and leaked the device's real IP address in iOS Tor browsers and Psylo. In iOS 27.3, WebTransport now respects the proxy configuration and will only establish a connection if a compatible HTTP/3 proxy server is available. Otherwise, the connection fails rather than bypassing the proxy.

Haj Bakry and Mysk have theorized that some of the commits that were made to address the original Private Relay leaks may not have been incorporated into the code branch that introduced these WebTransport proxy changes. Until an official patch is released, the primary mitigation to counter the IP address leak is to enable Lockdown Mode, which disables WebTransport entirely, thereby rendering the attack ineffective.

[Read full article](https://thehackernews.com/2026/12/apple-ios-273-brings-back-icloud.html)