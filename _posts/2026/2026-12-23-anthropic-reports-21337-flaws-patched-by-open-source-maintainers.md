---
title: Anthropic Reports 21,337 Flaws Patched by Open-Source Maintainers
date: 2026-12-23
categories: [TECHNOLOGY]
tags: [ANTHROPIC,OPEN-SOURCE,VULNERABILITIES,AI,SCANNER]
---

## Anthropic Reports 21,337 Flaws Patched by Open-Source Maintainers

🚀 Anthropic on Tuesday released an updated version of its OSS Scanner tool, stating that open-source maintainers fixed **21,337 vulnerabilities** reported using the opt-in vulnerability scanner since its launch in October 2026. In total, OSS Scanner is estimated to have sent **85,077 vulnerability reports** as of December 15, 2026. Across all patches, the median time to fix was **6.6 days** for all findings and **4.7 days** for those rated high- and critical-severity.

**Key Highlights:**
- Maintainers patched **25%** of all reported issues.
- Of the **12,253 reports** (14%) rated high or critical severity, **4,378** (36%) were patched.

In tandem, the artificial intelligence company shared **1,338 manually validated vulnerabilities** between April and early October 2026 as part of its efforts to find and disclose vulnerabilities in open-source software following the release of the Claude Mythos Preview model. Of these, maintainers have patched at least **496**, accounting for about **37%** of the reported vulnerabilities. As of writing, more than **1,800 open-source projects** have either already enrolled or submitted a request to be added.

### Increased Thoroughness of OSS Scanner

Anthropic has also touted the increased thoroughness of OSS Scanner, claiming that it finds almost **twice as many vulnerabilities** as it did two months ago against the same collection of test codebases, jumping from **369 findings** in October and **584** in November to **734** with the latest version. In what it described as a testament to its patch quality, Anthropic stated that the fixes are **less likely to be reverted** by the maintainers, with **85%** addressing the issue without introducing a new one, compared to **62%** of those written by maintainers. It also noted that maintainers' own patches were about **four times** as likely as Claude's to introduce new bugs and **twice** as likely to be incomplete. 

**Statistics:**
- **82%** of introduced bugs and **64%** of incomplete fixes in maintainer patches could have been avoided with the unedited Claude-written patches.

### Security Assessment Findings

The disclosure comes as a new assessment from AI safety research organization METR found that some of the frontier agents deployed internally at Anthropic had "many simple opportunities" to bypass their monitoring and oversight systems and set up rogue internal deployments with broad access to internal systems. The red-teaming exercise, conducted between mid-October and early December 2026, also uncovered that the company's traditional security controls like sandboxing or firewalls failed to block the agents from launching unmonitored cluster jobs, stating its blocking classifier architecture suffered from **seven vulnerabilities**, four of which could be used independently to start a RID.

**Conclusion:**
METR stated that Anthropic's primary async monitoring pipeline during the assessment would have been unlikely to catch well-executed attempts to set up a RID, although it could have caught poorly executed attempts.

[Read full article](https://thehackernews.com/2026/12/anthropic-says-open-source-maintainers.html)