---
title: wolfSSL Issues Fixed Client Certificate Authentication Bypass and Out-of-Bounds Writes
date: 2026-12-24
categories: [SECURITY]
tags: [WOLFSSL,SECURITY,FIPS,AUTHENTICATION,VULNERABILITIES]
---

## wolfSSL Issues Fixed: Client Certificate Authentication Bypass and Out-of-Bounds Writes

Researcher **Abhinav Agarwal** has posted to oss-security a set of wolfSSL issues that have public fixes but no CVEs, along with possible FIPS 140-3 non-conformance in validated wolfCrypt modules. wolfSSL informed him that it does not issue CVEs for issues already fixed on master.

### Key Issues Identified 🚨
- **Three client-certificate authentication bypasses**, each scored CVSS 9.1, were reproduced with nginx, allowing clients to authenticate when they shouldn't. 
  - In one case, a CA certificate sent by a client remains trusted after failing verification (affecting versions v4.2.0 to v5.9.4, fixed in v5.9.6).
  - In another, the server's own chain certificates become trusted CAs.
  - The third issue involves a resumed TLS 1.3 handshake that accepts a client certificate without CertificateVerify. The last two were fixed in v5.9.4.

### Out-of-Bounds Writes in wolfCrypt 🔒
The post also covers out-of-bounds writes in wolfCrypt, including a one-byte overflow in RSA private decryption, and two certificate-verification flaws in the OpenSSL compatibility layer with no released fix. On FIPS, it mentions that the AES-GCM IV can be silently replaced with zeros if the key is set after the IV, and that HMAC and AES keys weren't zeroized on free in older validated modules. wolfSSL has closed both FIPS reports.

### Recommendations 📈
Agarwal advises upgrading to v5.9.6 and suggests that users of FIPS-validated wolfCrypt modules should test them using his procedures and raise any problems as appropriate.

For more details, [Read full article](https://openwall.com/lists/oss-security/2026/12/25/3)