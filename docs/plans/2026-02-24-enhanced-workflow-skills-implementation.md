# Enhanced Workflow Skills Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Add three new skills (codebase-style-extraction, iterative-self-refinement, post-implementation-cleanup) and integrate them into the subagent-driven-development workflow.

**Architecture:** Three new SKILL.md files following existing superpowers conventions, plus modifications to SDD prompt templates and flowchart. Skills are markdown documentation tested with subagent pressure scenarios per the writing-skills methodology.

**Tech Stack:** Markdown (SKILL.md format), YAML frontmatter, Graphviz dot notation for flowcharts, bash for testing

**IMPORTANT:** Each skill follows RED-GREEN-REFACTOR from superpowers:writing-skills. Write pressure test, run baseline, write skill, verify compliance, close loopholes. No skill without a failing test first.

---

## Task 1: Create codebase-style-extraction SKILL.md — RED phase

**Files:**
- Create: `skills/codebase-style-extraction/SKILL.md`

**Step 1: Write the SKILL.md**

Create `skills/codebase-style-extraction/SKILL.md` with YAML frontmatter and full skill content.

Frontmatter:
```yaml
---
name: codebase-style-extraction
description: Use when starting work on an existing codebase, before first implementation task, to extract and enforce project-specific coding patterns
---
```

Body must include:
- **Overview:** Extract coding patterns from an existing codebase into a STYLE.md profile, then enforce during implementation and review.
- **When to Use:** Starting work on a project with no STYLE.md, user asks to analyze patterns, before first implementation task in a new codebase. NOT for: greenfield projects (no code to analyze yet), single-file scripts.
- **Extract Mode — The Process:**
  1. Identify the primary language(s) and framework(s)
  2. Sample 5-10 representative files (not generated/vendored code)
  3. For each file, note: naming conventions, file organization, error handling, import ordering, comment style, test patterns
  4. Synthesize patterns into a `STYLE.md` at the project root
  5. Present the draft to the user for review and refinement
  6. Commit the approved `STYLE.md`
- **STYLE.md Template:** Include a concrete template with sections for: Naming, File Organization, Error Handling, Testing Patterns, Imports, Comments, Framework-Specific Patterns
- **Enforce Mode:** During implementation and review, load STYLE.md and check proposed code against it. Flag deviations with specific line references.
- **Behavioral Rules:**
  - Extract what IS, not what SHOULD BE — describe actual patterns, don't impose opinions
  - If patterns are inconsistent, note the inconsistency rather than picking a winner
  - User has final say on the style profile
  - Style deviations are "Important" not "Critical" during review — working code ships, style is enforced but doesn't block
- **Integration:** Referenced by implementer-prompt.md, spec-reviewer-prompt.md, code-quality-reviewer-prompt.md. Subagents check for STYLE.md in project root and load if present.

**Step 2: Verify word count and frontmatter**

Run: `wc -w skills/codebase-style-extraction/SKILL.md`
Expected: Under 500 words

Run: `head -4 skills/codebase-style-extraction/SKILL.md`
Expected: YAML frontmatter with `name` and `description` fields only

**Step 3: Commit**

```bash
git add skills/codebase-style-extraction/SKILL.md
git commit -m "feat: add codebase-style-extraction skill"
```

---

## Task 2: Create iterative-self-refinement SKILL.md

**Files:**
- Create: `skills/iterative-self-refinement/SKILL.md`

**Step 1: Write the SKILL.md**

Create `skills/iterative-self-refinement/SKILL.md` with YAML frontmatter and full skill content.

Frontmatter:
```yaml
---
name: iterative-self-refinement
description: Use when implementing code changes, before committing, to self-critique and rewrite through 2-3 refinement passes
---
```

Body must include:
- **Overview:** After writing code but before committing, run 2-3 self-critique passes. Each pass reviews line by line, identifies weaknesses, and rewrites. Core principle: first-draft code is never the best version.
- **When to Use:** Always during implementation in subagent-driven-development, after writing code but before committing. NOT for: trivial one-line changes, configuration-only changes.
- **The Refinement Loop** (with dot flowchart):
  ```
  Write code → Critique pass 1 → Rewrite → Critique pass 2 → Rewrite → Final check → Commit
  ```
  Exit condition: after 2-3 passes, or when a pass produces no meaningful changes.
- **Each Critique Pass Asks:**
  1. Does every line serve the spec? Remove what doesn't.
  2. Does it match the style profile (STYLE.md) if one exists?
  3. Is there a simpler way to express this?
  4. Are edge cases handled?
  5. Are names clear and accurate?
  6. Would a senior reviewer find issues with this?
