# Chapter 15 · The Other Face

Brooks frames this chapter with a dual image: every program has two faces—one facing the machine (source code, binaries, runtime behavior) and one facing human users (documentation enabling others to understand, operate, and maintain it). Both faces carry equal weight.

While paper manual layouts and flowchart rules have faded, one observation from Brooks has been confirmed for fifty years: training and management have largely failed to instill positive attitudes toward documentation among programmers. As Chapter 11 noted, people resist the obligation to justify decisions on paper. The agent era sidesteps this resistance by changing the division of labor: the writer of documentation and the writer of code are no longer the same actor.

## The Maximally Forgetful Author

Brooks observed that even programs written solely for oneself require descriptive prose because the user-author soon forgets.

Agents push that forgetfulness to the limit. Across sessions, an agent's memory resets to zero—losing yesterday's reasoning, rejected alternatives, and tacit conventions; even within a long session, early context blurs under self-pollution. Writing documentation is therefore the only durable bridge across sessions, powering memory logs, lesson files, and hotspot documents.

## Restructured Division of Labor

Fifty years of Markdown, docstring generators, and static types never cured the gap between code quality and documentation quality. Under "documentation as source, code as compiled artifact," humans produce clear specs capturing decisions while agents compile specs into code. Writing documentation aligns naturally with human judgment work, and agents carry no psychological resistance to following specs.

This split also fixes Brooks's complaint that most documentation lacks real summary value. When an agent is the first reader, vague prose immediately produces drifting code—shortening feedback on documentation quality from months to minutes.

## Write User Documentation First

Brooks recommended drafting most user documentation before coding so user interaction shapes design rather than rationalizing finished code. In the agent era, this becomes "discuss before acting": agree on scope, design, edge cases, interfaces, and error handling in a clear document, review it in a fresh session, and only then implement. Spending an hour upfront saves multiples in rework, compute, and polluted context.

## The Demise of Flowcharts

Brooks called flowcharts the most over-touted form of program documentation, adding in 1986 that programmers usually draw them after coding rather than before. Today flowcharts have largely exited formal design: high-level control flow in code is more precise and maintainable, while prose conveys broad intent more clearly. Stranded between formal and prose definitions, flowcharts lost their niche.

## Reversing the Merge Direction

To keep docs from going stale, Brooks urged merging documentation into source code (comments, docstrings, literate programming) so the two never live apart.

The rule against separation still holds, while the direction has reversed. In 1975 code was the authority so docs lived inside code; in 2026 documentation is the upstream source of decisions, and code is regenerated or audited from it—committed and reviewed together in the same repository, commit, and PR. In my own projects, spec updates and code changes belong in the same commit; if an agent commits code first, the very next commit updates the spec.

## Purpose and Syntax

Brooks offered one of the book's deepest insights: beyond explaining how a program works, documentation must explain *why*, because even high-level language syntax cannot express purpose.

I once developed a methodology around this, naming purpose the "Cause-primitive" (C-primitive); since it drew little interest, I will not expand on it here.

Programmers readily write "what" comments (easily verified against code) while skipping "why" comments (tied to business context, constraints, and rejected alternatives). Substituting "natural-language prompts" for "high-level syntax" leaves Brooks's conclusion intact: prompts state requirements ("use the reference dataset," "follow industry conventions") yet struggle to convey the weight, failure cost, and exception boundaries embedded in live business context. Combined with Vyssotsky's principle (Chapter 13), failure stems from underspecified gaps while purpose itself resists exhaustive verbalization—confirming that a human holding purpose must stay in the loop.

## Summary

Agents made the machine face of software inexpensive while leaving the user face untouched as the primary share of engineering effort. Separating human documentation from agent coding, discussing before acting, and keeping specs and code committed together keep both faces aligned.
