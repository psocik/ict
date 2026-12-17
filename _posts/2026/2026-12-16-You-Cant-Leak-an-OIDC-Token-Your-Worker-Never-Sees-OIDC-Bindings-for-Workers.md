---
title: You Can't Leak an OIDC Token Your Worker Never Sees - OIDC Bindings for Workers
date: 2026-12-16
categories: [TECHNOLOGY]
tags: [OIDC,CLOUDFLARE,SECURITY,WORKERS]
---

## You Can't Leak an OIDC Token Your Worker Never Sees - OIDC Bindings for Workers

Static API tokens are a liability: if one leaks, it stays valid until you notice and revoke it. 🚨

OpenID Connect (OIDC) workload identity narrows that window by replacing static keys with short-lived tokens. But OIDC still leaves two secrets in your application's hands -- the OIDC token your platform signs, and the short-lived credential the external service returns. If either token leaks, an attacker may be able to use it before it expires. 🔒

This is the same boundary problem that teams building AI agents and sandboxes are grappling with right now. To keep secrets out of untrusted code, the industry has converged on credential-injecting egress proxies -- keeping API keys outside the sandbox and injecting them only on outbound requests to allowlisted hosts. That keeps keys out of the sandbox, but most egress proxies still hold long-lived static keys (or raw OIDC tokens) in memory.

We looked at both problems and asked: how can we enforce that boundary directly in the Cloudflare Workers runtime? How can we keep both the OIDC token and the short-lived provider credential completely out of your Worker's reach, to prevent vulnerabilities? 🤔

The answer, on Cloudflare, is capability bindings. Capability bindings already eliminate credential leaks for Cloudflare services -- when you bind a Worker to a KV namespace or D1 database, your Worker never sees an API key, and you cannot leak an API key if there is no API key. But until now, that guarantee stopped the moment your Worker talked to an external cloud or inference provider.

And so today we're making two new bindings available in the Cloudflare Workers runtime, in open beta:
- **Federated credential bindings** (`federated_credentials`) extend capability bindings across cloud boundaries by exposing a scoped `fetch()` API, with built-in support for AWS, Google Cloud, Anthropic, and OpenAI today, and more providers coming soon.
- **OIDC token bindings** (`oidc_tokens`) return a raw signed OIDC JWT via `getToken()` for custom providers and internal APIs.

With `federated_credentials`, you get the security guarantees of a credential-injecting egress proxy directly in your Worker -- with no sidecar container, no certificate authority to manage, and zero static keys. 🔑

Cloudflare assigns your Worker a permanent ID on its first deploy (retrievable with `cf workers get` or the Cloudflare API). That ID stays the same if you rename the Worker, and changes if you delete and recreate it -- so deleting and recreating a Worker with the same name can never hijack an existing role.

When engineering teams move away from static keys inside application code or agent sandboxes, they usually land on one of two approaches: a credential-injecting egress proxy holding static keys, or standard OIDC workload identity inside their application or proxy.

With standard OIDC, the code that handles the exchange holds two secrets in memory, whether it runs in your app or in an egress proxy:
1. The signed OIDC JWT returned by the identity provider (IdP)
2. The temporary credential returned by the external provider (e.g., OpenAI or Google Cloud)

Even a short-lived credential can leak. Here are three ways that can happen in your application or egress proxy:
- Accidental logging: Debug logs, error traces, or observability pipelines capture an Authorization header or token payload.

To read the complete article see: [Read full article](https://blog.cloudflare.com/oidc-workers-bindings/) 