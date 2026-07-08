# Chapter 15 · The Other Face

Brooks runs a two-faced image through this whole chapter: a program has two faces. One faces the machine (source code, compiled artifact, runtime behavior); one faces the user (documentation that can be understood, used, inherited). He says a program's user-facing side matters just as much as its machine-facing side. A program with no user-facing side can't truly be used in any meaningful sense; a program with a poor user-facing side may be technically flawless yet industrially worthless.

Brooks spends a great deal of this chapter on documentation: user manuals, internal documentation, comments, flowcharts. Most of the technical details he discusses are dated today (flowcharts, the typesetting conventions of paper manuals), but one observation he makes has been verified again and again since, and has become a bone-deep truth of the agent era: training and management have basically never succeeded in instilling in programmers a positive attitude toward documentation.

Programmers don't like writing documentation. This was a complaint in 1975, and it's still a complaint fifty years later; every attempt in between to "improve documentation culture" has basically failed. Writing documentation is simply unpopular, no matter how management encourages it, demands it, or ties it to performance reviews — the documentation actually produced remains, across the board, mediocre.

Brooks says this isn't because programmers are lazy. It's something with a specific psychological mechanism: writing documentation means accepting the obligation to justify (discussed in Chapter 11), and people naturally resist that obligation. This resistance hasn't changed in fifty years, and it won't change with the next wave of training culture either.

So what's to be done? The agent era offers an answer Brooks couldn't have imagined. It isn't "improve programmers' attitude toward documentation" — it's restructuring the division of labor so the one writing documentation and the one writing code aren't the same species anymore. This chapter covers this restructuring of labor, and the whole new set of ideas about documentation it brings to the agent era.

---

## The Agent Is the Ultimate Amnesiac Author

Brooks says that even for a program developed entirely for one's own use, descriptive text is still necessary, because it will be forgotten by the user-author.

What this means: even if a program is only for your own use, you still need to write documentation, because six months from now you won't remember why you wrote it that way. The fact that user and author are the same person doesn't exempt you from needing documentation. A person's memory of their own code fades far faster than they imagine.

This was, in 1975, a pragmatic piece of advice for human forgetfulness. It has found a limiting case in the agent era: the agent is that "forgetful author" taken to its extreme.

An agent has zero memory across sessions. Today you discuss a complex design, reach agreement, and have the agent help you finish writing the code. Tomorrow you open a new session, and the same agent remembers nothing: not the design process, not the alternatives you two rejected together, not the implicit conventions of the project, not one word of yesterday's discussion. Its memory of your project is zero.

Not just across sessions — even within one session, if it runs long enough, early information gets crowded out of the context by later information (this is half of what Chapter 9 called context self-pollution). Even in a session that isn't that long, an agent starts getting fuzzy on "what did the two of you discuss thirty rounds ago."

Anyone working with an agent long-term feels this proposition concretely. Whatever you discuss today, if it isn't written down, is a one-time resource — used up and gone. Written down, it becomes a durable asset, loadable next session.

Writing documentation for oneself was, in 1975, a defense against forgetting. In 2026, it's the only channel for surviving across sessions. Distilling what's learned into documentation at the close of a session, and having the next session read that documentation to pick up — memory logs, lesson repositories, hot-items documents are all implementations of this proposition.

One thing worth stressing: the agent's extreme amnesia pushes the necessity of documentation to its own extreme in return. In 1975, a person could rely on their own fuzzy memory for weeks, even months (though misremembering plenty along the way); in 2026, an agent starts completely blank the very next session. This gap makes "documentation is not optional" literally true in the agent era. Skip the documentation, and the next collaboration is equivalent to starting from zero. And the cost of "starting from zero" is high enough, in a long-lived project, to make the whole collaboration not worth doing.

---

## Restructuring the Division of Labor

Back to the fifty-year-old ailment of "programmers don't like writing documentation." Brooks says this ailment isn't because programmers are lazy — it's because no one has demonstrated how to compile documentation effectively and economically. What he meant in 1975 was: if there were better documentation tools, less laborious methods, more visible payoff, programmers would write it.

Fifty years on, tools have gotten much better (markdown, docstring generators, comment conventions, static typing as documentation), but the underlying ailment hasn't been cured. Programmers still don't like writing documentation, and even in the best projects, documentation quality is generally lower than code quality.

