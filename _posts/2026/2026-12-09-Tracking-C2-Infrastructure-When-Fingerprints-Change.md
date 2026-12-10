---
title: Tracking C2 Infrastructure When Fingerprints Change
date: 2026-12-09
categories: [RESEARCH]
tags: [C2,INFRASTRUCTURE,SECURITY,TEAM-CYMRU]
---

## Tracking C2 Infrastructure When Fingerprints Change

This report illustrates a method for tracking command-and-control (C2) infrastructure, even if a server's appearance has been modified. As large language models (LLMs) make X.509 certificate and open port banner rotation easier for adversaries, Team Cymru assesses that defenders will discover increasingly ephemeral and polymorphic infrastructure. However, while adversaries can easily alter a server's static attributes, modifying the server's underlying network traffic patterns remains a significant challenge.

By pairing infrastructure fingerprinting with external NetFlow analysis, defenders can follow a C2 server to the hosts communicating with that server and detect sustained IP-to-IP communications. In 2026, Team Cymru observed three C2 servers running offensive security tools (Ligolo/Ligolo-ng, VShell, and Sliver) that show how this method works in practice. External NetFlow visibility narrows the gap between how an adversary's server statically appears and how it behaves, letting organizations track that infrastructure as it changes and spot their or their suppliers' systems among its contacts. Seeing those patterns earlier can shorten how long an intrusion goes unnoticed. 🚀

While security researchers can leverage artifacts such as Open port banners and X509 certificates to fingerprint the services running on IP addresses, they are only as effective as their detection rules are. Advanced adversaries can rotate their HTTP Page Titles, SSH host keys, and X509 certificate attributes with little-to-no cost. With the help of large language models (LLMs), Team Cymru's researchers predict that the future of adversary infrastructure creation will shift towards more ephemeral and polymorphic behaviors to evade static attribute-based fingerprinting techniques.

In our experience, many adversaries rarely change their network traffic patterns. Every packet leaves a timestamp, byte size, protocol, and IP/port record in NetFlow communications. Changing their infrastructure traffic patterns can be challenging. It is, therefore, one of the most effective techniques defenders can use to identify adversaries interacting with their systems over known ports and via known protocols associated with C2 operations.

Team Cymru retains roughly 90 days of history on the certificates and banners an IP address presented. If an adversary later removes a certificate, changes a banner, or closes a port, we can still connect the server to its earlier fingerprint and keep tracking it through its NetFlow traffic patterns.

In the example below, we identified an IP address (31[.]169.126[.]32) hosting a Ligolo-ng proxy on TCP port 4443, with an X.509 certificate whose Issuer is "O=ligolo". We also observed this host initiating connections to TCP port 8443 on several IP addresses. Analysis of port 8443 on these IP addresses revealed they all had the HTTPS title banner "FortiGate", indicating they are Fortinet VPN devices.

VShell's default TCP listener operates on port 8084. This uncommon port, combined with the tendency of attackers to host VShell on dedicated servers rather than shared/legitimate infrastructure, helps Team Cymru identify potential victims. In this example, we identified a VShell IP address 168.100.8[.]179 following that pattern communicating with multiple IPs over port 8084.

Sliver supports four C2 transport protocols: Mutual TLS (mTLS), HTTP(S), DNS, and WireGuard. The WireGuard option communicates over UDP and is built directly on top of the WireGuard VPN protocol rather than emulating it. By default, the WireGuard VPN server, and therefore the Sliver C2 WireGuard listener, is using the UDP port 51820, matching the standard convention set by WireGuard's own Listenport default. In this example, we observed an IP address 178[.]128.63[.]20 tagged as Sliver using the WireGuard VPN server which communicates over UDP and port 51820.

[Read full article](https://www.team-cymru.com/post/c2-tracking-changing-fingerprints)