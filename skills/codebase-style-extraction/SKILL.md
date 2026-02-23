---
name: codebase-style-extraction
description: Use when starting work on an existing codebase, before first implementation task, when project has no STYLE.md or documented coding patterns
---

# Codebase Style Extraction

## Overview

Extract coding patterns from an existing codebase into a STYLE.md profile, then enforce them during implementation and review.

**Core principle:** Extract what IS, not what SHOULD BE — describe patterns, don't impose opinions.

## When to Use

**Use for:**
- Starting work on a project with no STYLE.md
- User asks to analyze codebase patterns
- Before first implementation in a new codebase

**NOT for:**
- Greenfield projects (no code to analyze yet)
- Single-file scripts

## Extract Mode — The Process

1. **Identify** the primary language(s) and framework(s)
2. **Sample 5–10 representative files** (skip generated/vendored code)
3. **For each file, note:**
   - Naming conventions (variables, functions, files, classes)
   - File organization (imports, exports, section ordering)
   - Error handling patterns (try/catch, Result types, error codes)
   - Import ordering (stdlib → external → internal)
   - Comment style (JSDoc, inline, none)
   - Test patterns (naming, structure, assertion style)
4. **Synthesize** patterns into a `STYLE.md` at the project root
5. **Present** the draft to the user for review and refinement
6. **Commit** the approved `STYLE.md`

## STYLE.md Template

```markdown
# Project Style Guide

## Naming
- Variables: [camelCase / snake_case / ...]
- Functions: [convention]
- Files: [convention]
- Classes/Types: [convention]

## File Organization
- Import order: [stdlib → external → internal / ...]
- Section order: [types → constants → helpers → exports / ...]

## Error Handling
- Pattern: [try/catch / Result types / error codes / ...]
- Logging: [structured / console / ...]

## Testing Patterns
- Framework: [jest / pytest / ...]
- Naming: [describe/it / test_ prefix / ...]
- Structure: [arrange-act-assert / given-when-then / ...]

## Imports
- Style: [named / default / namespace / ...]
- Grouping: [blank line between groups / ...]

## Comments
- Style: [JSDoc / docstrings / inline / ...]
- When: [public API only / complex logic / ...]

## Framework-Specific Patterns
- [Patterns unique to the project's framework(s)]
```

## Enforce Mode

During implementation and review, load `STYLE.md` and check proposed code against it.

- **Report format:** `file:line` — what the pattern expects vs. what was written
- **Do not auto-fix:** flag deviations only — the implementer decides how to adjust
- **Intentional divergence:** implementer notes it in commit message, reviewer accepts
- **Severity:** style deviations are "Important," never blockers
- **Scope:** only check patterns in STYLE.md — do not invent additional rules

## Behavioral Rules

- **Extract what IS, not what SHOULD BE** — describe actual patterns, don't impose opinions
- **If patterns are inconsistent**, note the inconsistency rather than picking a winner
- **User has final say** on the style profile
- **Style deviations are "Important" not "Critical"** — working code ships, style doesn't block

## Integration

Designed for integration with implementer-prompt.md, spec-reviewer-prompt.md, code-quality-reviewer-prompt.md. Subagents check for STYLE.md in project root and load if present.
