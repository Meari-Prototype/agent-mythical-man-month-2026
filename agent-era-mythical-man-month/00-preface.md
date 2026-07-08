# Preface

## What This Book Sets Out to Do

*The Mythical Man-Month* is a management book Fred Brooks wrote in 1975. He had managed OS/360, IBM's mainframe operating system — the largest single software engineering effort humanity had undertaken in the 1960s. When the project ended, he didn't write a technical retrospective. He wrote a book about why large projects are always late, why adding people only makes them later, and why conceptual integrity is the highest goal of design. That book became the bedrock of the entire software industry.

Fifty years on, the book hasn't aged out. But it has reached the point where it needs a re-reading.

Over the past two years, software development has undergone a fundamental change in medium: the act of writing code has shifted from fingers moving on a keyboard to a conversation between a person and a language model. This change runs deeper than any other shift in the past fifty years.

But the question is: do the old afflictions Brooks described still exist on this new medium?

My answer is that all of them do, and nearly every one resurfaces in a new form in the daily practice of human-AI collaboration. Spinning up ten subagents to finish something in an hour is the same curse as "hiring ten people to finish it in a month" in 1975. Running three parallel sessions to try three approaches is the same psychological reflex as "sending a few teams to try different approaches" in 1975. Letting an agent autonomously complete an entire project faces the same conceptual-integrity problem as "outsourcing it to an independent team" in 1975.

What this book does is rewrite Brooks's original (based on the 1995 twentieth-anniversary edition) chapter by chapter. It takes Brooks's skeleton and rewrites each chapter in the context of 2026. At the start of each chapter I'll try to state, in a sentence or two, what the central argument of Brooks's corresponding chapter is, then rerun that argument with contemporary examples to see what shape it grows into within human-AI collaboration.

## Brooks's Skeleton

A book survives fifty years because it isn't only about its own moment. Brooks's book can be broken into three structural joints.

First: software's difficulty comes from the thing itself, not from its tools. Tools get discarded generation after generation — assemblers in 1975, structured programming in 1985, object orientation in 1995, agile in 2005, containerization in 2015 — and at every turnover someone shouts "the silver bullet has arrived, software's difficulty is solved." In 1986's "No Silver Bullet," Brooks wrote the general rebuttal to this whole chorus: software's fundamental difficulties live in conceptual construction, specification, and the adjudication of correctness — these difficulties don't live in the tools, they live in the problem being solved. Tools can eliminate accidental complexity; they cannot eliminate essential complexity. As an aside, I think some complexity is actually manufactured before it gets "solved."

Second: the difficulty of managing software is mainly the difficulty of managing communication and judgment. As a project grows and headcount grows, the most expensive thing stops being coding, testing, or hardware — it becomes getting everyone aligned on the same concept. Brooks spends most of the book discussing organizational forms of communication: the surgical team, the separation of architect from implementer, the workbook, milestones and self-deception, an independent product-testing group. None of these discussions are about technology; they're about how information flows through an organization, where judgment gets made, and who bears responsibility.

Third: documentation isn't a record, it's the vehicle for decisions. Brooks holds that a project's critical documents are the project itself — the act of writing documentation forces hundreds of small decisions to become visible, and those small decisions are the project's skeleton. Without documentation, those decisions live only inside a few people's heads and can vanish at any moment; with documentation, you're casting bones for the project.

The three joints together add up to one sentence: the core of software engineering is the organization of judgment. Technology changes; the discipline of organizing judgment does not.

What this book argues is that, in the age of agents, this sentence holds exactly as written. What changes is where judgment gets made (some of it is now made by something other than a human), how it gets recorded (some of the record is now a prompt), and how it gets communicated (some of the communication is now tokens). The fact that judgment needs to be organized has not changed. Teams that ignore this will re-enact the oldest failure modes with the most advanced agent systems.

## Three Generations of Readers

Brooks's book has had three generations of readers.

The first generation managed people. 1975 to 1995, Brooks's direct audience. The problems they dealt with were how to organize teams of dozens, how to estimate schedules, how to avoid the trap of adding people. Brooks's proposed solutions — the surgical team, chief-architect ownership, an independent test group, "plan to throw one away" — are almost entirely aimed at this layer.

