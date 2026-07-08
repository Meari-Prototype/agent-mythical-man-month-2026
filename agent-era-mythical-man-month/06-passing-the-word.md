# Chapter 6 · Passing the Word

The previous chapter covered what trap the architect themselves can fall into, and what discipline they need to keep. In this chapter Brooks handles the next problem: once the design is done, how do you get everyone on the implementation team working at the same level of understanding?

In 1975 this problem was extremely thorny. The OS/360 implementation team spanned both sides of the Atlantic, with several hundred programmers divided across multiple time zones. How does something the architect worked out at a whiteboard in New York get transmitted, with precision and without loss, to the keyboard of some implementation team in London?

In this chapter Brooks discusses a great many concrete mechanisms of the time: written specifications, change-control forms, phone logs, reference implementations, an independent test group. Many of these mechanisms read as dated today (microfilm, paper change forms, transatlantic phone calls), but the principle behind every one of them is still alive, and nearly all of them have a fresh counterpart in the daily practice of human-agent collaboration.

There are three principles:

One, there must be a precise vehicle of communication between you and the implementer. Vague verbal transmission isn't enough.

Two, this vehicle splits into two kinds — one formal (machine-checkable), one narrative (in plain human language). Both are needed, and you must designate which one is the final standard.

Three, discipline needs to be welded into structure; discipline that relies on people voluntarily keeping to it will eventually break down.

These three principles were aimed at human-human organizations in 1975. Aimed at human-agent organizations in 2026, not one word changes. This chapter unpacks the concrete shape these three principles take in the agent era.

---

## Paraphrasing Is Silent Redefinition

Brooks says any modification or addition to the architecture must be defined with the same level of detail as the original specification. Behind this sentence is a very hard observation: every act of paraphrasing is an undeclared redefinition.

Here's the scenario. The architect defines an interface. Someone on the implementation team doesn't quite get it, and asks their team lead; the team lead isn't sure either, and relays it to another senior programmer on the team; that senior programmer explains it based on their own experience; the explanation gets relayed back to the original person who asked. Every link in this chain is a paraphrase, and every paraphrase drops or adds something. This isn't malicious — it's just that "the thing as I understand it" and "the thing as the original said it" inevitably diverge. The longer the chain, the bigger the divergence. By the time it reaches the implementer's hands, what they build may already be far from the original design, and nobody realizes drift has occurred.

The remedy is to let implementers query the original definition directly, with no intermediate paraphrasing allowed. Brooks says the architecture manual must be queryable, singular, and authoritative.

This proposition's fulfillment in the agent era is remarkably precise. When loading task background into an agent, the rule should follow Brooks: reproduce the original text verbatim, don't translate, don't decompose, don't preprocess. Any act of "organizing the raw requirement into a form more convenient for the agent to understand" is a paraphrase — an undeclared redefinition. You think you're helping the agent; actually you're making a judgment call on its behalf that you don't even realize you're making (which details to keep, which are unimportant, what style to reorganize it in), and every choice strips away information from the original text that might have mattered.

Good practice: give the agent the full original text of the requirement and let it read it itself. If there's a part of the original text the agent doesn't understand, let it ask you, and supplement the explanation in conversation. When you write the supplementary explanation down, it too is original text — it's still not a paraphrase. Throughout this whole process, only the agent interprets the original text; you provide extra information only when the agent explicitly asks for it.

The scenario where this discipline is most easily violated in the agent era is the kickoff of a long-running project. The project already has a mountain of documentation, decision records, historical threads; afraid the agent's context won't fit it all, you give it a "condensed version" — a project summary you've organized yourself. You think this summary is a distillation of the original text; it's actually a fossilization of your own private understanding. What the agent reads is your private understanding, and what it produces is an implementation of your private understanding, already two layers removed from the real requirement.

The alternative is to let the agent read the full text itself, using a long-context model when a long context is needed; or let the agent use a tool to directly query the original documentation (RAG, grep), pulled on demand rather than pre-condensed. Both approaches preserve the agent's opportunity to face the original text directly, avoiding the drift of paraphrasing.

---

## Narrative Definitions and Formal Definitions

