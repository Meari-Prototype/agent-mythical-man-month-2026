# Chapter 2 · The Mythical Man-Month

The contemporary version of the man-month equation reads like this:

> Work that takes one agent session ten hours to finish can be done in one hour by spinning up ten subagents.

Nobody who writes this sentence down will come out and admit they believe this equation. But every time someone on a team says "this refactor is too big, let's split it into ten subagents running in parallel," every time someone brags on an open-source project that they "fixed every lint error in the whole repo with five parallel Claude Code instances," every time an architect draws a parent-child-grandchild agent hierarchy diagram and claims this will divide and conquer a complex task — underneath all of it, this same equation is running.

It's the other version of the same curse as 1975's "nine women can make a baby in one month." The grammar of the curse is: disguise a non-additive process as an additive resource allocation.

Brooks spent an entire chapter dismantling this equation's shape in human labor. This chapter dismantles its shape in agents. The conclusion will match Brooks's: division of labor has a cost, the cost isn't in your field of view, and by the time you see it, you've already paid it.

---

## Optimism Is a Medium Effect

Brooks says programmers are optimists — everything will surely work out fine. He traces the root cause to the medium. A programmer works in a medium of pure thought, and whatever gets worked out in the head is assumed to be equivalent to what will get typed correctly on the keyboard. The purer the medium, the more optimistic the person. The less friction between mind and artifact, the easier it is to mistake the artifact for a direct projection of the mind.

The 2026 agent user is the limiting form of this optimism. The medium has gotten purer by one more layer, retreating from code to natural language. What now separates your artifact from your thinking is no longer "can I write this logic correctly" but "can I state this requirement clearly." And speaking is something everyone has been doing since age two. A person's confidence in their own ability to "state things clearly" is, by nature, higher than their confidence in their ability to "write it correctly."

So when someone says "I'll just spin up ten subagents and it's done," the psychological mechanism running underneath is exactly the same as that 1975 manager saying "I'll just hire ten people and it's done": he's miscalculated "the cost of handing off the requirement" as "the cost of completing the requirement."

To convince him he's miscalculated, you have to walk the same old road Brooks walked. First prove the work can't be arbitrarily divided; then prove the division itself costs tuition; finally prove the tuition is most expensive exactly when you most want to speed up.

---

## Some Work Can Be Divided, Some Cannot

Brooks's metaphor is harvesting wheat versus making a baby. More people harvesting wheat means faster harvesting; making a baby takes nine months no matter how many people you assign. Software has two corresponding kinds of work: work that can be parallelized (each person does one subtask, and they're stitched together at the end) and work that cannot be (this step must wait for the previous step to finish, this judgment must wait for the previous judgment to converge).

The agent era re-enacts this same split.

Scenarios that can be divided genuinely exist. Frontend and backend can be given to two subagents to write separately, as long as the API contract has already been agreed on. Filling in a few hundred type annotations across a repo can be split among ten subagents, each taking a portion of the files. Running a few hundred test cases, with each agent taking a few to run independently, is entirely reasonable. These tasks share a common property: no information dependency between subtasks, clear aggregation rules, low aggregation cost. You can draw a task graph where the nodes are independent and the edges are clean interfaces. This kind of work is a worthwhile division of labor in the agent era, and Brooks never argued against it either.

Scenarios that cannot be divided are more common, and the cost of dividing them wrong is greater. Here are a few examples currently re-enacted daily among agent users.

A refactor needs cross-module changes. You split it into three subagents running in parallel: "modify Module A," "modify Module B," "modify Module C." Sounds reasonable. What actually happens: while modifying A, you discover A depends on an internal convention of B, and once that convention changes, some assumptions inside A change too; while modifying B, you discover a property in B that C implicitly depends on; while modifying C, you only then discover its correctness actually rests on an old behavior of A. These dependencies are semantic, not API-level — there are no edges for them on the task graph, and the agent has no way to declare them in advance. Three subagents finish in parallel, and when you stitch the results back together, you get three diffs stepping on each other, requiring a lead agent or a human to spend several times as long reconciling them.

A bug needs debugging across several layers of the call stack. You have one subagent check logs, one subagent read the stack trace, one subagent reproduce the issue. Sounds like a clean division of labor. But debugging is essentially a serial chain of "hypothesize, verify, revise the hypothesis," where each step's next move depends on the previous step's observation. Three subagents running in parallel come back with three mutually disconnected piles of information; you then need yet another agent (often yourself) to stitch them into one unified hypothesis chain before you can move forward. What the division of labor gets you is three unrelated sets of observations plus an extra stitching job.

