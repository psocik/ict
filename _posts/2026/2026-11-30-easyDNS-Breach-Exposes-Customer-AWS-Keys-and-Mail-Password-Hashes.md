---
title: easyDNS Breach Exposes Customer AWS Keys and Mail Password Hashes
date: 2026-11-30
categories: [SECURITY]
tags: [EASYDNS,BREACH,AWS,SECURITY,PASSWORDS]
---

## easyDNS Breach Exposes Customer AWS Keys and Mail Password Hashes 🚨

A breach at easyDNS has exposed the AWS keys customers stored with the Canadian domain registrar and DNS provider, along with customer contact data and password hashes from its easyMail service. The company reported an unauthorized login to its AWS account last Wednesday morning, coinciding with customer reports of unauthorized use of their stored keys. **If you have an AWS key in the registrar's control panel, rotate it now!** Additionally, easyMail users should change their passwords immediately.

The exposed data varies by customer and may include:
- Names
- Email and postal addresses
- Phone and fax numbers
- Limited billing data (last four card digits, expiry date, postal code, billing name, address, and phone number)

During its investigation, easyDNS found that the breach extended beyond just the AWS keys. Importantly, **no credit card numbers were obtained**, and control-panel passwords, REST API keys, dynamic DNS tokens, and account recovery codes were not compromised either. Control-panel passwords are being reset at the next login as a precaution.

The stored keys exist due to easyRoute53, which synchronizes DNS records between the registrar and Amazon Route 53. Customers paste their AWS access key ID and secret access key into the control panel for this service. A stolen key can act as a working credential for the customer's AWS account until it is revoked or rotated.

easyDNS stored easyMail password hashes as unsalted SHA-256, which may be vulnerable to cracking due to weaker passwords. Following OWASP's password storage guidelines, easyMail passwords have now been hashed with SHA-512-CRYPT using unique salts and 50,000 rounds, enhancing security going forward. However, this does not protect the already exposed passwords, so a password change is still necessary.

For affected customers, here are four crucial steps to follow:
1. **Rotate any AWS key** stored in the control panel: create a new key, update the applications that use it, then deactivate and delete the old one.
2. **Check your AWS account** for any unauthorized activity.
3. **Change your easyMail password**, and any other service where you may have reused it.
4. **Complete the forced control-panel password reset** at your next login.

This incident highlights the risks associated with long-term access keys. AWS recommends granting outside services access via IAM roles and temporary credentials instead of long-term access keys to mitigate such risks.

For more details, read the full article here: [Read full article](https://thehackernews.com/2026/11/easydns-breach-exposes-customer-aws.html)\n