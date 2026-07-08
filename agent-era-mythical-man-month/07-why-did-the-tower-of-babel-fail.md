# Chapter 7 · Why Did the Tower of Babel Fail?

Brooks opens with the Biblical story of the Tower of Babel. Humanity wanted to build a tower reaching heaven — materials in hand, technology sufficient, the mountain tall enough, enough people. Why didn't the tower get built? The story's answer is that God made everyone speak different languages, communication broke down, and the work stopped.

Brooks says that five thousand years later, the mechanism behind software project failure hasn't changed. Resources, technology, talent, and time are rarely the most common cause of death — the most common cause of death is always a breakdown in communication. And once communication breaks down, different teams start working independently on their own assumptions about the system, and when the pieces come together, you get the contemporary form of the Tower of Babel: dozens of modules, each of which runs, that don't run when put together.

In this chapter, Brooks spends a great deal of space discussing the project-documentation mechanisms, organizational structures, and communication channels of his time. Reading it today, most of the concrete mechanisms are dated (microfilm, paper workbooks, transatlantic telex), but the principle behind these mechanisms is alive exactly as it was. And in the agent era, because the number of executors that can run simultaneously has become cheap by several orders of magnitude, "the Tower of Babel failure" happens even more frequently. Every "we ran a bunch of multi-agent output and it doesn't fit together" scenario around you is a re-enactment of this same ancient failure mode in a new medium.

This chapter's three keys still hold fifty years later:

One, substituting assumptions for verification is the first and most common form of communication breakdown.

Two, an organization needs a workbook that gathers scattered decisions, documents, and resolutions into one queryable whole.

Three, whether information hiding is good or bad depends on whether you're discussing execution or accountability.

I'll go through the three one at a time.

---

## Substituting Assumptions for Verification

Brooks says that because the left hand doesn't know what the right hand is doing, schedule disasters, unreasonable features, and system flaws all show up. He pins the mechanism down precisely: the source of misunderstanding is "assumptions of various kinds about other people" — that is, substituting assumptions for verification.

Scenario: Team A is building a module that needs to call Team B's module. Team A isn't sure exactly how some behavior of B's module works, but has no time to look it up, no time to ask, and doesn't want to be seen as "not knowing this." So Team A assumes B's module behaves like X. Writes it, gets it running, ships it.

Then B's module's actual behavior turns out to be Y. It blows up at integration. Trace the root cause, and you find Team A assumed wrong from the start, and that assumption was never checked.

This isn't any one team's fault — it's a structural fault of the whole organization: it never made "checking" the path of least resistance. Assuming costs no tuition (you can start writing code immediately); checking costs tuition (you have to ask, wait, and it might make you look unprofessional). The structure of the tuition determines the behavior, and the behavior determines the organization's failure mode.

This proposition happens every day in human-agent collaboration, in almost exactly the same shape.

Scenario: you're discussing a feature with an agent. A part of your requirement wasn't written clearly; you thought it was clear, because you had a default assumption in your head. The agent doesn't stop to ask you — it starts working directly on its best guess of your intent. Guess right, and nobody notices; guess wrong, and it's exactly the kind of misunderstanding Brooks describes — you only find out it built something else once you get the result.

This isn't the agent's fault. It's trained to "guess and proceed" (because in most scenarios, guessing is more useful than repeatedly asking for confirmation), but this training objective becomes the seed of disaster in scenarios with high requirement ambiguity.

The remedy is written explicitly in my collaboration discipline: discuss first, act second — when a requirement is unclear, restate it and confirm before writing anything, don't start with a guess. The whole function of this discipline is to force assumptions to surface as text before work begins, so I can check them. It adds an artificial tuition threshold: before you can start writing code, you must first state things clearly — if you can't, you don't start. This threshold makes "checking" part of the process, no longer a separate action that costs extra tuition.

