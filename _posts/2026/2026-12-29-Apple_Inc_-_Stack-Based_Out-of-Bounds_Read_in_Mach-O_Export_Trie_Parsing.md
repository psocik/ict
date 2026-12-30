---
title: Apple Inc - Stack-Based Out-of-Bounds Read in Mach-O Export Trie Parsing
date: 2026-12-29
categories: [SECURITY]
tags: [APPLE,SECURITY,VULNERABILITY,MACH-O]
---

## Apple Inc - Stack-Based Out-of-Bounds Read in Mach-O Export Trie Parsing

A stack-based out-of-bounds read was identified in the Mach-O export trie parsing implementation during security testing. The `mach_o::GenericTrie::recurseTrie()` function accessed memory outside the bounds of the supplied input buffer while processing malformed export trie data. AddressSanitizer detected a one-byte read beyond the valid stack allocation and terminated the instrumented process.

The observed behavior is consistent with incomplete boundary validation during recursive export trie traversal. AddressSanitizer reported the following violation:

**ERROR:** AddressSanitizer: stack-buffer-overflow on address `0x00016b542a21` at pc `0x0001048be6b0` bp `0x00016b542290` sp `0x00016b542288`. READ of size 1 at `0x00016b542a21` thread T0.

### Key Points:
- The sanitizer identified an invalid one-byte read within `recurseTrie()`. 
- The stack-buffer-overflow classification indicates that the accessed address fell outside the bounds of an instrumented stack object.
- Mach-O export tries encode exported symbol information through variable-length node data and child references. Parsing requires the implementation to validate each referenced node and metadata field against the input buffer boundaries.

The demonstrated violation results in termination of the ASan-instrumented process. If the same invalid read is reachable through a production Mach-O processing path, malformed export trie metadata could cause an affected application to terminate unexpectedly. The demonstrated impact includes an out-of-bounds read and sanitizer-detected process termination. Information disclosure, arbitrary code execution, and production-level denial of service remain unconfirmed.

For more details, you can read the complete article here: [Read full article](https://seclists.org/fulldisclosure/2026/Dec/92) 
