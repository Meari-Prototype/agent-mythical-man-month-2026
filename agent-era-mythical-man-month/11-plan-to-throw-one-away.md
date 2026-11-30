# Chapter 11 · Plan to Throw One Away

Brooks opens with chemical engineering. A reaction that works in the laboratory cannot be scaled directly to a full plant; engineers first build a pilot plant—larger than the lab bench, smaller than the factory—to surface scale-up problems, then tear it down once the real plant is built.

Software follows the same rule. The first system built is almost always flawed because you only learn what you truly need by building it. Rather than patching it indefinitely, discard it and rebuild with what you learned. In 1975 throwing away a system cost dozens of man-years; in 2026 discarding an agent attempt costs a few dollars in API fees. "Plan to throw one away" becomes an everyday habit.

## The Reconnaissance Build

On a first pass, real user needs, production edge cases, stack pitfalls, and architectural blind spots are still hidden. The value of version one lies in surfacing those unknowns, while the code itself is usually twisted by mid-course patches.

When starting a new project with an agent, run a small, representative real task as a reconnaissance pass—never intended to ship—purely to observe where the agent guesses wrong, what context is missing, and where the workflow stalls. Fold those findings into prompts and specs before launching production work. Keeping reconnaissance separate from delivery yields faster, cleaner output.

## Requirements Change During Construction

Brooks observed that developers deliver user satisfaction, not merely a contractual artifact. Because software is intangible, users rarely know what they truly want until they see and use a working prototype.

Agents cut prototype turnaround to hours, removing any reason to polish a specification to perfection before writing code. Draft enough to start, generate a working prototype, gather user feedback, update the spec, and iterate.

The prerequisite is a real user or decision-maker in the loop. Fully autonomous systems try to automate user feedback with scoring functions or simulated user agents, yet scorers miss newly discovered desires and simulated users reflect only training-data averages without genuine business stakes.

## The Obligation to Justify Decisions

Brooks cited Cosgrove's observation that programmers avoid writing design documentation less from laziness than from hesitation: putting a tentative decision on paper obligates you to defend why you chose it, why you rejected alternatives, and whether you handled edge cases.

The agent-era counterpart is the bare reply "Fixed." After minutes of edits, the agent reports completion without mentioning root cause, rejected fixes, or test coverage.

The remedy is making rationale mandatory in the workflow: every bug fix includes a brief note on root cause, chosen fix, and discarded alternatives; major edits include a change summary. Beyond leaving a record, requiring justification forces the model to reason more carefully while editing.

## Entropy in Long Sessions

Brooks cited Lehman and Belady's law: almost every modification degrades system architecture and increases disorder; careful maintenance only slows decay.

In 2026, this law plays out rapidly inside long conversation contexts. After dozens of turns on a complex problem, a context accumulates early guesses, rejected designs, temporary patches, and conflicting instructions. Reasoning quality declines and recent constraints get lost.

The remedy is starting fresh: distill settled conclusions into a Markdown document and open a clean session loaded with that document. My own threshold is a few dozen turns or whenever the agent starts missing intent.

At the 200K-context tier (such as Codex), context compaction is common; previously occupancy dropped sharply from 90% back to 60%, though recent runs show less abrupt drops, likely aided by internal task tracking (the 5.6 model window appears around 350K). With Claude's 1M context, I update documents and open a fresh session around 50%–70% utilization (at most 85%) and rarely rely on compaction. Compaction works by asking the model to summarize earlier turns—consuming quota while locking conclusions inside one session rather than saving them to portable project docs.

## Maintenance Cost

Brooks cited data showing maintenance exceeds 40 percent of development cost, a share later studies placed at 60 to 70 percent across bug fixes, new features, and environment adaptation.

Conversational coding preserves incremental maintenance and its compounding gains. Fully autonomous systems restart from zero on each run, seemingly eliminating maintenance while actually folding full rebuild costs into every new sample whenever a requirement shifts or a bug appears.

## Fixes and Regressions

Brooks noted that fixing one defect introduces a new defect 20 to 50 percent of the time, giving rise to regression testing after every fix.

Agents readily make locally plausible edits that break implicit assumptions elsewhere outside their current context. Fortunately, agents can now run regression suites automatically; any workflow that edits code without mandatory regression runs is gambling against those odds. Fully autonomous systems that skip repair and resample from cold starts face an even worse trade-off: repeating the same conceptual errors across runs.

## Summary

Software is an evolving artifact rather than a one-shot deliverable. Running cheap reconnaissance passes, converging requirements through fast prototypes, requiring decision rationale, resetting long sessions before entropy sets in, and enforcing regression tests put "plan to throw one away" into daily 2026 practice.
