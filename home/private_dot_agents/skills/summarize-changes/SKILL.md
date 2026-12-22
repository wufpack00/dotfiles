---
name: summarize-changes
description: Summarizes uncommitted changes and flags anything risky. Use when the user asks what changed, wants a commit message, or asks to review their diff.
---

# Summarize Changes

## Current changes

Before summarizing, run `git diff HEAD` from the repository root and use its output as the source of truth.

## Instructions

Summarize the changes above in two or three bullet points, then list any risks you notice such as missing error
handling, hardcoded values, or tests that need updating. If the diff is empty, say there are no uncommitted changes.
