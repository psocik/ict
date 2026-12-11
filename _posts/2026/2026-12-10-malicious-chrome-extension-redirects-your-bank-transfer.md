---
title: Malicious Chrome Extension Redirects Your Bank Transfer
date: 2026-12-10
categories: [CYBERSECURITY]
tags: [MALWARE,CHROME,BANKING,SECURITY]
---

## Malicious Chrome Extension Redirects Your Bank Transfer

According to Cleafy researchers, **WalletLink** is a fraud kit built around a malicious Chrome extension that can change the recipient and amount of a bank transfer. The researchers identified **14 banking applications** targeted by WalletLink. Imagine you log in to your bank, enter a payment, and approve it. Everything looks right. But the account number that reaches the bank isn't the one you typed. The amount may have changed, too. 🚨

The researchers discovered two distribution methods for the extension: the **fake invoice**, where a phishing email carried an attachment that used a misleading double extension, `.pfd.js`, and the **fake bot check**, which uses ClickFix social engineering. This starts a PowerShell process that installs the extension. The WalletLink extensions the researchers found had names starting with "Cloud" followed by a random string. Their capabilities included reading what you do in the browser and changing what you see on the page, stealing cookies, OAuth tokens, and credentials, and reaching beyond the browser through Chrome's native messaging feature, which lets the extension talk to a helper program on Windows. Through it, attackers can run commands on the PC. 💻

The researchers found that the code used to change what you see on a banking site was specific to that site. As they put it, "every module is purpose-built for its target." These modules can swap in the attacker's account details when you confirm a transfer, sometimes changing the amount, then mask later screens so you still see the details you entered. Additionally, they can steal logins and trick you into revealing details used to verify your identity. One variant even replaces the bank's support phone numbers so you call the attackers, while others use operator-driven overlays to show fake wait screens, one-time-password prompts, or lock screens while your login is used elsewhere. 🔒

WalletLink bypasses the Chrome Web Store and its reviews and also does not use the Manifest V3 limits. To stay safe, **never paste a command into the Run box, PowerShell, or Terminal** because a web page tells you to, and be careful with unexpected emails and attachments, even from senders you know. Check your installed extensions for anything you didn't add, especially names starting with "Cloud." If you find WalletLink, removing the extension alone isn't enough. Cleafy recommends wiping the PC and resetting affected passwords from a clean device. If your bank asks you to approve a transfer through a separate channel, such as its mobile app, check the payee, account number, and amount against what you meant to send. 📱

[Read full article](https://www.malwarebytes.com/blog/threat-intel/2026/12/malicious-chrome-extension-secretly-redirects-your-bank-transfer-to-attackers)