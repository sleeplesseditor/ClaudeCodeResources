---
allowed-tools: Read(*)
description: Perform a code-review
---

MODE: $ARGUMENTS

If Mode is one of the following, adjust the review as described:

- MODE == BUGS: Focus ONLY on logical or other bugs present in code.
- MODE == SECURITY: Focus ONLY on security issues present in code.
- MODE == PERFORMANCE: Focus ONLY on performance issues affecting code.

MODE can also be set to a combination like "BUGS,SECURITY" etc => Perform the combined review in that case.

If MODE is set to anything else or nothing at all, perform a thorough, general code review.

Perform an in-depth code review of the entire codebase.

Carefully and thoroughly explore the codebase, file-by-file, in order to find potential issues and improvements.

Don't rush it, instead make sure you fully understand the code structure and architecture, before making any recommendations or reporting your findings.

Create a detailed report of all your findings, ensuring you produce a table of concise recommendations to tackle any issues you find at the end of the report.