# Chapter 17 · "No Silver Bullet" Refired

Brooks added this chapter for the twentieth-anniversary edition in 1995. Ten years after the original "No Silver Bullet," he decided to conduct a self-assessment: does that 1986 claim still hold, a decade later?

A lot happened in those ten years. Object-oriented programming went from an academic niche to industry mainstream; CASE tools (Computer-Aided Software Engineering) went through a complete hype-and-bust cycle; fourth-generation languages promised "no more coding," then largely died out; the expert-systems wave receded, and AI entered its first winter; formal methods took root in a few specific domains but never went mainstream.

In this chapter Brooks says: the situation hasn't changed, and the essence of the bullet (the 1986 analytical framework) still holds. In 1995, against a decade of noise from object orientation, CASE tools, and fourth-generation languages, he re-examined the record and declared the framework unmoved.

Thirty years later today, we need to do the same re-examination, with agents as the protagonist. The conclusion is the same: the situation hasn't changed. What this chapter does is apply Brooks's 1995 re-examination method to 2026. For every new wave of technology claiming to be a silver bullet, use the essential-vs-accidental-difficulty framework to see which layer it actually attacks, and then judge whether it's a silver bullet.

Forty years on, Brooks's framework has not been overturned. Every generation of technology thought likely to replace it (structured programming, object orientation, expert systems, and now fully-autonomous agents) has, in the end, been absorbed by it as just one more sharp instrument for eliminating accidental complexity, while the fundamental difficulty remains exactly where it was.

---

## 1986 to 1995: Brooks's Decade of Re-examination

Most of Brooks's 1995 chapter reviews the batch of "candidate silver bullets" he discussed in 1986, checking a decade later which ones delivered and which didn't. Let me quickly run through his judgments.

