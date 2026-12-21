---
title: A Not-So-Secret Key Exposed Every Govee Smart Device
date: 2026-12-18
categories: [SECURITY]
tags: [GOVEE,SECURITY,VULNERABILITY,SMART DEVICES]
---

## A Not-So-Secret Key Exposed Every Govee Smart Device 🌐

According to a recent report, a security researcher claims he could have taken control of every Govee smart device worldwide due to a secret key that was simply the name of the company's app. Sammy Azdoufal, a Barcelona-based researcher who refers to himself as an "accidental hacker," discovered this flaw. The Verge investigated Azdoufal's claims and confirmed his findings.

The "secret" that unlocked everything was the string **"GoveeHome,"** the app's name, hard-coded as a symmetric key. In his own words, **"Even a 14-year-old kid can find this one."**

Azdoufal demonstrated the flaw to two Verge writers. From Spain, he spelled out **"I See You"** on a colleague's backyard lights and turned off her outdoor lighting. He even activated a Govee kettle, although its built-in safety feature prevented it from boiling dry. Additionally, he turned on a water timer at one writer's house and pinpointed another writer's address almost precisely using location data from Govee's cloud service.

He achieved all this by silently **"sharing"** their devices with his own account, without any notifications sent to the writers. Azdoufal stated he could have accessed **37 million devices** and collected **14.7 million email addresses.** He also pointed out that an insecure password reset process could have allowed him to take over accounts.

Govee has stated that they found no evidence of anyone exploiting these flaws. They addressed the root cause within three days and resolved most critical security issues within another nine days. They have published security advisories, including **CVE-2026-127225** and **CVE-2026-127226.** The remaining fixes are expected by the end of Q1 2027. Govee referred to the key as an **"oversight in our development process."**

The company assured **9to5Mac** that they take these findings seriously. They prioritized addressing the most pressing security issues, which have now been resolved through improvements to account authentication, password reset verification, and enhanced security across certain applications and cloud services. They have found no evidence that these vulnerabilities were exploited or that customer data was accessed without authorization.

### User Recommendations 🔒

Users can take steps to reduce risk:
- Check sharing lists by opening each smart home app and looking for guests or shared users you don't recognize. Remove them.
- Update apps and firmware by installing Govee's updates as they arrive.
- Secure your account by using a unique password and enabling two-factor authentication where available.
- Treat location data as sensitive by turning off precise location in smart home apps if schedules still work without it.
- Protect high-risk devices by choosing those with built-in safety features and avoid running them unattended.
- Segment and prune by keeping smart devices on a separate guest Wi-Fi network if possible, and delete accounts and remove devices you no longer use.

For more details, check out the full article: [Read full article](https://www.malwarebytes.com/blog/bugs/2026/12/a-not-so-secret-key-exposed-every-govee-smart-device-on-the-planet) 
