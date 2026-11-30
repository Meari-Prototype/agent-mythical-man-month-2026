# Chapter 5 · The Second-System Effect

The previous chapter established the architect's authority over conceptual integrity. This chapter examines the architect's most common failure mode: the second-system effect.

When an architect designs a first system, limited experience, tight schedules, and scarce resources keep the result lean and restrained. Along the way, however, the architect accumulates a backlog of postponed ideas. When the second system begins—now backed by credibility, budget, and authority—all those stored ideas get poured in at once. Each idea makes sense individually; combined, they produce a bloated, over-engineered system that often turns out to be the worst work of the architect's career.

Brooks pointed to OS/360 as his case study: its designers had built the clean, practical 1410–7010 disk operating system before packing every deferred ambition into OS/360. Windows NT in the 1990s is often cited similarly. Because software lacks hard physical constraints, almost anything can be added until the conceptual structure collapses.

In the agent era, the same habit persists on new carriers.

## Five Guidelines for Architects

Brooks offered five rules to keep architects from stifling implementers:

1. Remember that the implementer bears creative responsibility; suggest rather than dictate implementation details.
2. Be ready to suggest one workable implementation while accepting other sound ways to achieve the objective.
3. Offer suggestions quietly and without fanfare.
4. Do not claim credit when your suggestion is adopted.
5. Listen carefully to implementers' suggestions for improving the architecture.

In 2026, these five rules read almost verbatim as guidelines for working with agents:

First, do not treat an agent like a macro. Dictating every variable name and line of code in a prompt closes off better implementations. When discussing tasks with an agent, I explicitly ask it not to ask me about function names or line-level syntax, and not to substitute function names for functional logic.

Second, provide a reference implementation rather than rigid commands. Showing a working example—or pointing to the conventions of a well-known open-source project—communicates far better than long lists of rules, while staying open to alternative approaches the agent proposes.

Third, threats and ALL-CAPS emphasis ("YOU MUST," "IMPORTANT!") do not improve accuracy. Testing consistently shows calm, matter-of-fact prose outperforms intimidation.

Fourth, accept better solutions when an agent proposes them instead of clinging to your first design impulse.

Fifth, take an agent's architectural criticisms seriously. It has seen far more open-source codebases and anti-patterns than any single engineer.

## Early and Continuous Communication

Brooks opened this chapter by emphasizing early, continuous communication between architect and implementer to build cost awareness and confidence. In 1975 this relied on formal reviews and weekly reports.

Conversational collaboration in 2026 compresses that cadence to every turn. The opposite hazard now appears: interrupting too often can break an agent's reasoning chain. Keeping balance returns to the five guidelines above—give direction, avoid micromanaging syntax, and listen to feedback.

## The Second-System Effect in Prompts

The first place the second-system effect strikes in the agent era is prompts.

A first prompt for a new task is usually short and works surprisingly well. To lock in that reliability, one starts appending rules: a formatting constraint after one messy output, an edge-case clause after one miss, tone rules, error handling, and a glossary. Every addition has a real incident behind it. By the twentieth rule, the prompt has grown from a paragraph to thousands of words.

The side effect arrives quickly: under a thick stack of rigid rules, the agent grows timid and mechanical, optimizing for rule compliance while losing flexibility on novel cases.

The remedy is restraint—asking whether each rule addresses a recurring systemic flaw or a rare fluke. Rare slips are better corrected in conversation; lasting prompts stay short, pinning down only safety boundaries, key interfaces, and core terminology.

In my own medium-sized project (nearly 70,000 lines of code), after experimenting with custom and built-in memory systems, my permanent cross-project prompt comes down to four sentences:

> "First consider the intent behind my instruction, confirm anything unclear or uncertain with me, and then execute. Voice your doubts so I can clarify."
> "Do not write any code until you have 100% confidence in the implementation; keep asking and discussing until you are sure."
> "Do not take actions without my explicit approval; ask directly."
> "Do not multiply entities beyond necessity."

## The Second-System Effect in Agent Frameworks

A second hotspot is agent orchestration frameworks (such as LangChain, AutoGen, CrewAI, and internal platforms).

Version 1 is usually plain and useful: a loop, a few tool calls, and simple prompt templates. Version 2 roadmaps routinely pile on multi-role class hierarchies (planner, executor, critic), inter-agent protocols, DAG graphs, pluggable memory backends, built-in verifiers, custom scoring functions, and visual debuggers. Once released, developers discover that learning the abstraction costs more than writing a plain loop, and either stay on v1 or roll their own.

A healthy v2 subtracts unused features and hardens what works—rare in industry because deletions are hard to market. My own project's memory module became such a v2, and I am currently planning to remove it.

## The Second-System Effect in Personal Workflows

The third carrier is personal workflows. A simple set of prompts and commands yields immediate gains; formalizing it adds custom aliases, chained shell scripts, best-practice checklists, multiple subagent roles, and cross-session memory until maintaining the workflow rivals doing the work itself.

A clear test cuts through workflow bloat: every prompt is an API call, and hooks, cron jobs, and loops fire API calls automatically. Ask of every automated step whether it genuinely justifies an LLM API call.

Many popular automations merely ask the model to restate existing context: a cron job summarizing daily commits (`git log` is already clear), a save hook checking obvious issues (linters and compilers are free and deterministic), or a loop checking CI status (a short `curl` script suffices). Handing deterministic work to an LLM spends money to trade determinism for randomness. Reserve LLM calls for genuine judgment—pattern synthesis, weighing conflicting signals, contextual advice—and return deterministic tasks to conventional software.

## Budgets in Tokens and Seconds

Brooks closed with a practical rule: allocate byte and microsecond budgets to every feature. In 2026, those scarce units become tokens and seconds.

Each "nice-to-have" step adds context, tool rounds, and latency until a few-cent task balloons into tens of dollars and hours of runtime. Hard budgets—token caps and wall-clock limits enforced in code—force trade-offs before bills spiral. Many autonomous systems default to "run until success" without defining success or setting a stop-loss.

Budget controls themselves require restraint. When Codex introduced a hard cutoff around 500 thinking tokens, reasoning chains were truncated mid-thought; stacking an external cutoff atop a model's own reasoning-effort control created two competing governors and degraded output quality.

## Summary

From 1975 operating systems to 2026 prompts, frameworks, and personal workflows, the second-system effect changes carriers while keeping the same mechanism: locally reasonable additions compounding into bloat. The cure remains discipline—cutting features, staying simple, and recognizing when a plain first version is already enough.