The agent era offers a way around this ailment: restructuring the division of labor. Make the one writing code and the one writing documentation different species.

Here's the concrete practice. Chapter 10 covered the framework "documentation is source code, code is a compiled artifact." Its operational meaning is: the human side's primary output is documentation; the agent side's primary output is code. The human writes decisions clearly; the agent compiles code from the decisions. The human no longer writes code directly; the agent no longer needs to independently "think through decisions" — it reads what's already been thought through in the documentation and executes it.

This restructuring solves a problem Brooks had no answer to fifty years ago: making the person who writes code fall in love with writing documentation has no solution, because it goes against the psychological mechanism. But making the one who writes documentation and the one who writes code different species routes around that mechanism entirely. The documentation-writing side (the human) is already doing work that requires judgment; writing documentation just makes that judgment visible, consistent with their natural mode of work. The code-writing side (the agent) doesn't write documentation, only executes according to it, and has none of the "forcing it to write documentation" layer of resistance.

There's one more thing this restructuring incidentally fixes: Brooks says most documentation "provides very little summary content" — the kind that's verbose but has no real substance, clearly stating what the program does but never why it does it that way, and never covering the operational essentials.

This kind of documentation exists, essentially, as a programmer's lowest-effort strategy for coping with the documentation chore: writing something that looks like documentation but carries no real information. This kind of documentation has no reason to exist in the agent era. It can't serve as an implementation basis for an agent (no substance), and it can't serve as a reference for someone later (no operational value). In this new division of labor, the reader of the documentation becomes the agent, and the agent has zero tolerance for empty phrasing: if it's not written clearly, it can't compile the right thing, and this feedback loop is faster than any training program.

This feedback loop didn't exist in 1975. It shrinks "bad documentation will immediately show up in downstream artifacts" from "might cause an ops problem next year" down to "the next code generated will be wrong." The feedback cycle shrinks from months to minutes. This change makes "documentation quality" a signal that can, for the first time, be naturally optimized: you don't have to force yourself to write good documentation — you just have to look at the quality of the next generated code to know whether the documentation is clear enough.

This might be the biggest contribution the agent era makes to software documentation culture: it gives documentation a natural, fast feedback signal. Something fifty years of "training programmers to love writing documentation" never achieved, a natural feedback loop achieved.

---

## Write User Documentation Before Programming

Brooks says the vast majority of key user documentation needs to be written before the program is coded.

This was, in 1975, a remedy for the common programmer anti-pattern of "code first, think about the user later." He says: the process of writing a user manual forces you to think through exactly how a user will use this thing, and that "thinking through" feeds back into your implementation choices. Wait until after implementation to think about the user, and you've already locked in a lot of decisions — the user manual becomes a defense of an existing implementation.

This upgrades in the agent era to a stronger version: discuss before acting.

Here's what that means. When you want an agent to do something, the first move isn't "have the agent start" — it's first discussing with the agent what the thing should look like. The output of this discussion is documentation: requirements, approach, edge cases, interface contracts, error handling. Once the documentation is clear, once you feel there's no ambiguity, once a new session review turns up no major problems — only then do you let the agent begin implementation.

This discipline's value was covered in Chapter 10 (writing forces decisions into visibility). Here's one more value specific to the agent era: discuss before acting dramatically raises the probability that the agent's output lands right the first time. You've thought the requirement through clearly, the agent builds to the clear requirement, and rarely needs major rework; conversely, if you haven't thought it through and let the agent go anyway, it fills the ambiguity with its guesses, and the output ends up off in several directions from what you wanted, needing several rounds of rework to barely converge.

My own project discipline is written explicitly: discuss first, act second; when a requirement is unclear, restate and confirm it first; don't start writing on a guess. These three actions together are the executable detail behind Brooks's "user documentation before programming."

Counterintuitively: discussing before acting saves more total time than diving straight in. You feel discussing first "wastes" half an hour to a few hours, but the rework time you save is several times, even dozens of times that. This counterintuitive effect is especially pronounced in the agent era, because rework cost includes compute expense and context pollution — higher than rework cost was in 1975.

---

## The Death of the Flowchart

Brooks says the flowchart is the most overrated form of program documentation, and few programs need more than a single page of flowchart. This was, in 1975, a rebuttal of the then-popular view that "you can't truly design a program without a correct flowchart."

