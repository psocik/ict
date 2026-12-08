---
title: HashiCorp CI Breach Exposes Signing Keys for Terraform and Vault
date: 2026-12-07
categories: [CYBERSECURITY]
tags: [HASHICORP,BREACH,TERRAFORM,VAULT,SECURITY]
---

## HashiCorp CI Breach Exposes Signing Keys for Terraform and Vault

**Source:** Infosecurity Magazine  
**Date Published:** December 7, 2026  

🚨 Attackers have taken credentials capable of signing and publishing HashiCorp software from the company's build systems, raising the risk that a future Terraform or Vault release could be tampered with, according to Aikido Security.

The cybersecurity firm's research, published on December 7, found that on December 5, a pair of HashiCorp bot accounts were used to push malicious branches to 12 of the HashiCorp repositories. The branches carried GitHub Actions workflows and Go test files built to harvest continuous integration and continuous delivery secrets, plus tokens tied to cloud identities. The activity continued for several hours that afternoon and evening, UTC. Aikido did not say how the accounts were taken over.

Run logs showed credentials leaving the CI/CD pipelines of six or more projects: Vault, Packer, the developer site, and the AWS, Google Cloud, and Azure Terraform providers. Aikido judged it highly likely that the HCP provider was affected too. Some secrets were printed to logs, including some that were publicly readable.

The exposed material appeared to include release signing keys, signing service credentials, and tokens for the artifact repository and Terraform Registry. GitHub credentials, including a highly privileged token, were also taken, along with cloud credentials for AWS, Azure, and HCP and internal tool tokens.

Aikido found no malicious code in any default or release branch, published release, or the live developer site when it published its findings. Someone holding the stolen credentials could still produce, sign, and ship software that passes normal signature checks. The real risk is the next release, Aikido said. According to the firm, checksums already recorded in Terraform lock files still protected versions in use, but a signature check alone could no longer vouch for new releases while the credentials might still be in the wrong hands.

Aikido advised pinning exact versions of affected providers, Vault and Consul, keeping Terraform's lock file committed, and pausing automatic upgrades. New releases should be adopted only if they appear through HashiCorp's usual channels with matching tags, changelogs, and announcements, and only packages published before December 5 should be used until HashiCorp confirms it has rotated the credentials. It also cautioned against copying installation commands or download links from HashiCorp's developer site without verifying them elsewhere.

[Read full article](https://www.infosecurity-magazine.com/news/hashicorp-ci-breach-signing-keys/) 