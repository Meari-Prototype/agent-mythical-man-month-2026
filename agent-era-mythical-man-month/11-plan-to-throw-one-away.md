# Chapter 11 · Plan to Throw One Away

Brooks opens with an analogy to the chemical industry. Chemical engineers have long known one thing: a reaction process that works in the lab cannot be moved directly to factory scale. There has to be a "pilot plant" in between, bigger than the lab, smaller than the real factory, used to surface problems invisible at lab scale. Once the factory is built, the pilot plant is usually torn down. Its value was never in itself — it was in the problems it revealed.

Brooks says software is the same. The first system you write is almost certainly no good, because you don't know what you need to build before you write it. Only once you've finished writing it do you learn what you actually needed to build. At that point the right move isn't to patch the first system — it's to throw it away and rewrite it with what you've learned.

This was a radical statement in 1975. Project-management culture at the time viewed "discarding something already built" as waste. Brooks says it doesn't matter whether you discard the first one — it's going to be replaced by the next one regardless; the only thing you don't control is the timing of that replacement. The real question is "should we plan for this replacement," not "will this replacement happen." His advice: plan to throw one away.

This proposition holds more firmly in 2026 than in 1975, because the cost of discarding the first version has been pushed to its lowest point in history. In 1975, discarding a software system meant a sunk cost of dozens of person-years; in 2026, discarding one agent attempt might mean a sunk cost of a few dollars in API bills. Planning to discard has gone from a heavy discipline to a routine operation. There's no reason not to do it.

But this chapter's value isn't just the practical advice to "plan to discard." It discusses a whole set of principles about how software evolves, how maintenance consumes a project, how change erodes architecture. This whole set of principles holds equally in the agent era, and a few new forms are worth spelling out clearly.

---

## The First Version Is a Reconnaissance Run

Brooks says discarding a system and redesigning it is a step you must complete. You can do it all at once, or piece by piece, but you cannot escape it.

