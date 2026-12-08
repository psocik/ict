---
title: Catching AS-REP Roasting Before the First Ticket Is Requested
date: 2026-12-07
categories: [RESEARCH]
tags: [AS-REP,ROASTING,ACTIVE-DIRECTORY,SECURITY,DETECTION]
---

## Catching AS-REP Roasting Before the First Ticket Is Requested

Active Directory (AD) remains one of the most targeted components in enterprise environments. Adversaries continue to evolve their methods, frequently cycling through different scripts and utilities to avoid signature-based defenses. Nevertheless, attack methods remain surprisingly static. It is this very stability that enables predictable, technique-focused detection. This blog examines **AS-REP Roasting**, a credential harvesting technique that targets Active Directory user accounts configured with Kerberos preauthentication disabled. When this misconfiguration exists, an adversary can request a ticket granting ticket (TGT) for that account without knowing its password.

Part of the domain controller's reply is encrypted with a key derived from the user's password, and that encrypted data can then be subjected to offline brute-force cracking, potentially yielding valid credentials that enable lateral movement and privilege escalation across the environment. Traditional security monitoring approaches often rely on detecting specific attack utilities through static signatures, known file hashes, or command-line patterns. While this provides value against known threats, it creates a fundamental blind spot: the moment an adversary changes their tooling, those detections fail. AS-REP Roasting is a technique that can be executed through a wide variety of mechanisms, and the underlying network behavior remains virtually identical regardless of what delivers the attack.

Before an attacker can roast an account, they need to know which accounts are roastable. That means asking the directory: an LDAP query for user accounts with the "Do not require Kerberos preauthentication" flag set (userAccountControl bit 4194304). Trellix Network Detection and Response (NDR) inspects LDAP traffic to domain controllers and flags this query on the wire. Because the detection keys on the query itself rather than on a tool fingerprint, it does not depend on which script sends it. 

Trellix NDR alerts on both north-south traffic (in and out of the network) and east-west traffic (between internal hosts). Here, the query travels east-west, from a compromised workstation to the domain controller, so NDR flagged the attack at its reconnaissance stage, before any ticket was requested or cracked. The AS-REP Roasting behavior is accurately mapped to technique T1558.004, demonstrating that detection is technique-oriented rather than tool-specific.

To defend against AS-REP Roasting, security teams should re-enable preauthorization, and find the affected accounts with the LDAP filter userAccountControl:1.2.840.113556.1.4.803:=4194304. Additional key steps include investigating affected systems, enforcing strong password policies and MFA, monitoring Kerberos authentication logs, implementing additional Kerberos security controls, and deploying network-layer detection such as Trellix NDR to catch AS-REP Roasting no matter which tool the attacker uses.

[Read full article](https://www.trellix.com/en/blogs/research/catching-as-rep-roasting-before-the-first-ticket-is-requested/) 
