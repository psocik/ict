---
title: Germany Sends Security Alerts to Keenadu-Infected Android Devices Using the Backdoor Itself
date: 2026-12-16
categories: [SECURITY]
tags: [GERMANY,ANDROID,KEENADU,SECURITY,MALWARE]
---

## Germany Sends Security Alerts to Keenadu-Infected Android Devices 🚨

Germany's Federal Office for Information Security (BSI) has begun displaying warnings on the screens of Android devices infected with **Keenadu**, a backdoor that ships from the factory in the firmware and preinstalled apps of low-cost tablets. 

According to the report, the agency sends commands to the malware itself, over connections it has rerouted to its own servers, and the malware draws the warning on the screen. The notices began appearing today. The genuine notice asks for nothing; it needs no tap on a link, no password, and no banking details. A pop-up that asks for any of those is not from the agency.

In its English version, the banner opens with the words "Potential malware has been detected on this device!" according to the notification code the agency has published. It cannot be closed for 15 seconds, and once it is closed, a reminder stays in the status bar, in German or English depending on the device's language.

Under Section 16 of the BSI Act, the BSI ordered German internet providers to reroute traffic between infected devices and the operators' control servers to servers operated by the agency, a technique called **sinkholing**. The attackers can no longer reach those devices or push new malware over those connections, the agency said in its press release. The federal data protection commissioner (BfDI) approved the measure, stating in an approval notice that the malware can steal data and secretly enable cameras and microphones.

Keenadu came to light in a February disclosure by Kaspersky, which believes the code was planted during the firmware build process as part of a **supply-chain attack**. The code injects itself into Zygote, the process that starts every Android app, so a copy of the malware runs inside each app on the device. This position gives its operators what the researchers called "virtually unrestricted control over the victim's device." So far, it has mostly been used for advertising fraud and redirecting searches to engines controlled by the attackers.

The company said in a November telemetry report that it found Keenadu on more than **220,000 devices** in the first ten months of 2026. A separate analysis by Sophos counted more than **500 compromised Android devices** across nearly **50 low-cost models** in **40 countries** as of March 4. Its detections found the backdoor in the system launcher apps of models from brands such as **BLU** and **Ulefone**.

None of these repairs an infected device. Keenadu sits in the firmware, where antivirus scans and factory resets do not reach it, the agency says. The infected system library cannot be removed with Android's standard tools, according to the February technical analysis. A tablet that shows no warning is not proven clean either: the notice reaches only devices whose malware actually contacts the rerouted servers.

For a device that shows the warning, or a model an owner suspects, the agency's advice is to:
- Turn off Wi-Fi and mobile data
- Enter no passwords, banking details, or other sensitive information on the device
- Ask the manufacturer whether a clean firmware update exists for the exact model
- Change the passwords for email, Google, banking, and other accounts used on it, from a different, trusted device
- Install clean firmware, or replace the device if no update exists.

[Read full article](https://thehackernews.com/2026/12/germany-sends-security-alerts-to.html) 