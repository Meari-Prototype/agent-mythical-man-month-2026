# Preface

## Foreword

In 1975, Fred Brooks published *The Mythical Man-Month*. Before writing it, he managed OS/360, IBM's mainframe operating system and one of the largest software engineering projects of the 1960s. When the project ended, he wrote a book on software engineering management rather than a technical postmortem—examining why large projects slip, why adding people to a late project makes it later, and why conceptual integrity should be the primary goal of system design. The book became a foundational text of the discipline.

Fifty years later, most of its judgments still hold, yet the medium of software development has changed fundamentally. Over the past two years, writing code has shifted from typing line by line on a keyboard to conversing with a language model that generates and edits code. Compared to earlier transitions—from assembly to high-level languages, or from monoliths to containers—this shift touches the act of writing code itself.

With the medium changed, do the problems Brooks described still exist? In everyday human–agent collaboration, nearly all of them remain. Telling ten subagents to finish a task in an hour runs into the same communication and integration bottleneck as hiring ten people in 1975 to finish in a month. Opening three parallel sessions to test three approaches mirrors the same instinct as assigning multiple teams to explore competing designs. Attempting to hand an entire project over to an autonomous agent still confronts the conceptual integrity problem of outsourcing to an independent group.

This book uses Brooks's 1995 Anniversary Edition as its base and rewrites it chapter by chapter in the context of 2026. Each chapter begins with a brief summary of Brooks's central argument and then examines how the same problem manifests in contemporary human–agent collaboration.

## Main Threads of the Original Book

A book stays in print for fifty years when it addresses underlying structures that outlast specific tools. Brooks's argument rests on three main threads.

First, the difficulty of software stems from the problem itself. Tools turn over every decade—assemblers in 1975, structured programming in 1985, object-oriented programming in 1995, agile in 2005, containers in 2015—and each transition brings claims that software's core difficulty has finally been solved. In "No Silver Bullet" (1986), Brooks gave the general rebuttal: software's fundamental difficulties live in conceptual construction, specification, and acceptance criteria—inside the problem being solved. Tools reduce accidental complexity while leaving essential complexity intact.

As an aside, some engineering complexity appears to be manufactured first before tools arrive to solve it.

Second, managing software is largely managing communication and judgment. As project scale and headcount grow, the largest cost shifts to keeping all participants aligned on the same conceptual model. Brooks devoted most of the book to communication structures: the surgical team, separation of architecture and implementation, the project workbook, milestone discipline, and independent product testing. These mechanisms address how information flows, how decisions are made, and who carries responsibility.

Third, documentation is a vehicle for decisions, not merely a record after the fact. Brooks argued that key project documents are nearly equivalent to the project itself, because the act of writing forces hundreds of small decisions into the open, and those decisions form the project's actual structure. Left unwritten, decisions stay in individual heads and drift away; written down, the project gains stable footing.

Taken together, the core of software engineering is organizing judgment, regardless of how technology evolves. In the agent era, part of that judgment is delegated to non-human actors, part of the record becomes prompts, and part of communication becomes tokens in a context window, yet the need to organize judgment remains unchanged. Teams that ignore this repeat decades-old failure modes with the newest agent systems.

## Intended Readers

By era, readers of *The Mythical Man-Month* fall roughly into three generations.

The first generation managed people. Between 1975 and 1995, they faced the same problems Brooks did: organizing teams of dozens or hundreds, estimating schedules, and avoiding the trap of adding manpower. The surgical team, chief architect model, independent test group, and "plan to throw one away" were written directly for them.

The second generation managed code. During the agile era from 1995 to 2025, team sizes shrank while software complexity grew rapidly. These readers drew conceptual integrity, modularity, iterative development, and documentation-driven design from the book. The 1995 Anniversary Edition added "No Silver Bullet" and Brooks's retrospective notes, completing this layer.

The third generation manages agents, beginning after 2024. Alongside themselves, developers now work with one or more autonomous actors capable of invoking tools and modifying files, turning daily work into orchestrating non-human executors while preserving overall coherence. The managed entity has changed, yet the underlying principles remain familiar because Brooks was always analyzing the general laws of multi-agent collaboration on large conceptual artifacts.

This book is written for the third generation. It assumes basic day-to-day familiarity with agent tools (such as Claude Code, Cursor, or Codex) and does not assume prior reading of Brooks. Each chapter summarizes the original argument before re-examining it in the agent context.

## Basic Terminology

Several terms recur throughout the book and are defined here.

* **agent**: A language-model system that autonomously selects tools, executes actions, observes results, and decides the next step. It differs from standard LLM chat (where a human drives each turn) and from traditional scripts (whose decision trees are fixed in advance). Its typical form pairs a model with tools (reading/writing files, running commands, web search) inside a loop: read context, choose action, execute, ingest output, repeat until done or interrupted.