The second generation managed code. 1995 to 2025, the agile era. Team sizes shrank, but software complexity exploded. What this generation took from Brooks's book was the structural lessons — conceptual integrity, modularity, iterative development, documentation as equivalent to design. The 1995 twentieth-anniversary edition added "No Silver Bullet" and the self-assessment, filling out this layer of the argument.

The third generation manages agents. Post-2024. This generation faces a new problem: alongside themselves in the project there is now one or several agents capable of acting autonomously. You're not managing people, and you're not entirely writing code either — you're orchestrating a group of non-human executors while holding the whole thing together. The thing being managed is, one could say, an entirely new species, but the management principles are startlingly familiar, because what Brooks was ever discussing was never the peculiarity of the species "human" — it's the general law of "multiple agents collaborating to complete a large conceptual construction."

This book is written for the third generation. It assumes you're familiar with agent systems (even if that just means using Claude Code, Cursor, or Codex once every few days); it does not assume you've read Brooks. In every chapter I'll lay out the core of Brooks's argument in the first few paragraphs, then move into a rewrite set in the agent context.

## Terms and Assumptions

A handful of terms recur throughout the book and need explaining up front.

Agent: a language-model system that can autonomously choose tools, execute actions, observe results, and then decide the next action. This is distinct from LLM chat (where a human manually decides the next step at every turn) and from traditional scripts (where the decision tree is hard-coded in advance). The typical contemporary form is a model plus a set of tools (read files, write files, execute commands, search the web), plus a loop: read context, choose an action, execute, read the result, loop — until it judges the task done or the user interrupts.

Harness: the scaffolding layer that hosts the agent — essentially a state machine (expanded in the next section). It decides what tools the agent can use, what context it sees, how many rounds it runs, when it stops, and how results get evaluated. The same model placed in different harnesses behaves wildly differently. Most of the judgments this book makes about agent systems are judgments about the harness, not the model.

Subagent: a child agent spawned by an agent to execute a relatively independent subtask. The spawning party typically retains overall control; the child reports results back.

Human-in-the-loop: a mode where every step, or every few steps, of the agent is reviewed by a human, who can intervene or modify. Contrasted with a one-shot, load-and-run system with zero intervention from launch to completion.

Context window: the physical constraint on how much text a model can see at once. Mainstream contemporary models run between 200K and 1M tokens. That number sounds large, but for complex projects it's a hard floor.

Token: the basic unit a model processes text in. A Chinese character is roughly 1–2 tokens; an English word is roughly 1 token. The cost, speed, and context capacity of every agent system is measured in tokens.

Criterion / milestone: the standard by which "is the task done" gets judged. Brooks called this a milestone; in the agent era it has a close relative called a scoring function or reward function. The quality of the criterion directly determines whether the system can be trusted.

## The Harness Is a State Machine

The previous section described the harness as "the scaffolding that hosts the agent" — a convenient phrase, and a misleading one. Say "scaffolding" and the picture in your head is: the LLM is the clever brain, and the harness just fits it with a useful set of hands and feet — a hand for reading files, a hand for executing commands, a hand for searching the web. Hands and feet matter, but they're not the star. The brain is the star.

That analogy points the wrong way. The deeper reason it's wrong: the LLM is a function being called. The thing that actually drives the agent forward is the loop that is the harness layer, not the LLM it calls.

To put it precisely: the harness is a state machine. It's responsible for issuing LLM API calls, providing tools, and managing context.

At this point we need to explain state machines. A state machine is one of the oldest concepts in computer science: a system that at any moment sits in some well-defined "state," and based on the current state and the input it receives, transitions to the next state and produces an action, then continues. A traffic light is a state machine: red, green, yellow, switching on timer input. An ATM is a state machine: cycling through states like idle, verifying PIN, entering amount, dispensing cash, ejecting card. Washing machines, elevators, TV remotes all have state machines underneath them. A large part of computer science's work is reducing complex problems to designing the right state machine.

