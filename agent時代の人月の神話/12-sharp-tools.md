# Chapter 12 · Sharp Tools

This chapter is about exactly what Brooks's plain original title says: sharp tools. What he covers is equally plain: the editor you write code in, the machine you run code on, the compiler, the debugger, the library manager — everything that speeds up a programmer's hands.

Readers in 1975 would have found this chapter very concrete. Much of what Brooks discusses is about machine-time allocation of the era: who gets which machine, when, how machine-time budgets get split. These problems have long since disappeared. Machine time is unimaginably cheap now (relative to back then); everyone has more compute on hand than the entire IBM data center of 1975. So most of the concrete mechanisms Brooks discusses in this chapter are dated.

But this chapter's methodology isn't dated. Brooks says a tool strategy is something the project manager must formulate, and the choice of tools directly determines the scale of output. This judgment holds literally true in 2026: which harness you choose, what tools you equip the agent with, what reference code you put in the context, directly determine an output-quality gap of several orders of magnitude.

What I want to do in this chapter is: go through the concrete mechanisms Brooks discusses, and see which have died and which live on in new form; then unpack in full the one proposition in this chapter that's aged the best of all (the text editor is the tool that saves the most labor). This proposition maps most directly onto engineering practice of anything in this book, in 2026.

---

## Harness Engineering Is the Contemporary Tool Strategy

Brooks says the project manager should formulate a strategy for allocating resources to general-purpose tool development, while staying aware of the need for specialized tools.

This was, in 1975, an organizational question about internal tool development: should the company invest resources in general-purpose tools, should it build specialized tools for a specific project, how should the development of these two kinds be allocated.

The 2026 counterpart is harness engineering. All serious contemporary agent use involves a harness layer: what tools to equip the agent with, how to load context, how to handle errors, how to record judgments, when to stop, when to ask for help. Every design decision at this harness layer directly affects the agent's actual capability.

An agent system's capability depends much more on the harness than on the model. The same model placed in two different harnesses can produce actual output that differs several-fold. Any team that puts all its attention on "which model to use" while ignoring the harness layer is trading its most expensive resource for its worst output.

Brooks discusses the concrete content of harness engineering using a different vocabulary: tool collections, target machines, machine-time allocation, logical simulation facilities, program libraries. Their contemporary counterparts are roughly:

The tool set an agent can call (read/write files, execute commands, access APIs, search the web), corresponding to Brooks's "general-purpose tool collection."

Model-tier selection (strong models for key decisions, weak models for bulk simple tasks), corresponding to "machine-time allocation."

A reference codebase and documentation index (material the agent can query at any time), corresponding to "program library."

Sandboxes and test environments (a place where the agent can safely try things and fail), corresponding to "debugging machine."

Budget and stop-losses (token cap per task, time cap, retry cap on errors), corresponding to "resource planning."

Every one of these five is worth investing effort in designing. And Brooks says this act of "investing effort in designing" is the project manager's strategic work — not something you can outsource to some engineer, but a top-level decision that must be thought through clearly at the start of the project.

This holds true just as it did in 1975, and matters even more than in 1975. Because the output difference caused by tool choice in 2026 is far bigger than the difference it caused in 1975. Back then, lacking a good editor might slow a programmer down by a factor of two; now, lacking a good harness might mean an agent can't do things it would otherwise be capable of.

---

## What Died

This chapter discusses a large number of concrete tools from the 1970s, many of which have vanished today. Let me quickly run through the death list, as a slice of tool evolutionary history.

Dedicated target machines. In the 1970s a lot of software was written for a specific model of machine (IBM 360, DEC PDP-10, CDC 6600), with a dedicated target machine reserved for development. This species is nearly extinct today — software, once written, can run on any suitable general-purpose hardware. This species died from the generalization of hardware and the spread of abstraction layers.

Machine-time block allocation. When machine time was a scarce resource, projects had to reserve a certain number of hours of machine time in advance. This practice vanished after the 1990s. But it's worth noting one residue: exclusive GPU time. Some AI training jobs today need exclusive access to a GPU for hours, with a person standing by the whole time, unable to intervene. The era of scarce machine time has passed, but the arrangement of human time yielding to the machine is still around — nobody just bothers to book it as a cost anymore.

Logical simulation facilities. In the 1970s, because real machines were in short supply, people built simulators on general-purpose hardware to emulate the target machine. This species is alive today in another form (containers, virtual machines, cloud-isolated environments), but conceptually replaced.

The three-tier division of the master program library (private development library / integration test library / release version). This one survives intact in modern branching models. Git's feature branches, staging, production branches are its direct descendants. The name changed; the structure hasn't moved an inch.

PL/I. Brooks, in the 1970s, thought this was the most promising programming language. In 1995 he overturns his own judgment in brackets — "no longer correct" — as PL/I had been thoroughly beaten by the C, C++, Java generation of languages. This proposition itself died, but it lives on well as a "sample of a failed authoritative prediction." Every generation has its authoritative language predictions, and every generation's predictions turn out partly wrong. Whatever we predict about "how programming languages will look in five years" in 2026 will also, without doubt, turn out partly wrong fifty years from now.