* **harness**: The outer program framework that hosts an agent—essentially a state machine (expanded in the next section). It governs which tools the agent can invoke, what context it sees, how many turns it may run, when it stops, and how results are evaluated. The same model behaves markedly differently across harnesses; most evaluations of agent systems in this book target the harness layer.

* **subagent**: A child agent spawned by a primary agent to handle a relatively independent subtask, with the parent retaining control and receiving the child's report.

* **human-in-the-loop**: A workflow in which a human reviews, intervenes, and adjusts every step or every few steps, contrasted with fully autonomous runs loaded once and executed without intervention.

* **context window**: The physical upper limit on text length a model can process in a single call. Mainstream models offer 200K to 1M tokens—seemingly generous, yet still a hard constraint on complex projects.

* **token**: The basic unit of text processed by a model. Roughly 1 to 2 tokens per Chinese character and about 1 token per English word. Cost, latency, and context capacity are all measured in tokens.

* **criteria / milestone**: The standard for determining whether a task is complete. Brooks called this a milestone; in the agent era its close relative is the scoring or reward function. Clarity of criteria determines whether a system can be trusted.

## Harness and State Machines

Comparing the harness to a "body" makes the concept easy to picture, yet it easily misleads people into thinking of the LLM as the brain and the harness as its limbs—implying that the more complex and powerful the limbs, the better. That framing obscures the actual relationship. The harness is the caller, and the LLM is the callee function. What drives an agent forward is the outer harness state loop, rather than any autonomous initiative inside the LLM.

Precisely, a harness is a state machine responsible for issuing LLM API calls, providing tools, and managing context.

A state machine is one of the foundational abstractions of computer science: at any moment a system sits in a well-defined state, transitions to the next state based on current state and input, and performs an associated action. Traffic lights switch among red, green, and yellow on timer inputs; ATMs transition through idle, PIN verification, amount entry, cash dispensing, and card return; washing machines, elevators, and remote controls all run on state machines. Much of computer science consists of reducing complex problems to clean state-machine designs.

Common harness states include waiting for user input, holding a task and deciding the next step, invoking a tool and awaiting its return, calling the LLM and awaiting a reply, and returning a completed result. Transitions are triggered by LLM output, tool return values, user interruptions, timeouts, or errors; actions include invoking functions, appending results to context, issuing the next LLM call, or delivering output to the user.

Within this state machine, the LLM is a function invoked each turn to suggest the next step—a resource consumed per cycle. Without the outer loop, the LLM is a one-shot call; with the state loop, it becomes an agent.

Two corollaries follow and recur throughout this book.

First, agent behavior depends heavily on harness design. Chapter 3 examines three tenfold multipliers (model tier, harness quality, and architect capability) that compound multiplicatively. Because the harness is an active state machine, every transition rule shapes what the agent can accomplish, how far it can go, and how it fails.

Second, many agent failures occur at the state-machine layer. The LLM produces a sound judgment, yet the harness routes it poorly; the LLM raises a valid doubt, yet the harness has no state for verifying doubt; the LLM wants to pause and ask the user, yet the harness lacks a wait-for-confirmation branch. Upgrading the underlying model cannot fix state-machine defects.

For readability, later chapters generally use the word "agent" and draw analogies to human teammates (such as collaboration etiquette in Chapter 5 or subordinate managers withholding bad news in Chapter 14). Analogies aid intuition, yet underneath runs a state machine calling an LLM function in a loop.

## Context and Memory

Every interaction between the harness and the LLM is an independent, stateless API call. Each message typed in a chat window is physically a separate request, and consecutive calls within the same conversation can carry completely different payloads.

From the LLM's perspective, each invocation sees only the text passed into that call—its context. It retains no history, no memory of prior turns, no lasting impression of the project, and no persistent state across calls. Answering correctly on one turn and erring on the next are two unrelated events to the model.

The impression of memory in ChatGPT or Claude comes from the harness: before each call, the harness packages prior conversation history (full, summarized, or filtered) into the context and submits it together. What feels like memory is the harness handing the model a fresh briefing on every turn.

With the model held constant, context quality directly determines output quality. Feeding a model clean, relevant, well-structured context yields steady output; mixing in noise, contradictory instructions, and unrelated history yields confusion.

The central problem of agent engineering is therefore context construction. Tools fetch external information to place into context, the harness state machine schedules what enters and leaves, prompts open the context, and project documents supply its raw material. Nearly every practical question reduces to one: what should go into the context for this call?

