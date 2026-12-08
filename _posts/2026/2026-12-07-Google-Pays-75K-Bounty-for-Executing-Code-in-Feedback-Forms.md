---
title: Google Pays $75K Bounty for Executing Code in Feedback Forms
date: 2026-12-07
categories: [SECURITY]
tags: [GOOGLE,BOUNTY,SECURITY,VULNERABILITY]
---

## Google Pays $75K Bounty for Executing Code in Feedback Forms

A security researcher has earned a **$75,000 reward** from Google after discovering that its web form service interpreted user input as template code, ultimately enabling remote code execution. 🚀  

The Chocolate Factory's mistake, known as **server-side template injection**, allowed the researcher to exploit other weaknesses in the application. Austrian security researcher **Simon Koeck** explained in a post on Monday how he stumbled upon the bug, which could potentially have given him access to internal Google services.

Koeck's investigation began when he spotted a form submission URL in the content security policy for the YouTube blog. The URL pointed to a separate App Engine application running Google's **Formbox** service, which turned out to be vulnerable to template injection. Discovering the vulnerability took some trying, as the form's error page correctly escaped HTML special characters. However, Koeck found that the page still evaluated Django template expressions supplied by users and discovered another weakness that allowed him to proceed.

> "The form's error page treated submitted answers as Django template code instead of plain text," Koeck explained in an email to The Register. "Formbox also ran stored form definitions through Python's eval, which turned database write access into code execution."

To see how well his discovery worked, Koeck built a script to snag an access token, which he was able to do. With the token, he further found credentials for a Google service account that had privileged access to a number of Formbox-linked services. 

> "Internal Google App Engine deployments like this often have access to Stubby, Google's internal remote procedure call system," Koeck explained. In other words, code that runs in Formbox could directly call any number of internal Google services well beyond what the account's actual permissions allow. Koeck said he decided not to go any further once he made this discovery, as nothing further was needed to prove the bug he had found.

Google fixed the bug in late November and, as mentioned above, paid him **$75,000** for his discovery. The latest reward brings Koeck's earnings from two Google vulnerabilities reported this year to **$165,000**, following another RCE flaw he disclosed in October. That discovery netted him **$90,000** after he uncovered a Flask session cookie containing its own signing key. The exposed key, combined with unsafe deserialization, enabled remote code execution on Google's developer documentation platform.

[Read full article](https://www.theregister.com/security/2026/12/07/google-pays-75k-bounty-for-executing-code-in-feedback-forms/5315091)