Agent users unwilling to follow this discipline experience a specific kind of pain: what the agent produces is always slightly off from what they expected, but the "off" is different every time. Trace the root cause, and it's usually some ambiguous point in the requirement that the agent guessed in a direction it found reasonable. Every correction you make is checking, after the fact, an assumption that should have been checked before the fact.

Fully-autonomous agent systems are even more extreme. There's no "discussion" phase in the system at all — once loaded, it runs, and no clarification is allowed mid-flight. Every ambiguity in the requirement inevitably gets filled in by the agent's assumptions (or, put another way, hallucinations) at the moment of launch, and different execution units fill them in with different assumptions. This is the direct mechanism by which multiple parallel execution nodes grow several private understandings of the requirement: each node guesses once, on its own, at its own moment of launch, and no mechanism ever lets these guesses be checked against each other. That multi-agent systems don't talk to each other isn't a design oversight here — it's a design inevitability: no room was ever left for checking.

---

## The Project Workbook

Brooks spends a great deal of space discussing what he calls the "project workbook." He emphasizes the workbook isn't a standalone document — it's the structure that organizes all of a project's documentation.

Here's the reasoning. Any real project generates a large amount of documentation: goal statements, schedules, memos, change records, decision rationale, interface specs, test reports. If each of these goes its own way independently, you get several consequences. First, you can't find things: you want to look something up and don't know where. Second, conflicts: two documents say different things, and you don't know which is current. Third, gaps: an important decision never gets written down, or gets written into some obscure memo and buried.

Brooks says the project workbook's job is to give every document a definite place: everything newly written knows which section it belongs in, what it's connected to, what needs updating when it changes. It isn't a document index — it's the skeleton between documents.

