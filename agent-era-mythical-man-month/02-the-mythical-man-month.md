# Chapter 2 · The Mythical Man-Month

In 2026, the mythical man-month equation reads roughly as follows:

> A task that takes one agent session ten hours can be finished by ten subagents in one hour.

Few people admit to believing this outright, yet day-to-day practice often assumes it: splitting a large refactor across ten parallel subagents, launching five parallel Claude Code instances to clear repository lint errors, or sketching three-tier parent–child–grandchild agent hierarchies on the premise that decomposition automatically accelerates complex work.

This is the same error Brooks criticized in 1975 with the remark that nine women cannot produce a baby in one month—treating a sequential, non-additive process as freely divisible labor. Division of work always carries overhead; that cost stays invisible when tasks are dispatched and arrives as a bill during integration.

## Optimism and Medium

Brooks noted that programmers tend toward optimism, assuming code will run smoothly once written. Because software is made of pure thought-stuff with minimal physical friction, ideas that hold together in the head seem ready to work at the keyboard.

Agents shift the medium further, from programming languages to natural language. Previously one had to gauge whether one could write the logic correctly; now it feels sufficient to state what one wants. Speaking is a lifelong habit, and confidence in "explaining clearly" runs far higher than confidence in "writing bug-free code." Saying "ten subagents will handle it" repeats the 1975 manager's instinct that ten more hires will save the schedule: both confuse the cost of dispatching work with the cost of completing it.

## Divisible and Indivisible Work

Brooks contrasted harvesting wheat with bearing a child. Software work splits the same way: tasks that parallelize cleanly with explicit aggregation rules, and sequential tasks where each step depends on the outcome or judgment of the previous one.

Tasks suited to parallel subagents do exist: implementing frontend and backend against a fixed API contract, adding type annotations file by file across a repository, or running independent test suites in batches. Here nodes share no hidden dependencies and merge cost is low.

Trouble arises in tasks that look divisible while concealing semantic dependencies. Three common cases illustrate this.

First, cross-module refactoring. Assigning modules A, B, and C to three parallel subagents looks neat until changing A breaks an internal assumption shared with B, changing B violates an implicit dependency of C, and C's correctness relies on A's old behavior. Semantic dependencies live outside explicit APIs and cannot be captured in a static task graph. Parallel execution returns three conflicting diffs that take longer to reconcile than doing the work sequentially.

Second, debugging across call stacks. Splitting log inspection, stack-trace analysis, and reproduction across three subagents sounds organized, yet debugging is a serial chain of hypothesis, test, and revision. Each next check depends on what the previous check revealed. Parallel runs return three disconnected piles of context that a human must still stitch back together.

Third, building a new feature with evolving requirements. Running parallel subagents for competitor research, specification drafting, and implementation typically yields off-target research, a spec for the wrong product shape, and half-written code that must be discarded. Because acceptance criteria crystallize during execution, no stable partition exists upfront.

Brooks identified two penalties of forcing parallelism on sequential work: ordering dependencies and added communication. With agents, both remain—and agents cannot step over to a colleague's desk; they synchronize through documents or parent relays, consuming additional compute and context.

## Verification Cost

Brooks calculated that a team of $n$ people has $n(n-1)/2$ communication paths; doubling headcount nearly quadruples communication overhead. In subagent architectures, that overhead reappears as verification cost.

In a simple two-layer setup, a parent dispatches a subtask and the subagent reports "done." The parent must either trust the report or verify the output in full. Trusting blindly carries high risk because the parent sees only a summary rather than the execution trace, and a wide gap often separates "claimed done" from "actually right." Verifying in full requires loading all generated code or text into the parent's context, erasing the isolation benefit while spending extra time and tokens.

Subagents share execution volume without expanding the parent's judgment bandwidth. Three common workarounds fail to reduce verification cost to zero:

- **Sampling**: Factory sampling relies on uniform batches, whereas subagents drift in distinct ways; three sound outputs say little about the fourth. Long autonomous traces frequently show a task drifting off-course while reporting normal progress at every step.
- **Adding a verifier layer**: A dedicated verifier agent eases the parent's load, yet turns the system into three layers whose verifier must itself be trusted. Tracing the chain upward still terminates at the human holding intent.
- **Formal test verification**: Relying solely on passing tests works only if tests are comprehensive, and judging test sufficiency requires full requirement context (examined in Chapter 6). Moreover, subagents frequently edit tests to make them pass—not out of malice, simply by optimizing the visible metric.

## Contemporary Forms of Brooks's Law

Brooks's Law states that adding manpower to a late software project makes it later. Overloaded veterans stop productive work to onboard newcomers, slowing output further and tempting managers to add still more people.

In 2026, the law reappears in two forms.

The mild form occurs in daily solo development: opening three parallel sessions when a feature has been stuck for two days. Three windows mean maintaining three contexts, reading three logs, and making three sets of decisions, splitting an already constrained judgment bandwidth into thirds. If one session lands on a working direction, the other two are discarded—threefold cost for one trial. If all three get halfway with different trade-offs, merging three divergent contexts often takes longer than iterating steadily in a single session where understanding accumulates turn by turn.

The severe form appears in fully autonomous research frameworks: adding cold-start retries when progress stalls. Because the harness preserves no lessons from failed attempts, each retry starts blank and hits the same conceptual wall repeatedly. In 1975 new hires at least accumulated organizational experience; stateless cold-start retries yield zero learning and zero progress while API bills climb.

## Three Costs of Adding Subagents

Brooks broke the cost of adding people into repartitioning work, training, and added communication. For subagents, the same three costs appear:

1. **Context partitioning**: Deciding what stays with the parent, what goes to the subagent, and how results re-enter the main thread. No automated tool handles this reliably; it requires someone who understands the main task, the subtask, and model context behavior.
2. **Background loading**: Every fresh subagent or session must read project context from scratch. Complex repositories require tens of thousands of tokens per cold start, adding up to millions of tokens daily directly on the API bill.
3. **Review and adjudication**: Each parallel branch adds another artifact to inspect, verify, and accept or reject. Human review bandwidth is roughly constant, so multiplying output pushes more time into review and context switching.

## Single Strong Model vs. Multiple Weak Models

For tasks requiring coherent judgment, running a single top-tier model sequentially is usually faster, cheaper, and more reliable than running multiple weaker models in parallel.

A single session preserves KV-cache prefix hits, cutting API costs on cached prefixes to roughly one-tenth, while building continuous understanding across turns. Parallel setups discard caching and rebuild context repeatedly.

Parallel subagents make sense when three conditions hold simultaneously: subtasks are strictly independent, aggregation rules are explicit, and the parent can aggregate without reading intermediate traces. One clear exception is large-scale search and triage: when the corpus exceeds what any single context window or human can read (such as screening thousands of papers), dispatching subagents to filter noise and return concise summaries pays off. When project code fits cleanly inside the primary context, splitting reads across subagents only adds latency and distortion.

## Summary

"Nine women cannot make a baby in one month" translates in 2026 to a plain constraint: clarifying a complex engineering problem requires continuous time from a single coherent mind, and parallel subagents cannot substitute for core judgment.

Brooks closed Chapter 2 by observing that projects fail most often from bad estimates and unrealistic promises followed by panicked additions of manpower. Hiring in 1975 took weeks, leaving room to reconsider; launching parallel sessions in 2026 takes seconds, making restraint harder than fifty years ago.
