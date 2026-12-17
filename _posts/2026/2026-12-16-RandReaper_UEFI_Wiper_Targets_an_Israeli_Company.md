---
title: RandReaper UEFI Wiper Targets an Israeli Company
date: 2026-12-16
categories: [CYBERSECURITY]
tags: [MALWARE,UEFI,SECURITY,ISRAEL]
---

## RandReaper: UEFI Wiper Targets an Israeli Company 🚨

In late March 2026, a construction and device manufacturing company in Israel was targeted with new UEFI data-wiping malware written in Rust. The wiper was deployed across multiple machines within the company's network, with a clear goal: to render systems inoperable. This activity was briefly covered under the code name **Rusty Boots** in our Q4 2025-Q1 2026 APT Activity Report. In this blog post, we revisit the incident and take a closer look at the activity and the inner workings of the wiper, which we named **RandReaper**.

While we could not attribute this activity to any known APT group, its targeting and the malware's technical characteristics resemble those typically observed from Iran-aligned groups that deploy destructive tooling, like wipers. For now, the initial vector remains unknown, and it's unclear how the attackers achieved actual execution of the RandReaper wiper, as it's not signed and its execution would be denied by UEFI Secure Boot, which should be enabled by default on most devices shipped with Windows 10 or Windows 11. We haven't observed any signs of potential exploitation that would allow attackers to bypass the UEFI Secure Boot feature on the compromised systems.

In March 2026, we observed a malicious UEFI wiper together with its installer, both developed in Rust, deployed across multiple machines within the network of a construction and device manufacturer in Israel. The goal of the installer is to identify the firmware type (UEFI or legacy BIOS) and then proceed to wipe drives on the compromised system in a firmware-specific way. The installer was always deployed as `%userprofile%\Desktop\Outlook_Installer.exe`, and its purpose is to determine the firmware type and then deploy the final wiper component accordingly. To detect the firmware type, it invokes the **GetFirmwareType** Windows API function. On legacy BIOS machines, the installer tries to rewrite the physical disk accessed through `\.\\PhysicalDrive0` with zeros. When done, it rewrites the Master Boot Record with a short piece of code.

The UEFI wiper's goal is straightforward as well - to rewrite all block devices on the system, which includes all fixed and removable disk drives, with random data. To generate random data, the wiper takes advantage of the **RDRAND** CPU instruction. First, it checks whether the CPU supports this instruction by evaluating CPU features. It executes the **CPUID** instruction with EAX set to 0x01 and checks whether the RDRAND instruction is supported by testing bit 30 in ECX. If not supported, the wiper does not wipe data; if supported, it rewrites each device with random data generated using the RDRAND instruction. During the process of rewriting data, the wiper shows a fake **CHKDSK** message.

RandReaper demonstrates that targeting the UEFI boot process does not necessarily require an advanced threat actor or sophisticated tooling. Its implementation flaws and the fact that the Rusty Boots operators did not even test the installer properly point to a relatively unsophisticated operation, yet one that might still have achieved its destructive objective under the right circumstances. Organizations should ensure that UEFI Secure Boot is enabled wherever possible, apply firmware updates promptly, and retire hardware that no longer receives vendor support and security patches. Monitoring for unexpected changes to the boot chain and EFI System Partition can help defenders detect UEFI threats early, before a wiper or bootkit has the chance to execute.

[Read full article](https://www.eset.com/blog/en/research/randreaper-uefi-wiper-targets-israeli-company/)  
