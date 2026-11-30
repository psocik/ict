---
title: Backdoored PHP Obfuscator
date: 2026-11-29
categories: [CYBERSECURITY]
tags: [MALWARE,PHP,OBFUSCATION,SECURITY]
---

## Backdoored PHP Obfuscator

One of our readers, Patrick Scholing from DNSBunker.org, spotted an interesting tool that does more than simply obfuscate code: **obfuscator.tools**. This website hides some extra goodies in the obfuscated code. Being obfuscated, the introduced backdoor may go unnoticed. The result is quite a bit longer than what was started with, but it is not unusual for obfuscation to increase the code size.

The obfuscation method selected is a simple base64/gzip combination. For simple deobfuscation, the 'eval' was replaced with 'print'. It was then noted that the original code remains at the end as the last line, and the code will appear to work 'just fine.' However, a few extra lines have been added. These extra lines will send the full URL of the page to [siyahi.top/ghost](https://siyahi.top/ghost/) and introduce a simple arbitrary file upload feature that is triggered by the 'mrz' URL parameter. The uploaded file will be saved as 'mrz.php'.

The website used for command and control, siyahi.top, appears to be a compromised construction company website. But the 'default' mailing address and the website's overall boilerplate look and feel may indicate that this is just a decoy to make the malicious site appear harmless during cursory inspection. A request was sent to the attacker's collection script attempting to 'seed' it with a specific URL, but so far (about an hour later), no request was seen for the specific URL.

[Read full article](https://isc.sans.edu/forums/diary/Backdoored%20PHP%20Obfuscator/33556/) 

🚀 Stay safe and keep your systems secure!