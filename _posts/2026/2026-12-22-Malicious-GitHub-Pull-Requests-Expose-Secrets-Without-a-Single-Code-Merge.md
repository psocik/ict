---
title: Malicious GitHub Pull Requests Expose Secrets Without a Single Code Merge
date: 2026-12-22
categories: [SECURITY]
tags: [GITHUB,SECURITY,MALWARE,CREDENTIALS,OPEN-SOURCE]
---

## Malicious GitHub Pull Requests Expose Secrets Without a Single Code Merge 🚨

Security researchers are warning of an attack that abuses the pull request process to run malicious code inside a project's automated build environment, potentially exposing credentials and other sensitive information without getting a single line of code merged. 

SafeDep researchers found that an attacker used a single GitHub account to submit malicious pull requests to nine open-source projects, including Google Gemini CLI, Supabase, Excalidraw, tRPC, Material UI, and Chakra UI. The pull requests were never merged, but that did not stop the projects' continuous integration (CI) pipelines and preview build systems from executing attacker-controlled code. 

The attack took place on December 18 and 19, with the malicious pull requests triggering automated builds within seconds of being submitted. SafeDep traced the activity to a GitHub account named massimotest2028, which opened pull requests with seemingly routine descriptions before closing them shortly after the payloads had executed.

### Key Compromises 🔑

The most significant compromise involves Gemini CLI, where the attacker managed to capture the project's Gemini API key and publish it in an encrypted GitHub Actions workflow. Another affected project, Genesis, exposed information about a private repository and the names and lengths of CI secrets. Seven other projects executed the malicious scripts in their preview build environments and transmitted encrypted data to an external service. However, SafeDep could not establish whether those uploads contained credentials or other secrets.

### Attack Methodology 🛡️

The attack relied on a weakness in how projects handle contributions from external GitHub forks. Developers commonly use forks to propose changes to repositories they do not control, submitting their modifications through pull requests for maintainers to review. To speed up this process, projects often configure automated workflows to build and test proposed changes as soon as a pull request arrives. The problem arises when those workflows execute untrusted code in an environment that has access to sensitive credentials.

SafeDep found that the attacker exploited this behavior by modifying commands that projects' build systems automatically execute. These included npm build and test commands, as well as Python package installation routines. In Gemini CLI's case, the attacker took advantage of a chained GitHub Actions workflow. While the initial workflow triggered by a fork pull request did not have access to secrets, a subsequent workflow running under the main repository's context checked out the attacker's code and executed it with the project's Gemini_API_KEY available in its environment. 

The malicious script encrypted the API key using an RSA public key controlled by the attacker and saved the resulting data to a file that the workflow subsequently uploaded as a public GitHub Actions artifact. SafeDep said the artifact contained an encrypted version of the 39-character API key and remained publicly downloadable until December 25.

### Recommendations 📋

SafeDep researchers warned maintainers against running fork-controlled code in privileged GitHub Actions workflows. Other recommendations included restricting secrets available to preview deployments and requiring approval before building contributions from external forks. Potentially exposed credentials were asked to be rotated, along with an investigation of the artifacts and build logs generated during the campaign.

[Read full article](https://www.csoonline.com/article/4264380/malicious-github-pull-requests-expose-secrets-without-a-single-code-merge.html)