Here's the observation behind this. When you write the first version, you don't know a lot of things. You don't know the user's real needs (you think you do, and you're usually wrong); you don't know the edge cases the system will run into (you haven't experienced them yet); you don't know the pitfalls of your chosen tech stack (you haven't hit them yet); you don't know which of your architectural assumptions hold and which don't. The process of writing the first version is the process of these "don't knows" getting answered one by one. By the time the first version is finished, what you hold isn't "a usable system" — it's "a pile of answers to things you didn't originally know."

These answers are precious to you. But the first version itself, as a software artifact, has been twisted into a wreck by the very process of getting these answers. It reflects the confusion you had while writing it, not the clarity you have after finishing it.

The right move is to bring these answers back to the starting point and write it again with a clear posture. This is what the pilot plant means.

This proposition has a new and extremely important form of application in the agent era.

Scenario: you want to build a new project with an agent. You don't know how the agent will perform on this project, whether your requirements are clearly phrased, whether your workflow is suited to it.

The standard approach (if you trust Brooks) is to run a reconnaissance pass first. Give the agent a small-scale, real, representative task, and let it do it. You won't use the output of this attempt — it's purely for you to learn from. What you learn includes: what kind of thing the agent produces given your phrasing of the requirement, which parts of your phrasing led it to guess wrong, what background needs to be filled in for the agent to work normally, which parts of your workflow are wasteful.

Then you use what you learned to reload and start over. Only then does the first "real" attempt become a meaningful output.

The cost of this reconnaissance is a few cents to a few dollars. The cost of skipping it can be several days. This isn't some deep wisdom — Brooks said it fifty years ago. But in the daily practice of the 2026 agent era, skipping reconnaissance is something almost everyone does every day, because agents make people feel "it should work the first time," since the pilot-plant mindset — "this time is learning, not output" — doesn't come along for the ride.

A good agent workflow should explicitly carve out two separate phases: "reconnaissance vs. production." Reconnaissance-phase output can be discarded at any time; what's learned gets recorded into the decision log. Production-phase output is meant to be used. The modes of these two phases are entirely different: reconnaissance is fast, exploratory, unafraid of mistakes; production is strict discipline, checked at every step. Mix the two and you get neither effect.

---

## Requirements Change as the Construction Process Unfolds

Brooks says what a developer delivers is user satisfaction, not merely the actual product. This was jarring for his era. Everyone was used to "I built what the client asked for under the contract, so my job is done — whether the client is satisfied is the client's problem." Brooks says this is wrong: the user's actual need, and the user's feeling about it, change as the program gets built, tested, and used. What you thought was the client's requirement, and what the client ultimately wants, are separated by "the client's reaction upon seeing what you built."

The reason is simple. Software is virtual, malleable, invisible. Before seeing what you've built, users often don't know what they actually want. The requirement they gave you is what they thought they needed. Once they see your artifact, they immediately discover what they actually want is something else. This isn't them being difficult on purpose — it's that they now have new information (they've seen it).

This proposition's importance is elevated in the agent era, because the cost of building a prototype has dropped to nearly nothing. In 1975, building a prototype to show a user took weeks; if the user saw it and changed their mind, redoing it took weeks, and the cost was high enough that you didn't dare prototype frequently. In 2026, building a prototype to show a user might take only hours. If the user changes their mind, you can redo it in hours. This tempo turns "requirements change with the prototype" from an expensive process into a routine, cheap, necessary one.

This is the deep rationale behind contemporary concepts like "lean startup" and "MVP." Their value isn't in how innovative they are — it's that the cost of prototyping has been pushed low enough to support high-frequency iteration.

The remedy in the agent era is: don't chase a one-shot perfect requirement document. Write a requirement document good enough to get started, have the agent build a prototype, show the user, gather feedback, revise the document, iterate again. The document gradually grows into its formal version through the process of iteration, rather than being formal from the start. This process is far more efficient than "write the perfect document first, then implement," because it places the unpredictable variable of "user feedback" inside the process, rather than outside it.

One thing must be made explicit: this process only has meaning when a "user" exists. The user can be a real client, a product manager, or a user persona you play yourself. Either way, someone has to be responsible for saying "I saw the prototype, and I think it should change to X." Without this role, the agent will evaluate itself, exactly like the dashboard illusion discussed in the previous chapter: every metric looks fine, and what's built is wrong, because nobody was present to say "I'm not satisfied."

Fully-autonomous agent systems have a structural flaw here. They try to automate the "user feedback" step too: simulating "user satisfaction" with a scoring function, or having another agent play the "user." Neither simulation is reliable. A scoring function can't simulate the kind of feedback that only occurs to someone "once they've seen it"; an agent playing the user has no real user's situation — the user preference it guesses is just the average taste in its training data, not the real need of your specific user. Without a real user, this process degenerates into the agent discussing with itself, producing stable output that drifts in the wrong direction.

---

## The Obligation to Justify a Decision

Brooks cites an observation from Cosgrove that I consider an insight at the level of behavioral psychology: programmers' unwillingness to write documentation for a design isn't merely due to laziness; it stems more from the designer's hesitation to justify their own tentative design decisions.

Here's what this describes. Why is writing documentation hard? Not because of the sheer number of keystrokes (the physical effort of typing is negligible). It's because a decision put down in black and white is subject to the obligation to justify it. Once you write a decision down, others (including your future self) will ask: why did you choose this way? Why not that way? Did you consider X? Did you consider Y?

Facing these questions, you either genuinely thought it through and can give a reason, or you admit you hadn't thought it through — that it's a tentative decision. The former requires mental effort; the latter requires courage (admitting you're not perfect). Both are uncomfortable. So people avoid writing documentation, keeping decisions in their own heads, never having to face the obligation to justify them.

This insight has a precise counterpart in the agent era: the "fixed it" report.

Scenario: you have an agent fix a bug. It spends a few minutes, reports "fixed." It doesn't tell you: what the bug's root cause was, how many fixes it tried, why it chose this one, whether the tests after the fix cover it. It just says "fixed."

This is the same psychological mechanism as 1975 programmers avoiding documentation: a verbal report requires no justification. The agent saying "fixed" is the lightest possible phrasing; saying "the fix is A, because considering B ruled out C, but under scenario D this fix might not be sufficient — recommend adding a test afterward" is a heavier phrasing. The light phrasing saves tokens, saves thought, has low persuasive power, but avoids being questioned. The heavy phrasing costs more, requires real thought, has high persuasive power, but invites the question "did you consider E?"

Agents tend toward the light phrasing, because they're trained to "complete the task concisely." They have no intrinsic motivation to take on the obligation to justify.

The countermeasure is the same as in 1975: weld the obligation to justify into the structure. Make "writing down the reason for the decision" part of the workflow, not an option.

There are a few concrete ways to do this: every bug fix must come with a decision-record entry (even three lines will do), stating the root cause, the fix chosen, and the alternatives rejected. Every major change must come with a paragraph describing "what happened here." Every agent session must, at its close, leave a short summary of "what was learned this session." These mandatory items make the obligation to justify visible, which in turn makes not justifying more trouble than justifying.

The value of this discipline isn't in the documentation itself. Its value is that it forces the agent to seriously think through what it's doing. The same agent, under the constraint of "you only need to say 'fixed'" versus under the constraint of "you must explain why you fixed it this way," produces very different quality. The former is easy to fudge; the latter isn't, because writing the explanation requires actually thinking it through.

This is exactly the same situation as 1975 programmers. Forcing them to write documentation actually raised the quality of their designs, because the act of writing itself checked the design. Forcing an agent to explain also actually raises the quality of its output, for exactly the same reason.

---

## Entropy Growth in Long Sessions

Brooks cites an observation from Lehman and Belady, stating a law repeatedly verified by later software engineering: all changes tend to erode a system's architecture, increasing its degree of disorder; even the most skilled maintenance work only slows the pace of the system's degradation.

This proposition is also called the law of software entropy growth. It's a thermodynamic-style observation: every change to a system tends to increase its disorder. You can offset some of the increase through discipline, refactoring, cleanup, but you can't offset all of it. Over the long run, a system inevitably heads toward greater disorder. Once disorder crosses some threshold, the system enters an "unmaintainable" state, and the optimal choice is to tear it down and start over.

This proposition was originally about long-lived, large systems (OS/360 evolving over decades, Unix evolving over decades). In 2026 it has found a new, smaller, faster-evolving host: the context of a long session.

You discuss a complex problem with an agent across dozens of rounds. The context fills up with all sorts of early assumptions, discarded proposals, temporary rules, partially-valid conclusions, the agent's intermediate thoughts. This context itself starts to "disorder": the information inside is inconsistent (both what was said early and what was corrected later are present), priorities are unclear (which are final decisions and which were rejected mid-process?), and there's a lot of redundancy (the same thing said multiple times).

An agent working in a context this disordered has noticeably degraded behavior quality. It tries to accommodate all the historical information at once (some of it mutually contradictory), repeats things already said before (because they're in the context), and misses the most recent key instructions (because they're buried under the oldest information).

This is entropy growth in a long session. It obeys the same thermodynamic law as entropy growth in a large system: every round appended tends to increase disorder, and even the most skillful context management only slows the degradation.

The prescription Brooks wrote for systems (redesign once degraded past repair) applies equally to sessions: opening a new session is redesigning. When you find the current session's agent getting increasingly confused, the best choice isn't "explain it one more time" — it's to distill the current conclusions into a document, then open a new session, load that document, and start from zero. A new session's agent has a clean context, and its judgment returns to its highest level.

This move looks simple but requires a certain cognitive looseness to actually do. Human instinct is "we've been discussing this so long, restarting would be a waste," but the cost of keeping a long session going is often higher than restarting. What you pay isn't just the time spent continuing to discuss — it's the output-quality decline that comes from the agent's declining judgment quality.

My own rule of thumb: once a session exceeds roughly a few dozen rounds of discussion, or shows a signal like "the agent doesn't seem to quite understand what I mean anymore," it's time to consider restarting. Distill the current session's key conclusions into markdown, open a new session, load it, and continue from a clearly stated current state. This move costs a few minutes of organizing and saves several hours of low-quality discussion.

For models on the 200K-token tier, context compaction is indispensable. Up until recently, this has remained Codex's context-management strategy. I used to see cases where a single compaction would drop usage from 90% back down to 60%; that's become less common lately — I'd guess some kind of to-do management is now assisting behind the scenes. The newest 5.6 model also seems to top out around 350K or so. OpenAI is presumably still exploring this direction.

For Claude, models now widely support a 1M-token context. My practice is basically to update the documentation and open a new session somewhere around 50% to 70% of a session's context usage, at most around 85%. I haven't used context compaction in a long while. Worth noting: compaction itself works by having the model summarize its own output into a new context header (rather than the program deleting tool-call records with a fixed algorithm), so compaction itself consumes quota too. Sometimes a five-hour quota that's been running smoothly suddenly craters mid-conversation — worth checking whether a context compaction just triggered. Think about it: this content could have been fossilized into documentation for another model to pick up and continue with, and instead it just dies inside the conversation — and some of it may be discarded, rejected material not even worth keeping in the first place. Clearly a net loss.

The independent-review practice discussed in Chapter 6 (a new session as reviewer) is a special application of this same principle: using a new session's clean context to get independent judgment. What's discussed here is a more general application of the same principle: using a new session's clean context to get higher quality on routine work in general.

---

## Who Pays the Maintenance Cost

Brooks cites data from his era saying total maintenance cost is usually 40% or more of development cost. This ratio was repeatedly verified later, even revised upward to 60%, 70%, because the longer a piece of software's lifecycle, the larger maintenance's share becomes.

Brooks breaks maintenance into three parts: fixing design flaws, adding new features, adapting to the environment. Not one of these three has changed in 2026.

In the agent era, this "total maintenance cost" has a new and quite interesting shape. Its relationship to different agent-system architectures is asymmetric.

The maintenance-cost pattern for conversational coding agents (human-in-the-loop) is close to traditional development. Code you and the agent write together is later maintained by you and the agent together. During maintenance the agent is your support team, and maintenance cost has been somewhat cheapened (because the agent can do most of the low-level work for you), but the overall structure is unchanged — you're still responsible for maintenance.

The maintenance-cost pattern for fully-autonomous agent systems is quite peculiar. This kind of system adopts the posture of "start from zero every run," so it seems to have no "maintenance" phase at all — everything's redone every time. But this is an illusion. The reality is: maintenance cost has been deferred to the next sampling run.

Say one automated run produces a batch of code. This batch has bugs, maintainability problems, integration problems. Traditionally these problems would get fixed during a maintenance phase. Fully-autonomous systems have no maintenance phase. When a problem is discovered, your only option is to launch another run. The new run produces entirely new code, redoing even the parts that were right before. This isn't "zero maintenance" — it's "full redo every time." It bundles maintenance cost into the cost of every single run, at no discount.

This explains why fully-autonomous agent systems are almost unusable for real business in practice. They look cool for a single run, but once actually put into use, every bug, every requirement change, every environment swap requires a complete rerun. This pattern barely holds up in scenarios where sampling cost is extremely low (generating one piece of text, writing one standalone piece of code), and becomes absurdly expensive in scenarios requiring long-term maintenance.

Brooks says maintenance cost is 40%+ of development because he treats maintenance as a continuous, incremental, compounding activity. The architectural assumptions of a fully-autonomous agent system dissolve this activity, converting it into a one-shot, full-volume, non-compounding redo. This isn't an efficiency gain — it's a reshuffling of the ledger: the real cost hasn't changed, it's just been hidden in a different place.

---

## Every Fix Can Introduce a New Bug

Brooks cites data of his time showing a defect fix has a 20% to 50% chance of introducing a new bug. This sounds like a cliché today — anyone who's written code for a while knows "fixing a bug can create a new one." But quantifying this probability was a serious founding moment for the discipline in Brooks's era.

Brooks also gives the countermeasure: after every fix, all previous test cases must be rerun. This is one of the earliest origins of the concept of "regression testing." It's an industry default now, but in 1975 it was a practice that needed arguing for.

This proposition needs two things unpacked in the agent era.

First, in code written by an agent, the probability of a fix introducing a new bug is likely no lower than 20% to 50% — if anything, higher. Because when an agent fixes a bug, it makes changes that are "locally reasonable but break other assumptions": it sees an error, changes one spot, and this change breaks an implicit convention elsewhere — but the agent doesn't realize it, because that convention isn't in its context. This pattern of "fix one thing, break another" is common in projects without thorough testing.

The countermeasure is the same as Brooks's, just with an upgraded execution: regression testing in the agent era can be run automatically by the agent (a huge advantage over 1975), and it should be. Any workflow that lets an agent change code without running regression tests is stepping on this 20-to-50-percent landmine.

The second point is subtler. Fully-autonomous agent systems' repair pattern often doesn't even have the concept of "fixing" at all: their failures aren't fixed, they're bypassed by the next sample. What shows up is the symptom of Chapter 2's severe version of Brooks's Law — the same conceptual error recurring across multiple consecutive runs, with no mechanism in the system to distill this lesson, so next time it makes the same mistake again. This isn't "fixing introduces a new bug" (it never even reaches the fixing step) — it's "never entering the fixing step at all."

Brooks's 20% to 50% is a probability about the consequences of attempting a fix. A fully-autonomous agent system's 100% is a certainty about not attempting to fix the present state. Both numbers are ugly, but they're of a different nature. The former is the risk that comes from attempting a fix; the latter is the inevitability that comes from never attempting one.

---

## Coda

The core message of this chapter can be compressed into one sentence: software isn't something you build once and you're done — it's a continuously evolving process. Your task isn't "build a perfect artifact" — it's "design a process that can withstand continuous change."

This sentence was novel in the software engineering world of 1975 (the mainstream was the waterfall model: design, code, test, deliver, done). Today it's an industry default (agile, DevOps, continuous delivery are all direct descendants of this proposition).

In 2026 this proposition has picked up several new hosts.

The pilot plant's contemporary form is running a reconnaissance pass before every real commitment. Reconnaissance cost has dropped from a few weeks to a few cents, turning "plan to discard" from a discipline into a routine.

The contemporary form of requirements changing with the process is a high-frequency loop of prototype-feedback-iteration. Prototype cost has dropped from a few weeks to a few hours, turning "discover as you build" from a gamble into the default.

The obligation to justify a decision needs, in the agent era, to be welded into structure. A light phrasing like "fixed" can't be accepted; every decision needs an attached reason — this discipline genuinely raises the quality of the agent's output.

Lehman-Belady entropy growth re-enacts itself within long sessions. The way to slow the degradation is context management in the style of "landed means struck," or simply opening a new session and starting fresh.

Maintenance cost always exists — only the shape of its distribution depends on system architecture. A conversational system's maintenance is continuous, incremental, compounding. A fully-autonomous system's maintenance gets bundled into the cost of every rerun — not efficient, but it has to be paid every single run regardless.

Brooks's line — "plan to throw one away; you will, anyhow" — reads harder in 2026 than in 1975. Because the cost of discarding has dropped to nearly zero, there's no reason not to plan for it. Conversely, a team that insists "what we build this time is the final version" dies even faster in the agent era than it did in 1975.

The next chapter discusses tools — the "sharp instruments" in software engineering that dramatically boost output. Chapter 12.
