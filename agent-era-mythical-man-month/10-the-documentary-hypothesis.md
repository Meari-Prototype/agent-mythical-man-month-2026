# Chapter 10 · The Documentary Hypothesis

This chapter is the methodological hinge of *The Mythical Man-Month*. Here Brooks answers a question that looks the most mundane and turns out to be the deepest: why write documentation at all?

Most programmers have a love-hate relationship with documentation. They love it, because when reading someone else's code, they wish it were well-documented. They hate it, because when writing their own, it feels like a waste: the code is already written, and now you have to restate the logic again in natural language — effectively doing the job twice. This contradiction existed in 1975, still exists in 2026, and is if anything more visible in the agent era.

Brooks's answer makes anyone who thinks "writing documentation is a waste" reconsider: documentation isn't a record — it's the vehicle for decisions. Behind this sentence is a precise observation about mechanism, and the mechanism is named "the act of writing forces decisions to become visible." This whole chapter unfolds around this single mechanism.

I'll spend the most space in this chapter getting this mechanism fully across, because in the agent era, it's the key to understanding the division of labor between human and machine. Teams that fail to hold this principle will re-enact the oldest failure modes with the most advanced agent systems; teams that hold it get an organizational stability that hasn't changed in fifty years.

---

## The List of Hinge Documents

Brooks starts with a descriptive exercise: he lists the "key documents" of three kinds of organization he observed (a computer-products division, a university department, a software project), and finds their lists nearly identical.

The first thing he discovers surprises readers of the time: three completely different kinds of organization, and their key-document lists are almost the same. All of them boil down to goals, a manual, schedule, budget, organizational structure, and specifications. The only difference is in the concrete form.

Brooks says this isn't a coincidence. Any multi-agent collaborative organization inevitably needs these five kinds of thing to sustain its own existence:

One, goals. What this organization is trying to do.

Two, the manual (in a software project, the product specification). What the finished thing looks like, how it's used.

Three, schedule. What gets done when, where current progress stands.

Four, budget. How much resource there is, how it's allocated.

Five, organization. Who's responsible for what, what the decision chain looks like.

Brooks calls these five categories of documents "managers' principal personal tools." A manager's day-to-day work, at its core, revolves around these five documents: checking them, updating them, making decisions based on them.

Fifty years on, not one of these five categories has vanished. The vehicle has changed (from paper to shared documents, Jira, Notion), but the core structure hasn't moved an inch. Anyone who's used a modern project-management tool can spot the counterpart to each of these five categories.

In the agent era, these five hinge documents have taken on new concrete forms. Four of them already made an appearance in Chapter 7's discussion of onboarding material; here I'll map them onto Brooks's five categories, and add the fifth, which Chapter 7 didn't cover.

One, the requirement specification. Article-level, with section numbers you can cite. This is the fusion of "goals" and "the manual": stating clearly what needs to be done and what the result should look like. It must be addressable (every clause individually citable), because agent discussions will frequently reference specific clauses.

Two, decision records. One entry per important decision, spelling out what was decided and why, with a history of corrections. This is the contemporary form of "organization": a record of the decision chain. It must carry a history of corrections, because the project will evolve, and revisions to early decisions must remain visible rather than being overwritten.

Three, current hot items. What's being worked on, what hasn't landed yet. The convention is "landed means struck" (discussed in Chapter 7). This is the contemporary form of "schedule." It must always describe the current situation and what's not yet done, so a new session knows exactly where to pick up after reading it.

Four, collaboration discipline. The customary rules on the project: discuss before acting, test assertions are not the gold standard, a local change must consider its effect on the whole. This is the other half of "organization": the discipline governing how work gets done. It gets written down so every new session can load it, keeping the mode of collaboration from changing just because the executor changes.

Five, budget and resources. API cost, token consumption, time invested. This is the contemporary form of "budget." It didn't make it into Chapter 7's onboarding material, because it isn't there for a new session to read — it's there for you to read. Most projects neglect this one, until the bill gives them a shock and they regret it.

These five are the contemporary hinge documents. They're the same skeleton as the five categories Brooks listed in 1975 — only each one's concrete vehicle has changed to a markdown file, a YAML config, a CSV record.

---

## The Act of Writing Forces Decisions to Become Visible

Now let's discuss this chapter's single most important observation. Brooks says the process of writing these documents has value in itself, and this value far exceeds the documents' value as a record. Roughly in his own words: preparing each document focuses attention on refining the thinking behind the discussion; the act of writing requires hundreds of small decisions, and it's precisely because of them that clear, definite strategy emerges out of confusing phenomena.