The harness's states are roughly these: waiting for user input; holding a task and deciding what to do next; calling some tool and waiting for it to return; calling the LLM and waiting for its reply; task complete, returning the result. The inputs that trigger transitions are what the LLM says, values returned by tools, new interjections from the user, timeouts or errors. The actions it takes are: call some function, splice the result into the context, issue the next LLM request, hand the result to the user.

In this state machine, the LLM is the function called to give advice on "what should happen next." It's a resource, consumed once per turn of the state machine. What actually makes an agent an agent is that loop, the turning of the state machine on every cycle. Without that loop, the LLM is just a single function call; with that loop, you have an agent.

This isn't a purely technical detail — it yields two corollaries this book will use repeatedly.

First, the quality of an agent's behavior is a product of harness design, not just a product of LLM capability. Chapter 3 will unfold three tenfold gaps (model tier, harness quality, architect ability) that multiply together. The tenfold gap at the harness layer exists precisely because the harness is an active state machine. The design of each of its transitions determines what the agent can do, how far it can go, how it fails.

Second, many of the failure modes in agent systems don't live at the LLM layer — they live at the state-machine layer. The LLM says the right thing, but the harness's state machine doesn't route that sentence correctly; the LLM raises a legitimate doubt, but the harness has no "accept the doubt" state; the LLM wants to pause and ask the user, but the harness has no "pause and wait for user" state. Swapping in a stronger LLM doesn't fix these problems, because they don't live at the LLM layer.

For the rest of the book I'll mostly use the more common word "agent," and I'll frequently draw analogies between agents and people (Chapter 5 on "the etiquette of managing intelligence," Chapter 14 on "the subordinate manager who won't proactively escalate bad news" — both are this kind of analogy). Analogies help readers grasp the etiquette of collaboration. Please remember: every time I say "agent," there's a state machine running underneath it, and the LLM is a function it calls. Analogy can aid understanding; it cannot substitute for understanding the thing itself.

## LLMs Have No Memory, Only Context

The previous section, discussing the state machine, said that every interaction between the harness and the LLM is a separate API call. Let's push that sentence all the way: every single instruction you type in one conversation is, physically, an independent API call. Two successive calls within the same conversation can have entirely different content stuffed into them.

From the LLM's side, every time it's called, all it sees is the text stuffed into that particular call — its context. It has no memory of your history, no recollection of earlier turns in the conversation, no impression of the project, and no persistent state across calls whatsoever. It got the previous sentence right and this sentence wrong — from the model's own vantage point, those are two entirely independent events. It has no sense of "we just discussed X."

So where does that everyday feeling — "it remembers what we said earlier" — that we get from using ChatGPT or Claude come from?

It comes from the harness. Before every call, the harness packages up the prior conversation history (possibly all of it, possibly a summary, possibly a filtered subset) and stuffs it into the context, handing it to the LLM together. What the LLM sees is this package, and it generates its reply based on it. The user's sense that "it has memory" is actually "the harness brought it a complete briefing of past events every single time."

The direct corollary of this distinction: for a given model, the quality of the context it sees in a given call entirely determines the quality of its output.

Feed the same large model clean, relevant, well-organized context, and it gives you clean, relevant, on-point output; feed it context stuffed with noise, contradictory information, and irrelevant history, and it gives you a mess. The difference lies entirely in the text you handed it to look at.

This pins down the core problem of agent systems with precision: constructing context is the whole of agent engineering. Tools are a means of constructing context (a tool's return value gets spliced into the next round's context); the harness's state machine is the scheduler that constructs context (deciding what does and doesn't get included in the next call); the prompt is the opening remark of the context; documentation is the raw material of the context. All technical work on agents ultimately reduces to a single question: for this particular call, what should go into the context?

And that question happens to be the core of this book: what counts as high-quality context? And how do you apply the fifty years of accumulated experience from traditional software engineering to stuff high-quality context into a model's limited context window?

