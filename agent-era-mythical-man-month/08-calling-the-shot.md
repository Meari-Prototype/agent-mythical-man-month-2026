# Chapter 8 · Calling the Shot

In this chapter Brooks handles a problem almost nobody faced squarely at the time: how long will a software project take, and how do you estimate it?

The state of this problem in 1975 was dire. Managers estimated by gut feeling, programmers estimated with optimism, clients estimated with hope, and then everyone was wrong. Some projects actually took twice the estimate, some three times, the worst ten times. This wasn't an outlier — it was the norm. The whole discipline had no systematic data baseline, no usable estimation model, and couldn't even answer the question "how long should this take."

Brooks says that for a discipline to be able to estimate, the first step is for someone to keep records. Not big-picture records ("this project took so many person-months"), but detailed ones (of these several hundred procedures, how many hours did each step take; of these dozens of modules, what was the size of each; of these years of output, what percentage of a programmer's day was actually spent coding). Almost nobody kept these detailed records systematically before 1975. In this chapter Brooks lists every data point he could find: Portman's data, Aron's data, Harr's data, internal OS/360 data, Corbato's data. These data points look painfully crude by today's standards, but they're the first cornerstone of software engineering as a discipline. The Boehm model (COCOMO), Function Point analysis, and agile point estimation that came later all grew out of this batch of crude raw data.

Fifty years on, the estimation discipline matured. At least within traditional software development, we roughly know "a medium-complexity feature is roughly so many person-days," "a new module is roughly so many person-weeks," "a mid-size project is roughly so many person-years." These numbers are all imprecise, but all fall within an acceptable margin of error.

Then agents arrived and reset the entire ledger.

Everyone reading this book today can attest to this: over the past two years, nobody has been able to reliably estimate how long "doing X with an agent" takes. A three-hour estimate turns into a full day; a one-day estimate gets done in three hours; a one-week estimate ends up simply abandoned. This isn't a problem with any one person's estimation ability — it's the whole discipline's baseline being rewritten.

What this chapter discusses is: what does the estimation discipline look like in the agent era, why is it so hard, and who should start keeping records?

---

## You Cannot Extrapolate Backward from Coding Time

Brooks said something worth restating word for word: an estimate of the coding portion alone, multiplied by a relative coefficient for the other parts, cannot yield a precise estimate for the whole job.

Here's what this means. You estimate a piece of code will take two days to write; you can't get the total time by a simple multiple like "coding is 1/6 of the total work, so the total is 12 days." Because the coding share varies enormously across projects, and the share of other work (discussion, testing, deployment, debugging) varies enormously across tasks too. Extrapolating with an average coefficient just gets you a meaninglessly average number.

Brooks's lesson: estimate from "all the procedures in this specific task," not from "coding × coefficient." Ask "what things do I need to do in this project, and roughly how long does each take," not "how long is coding × some magic coefficient."

This proposition holds even more forcefully in the agent era, for a different reason.

The 1975 problem was "the coding share varies project to project." The 2026 problem is "the coding share tends toward zero."

Take my own writing of this book as an example. Structural discussion, deciding on terminology, chapter planning took a few days; each chapter's draft was me dictating a few ideas, and the agent typing out all eighteen chapters (coding) took only fifty minutes; while acceptance (reviewing, revising, comparing against the real original text, judging whether it holds) took longer than the sum of the previous two. In this ratio, the coding share is almost zero, because almost all the "typing" was done by the agent.

Now if you estimate using the agent's typing time as "coding time," you get an absurd conclusion: this book should have taken fifty minutes to write. This absurd estimate goes wrong by conflating "coding" with "the whole job." Within the whole job, coding is only the cheapest part. The real work is judgment: what each passage should say, where each argument starts and ends, whether each revision makes the argument clearer. This judgment can't be delegated to an agent, and there's no coefficient you can apply to it.

Brooks's "you can't extrapolate backward from coding" was, in 1975, a warning to managers who estimated using coding time. In 2026 the same warning applies to developers who estimate using "the time it takes the agent to help me write the code." You think writing this feature will take the agent five minutes; in reality you'll need an hour to think through what to write, an hour to verify it wrote it right, an hour to integrate it into the system. Five minutes is coding; one hour times three is everything else. No multiple of five minutes gets you those three hours.

---

## The Trap of Extrapolating from Toy Tasks

Brooks says data from building small standalone programs doesn't apply to programming-system products. This sentence needs re-reading in the agent era.

Extrapolating from demo data is the single biggest estimation accident in the industry right now.

The distance between "an agent succeeds at a toy task" and "an agent can deliver a product" is exactly this line that can't be extrapolated across, plus the ninefold matrix from Chapter 1.

Scenario: you see a demo — some agent builds a runnable web app in thirty minutes. You think: "so if I use the same agent for our company's internal tool, that should take about a day."

A day later, the agent has produced a prototype that runs on your machine. Another day, you want to hook it up to your company's auth system, and the agent gets stuck for half a day, because your company uses an internal OAuth setup that wasn't in the agent's training data. Another day, you want it to connect to the company's database, and the agent spends a long time fumbling with the connection method, because you discover your database is a fork of some old version of some software, with almost no community documentation. A week later, you want to deploy it to the company's Kubernetes cluster, and the cluster's config files are nothing like community standards — every one of the agent's suggestions needs manual correction from you. Three weeks in, you're still in the integration phase, and the product still isn't live.

This isn't the agent being bad — it's that "toy-task data" and "the thing you're actually trying to do" sit in two entirely different complexity regimes. Every step of a toy task is within the agent's training-data distribution (because demos always use the most mainstream tech stacks and most standard patterns); every step of your actual project is outside that distribution (because your company's tech stack carries a huge number of private conventions). An agent's efficiency inside the distribution is extremely high; its efficiency outside the distribution craters. This efficiency gap can reach tenfold or even a hundredfold, but nobody demonstrates that in a demo.