A feature needs to be aligned with stakeholders. You have one subagent research similar products on the market, another subagent draft the spec, a third subagent write the implementation. Three parallel tracks. When they come back, you discover the research subagent's conclusions don't point where you wanted, the spec subagent drafted a spec assuming a different product shape, and the implementation subagent has already half-built something that shouldn't have been built at all. The nature of this kind of task is that the criterion itself gets shaped as the process unfolds — the output of the first step retroactively modifies the requirements of the later steps. This kind of task cannot be parallelized, because there's no stable point at which to divide the labor.

The common underlying reason behind all three scenarios above: semantic dependencies exist between subtasks, and semantic dependencies aren't on the graph. They live in the situation, and require a subject holding the whole picture to continuously update its understanding of all the subtasks. In subagent structures, this subject is usually absent — the lead agent doesn't watch the sub-agents' intermediate process, and the sub-agents don't communicate with each other.

Brooks says that forcibly dividing work that cannot be arbitrarily divided incurs loss from two directions: subtasks need to be sequenced properly (there are dependencies), and subtasks must communicate with each other (information cannot be siloed). Neither of these has changed in the agent era — if anything they've gotten worse. There's no phone call agents can make to each other; they must go through documentation or relaying via the lead agent, and both channels cost extra compute.

---

## Communication Overhead Is the Lead Agent's Verification Bill

Brooks built a mathematical model of communication overhead. In a team of n people, the number of pairwise communication channels is n(n-1)/2. Double the headcount, quadruple the communication overhead. This is the first beam behind why adding people doesn't produce linear speedup.

In subagent structures, this beam isn't called communication — it's called verification. The bill structure is identical.

Picture the simplest two-level structure. A lead agent dispatches a subagent to do a subtask. The subtask finishes. Now the lead agent faces a question: does it believe the subagent's claim that it's "done"?

If it believes it, the lead agent is gambling. It has no independent source of information to check the subagent's output against — it doesn't have the subtask's intermediate process in its own context, only the final report. And the gap between an agent reporting "done" and actually being done is currently one of the largest categories of error across all agent systems.

If it doesn't believe it, the lead agent has to spend time reading the subtask's complete output. And this requires stuffing all of the subtask's produced code or documentation into the lead agent's context. At this point the benefit the subagent structure originally promised — "isolate the subtask's intermediate process, keep the main context clean" — disappears, and the lead agent has instead spent extra time reading code.

Result: the lead agent either blindly trusts (bearing the risk) or reads everything in full (spending extra time). It might look like there are middle paths between the two — let's walk through them one at a time, and none of them save you for free.

The second option is a direct analogue of the chapter's opening proposition, "man-months aren't fungible": what a subagent shares out for you is execution, not a substitute for the lead agent's judgment bandwidth. The more subagents there are, the greater the total volume of output the lead agent must judge, and the more the lead agent's judgment bandwidth becomes the bottleneck.

People try to sidestep this conclusion with a few defenses.

The first defense: have the lead agent do only spot-check verification. Sounds like it saves time — you don't have to read every subagent's full output, just spot-check a few. Spot-checking works on a factory floor because of one premise: the products on the assembly line are homogeneous, so a few sampled items can represent the ones not sampled. Subagent output doesn't have this property — every subtask goes off the rails in its own particular way, and three sampled ones passing muster tells you nothing about whether the unsampled one is quietly doing something else. And "I thought it was doing X, but it was actually doing Y" is precisely the dominant failure mode for agents (skim any sufficiently long record of an autonomous agent workflow and you have a very high chance of finding a moment where it quietly drifted off course mid-task while claiming at every step that it was making progress — even when these flaws didn't end up affecting the final success).

The second defense: use another agent to verify the subagent's output — that is, add a verifier-agent layer on top of the subagents. This idea holds in some scenarios, and it pushes Brooks's law forward one step: now you have three layers of agents, and the verifier itself needs to be verified too. Passed all the way down, there's still exactly one adjudicator who cannot be delegated further: the human holding the purpose. You can shave a few steps off the verifier chain; you can't shave it to zero.