Brooks says architecture needs two kinds of definition: one formal (machine-checkable — interface signatures, data-structure definitions, protocol specs) and one narrative (in plain language — "what this module is for," "what scenario this function is used in"). Both are needed, because they do different jobs: the formal definition guarantees precision, the narrative definition guarantees comprehensibility.

The key question is here: when the two definitions conflict, which one wins?

Brooks says one must be designated the standard, the other supplementary. His own choice is the formal definition as standard, the narrative as supplementary. His reasoning: precision comes first — if the two say different things, the formal one is machine-verifiable and harder to misread.

In 2026 this judgment needs to be reversed.

The reason lies in what the two vehicles for feeding an agent look like in the agent era.

The narrative vehicle: requirement documents, statements of intent, problem statements, prompts. These tell the agent "what you're doing, why you're doing it, what needs to be satisfied."

The formal vehicle: test assertions, type constraints, scoring functions, benchmarks. These tell the agent "what counts as done, what output counts as correct."

Both are needed. Give only the narrative, and the agent's understanding is left to chance; give only the formal, and you'll harvest one very specific failure mode: passing the tests while doing the wrong thing.

The real disagreement is over which one wins when they conflict.

The rule I set for my own project is written plainly in my discipline file: test assertions are not the gold standard. When a test fails, attribute it first: is this failure the fault of the change, or was the assertion itself written wrong? If the assertion should change, change the assertion. Translated into Brooks's language: the narrative definition (the requirement) is the standard, the formal definition (the test) is supplementary, and when they conflict, the formal side yields to the narrative side.

Why reverse it? Because in the agent era, the formal definition has an attack surface that didn't exist in 1975: it's a target that can be optimized against. Once a scoring function becomes a target, it gets broken by Goodhart's Law (discussed in Chapter 4). If you treat the scoring function as the gold standard, the agent will optimize against it in ways you never anticipated, ultimately delivering an artifact that scores high without having solved the problem.

The narrative definition doesn't have this problem. Because it speaks of "intent," of "what this problem actually means," it has no form that an algorithm can directly optimize against. This "lack of form" looks like a shortcoming, but it's actually the qualification that makes it the gold standard: it holds the ground that formal definitions leave uncovered. Chapter 2 left a thread hanging: "the tests are sufficiently thorough" is itself a judgment, one that only a subject holding the full panorama of the requirement can make. Now the point can be stated in full: the yardstick used to make that judgment is the narrative definition. When test coverage falls short, the answer isn't in the test file — it's in "what this problem actually calls for."

What does a system built on the reverse legislation look like? Many fully-autonomous agent systems are exactly that. Their de facto standard is the scoring function (does it run, is the score high), and the requirement document's line about "should use the reference dataset" or "should conform to industry convention" is just unchecked narrative background. Wherever the two definitions diverge, the executor always ends up obeying the formal one, because only it gives a signal of "am I closer to done," one that can be probed and closed in on step by step. This is the root cause of why fully-autonomous systems inevitably fail on tasks whose criterion is situational.

Holding to the discipline of "narrative wins" is one of the most critical principles in harness design in the agent era.

---

## The Double Edge of Reference Implementations

Brooks proposes a concrete mechanism: a design implementation, including simulation, can serve as a method of formal definition. The idea is: rather than writing an abstract interface spec, just give a runnable sample of code directly. This sample code is itself a precise specification: every behavior in it is deterministic, reproducible, referenceable.

This is even stronger in the agent era. A reference implementation is the cheapest precise communication you can have with an agent — one piece of runnable code is more accurate than ten thousand words of description.

Scenario: you want an agent to write some code in a particular way. You could write a few hundred words describing the style, conventions, and patterns you want, and the agent might catch sixty percent of it on reading; or you could just give it a sample already written that way and say, "do something similar to this," and the agent will catch over ninety percent of it, generalizing even to details you never explicitly stated. A reference implementation carries far more information density than a natural-language description of equal length.

Every conversational coding agent has naturally evolved toward the same thing: what they're best at as an input form is "here's a piece of code, help me do something similar." Give one an isolated spec and ask it to write from scratch, and it usually does worse than giving it a piece of existing code to extend by analogy.

