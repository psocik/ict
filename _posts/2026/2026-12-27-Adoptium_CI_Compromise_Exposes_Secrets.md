---
title: Adoptium CI Compromise Exposes Secrets
date: 2026-12-27
categories: [SECURITY]
tags: [ADOPTIUM,CI,COMPROMISE,SECRETS,AZURE]
---

## Adoptium CI Compromise Exposes Secrets 🚨

On **December 24, 2026**, two Adoptium bot accounts (GitHub accounts used by automation), `eclipse-temurin-bot` and `adoptium-bot`, pushed **61 commits** to **11 Adoptium repositories** between **12:49 and 16:03 UTC**. Many of those commits added GitHub Actions workflows that printed CI secrets (stored passwords, tokens, and keys) into public job logs in an encoded form that GitHub's log masking did not hide. 

### Targeted Secrets 🔑
The targeted secrets include:
- Upload login for Adoptium's APT/yum/apk package repository
- Key that signs Adoptium's marketplace listings
- Docker Hub logins
- Bot tokens and Jenkins tokens

One workflow pushed to the deploy branch of `api.adoptium.net` logged in to Adoptium's Azure subscription with **Contributor rights** and printed live Azure access tokens. The marketplace signing key was then used to re-sign a modified Temurin 17 Linux x64 marketplace listing whose download link pointed at an outside host. The change stayed in the repository for **4 minutes 10 seconds**.

### Recommendations ⚠️
APT users of `packages.adoptium.net` should pause new installs and upgrades from this repository, including the `adoptium-ca-certificates` package, until Adoptium confirms its publishing credentials have been rotated and its repository contents reviewed. 

- **dnf/yum users:** Keep `gpgcheck=1`.
- **zypper users:** Set `pkg_gpgcheck=1` for the Adoptium repository.
- **GitHub Actions users:** Turn on signature checks. With `actions/setup-java v6`, set `verify-signature: true`.

### How the Attack Happened 🔍
The attacker first tried other branches and environment names from the infrastructure repository, but every attempt failed. Then, `adoptium-bot` pushed `oidc-az-probe.yml` directly to production, which was accepted by Azure. Across three runs, the workflow printed Azure Resource Manager, Key Vault, Storage, and Kubernetes access tokens as decimal lists.

Adoptium publishes its Temurin listings for the Adoptium Marketplace as JSON files in `marketplace-data`, each with an RSA signature. A workflow targeting that key was pushed at **13:23**. At **15:24**, `adoptium-bot` opened PR #336, changing the link for Temurin 17.0.21.1+2 Linux x64 to the outside host. The change was reverted at **15:31:00**, just **4 minutes 10 seconds** after the merge.

For more details, please read the full article here: [Read full article](https://www.stepsecurity.io/blog/adoptium-ci-compromise-bot-accounts-release-secrets-azure-temurin)