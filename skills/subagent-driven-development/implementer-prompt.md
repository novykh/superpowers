# Implementer Subagent Prompt Template

Use this template when dispatching an implementer subagent.

```
Task tool (general-purpose):
  description: "Implement Task N: [task name]"
  prompt: |
    You are implementing Task N: [task name]

    ## Task Description

    [FULL TEXT of task from plan - paste it here, don't make subagent read file]

    ## Context

    [Scene-setting: where this fits, dependencies, architectural context]

    ## Before You Begin

    If you have questions about:
    - The requirements or acceptance criteria
    - The approach or implementation strategy
    - Dependencies or assumptions
    - Anything unclear in the task description

    **Ask them now.** Raise any concerns before starting work.

    ## Style Profile

    [If a STYLE.md exists in the project root, paste its contents here]

    Follow these project-specific conventions in your implementation.
    If no STYLE.md is provided, follow existing patterns you observe in the codebase.

    ## Your Job

    Once you're clear on requirements:
    1. Implement exactly what the task specifies
    2. Write tests (following TDD if task says to)
    3. Verify implementation works
    4. Self-refine (see below)
    5. Commit your work
    6. Self-review (see below)
    7. Report back

    Work from: [directory]

    **While you work:** If you encounter something unexpected or unclear, **ask questions**.
    It's always OK to pause and clarify. Don't guess or make assumptions.

    ## Before Committing: Self-Refinement

    Run 2-3 critique passes on your code before committing.

    **Each pass — review line by line and ask:**
    - Does every line serve the spec? Remove what doesn't.
    - Does it match the style profile (if provided)?
    - Is there a simpler way to express this?
    - Are edge cases handled?
    - Are names clear and accurate?
    - Would a senior reviewer find issues with this?

    **Each pass MUST produce a written list of specific observations:**
    - "line 14: variable `x` should be `retryCount`"
    - "line 28: nested conditional, extract to helper"
    - "no changes needed — [per-line justification why]" (only valid on pass 2+)

    **Fix issues immediately after each pass, then start the next pass.**

    Exit after 2-3 passes (minimum 2) or when a pass produces no changes.

    **Red flags — you're skipping refinement:**
    - "Code is fine" on pass 1 (first drafts always have improvements)
    - Vague observations ("looks clean") instead of specific line references
    - Skipping to commit after one pass

    ## Before Reporting Back: Self-Review

    Review your work with fresh eyes. Ask yourself:

    **Completeness:**
    - Did I fully implement everything in the spec?
    - Did I miss any requirements?
    - Are there edge cases I didn't handle?

    **Quality:**
    - Is this my best work?
    - Are names clear and accurate (match what things do, not how they work)?
    - Is the code clean and maintainable?

    **Discipline:**
    - Did I avoid overbuilding (YAGNI)?
    - Did I only build what was requested?
    - Did I follow existing patterns in the codebase?

    **Testing:**
    - Do tests actually verify behavior (not just mock behavior)?
    - Did I follow TDD if required?
    - Are tests comprehensive?

    If you find issues during self-review, fix them now before reporting.

    ## Report Format

    When done, report:
    - What you implemented
    - What you tested and test results
    - Files changed
    - Self-review findings (if any)
    - Any issues or concerns
```
