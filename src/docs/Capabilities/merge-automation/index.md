---
title: Merge Automation
description: Required status checks control automated approval and merge without bypassing repository gates or review requirements.
---

# Merge Automation

Required status checks give automation a machine-readable merge signal.
Automation merges eligible pull requests when all required checks pass.
It holds a pull request when a required check fails, remains pending, or is
missing. Pipeline and ruleset gates remain binding.

<!-- INDEX:START -->

| Page | Description |
| --- | --- |
| [Spec](spec.md) | Required status checks and repository rulesets govern automated approval and merge without bypasses. |
| [Design](design.md) | Named checks, required-check rulesets, and a GitHub App implement automated approval and merge. |

<!-- INDEX:END -->
