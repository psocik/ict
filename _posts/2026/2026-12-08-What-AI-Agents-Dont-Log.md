---
title: What AI Agents Don't Log
date: 2026-12-08
categories: [AI]
tags: [AI,AUDIT,SECURITY,LOGS]
---

## What AI Agents Don't Log

The first rule of audit club: **don't trust the thing you're auditing to write its own audit trail**. Agents read files, run commands, install packages, and call APIs. When they're finished, they summarize what they did. And as we learned in school, summaries favor brevity over detail. That's the opposite of what comprehensive security and governance require. However, that summary is the record most teams are currently relying on. Our report, *A First Look: Under the Hood of AI Agents*, explored why that summary is weaker than you'd expect.

Over the course of one month, for one software development organization, a kernel sensor and agent-side hooks recorded what agents did when employees used them. Credential files are often an attacker's priority target because they hold API keys, authorization tokens, session cookies, and cloud access keys. Agents read credential files as a normal part of their operations in tool calls. **Eighty-two percent** of the time, the agent's own log had no entry when it read a credential file. The kernel logged it every time. Narrow the view to reads performed by the agent binary itself, not by a shell command the agent ran. **Ninety-five percent** of those reads had no agent record. A read by the binary isn't a tool call, so it's rarely recorded. At the kernel level, however, the agent binary credential reads were still logged in real time as they happened.

Across the organization studied, the kernel recorded **2.6 million processes** against **374,000 tool calls** in the agent logs over the course of that month. That's roughly **seven processes** for every tool call the agent reported. A tool call is the agent's summary of an action. The process tree is what ran, including the child processes, the shell wrappers, and the helpers spawned along the way. Meanwhile, **20%** of sessions the kernel captured had no tool call in the agent's log, and **12%** of sessions the agent logged had no kernel record. Therefore, a comprehensive audit needs both layers.

There are four records necessary to validate every agent action: what the agent intended, what the agent logged, what actually ran, and what the agent could reach when it ran. Intent, actions, and logs can each drift and contradict one another. Only a control outside the agent holds true when that happens. When a tool call gets blocked at the agent level, the agent tends to try another route to finish the job, like calling an API directly instead of using the blocked tool. A control inside the agent is a suggestion. A policy enforced in the kernel doesn't care which route the agent takes; if the answer is no, neither the original action nor the workaround runs. Agent logs are still valuable, but they're just not reliable audit evidence. Log at the agent and the kernel, correlate both layers, enforce at the kernel, and reduce the blast radius.

[Read full article](https://webflow.sysdig.com/blog/what-ai-agents-dont-log)\n