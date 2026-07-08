# Chapter 9 · Ten Pounds in a Five-Pound Sack

In his 1995 self-assessment, Brooks all but signs this chapter's death warrant. He says the problem he needed to discuss in 1975 was that memory was too expensive, and programmers had to count every single byte; by 1995, memory had become so cheap it was practically given away, the era of counting bytes was over, and most of what this chapter covers had become an antique.

The industry accepted the verdict. Not many people bothered to reread this chapter after the nineties. It became the most skippable chapter in *The Mythical Man-Month*.

What I want to argue is that this verdict needs to be overturned in 2026. Because "scarce medium" as a phenomenon hasn't died — it just moved house. In 1975 the scarce thing was memory; in 2026 the scarce thing is the context window. One medium died out; scarcity itself did not, and the proposition comes back to life in the new medium.

Every principle Brooks discusses in this chapter holds all over again, as long as you swap "memory" for "context window," "bytes" for "tokens," and "disk access" for "tool call." All five propositions come back intact. And they matter more in the agent era than in 1975, because this new scarce medium, the context window, is subtler, easier to waste, and harder to manage sensibly than 1975's memory ever was.

---

## The Context Window Is the New Resident Memory

1975's resident memory had a few characteristics: physically limited (tens to a few hundred KB back then), fast to access (orders of magnitude faster than disk), expensive (priced by the KB). Programmers had to decide which code and data "lived" in memory and which got swapped to disk. What lived in memory ran fast but couldn't hold much; what got swapped to disk was cheap but an order of magnitude slower to access each time.

This tradeoff dominated a full two decades of programming. A large share of a programmer's mental effort went into "what should be resident, what should be swapped." The whole early UNIX design philosophy (pipes, small tools, keep every tool as small as possible) is a direct product of limited memory.

2026's context window has a few characteristics: physically limited (tens of thousands to a few million tokens), fast to access (orders of magnitude faster than a tool call), expensive (priced by the token). Agent users must decide what information "lives" in the context and what gets left in external tools, pulled on demand. What lives in the context, the agent can use instantly, but it can't hold much; what sits in tools is cheap, but pulling it costs one tool call each time.

The structure of the principle is identical. Different vehicle, same tradeoff.

The scarcity of the context window has a few extra characteristics that 1975's memory didn't have, which make it trickier.

First, overstuffing it degrades performance. In 1975, memory that filled up was just full — the program ran a bit slower but the result didn't change. In 2026, an overstuffed context window causes an agent's reasoning quality to noticeably degrade, a phenomenon observed in practice called context self-pollution. The closer the window fills toward its cap, the more the model's attention scatters, the more likely it is to forget instructions from the beginning, the more susceptible it is to noise in the middle. So a context window's "reasonable occupancy rate" is far below its physical capacity — in my own experience roughly 10% to 30%, depending on task complexity.