This sentence deserves a slow read. Here's the mechanism it describes:

In your head, you feel you've already thought a plan through. You can talk it through fluently, sketch a diagram, explain it at a whiteboard. You feel "I get it."

Then you sit down and write this plan out as a formal document. You discover that, as you write, you're forced to make countless small decisions you hadn't been aware of: how exactly should this term be defined? How should this edge case be handled? What exactly does the interface between this module and that one look like? What error code does this return?

None of these decisions were ever consciously made in your head. Because the "clarity" in your head is always vague and elastic. Your intuition can accommodate multiple details at once, and you yourself don't know which one you'd actually pick. Only when forced to write it down in words are you compelled to choose, because words can't say two things at once.

This is where the value of the act of writing lies: it converts the vagueness in your head into a one-time clarity. All of this newly acquired clarity together makes up your "strategy."

Brooks says this is documentation's real value. Not letting later readers look things up (that's a byproduct) — it's forcing the current author to squeeze their own thinking out into the open. The process of writing documentation matters more than the document itself.

This insight has found its strongest fulfillment yet in the agent era of 2026.

You want an agent to do something reasonably complex. You could give it a verbal description of a few dozen words and let it start. Or you could sit down and write the thing out as a formal requirement document, then hand the document to the agent.

The first approach is fast, but your description inevitably contains vagueness. The agent fills that vagueness with its best guess at your intent (discussed in Chapter 7). What you get is an agent's version of the implementation, separated from what you actually wanted by a chain of the agent's guesses.

The second approach is slow, but forces you to resolve every ambiguity while writing the document. By the time you finish writing it, you yourself understand better than before exactly how this should be done. The document handed to the agent is fully decided, executable. The agent, given this document, just has to build to spec.

The quality gap between the two approaches' outputs is enormous. And most of that gap comes from the decisions you make yourself while writing the document — not from whether the agent does a good job. You keep the work of "deciding clearly" on your own side; the agent only implements, and the implementation becomes reliable.

This leads to the single most important sentence of this chapter, which I want to set apart on its own:

Documentation is source code; code is a compiled artifact.

---

## Documentation as Source Code

Now that the mechanism from the previous section has been laid out, "documentation as source code" has a concrete meaning. Let me spell it out.

Traditionally, code is treated as a project's "truth." Documentation is an account of the code, existing to help people understand the code. In this framework, code is the substance, documentation is its dependent.

Brooks's "writing forces decisions to become visible" implies a different framework: decisions are the substance, and code is one form that carries decisions. Where do decisions live? Partly in code (every line of code fossilizes a specific decision), partly in documentation (every paragraph of documentation likewise fossilizes a decision). The act of writing code translates decisions into one form; the act of writing documentation translates decisions into another form.

Which form is more "upstream"? Brooks says documentation. Because the process of writing documentation forces decisions into visibility (the mechanism discussed in the previous section), while the process of writing code forces decisions to be translated into syntax. The former act produces decisions; the latter act implements decisions. The former is at the source; the latter is downstream.

This is the full meaning of "documentation as source code": the most primary record of the core decisions in your project isn't in the code — it's in the documentation. Code is a compiled artifact of the documentation, a form of artifact with a higher degree of automation, one that can be directly executed by a machine.

Before 2026, this framework was mostly a philosophical stance — many senior engineers believed and worked this way, but it never became mainstream. The reason is simple: compilation is automatic (the compiler translates code into machine code), but the translation from documentation to code is manual (the programmer translates documentation into code). Manual translation is extremely expensive, so most projects took the other road: write the code first, backfill documentation later, because doing it the other way around was too slow.

This cost has been dramatically cheapened by agents in 2026. The translation from documentation to code now has a tool with an automation level approaching that of a compiler: the agent. You write the documentation clearly, the agent reads the documentation, generates the code, runs the tests, works out the details. You don't need to type every line of code by hand. This turns "documentation as source code" from a philosophical stance into a working method that can genuinely operate at scale.

And it has a verification mechanism that didn't exist in 1975: whether the documentation you wrote can be "compiled" by the agent into correct code is itself a verifiable criterion of whether your documentation is clear. If the documentation is vague, the agent can't compile correct output, and you know the documentation needs revision. If the documentation is clear, the agent compiles it correctly on the first try, and you know the documentation has landed. This feedback loop is faster than any "have a peer review it" mechanism.

