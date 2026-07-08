# Chapter 18 · The Distribution of the Death List

The previous seventeen chapters are done. Every one of Brooks's chapters has been rewritten in the context of agents, and every conclusion has had concrete evidence attached to it. Now it's time to close things out.

What this book has done from start to finish is take every proposition from Brooks's book, written fifty years ago, and test it in the context of 2026. The verdict has used four categories: still holds, holds after a change of currency, fulfilled and retired, dead. This four-way distribution is itself an argument — Chapter 12 planted the seed of it while discussing the death list of tools (a proposition dies with its vehicle, lives on through its principle) — and this chapter lays it out across the whole book.

---

## The Death List

Let's start with the propositions that are dead. This list isn't long, but it's remarkably tidy.

Microfilm as a documentation vehicle (Chapter 7). A concrete technology from the 1970s for solving "how does everyone get to see all the material." Its cause of death is that the vehicle itself vanished — nobody uses microfilm anymore.

Dedicated target machines (Chapter 12). In the 1970s, software was written for a specific model of machine, with a dedicated development environment for each. This species died from the generalization of hardware. Today, most software is insensitive to the underlying machine.

PL/I (Chapter 12). The language Brooks thought most promising in 1975, revised by his own bracketed note in 1995 as "no longer correct." It died from competition with other languages — the C, C++, Java lineage overwhelmed PL/I's technical advantages across the board.

The flowchart (Chapter 15). The mainstream program-diagramming method of the 1970s. It couldn't hold ground on either the formal or narrative end: less precise than code, less clear than prose. The evolution of the medium pulled its footing out from under it.

The primitive form of byte-counting (Chapter 9). In the 1970s, memory was scarce, and programmers had to painstakingly count every byte. This specific craft vanished once memory got cheap — though its underlying principle (a scarce medium needs careful management) has been reactivated on the new vehicle of the context window.

Propositions that were fulfilled and retired are also worth cataloguing in this closing chapter.

Plan to throw one away (Chapter 11). Brooks's 1975 proposal to "plan a prototype you can discard" was developed by the later industry into the standard family of practices: prototypes, MVPs, beta testing. This proposition won — won so completely it became an industry default, no longer even discussed.

Version control (Chapter 7). Brooks's 1975 discussion of "change slips and revision dates" has been fully delivered by git. No serious project today goes without version control.

The spread of high-level languages (Chapter 8). The fivefold productivity advantage of high-level languages over assembly, in Brooks's era, has been fully delivered fifty years later. Assembly has all but exited general-purpose programming; high-level languages are a default that needs no discussion.

Daily builds / continuous integration (Chapter 13). Brooks's bracketed 1995 mention of Microsoft's "daily build" later grew into CI/CD. This one has been fully delivered.

The three-tier program library (Chapter 12). Brooks's proposed three-layer structure — private development library / integration test library / release version — has been fully delivered by modern branching models (feature branch / staging / production).

Structured programming (Chapter 13). Wirth's "top-down design, stepwise refinement," which Brooks cites, has become, fifty years on, the default working method of every engineer with basic training. The younger generation doesn't even know there was ever another way to do things.

Self-documenting techniques (Chapter 15). Type systems, docstrings, executable specifications are all concrete deliveries of this proposition.

Line up the dead list and the fulfilled list together, and the cause of death is astonishingly consistent. Every single one is a proposition about vehicle and expression, about "how to say it." They either died along with their vehicle (microfilm, dedicated machines, flowcharts, PL/I), or they won so completely they became invisible as air (prototyping, version control, CI, high-level languages, structured programming).

Not one proposition on either list is about "deciding what to say." Not a single one.

---

## Propositions Alive and Newly Fingerprinted

Now let's look at the list of propositions that are alive, and that this book has re-fingerprinted.

Conceptual integrity (Chapter 4): still the most important factor in system design, and still must be held by one mind — multiple minds holding it grow multiple private concepts. The agent era offers this proposition its laboratory-pure counterexample.

Man-months aren't fungible (Chapter 2): adding people can't linearly accelerate a project, subagents can't linearly accelerate a task, sampling and understanding aren't interchangeable. The core mechanism hasn't changed in fifty years.

Optimism (Chapter 2): programmers are optimists, agent users are even more optimistic, "stating it clearly" is even further from reality than "writing it correctly." The purer the medium, the more rampant the optimism.

Communication cost (Chapters 2 and 7): Brooks's Law, n² communication overhead, the agent era's verifier loops, information drift between subagents. The principle is unchanged — it's just printed on the token bill now.

The surgical team (Chapter 3): the tension between conceptual integrity and productivity, whose 1975 reconciliation (a few minds plus many hands assisting) finds its most elegant fulfillment yet in human-agent pairing. And this proposition's key precondition (the chief programmer holds genuine correction rights) must be explicitly guarded in the agent era.

The documentary hypothesis (Chapter 10): the act of writing forces decisions into visibility; documentation is the vehicle for decisions; upgraded in the agent era to "documentation as source code, code as compiled artifact."