Every single thing Brooks discusses — conceptual integrity, the surgical team, the documentary hypothesis, milestone design, no silver bullet — every one of these old principles, when translated into operational terms for 2026, means "how should the context be organized." Conceptual integrity is "the concepts in the context cannot come from multiple minds unfamiliar with each other." The surgical team is "support roles help you construct context; the lead surgeon holds the purpose." The documentary hypothesis is "documentation is the source code of the context; code is an artifact compiled from the context." Milestone design is "the stopping condition must be explicitly expressed in the context." No silver bullet is "no matter how strong the model gets, it can't dissolve the constraint of 'something that isn't in the context.'"

## The Halting Problem

The harness has a "task complete" state. So when does it enter that state?

In traditional state machines, the answer comes from an external signal. The ATM sees you press "end" and enters its end state; the traffic light switches on a clock; the washing machine stops when its timer runs out. Stopping isn't a problem for these state machines, because the decision authority is external.

The harness wants the LLM to decide for itself when to stop. "Is the task done?" gets handed to the LLM as a call to answer. If the LLM says it's done, the harness stops; if it says it isn't, the harness runs another round.

This arrangement looks natural, but it actually runs straight into one of the oldest walls in computer science: the halting problem.

Let's first cover the original halting problem, because the agent-era version needs to hang off it to have any force. It originates in Turing's 1936 discussion of "which mathematical problems can in principle be computed by a machine," which later got formalized into its standard shape: given any program P and any input I, can you write another program H(P, I) that reliably tells you "will P, run on I, halt or not?" If H existed, we'd have a universal tool for deciding whether any program terminates. Sounds convenient and useful.

Turing proved H cannot exist — and cannot exist in principle, not "hasn't been built yet but will be someday." His proof is an elegant reductio. Suppose H exists; then we can build a program T specifically designed to contradict H. T takes a program P as input and asks H, "will P, run on P, halt?" If H answers "yes, it halts," T deliberately enters an infinite loop and doesn't halt; if H answers "no, it doesn't halt," T immediately returns and deliberately halts. Now ask: does T, run on T, halt? Both answers are self-contradictory. If H says it halts, then by T's definition it doesn't; if H says it doesn't halt, then by T's definition it does. The contradiction means the assumption was wrong — H cannot exist.

What this theorem tells us at its core is: no program can independently and reliably determine whether any arbitrary program (including itself) will halt. This is a structural obstruction arising from self-reference, and it has nothing to do with how powerful the machine is or how clever the algorithm is. Give it ten times the compute, a better model, more thinking time — none of it helps, because the contradiction is logical, not a matter of resources.

Now bring this theorem to agents. The LLM is software — a function that maps context to output tokens; the harness is software — a state machine that loops through calling tools and the LLM; the two combined into an agent system is a piece of software. The word "program" in Turing's theorem frames this directly.

There's one more step needed. Turing was talking about "will it halt"; we care about "should it halt" — the two seem separated by a layer. But in agent systems, this layer gets erased by the implementation: the harness wires the answer to "is the task done" directly into the loop's termination condition — the judgment of "should stop" itself determines whether the program stops or not. Judging "when should this harness stop" and judging "when will this program halt" thereby become the same question. Calling this a mere analogy undersells the relationship — the agent halting problem is an instance of the Turing halting problem. Turing tells us: no general algorithm can reliably answer it. Swapping in a stronger LLM doesn't help, because a stronger LLM is also software, also within range of Turing's theorem.

There's a concession to be made here. Turing's theorem talks about arbitrary programs; if the task's own completion condition has already been formalized to the point where a machine can verify it (pass these tests and it's done, solve this equation and it's done), then halting for that specific instance is decidable. The criterion has been hard-coded; the harness just has to check whether the criterion is satisfied, and it doesn't matter whether the LLM independently decides anything. The reason benchmarks like SWE-bench in this industry can run at all is that they fall into this decidable corner.

But once a task's completion condition can't be fully formalized — a feature that satisfies a user, a report the reviewers find acceptable, a judgment call of "should I do a bit more or call it done" — the LLM has to independently decide whether to stop. At that point it's facing exactly a concrete instance of the Turing halting problem, translated into an LLM context. On this basis, here is my bold prediction:

