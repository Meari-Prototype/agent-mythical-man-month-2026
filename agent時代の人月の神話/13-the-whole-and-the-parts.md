# Chapter 13 · The Whole and the Parts

In this chapter Brooks handles a counterintuitive question: does doing thorough architectural work slow a project down?

Intuitively, yes. Time spent on architecture is time not spent writing code, and the more meticulous the architecture, the later you can start coding. This feeling shows up in every project racing against a deadline. The tech lead says "let me work out the architecture first"; the team says "can we just start and adjust as we go?"

Brooks's answer is counterintuitive but empirically backed: thorough architectural work not only makes the product easier to use, it also makes development faster and produces fewer bugs. He says this isn't speculation — it's a pattern he and his peers observed across many projects. Every hour spent on architecture saves several to over a dozen hours during implementation.

Here's the reasoning. A project has two kinds of work time. One is "productive" time, genuinely moving things forward. The other is "patching holes" time — dealing with problems caused by architecture that wasn't thought through: interfaces that don't line up, conflicting module assumptions, discovering after the fact that something needs refactoring, discovering only at integration that a dependency was missed. Hole-patching time produces almost nothing — it's pure waste.

In a project where architecture was done sloppily, hole-patching time can exceed half the total. You think you're racing against the deadline, but you're actually spending most of your time filling in holes you dug yourself. In a project where architecture was done thoroughly, the holes were already filled during the architecture phase (because the design process forced clear thinking), and implementation has almost no surprises — all its output is genuinely effective.

Architectural work isn't "slow" — it "moves the slowness from later to earlier." Total time actually goes down.

This proposition matters especially in the agent era, because agents make the implementation phase extremely fast. The only slow parts left are early architecture and late-stage integration review. If you don't do the architecture thoroughly, the little time you saved up front gets spent back several times over later.

This chapter covers the whole set of methods for "how to do architecture thoroughly." The core comes down to a few things: requirements must be precisely defined; wherever precision isn't possible, judgment must be present; independent review before work begins; top-down design; equal investment in desk work.

---

## Where Precise Definition Is Absent

Brooks cites a line from his colleague Vyssotsky: an enormous number of failures come entirely from places where the product was not precisely defined.

This is the heaviest line in this chapter, and one of the sharpest in the whole book. Brooks states it plainly, but Vyssotsky's proposition is precise enough to send a chill down your spine. It says the number-one root cause of software project failure isn't a wrong technology choice, isn't poor execution, isn't insufficient resources — it's the places in the product's definition that were never spelled out.

Here's the concrete mechanism. Your requirement document clearly spells out what to do about things A, B, C, D. There's a thing E you never mentioned in the document — not a deliberate omission, but because you thought it went without saying, thought it was common sense, thought anyone doing this work would handle it that way. In your head there's a default answer for how E should be handled, but you never wrote it down.

The implementer (could be a person, could be an agent) reads the document, sees clear instructions for A, B, C, D, and follows them. When it gets to E, seeing no instruction, it uses its own default answer in its head. Its default answer might match yours, might not. Most of the time it doesn't, because you're different people, with different backgrounds, different industry habits.

The result: E gets built the way the implementer thought was reasonable, different from what you wanted. When you review it, you find the problem and say "this was done wrong." The implementer says "you never said to do it that way." You say "isn't that common sense?" The implementer says "I didn't think so." This conversation replays every day across countless projects.

Vyssotsky says this class of failure is a major source of software project failure — not a minor one, a major one. He isn't saying "write more documentation" — he's saying "no matter how thorough the documentation, it can never finish writing down everything that needs to be spelled out." Because "the things that need to be spelled out" is an open set — you think you've covered everything, and there's still a part you never realized needed covering.

This proposition needs a rereading in the agent era, and it needs to cut close to the bone.

