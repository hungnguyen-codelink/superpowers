---
name: architectural-memory
description: Use at the start of any development work that may touch architectural surface. Shapes brainstorming toward eliciting the user's tacit mental model, produces a pre-implementation decision note per task, captures in-flight refinements during implementation, and curates all of it to byterover (brv). Active through the full brainstorm → plan → implement cycle.
---

# Architectural Memory

## Purpose

This skill turns the normal brainstorm → plan → implement cycle into a **two-way teaching loop** that accumulates as a living architectural memory in byterover.

- **Brainstorm = human teaches agent.** Your job is to surface the human's tacit mental model by asking questions that force articulation — the Feynman technique. Silent, correct-sounding drafts defeat the purpose; provoke the human to correct you.
- **Implementation = agent teaches human.** Make your decision reasoning explicit. Alternatives considered, invariants preserved, moments where reality contradicted the plan — all visible, not buried.
- **byterover is the substrate.** Both directions accumulate there via `brv curate`. Juniors read what has been curated; seniors curate by correcting your drafts.

`brv curate` fires at every step where new knowledge emerges: during brainstorm when the user articulates context, at end of brainstorm for the decision note, during implementation when in-flight refinements surface, at task completion for the finalized note. Not only at the end.

## Before brainstorming — check prior context

A `UserPromptSubmit` hook runs `brv query` against the user's prompt and injects the top results into your session *before you see the prompt*. Assume this has happened. If you notice no injected context and the topic could plausibly touch architectural surface, run `brv query` yourself against the key terms of the prompt — do not restart from zero when memory exists.

When you see injected prior context:

- **Start from it, do not repeat it back as your own discovery.** The team already figured this out.
- **Use it to sharpen your first clarifying question.** If prior context says "rate limiting lives in `rateLimiter.ts`, invariant: internal calls bypass," your first question is *"Is this change meant to extend `rateLimiter.ts`, or is it the moment to revisit the internal-bypass invariant?"* — not *"Where does rate limiting live?"*
- **Treat prior context as potentially stale.** If the user contradicts a byterover entry, the user wins; flag the entry for review via `brv review` or direct correction during curation at end of brainstorm.

## During brainstorming — elicit, do not just answer

<!-- filled in Task 2 -->

## End of brainstorming — produce the decision note

<!-- filled in Task 3 -->

## During implementation — capture in-flight refinements

<!-- filled in Task 4 -->

## Task completion — quality rubric and curate

<!-- filled in Task 5 -->

## Trivial-task skip

<!-- filled in Task 6 -->

## Interacting with brv

<!-- filled in Task 6 -->