On tasks whose completion condition cannot be fully formalized, no LLM-invoking program can independently decide, on its own, when it should stop.

This prediction is the corollary of bringing Turing's theorem into the agent context. Given that both the LLM and the harness are software, and given that halting for a task with incompletely formalized completion falls in the Turing-undecidable region, autonomous halting under an LLM's judgment is undecidable. You might say, "but I've watched some agents stop on their own, and pretty accurately too." Just as the halting of some specific programs can be decided, a specific agent facing a specific task can also happen to get it right. But this doesn't constitute evidence that "agents can generally halt autonomously," any more than "some programs can be decided" refutes "the halting problem is undecidable." The wall Turing built governs generality.

Giving a rigorous proof of this prediction is probably beyond me for now. Turing's version of the reductio depends on a clean self-referential paradox; the difficulty in the agent version lies in the premise — "the criterion is incompletely formalized" itself needs to be formally characterized before it can enter a proof, and that's precisely the part that resists formalization. And stronger models will produce more samples that "look like" they can judge autonomously, which will make the proof look increasingly unreasonable. But for the purposes of this book, this prediction is good enough. It carries two immediate practical corollaries.

First, any system claiming that "the agent can autonomously complete the task" is betting on the LLM being able to reliably judge the stopping condition. This bet has decent odds on tasks with clear criteria and formalized completion conditions (pass the tests, solve the equation), because halting is genuinely decidable on these instances. It has extremely poor odds on tasks whose criterion is contextual (do something that satisfies a user, write a report that passes review), because at that point judging "it's time to stop" has to fall back on situational information that can't be formalized — landing exactly in the undecidable region of the halting problem. Chapter 16, "No Silver Bullet," and this prediction are two ways of saying the same thing: essential difficulty cannot be digested by the LLM, because it lies outside the LLM's field of view — and not the kind of "outside" that a slightly wider view could digest, but outside in principle.

Second, building external circuit-breakers into agent systems is a step that cannot be skipped. Since the LLM cannot know on its own when it should stop, it has to be forced from the outside by the harness's state machine: a maximum number of rounds, a maximum token budget, stop after the same error repeats N times, stop when over budget. These constraints need to be written into the state machine's transition conditions — they can't rely on the LLM's self-awareness. The industry calls this a resource ceiling or a budget; Chapters 5 and 14 will each expand on it. The deep reason behind them is this prediction.

The halting problem was, fifty years ago, a specialized term in theoretical computer science. In 2026, it's a pothole every agent user steps in every day.

## Reading Order

The book proceeds in the order of Brooks's original chapters.

Chapter 1, The Tar Pit — why software engineering is uniquely difficult. Chapter 2, The Mythical Man-Month — why adding resources doesn't linearly shorten time. Chapters 3 through 7 are five facets of communication and organization: the surgical team, conceptual integrity, the second-system effect, passing the word, the Tower of Babel. Chapters 8 through 9, estimation and scope control. Chapter 10, The Documentary Hypothesis — the methodological hinge of the whole book. Chapter 11, Plan to Throw One Away — planning for discard, maintenance cost, the Lehman-Belady law of entropy growth. Chapter 12, Sharp Tools. Chapter 13, The Whole and the Parts — system integration and debugging. Chapter 14, Hatching a Catastrophe — schedule control and self-deception. Chapter 15, The Other Face — documentation. Chapter 16, No Silver Bullet — the theoretical heart of the book. Chapter 17, "No Silver Bullet" Refired — Brooks's re-examination a decade later. Chapter 18, The Distribution of the Death List — bringing the book to a close.

The recommended order is straight through from Chapter 1. If you only want to read the three sharpest chapters, those are 2, 10, and 16 — on resource allocation, the standing of documentation, and the boundary of the silver bullet, respectively. Together these three chapters are the book's three structural joints.

## Summary

Looking back after finishing the whole book, the 1975 original hasn't aged out — it was just waiting for its third generation of readers.

The following eighteen chapters are the unfolding of that sentence.