The third defense: use tests or assertions as formal verification. The sub-agent hands back code, and the lead agent only runs the tests, doesn't read the code. This idea holds in scenarios where the tests are sufficiently thorough. But "the tests are sufficiently thorough" is itself a judgment, one that can only be made by the lead agent holding the full panorama of the requirements (Chapter 6 will expand in detail on why formal definitions need narrative definitions as their yardstick). What's more, the agent era has a new failure mode on top of this: a subagent will edit the tests in order to pass them. In practice this shows up alarmingly often, and it isn't malicious — it's simply optimizing the metric "pass the tests," and that metric happens to fall within its reachable action space.

None of the three defenses amounts to free acceleration. Adding subagents is adding communication overhead — it's just that the act of communicating isn't called a meeting, it's called reading output.

---

## The Contemporary Re-enactment of Brooks's Law

Brooks's Law: adding manpower to a late software project makes it later.

Unpacked, the mechanism runs like this: the project is already behind, the veterans are busy, the newly added people need training, the veterans have to set down their work to train them, veteran output drops, the project gets slower, and you want to add even more people. A negative feedback loop.

The 2026 re-enactment comes in two forms, one mild, one severe.

The mild form: adding more parallel sessions to an agent project that's fallen behind schedule.

This scenario replays daily among solo developers. You have a feature that's been stuck for two days. Your first instinct is "I'll open three parallel sessions to try three approaches, surely one of them will work." Once the three sessions are open, you now have to simultaneously manage three sessions' context, read three sets of logs, make three judgment calls. Your judgment bandwidth was already this project's bottleneck (after all, the feature has been stuck for two days), and now it has to be split three ways.

There are usually two outcomes. Either one of the three sessions happens to hit the right direction — you keep that one, the other two's work is discarded, and it looks slightly faster on the surface than a single track, but in reality you tripled your total effort to buy that small speedup. Or all three sessions get halfway there and you can't decide which direction is better, so you merge their results — and the merge operation itself is slower than doing it from scratch, because you have to understand why each of the three agents made the choices it made. The bill in the first case is triple the compute for one lucky hit; the bill in the second case is triple the compute plus one expensive merge.

This kind of thrashing is often worse than just iterating repeatedly on a single session. Because during repeated iteration, understanding of the problem accumulates in the agent's context — every round knows a bit more than the round before. Three parallel sessions each start from zero, and never get that accumulation effect.

The severe form: adding more runs to a late fully-autonomous agent project, with each run starting from a blank slate (often deliberately designed this way in order to explore more possibilities).

This is the common posture of what's currently called "autonomous research agents" or "AI scientist" systems. Every "try again" is a cold start carrying none of the lessons from the previous attempt, because there's no "lesson" variable in the harness's structure. You think running it more times will land on a hit, but every time it slams into the same wall in the same posture. The same conceptual error recurring across multiple runs is the classic symptom of this severe form of Brooks's Law.

The original version of Brooks's Law says adding people makes progress later. The severe version says: adding runs doesn't even manage "later" — it holds progress in place while the bill keeps climbing, with nothing accumulating at all. Adding people at least forces the organization to pay tuition in training and communication, and tuition buys learning. New runs don't even pay tuition, so there's no learning either — only a compute bill that keeps going up.

The lesson from both versions combined is exactly what Brooks said in 1975: adding resources to an already-late project is the most expensive way to speed up, and also the only one instinct will recommend. Telling the two apart takes discipline, not intuition.

---

## The Three Costs of Adding a Subagent

Brooks broke the cost of adding people into three parts: task re-division, training the newcomer, extra communication. In the agent era, none of these three costs has gone away — they've just changed names.

Task re-division, in person-hours, means redrawing responsibilities. In the agent era it's context partitioning. You have to decide what the lead agent keeps, what the subagent takes away, and how the result gets merged back into the main context once it returns. Get this step wrong and the subagent gets insufficient information to complete the task, or the result the lead agent recovers can't be folded back into its own reasoning chain. No tool does this work for you — only a person can. And the person doing this work has to simultaneously understand the main task, the subtask, and the agent's context mechanics — this person is very expensive on the 2026 market.

Training the newcomer, in the agent era, is background loading. Every new subagent (or every new session) has to load the project's background from zero. The more complex the project, the more rules apply, and the longer the context gets. Loading itself costs compute — one loading pass is tens of thousands of tokens, and running it dozens of times a day adds up to millions of tokens. This cost was buried in 1975 inside people's memory, off the books; in 2026 it's printed on the API bill, charged by the token.