Almost every dead proposition in this chapter is about the vehicle (which machine, which language, which shape of program library); nearly every proposition about the underlying principle (why you need a tool strategy, how tools affect productivity) is still alive. This pattern recurs throughout the book, and Chapter 18 unpacks it further.

---

## The Text Editor Is Still the Tool That Saves the Most Labor

Brooks says that in a programming project, the tool that saves the most labor is probably the text-editing system. This carried real weight in 1975. Some people were still using punch cards, still using line editors, and thought text editors (like vi and emacs) were a luxury. Brooks said no — it's the single most labor-saving tool of all.

Here's the reasoning. A programmer spends most of their time not writing "new code," but changing code: changing what they just wrote, changing someone else's, changing their own from six months ago, changing the few lines a test failure points to. Changing code needs three things: being able to quickly find the spot to change, being able to change it precisely, being able to immediately see the result of the change. A text editor is the tool that combines all three of these. Using a good editor versus a bad one produces several times the productivity difference. The difference isn't in typing speed (that barely differs) — it's in how short the loop of find-change-verify is.

Fifty years on, this proposition has aged even better than Brooks imagined. It has lived on, in a form he couldn't possibly have foreseen, as the thing sitting on the contemporary throne of tools: the very substance of coding agents like Claude Code, Cursor, Aider is a closed-loop text-editing system.

Let me unpack this.

What a conversational coding agent does, at its core, is: read text (source code, logs, documentation) → change text (generate new code, patch existing code) → run text (execute the code, see the result) → read text again (see the output and errors) → loop. This is the complete closed loop of text editing — it's just that every step has been automated.

In a traditional text editor, the four actions of reading, changing, running, and seeing are all done by a person. Human fingers move, human eyes scan, human judgment decides. In a contemporary coding agent, most of these four actions are done by the agent. You're still in that loop, but your role has shifted from "doing every step" to "making the call at the key nodes."

Brooks says the text editor is the tool that saves the most labor. This is still true in 2026 — it's just that "the labor saved" has grown by several orders of magnitude, because the editor now moves itself.

The seeds of this evolutionary direction were already planted in the 1970s. Even then, emacs was already more than just an editor — it was a programmable, automation-capable, extensible work environment. From emacs to Cursor is the same evolutionary line spanning several decades: letting the editor take on more and more of what used to require human action. Cursor is just the current node on that line as of 2026, not its endpoint.

One thing worth stating separately: this evolutionary direction doesn't change the object being edited. Where a human saves the most labor is in editing documents and prompts; editing code has been outsourced to the layer that moves itself. In other words, the division of "which text a human has to spend effort editing, which an agent edits on the human's behalf" is shifting, but the act of "editing text," as the labor-saving activity, hasn't itself changed.

While writing this book, what I spent the most effort editing was each chapter's structure, argument, and language — all documentation. Code-level word-level edits were handled by the agent (things like changing "formats" to "formatting" in some passage, or removing a redundant "not... but..." construction, bolding in markdown syntax, the em-dashes that showed up in nearly every paragraph, and the capitalization and half-width/full-width space issues that humans find so annoying). The division of labor between human and agent falls exactly on the line of "does this particular change require judgment." What requires judgment (which content has value, how the structure should be organized, whether an argument holds, how the wording should be cut or changed) — the human does. What doesn't require judgment (typing, formatting, syntax) — the agent does.

This is the most complete fulfillment of Brooks's proposition in 2026: the text editor is still the tool that saves the most labor — it has just now crossed over the dividing line between human and agent.

---

## Batch Processing Is Back

Brooks discusses a debate of his time: would interactive programming replace batch programming? In the 1970s, interactive programming (time-sharing systems) was just becoming widespread, and many thought it was the future. Brooks says: some applications will never be replaced by interactive processing. In 1995 he adds in brackets: still holds.

Brooks's reasoning is technical but its direction is clear: some workloads are of the nature "run for a long time, then look at the result once it's done," and interactivity offers no advantage there — compiling an entire operating system overnight, running a full test suite, physical simulation. These jobs don't need a human present, and a human present wouldn't help even so. Batch is the correct form.

This judgment hasn't changed in fifty years, and 2026 gives it one more vote of confidence. And the scene where this renewed vote applies is even more worth spelling out than Brooks imagined: fully-autonomous agent systems are the contemporary revival of batch processing.

Think about what the workflow of AI-scientist, autonomous-research-agent, AutoML-style systems actually looks like: submit a job, the system queues it, the system runs for tens of minutes or hours, it finishes and produces a result, you go read the log. This is exactly the same posture as 1960s machine-room batch processing — only the punch cards have been swapped for prompts, and the paper printout has been swapped for a JSON log. The posture hasn't changed, the mindset hasn't changed, even the experience of "there's nothing to do after submitting the job except wait" hasn't changed.