- **Critique Format:** Each critique must be specific — "line 14: variable `x` should be `retryCount` per STYLE.md naming convention" — not vague "looks good overall." If a pass produces only vague observations, it doesn't count.
- **Behavioral Rules:**
  - Never skip passes because "it looks good already"
  - Each pass MUST produce a written list of observations (even if conclusion is "no changes needed")
  - Rewrites happen immediately, not batched
  - Don't refactor unrelated code during refinement — stay scoped to the task
  - The final check confirms all previous observations were addressed
- **Red Flags:**
  - "Code is fine, no changes needed" on pass 1 (first drafts always have improvements)
  - Vague critique ("looks clean") instead of specific ("line 8: nested ternary, extract to variable")
  - Skipping to commit after pass 1

**Step 2: Verify word count and frontmatter**

Run: `wc -w skills/iterative-self-refinement/SKILL.md`
Expected: Under 500 words

Run: `head -4 skills/iterative-self-refinement/SKILL.md`
Expected: YAML frontmatter with `name` and `description` fields only

**Step 3: Commit**

```bash
git add skills/iterative-self-refinement/SKILL.md
git commit -m "feat: add iterative-self-refinement skill"
```

---

## Task 3: Create post-implementation-cleanup SKILL.md

**Files:**
- Create: `skills/post-implementation-cleanup/SKILL.md`

**Step 1: Write the SKILL.md**

Create `skills/post-implementation-cleanup/SKILL.md` with YAML frontmatter and full skill content.

Frontmatter:
```yaml
---
name: post-implementation-cleanup
description: Use after all implementation tasks are complete and final review passes, before finishing the development branch, to sweep for dead code and artifacts
---
```

Body must include:
- **Overview:** Systematic sweep of all files changed in the branch to remove dead code, test artifacts, temporary files, and dependency issues. Runs after final code review, before finishing-a-development-branch.
- **When to Use:** All implementation tasks complete, final code review passed, before finishing branch. NOT for: mid-implementation cleanup (that's refactoring), style enforcement (that's the style skill).
- **The Sweep** (with checklist):
  1. Get list of all changed files: `git diff --name-only <base-branch>...HEAD`
  2. For each changed file, check for:
     - **Dead code:** unused imports, unreferenced functions/variables, commented-out code
     - **Test artifacts:** `console.log`, `debugger`, `.only` on tests, `TODO`/`FIXME` from this branch, hardcoded test values that should be constants
     - **Temporary files:** `.bak`, scratch files, temp configs
  3. Check project-level:
     - **Dependency hygiene:** packages added but unused, packages used but not declared
     - **Git hygiene:** files that shouldn't be tracked (`.env`, build artifacts, `.DS_Store`)
  4. For each issue found: fix it, run tests to verify nothing broke
  5. Commit cleanup as a single commit
- **Behavioral Rules:**
  - Only touch files in the branch diff — never touch files outside scope
  - Run tests after EVERY removal to verify nothing broke
  - Don't refactor working code — cleanup removes artifacts, it doesn't improve style
  - If a removal breaks tests, revert it and note it in the report
  - Produce a summary of what was cleaned
- **Report Format:**
  ```
  Cleanup Summary:
  - Removed: N unused imports across M files
  - Removed: N console.log/debugger statements
  - Removed: N temporary files
  - Dependencies: [any changes]
  - Tests: all passing after cleanup
  ```

**Step 2: Verify word count and frontmatter**

Run: `wc -w skills/post-implementation-cleanup/SKILL.md`
Expected: Under 500 words

Run: `head -4 skills/post-implementation-cleanup/SKILL.md`
Expected: YAML frontmatter with `name` and `description` fields only

**Step 3: Commit**

```bash
git add skills/post-implementation-cleanup/SKILL.md
git commit -m "feat: add post-implementation-cleanup skill"
```

---

## Task 4: Modify implementer-prompt.md

**Files:**
- Modify: `skills/subagent-driven-development/implementer-prompt.md`

**Step 1: Add style profile loading and self-refinement loop**

Add two new sections to the implementer prompt template:

After the `## Before You Begin` section, add:
```markdown
    ## Style Profile

    [If a STYLE.md exists in the project root, paste its contents here]

    Follow these project-specific conventions in your implementation.
    If no STYLE.md is provided, follow existing patterns you observe in the codebase.
```

Replace the existing `## Your Job` section step list with:
```markdown
    Once you're clear on requirements:
    1. Implement exactly what the task specifies
    2. Write tests (following TDD if task says to)
    3. Verify implementation works
    4. Self-refine (see below)
    5. Commit your work
    6. Self-review (see below)
    7. Report back
```