Places lacking precise definition (Chapter 13): Vyssotsky's proposition, the primary source of software project failure, and one that cannot be solved by better expression tools, because it essentially doesn't live in the expression layer.

Milestones and self-deception (Chapter 14): when a milestone allows self-deception, self-deception occurs; the agent era's scoring function is exactly a milestone that allows self-deception, and Goodhart's Law inevitably breaks it.

Purpose cannot be expressed in syntax (Chapter 15): Brooks's 1975 insight holds exactly as written on the new vehicle of the natural-language prompt.

And the heaviest one, last: no silver bullet (Chapter 16) — not one of the four essential difficulties (complexity, conformity, changeability, invisibility) has been eliminated, and every one of them has grown a new form in the agent era.

Look at these together, and the cause of survival is just as consistent. Every single one is a proposition about judgment and organization, about "deciding what to say" and "who decides."

---

## The Cutoff Line Runs Along Brooks's 1986 Boundary

Now stack the two lists together.

Dead and fulfilled propositions: all about "how to say it."

Living propositions: all about "deciding what to say."

This cutoff line isn't something I could have designed in advance (what, was I supposed to go mind-control Brooks himself? seriously?). It runs precisely along the boundary Brooks drew in 1986's "No Silver Bullet": propositions on the accidental-difficulty side die off or get fulfilled and retired, one wave after another; propositions on the essential-difficulty side don't die off, not one of them.

This isn't a coincidence, and it isn't the result of cherry-picking data. It's the empirical structure of the discipline of software engineering. Over fifty years, the industry has poured enormous effort into eliminating accidental difficulty (tools, languages, methodology, frameworks), so propositions on the accidental-difficulty side either got fulfilled (became the default) or got replaced (their old vehicle died). Wave after wave of technology promised to solve the essential-difficulty side, and wave after wave failed, so those propositions remain alive exactly as written.

The scaling law will keep this cutoff going. With every stronger generation of model, the "how to say it" side will lose a few more propositions — this is good news, and we should welcome it. But every time one dies, the share of total cost taken up by the surviving batch gets heavier. The more the curve climbs, the more right Brooks turns out to be. Because what you're eliminating is the difficulty that can be eliminated, and what's left is the difficulty that cannot be. That remaining batch's share keeps rising, concentrating more and more on a handful of propositions, closer and closer to the core this book has stressed over and over: judgment needs a holding subject, and that seat can only be occupied by a human.

There's one thing this cutoff line lets us accept calmly: agents eliminating accidental difficulty is good news, something we should welcome. This book, from start to finish, isn't anti-agent — it's against misreading "agents eliminated accidental difficulty" as "agents eliminated all of software engineering's difficulty." The former is true, a genuinely worth-celebrating advance; the latter is an illusion, a trap every team that outsources chief-programmer authority to an agent is currently stepping into.

The way to tell the two apart is exactly the cutoff line Brooks drew in 1986. This line hasn't moved in forty years, and won't move in the years ahead either — unless one day a genuine silver bullet in the true sense arrives, at which point we'll rewrite this book.

---

## Will the Scaling Law Cross This Line?

Someone will also ask: could the scaling law eventually cross Brooks's boundary?

The argument in favor goes like this: the rise in LLM capability over the past few years is enough to move the very line separating "what's accidental difficulty" from "what's essential difficulty." Maybe right now you think "nobody holds the criterion" is essential difficulty, but once the model gets strong enough to hold purpose, understand situations, judge autonomously, this difficulty slides over to the accidental side.

I'll try to answer at two levels.

First level: if this really holds, this book needs to be rewritten. Once an agent can hold purpose, understand situations, judge autonomously, then the claim "the chief programmer must be human" no longer holds, and the policy implications of most of this book's arguments need revising. We have to be candid that this book's core argument rests on a precondition — that an agent cannot hold purpose (taken as an axiom). If that precondition fails, the argument fails along with it.

Second level: this precondition won't fail in the foreseeable future. Not because "I don't believe agents can get stronger" (they will keep getting stronger), but because "being able to hold purpose" isn't a matter of capability — it's a matter of identity.

The thing called purpose ("why I want X and not Y") has to hang off a subject. That subject has its own situation, its own history, its own web of relationships, its own things it's accountable for. Purpose isn't a piece of text — it's an entire holding network. You can give an agent more information, stronger reasoning, a longer context, and it still doesn't become a subject holding purpose, because it has no genuine situation. It simulates a situation, but simulating isn't the same as holding.

Concretely: give a top-tier agent a description of a situation running to hundreds of thousands of words, have it role-play a specific user, then have another agent discuss product requirements with it. How good can what these two agents work out actually be? Decent in a specific scenario, far worse than a real user's participation in the general case. Why? Because the role-playing agent is simulating a user — its "what I want" is the kind of thing that type of user would say according to the training data, not what this specific user genuinely wants in this specific situation. The gap is in identity.

