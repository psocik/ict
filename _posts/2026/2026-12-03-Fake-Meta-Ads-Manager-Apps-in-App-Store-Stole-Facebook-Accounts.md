---
title: Fake Meta Ads Manager Apps in App Store Stole Facebook Accounts
date: 2026-12-03
categories: [SECURITY]
tags: [META,FACEBOOK,APPS,SECURITY,APPLE]
---

## Fake Meta Ads Manager Apps in App Store Stole Facebook Accounts

Apple has removed 19 fake ad management apps from the App Store that impersonated Meta's Ad Manager to steal access to Facebook accounts. 🚫📱 Two of them, **AdCampaign Analytics** and **Ads Manager Marketing Suite**, appeared as paid App Store search results above Meta's official app for more than one day.

According to researcher **Hussein Saleh**, Apple approved the lookalike apps for distribution on the App Store between **November 18 and 30**. The malicious listings that appeared on the App Store featured descriptions resembling ordinary business tools, but once launched, they switched to a Meta-branded Facebook sign-in screen. Saleh spotted the campaign and tested some of the apps to find that the malicious behavior was built into the apps and required no post-install updates. 

The apps opened Facebook's genuine login page inside a browser they controlled, and at least three of them featured code and strings consistent with session-cookie theft. **"The apps open the real facebook.com login inside their own browser, so they can read Facebook's session cookies,"** Saleh explains. **"All three I downloaded contain those cookie names (c_user, xs, datr...) and storage keys like saved_fb_c_user. Two-factor authentication doesn't help,"** the researcher notes. 

Saleh even logged in with a test account and noticed that the threat actors hijacked it within hours, then used it to promote risky destinations. ⚠️

Saleh reports that device mode can influence what these apps display. His testing revealed that when the host was set to airplane mode, the apps worked as harmless business tools. Once an internet connection became available, they turned into Meta Ads Manager within seconds. Saleh had previously reported a similar campaign involving fake Meta apps to Apple in **July 2025**, but says the same technique has resurfaced.

He added that Apple even tightened its App Store rules regarding hidden features and misleading representation six weeks before the most recent wave, but the actor still managed to bypass them. After receiving no response to his latest reports, the researcher shared his findings with **BleepingComputer**. The consumer tech giant removed the 19 apps from the App Store shortly after but did not answer our questions or respond to our repeated requests.

Saleh commented that simply removing the malicious apps does not address the problem, as, in his experience, they return to the App Store using different names and publishing accounts. **"Every time I sent Apple a new app, they removed that one, and within a few days new ones appeared, approved by review the same way,"** Saleh told BleepingComputer. **"I kept reporting new apps every few days, and Apple kept removing them one at a time."**

The general recommendation to keep safe from fake apps is to download business tools only from the vendor's official page and avoid products from unknown publishers or those with few reviews. 

[Read full article](https://www.bleepingcomputer.com/news/security/fake-meta-ads-manager-apps-in-app-store-stole-facebook-accounts/) 