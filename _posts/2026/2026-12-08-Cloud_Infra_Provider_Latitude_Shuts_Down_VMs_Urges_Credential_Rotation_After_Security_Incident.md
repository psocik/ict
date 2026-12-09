---
title: Cloud Infra Provider Latitude Shuts Down VMs, Urges Credential Rotation After Security Incident
date: 2026-12-08
categories: [SECURITY]
tags: [CLOUD,SECURITY,INCIDENT,LATITUDE]
---

## Cloud Infra Provider Latitude Shuts Down VMs 🚀

Cloud infrastructure provider **Latitude.sh** has suspended customer access to its virtual machines and taken its management services offline while it investigates a security incident. The company has advised all customers to:

- Change root passwords
- Check SSH keys
- Rotate stored secrets
- Monitor for suspicious activity

This precautionary measure comes after its Australian parent company, **Megaport**, halted trading in its shares on the Australian Securities Exchange, pending an announcement regarding the security incident.

The restrictions began on **Monday**, when the company took its management API offline, stating that its team was addressing an issue affecting the platform. The dashboard, CLI, and Terraform provider also became unavailable, preventing customers from requesting new deployments, reinstalls, or power actions. Virtual machines were switched off later on Monday, and access to them was suspended until further notice. However, dedicated physical servers that were already running, which the company sells as bare metal, remained online. The company confirmed, "At this stage, active bare metal services are not affected and remain online."

As of its most recent update, posted at **10:17 UTC on Tuesday**, the company had not disclosed the cause of the incident, whether any customer systems or accounts were compromised, or when virtual machine access would be restored. They are posting incident updates to their status page. In the **10:17 UTC** update, the company stated that they are working to restore virtual machine, API, and control plane access, with forensic investigations ongoing and an external cybersecurity firm brought in to assist. They also mentioned that Megaport's core network operates on systems separate from the company's compute and management platforms and remains operational.

**Application hosting provider Fly.io**, which rents bare-metal servers from Latitude.sh, is currently checking those machines for indicators of compromise. They stated, "We have not confirmed any impact on Fly.io hosts or customer workloads," adding that they do not yet have details on what happened or what was accessed. Shares fell as much as **15.6%** to A$11.890, their lowest since mid-May, before trading was paused, according to a Reuters report. Unless the announcement comes sooner, the halt will remain in effect until normal trading resumes on **Thursday**.

[Read full article](https://thehackernews.com/2026/12/cloud-infra-provider-latitude-shuts.html)