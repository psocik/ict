---
title: Probing for AI Tooling MCP Scans and AI-Named SSH Logins
date: 2026-12-17
categories: [AI]
tags: [AI,MCP,SCANS,SSH,SECURITY]
---

## Probing for AI Tooling - MCP Scans and AI-Named SSH Logins

In July 2026, an ISC diary described scanners looking for Model Context Protocol (MCP) servers on an ordinary web host: about 200 requests from 49 addresses in two weeks. MCP is the protocol that lets an AI assistant call tools and read data sources, so an exposed MCP server is a menu of everything an agent can do, offered to whoever asks. 🚀

Between 21st of August and 11th of November 2026, two DShield honeypots logged 2,969 MCP-related requests from 877 source addresses. The source IP addresses split into two groups. 614 only requested paths: they sent a plain GET for an MCP-related URL and nothing else. The other 263 sent a JSON-RPC body, an actual MCP message. The specification named the opening exchange initialization, and I called it a handshake in this post.

I checked every address attributed to a named operator with forward-confirmed reverse DNS: the address resolves to a name in the operator's domain, and that name resolves back to the same address. That confirmed 799 of the 877 source IP addresses: all 234 Reposify addresses, all 23 internet-census addresses, 472 of the 499 that sent the Infrawatch user-agent, and 70 of a further 71 that sent a bare Mozilla/5.0 user-agent from Infrawatch's ranges. In total, Infrawatch accounted for 570 sources and 1,396 requests. All 23 addresses that sent the client's name internet-census-mcp-scanner belong to internet-census.org, in a range the ISC marks as used for internet-wide research scans.

Of the 877 sources, 46 matched no known scanner: 43 made no MCP-related request except for client config files, and 3 asked for MCP endpoints. The 43 config-file sources behaved like secrets scanners. They sent all 397 of the config-file requests, and no named scanner asked for a config file. All 397 received the default page. The same 43 addresses made 58,091 other web requests, led by appsettings.json, credentials.json, .env and its variants, config.json and terraform.tfvars. In that traffic, the MCP config files looked like entries in a secrets wordlist. Three things set these 43 apart from the named scanners. They matched no scanner that publishes who it is. They asked for files that can hold access tokens, while the named scanners probed MCP endpoints and asked for no file. And the rest of their traffic was a search for other files that hold secrets.

To read the complete article see: [Read full article](https://isc.sans.edu/forums/diary/Probing+for+AI+Tooling+MCP+Scans+and+AINamed+SSH+Logins+Guest+Diary/33596/) 