Brooks handed down an even more thorough verdict on the flowchart in 1986's "No Silver Bullet": programmers draw flowcharts after development, not before. In other words, a flowchart isn't a design tool — it's an after-the-fact decorative diagram. Real design happens somewhere else (in the head, at a whiteboard, in pseudocode); the flowchart just draws what's already been thought through into a picture presentable to management.

The flowchart as a species is basically dead today. As a formal component of project documentation, it hardly ever appears anymore. As a teaching tool, as a presentation tool, it's still occasionally used. As a design tool, it was replaced long ago.

Its cause of death is worth recording: the flowchart was purely an expression-layer technology, and expression-layer technologies don't outlive their medium's generation. Its concrete form (boxes, lines, decision diamonds) was strongly tied to the abstraction level of the programming languages of that era. Once high-level languages matured, the precise half of its job was taken over by code (Brooks himself said the flowchart is a graphical high-level language — code written as if-else is more precise, more concise, and more maintainable than a flowchart). The imprecise half had nowhere to go: if you want to draw a conceptual diagram conveying a program's gist, prose is more convenient; if you want to draw a precise diagram conveying a program's structure, the code itself is clearer. The flowchart couldn't hold ground on either side.

One root cause is worth naming plainly. Chapter 6 discussed how both of the agent era's two kinds of definition (formal and narrative) are needed, and one must be designated the standard. The flowchart's position on this coordinate system is unclear: as a formal definition, it's less precise than code; as a narrative definition, it's less clear than prose. It can't occupy either slot — in the "documentation to its proper place" principle from Chapter 6, the flowchart has no place to go.

This is the concrete mechanism of its death. It wasn't wrong — the evolution of the medium simply pulled the ground out from under it.

---

## The Direction of Merging Reverses

Brooks says that to make documentation maintainable, it's essential to merge it into the source program, rather than keeping it as a separate document.

This was, in 1975, a concrete piece of advice about internal documentation. The scenario he describes: a programmer changes a piece of code but forgets to update the corresponding separate document, and code and documentation end up saying different things. To prevent this inconsistency, documentation and code must be merged into one — write the documentation inside the code (comments, docstrings), or the reverse, write the code inside the documentation (literate programming). Either way, the two cannot live apart.

This discipline — "documentation and code must not live apart" — hasn't changed in fifty years. What's changed is the direction of the merge.

In 1975, the direction Brooks advocated was stuffing documentation into the code. Because code was where authority resided — it was what actually ran at runtime, it was "the fact," an undeniable artifact. Documentation followed authority, and getting stuffed into the code meant it got maintained along with the code. This was the most sensible arrangement at the time.

In 2026, authority has moved house. In the "documentation as source code" framework covered in Chapter 10, documentation is where decisions originally reside; code is the artifact compiled from decisions. The direction of the merge now needs to reverse: code needs to be traceable back to documentation as its generator, and in a commit, code and documentation should live in the same repository, the same commit, the same review.

For example, a project has a spec document describing some feature. This feature's code is compiled from the spec. When the spec changes, the corresponding code should be regeneratable or realignable from the new spec. Spec and code live in the same repository in version control, change in the same commit, get reviewed in the same pull request. This way spec and code never live apart, and every change to them is atomic.

One rule in my own project: changes to a spec document and changes to code must be in the same commit. No "changed the spec but the code hasn't caught up yet" or "changed the code but the spec hasn't been updated yet" intermediate state is allowed. This discipline keeps spec and code permanently in sync, and lets a reviewer see both "the intent of this change (the spec) and its implementation (the code)" in the same commit (though in practice the agent sometimes commits too quickly, in which case it's best to backfill the documentation in the very next commit).

Brooks's proposition that documentation and code must not live apart hasn't changed in fifty years — what's changed is who owns the house. In 1975, code was the homeowner and documentation the tenant; in 2026, documentation is the homeowner and code the tenant.

---

## Purpose Cannot Be Expressed in Syntax

In this chapter Brooks says something I consider one of the deepest lines in the whole book: besides describing how something is done, one should also state why it's done that way. Purpose is critical for deepening understanding, but even the syntax of a high-level language cannot express purpose.

I once wrote an entire methodology dedicated to this very thing, naming this "purpose" the C-primitive (Cause-primitive). It seems, unfortunately, that not many people found it interesting, so I won't elaborate on it further here.

What Brooks is saying here is something very deep. When a programmer writes documentation, there's always a temptation: write only "what this code does," not "why it's done this way." Because "what it does" can be read directly out of the code — read through the code once, and you know. "Why it's done this way" can't be read out — it involves external information (business background, the technical choices made at the time, alternatives rejected at the time, constraints at the time).

Programmers tend to write "what it does"-style comments and documentation, because it's easy to write and easy to verify (compare it against the code and you know if it's right). They avoid writing "why it's done this way"-style documentation, because it's hard to write and easy to go stale (the business changes, and the original reasoning no longer holds).