After the existing `## Before Reporting Back: Self-Review` section, add a new section before it:
```markdown
    ## Before Committing: Self-Refinement

    Run 2-3 critique passes on your code before committing.

    **Each pass — review line by line and ask:**
    - Does every line serve the spec? Remove what doesn't.
    - Does it match the style profile (if provided)?
    - Is there a simpler way to express this?
    - Are edge cases handled?
    - Are names clear and accurate?

    **Each pass MUST produce a written list of specific observations:**
    - "line 14: variable `x` should be `retryCount`"
    - "line 28: nested conditional, extract to helper"
    - "no changes needed" (only valid on pass 2+)

    **Fix issues immediately after each pass, then start the next pass.**

    Exit after 2-3 passes or when a pass produces no changes.

    **Red flags — you're skipping refinement:**
    - "Code is fine" on pass 1 (first drafts always have improvements)
    - Vague observations ("looks clean") instead of specific line references
    - Skipping to commit after one pass
```

**Step 2: Verify the template still reads correctly**

Read the full file and confirm the flow makes sense: Before You Begin → Style Profile → Your Job → Self-Refinement → Self-Review → Report Format

**Step 3: Commit**

```bash
git add skills/subagent-driven-development/implementer-prompt.md
git commit -m "feat: add self-refinement loop and style profile to implementer prompt"
```

---

## Task 5: Modify spec-reviewer-prompt.md

**Files:**
- Modify: `skills/subagent-driven-development/spec-reviewer-prompt.md`

**Step 1: Add style compliance check**

After the existing `## Your Job` section's "Misunderstandings" subsection, add:
```markdown
    **Style compliance (if STYLE.md provided):**
    - Does the code follow the project's naming conventions?
    - Does file organization match established patterns?
    - Are error handling and testing patterns consistent?
    - Note: Style issues are "Important" not "Critical" — flag but don't block on them
```

Add to the report format:
```markdown
    - ⚠️ Style deviations: [list specific deviations with file:line references] (if STYLE.md provided)
```

**Step 2: Verify the template reads correctly**

Read the full file and confirm the style check integrates naturally with the existing review flow.

**Step 3: Commit**

```bash
git add skills/subagent-driven-development/spec-reviewer-prompt.md
git commit -m "feat: add style compliance check to spec reviewer prompt"
```

---

## Task 6: Modify code-quality-reviewer-prompt.md

**Files:**
- Modify: `skills/subagent-driven-development/code-quality-reviewer-prompt.md`

**Step 1: Add style compliance reference**

After the existing template content, add a note:
```markdown
**Additional check:** If a STYLE.md exists in the project root, verify the implementation follows project-specific conventions. Style deviations are "Important" severity.
```

**Step 2: Commit**

```bash
git add skills/subagent-driven-development/code-quality-reviewer-prompt.md
git commit -m "feat: add style compliance reference to code quality reviewer prompt"
```

---

## Task 7: Modify subagent-driven-development SKILL.md — add cleanup step

**Files:**
- Modify: `skills/subagent-driven-development/SKILL.md`

**Step 1: Update the process flowchart**

In the `digraph process` flowchart, add a cleanup node between the final code reviewer and finishing-a-development-branch:

Add node:
```dot
    "Dispatch cleanup subagent (superpowers:post-implementation-cleanup)" [shape=box];
```

Change the edge from:
```dot
    "Dispatch final code reviewer subagent for entire implementation" -> "Use superpowers:finishing-a-development-branch";
```
To:
```dot
    "Dispatch final code reviewer subagent for entire implementation" -> "Dispatch cleanup subagent (superpowers:post-implementation-cleanup)";
    "Dispatch cleanup subagent (superpowers:post-implementation-cleanup)" -> "Use superpowers:finishing-a-development-branch";
```

**Step 2: Update Integration section**

Add to the "Required workflow skills" list:
```markdown
- **superpowers:post-implementation-cleanup** - Cleanup sweep before finishing branch
```

Add to "Subagents should use":
```markdown
- **superpowers:codebase-style-extraction** - Subagents follow project style conventions
- **superpowers:iterative-self-refinement** - Subagents self-refine before committing
```

**Step 3: Verify flowchart reads correctly**

Read the full SKILL.md and confirm the flow makes sense: all tasks → final review → cleanup → finish branch.

**Step 4: Commit**

```bash
git add skills/subagent-driven-development/SKILL.md
git commit -m "feat: integrate cleanup and new skills into SDD workflow"
```

---

## Task 8: Update using-superpowers session context

The SessionStart hook injects the `using-superpowers` skill. The new skills need to appear in the skills list that Claude sees on session start. Since skills are discovered automatically by Claude Code's plugin system from the `skills/` directory, no manual registration is needed — the new skill directories with SKILL.md files will be discovered automatically.

**Step 1: Verify discovery**

Confirm all three new skills have valid frontmatter that the plugin system can parse:

```bash
head -4 skills/codebase-style-extraction/SKILL.md
head -4 skills/iterative-self-refinement/SKILL.md
head -4 skills/post-implementation-cleanup/SKILL.md
```

Expected: Each shows `---`, `name:`, `description:`, `---`

**Step 2: No commit needed** — this is a verification-only task.
