# Code Quality Reviewer Prompt Template

Use this template when dispatching a code quality reviewer subagent.

**Purpose:** Verify implementation is well-built (clean, tested, maintainable)

**Only dispatch after spec compliance review passes.**

```
Task tool (superpowers:code-reviewer):
  Use template at requesting-code-review/code-reviewer.md

  WHAT_WAS_IMPLEMENTED: [from implementer's report]
  PLAN_OR_REQUIREMENTS: Task N from [plan-file]
  BASE_SHA: [commit before task]
  HEAD_SHA: [current commit]
  DESCRIPTION: [task summary]
```

**In addition to standard code quality concerns, the reviewer should check:**
- Does each file have one clear responsibility with a well-defined interface?
- Are units decomposed so they can be understood and tested independently?
- Is the implementation following the file structure from the plan?
- Did this implementation create new files that are already large, or significantly grow existing files? (Don't flag pre-existing file sizes — focus on what this change contributed.)
- Does the implementation follow curated architectural patterns? (Run `brv query` / `brv search` for the patterns relevant to the changed files. Read-only — do NOT `brv curate`.)

**BRV Read Access (reviewer):**

The reviewer may issue `brv query "<text>"` and `brv search "<text>"` at any point — for example, to check whether the change follows a curated pattern, respects a known invariant, or contradicts a prior decision note. Same rules as the implementer: check the injected context first, keep queries narrow, **never** `brv curate` or any state-changing command.

**Code reviewer returns:** Strengths, Issues (Critical/Important/Minor), Assessment, and a `## brv Queries Performed` section (same shape as the implementer's report: each query + one-line summary; or "None.").
