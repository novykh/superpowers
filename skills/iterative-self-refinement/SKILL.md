---
name: iterative-self-refinement
description: Use when implementing code changes, before committing, to ensure code quality through self-critique
---

# Iterative Self-Refinement

## Overview

After writing code but before committing, run 2-3 self-critique passes. Each pass reviews line by line, identifies weaknesses, and rewrites.

**Core principle:** First-draft code is never the best version.

**Violating the letter of the rules is violating the spirit of the rules.**

## When to Use

**Always** during implementation in superpowers:subagent-driven-development, after writing code but before committing.

**NOT for:**
- Trivial one-line changes
- Configuration-only changes

## The Refinement Loop

```dot
digraph refinement {
    rankdir=LR;
    write [label="Write code", shape=box];
    critique [label="Critique pass", shape=box];
    rewrite [label="Rewrite", shape=box];
    meaningful [label="Meaningful\nchanges found?", shape=diamond];
    enough [label="2-3 passes\ncomplete?", shape=diamond];
    final [label="Final check", shape=box];
    commit [label="Commit", shape=box];

    write -> critique;
    critique -> meaningful;
    meaningful -> rewrite [label="yes"];
    rewrite -> enough;
    enough -> critique [label="no"];
    enough -> final [label="yes"];
    meaningful -> enough [label="no"];
    final -> commit;
}
```

**Exit condition:** After 2-3 passes, or when a pass produces no meaningful changes.

## Each Critique Pass Asks

1. Does every line serve the spec? Remove what doesn't.
2. Does it match the style profile (STYLE.md) if one exists?
3. Is there a simpler way to express this?
4. Are edge cases handled?
5. Are names clear and accurate?
6. Would a senior reviewer find issues with this?

## Critique Format

Each critique must be specific and line-targeted:

**Good:** "line 14: variable `x` should be `retryCount` per STYLE.md naming convention"

**Bad:** "looks good overall"

If a pass produces only vague observations, it doesn't count. Redo it.

## Behavioral Rules

- Never skip passes because "it looks good already"
- Each pass MUST produce a written list of observations (even if conclusion is "no changes needed with justification per line")
- Rewrites happen immediately after each observation, not batched
- Don't refactor unrelated code during refinement — stay scoped to the task
- The final check confirms all previous observations were addressed

## Red Flags - STOP and Redo Pass

- **"Code is fine, no changes needed" on pass 1** — first drafts always have improvements
- **Vague critique** ("looks clean") instead of specific ("line 8: nested ternary, extract to variable")
- **Skipping to commit after pass 1** — minimum two passes, always

**All of these mean: Your critique pass was insufficient. Redo it with specific, line-targeted observations.**

## Common Rationalizations

| Excuse | Reality |
|--------|---------|
| "Code is clean, no changes needed" | First drafts always have improvements. Do the pass. |
| "I'll review mentally while committing" | Written observations catch what mental review misses. |
| "One pass was thorough enough" | Minimum two passes. Second pass catches what first normalized. |
| "This is trivial, refinement is overkill" | Use the "NOT for" list. If it's not there, refine. |
