# Chapter 18 · The Distribution of the Death List

Across the preceding seventeen chapters, every proposition from Brooks's book has been tested against the 2026 agent context and sorted into four buckets: still holds, holds in a new carrier, retired through complete fulfillment, or obsolete. The distribution itself forms the book's final argument.

## Obsolete and Retired Propositions

The obsolete list is short and remarkably uniform:
- **Microfiche as a documentation medium (Ch. 7)**: vanished with its physical carrier.
- **Dedicated target machines (Ch. 12)**: retired by hardware standardization and OS abstraction.
- **PL/I (Ch. 12)**: Brooks's 1975 bet, retracted in 1995 as C, C++, and Java prevailed.
- **Flowcharts (Ch. 15)**: less precise than high-level code, less clear than prose.
- **Manual byte-counting craft (Ch. 9)**: faded as RAM became abundant, while its underlying scarce-medium principle reactivated on context windows.

The propositions retired through complete fulfillment:
- **Plan to throw one away (Ch. 11)**: matured into prototyping, MVPs, and iterative delivery.
- **Change tracking (Ch. 7)**: fulfilled by Git and modern version control.
- **High-level languages (Ch. 8)**: their fivefold gain over assembly is now an unstated baseline.
- **Daily builds (Ch. 13)**: evolved into CI/CD pipelines.
- **Three-tier libraries (Ch. 12)**: realized as Git's feature, staging, and production branches.
- **Top-down structured design (Ch. 13)**: standard engineering training.
- **Self-documenting techniques (Ch. 15)**: type systems, docstrings, and executable specs.

Every single item on both lists concerns **carriers, tools, and expression**—"how to say it." Not one concerns "deciding what to say."

## Propositions That Still Hold

The surviving list is equally uniform:
- **Conceptual integrity (Ch. 4)**: system skeletons still require a single custodian.
- **Non-interchangeability of man-months (Ch. 2)**: adding people, subagents, or blind samples fails to compress sequential work linearly.
- **Optimism (Ch. 2)**: the closer the medium to natural language, the more easily complexity is underestimated.
- **Communication cost (Ch. 2, 7)**: now appears as context partitioning, cold-start loading, and verification on the token bill.
- **The surgical team (Ch. 3)**: human surgeon plus agent support team, contingent on genuine correction rights.
- **The documentary hypothesis (Ch. 10)**: writing forces decisions into the open—now "docs as source, code as compiled artifact."
- **Underspecified gaps (Ch. 13)**: Vyssotsky's principle remains the leading source of failure.
- **Milestones and self-deception (Ch. 14)**: loose milestones invite rationalization; scoring functions fall to Goodhart's Law.
- **Purpose beyond syntax (Ch. 15)**: holds equally for natural-language prompts.
- **No Silver Bullet (Ch. 16)**: complexity, conformity, changeability, and invisibility all persist in new forms.

Every surviving item concerns **judgment, decision-making, and organization**—"deciding what to say" and "who decides."

## Where the Cutoff Line Runs

Obsolete and fulfilled propositions sit entirely on the "how to say it" side; surviving propositions sit entirely on the "what to say" side. That boundary aligns precisely with Brooks's 1986 line in "No Silver Bullet": accidental difficulties get cleared or retired wave after wave, while essential difficulties stay put.

As models continue scaling, more "how to say it" items will fall—a welcome advance. Yet each reduction in accidental cost raises the relative share of essential judgment. This book is not anti-agent; it opposes mistaking the clearing of accidental difficulty for the elimination of software engineering's core difficulty and handing away the surgeon's seat.

## Will Scaling Laws Cross the Line?

Could future models scale past this boundary, holding intent and full business context autonomously?

Two points answer this. First, if that day arrives, the operational conclusions of this book—predicated on agents not holding intent—will indeed need to be rewritten. Second, in the foreseeable future that premise is unlikely to break, because holding intent is a matter of identity and stakes rather than compute. Intent ("why X rather than Y") attaches to an actor bearing real-world consequences, history, and relationships. Feeding a model hundreds of thousands of words to role-play a user still yields statistical simulation rather than lived stakes. What might emerge by 2050 can be evaluated when it arrives.

## Three Generations of Readers

Over fifty years, *The Mythical Man-Month* has served three generations:
- **First generation (1975–1995)**: managed people—taking away the surgical team, Brooks's Law, estimation, and independent test groups.
- **Second generation (1995–2025)**: managed code—taking away conceptual integrity, modularity, the documentary hypothesis, and incremental iteration.
- **Third generation (2024 onward)**: manages agents—reclaiming docs as source, audit vs. correction rights, custody of criteria, layered information hiding, and Goodhart's Law on scoring functions.

## Closing Note

Looking back across the whole book, the original draft kept one closing summary (honestly a clunky Claude-style metaphor—the clunkiest passage I left untouched while editing the whole text, kept here as a souvenir):

> Man-months in a new currency still cannot buy a baby; Babel in a new medium still fails on organization; a support team of a new species still needs a surgeon. Optimism written into prompts still needs outside skepticism; underspecified gaps remain the root of failure; purpose still eludes syntax.

The 1975 book did not go out of date; it simply met its third generation of readers.

## Epilogue

Four practical habits distill the eighteen chapters:

1. **Use agents fully on accidental difficulty**: code generation, tests, formatting, routine debugging, and syntax lookup.
2. **Guard the unreduced essential difficulty**: custody of criteria, requirement decisions, conceptual integrity, and milestone design.
3. **Hold the division-of-labor line**: formalizable execution to agents; context-heavy judgment and final acceptance to humans.
4. **Invest primarily in the documentation layer**: clear specs, durable decision logs, and lean hotspots—because code now compiles from clear prose.

Half a century on, tools have turned over repeatedly, while the core of software engineering remains organizing judgment. And the mind organizing that judgment is yours.

# Hey! You've got this.
