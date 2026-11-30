# Chapter 8 · Calling the Shot

When Brooks wrote this chapter in 1975, software engineering lacked reliable estimation baselines. Managers guessed by instinct, programmers quoted best-case schedules, and actual durations routinely ran two, three, or ten times over estimate. Brooks gathered every raw dataset he could find—Portman, Aron, Harr, internal OS/360 figures, and Corbató—laying the empirical foundation for later models such as COCOMO, function points, and agile velocity.

Fifty years of data gradually made traditional software estimates manageable. Once agents entered the workflow, those baselines broke overnight: a three-hour estimate stretches into a full day, a one-day estimate finishes in three hours, and a week-long task stalls halfway. The discipline's baseline is being rebuilt from scratch.

## Coding Time vs. Total Schedule

Brooks noted plainly that estimating coding effort and multiplying by a fixed factor for other phases does not yield an accurate total schedule. Coding's share varies widely across projects, and discussion, testing, deployment, and debugging follow their own dynamics.

In the agent era, coding's share approaches zero. Writing this book illustrates the skew: structuring arguments, choosing phrasing, and organizing chapters took days; dictating ideas while an agent drafted all eighteen chapters took fifty minutes in total; reviewing, fact-checking against Brooks, and revising took longer than the first two phases combined.

Coding behaves identically. An agent may generate a feature in five minutes, while clarifying requirements, verifying logic, and integrating into the existing system easily take an hour each. No constant multiplier applied to five minutes predicts those three hours.

## The Toy-Task Extrapolation Trap

Brooks warned that data from small standalone programs cannot be extrapolated to programming systems projects. Today's worst estimation failures come from extrapolating demo timings onto real engineering work—crossing the gap of Chapter 1's ninefold matrix.

Watching a demo build a web app in thirty minutes makes an internal company tool look like a one-day job. Day one produces a local prototype; day two stalls on the company's custom OAuth; day three hits an internal fork of an older database lacking public docs; the next week goes to a non-standard Kubernetes cluster where every agent suggestion needs manual repair. Three weeks later, the tool is still not in production.

Demos use mainstream stacks inside the model's training distribution; production systems are full of legacy constraints and private conventions outside that distribution, where efficiency can drop by one or two orders of magnitude. The practical antidote is mundane: before estimating, run a small slice of real work in the real environment to observe where the agent stalls. A trial costing a few dimes prevents weeks of schedule drift.

## Power-Law Growth

Brooks cited data showing effort grows as a power law of program size with an exponent around 1.5 (Boehm later estimated 1.05 to 1.2). Whatever the exact exponent, being greater than 1 means superlinear complexity: doubling size more than doubles effort.

In the agent era, superlinear growth shows up in the decision space. A project requires $N$ coupled decisions whose options branch exponentially. Two strategies exist:

- **Top-down pruning**: Making high-level judgments first cuts whole subtrees at once, behaving roughly like $O(\log N)$ with estimable cost and duration. Human-in-the-loop workflows follow this path.
- **Exhaustive sampling**: Generating candidates until one passes eliminates only single leaves inside an $O(2^N)$ space, leaving no predictable upper bound on runs or API bills. Fully autonomous sampling systems run up steep bills for this reason.

## Coding's Shrinking Share

Brooks cited Portman's finding that full-time programmers spent only 50 percent of their time on programming and debugging, leading to Brooks's well-known schedule split: 1/3 planning, 1/6 coding, 1/4 component testing, 1/4 system testing.

In 2026 agent-assisted development, coding often drops below 1/30 of total effort:
- Requirement discussion (planning): hours to days, human-led;
- Architecture and interface alignment (planning): hours;
- Agent coding: minutes to hours;
- Output review (testing): comparable to coding time;
- Rework (testing): half to equal the review time;
- Integration and deployment (system testing): dependent on environment standardization.

Estimates must therefore target how long it takes to think through the requirement, verify correctness, and integrate—rather than how long the agent takes to emit code.

## The Record-Keeping Tradition

Portman's and Corbató's specific numbers are obsolete, yet their habit of keeping careful logs remains essential. Agent engineering in 2026 sits where software engineering sat in 1975: no shared baseline, mostly anecdotal claims. Keeping a simple spreadsheet of task name, start and end times, token cost, key judgments, and outcome builds a reliable personal baseline within a year.

## Another Jump in Abstraction

Brooks cited Corbató's observation that appropriate high-level languages raise productivity roughly fivefold: lines written per day stay constant while each line expresses more functionality. Natural-language prompts represent another jump—twenty words replacing hundreds of lines of Python. Yet the ceiling remains Brooks's 1986 boundary: higher abstraction removes expression complexity while conceptual complexity stays intact. As "how to write it" vanishes from the ledger, only the hardest-to-estimate work—deciding what to build—remains.

## Summary

Traditional software estimation took fifty years to mature; agent-era estimation is just beginning. Until empirical baselines accumulate, the most honest estimate is: "I cannot estimate this accurately yet—let us run a small slice of the real task in the real environment first."
