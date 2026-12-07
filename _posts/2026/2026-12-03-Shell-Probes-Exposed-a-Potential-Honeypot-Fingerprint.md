---
title: Shell Probes Exposed a Potential Honeypot Fingerprint
date: 2026-12-03
categories: [RESEARCH]
tags: [SHELL,HONEYPOT,SECURITY,SSH]
---

## Shell Probes Exposed a Potential Honeypot Fingerprint

An SSH visitor tested several shell features on my DShield honeypot, then uploaded a miner-related file named `.16`. Cowrie returned unusual responses, but the upload continued. Was the client identifying a honeypot or checking which commands would work? Honeypot fingerprinting means identifying a decoy through differences from a real system. To test that possibility, I replayed only the harmless shell probes in isolated Linux shells and Cowrie. The experiment found a repeatable response pattern that separated the tested Cowrie instance from the real shells. The same pattern appeared in the original recordings. The malicious file was not loaded into the lab or executed.

The main example began at 04:12:34 UTC on October 27, 2026, when 195.178.110.228 connected. Cowrie accepted root with the password 12345678. Cowrie emulates an SSH service, so this acceptance describes the honeypot interaction, not access to the host's real root account. All events below belong to session 2df91194d868. The visitor sent 4 rounds of shell checks. Each round tested simple output, arithmetic, the shell's process ID, positional arguments, and a function call, then printed a completion marker. The first 2 rounds used `sh -c` and `printf`; the next 2 used direct `echo` commands. Changing the method may have been an attempt to get usable output when the first method did not work.

The arithmetic expression in Listing 1 should produce 126074. The marker before it lets a client locate the response among prompts and other output. Cowrie returned the marker followed by `)` instead. Other checks also exposed differences in shell behavior. The control marker could establish that responses are getting through. The remaining checks test shell behavior. A client could use the results to choose working commands or flag an emulated environment. Switching to direct `echo` is consistent with trying another method, although a fixed sequence would look the same.

The upload continued after the unusual responses. That argues against a simple rule that always stops before uploading when any probe fails. It does not rule out detection followed by a later change, or a client that records the result without stopping. The failed permission change provides another possible reason the session ended before a launch command. The experiment asked a narrower question than whether the attacker detected Cowrie: could these probes distinguish its emulated shell from ordinary Linux shells? That question can be tested without running the uploaded file or recreating the attacker's program.

I replayed 24 harmless checks from the main session: 4 rounds, each containing a control marker, arithmetic, a process ID, positional arguments, a function call, and a completion marker. The first trial used the original commands. In 2 additional trials, I changed the markers and arithmetic operands to check whether the pattern depended on the original values. Each test mode therefore received 72 checks. Its generated commands were compared with the saved test inputs and matched all 72 exactly. The comparison used Bash 5.1 and Dash 0.5.11 on Ubuntu 22.04.5, BusyBox 1.37.0 ash on Alpine 3.24.2, and an official Cowrie 3.1.4 container. Bash and Dash were each tested in batch and interactive modes; BusyBox used batch mode.

[Read full article](https://isc.sans.edu/forums/diary/[Guest%20Diary]%20Shell%20probes%20exposed%20a%20potential%20honeypot%20fingerprint/33546/)\n