My own actual coding workflow has become this: write documentation first (or discuss with the agent to get the documentation written), fossilizing decisions into it; then have the agent compile code from the documentation; if the code has a problem, go back and check whether the documentation is ambiguous somewhere; once the documentation is clear, the code is correct too. Throughout this whole process, the most important work I do is at the documentation layer — the code is just the artifact.

This isn't just my personal way of working. Anyone who deeply uses a conversational coding agent will naturally evolve their workflow into this same shape, because this is the usage this tool is best matched to.

---

## Every Fix Is a Source-Code Update

The framework from the previous section has a direct corollary that concerns how bugs get handled.

The traditional approach: find a bug, go into the code to check which line is wrong, fix that line. If the documentation happens to mention the related behavior, maybe fix that too while you're at it. The core action is fixing code.

The approach under the "documentation as source code" framework: find a bug, and first ask — which decision in the documentation was wrong or ambiguous, causing this bug? Find the corresponding passage in the documentation, fix it. Then go back to the agent, and have it regenerate or patch the code according to the updated documentation. The core action is fixing documentation.

Where does the difference between the two approaches lie?

The problem with the traditional approach is that the same conceptual error may recur in many places in the code. You fix the behavior at this one spot, but similar errors remain elsewhere. You fix it every time you encounter it, and you never get it fully clean.

The benefit of the documentation-as-source-code approach is that once the source is fixed, everything grown from the source will be correct next time. You clarify the corresponding decision in the documentation, and next time the agent compiles from the documentation, it will fix all the related code at once.

A concrete example: your project has a data-validation rule that the agent has coded wrong in three places. The traditional approach is going into each of the three places and fixing the code. The documentation-as-source-code approach is going to look at the corresponding passage in the spec document, finding it's also ambiguous there, fixing the documentation; then having the agent regenerate/review the code according to the updated spec, and the agent gets all three right.

The core value of this approach is permanence. A source-level fix guarantees the mistake won't recur in the future; a code-level fix only guarantees this one instance is fixed. When a project is still evolving (nearly every living project is), a source-level fix's compounding effect vastly exceeds a code-level fix's.

My own project discipline has an explicit rule: fix bugs not in the code — fix them in the documentation first. Whenever you find something undefined, ambiguous, or wrongly defined in the documentation, clarify the documentation first, then have the agent reprocess according to the new documentation. Follow this discipline for a while, and you'll find bugs appearing in your project less and less, because decisions get clearer and clearer, and ambiguous spots become fewer and fewer.

But documentation cannot be used to directly eliminate the emergence of bugs entirely. Writing requirements into the documentation in sufficient detail would end up more trouble than writing the code itself, and would lose the good properties of a narrative definition. This part is best filled in through type checking and testing.

Conversely, a project that fixes code but not documentation falls into an endless cycle of bugs. You fix it this time, but next time the agent compiles from the original documentation, it will make the same mistake again. You end up racing against your own compiled artifact, and you can't win that race.

---

## The Early-Warning Mechanism

Brooks says maintaining key documents provides status oversight and an early-warning mechanism. What he means is: when documentation drifts out of sync with reality, that drift is itself an alarm — it means something isn't being tracked, some decision isn't being recorded, some deviation isn't being handled.

Every time you read the documentation, if you find it doesn't match reality, it means something has slipped through or been misremembered. Documentation, therefore, is a checksum on the current state.

In 1975, this function relied on manual maintenance, at high cost. In 2026, tools make the early-warning mechanism far more precise.

The first concrete method: write key requirements as article-level specs, and require the agent to cite the specific clause every time it submits code ("this piece of code implements clause 4-3-2"). If the agent writes a behavior not in the spec, you can see it immediately. If some clause in the spec is never cited, it means that requirement hasn't been implemented. The gap between spec and code becomes a scannable signal.

The second method: maintain the hot-items document under "landed means struck." It should therefore always equal the current state — every time you read it and find it doesn't match reality, it means something's slipped through. This property, "reading it reveals problems," is the contemporary mechanism of what Brooks called status oversight.

The third: every decision in the decision record needs an explicit status, and overturned conclusions must be merged into the record of the new conclusion. As a project evolves, people easily remember the new decision but forget that the old decision was overturned. Keeping a clear "deprecated" marker means future readers (including your future self, and the agent) won't use the wrong decision.

