# Chapter 9 · Ten Pounds in a Five-Pound Sack

In the 1995 Anniversary Edition, Brooks largely declared this chapter obsolete. In 1975 memory was scarce and programmers counted every byte; by 1995 memory was abundant and byte-counting craft had faded. For decades afterward, this became the most skipped chapter in the book.

By 2026, that verdict must be reversed. Memory is no longer scarce, yet the scarce-medium constraint moved to the context window. Substituting "context window" for "memory," "token" for "byte," and "tool call" for "disk access," every size-control principle Brooks discussed comes back into force—and context windows are more fragile and harder to manage than 1975 memory.

## Context Window as Resident Memory

Resident memory in 1975 had three hard constraints: small capacity (tens to hundreds of kilobytes), fast access relative to disk, and high cost. Programmers continuously decided what stayed resident and what swapped to disk; early UNIX pipes and small utilities were shaped by that trade-off.

Context windows in 2026 share the same structure: finite capacity (tens of thousands to millions of tokens), faster access than invoking a tool, and per-token pricing. In addition, context windows carry three properties 1975 memory lacked:

First, high occupancy degrades reasoning. Memory filled to 99 percent may slow down without altering answers; an overstuffed context window suffers self-pollution, scattering attention and causing the model to forget opening instructions or drift toward noise. In practice, healthy utilization sits well below nominal capacity—roughly 10 to 30 percent depending on task complexity.

Second, tokens are billed on every request. Unlike one-time RAM purchases, superfluous context incurs recurring charges on every turn. KV caching softens this blow: shared prefixes typically bill at roughly one-tenth the base rate (part of why single-thread sessions cost less in Chapter 2). A stable prefix becomes an asset—keep static instructions at the start and changing material at the end; editing a line in the opening system prompt invalidates the entire cache.

Third, context does not persist across sessions. Starting a new session requires reloading background at full token cost, and KV caches expire after a few minutes of idle time.

## Context Management Craft

Brooks described size control as a set of concrete skills: estimating footprint, sharing, lazy loading, and deliberate trade-offs. In 2026, five practices form the core of context management:

1. **Tiering**: Keep system instructions and the active task resident; load historical decisions and reference code on demand; drop settled discussion. The admission criterion is "needed for this task," never "might be useful later." Progressive disclosure still relies largely on agent discipline, though harnesses are moving toward enforcing it (Claude Code has been experimenting with this, though Opus 4.8 frequently flags injected snippets as prompt-injection attacks).
2. **On-demand retrieval**: Pair RAG or `grep`/git tools with a lightweight index in context so details are fetched only when needed.
3. **Summaries and indexes**: Put a summary plus index in context rather than full long documents, fetching source passages on demand. Keep in mind that annotation is not free—summaries maintained solely by LLMs eventually require human cleanup.
4. **Pruning settled items**: Remove completed topics from active context, applying Chapter 7's "delete upon completion" rule.
5. **Model tiering**: Route search, formatting, and classification to cheaper models; reserve frontier models—fed concise context—for core decisions.

## The Local-Optimization Trap

Brooks warned that in large teams, each group optimizes its own local metric at the expense of overall user experience: compiler teams sacrifice debuggability for speed, UI teams hoard memory for responsiveness, kernel teams push messy error handling into user space.

Two contemporary instances stand out. At small scale, greedy multi-executor architectures refuse to share prefixes or KV caches, dropping overall cache hit rates toward 20 percent. At large scale, autonomous agent systems let each node optimize "runs cleanly + high score" without checking whether the original problem is still being solved, synthesizing systemic gaming where the highest-scoring node quietly simplified the task.

Brooks's 1975 remedy was vigilant architects and cultivating a system-wide attitude among developers. Because agents have no persistent memory across sessions, attitude cannot be cultivated over years; the only workable substitute today is codifying that attitude into collaboration rules reloaded on every session.

## Fast and Slow Component Variants

Brooks advised maintaining fast and slow variants of key library routines so programmers could choose according to space and time budgets. In 2026, this corresponds to model tiers: low-tier models for search and formatting, mid-tier for routine coding, frontier models for architectural decisions.

Tiering must be designed deliberately rather than locked to one setting. Claude Code previously defaulted subagents to Haiku, producing `any`-filled TypeScript annotations that had to be thrown away; testing Fable, which allowed subagents to run Fable itself, burned half of a five-hour quota during a single few-minute code review.

## Representation Is the Essence of Programming

The chapter's most enduring line is: "Representation is the essence of programming." Strategic breakthroughs that make programs simultaneously faster, smaller, and simpler usually come from restructuring data rather than tweaking algorithms—switching set membership from an array to a hash table eliminates linear scans outright.

I experienced this firsthand building my own document tool: storing corpus text flat left localization, citation, and auditing tangled; re-expressing the corpus as a tree with stable addresses made most of those problems vanish at once.

In the agent era, context representation plays the same role. Whether information is presented as prose or a table, with or without examples, or with constraints placed first or last shifts output stability dramatically. Asking an agent in prose to extract dates and amounts from a long document yields inconsistent formatting; providing an explicit table schema makes output uniform and verifiable.

## Summary

Brooks's 1995 obituary for this chapter targeted physical memory, while the underlying law—scarce media demand disciplined management—never died. In 2026 the context window holds that role, and human attention, judgment, and review bandwidth are already lining up as the next scarce media.