Scenario: you give an agent a requirement document. The agent reads it and starts working. Wherever the document is silent (the E you thought went without saying), the agent fills the gap with its guess at your intent. Its guess might be good (if the common sense in its training data aligns with yours), or bad (if it doesn't). You can't predict in advance which will happen.

Unlike 1975, there are some structural differences in how an agent guesses wrong versus how a person does:

First, an agent's default answer is the statistical average of its training data, not the habit of any particular industry or team. Its common sense is the averaged taste of the entire internet plus every codebase combined. This average taste often doesn't match any specific real situation, because a specific situation always carries its own particular biases.

Second, an agent won't ask. It won't, like a new hire, stop and ask a superior "how should this be handled" when it hits uncertainty. It will just guess, start working, and hand back the result. And if during training it picked up a signal that "asking too much is annoying," the likelihood of asking is even lower.

Third, an agent's guesses leave no visible trace in the intermediate process. When a person makes a wrong guess, they often hesitate a little, move a bit slower, add a comment while writing code saying "not sure how this should be handled." An agent leaves none of these traces. When it's guessing, it looks exactly the same as when it's confident it's right — the difference can only be discovered at review time.

These three differences together say: places lacking precise definition are more dangerous in the agent era than in 1975. In 1975, a programmer hitting ambiguity would hesitate, and the ambiguity left a physical trace. In 2026, an agent hitting ambiguity doesn't hesitate, and the ambiguity leaves no physical trace. You have to rely on your own attention to catch every ambiguity, and that discovery has to happen entirely at review time, because the agent won't tell you during the process.

What's the countermeasure? Vyssotsky's proposition needs one corollary added in the agent era: failure comes from places lacking precise definition, and a definition can never be precise enough to require no judgment at all. The only engineering way out is to keep someone capable of judgment stationed exactly where the definition gets consumed, so the implementer can ask, can wait, can be answered when it hits ambiguity.

Translated into a concrete practice for the agent era: human-in-the-loop is not optional. Any project involving "places lacking precise definition" (which is to say, the vast majority of real projects) must have a human present, ready at any time to answer the ambiguities the agent runs into. A fully-autonomous system inevitably fails at this kind of project, because it has no interface for answering questions.

This corollary is also the deeper reason behind Chapter 3's claim that "the chief-programmer seat cannot be occupied by an agent." The reason the chief programmer needs to be present isn't to write code — it's to answer questions the agent can't answer within its own context. He is the device that fills the gap Vyssotsky's proposition leaves in the system.

---

## Independent Review Before Work Begins

Brooks cites another of Vyssotsky's lines: before any code is written, the specification must be submitted to the test group to be checked in detail for completeness and clarity. Developers themselves will not complete this work.

What this line says is that independent review must happen before work begins. And it must be independent, done by someone not involved in development, because developers have blind spots about their own specs — they can't see the ambiguity they themselves never noticed.

This was, in 1975, advice for large projects: every project should have an independent spec-review group. The organizational cost of the 1970s meant this advice never landed at most companies.

The 2026 agent era offers an almost-free independent reviewer: a new session (discussed in Chapter 6). Once your spec document is finished, don't immediately let the current session's agent start working. Open a new session, hand it the document, and say "don't read anything else in the workspace, read only this document, and try to point out every place that's ambiguous, missing, or internally contradictory." This new session's agent has no sunk cost, no preconceptions, and none of the biases you brought while writing the document. What it reads is the document itself.

My routine practice for important decisions works exactly this way. Once the spec is written, a new session reviews it first; problems it finds get fixed back in the current session; once fixed, another new session reviews it again. Only once this round turns up no major problems does the agent begin implementation. This multi-round independent-review process might take tens of minutes, and can save days.

Vyssotsky's proposition (places lacking precise definition are the source of failure) plus this proposition of independent review before work begins add up to a concrete engineering process: define thoroughly first, then review independently, patch any ambiguity found, then let the agent start working. This process produces output an order of magnitude better than the improvisational mode of "whatever comes to mind, have the agent do it" — and takes less total time, because the rework saved during implementation more than compensates for the investment during review.

This is the concrete mechanism behind Brooks's line that "thorough architectural work makes development faster."

---

## Top-Down Design

In this chapter Brooks introduces Wirth's top-down design method. The core idea: do the high-level design first (the structure of the whole system), then progressively unfold down to details, with each layer's design corresponding to the next layer's goals. This way every step happens within a clear framework, avoiding the trap of "figuring out the architecture while writing the code."

Top-down design has become an industry default fifty years on. Any engineer with basic training knows "design first, then implement," "from the whole to the details," "every step needs a goal." This method won so completely that a younger generation like ours doesn't even know there was ever another way of doing things. This is a textbook case of a proposition being fulfilled and retired.

But Brooks also says something I still think is worth stressing on its own: sometimes you must retreat, overturn the top-level design, and start over. Top-down isn't a straight line to the end — it has iterations. You get down to some layer, discover it doesn't work, and you have to go back to the layer above and redesign — sometimes even further up. This kind of retreat is common in projects, and it requires courage to bear, because retreating means admitting some prior work was wasted.

This "retreat proposition" has a particularly important application in the agent era.

The cost of retreating at the design layer and the cost of retreating at the implementation layer differ by several orders of magnitude. A retreat at the design layer is "editing a document," costing a few hours of re-discussion. A retreat at the implementation layer is "redoing an already-written batch of code," potentially costing days or weeks.

In conversational collaboration, you can proactively retreat at the design layer. Find the direction's wrong, and tell the agent "let's go back to when we were discussing option A, and switch to route B" — the prior discussion built on A is voided, and you discuss B afresh. Here you've only lost a few dozen rounds of conversation.

A fully-autonomous agent system's retreat happens at the sampling layer. The previous run's entire output is voided, new initial conditions are loaded, and it samples again. Here you've lost an entire run's worth of compute and wall-clock time.

The difference in these two cost magnitudes corresponds to two systems' project stability. In a human-in-the-loop system, retreating is cheap — the team can boldly say mid-development, "I don't think this direction is right, let's switch," without hesitation. In a fully-autonomous system, retreating is expensive — the team, facing the sunk cost of compute already spent, will hesitate to overturn the current direction even when it's obviously wrong.

This is a new reminder about top-down methodology in 2026: guaranteeing that the cost of retreat is low is the precondition for top-down methodology to actually work in practice. An architecture with a high cost of retreat (like a fully-autonomous system) will make people afraid to retreat, even when retreating is the only correct choice. This is different from the philosophical debate of "top-down vs. bottom-up" — it's a more concrete engineering constraint.

---

## Desk Work and Terminal Sessions

Brooks cites an observation of his time: every two hours of terminal session corresponds to two hours of desk work. "Desk work" here means work not facing a terminal: organizing notes, writing documentation, planning, thinking about the next step.

Here's the reasoning. Working directly at a terminal (in that era, typing code, running programs, running a debugger) is an "immersive" activity that pulls you fully into execution mode. In execution mode you're doing things, but you don't step back and ask yourself "is the direction of what I'm doing actually right, where does overall progress stand, what should the next step be." These "stepping back" questions require leaving the terminal, sitting at a desk, and engaging a different kind of mental effort.

Brooks says a 1:1 ratio (one hour of terminal to one hour of desk) was the observation of his time. This ratio surprised many programmers back then. Their instinct was that terminal work was "real work" and desk work was "auxiliary," expecting something like 4:1 or 8:1 — 1:1 seemed like too much desk work. Brooks says the data showed 1:1 was necessary.

This proposition needs upgrading to 1:many in the agent era.

Here's why. A session with an agent is an extremely efficient form of "terminal work," able to advance in minutes what used to take hours. But the quality of a session's output depends on how much you thought through before the session, how much you judged during the session, and how much you digest after the session. This "desk work" time investment must keep pace with the session itself — otherwise the session's output becomes a pile of undigested artifacts, sitting uncleaned in the project until it turns into a mess.

Here's what this looks like concretely. After every session with an agent, the human side needs several segments of desk work equal to or longer than the session:

The first segment is reading the output. The code, documentation, and decisions the session produced — you actually need to read through them, not just look at the agent's summary. This segment takes almost as long as the session itself, because you need to cover everything the agent generated.

The second segment is updating the hot-items document. Things the session advanced get struck from the hot-items document; newly discovered things get added. This segment takes a few minutes to a dozen or so.

The third segment is folding what was learned into the settled layer. New decisions, conventions, and pitfalls discovered during the session get written into the decision record or spec document, so the next new session can load them. This segment might take a dozen minutes to a few hours.

The fourth segment is planning the next step. Based on the current state, you think through clearly what the next session needs to do, what questions to raise, what kind of output to want. This segment takes a few minutes to a dozen or so.

Add all four segments up, and the ratio of desk work time to session time is roughly 1:1 to 2:1. This is close to, even more extreme than, the ratio Brooks reported for 1975.

As a counterexample: a fully-autonomous agent system's 100% session (an agent running non-stop autonomously for a long stretch), 0% desk work (the human idle, waiting) is the extreme inversion of this ratio. This ratio, like the batch processing discussed in the previous chapter, is only appropriate for work that genuinely needs no human judgment; for work that needs judgment, it's a direct cause of an output-quality disaster.

The 1:1 ratio Brooks observed, in the agent era, is not just a time allocation — it's a distribution of value: that hour of desk work is the hour during which judgment happens. Once terminal time has been drastically compressed by the agent, nearly all the value a person contributes lives on the desk side.

---

## System Debugging

Brooks says system debugging takes longer than expected, and that system debugging should only begin once all the components can operate.

Both statements sound ordinary but are actually a serious project-management principle. The first is about estimation: the system-integration phase is always underestimated. The second is about process: you can't take components that haven't been tested yet and put them straight into system-level integration testing, because you can't tell "is this a problem in the component itself" from "a problem only surfaced by integration." Making sure every component works normally before integration is a necessary discipline.

In the agent era, this discipline needs to land in a new concrete form: environment contracts must be self-checked first.

Scenario: you want an agent to do a task involving interaction with an external system — call some API, connect to some database, access some service. You tell the agent "these external dependencies are all ready to go," and let it start working.

If the external dependencies genuinely are ready, the agent's work is pure "implementation," involving only its own code. If the external dependencies aren't ready (say, an API key isn't configured, a database hasn't started, a service isn't deployed), the agent's work turns into a mix of "implementation + environment debugging." It might misdiagnose an environment problem as a code problem, might write a workaround around the environment problem, might pretend it connected successfully and keep going — and then the value of everything it produces gets contaminated.

The contemporary version of Brooks's "no system integration before components work normally" is: when loading a task into an agent, the environment's normalcy must be independently verified first — it can't rely on the agent "trusting the harness's promise."

Here's the concrete practice. Before a task begins, run an independent environment self-check: verify the key APIs are reachable, key services are online, key dependencies are available. This self-check is independent of the agent's specific work, run via a simple script or CI step. Only once the self-check passes should the agent begin its actual work.

---

## Incremental Integration

Brooks says that during system testing, only one component should be added at a time.

The reasoning is simple: if adding one component at a time causes a problem, you know where the problem is. If you add ten components at once and something breaks, you don't know which one is at fault. Debugging cost grows superlinearly with the number added at once — adding two might be twice as hard, adding ten might be a hundred times as hard, because you have to consider every combination of interactions between the components.

This discipline is already an industry default in traditional development — a git commit changing one thing at a time, CI running the full test suite every time, code review examining one PR at a time are all its concrete forms.

The common violation in the agent era is the large, sparse, wholesale rewrite. Every node of a fully-autonomous agent system is a full rewrite: all code voided, a new batch generated from scratch. The quantum of change is effectively infinite; even the concept of a diff doesn't exist, so "what changed this time" is structurally unaskable.

This isn't a bad practice you can choose to avoid — it's the architectural assumption of this class of system. It assumes everything can be rebuilt from zero every time, so it never does anything incrementally. The cost is that there's no comparability between successive outputs — you can't learn "what differs between this version and the last one, and what effect that difference produced."

Brooks's counterpart (small and frequent, i.e., "daily builds") is, in traditional development, the embryo of contemporary CI: change one small step at a time, run the full test suite each time, know immediately when something breaks. This discipline's contemporary fulfillment is complete: git's diffs, automatic tests on every commit, automatic review on every PR. This whole apparatus is the industry's bedrock in traditional development.

The problem Brooks worried about — "small and frequent is unstable" — has been solved by modern automated testing. You can move in small, fast steps, as long as regression tests back up every step. This is a textbook case of being fulfilled and retired.

Placed in the agent era, the good practice is to fold the agent's output into this same CI system too. Every agent change is a reviewable diff, has corresponding tests, and can be independently reviewed. This way the agent's work follows the same discipline as human work, and problems can be pinned down to a specific change.

---

## Coda

This chapter is about the relationship between "the whole" and "the parts." Brooks's core insight is: the quality of the whole depends on how clear the relationships between the parts are, not just on how good each individual part is. And "the relationships between the parts" can only be thought through in advance by thorough architectural work. A project that thinks it through develops fast, has few bugs, integrates smoothly; a project that doesn't hits a surprise at every step.

In the agent era, this proposition's importance is upgraded, because agents make the implementation phase dozens of times faster. All the slowness concentrates in architecture and integration. If architecture isn't done thoroughly, the time saved during implementation gets entirely eaten by integration — even paid back with interest. If architecture is done thoroughly, the time saved during implementation is genuine net gain.

Vyssotsky's proposition (places lacking precise definition are the source of failure) becomes a bone-chilling insight in the agent era. Every spec you write has ambiguity you never realized was there, an agent hitting that ambiguity will fill it in automatically, and whether it fills it right or wrong is down to luck. Human-in-the-loop is the only engineering solution to this proposition: keep someone capable of judgment stationed exactly where the ambiguity gets filled.

Independent review, top-down design plus low-cost retreat, desk work invested equally alongside session time, environment contracts self-checked first, incremental integration — these are the contemporary concrete forms of this chapter's five propositions. None of them is a new method — each is an old principle, already stated clearly in 1975, landing again on a new vehicle.

This chapter's title already writes out the conclusion: the whole is the composite of all the parts plus the relationships between the parts, and "the relationships between the parts" is the architect's job. Rewriting this for the agent era only requires swapping two words: the whole is the composite of all the agent's output plus the relationships between the outputs, and "the relationships between the outputs" is the job of the architect on the human side.

The next chapter discusses a more tragic problem: even if everything above is done right, a project can still quietly slide toward being late, day by day. This isn't caused by any single great disaster — it's the composite of countless small things accumulating. Chapter 14: Hatching a Catastrophe.
