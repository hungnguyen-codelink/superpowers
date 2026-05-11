## 6. Superpowers + Memory Layer

> **Goal:** Layer a persistent memory system on top of customized Superpowers so sub-agents can share findings across sessions and the workflow accumulates project understanding over time.

**What changed from Exp #3:**
- Added a memory layer (byterover + architectural-memory skills) that captures findings, decisions, and codebase patterns across sessions
- Wired query/curate hooks so agents read prior context before working and write back what they learn
- Introduced a Feynman-style loop for bootstrapping codebase understanding into memory

### Pros

- **Strong cross-agent context sharing** — sub-agents understand the current state of the project meaningfully better when memory is primed; agent 1 records its findings and agent 2 picks them up directly, removing the re-discovery cost that plain sub-agent workflows pay every dispatch
- **Higher recall on past information** — retrieval of prior decisions, patterns, and architectural notes is noticeably more reliable than relying on session context alone

### Cons

- **No token savings** — memory improves recall but does not reduce token consumption; every query and curate step still pays for context, so the layer adds capability without lowering operational cost
- **Inefficient codebase-seeding loop** — the Feynman-loop method for learning the codebase generates a large number of tokens and requires too many user-facing prompts to converge, making the initial seeding step expensive and high-friction relative to the value it produces upfront

> **Takeaway:** The memory layer pays off where multi-agent context sharing matters most — sub-agents arrive informed instead of cold — but it is not a token-reduction strategy, and the current onboarding loop needs a cheaper, less interactive path before the layer is worth turning on by default.