So every estimate of "I saw a demo do X, so I'm guessing my doing Y takes about the same time" is stepping on this un-extrapolatable line. Brooks said in 1975 this line shouldn't be stepped on; in 2026 the line is in the exact same place, only thousands of times more people are stepping on it.

The remedy is "run a piece of real work first, then estimate." Give the agent a real, small slice of your actual project (not a toy version), see how it does, and use that observation to estimate the larger task. This "run a real slice first" costs a few dozen cents, and can save weeks of estimation error. This is currently the best estimation method available, but few people use it, because everyone's used to extrapolating from demos.

---

## Power-Law Growth

Brooks cites the data of his time to say that program development effort grows as a power law with program size, with the exponent around 1.5.

This means: when program size doubles, effort grows by more than double. Something of size 1 takes 1 unit of work; something of size 2 takes 2.8 units (if the exponent is 1.5); something of size 4 takes 8 units. This "more than doubling" is the mathematical root of why software projects "seem to grow only a little but take much longer."

There's always been dispute over the exact value of the exponent — Boehm's later data put it at 1.05 to 1.2, milder than the estimate Brooks cited at the time. The exact value of the exponent isn't the point; the point is that it's greater than 1. Software complexity grows superlinearly, and that hasn't changed in fifty years.

This proposition has a new reading in the agent era, worth stating on its own.

Picture a decision space. You're working on a project with, say, N judgment calls to make. These calls aren't independent: the answer to each one affects the options available to the calls after it. The whole decision space grows exponentially with decision depth, because each judgment call opens new branches.

