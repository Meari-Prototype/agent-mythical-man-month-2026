# Chapter 7 · Why Did the Tower of Babel Fail?

Brooks opens with the biblical Tower of Babel. The builders had materials, technology, and manpower, yet the tower failed because their languages were confounded and communication broke down.

Software projects fail for the same primary reason—not lack of tools or talent, but communication failure. Once communication breaks, groups proceed on private assumptions and produce modules that run individually yet refuse to work together.

In the agent era, spinning up multiple parallel actors is cheap, making Babel failures more frequent rather than rarer. This chapter covers three core mechanisms: assumptions replacing verification, the project workbook, and Parnas's information-hiding debate.

## Assumptions vs. Verification

Brooks traced schedule disasters and defects to "the left hand not knowing what the right hand is doing"—specifically, substituting assumptions for verification. Team A needs to call Team B's module, feels unsure about an edge case, avoids the delay of asking, assumes behavior X, and ships. Team B implemented behavior Y, and integration breaks. Whenever an organization makes assuming cheaper than checking, people default to assuming.

The same happens in human–agent collaboration. When a prompt leaves tacit premises unstated, an agent rarely pauses to ask; trained to guess and proceed, it fills gaps with its highest-probability guess, yielding outputs that miss the mark in a different direction each time.

The remedy is forcing verification into the workflow upfront. My collaboration rules require discussing before coding, restating unclear requirements for confirmation, and never implementing on unverified guesses. Fully autonomous multi-agent systems lack any clarification step: every ambiguity gets filled by independent guesses at launch, producing incompatible branches by design.

## The Project Workbook

Brooks devoted substantial space to the project workbook—not a single file, but the structural skeleton organizing all project documents (objectives, schedules, memos, change logs, design rationale, interface specs, test reports). Scattered documents quickly become unfindable, contradictory, or forgotten. Brooks required that every project document live inside one structure, designed early, visible to all, kept current, and highlighting changes since the last reading.

Today the carrier is shared docs, wikis, and Git repositories. In the agent era, the workbook also serves as onboarding material for every new session: a fresh agent knows nothing of prior months and must come up to speed within minutes.

A practical contemporary workbook consists of four core files:

1. **Clause-numbered specification (e.g., `projectneed.md`)**: Every requirement carries a stable address so conversations can cite "clause 4-16" directly, saving tokens and preventing paraphrasing drift.
2. **Decision log**: One entry per significant decision with rationale and errata history—superseded decisions are amended rather than deleted so new sessions see the trajectory (personally, I keep much of this in code comments and git history).
3. **Active hotspot (`NOW.md`)**: Tracks ongoing and pending work under a strict "delete upon completion" rule.
4. **Collaboration rules (`AGENTS.md`, `CLAUDE.md`)**: Codifies team habits—discuss before coding, diagnose failed tests before editing, commit docs alongside code—reloaded at the start of every new session.

## Delete Upon Completion

Brooks's requirement to focus on "changes since last reading" is realized cleanly by `git diff`, which serves as both the review unit for agent output and the interface for correction rights.

The new challenge is document bloat: projects accumulate tens of thousands of words in weeks, exceeding both human attention and context windows. The remedy is deleting completed items from the hotspot document immediately. The hotspot answers "where do I pick up now?"—historical records belong in version control and decision logs. Keeping my own hotspot between a few dozen and a few hundred lines preserves signal density.

## The Parnas Debate

In 1971, David Parnas proposed information hiding: modules should expose only interfaces and conceal internal implementations. Brooks opposed this in 1975, arguing that hiding the whole breeds fragmentation. In the 1995 Anniversary Edition, Brooks famously reversed himself in brackets: "Parnas was right, and I was wrong."

In 2026, both are right—on different layers:

- **Execution layer (Parnas wins)**: Context windows physically enforce information hiding. Stuffing irrelevant background into a subagent degrades attention and output quality; during execution, show only relevant interfaces and necessary context.
- **Accountability layer (1975 Brooks wins)**: Auditing and debugging require full visibility; an auditor cannot diagnose internal flaws through interfaces alone. Hide during execution, reveal during accountability.

This layered rule clarifies whether agent memory systems should attach automatic injection hooks. Auto-memory writes lessons at session end and injects them automatically next time, yet as a project evolves from v1 to v3, stale memories mislead new sessions and models cannot reliably tell which entries are obsolete. I keep memory unhooked—stored for explicit on-demand lookup while every new session starts from the current workbook. Even then, maintaining a dedicated memory system carries real complexity; whether software engineering truly needs one beyond well-maintained project documents remains an open question.

## Boundaries of Necessary Communication

Brooks stated that the purpose of organization is to reduce the amount of communication and coordination necessary—cutting needless meetings through clean division of labor without severing essential information flow.

Many autonomous multi-executor agent frameworks drive communication to zero: short repair chains run isolated from one another with no cross-run learning. Their logs reveal dozens of "iterations" that are really independent cold samples plus error-driven patches, repeating identical conceptual mistakes. Sound agent organization specifies explicitly what must be shared (and when) and what should stay hidden.

## Networked Information Flow

Tree-shaped org charts reflect reporting authority, whereas real information flows as a network. Routing cross-team information up and down a hierarchy slows delivery and distorts meaning; Brooks advocated direct lateral links overlaid on the tree.

Agent execution graphs are often tree-shaped (parent spawning subagents), yet information should not bubble up and back down the tree. Instead, all branches should read from and write to a shared state—shared specs, decision logs, and the repository—so every branch works against the same reality.

For the same reason, I remain skeptical of dynamic runtime workflows and parallel git worktrees: dynamic workflows leave communication topology undefined until runtime, and worktrees hand each branch a separate diverging copy of reality.

## Summary

The Tower of Babel failed from broken communication. When spinning up parallel agents costs pennies, avoiding Babel still relies on verifying before assuming, maintaining a live workbook, pairing execution-layer hiding with audit-layer transparency, and grounding all branches in a shared state.