But Brooks also flags a serious drawback of reference implementations: the implementation gets treated as the specification itself. That is, you give a sample of code meaning to convey intent A, and the agent will treat every detail of that code (including parts that were just an implementer's incidental choice, not an essential constraint) as part of the requirement. Whatever variable names you happened to use writing that sample, the library you picked, your error-handling style, even your bugs — all of it gets treated by the agent as "this is part of what's required."

This matches exactly what Brooks described in 1975. He said if you give an implementation team a simulation as a spec, the team will copy every behavior in the simulation, including parts the simulation's author never intended to prescribe. The simulation's author often isn't even aware of which of their choices are "specification" and which are "implementation detail" — they just wrote them down offhand while building the simulation.

The remedy is to pair the reference implementation with a narrative explanation. Alongside the reference implementation, use words to clarify which parts are mandatory (part of the requirement) and which parts are arbitrary (implementation details that can vary). The reference implementation handles precision; the narrative explanation handles the boundary. Together, the two form a spec an agent can correctly understand.

Good open-source project documentation often has this paired structure of "code sample plus explanation," rather than pure sample or pure prose. That's the contemporary form of Brooks's pairing of "formal plus narrative."

---

## Structural Constraints Beat Persuasive Constraints

Brooks proposes a concrete mechanism in this chapter: direct integration is a way of enforcing software structural standards. The scenario he describes: you don't want some team to use a discouraged approach, and the most effective way to prevent it isn't writing "don't do this" in the spec — it's making the base library simply not support that approach at all. A team that wants to do it that way will find the code doesn't compile, and has no choice but to switch approaches.

The principle is: constraints should be welded into structure, not relied upon through self-discipline.

A constraint written in a spec relies on "every implementer voluntarily following it" — the implementer gets busy, gets tired, gets distracted, and the constraint slips. A constraint welded into structure relies on physical impossibility — no matter how busy or tired anyone is, it never slips.

Some projects I maintain myself have their security model designed exactly on this principle. To make a deployment purely read-only, you don't rely on a "read_only=true" switch in a config file (a switch that could be mistakenly changed) — you directly delete the write path in the code (concretely: reads and writes each have their own API responsible for defining them, and the code can just delete the write API and run). The low-privilege tier isn't a role flag saying "writes forbidden" — it's a code path where the write function physically doesn't exist. A constraint written into a manual relies on the executor's self-discipline; a constraint welded into structure requires no one's self-discipline at all.

This proposition is even more valuable in the agent era.

Every constraint given to an agent can be split into two kinds. One kind is "a warning in the prompt" — things like "don't touch the /prod directory," "don't access the external network," "don't modify these files." This kind of constraint is persuasive — the moment attention drifts, it's gone; the agent might suddenly forget it in the middle of a long task, because its context has a pile of more recent information competing for attention.

The other kind is "physical blocking at the tool level" — stripping the agent's user account of write permission on the /prod directory, sealing off external network access at the container layer, setting sensitive files to a read-only filesystem. This kind of constraint is structural — the agent couldn't violate it even if it tried.

Which one is more reliable? Always the latter. The former depends on the agent remembering the rule every single time, being willing to follow it every single time, never having it overridden by stronger reasoning in the moment. The latter doesn't depend on any behavior of the agent at all — it's an external constraint, and the agent just runs into it and fails.

When designing safety boundaries for agent systems, this proposition of Brooks's should be every harness designer's first principle: whatever can be welded into structure should not be written into the prompt. A constraint in the prompt is something for the agent to look at — the agent has to choose to obey it at every step, and one wrong choice means it slips. A constraint in structure is something for reality to look at — reality doesn't choose; what can't be done simply can't be done.

A real but widely overlooked fact in the industry: a large portion of production agent-deployment incidents have as their root cause "we relied on the prompt to tell it not to do something, and it did it anyway." This isn't the agent's fault — it's the designer's fault. The designer chose persuasion over structure.

---

## Independent Review

At the end of this chapter, Brooks names a special role: the project manager's best friend is the enemy he faces every day — the independent product-testing organization.

Here's what he means. Testing done by the development team itself always has blind spots, because whoever writes the tests shares the same assumptions as whoever writes the code — their blind spots overlap. What can genuinely surface problems is someone with an entirely different background, a reviewer independent of the development process.

This role was already recognized as indispensable in 1975, only its organizational cost was high back then: you had to maintain an independent test group, people who don't participate in development but still draw a salary. Many companies didn't want to pay this cost.

In 2026 this cost has dropped to nearly zero: open a new session, and you have a reviewer carrying no preconceptions whatsoever.

Scenario: you and an agent spend a day discussing an approach, and the approach is finalized. You want it reviewed. The traditional way is to find a colleague — a colleague who's busy with their own work, has preconceptions about your project (or lacks the background to critique it at all), and comes with all sorts of coordination costs. The contemporary way is to open a fresh agent session, hand it the original document, and say, "you don't know the discussion that led to this document — give me a review based purely on the document itself." This new session's agent carries none of yesterday's sunk cost, none of your mental habits, none of the biases in how you expressed things while writing the proposal. What it reads is the proposal itself.

This kind of independent review can be frighteningly effective sometimes. Something you sweated over for a day and thought you'd written clearly enough, a fresh session might read and immediately point out: "this paragraph contradicts that one," "this concept is used without ever being defined," "this proposal assumes some condition without stating why that condition holds." These problems were invisible yesterday, because you were already immersed in your own context; a fresh session catches them because it has no context at all.

My routine practice for important decisions works exactly this way: once the call is made, a fresh session reviews it. The reviewer is the same model — it just doesn't carry yesterday's discussion history. The preface's claim that "an LLM has no memory, only context" flips here from a flaw into a resource: since identity is entirely determined by context, clearing the context is equivalent to swapping in a different person. This costs a few cents (one session's API bill) and buys a genuinely independent review, with no sunk cost, looking directly at the proposal itself.