Traditionally there have been two ways to cope: one is front-loading decisions (Brooks's advocated top-down approach) — make the big judgment calls first, prune away most of the branches, and do detailed work only within the small number of branches left. This strategy pushes the exponent's base down. The other is exhaustive sampling — randomly try various combinations across the whole space, hoping to hit a good one. This strategy runs straight at the exponent.

In 1975 only the first was feasible, because compute was too expensive to afford exhaustion. In 2026 both are feasible, because agents make "try once" cheap. This has split the industry into two schools. The human-in-the-loop school follows Brooks's old road: use judgment to compress the space. The fully-autonomous school follows the sampling route: use compute to compress the space.

The two schools' estimation methods are entirely different. The judgment-compression school estimates "how many high-quality judgment calls do I need to make," with each call taking constant time. The sampling school estimates "how many samples do I need to run to hit an answer," with each sample taking constant time.

The problem is, the sampling route's estimation baseline basically doesn't exist. You don't know how many runs it'll take before you start. All you can do is start running, and run until it succeeds or the budget runs out. This is why fully-autonomous agent systems often become extremely expensive in practice: their cost has no estimable upper bound.

Brooks's exponent of 1.5 corresponds precisely, in 2026, to this problem: a real problem's solution space grows exponentially with decision depth, while the time budget is constant. Of the two coping strategies, human-in-the-loop pushes the exponent's base down (each judgment call clears an entire layer of the tree); fully-autonomous absorbs the full exponent (each attempt clears only one leaf). The former can be estimated; the latter cannot. You can estimate how many steps an O(log N) process needs; you cannot estimate how many steps an O(2^N) process needs.

This insight isn't just about estimation — it's about the fundamental economic difference between two system architectures. It's worth remembering.

---

## The Coding Share Tends Toward Zero

Brooks cites Portman's data that a full-time programmer spends only 50% of their time actually programming and debugging. The remaining 50% goes to other things: meetings, writing documentation, assembling hardware, going to the cafeteria, handling organizational matters.

This 50% shocked managers in 1975. Their instinct was that a programmer should spend 90% of their time writing code — after all, they were paying for a "programmer," and a programmer should be programming. The measured 50% forced them to reconsider their understanding of productivity.

Brooks's schedule-allocation rule of thumb (1/3 planning, 1/6 coding, 1/4 component testing, 1/4 system testing) grows out of this 50%. Coding isn't the primary work — it's a moderate share among a series of tasks.

In 2026 this number has an extreme sequel.

For developers collaborating deeply with agents, coding's share of total work has dropped from Brooks's 1/6 to nearly zero. Because almost all the "typing" is now done by the agent, and the human side spends all their time discussing, deciding, reviewing, integrating.

A typical time ledger:

Requirements discussion (planning): a few hours to a few days, depending on project complexity. This is the most time-consuming part, and no agent can substitute for this time.

Approach discussion (planning): a few hours, discussing architecture, interfaces, boundaries with the agent.

Agent coding: minutes to a few hours, depending on feature size.

Reviewing output (testing): the same order of magnitude as coding time. You need to see what the agent wrote, whether it's right, whether it matches what you wanted.

Revision, rework (testing): dealing with problems found in review, usually half to the same magnitude as the review time.

Integration, deployment (system testing): no predictable number for this — it depends on how standard your environment is.

Add all this up, and Brooks's 1/6 coding becomes 1/30 coding or less in the agent era (sometimes the agent has directly finished changing the code before you've moved on to discussing the next problem). This is a startling shift of center of gravity, but it proves exactly what Brooks judged back in 1975: when he compressed coding down to only 1/6, his peers generally thought he'd underestimated it too severely (convention at the time reserved half the schedule for coding). Looking back now, even 1/6 seems like too much.

Brooks's insight that "coding is not the primary work" has become literally true in 2026. What fills the remaining time? Basically the same things as in 1975: thinking clearly, writing clearly, seeing clearly, fixing clearly. The whole center of gravity of the work sits outside coding.

This has a direct corollary for estimation: when estimating an agent project's time, don't estimate "how long will it take me to have the agent write this code" — estimate "how long will it take me to completely understand what this code should do, and verify it did it right." The former number is meaningless; the latter is the real amount of work.

---

## The Record-Keeper's Tradition

The specific numbers from Portman, Aron, Harr, Corbato and others that Brooks lists in this chapter are all dated today. But the value of the act of record-keeping hasn't aged a single day.

Let me first say something about the tone in which Brooks discusses this. His point isn't "look, this data tells us the truth" — it's "look, someone was willing to keep records, and that's where a discipline begins." He records these people's names one by one, because at the moment software engineering was just forming as a discipline, their records were its first raw data. Without their crude records, there would be no mature estimation models later on.

The agent era of 2026 sits in the corresponding stage of the software engineering discipline circa 1975: the data baseline is zero, the estimation discipline doesn't exist. Every claim in the industry about "how many hours it takes to do X with an agent" is someone's gut feeling, with no reproducible data behind it.

This isn't anyone's fault — it's an inevitable stage for any discipline. Any new field's estimation discipline has to pass through a period of "no data, only intuition," before a few people willing to carefully keep records break the deadlock.

One of my implicit goals in writing this book was to be one of those record-keepers. Every time I discuss a concrete feature with an agent, I try to record the time spent; every draft revision, the word count changed; every review, its duration; every API bill, the exact figure. Individually these numbers mean little; accumulated across dozens or hundreds of entries, they become this new discipline's first batch of raw data.