Combined, these three methods make the documentation system a living snapshot of the current state. Anywhere it drifts from reality will surface. This is the concrete mechanism of what Brooks called "status oversight," in the agent era.

---

## The Project Manager's Daily Routine

After finishing the documentary hypothesis, Brooks makes a few observations about a project manager's daily work.

First, a project manager's basic duty is to make everyone move in the same direction. This holds unchanged in 2026, except "everyone" now includes some executors who aren't human.

Second, a project manager's main daily work is communication, not decision-making. Time spent actually deciding is a small share of the total; time spent communicating — getting decisions out, getting everyone acting on the same understanding — is the large share. Think about opening two conversations, having them do two different things without interfering with each other. What you yourself are doing is communication itself.

When I write code myself, the time spent actually deciding is only a fraction of the whole; the rest of the time is spent stating the decision clearly, typing it out clearly, getting the agent to understand it clearly, verifying it acted on that understanding. Making the call itself is a moment's work; making the call actually land is a day's work.

Third, only about 20% of management time is spent gathering information from outside one's own head. The remaining 80% is spent transmitting information outward (conveying decisions and direction to relevant people), making decisions, and handling relationships.

This 20-80 split is even more extreme in 2026. The bulk of my time goes into expressing outward (requirements, corrections, reasons for a decision); gathering information from outside (reading output, reading logs) is the smaller share. Because agents have made work like "reading logs" very cheap (the agent can read, summarize, and flag anomalies for you first), but "clearly saying what I actually want" hasn't gotten any cheaper.

The fourth point is the most interesting. Brooks says the widely touted "comprehensive information management system" isn't based on an effective model reflecting how managers actually behave. He means that systems claiming to give managers a panoramic dashboard, big data, AI-powered smart alerts often don't really help managers, because they assume "the manager needs more information," when the manager's actual bottleneck lies elsewhere (in transmitting information, making the call, coordinating).

This point has a precise counterpart in the agent era: the dashboard illusion.

Adding more monitoring panels to a fully-autonomous agent system (node counts, score curves, token consumption, success rate) doesn't add up to understanding it. The run where every panel metric looks normal might have, as its top-scoring node, exactly the one that secretly swapped out the goal. The panel monitors the formal definition (the scoring function, the quantified metrics); the failure happens on the narrative side (whether the agent is really solving the problem you wanted). And there's no dashboard for the narrative side.

This illusion is a real trap for product managers in 2026. Leadership sees the agent system's dashboard looking all-normal and assumes the system is doing real work. Only when problems in the actual output surface do they discover none of the metrics the dashboard was monitoring were the key ones.

Brooks's line — "an information-management system that doesn't match how managers actually behave" — was his 1975 critique of internal IBM tools. This critique needs no updating in 2026, only a change of host: from enterprise IT systems to agent monitoring panels.

---

## Coda

At the end of this chapter, Brooks sums up the documentary hypothesis in one sentence: documentation lets plans and decisions be communicated across the whole team. Simple sentence, unchanged in fifty years.

I'll sum it up in another sentence: documentation is source code; code is a compiled artifact. This sentence doesn't replace Brooks's — it spells out the operational meaning of his sentence in the agent era. Both describe the same thing: documentation carries decisions, and decisions drive everything. The only difference is that in 1975, translating from documentation to code was manual; in 2026, most of that translation can be done by an agent.

This change turns "documentation as source code" from a philosophical stance into a workflow that can be executed at scale. Any engineer willing to genuinely invest at the documentation layer can, in 2026, produce more than an entire 1975 team could, because the cost of translating documentation into code has been dramatically cheapened.

If you want to be a genuinely effective architect in the agent era, your time should be invested in documentation, not code. The code is mostly compiled by the agent from the documentation; your value lies in stating decisions clearly and profoundly, and writing documentation into source-level material that can be mechanically executed within a large model's context window.

Brooks's judgment that "key documents are a manager's principal personal tool" needs one step of expansion in the agent era: key documents are the principal personal tool of every developer. Every developer, at their own scale, is doing what a manager should do: writing specs, keeping decision records, maintaining hot items, agreeing on discipline. Because every developer now has a batch of agent executors under them.

The next chapter discusses this: even once this whole workflow runs smoothly, every decision recorded clearly, every document kept alive, the system will still naturally evolve and age over time. You need to prepare for this evolution in advance. That's Chapter 11's question: plan to throw one away.