The result is that the vast majority of comments are worthless. They're just a translation of the code into natural language, adding no information at all. The genuinely valuable comments are the ones explaining "purpose," and there are the fewest of those.

Brooks's insight: purpose is the most critical piece of information, and also the hardest piece of information to express. Because it isn't in the code, and it's not easily expressed completely in any formal language either.

This proposition has an even harsher corollary in 2026. The statement "a high-level language's syntax cannot express purpose" still holds once "high-level language" is upgraded to "natural-language prompt."

Scenario: you give an agent a prompt to do something. Your prompt can express the requirement ("use the reference dataset," "conform to industry convention"), but it can't express the weight of the requirement (what violating it means, how heavy the cost is, under what circumstances an exception can be relaxed). That weight lives in your situation: why you're doing this thing, what this thing means to you, who your users are, what your cost of failure is. This information is very hard to write out completely in words, because you yourself aren't even aware of how much detail lives inside your own situation.

This is the mirror image of Chapter 13's Vyssotsky proposition (failure comes from places lacking precise definition). Combined, the two give a complete statement of the criterion-loading problem:

Vyssotsky's proposition says: failure comes from places lacking precise definition.

The purpose proposition (this line of Brooks's) says: purpose cannot be precisely defined, because it lives in the situation, not in the language.

Combined conclusion: a software project's source of failure will always exist, because the most critical information can never be completely expressed.

This isn't a purely pessimistic view. It explains why engineering has exactly one way out: keep someone capable of judgment stationed exactly where the criterion is consumed. Because the path of "writing the criterion out in full" is itself a road that never ends — no matter how much you write, it's never enough, because the situation is infinite and language is finite.

Using the language of documentation studies, Brooks wrote out the other half of this proof fifty years in advance (the first half being Chapter 13's Vyssotsky proposition). The two halves together form one of this book's deepest insights, and also a concrete piece of evidence for "no silver bullet": software's fundamental difficulty cannot be eliminated through progress in expression tools, because the most critical thing was never in the expression layer to begin with.

---

## Coda

This chapter's discussion of documentation, at the technical level, covers some old techniques (user manuals, internal comments, flowcharts), but underneath is a whole set of observations about where a program's "user-facing side" comes from, how it gets guarded, and why it's hard to guard.

Fifty years on, the vast majority of these observations still hold, and have found new concrete forms in the agent era:

Self-use programs need documentation because the author will forget. The agent is the ultimate amnesiac author, and this proposition upgrades from "pragmatic advice" to "the only channel for surviving across sessions."

Fifty years of instilling documentation-love in programmers has failed. The agent era routes around this problem by restructuring the division of labor: the one writing documentation is the human (judgment), the one writing code is the agent (execution) — two species, each doing what it's good at.

Write user documentation before programming upgrades to "discuss before acting," becoming the core discipline of conversational collaboration.

The flowchart is dead as a design tool. It held ground on neither side, beaten on the formal end by high-level languages and on the narrative end by prose — no place left to go.

Documentation and code must not live apart — unchanged in fifty years. What's changed is who owns the house: from "code is the homeowner" to "documentation is the homeowner."

Purpose cannot be completely expressed in syntax — this upgrades from a 1975 insight to an agent-era corollary: every expression tool that can be automated hits the same wall — purpose can only ever be held, in person, by the subject who holds it.

Brooks's line that "a program has two faces, and the user-facing side matters as much as the machine-facing side" needs one more sentence added in the agent era: the agent is the tool that makes the machine-facing side cheap; the cost of the user-facing side hasn't dropped one bit, and now makes up the bulk of the total cost. There's no outsourcing this user-facing half to an agent — it needs a human capable of holding the user's perspective as its subject. This is also the same argument this book has been making, over and over, from Chapter 1 all the way to here.

The next chapter discusses Brooks's most famous claim about the entire discipline: no silver bullet. Chapter 16.