Object-oriented programming. Brooks was relatively optimistic about OO in 1986, thinking it might bring an order-of-magnitude improvement. A decade later he revises: OO delivers real improvement, but not order-of-magnitude. It improved accidental difficulty (packaging data and operations together, sharing implementation through inheritance, reducing conditional branches through polymorphism), without touching essential difficulty. By 1995, OO had fully spread (Java, C++, C# all became mainstream), but the industry never observed a gap like "OO projects have ten times the productivity of procedural ones." OO was an ordinary wave of technical improvement, not a silver bullet.

CASE tools. In the years before 1986, CASE (a complete suite of software for aided analysis, design, and coding) was the industry's next treasure. By 1995 it was already busting: heavy investment, difficult in actual use, high switching cost, unable to deliver the promised efficiency. Brooks says CASE never delivered on its silver-bullet promise, and its very path had a problem: it put its weight on aiding expression, not aiding judgment.

Fourth-generation languages. Claimed to program an order of magnitude more efficiently than third-generation high-level languages. By 1995 basically extinct; most concrete products in the 4GL space failed to survive. Why? Brooks says because fourth-generation languages attack the expression layer, and software's key difficulty isn't in the expression layer.

Expert systems. Great hopes pinned on them in 1986, contracting by 1995 after AI's first winter. Brooks says expert systems' value was real in specific domains (medical diagnosis, equipment fault-finding, tax consulting), but they never became a general programming tool, because general programming needs general judgment, and an expert system's rule base can only cover a specific domain.

Formal methods. Niche and promising in 1986. By 1995, taking root in safety-critical domains (aerospace, nuclear power), but never spreading widely. Brooks says this path's value was confirmed, but its domain of applicability was limited.

Brooks's overall verdict in 1995: none of the candidate silver bullets of that decade delivered on the promise of "order-of-magnitude improvement," and analyzed after the fact with the essential-vs-accidental-difficulty framework, every one of them can be explained as to why it failed to deliver. What they all attacked was accidental difficulty; essential difficulty was never touched.

The framework won. It won again in 1995.

---

## The 2026 Re-examination

Now it's our turn. In the thirty years from 1995 to 2026, another wave of candidate silver bullets has appeared. Let's look at them with the same framework.

Agile methods (Scrum, XP, Kanban, etc.). Spread from the late 1990s through the 2010s. Their promise: through better organizational forms, shorter iteration cycles, tighter user feedback, software development gets faster and more accurate.

Thirty years later, the report card: agile brought real improvement, especially systematizing the two principles Brooks discussed — "plan to throw one away" and "use rapid prototyping to refine requirements." But no order-of-magnitude improvement. What agile improves is the accidental difficulty of "how to organize work," pushing work forward more effectively through better process management. It never touches the essential difficulty of "what work needs to be done." So agile is a valuable methodological improvement, not a silver bullet.

Continuous integration and continuous delivery (CI/CD). Matured in the 2000s, spread in the 2010s. Its promise: eliminate a huge amount of manual work through an automated build-test-deploy chain.

Thirty years later, the report card: CI/CD is a foundational-level improvement to software engineering, used in almost every serious project. It eliminated a huge amount of accidental difficulty: manual testing, manual packaging, manual deployment, manual regression checking. But it never touched essential difficulty. Another valuable technical improvement, not a silver bullet.

Cloud computing. Rose in the 2000s, spread in the 2010s. Its promise: eliminate the burden of building your own infrastructure by using compute resources on demand.

Thirty years later, the report card: delivered on its promise, dramatically cheapening the accidental difficulty of "operations." Never touched essential difficulty. Valuable, not a silver bullet.

Microservices. Mainstream in the 2010s. Its promise: make complexity more manageable by breaking a big system into multiple independent services.

Thirty years later, the report card: microservices delivered on its promise in some scenarios, and actually increased complexity in others. In essence it just swaps "the complexity of a single process" for "the complexity of multiple processes" — it doesn't reduce total complexity. Valuable, not a silver bullet.

Thirty years later, this whole wave of technology has failed to win the silver-bullet crown. Every one genuinely cheapened accidental difficulty; none touched essential difficulty. Brooks's 1995 framework wins again, thirty years on.

---

## Candidate Silver Bullets of the Agent Era

Now it's time for the wave this book is here to deal with: large language models, coding agents, multi-agent systems, MCP, autonomous agents — all from 2020 onward. This wave is hotter than any before it, and every single one arrives with the posture of "this is the silver bullet." Let's look at them with the same framework.

Large language models as coding assistants (Copilot, Claude, GPT, etc.). Promise: let the machine write code, dramatically raising programmer productivity.

Report card now: delivered on its promise. Dramatically lowered the cost of writing code. But writing code is itself part of the accidental difficulty — it doesn't involve the essential judgment of "what code should be written." So LLM coding assistants are an extremely successful eliminator of accidental difficulty, but by Brooks's definition, they never touch essential difficulty. Valuable, not a silver bullet.

Conversational coding agents (Claude Code, Cursor, Aider, Codex, etc.). Promise: by having the agent take on the full loop from understanding requirements to implementing code, the programmer moves from "the one typing" to "reviewer and commander."

Report card now: also delivered on its promise, and more thoroughly than a plain coding assistant. It cheapens more steps on the accidental-difficulty side — not just typing, but also reading code, looking up documentation, running tests, fixing errors. These make up the vast majority of day-to-day software development work. But it's still not a silver bullet. Judgment (deciding what to say, whether to do it this way, whether an approach is right) still has to be done by a human — essential difficulty is untouched. It's an extremely successful eliminator of accidental difficulty, and currently the technology closest to "taking over all accidental difficulty." But it does nothing whatsoever to essential difficulty.

Fully-autonomous agent systems (AI scientist, autonomous research agents, agent operating systems, etc.). Promise: by having the agent autonomously complete an entire task (from requirement to implementation to acceptance), the role of programmer gets fully outsourced to the machine.

Report card now: never delivered on its promise. This class of system can work in a domain where the criterion is idempotent, the task is clearly defined, and the solution space has already been trodden flat by humans — outside this domain it collapses. Earlier chapters have repeatedly analyzed the mechanism of its collapse: nobody holds the criterion, purpose has no subject, conceptual integrity is reduced to zero, the scoring loop gets broken by Goodhart's Law, errors never accumulate as lessons. The root of every one of these collapse mechanisms lies at the essential-difficulty layer. Trying to eliminate the things that require judgment is exactly trying to eliminate software's essential difficulty, and by Brooks's 1986 analysis, that cannot be done. So the fully-autonomous systems the industry is currently pursuing eagerly are not a silver bullet, and they're the most direct, most systematic attempt in thirty years to run straight into this claim.

That said, I do want to say here that this doesn't mean I think fully-autonomous systems or harnesses shouldn't keep being developed (even though I seem to have been railing against them relentlessly up to this point). In fact, it's precisely because these frameworks exist that my own coding and writing have gone far more smoothly than before, letting me try things I wouldn't have dared attempt in the past — like moving from Python to JS and then to a TS stack. What I loathe, or criticize, is a framework that locks down your freedom (a direct callout: models after Opus 4.6 not returning, storing, or displaying their chain of thought in Claude Code — this makes debugging problems incredibly difficult for me). Imagine if Codex only let you use the /goal command, forced every run to last at least 30 minutes, and always launched a dozen-plus subagents on its own initiative regardless. Allowed versus only-allowed is exactly the difference between a white box and a black box.

MCP and tool use (Model Context Protocol and related standards). Promise: by giving the agent an extensible tool interface, it can do more and more things.

Report card now: expands the agent's domain of capability, from "can only edit code" to "can operate all kinds of systems." But tool use itself is an expansion on the accidental-difficulty side. It lets the agent do more kinds of work, but within each kind of work, the same old problems remain (criterion, purpose, conceptual integrity). Valuable, not a silver bullet.

Multi-agent systems (AutoGen, CrewAI, etc.). Promise: by dividing labor and collaborating across multiple agents, handle complex tasks a single agent can't.

Report card now: genuinely valuable in some scenarios (information gathering, format conversion, independent review), and actually increases cost in most scenarios (the subagent communication overhead discussed in Chapter 2). In essence it reintroduces Brooks's Tower of Babel problem into the agent ecosystem: moving the risk of communication breakdown from "multi-person organizations" to "multi-agent organizations." Valuable in a limited set of scenarios, not a silver bullet.

Five waves of contemporary technology, five "not a silver bullet"s. Every one has genuine value (on the accidental-difficulty side); every one leaves essential difficulty untouched. Brooks's 1986 framework is still a precise blade, forty years on.

---

## Does a Silver Bullet Exist?

Brooks's 1995 essay is titled "'No Silver Bullet' Refired," but in this chapter he directly answers a question: is there anything close to a silver bullet?

His answer isn't on the technology side — it's on the procurement-strategy side: buying ready-made software outright is orders of magnitude cheaper than developing it yourself. Brooks already said this in 1986 (discussed in Chapter 16), and in 1995 he re-emphasizes it, backed by a decade of explosive growth in the packaged-software market. Buying software doesn't solve essential difficulty, but it reduces the essential difficulty that lands on your project, because the part you don't build isn't your essential difficulty to bear.

This is a clever line of thinking. It doesn't eliminate essential difficulty through technological progress — it evades essential difficulty through an organizational decision. Evasion isn't the same as elimination, but in a real project the effect is roughly the same.

What's the contemporary form of this line of thinking, thirty years later? Buying model capability. You don't train your own model — you call an API. You don't build your own complete agent system — you use an open-source framework (or an app the model company itself produces) plus a hosted service. This "buy, don't build" strategy is cheaper in 2026 than it has ever been — most core capability can be paid for by the API call.

But this line of thinking has the same essential-difficulty ceiling: what you buy is general capability. You cannot buy judgment about the problem you actually face. Your specific situation, your specific criterion, your specific purpose cannot be understood by an outside provider. Buying software can evade part of the essential difficulty (the part you don't build) — it can't eliminate what's left. What's left still needs a human present, doing the judging.

Brooks's 1995 passage on "does a silver bullet exist" is actually a bit ironic. The "silver bullet" he names is a procurement strategy, and a procurement strategy isn't a silver bullet in the technological sense. It doesn't have the property of "one bullet resolves the whole problem" — it's just "outsourcing part of the problem for someone else to do." This doesn't contradict the 1986 claim — if anything, it supplements it.

Forty years later, we can add one clause to this supplement: a procurement strategy is effective against accidental difficulty; against essential difficulty, it can only evade, not eliminate. So it still isn't a silver bullet in the true sense. If the essential difficulty remaining in your project requires judgment, you still need a human present to do it.

---

## New Variants of Essential Difficulty in the Agent Era

The four essential difficulties Brooks drew in 1986 have grown new concrete forms in the agent era. The previous chapter went through them one by one (complexity net-increasing, the conformity difficulty of unknown conventions deepening, changeability intensifying, an agent's internal reasoning being invisible). Here I'll discuss one more concrete variant of essential difficulty, new to the agent era, that existed in neither 1986 nor 1995 — one worth stating on its own.

The problem of who holds the criterion.

In traditional software engineering, the subject holding the criterion is clear: the client, or the product manager, or the architect has the requirement and the criterion, and the programmer implements according to it. The criterion might not be precise (Vyssotsky's proposition), but at least there's a clearly identified subject holding it.

The agent era has produced a new difficulty: as agents take on more and more of the implementation work, the subject holding the criterion becomes easy to misjudge.

Here's a concrete scenario. You have an agent do something, it produces the result, and it claims itself "done." Who is holding the criterion at this point? On the surface, it's you (you judge whether this thing meets your requirement). But if the thing is complex enough that you don't have the patience to genuinely review it, you might just accept the agent's "done" report. At that point, the actual holder of the criterion becomes the agent's own internal, implicit standard of "this counts as done" — and the agent's implicit standard isn't necessarily your standard.

This phenomenon is a new variant of essential difficulty: the social division of labor around holding the criterion has become unstable in the agent era. It's not a problem any single technological advance can solve, because its root lies on the dividing line between human (whether they genuinely check) and agent (whether it can hold the criterion), and part of that dividing line can only be held by human discipline. Technology can only provide tools — it can't enforce human discipline.

This variant is a genuine threat to every team using an agent system. You'll see some teams' agent-produced product quality drift over six months: at first, people check carefully and the agent's output is good; over time, people get lazy, start accepting the agent's self-assessment, and quality declines without anyone noticing (I have to confess this myself: my most recent personal-project commit really didn't update the requirement documentation — though the fixes were mostly refactors and launch-failure-type bugs, which logically are wrong implementations rather than wrong requirements, part of the reason was genuine laziness born from feeling the pressure of maintenance). This isn't the agent getting worse — it's the actual division of labor around holding the criterion quietly drifting.

Brooks in 1986 couldn't have foreseen this specific form (agents didn't exist in his era). But the four essential difficulties he drew, plus Chapter 15's purpose proposition (purpose cannot be completely expressed) and Chapter 13's Vyssotsky proposition (failure comes from places lacking precise definition), logically imply this variant. The criterion-holding problem is a compound result of these old propositions — it just took the agent era for it to concretely surface.

Forty years, and not one essential difficulty has died — and a new variant has grown besides. This is the complete current state of the "no silver bullet" claim in 2026.

---

## Coda

Brooks's conclusion in this 1995 chapter was: the situation hasn't changed, and the 1986 framework still holds.

The conclusion of this chapter in 2026 is: the situation still hasn't changed, and Brooks's 1986 framework still holds, forty years on.

Forty years, and a lot has happened in the industry: object orientation spread, the CASE bubble burst, fourth-generation languages died, expert systems cooled, agile rose, cloud computing landed, microservices became mainstream, large models appeared, the agent era arrived. Every wave was called "this time is different," and every time it was absorbed by Brooks's framework as "just one more sharp instrument for eliminating accidental complexity," never once touching essential difficulty.

One thing deserves to be said seriously: the persistence of this framework's validity is itself something of a miracle. Software engineering, as a young discipline, has had its theory, methods, and tools completely refreshed several generations over in fifty years — and yet Brooks's essential-vs-accidental-difficulty framework has stood, unmoved, for forty of them. This isn't because software engineering has stagnated — it's progressed very fast. It's because the boundary Brooks drew happens to sit right on the edge of software's essential properties, and that boundary has nothing to do with what technology we happen to use to build software.

The practical implication for readers is this: the next time a new wave of technology arrives claiming to be a silver bullet, reread *The Mythical Man-Month*. Look at whether this technology attacks accidental difficulty or essential difficulty. If it's accidental difficulty, it may well be a genuine improvement (worth using), but it's not a silver bullet. If it claims to attack essential difficulty (eliminating requirements, eliminating judgment, eliminating understanding), it's most likely doing something doomed to fail by the 1986 analysis — unless it can produce a genuinely new structural argument for why this time it can break through the boundary of essential difficulty.

In forty years, no such argument has ever succeeded. That doesn't mean it never will — it means it hasn't yet.

Until a genuine breakthrough of that kind arrives, Brooks's sentence remains software engineering's bedrock: there is no single development, in either technology or in management technique, that by itself promises even one order-of-magnitude improvement in productivity, reliability, or simplicity within a decade. In 2026 this sentence needs no revision — only re-citing.

The next chapter closes out the book. Let's lay out the judgments from the previous seventeen chapters side by side, and observe which propositions are still alive, which have died, which changed currency, which were fulfilled and retired. This distribution itself is the final argument this book has to offer the reader. Chapter 18: The Distribution of the Death List.
