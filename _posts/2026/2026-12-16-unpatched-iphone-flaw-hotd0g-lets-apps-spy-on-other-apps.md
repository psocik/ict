---
title: Unpatched iPhone Flaw 'Hotd0g' Lets Apps Spy on Other Apps
date: 2026-12-16
categories: [SECURITY]
tags: [IPHONE,SECURITY,VULNERABILITY,MALWARE,APPS]
---

## Unpatched iPhone Flaw 'Hotd0g' Lets Apps Spy on Other Apps 🚨

A security researcher has revealed a critical vulnerability that allows malicious apps installed on your iPhone or iPad to read and alter data held by other applications. Apple has yet to confirm a fix, and the code demonstrating how to exploit these flaws is now publicly available.

### The Vulnerability Explained 🔍
Researcher Simon Munch discovered a method to bypass restrictions using a chain of zero-day vulnerabilities, dubbed **Hotd0g**. This bug chain consists of two main components:
- **Missing Permission Check:** A background process coordinating Shortcuts exposes a service with approximately 70 methods, one of which resolves file "bookmarks" supplied by any requesting app. A similar method checks app permissions, but the vulnerable one does not, allowing any app to make requests.
- **Path Traversal Vulnerability:** This vulnerability in the photo file provider enables access to the containers of other apps and the user's Library folder. The missing permission check allows an app to reach the provider, while the path traversal vulnerability permits access to files outside its restricted space.

To exploit these flaws, an attacker must install a malicious app on your device, potentially tricking you into doing so.

### Independent Verification ✅
Developer Christoph Kolbicz independently demonstrated this flaw in a file manager app called **WQ Files**. He tested various versions of iPadOS and iOS, noting that the vulnerability appears to remain unfixed in the stable release of iOS 27.3. Munch reported the vulnerability to Apple on July 24 and went public 140 days later without a confirmed fix.

### Precautions to Take ⚠️
While there are no confirmed reports of attackers exploiting Hotd0g, the availability of the exploit code poses a significant risk. Here are some steps you can take to protect yourself:
- **Install Apps from Official Sources:** Only download apps from the official App Store and avoid those from unknown developers.
- **Keep Your Device Updated:** Regularly check Settings > General > Software Update and install updates as soon as they are available.
- **Be Cautious of Fake Tools:** Avoid downloading "Hotd0g checker" or similar tools, as attackers often exploit such news with fake detectors.
- **Review Installed Apps:** Delete any suspicious apps or those you no longer use.
- **Beware of Unsolicited Links:** Be cautious with unexpected download links in texts, emails, or social media messages.

For more details, you can read the complete article [here](https://www.malwarebytes.com/blog/bugs/2026/12/unpatched-iphone-flaw-hotd0g-lets-apps-spy-on-other-apps).