If you're working on an agent project too, I strongly recommend you start keeping records today. It doesn't need to be complicated — a simple spreadsheet will do: task name, start time, end time, agent usage (tokens or API cost), a brief note on your judgment calls, the result. Spend a few minutes a week entering it, and a year from now you'll have hundreds of entries of estimation baseline for your own project — more accurate than any industry report.

Record-keeping isn't documentation — it's the foundation of a discipline. Brooks's dry paragraphs introducing Portman and Aron read, fifty years later, as the most moving record of "a discipline being born."

---

## Yet Another Leap in Abstraction Layer

Brooks cites Corbato's data that using an appropriate high-level language can boost programming productivity fivefold. The mechanism behind it: the number of statements a programmer produces per day is roughly constant, but the higher the language's level of abstraction, the more gets done with the same number of statements. Productivity measured per statement is unchanged; productivity measured per feature doubles with each leap up the abstraction ladder.

This means: going from assembly to C roughly doubles productivity, from C to Java roughly doubles it again, from Java to Python doubles it again. The effect of each leap is similar: you don't need to write more code, but each line of code does more.

A natural-language prompt is yet another leap. Going from Python to "I want something that does X" is yet another fivefold (maybe more). The reason is simple: you write twenty words like "build a searchable REST API using aiohttp and sqlite," and the equivalent Python code is several hundred lines. You didn't write any of those lines of Python, because the agent wrote them for you. This is the same proposition of Brooks's being fulfilled again on a new vehicle.

But the boundary of this fivefold gain has to be drawn using Brooks's own words from 1986's "No Silver Bullet." A high-level language eliminates the complexity of expression; the complexity of conception stays exactly where it was. His judgment there is precise to the point of being bracing: software's fundamental difficulty lies in deciding what to say, not how to say it.

The prompt has pushed the cost of "how to say it" to its lowest point in history; "what to say" has, for the first time, become the sole big-ticket item on the cost sheet.

The estimation implication of this shift can be sketched as a rough line. In 1975, estimating a software project's time split roughly 30/70 between "thinking clearly about what's wanted" and "writing it out"; in 1995, roughly 50/50; in 2015, roughly 70/30; in 2026, "writing it out" has, for the first time, nearly vanished from the cost sheet.

Brooks's fivefold productivity boost was never free — it just moved the effort from one place to another. And the direction it moves is always from "how to say it" toward "deciding what to say." This direction is exactly the line he drew in 1986; the leap in abstraction layer can only walk along it. Walk this step to its end, and the next step goes back to the very top: how do you figure out what you actually want to do. And this step cannot be solved by a leap in the language layer, because it doesn't live in the language layer. It lives in the layer of human judgment.

This is the real problem the estimation discipline faces in 2026: the things we can estimate keep shrinking, because they're increasingly concentrated in the inherently unestimable activity called "judgment."

---

## Coda

Throughout this chapter, Brooks's tone in handling the estimation problem is consistently humble. He doesn't say "here's a reliable estimation method for you" — he says "our discipline hasn't matured yet, let me lay out all the data I have, for you and me to reference together next time we estimate."

Fifty years on, traditional software estimation has become a mature discipline. The estimation discipline of the agent era has only just begun, sitting in the corresponding stage of 1975. We don't know how long things "should" take, because we don't even have a baseline yet.

Building a baseline requires two things: a batch of people willing to keep records (whether solo developers, company teams, or academic researchers), and time to accumulate (roughly ten to twenty years, depending on how fast the industry's form evolves). Anyone can contribute to the first. The second requires patience.

The subtext of this chapter is: only by keeping records can you estimate, and only by estimating can you manage. This chain applies even more in 2026. Because agent projects that can't be estimated are crashing everywhere right now, and users, clients, and investors haven't yet realized this isn't "programmers slacking off" — it's this discipline sitting at a primitive stage. Not until someone starts seriously keeping records for the agent era, models start emerging, and estimates can give meaningful ranges — only on that day will software engineering have completed this round of its generational transition.

Before that day arrives, the most honest estimation method is "I don't know, let's run a small real slice of work and see." This is more reliable than any confidently optimistic estimate.

The next chapter discusses a related problem: beyond time estimation, a software project also has to deal with "scope control" — how to fit the features that should exist within limited resources. In 1975 this problem was called ten pounds in a five-pound sack. Chapter 9.