Some people's first reaction to this kind of system is "this looks very advanced." Brooks would say: it looks advanced because there's AI inside it, but the workflow paradigm is the same as it was fifty years ago. This isn't a bad thing — batch processing has its proper domain, and that domain is mainly work that "doesn't need a human to judge along the way." For that kind of work, batch is the right fit.

But you need to be clear about what you're actually using. A fully-autonomous research system is batch; human-in-the-loop is interactive. The domain split between the two was already drawn by Brooks fifty years ago: batch suits workloads that genuinely need no human judgment; human-in-the-loop suits workloads that need judgment along the way. Conflating these two domains is currently one of the biggest categories of engineering mistake in the agent ecosystem.

One concrete piece of advice: before choosing an agent architecture, ask yourself whether this piece of work has moments that need judgment along the way. If it does (needing to adjust direction based on intermediate results, needing to discover halfway through that you should switch approaches, needing user feedback), choose interactive, and this choice is non-negotiable. If it genuinely doesn't (the task is fully defined, the criterion can be automated, failure modes are clear), choose batch, and the attention saved is a genuine gain.

Getting this choice wrong is exactly the "tool strategy" going wrong, as Brooks put it at the start of this chapter. Using the wrong tool for the job costs you efficiency by orders of magnitude.

---

## Interactive's Twofold Productivity Advantage

Brooks cites the limited data of his time to say interactive programming's productivity is at least twice that of batch. His caveat, "limited data," is interesting — he knew the number was imprecise, but he was confident in the direction.

This number's direction has been dramatically widened in the agent era. Why?

Batch processing's core problem is a long feedback cycle. You submit a job, wait minutes to hours, get the result, adjust based on it, resubmit. Between every round of iteration is a long stretch of "doing nothing" waiting. You can't work during the wait (because the next step depends on the current result), but your attention is still tied up by this task (thinking about something else leaves you distracted). This stretch of time is pure waste.

Interactive's core advantage is a short feedback cycle. You speak, the agent reacts immediately, you adjust immediately based on the reaction, the agent reacts again immediately. There's almost no waiting between rounds of iteration. Your attention handles only one thing at a time, so efficiency doubles.

This principle was an order-of-magnitude difference in 1975 (batch's hours vs. interactive's minutes). The order-of-magnitude difference in 2026 is even bigger, because interactive's grain can shrink down to seconds (each round of conversation is seconds of feedback), while batch's grain has actually lengthened (one automated run can take hours). The feedback-cycle gap has widened from a few dozen-fold difference to a few thousand-fold difference, and the productivity gap has widened right along with it.

A thought experiment: two teams build the same feature, one using a conversational agent (something like Claude Code) interactively, the other using a fully-autonomous agent system (something like Claude Code's /goal command) in batch. The former might pass on the first try in six hours; the latter might not come out right for days. The root cause of this difference isn't model quality — it's the physical difference between the interactive feedback loop and the batch feedback loop.

Brooks's fifty-year-old "at least twice" was a conservative statement. In 2026 we can confidently say: on work requiring judgment, interactive's productivity isn't twice that of batch — it's more than tenfold. And "work requiring judgment" covers the vast majority of real-world software development scenarios.

The policy implication of this proposition: if you're choosing an agent system, unless you have a very clear reason to use batch (say, the task genuinely needs no judgment, compute budget is unlimited or the cost is negligible, and there's no time pressure), you should default to interactive. This default choice needs no argument in 2026 — fifty years of data have already proven it.

---

## Coda

This chapter's lessons can be summed up in a few points:

Tool strategy is a top-level decision the project manager must make — it can't be pushed off onto someone else. Its contemporary counterpart is harness engineering.

Most concrete tools die off generation by generation; only the judgments about the underlying principle of tools (a good tool saves an order of magnitude of labor, you need a strategy for both general-purpose and specialized tools, you must architect around the length of the feedback cycle) endure.

The text editor has been the labor-saving tool for fifty years, and in 2026 the throne is still its. It's just that it now crosses over the dividing line between human and agent, its form having evolved from a static editor into a closed-loop editing system.

Batch processing isn't dead, it just moved house. Its contemporary host is the fully-autonomous agent system, and its proper domain is just as narrow as it was in 1975: work requiring judgment uses interactive; only work requiring no judgment uses batch.

Interactive's productivity advantage over batch has widened from twofold in 1975 to more than tenfold in 2026, and the physical difference in feedback loops means this gap will only keep growing.

There's one thing Brooks didn't state explicitly in this chapter, but it's worth stating on his behalf: the choice of tool is itself an act of judgment. Which harness you choose, what tools you equip the agent with, whether you choose interactive or batch — every one of these is a decision, and the composite of these decisions is your project's ceiling of capability. Tool strategy is called a "strategy" precisely because it involves a series of interrelated judgments, and these judgments strung together form a direction. Get the direction right, and tools give you twice the result for half the effort; get the direction wrong, and even the best tools can't save you.

The next chapter discusses the problems that arise once a whole system gets integrated — how do you actually piece a pile of components together into a working whole. Chapter 13: The Whole and the Parts.
