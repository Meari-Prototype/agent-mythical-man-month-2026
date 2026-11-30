# Chapter 12 · Sharp Tools

Brooks's chapter *Sharp Tools* examines editors, machines, compilers, debuggers, and libraries. Much of the 1975 text dealt with rationing scarce machine time—a constraint long vanished—yet Brooks's core methodological claim still stands: tool strategy is a top-level management decision that directly determines the order of magnitude of output.

## Harness Engineering

Brooks argued that a project manager must set a deliberate strategy allocating resources between general-purpose tools and project-specific tools. In 2026, that discipline is harness engineering: toolsets, context assembly, error handling, decision logging, and stop/escalation rules.

An agent system's real capability depends heavily on its harness rather than the base model alone. Brooks's five tool dimensions map cleanly to 2026:
- **General toolset**: file I/O, shell execution, API calls, web search;
- **Machine-time allocation**: model tiering by task difficulty;
- **Program libraries**: reference codebases and indexed project docs;
- **Debugging machines**: isolated sandboxes and test environments;
- **Resource planning**: per-task token, wall-clock, and retry caps.

## What Died

Reviewing the 1970s tools in this chapter reveals a clear pattern:
- **Dedicated target machines**: vanished with hardware standardization and OS abstractions.
- **Scheduled machine-time blocks**: faded after the 1990s, surviving faintly in exclusive GPU training reservations.
- **Logic simulators**: replaced conceptually by containers, VMs, and cloud sandboxes.
- **Three-tier master libraries** (private / integration / release): survived intact as Git's feature branch, staging, and production model.
- **PL/I**: Brooks's 1975 bet for the dominant language, retracted in 1995 as C, C++, and Java prevailed.

Concrete carriers age out; underlying principles of tool strategy endure.

## Text Editors

In 1975, Brooks judged that the single greatest labor-saving tool in programming might be the text-editing system. Because programmers spend most of their time modifying existing code, productivity hinges on tightening the locate–edit–verify loop.

Fifty years later, conversational coding agents (Claude Code, Cursor, Aider) are closed-loop text-editing systems: reading source and logs, patching code, executing checks, reading errors, and iterating—moving the human from manual execution to key decision points. From 1970s emacs to 2026 Cursor, the trajectory is continuous.

The editing boundary has shifted cleanly along judgment: routine code edits go to the agent, while humans focus editing effort on specifications and prompts. While writing this book, I handled structure, arguments, and phrasing; mechanical cleanup—replacing words, trimming redundant "not X, but Y" constructions, removing excess bolding, em dashes, and spacing inconsistencies—went to the agent.

## The Return of Batch Processing

As interactive time-sharing spread in the 1970s, Brooks maintained (and reaffirmed in 1995) that batch processing would never be fully replaced. Overnight builds, full test suites, and physics simulations need no human presence mid-run.

In 2026, fully autonomous agent systems (AI scientists, autonomous research frameworks, AutoML) are the contemporary revival of batch processing: submit a prompt, wait hours, read JSON logs. Batch processing fits tasks with complete specifications, automated criteria, and zero mid-run judgment. Tasks requiring mid-course redirection or user feedback demand interactive human-in-the-loop workflows. Confusing the two domains is a primary source of agent-engineering failure.

## Interactive Productivity

Brooks cited limited data showing interactive programming delivered at least twice the productivity of batch processing by eliminating idle wait cycles between iterations. In the agent era, conversational feedback drops to seconds while autonomous batch runs stretch to hours—widening the feedback gap by orders of magnitude. On judgment-heavy engineering tasks, interactive workflows routinely outperform autonomous batch loops by tenfold or more. Unless a task genuinely needs zero mid-run judgment, interactive should be the default.

## Summary

Specific tools come and go, while tool strategy endures: invest deliberately in harness design, leverage closed-loop editors, and match interactive versus batch workflows strictly to whether mid-course judgment is required.