This aligns directly with Brooks's principles. Conceptual integrity means core concepts in the context cannot come from uncoordinated sources; the surgical team means support roles assemble context while the surgeon holds intent; the documentary hypothesis means documents are the source code of context and code is compiled from it; milestone design means stop conditions must be stated explicitly in context and state transitions; no silver bullet means no model can reason over information absent from its context.

## The Halting Problem

A harness includes a "task complete" state. When should the system enter it?

In traditional state machines, the stop signal arrives from outside: an ATM ends when the user presses return, a traffic light follows a clock, a washing machine stops when the timer expires. Authority lies outside the loop, so termination is clear.

Many agent systems instead ask the LLM itself when to stop: "Is the task finished?" is issued as a call, and the loop terminates when the model says yes. Natural as this appears, it runs directly into a foundational boundary of computer science: the halting problem.

In 1936, while studying which mathematical problems are computable in principle, Alan Turing formulated the halting problem: given an arbitrary program $P$ and input $I$, does there exist a general program $H(P, I)$ that reliably determines whether $P$ running on $I$ eventually halts?

Turing proved by contradiction that $H$ cannot exist in principle. Assuming $H$ exists, one can construct a program $T$ that deliberately does the opposite of $H$'s prediction: given program $P$, $T$ asks $H$ whether $P$ halts on $P$; if $H$ says it halts, $T$ loops forever; if $H$ says it does not halt, $T$ immediately returns. Asking whether $T$ halts on $T$ produces a contradiction in both cases. Therefore no general halting decider can exist. This is a logical constraint from self-reference, unaffected by tenfold compute or longer thinking time.

In an agent system, the LLM is a function mapping context to output tokens and the harness is a state machine looping over tools and the LLM; together they form a program squarely within Turing's theorem.

One might object that Turing addressed whether a program *will* halt, whereas engineering asks whether it *should* halt. In an autonomous agent, implementation collapses that gap: the harness wires the model's answer to "should we stop?" directly into the loop's termination condition. Stronger models do not escape this boundary, because stronger models remain software.

A decidable subset does exist in practice. When completion criteria are fully formalized and verifiable by a deterministic program (passing specified unit tests, solving an equation, compiling cleanly), halting for that instance is decidable. The criterion sits in an external script and the harness simply checks it. Benchmarks such as SWE-bench run automatically precisely because they stay inside this decidable subset.

Once completion criteria cannot be fully formalized—delivering a feature that satisfies users, writing a review-ready report, deciding whether refactoring should continue—the LLM must decide termination on its own. Hence a working proposition:

**On tasks whose completion criteria cannot be fully formalized, no LLM-calling program can independently and reliably decide when it ought to stop.**

Individual agents do stop accurately on specific tasks, just as specific programs can be proved to halt by hand, yet isolated successes do not overturn general undecidability. A strict mathematical proof of this proposition is difficult because "incompletely formalized criteria" resists formalization itself, and stronger models increase the share of tasks where guessing succeeds. For engineering practice, two direct corollaries suffice.

First, any system claiming fully autonomous completion of open-ended tasks is betting that the model can reliably judge termination. On well-formalized tasks this works reasonably well; on context-dependent tasks, constraints outside the model's view cannot be bridged by running more turns, and failure rates remain high. This is the computability counterpart of "No Silver Bullet" in Chapter 16.

Second, external circuit breakers are indispensable. Because self-regulation cannot be trusted, the harness state machine must enforce hard limits externally: maximum turns, token caps, forced interruption after repeated identical errors, and hard budget cutoffs. These belong in state-transition code, never solely in prompts asking the model to behave. Chapters 5 and 14 develop these budget and stop-loss mechanisms.

## Reading Order

The book follows Brooks's chapter sequence:

* Chapter 1 · The Tar Pit: inherent difficulties of software engineering and new illusions of the agent era.
* Chapter 2 · The Mythical Man-Month: why adding resources fails to compress schedules linearly.
* Chapters 3–7: five facets of communication and organization (the surgical team, conceptual integrity, the second-system effect, passing the word, the Tower of Babel).
* Chapters 8–9: estimation and size control.
* Chapter 10 · The Documentary Hypothesis: the methodological hub of the book.
* Chapter 11 · Plan to Throw One Away: iteration, maintenance cost, and system entropy.
* Chapter 12 · Sharp Tools: development tools and environments.
* Chapter 13 · The Whole and the Parts: system integration and debugging.
* Chapter 14 · Hatching a Catastrophe: schedule control and self-deception.
* Chapter 15 · The Other Face: documentation.
* Chapters 16–17: "No Silver Bullet" and "No Silver Bullet" Refired—essential complexity and tool boundaries.
* Chapter 18 · The Distribution of the Death List: closing synthesis.

Reading sequentially from Chapter 1 is recommended. If time is short, start with Chapters 2, 10, and 16—covering resource allocation, the role of documentation, and capability boundaries.
