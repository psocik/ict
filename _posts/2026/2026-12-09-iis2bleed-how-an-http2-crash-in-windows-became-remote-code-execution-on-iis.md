---
title: iis2bleed How an HTTP/2 Crash in Windows Became Remote Code Execution on IIS
date: 2026-12-09
categories: [SECURITY]
tags: [IIS,HTTP2,WINDOWS,VULNERABILITY,SECURITY]
---

## iis2bleed: How an HTTP/2 Crash in Windows Became Remote Code Execution on IIS 🚀

Researchers turned a Windows http.sys crash, tracked as CVE-2026-145705 (iis2bleed), into remote code execution on IIS by leaking a **machineKey**. This vulnerability transforms a Windows Server crash flaw into a potential way to expose sensitive data from IIS websites.

In November, researchers at HWG Sababa discovered that a single HTTP/2 request could crash a Windows Server running IIS, triggering a blue screen. However, Equixly's analysis reveals that the flaw can do much more than just take a server offline.

According to the analysis, "The same bug reads past the end of a file that IIS keeps in memory and sends the bytes behind it to the client, without authentication." Four requests determine which bytes are sent, and on IIS, they can include **web.config** with its machineKey. With the machineKey, one more request can execute a command on the server.

The analysis further notes that on DNN, one of the most used content management systems built on ASP.NET, the entire chain takes 39 requests and about one second.

Microsoft fixed the vulnerability on December 8 and rated it Important, classifying it as an information disclosure flaw with a CVSS score of 7.5. However, researchers assigned it a higher score of 9.8 (Critical) due to its impact on IIS.

The flaw affects **http.sys**, the Windows kernel driver that handles HTTP traffic for IIS. It lies in the code that processes multipart range responses over HTTP/2 and HTTP/3. A specially crafted request containing two byte ranges can cause the server to read data beyond the expected end of a file instead of returning an error.

A closer analysis revealed that the crash was only part of the problem. Depending on the size of the leaked data, the request either crashes the server or returns memory it shouldn't. Equixly states, "IIS hands small static files to http.sys as buffers from a file-cache heap inside w3wp.exe, so the extra part returns whatever IIS cached next to the file. Behind the crash was an unauthenticated read of the worker process memory."

On IIS, that memory can include files that IIS has cached, and the researchers found a way to get **web.config**, the file that stores a site's configuration, into that cache and then read it back through the same bug.

This issue is serious because the web.config file can contain the machineKey, a secret that ASP.NET uses to sign and encrypt page data. An attacker who obtains this key can create fake data that the server trusts and use it to run code without needing an account or the ability to upload files.

The vulnerability affects most current Windows versions, including Windows 10, Windows 11, and Windows Server 2019, 2022, and 2025, with Windows Server 2016 not being affected. The researchers noted that every version of http.sys they tested was vulnerable, meaning the memory disclosure issue can also affect applications other than IIS, as long as they use http.sys to handle HTTP/2 or HTTP/3 traffic.

The fix is included in Microsoft's December 2026 security update, available for every affected Windows version. The researchers list it as the only complete remedy. Administrators who cannot patch immediately can disable HTTP/2 and HTTP/3 support in http.sys as an interim step, although this will also break protocols like gRPC that depend on HTTP/2. Anyone running a server with an explicit machineKey should also rotate it after patching, since the update stops new leaks but does not invalidate those that have already occurred.

[Read full article](https://securityaffairs.com/205069/hacking/iis2bleed-how-an-http-2-crash-in-windows-became-remote-code-execution-on-iis.html)