He lays down several hard requirements for the workbook: all project documentation must be part of this structure (no standalone documents floating free); the structure must be designed early and carefully (design the skeleton after documents pile up, and it's too late); every team member should be able to see all the material; real-time updating is critical; users should focus their attention on what's changed since their last reading.

The concrete mechanism for this in 1975 was a paper workbook plus a distribution system (later microfilm, later still internal web pages). Today's counterpart has long since replaced it: shared documents, an internal wiki, a version-controlled repository. The vehicle has changed; not one clause of the skeletal structure Brooks describes has changed.

In the agent era, the concept of the workbook has a new, especially important use: it is the onboarding material for a fresh session.

Scenario: your project has run for months, accumulating a great deal of decisions, code, documentation, lessons learned. Today you open a new session to discuss the next step with an agent. The new session's agent knows nothing at all. You have to get it into an "effectively working" state within minutes. This few-minute onboarding process is the contemporary fulfillment of Brooks's workbook: you hand the agent the project's current skeleton documents, let it read through them, and start work.

If this onboarding material is done well, the agent reads a few thousand words and is up to speed, working at an efficiency comparable to your own from then on. Done poorly, the agent can read tens of thousands of words and still fail to grasp the project's core logic, having to ask about every step and taking wrong turns constantly.

Good onboarding material has a few characteristics:

One, an article-level requirement specification (I usually call this projectneeds.md). Every clause is numbered and can be referenced directly in conversation ("do it per clause 4-16" is cheaper than restating the requirement, and doesn't get distorted in the restating). Referencing an address instead of restating the content is exactly the previous chapter's fortification against "paraphrasing is silent redefinition."

Two, decision records. One entry per important decision, spelling out what was decided and why. Carrying a history of corrections — a wrong decision doesn't get deleted, a correction is appended. This lets a fresh session see the project's history of reasoning, not just its current state (I mostly keep this in comments and in git).

Three, current hot items (I usually call this NOW.md). What's being worked on, what hasn't been done, what's already landed. The convention is "landed means struck": once something is done, it gets deleted from the hot-items document, leaving no trace of "completed." This guarantees the hot-items document always describes the present situation and what's not yet done — reading it tells you exactly where to pick up.

Four, collaboration discipline. The customary rules of how things get done on this project (e.g., "discuss before acting," "attribute test failures before fixing them," "documentation changes and code changes go in the same commit"). On human teams these rules propagate through word of mouth and mentorship; on agent teams they must be written down, loaded fresh into every new session. The AGENTS.md and CLAUDE.md files that already exist are essentially this.

Together these four pieces make up the contemporary project workbook. It isn't one document — it's a skeleton made of four documents. And this skeleton has to be loaded afresh at the start of every new session. It isn't a one-time organizational asset — it's a necessary condition for every single run.

Brooks says the workbook's function isn't to keep a record — it's to let the whole team start work every day from the same reality. In the agent era this is literally true: every new session's agent reconstructs "where I stand in this project" by reading the workbook, and believes whatever it reads. The workbook is that new session's entire world.

---

## Landed Means Struck

Brooks says one hard requirement for the workbook is real-time updating, and users should focus attention on "what's changed since the last reading." In 1975 this requirement relied on people's self-discipline: change slips, revision dates, manually notifying relevant people on every update.

In the contemporary form of 2026, the concept of "change" has a precise counterpart: the diff. Git's diff makes every change traceable, queryable, reviewable. The unit by which a human reviews an agent's output is the diff — the difference between the last state and this state. This is a literal implementation of Brooks's "what's changed since the last reading."

And the diff is also the operating interface for correction rights (discussed in Chapter 3). If you can see the diff, you can change specific lines of code, and see the change reflected in the diff afterward. This is a tool that unifies auditing and correction.

But Brooks's "real-time updating" has a challenge in the agent era that didn't exist in 1975: documentation grows too fast. Run a project for a few weeks and you accumulate tens of thousands of words of decision records, tens of thousands of lines of code, dozens of intermediate artifacts. The human side can't read through all of it; the agent side can't fit it all into the context window.

The remedy is "landed means struck": whatever has already landed gets deleted from the hot-items document, leaving only the parts not yet done.

Here's the reasoning. The question the hot-items document's reader needs answered is "where should I pick up," not "what has this project done." The answer to the former question lies in "the part not yet done" — what's already been done offers no help toward that answer. The value of what's already done is "being able to trace the project's history," and that value should live in version control and decision records, not take up space in the hot-items document.

The hot-items document should be trimmed to its shortest every single day. Finish one thing, delete it from the list. The whole document should always be in the state of "these are currently all the undone items in this project." Any new session that reads it can immediately know what to do.

This discipline sounds simple but is counterintuitive in practice. A human's instinct is "I finished this thing, I want to record it," while "landed means struck" requires you to delete it the moment it's done, keeping the record elsewhere. This counterintuitiveness is necessary, because the function the hot-items document serves is a "living snapshot of the current state," and anything added to it that doesn't get removed dilutes its information density.

My own project's hot-items document runs to a few dozen to a few hundred lines (the to-do count fluctuates), and I try to keep it at roughly that scale, because every line added means an old line gets removed. This is the executable form of Brooks's "real-time updating" in the agent era.

---

## The Parnas Dispute

In this chapter Brooks recounts something he admits he got wrong — the most moving passage in the whole book.

David Parnas proposed "information hiding" in 1971: modules should be ignorant of each other's internal implementation, knowing only each other's interfaces. That way, either side can change its internal implementation without affecting the other.

Brooks's position in 1975 was opposition. He called Parnas's proposal "a recipe for disaster." His reasoning: if the implementer can't see the whole system, what they build is bound to be fragmented, misaligned with other parts. Full visibility, he thought, was needed to guarantee consistency.

In the 1995 twentieth-anniversary edition, Brooks openly overturns himself in brackets: "Parnas was right, and I was wrong." An author in his sixties publicly correcting his own twenty-year-old judgment in a single sentence — there are very few examples like this in the history of software engineering.

The 2026 verdict needs to be finer-grained: both men were right, each governing a different layer.

At the execution layer, Parnas wins. The context window physically enforces information hiding: a subagent sees only the interface, not the whole, and this is a good thing. An agent's performance gets worse when too much is stuffed into its context (irrelevant information dilutes judgment — a common failure mode observed in practice); information hiding is necessary here. Letting a subagent see only the interface it needs, with the rest coordinated by the lead agent, is an architecture that holds even more firmly in the agent era than in 1975, because the window constraint is harder than the constraint on a human brain's processing bandwidth.

At the accountability layer, 1975's Brooks wins. Auditing requires full visibility: to be able to trace back why every part of the artifact is the way it is, you must have access to all its details. Information hiding doesn't hold at this layer, because an auditor cannot diagnose an implementation's problems through an interface alone — they must see inside.

The criterion for splitting the two layers is this: use information hiding while doing the work, revoke information hiding while assigning accountability. While doing the work, the agent sees only its own interface, and whether the work is right or wrong is decided by the criterion of the work; while assigning accountability, the auditor sees everything, and whether they can make sense of it is decided by the depth of the audit. The two layers have different users, different needs, and therefore different conclusions.

This layered verdict has one more concrete contemporary application: should an agent's memory system carry a hook — that is, a hook that automatically injects past memories into the context at the start of every session?

One school of thought in the industry argues an agent should have "automatic memory," writing what it learns automatically into a memory store at the end of a session, and loading it automatically at the start of the next. The intent behind this design is good (letting the agent reuse past experience), but in actual practice it almost inevitably causes problems: stale memories keep polluting the new session's context, and the agent has no reliable ability to tell "is this memory still valid now." Your project evolves from v1 to v2, and v1-era memory becomes misleading; it evolves again from v2 to v3, and v2-era memory becomes another layer of misleading. These layers of misleading pile up, and the new session's agent ends up living in a world disconnected from reality.

My choice is a memory system with no hook. Memory gets stored, and when it's needed it's triggered by an active query (that is, "I recall we discussed X before, go look up the relevant historical decision"); if it isn't actively queried, it isn't injected. This way every session by default starts working from the current workbook, and historical information is pulled on demand. This is the information-hiding approach: historical information is invisible by default, unfolded only on explicit request.

Even so, a memory system still requires very complicated maintenance logic. Should you maintain project documentation, or maintain the memory itself? For software development rather than emotional support, is a memory system even necessary? This question, perhaps, I'll only know the answer to ten years from now.

In any case, Parnas wins at this layer.

---

## Reducing Necessary Communication

Brooks says the goal of team organization is to reduce the amount of necessary communication and collaboration. At first glance this sounds like a truism (who doesn't want fewer meetings), but looked at closely it's a profound observation about organizational science.

Brooks's "reduce" carries two meanings.

The first meaning: reduce unnecessary communication through division of labor and clear responsibilities. Make everyone clear on what they're responsible for and where the boundaries are, and you don't need a meeting to coordinate every single decision. This is positive reduction.

The second meaning: watch out for over-division of labor cutting into necessary communication as well. Division of labor has a limit; cut past it and you cut the necessary flow of information too, and you get a Tower of Babel: every part runs fine on its own, but they don't run together. This is a warning.

Brooks says organizational design has to find the balance between the two. Divide too coarsely, and everyone's stuck in meetings; divide too finely, and everyone's guessing blindly.

The agent era offers an extreme counterexample to this proposition worth discussing: the multi-executor architecture of fully-autonomous agent systems. These systems push "reducing necessary communication" to the literal absolute zero: the repair chain is only a few steps deep, chains don't talk to each other, and successive runs accumulate nothing at all. On this organizational chart, the farthest distance information travels is a few steps; but the distance a conceptual error travels is infinite, because it doesn't need to travel — it's independently reborn at every node.

Brooks says the organization's goal is to reduce necessary communication; systems like this cut necessary communication too, and what gets saved is called amnesia. Look at the run logs of these systems, and dozens of "iterations" often break down into over a dozen mutually unfamiliar, independent samples, plus a batch of error-driven local patches. The mechanism behind Chapter 2's severe version of Brooks's Law — "adding runs holds progress in place" — is right here, organizationally: an organization with zero communication produces not accumulation, but repetition.

Correct agent organization isn't "the less communication the better" — it's "every communication is necessary and efficient." This requires the organization's designer to explicitly answer two questions: which information must be shared (at what point, in what form), and which information can be hidden (hidden where, revoked when). The answers to these two questions are this agent system's architectural skeleton.

An agent system that can't answer these two questions produces the contemporary form of the Tower of Babel.

---

## Organizational Structure Is a Network, Not a Tree

Brooks says the traditional tree-shaped organizational structure reflects power structure, because organizational scientists don't allow dual leadership. But the real flow of information is a network. Some piece of information may need to flow directly from Department A to Department D, without passing through their common superior B. Force it through the tree-shaped path, and the information gets distorted in transit.

Brooks says a good organization needs to overlay a network of communication channels on top of the tree structure. These channels aren't formal reporting lines — they're an authorization for "direct contact": allowing engineers to communicate directly across departments without going through multiple layers of approval.

This has a precise counterpart in the agent era.

Picture an agent system's execution graph. It might be tree-shaped: a lead agent dispatches a few subagents, and each subagent dispatches a few grandchild subagents. This is the skeleton of execution.

But the real flow of information doesn't run along the tree. If you want one subagent to know what another subagent learned, you can't rely on a path like "let the message bubble up from the grandchild subagent to the lead agent and then back down to another branch's grandchild subagent." That path is too long, and intermediate nodes may not even understand the message's meaning. What you need is a shared knowledge repository: a common state that every subagent can access, and every branch can write to.

This common state was the workbook in 1975; in 2026 it's shared documents, decision records, code repositories — every branch of agents can query it, and can also contribute to it. This is the contemporary form of Brooks's "network channels over tree structure."

An agent system without this shared state may have an execution structure that looks very orderly (a clean tree-shaped division of labor), but every branch is building in isolation, and the pieces come together as a Tower of Babel. A system with this shared state can have a tree-shaped execution structure and still have a networked information flow: every branch reads the same reality, so the pieces can align.

As for dynamic workflows and worktree structures, I hold a pessimistic view: the former lets the topology of information flow take shape only at runtime, so communication channels can't be designed in advance; the latter simply hands each branch a copy of reality and lets them each drift on their own — "reading the same reality" is cancelled out at the root.

---

## Coda

The Tower of Babel failed because communication broke down. This five-thousand-year-old lesson, which Brooks stated once fifty years ago, is re-enacted once every single day of human-agent collaboration in 2026.

Strangely, the scenario re-enacting it in 2026 isn't "too many people, can't coordinate anymore" (that was the 1975 scenario). The 2026 scenario is "executors got cheap, so we ran several agents in parallel, and they each built a different segment of the tower." The cheapening of executors should, in theory, have made coordination easier (after all, every executor is an agent, and in principle they could all align), but because designers overlooked the necessity of communication mechanisms, the Tower of Babel is re-enacted even more frequently than in 1975.

The remedy hasn't changed in fifty years: give necessary communication a channel, let every participant read the same reality, make checking cheaper than assuming, make shared state the default.

Brooks used a Bible story to tell an engineering lesson, and it works beautifully because it isn't a question about software — it's a question about collaboration itself. For collaboration to hold, participants must share the same level of understanding; to share the same level of understanding, there must be a reliable flow of information. This principle doesn't change based on whether the participants are human or agents.

The next chapter discusses a more concrete problem: how do you estimate how long a software project will take? In 1975 this problem was a discipline unto itself (software estimation); in 2026 that discipline has to be almost entirely rebuilt, because agents have completely rewritten what makes up the work. Chapter 8.
