---
title: Redis Suffers Security Breach Exposing Customer Database Backups
date: 2026-12-17
categories: [SECURITY]
tags: [REDIS,SECURITY,BREACH,DATABASE,BACKUP]
---

## Redis Suffers Security Breach Exposing Customer Database Backups

Redis has disclosed a security incident in which attackers gained unauthorized access to its development and software release infrastructure. As a result, credentials were exposed, and customer database backups were stolen. The initial compromise occurred on **December 13**. On the following day, a threat actor compromised GitHub tokens to add malicious workflows to public and internal Redis repositories.

The workflows ran in internal repositories and exposed a limited number of credentials. Redis explained, "We also confirmed that the attacker retrieved **8.4 MB** of backup data from a small set of **26 entry-level Redis databases** purchased through third-party services in Redis-managed storage." Redis identified malicious workflow files in nine public repositories, including projects associated with Redis Search, RedisJSON, and Redis Time Series. However, the Redis team noted that it has found no signs of tampering with distributed software packages or container images yet.

A StepSecurity report describes an attack involving two compromised engineering accounts: one used to push **27 commits** across nine repositories within **15 minutes**, and the other interacting with the Redis Cloud Terraform provider repository. Two malicious workflows targeted a build environment with access to the private signing key used for Redis's APT repository. This is the key that verifies the package's authenticity on the APT package manager, commonly used in Debian and Ubuntu-based Linux distributions.

Redis has replaced its package signing key and is instructing users who install or update the software through its official APT and RPM repositories to remove the old trusted key and configure the replacement. StepSecurity says it has seen no evidence that the attacker attempted to abuse the stolen key as of the time of their report. The researchers also found evidence that four workflow runs had been deleted, likely to reduce the trace left by the attack. StepSecurity has also found possible connections to a similar attack against Beancount.io, although it lacks sufficient evidence to attribute both incidents to the same attacker.

For more details, you can read the full article here: [Read full article](https://www.bleepingcomputer.com/news/security/redis-suffers-security-breach-exposing-customer-database-backups/) 🚀