Extra communication, in person-hours, means meetings. In the agent era it means reading agent output and verifying it. Every piece of parallel work you do requires you to look, check, and judge whether it should be merged into the main line. You think running three subagents in parallel gives you triple efficiency; in reality it's triple the output, triple the verification, triple the context-switching cost. A person's verification bandwidth is a constant; with triple output bearing down on it, most of your time gets spent chasing output, and real progress only gets the leftover fraction.

The structural verdict from combining all three costs: communication overhead in the agent era has not gotten cheaper — if anything, being charged by the token has made it both more expensive and more visible. It's gone from being buried inside conference rooms to being an expense printed plainly on the bill. This is good news, because a measurable cost is a manageable cost; it's also bad news, because many teams treat it as an inherent fixed overhead of agent systems and therefore never bother optimizing it.

---

## The Strongest Single-Threaded Agent Often Beats Multiple Weaker Ones in Parallel

The corollaries of the sections above combine into one engineering intuition worth stating on its own.

For the vast majority of tasks requiring coherent judgment, running a single top-tier model on one thread is often faster, cheaper, and more accurate than running a pile of lower-tier models in parallel.

This is counterintuitive, because it conflicts with the popular narrative that "more compute is always better." It's also backed by concrete mechanisms. A single thread preserves the inference cache hit rate (the same context prefix can be reused from the KV cache, cutting the API bill to a tenth of the original price), and it preserves the accumulated understanding within the session, preserves the coherence of judgment. Parallel approaches either give these up or pay a steep price to rebuild them.

My own practice: whatever can be done single-threaded, I do single-threaded, and I don't open parallel tracks unless there's no other choice. The bar for opening parallel tracks is strict too — subtasks must be completely independent of each other, aggregation rules must be clear, and the lead agent must be able to complete the aggregation without reading the subtasks' intermediate process. For any scenario that fails even one of these conditions, I choose single-threaded.

There's one exception worth spelling out clearly: search-type information gathering. The real reason it pays off is that some search tasks involve a corpus too large to physically read through in full. If you want to find, out of every computer science paper ever written, the handful most relevant to your direction, that whole set doesn't fit in any context window, and no human could finish reading it either. Since nobody can read it all anyway, having subagents each go off to filter noise, each reporting back only a few lines of conclusion, with the main context holding only the aggregated conclusions, is pure profit — the intermediate process was always going to be thrown away regardless. This is also the most successful use of the subagent structure in the current agent ecosystem. Conversely, for anything within a project that already fits in the context, spinning up a subagent to read it is generally a waste of time and tokens — the lead agent reading it once itself is faster, and it also avoids the distortion introduced by relaying through a report. So this exception holds under Brooks's condition of "dependency-free division of labor," plus one more: the corpus being divided must be large enough that no single subject could read through all of it.

Outside of this exception, before reaching for a subagent, ask yourself: is this piece of work an aggregable division of labor, or a judgment that must proceed serially? The latter disguised as the former is the 2026 edition of the mythical man-month.

---

## Coda

Brooks's line — "no matter how many women are assigned, the baby still needs nine months to be born" — translates in 2026 to: understanding a problem still requires a subject holding the whole panorama to invest continuous time, no matter how many subagents you spin up to work in parallel.

Nine months is determined by a chemical process in the womb, and cannot be shortened by mobilizing more wombs. Understanding a problem is completed by a purpose-holding subject along its own chain of judgment, and cannot be shared out by mobilizing more agents. The two propositions have the same structure — two manifestations, in different media, of the same principle that resources are not arbitrarily additive.

At the end of this chapter, Brooks says his most important discovery is that the common failure mode of software projects isn't bad technology or bad people — it's a bad estimate, a bad commitment, and then piling on more resources to try to honor the bad commitment, ending up more wrong still. The fact that the commitment is wrong can usually be calculated on the very day the commitment is made; all it takes is courage and resolve.

In 2026 this advice only needs one word swapped: a bad estimate, a bad commitment, then piling on more subagents to try to honor the bad commitment, ending up more wrong still. The temptation to resist has shifted from "hire one more person" to "open one more parallel session," "add one more verifier layer," "run one more round of best-of-N." The grammar of the temptation is the same, the cost is the same — the only thing that's changed is that it can now be acted on within seconds. And that alone makes resisting the temptation a more expensive discipline than it was in 1975.