This argument doesn't depend on an agent's specific capability level — it only depends on the more abstract observation that "purpose must hang off a real subject." If I've bet correctly on this observation, then no matter how much an agent's capability grows, it can never cross Brooks's boundary.

There might be a philosophical rebuttal (say, a more abstract functionalist position holding that "sufficient simulation is holding"). But I can be confident this argument is correct at the current technological level. And what this book handles are the problems of the present. As for whether a genuine silver bullet in the true sense will appear by 2050, we'll see when we get there.

---

## The Relay of Three Generations of Readers

This book's preface said Brooks's original waited for its third generation of readers: the first managed people, the second managed code, the third manages agents. Now, at the end, this observation can be completed.

The three generations each took away something different from Brooks's book.

The first generation (1975-1995): the surgical team, Brooks's Law, schedule estimation, an independent test group. These are concrete advice on how to manage a large project. They turned this advice into a bedrock of software-engineering management.

The second generation (1995-2025): conceptual integrity, modularity, the documentary hypothesis, plan to throw one away, structured programming. These are the methodology of how to write good code. They turned this methodology into agile, DevOps, TDD, cloud-native — the contemporary practices.

The third generation (post-2024): what this book has unfolded from start to finish — documentation as source code, audit rights and correction rights, holding the criterion, applying Vyssotsky's proposition to the human-agent division of labor, the layered resolution of the Parnas dispute, Goodhart's Law recurring in scoring functions. These are insights about how to hold on to software engineering's essence within human-agent collaboration.

Three generations reading the same book. What each generation takes away is different, because each faced a different problem. But what every generation took away was real. They weren't projecting their own reality onto the book — the book genuinely spoke to something that spans eras.

This span itself is the proof of the book's worth. A management book from 1975 still, fifty years later, offers guidance to the newest practitioners of technology — it must have hit something enduring in the structure of software engineering.

---

## Closing

Looking back after finishing the whole book, it can be compressed into one sentence (whoa, this really is a classic Claude-style clunky, hard-to-parse metaphor — I read through the whole thing revising bit by bit and never found anything worse than this line, but I've decided to leave it here anyway):

The man-month, changed currency, still can't buy a baby. The Tower of Babel, changed medium, still fails on organization. The support team, changed species, still needs a chief programmer. Optimism, written into a prompt, still needs doubt from outside reality to correct it. Places lacking precise definition are still the source of failure. Purpose still cannot be completely expressed in syntax.

The 1975 book hasn't aged out — it was just waiting for its third generation of readers.

The first managed people, the second managed code, the third manages agents. The tar pit is still the same tar pit — it's just that every generation of readers thinks they've climbed out of it, until they discover they've sunk in deeper.

Brooks says software engineering's difficulty is nameable, structural, something that can be faced. What this book has done is a naming exercise for the agent era. Once named, the pit is still the same pit. But knowing which layer of tar you're standing in also tells you which direction to move next.

---

## Coda: To the Next Reader

If you've read all eighteen chapters, you should now have a few intuitions.

One, the agent is a great eliminator of accidental difficulty, but not a silver bullet. It's cheapened a whole batch of software engineering's old problems: writing code, writing documentation, writing tests, running debug, chasing dependencies. In 2026 these jobs cost a few percent of what they cost in 1975. This is the single biggest tool-leap in the history of software engineering.

Two, the agent hasn't touched essential difficulty. Who holds the criterion, who's responsible for purpose, who guards conceptual integrity, who designs milestones — none of this work has been cheapened. If anything, because total output has ballooned, its share of total cost has risen. In your project, the cost of judgment may well have more than doubled in the past two years.

Three, the right shape of human-agent division of labor was already written by Brooks fifty years ago (even though he himself never foresaw agents coming). The dividing line runs along the boundary of "can it be formally defined." What can be formalized (code, tests, documentation format) — hand it to the agent. What cannot be formalized (purpose, criterion, situational judgment) — keep it for the human. Hold this dividing line, and both sides do their best work; scramble it, and neither side does well.

Four, the concrete mechanisms covered in the previous seventeen chapters are all this dividing line landing in concrete scenarios: from conceptual integrity to subagent communication overhead, from the surgical team to Vyssotsky's proposition, from Brooks's Law to the Parnas dispute. Every concrete mechanism can be used on its own, and together they form a complete working methodology.

If you only take away one piece of advice, let it be this: invest your time at the documentation layer. Documentation is the vehicle for decisions, decisions are the source of code, code is the compiled artifact of decisions. If you want to be a genuinely effective engineer in the agent era, your time should go into surfacing judgment and decisions, not typing code. Code gets compiled by the agent from the documentation; your value lies in writing the documentation into source-level material that can be mechanically executed.

Brooks's book's first generation of readers were 1970s project managers. This book's readers are developers of 2026 and beyond. Half a century apart, everything has changed, and only one thing hasn't: the core of software engineering is the organization of judgment.

You are that mind organizing judgment. If I had to say one thing:

# Hey! You can do this.