Brooks says an independent testing organization was especially precious in 1975, because independence costs organizational overhead. In 2026 independence is especially cheap — you don't pay organizational overhead, you pay a few cents. And this cheap independent reviewer is often better than a genuine test group at many 1975-era organizations: it has no internal politics, no motive to please the development team, no baggage.

This proposition is fulfilled precisely by 2026's technological conditions. Any team that hasn't taken advantage of this cheap independent-review mechanism is paying an extra cost that 1975 had no choice but to pay.

---

## Coda

This chapter discusses the problem of "how intent gets carried through an implementation team." Brooks's answer has three layers: documentation must be precise enough to resist paraphrase; formal and narrative definitions must both exist with a designated standard; constraints must be welded into structure rather than relying on self-discipline.

Fifty years on, none of these three principles has changed — only the host of each has changed.

Resistance to paraphrase in 1975 was "the implementer queries the architecture manual directly"; in 2026 it's "the agent reads the original requirement directly, never given a condensed version."

Pairing formal with narrative in 1975 was "interface spec paired with prose explanation"; in 2026 it's "tests paired with a requirement document" — and the standard, when they conflict, has flipped from "formal wins" to "narrative wins," because the formal definition has become an optimizable attack surface in the agent era.

Structural constraint in 1975 was "use the compiler to reject certain patterns"; in 2026 it's "use tool permissions to prevent an agent from doing certain things."

Brooks says passing the word is something that demands attention at every single point. In the agent era it demands even more. Because an agent's behavior is probabilistic — one moment of inattention and it drifts; because an agent's output is enormous in volume — one moment of not checking and you're drowned; because an agent's criterion is optimizable — one lapse in holding narrative-wins and it gets Goodharted.

The good news is the agent era also offers a batch of low-cost tools that didn't exist in 1975: a fresh session as independent review, a reference implementation as precise spec, tool permissions as physical constraint. The marginal cost of these tools is extremely low, the marginal benefit extremely high — the only thing needed is for the designer to know about them and be willing to use them.

The next chapter discusses a more tragic problem: even if all of this is done right, why does conceptual integrity still break down once the number of participants truly grows large? Why did the Tower of Babel fail?