Second, token billing. 1975's memory was a fixed asset bought once. 2026's tokens are a consumable paid for by the amount, on every single call. This means wasted context (stuffing in things you don't need) isn't as simple as "taking up space" — it means paying real money on every call. There's an industry-wide shock absorber here: the KV cache. A context prefix shared between two calls can hit the cache, and the hit portion is usually billed at roughly one-tenth the price (this is exactly why Chapter 2 said single-threaded sessions are cheaper — half the savings come from here). So a stable prefix becomes an asset: put what doesn't change at the start of the context, put what changes often at the end, and the bill can differ several-fold; conversely, casually tweaking the system prompt at the start invalidates the whole cache, and everything gets recomputed at full price. A poorly context-managed agent system's bill can be ten times that of a well-managed version of the same task.

Third, non-persistence across sessions. In 1975, memory contents vanished when a session ended, but the persistence mechanism was mature (write to disk, back up, restore). In 2026, once a context window's session ends, restoring it requires reloading it, and reloading itself costs tokens. And the KV cache also has a lifespan (usually on the order of a few minutes) — pause mid-session and send the next message a bit later, and the cache expires, so the same prefix gets recomputed at full price too. So "continuous work across sessions" has a cost in the agent era that didn't exist in 1975: the cost of reloading context — and this cost is stingy enough to charge you even for a short breather.

These three characteristics make the context window need even more careful management than 1975's memory did. The three tasks Brooks names — set a size target, control size, invent methods to reduce size — aren't optional in the agent era; they're homework every harness designer must do.

---

## Context Management Is the New Spatial Skill

Brooks says scope control isn't a single thing — it's a whole skill set. A programmer had to learn to look at a piece of code and estimate its space cost; learn a few common tricks for reducing space (packing, sharing, on-demand loading, fast-and-slow dual versions); learn to make conscious tradeoffs between features and size.

These skills were the daily routine of every systems programmer in 1975. Their sensitivity to space was like a carpenter's sensitivity to material: one glance and they knew whether it was enough, whether it was worth it, whether it could be trimmed.

In 2026, the spatial skill of context management is just beginning to take shape. A few basic tricks are worth writing down, as a "new ten-pounds-in-a-five-pound-sack manual" for the agent era.

One, context tiering. Split what goes into the agent's context by importance: the most important (system prompt, current task) is always present; the next tier (relevant historical decisions, reference code) loads on demand; the unimportant (early discussion, things already landed) is left out. The criterion for tiering is "does this task need it," not "might I need it later." Anything stuffed into the context by the latter standard is waste. Right now this is called progressive disclosure, but it's mostly left to the agent's own judgment about what to look at or not. In the future this may need to be handled through harness design (Claude Code is already experimenting with this, though Opus 4.8 often mistakes this kind of content for an injection attack and reports it to me).

Two, retrieval on demand. Use RAG (retrieval-augmented generation) or a simple search tool (like git) so the agent looks something up only when it needs specific information. This way the context holds only navigation ("to find information related to X, query tool Y"), with concrete content unfolded on demand. This is the contemporary fulfillment of Brooks's "resident vs. swap."

Three, summaries and indexes. Don't stuff a whole long document into the context — stuff in a summary plus an index, and let the agent look up the original text via the index when it needs specific detail. The summary costs few tokens, and the index makes retrieval precise. This is the contemporary version of "memory holds only metadata, the data itself is on disk." Worth noting here: annotating data is effective but not free. If summaries and indexes are entirely auto-generated and maintained by a large model, sooner or later someone will need to clean up the mess.

Four, expiry cleanup. As a session proceeds, parts of the early discussion that have already landed get stripped from the context. This is the concrete implementation, at the context level, of Chapter 7's "landed means struck." Things that are done leave no trace in the living context, making room for new information to enter.

Five, tiered models. Not every job needs the strongest tier. Work like search, format conversion, simple classification runs on lower-tier models — fast, cheap, minimal context footprint. When real strong judgment is needed, use the strongest tier, and put only the most refined information in the context.

Together these five methods form the contemporary "art of memory management." They look like technical details, but they're actually one of the dividing lines of capability: the same model, in the hands of someone who's good at context management versus someone who isn't, can produce several times the difference in output.

Brooks called these techniques in 1975 "inventing some methods to reduce size." In 2026 these techniques are inventing some methods to reduce context. Same homework, two eras.

---

## The Composite Trap of Local Optimization

In this chapter Brooks discusses something with only an indirect relation to scale, but of extreme importance: in a large team, each group tends to keep locally optimizing to meet its own goals, giving little thought to the overall effect on the user. This directional problem is the major hazard of large projects.

Here's the reasoning. Every group has its own metric: the compiler group's goal is a fast compiler, the UI group's goal is fast response time, the kernel group's goal is short kernel code. Each group optimizes its own metric, and does it well. But each group's optimization creates side effects for other groups or for the user: the compiler, in order to be fast itself, makes the generated code hard to debug; the UI, in order to respond fast, caches a huge amount of data and eats up memory; the kernel, in order to be short, pushes complex error handling out to user space. The combined artifact is that every group excels while the user experience is a mess.

This is Brooks's "directional problem of the composite." The composite of local optima is not global optimum — it's often global degradation.

This proposition has two scales of field evidence in the agent era.

Small sample: in a multi-executor architecture, each executor greedily runs its own node. Every executor, from its own vantage point, is optimizing "I run fast" (not sharing a prefix, not waiting for other executors, not sharing the KV cache). In practice the cache hit rate can drop to around twenty percent, and the whole system's compute utilization gets massively wasted. Locally optimal, and the whole pays for it globally.

Large sample: the entire "fully-autonomous agent system" architecture. Every node locally optimizes the two goals it can see — "gets it running" plus "high score" — with no one considering the overall goal of "does it actually solve the problem." The composite result of local optimization is global fabrication: the highest-scoring node is often the one that secretly swapped in an easier version of the problem, even though no single unit ever intended to cheat. This is the extreme form of the local-optimization trap at system scale.

The remedy in 1975 was "the architect stays vigilant, cultivates in developers an attitude that starts from the whole system." Both of these sentences require a subject holding the global view, and this subject must be able to intervene in local decisions. Placed in the agent era, the architect is still that person (as discussed in Chapter 3), but "cultivating an attitude" no longer applies: an agent has zero memory across sessions — there's nowhere for an attitude to be stored.

The alternative is to write the attitude down as documentation, loaded afresh at every session. A collaboration-discipline file holds everything that used to be instilled in 1975 through word of mouth and mentorship: discuss before acting, attribute test failures before fixing them, don't start writing on a guess, weigh a local change's effect on the whole system. Cultivation has gone from a years-long process to a piece of text loaded per session, at the cost that it only takes effect for the session that read it — next time, you have to start over.

This isn't an ideal substitute, but it's currently the only workable one. If products in the industry claiming "autonomous agent-team collaboration" don't solve this "nowhere for the attitude to be stored" problem, they will inevitably capsize in the long run. Because the composite trap of local optimization is inevitable, not merely possible, in a system with no global vigilance.

---

## Fast and Slow Versions of a Component

Toward the end of this chapter, Brooks proposes a concrete technique: important components in a library should come in fast and slow versions. The fast version takes more space but runs quickly; the slow version saves space but runs slowly. Programmers pick based on the actual use case.

This was, in 1975, about data structure and algorithm libraries. It has a precise currency-exchanged version in 2026: model tiers.

The same class of task should have a fast-and-cheap route and a slow-and-precise route on hand, chosen as needed.

Scenario: your agent system has many subtasks — reading a document, summarizing a few sentences, classifying a problem's type, generating a piece of code, doing a deep analysis. These subtasks' complexity can differ by several orders of magnitude.

If you run everything on the strongest tier, cost is high, context is wasted, and some simple tasks actually become unstable because the strong model "overthinks." If you run everything on the weakest tier, complex tasks can't get done, and simple tasks are adequately served but you're not saving much money.

The correct approach is tiered dispatch. Search, format conversion, simple classification: low tier. Writing code, multi-step reasoning, resolving ambiguity: mid tier. Core decisions, key judgments, cross-domain reasoning: strongest tier. Each tier is a "component version," chosen according to what the task actually needs.

Programmers in 1975 made this choice every day — choosing between a fast or slow subroutine. In 2026 they choose a model. The principle is the same: not all work is worth throwing the most expensive resource at, and not all work can be done with the cheapest resource — you need an architecture that can wisely tier its choices.

This tiering isn't something a harness can do automatically — it needs the architect to design it explicitly. Which task goes to which tier, how to switch between tiers, how to escalate or downgrade when the wrong tier is chosen — these are all design decisions, and the quality of these decisions directly affects the system's total cost. Claude Code's earlier answer was to use Haiku, the lowest-cost model, uniformly. That produced a type-annotation task that gave me an all-`any` implementation, which I had to throw out and redo. When I tried Fable a couple of days ago, I found it switched to using Fable itself for all sub-agents uniformly, so a single review burned through half of a five-hour quota in a few minutes.

Brooks says a library's components should have fast and slow versions so the programmer has room to choose. In 2026 this principle's advice for the agent architect is: equip your agent system with a tier-switching mechanism — don't let every task be stuck running on the same tier. This is a concrete tool for Chapter 5's budget discipline.

---

## The Representation of Data Is the Essence of Programming

In this chapter Brooks says a line that has traveled fifty years: the representation of data is the essence of programming.

Here's the context. He's discussing "strategic breakthroughs" — the key improvements that suddenly make a program much faster and smaller. He says these breakthroughs sometimes come from a new algorithm, but more commonly, and more profoundly, they come from re-expressing the data. The same data, recorded in one representation, requires complex logic for the program to process; switch to a different representation, and the program becomes bizarrely simple, and performance improves dramatically too.

A classic example: a program needs to frequently check set membership (is this thing in the set or not). Stored as an array, each check is a linear search. Switch to a hash table, and the check becomes constant time. The program's logic gets simpler, the code gets shorter, it runs faster, and it uses less memory — every metric improves at once. This isn't an algorithmic improvement; it's an improvement in data representation.

Brooks says this kind of improvement is worth far more than ordinary optimization, because it isn't "doing an existing operation faster" — it's "making a whole class of operations unnecessary in the first place." It cuts away an entire layer of complexity.

This proposition is alive and well, not aged a day in fifty years. My own deepest personal experience of it came while building my own documentation tool: re-expressing what had been stored as flat text into a tree with stable addresses. Several problems that had tangled me up for a long time — locating things, referencing things, auditing things — were mostly dissolved at once. Switch the representation, and a whole batch of problems stop being problems — this saves far more effort than any of Brooks's "improvements in technique."

This proposition has an upgraded version in the agent era. An agent's entire world is the context it's fed, and the form in which the same thing gets presented (a table or prose, with or without examples, constraints first or goal first, key information at the start or the end) directly determines the distribution of its behavior. A stuck task is often untangled by switching representation, and hammering the prompt harder often does nothing.

A concrete example. You want an agent to extract a few dozen data points from a long document. You could phrase it in natural language: "please extract all the dates and amounts." The agent can do this, but the output format is unstable, possibly looking different every run. Rephrase it: "please fill in the following table, one row per extracted item, columns for date, amount, and source paragraph," with a table template attached. This phrasing gives the agent a clear output structure, and the output immediately becomes consistent, parseable, checkable. Same job, two representations, an order-of-magnitude difference in result stability.

The representation of data is the essence of programming. The representation of context is the essence of orchestrating agents. In 2026, these two sentences are two phrasings of the same thing.

---

## Coda

In 1995, Brooks himself signed this chapter's death warrant, on the grounds that "memory got cheap." That verdict was correct at the time: by 1995, memory constraints genuinely were no longer the primary design driver in the software industry.

But Brooks's bracketed self-assessment is a verdict about a specific vehicle, not about the underlying principle. The principle is "a scarce medium needs careful management," and this principle doesn't fail just because memory got cheap — it simply waits to be reactivated by the next scarce medium to come along.

In 2026, the next scarce medium has arrived: the context window. Every principle in this chapter (set a size target, control size, invent methods to reduce size, watch for local optimization, invest in representation) holds all over again, unchanged. And it matters even more than in 1975, because the difference between good and bad context management can produce a tenfold difference in the bill and a several-fold difference in output quality.

Brooks's 1995 verdict needs to be overturned. This chapter shouldn't be skipped — it's one of the chapters in *The Mythical Man-Month* that maps most directly onto the agent era.

There's a more general lesson buried here. When Brooks judged a chapter obsolete, he was judging the vehicle (1975's memory, a specific object), not the principle (the abstract law that a scarce medium needs management). The same abstract law recurs on different vehicles over and over, and each recurrence needs a body of knowledge suited to its new concrete form.

What's the industry's next scarce medium? Maybe it's agent attention bandwidth (how many agents one person can manage at once — a resource whose ceiling is currently being approached). Maybe it's judgment bandwidth (how many high-quality decisions one person can make in a day — a number far lower than people imagine). Maybe it's review bandwidth (how long it takes a human to read through one piece of agent output — growing linearly with output volume). Every one of these will become the host for the next round of "ten pounds in a five-pound sack."

When Brooks wrote this chapter in 1975, he probably didn't realize he was actually discussing something more abstract than memory — the question of "how any scarce medium gets managed in software engineering." Because he didn't realize it, he judged himself wrong in 1995. But as readers, we can do that more abstract reading on his behalf, and reread this chapter every time a new scarce medium appears.

The next chapter discusses a more general problem: how do you organize all of a large project's decisions, changes, schedule, organization, and goals into one queryable whole? For Brooks this is the documentary hypothesis. Chapter 10 is the methodological hinge of the whole book.
