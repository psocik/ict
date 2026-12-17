---
title: Analyst Profiles - MISP's Opinion is Yours to Set
date: 2026-12-16
categories: [TECHNOLOGY]
tags: [MISP,ANALYST,PROFILES,SECURITY]
---

## Analyst Profiles - MISP's Opinion is Yours to Set

**Source:** Misp Project  
**Date Published:** December 16, 2026  

Analyst Profiles let you, your team, or your instance decide how MISP reads the evidence behind a value - what counts, whom you trust, how long it holds, and what you look at first. Take `8.8.8.8`. On a busy instance, it turns up in events from several organizations, some flagged for detection, and it sits on the warning list of known public DNS resolvers. Is it a threat? A SOC analyst wants it out of the alert queue. An incident responder may care that the malware in their case used it to test its connectivity. A fraud team does not care at all. The evidence is the same for all three; what they need from it is not.

MISP 3.0 gives every value a page and an assessment of what the evidence says. Analyst Profiles are the rules behind that assessment and behind what the interface shows you first. MISP serves SOCs and CSIRTs, ISACs and national CERTs, fraud teams, researchers tracking influence operations, and analysts writing risk reports. One reading of the evidence, built into the code, would be wrong for most of them. No reading at all would leave every analyst weighing the same evidence in their head, each a little differently, with no record of how. Analyst Profiles take a third way. MISP provides the machinery and a few documented starting points; you state the opinion in a document you can read, test, share, and change. MISP doesn't tell you how to work, but it lets you give it an opinion.

A profile is a named, versioned set of rules (a JSON document underneath, a form on top) that tells MISP how to read the evidence about a value. It produces three readings: **Stance:** what the records assert. Asserted threat, Asserted benign, or Contested when the evidence disagrees. **Signal strength:** how well that reading is backed: none, low, medium, or high. **Shelf life:** whether the reading still holds: current, aging, or expired. Each reading explains itself. The value's Assessment tab lists who says what, the signals that counted and their points, and what would change the reading. A profile is not a role or a permission, and it changes nothing in your data: no IDS flag flipped, no attribute deleted, nothing different for your sharing partners. Nor is it a decaying model: decaying models score attributes to decide what to export, while a profile interprets the evidence for the person reading it.

MISP ships more than 180 taxonomies and 140 galaxies, and on an event, they all carry the same weight. Which ones matter most depends on your job, not on the data, and the profile is where you say so. Its **What you look at first** section ranks taxonomies and galaxies in three tiers: Pinned labels always come first and show even when they are missing. If your team must know the TLP or PAP of everything it handles, pin them: a record without one says so with a dashed placeholder, and on an event, clicking it opens the tag picker on that taxonomy. Preferred labels come before everything you haven't ranked. Demoted labels come after it.

[Read full article](https://www.misp-project.org/2026/12/16/analyst-profiles.html/) 