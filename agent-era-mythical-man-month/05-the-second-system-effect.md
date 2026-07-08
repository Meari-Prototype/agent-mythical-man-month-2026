# Chapter 5 · The Second-System Effect

What Brooks does in this chapter is pour a bucket of cold water on the "aristocratic" architect from the previous chapter.

The previous chapter just argued: conceptual integrity must be held by one mind, the architect has the authority to make design rulings, and external rules actually liberate the implementer. It sounds like the architect is the hero of this whole system. This chapter, Brooks says, wait — this hero has one specific, predictable, almost inescapable failure mode. Its name is the second-system effect.

Here's the mechanism. When an architect does their first system, they're usually a green newcomer. Limited experience, timid, not much time either. The first system they produce is usually lean, focused on the essentials, restrained. But they're privately harboring a whole pile of "if there'd been time, I'd have added this" and "if I hadn't been constrained by that, I'd have done it this way." These pent-up ideas stay in their head, waiting for the next opportunity.

Then the second system comes along. This time they're the architect, with resources, with credibility, with a say in things. They start stuffing in the pent-up ideas one by one. Each idea looks reasonable on its own (after all, they genuinely felt back then that these things should exist), but together they add up to a feature explosion, mutually conflicting, an unrestrained bloated artifact. This is the second system. It's almost inevitably over-designed, almost inevitably an attempt to please every user who ever felt shortchanged in the past, and almost inevitably the worst work of that architect's career.

Brooks says OS/360 is the textbook sample of a second system. Most of its designers had previously worked on the 1410-7010 generation of disk operating systems — simple and practical; OS/360 was the "this time we're going to get it right" product, and the result was that every "get it right" idea fought for territory within the system, producing something conceptually fragmented and enormously redundant in implementation. People later also often cite 1990s Windows NT as an example of the same type.

This is a law about "designer psychology." It isn't unique to software (an architect's second building, a director's second film, a writer's second novel all show the same crash pattern), but software crashes the hardest because it has no physical constraint: every "feature to add" is addable in a purely mental medium, right up until the system itself collapses conceptually.

Fifty years on, this law hasn't changed. What's changed is that, in the age of agents, it has found several entirely new hosts. You'll catch yourself doing a second system in places you'd never have expected.

---

## Brooks's Five Pieces of Advice for Architects

Before unpacking the new hosts of the agent era, let's cover the advice Brooks gives architects, because reading them today feels like reading something else entirely.

Brooks says a successful architect who wants to influence the implementation team should follow five disciplines. I'll restate them in Brooks's sense:

First, remember that it's the implementer who bears the creative responsibility. The architect can only suggest — cannot make implementation-level decisions on the implementer's behalf.

Second, always be ready to offer one workable way to implement your suggestion, while always being ready to accept a different workable approach the implementer proposes.

Third, keep your suggestions low-key and calm.

Fourth, always be ready to give up credit for the improvements you suggested.

Fifth, listen carefully to architectural improvements suggested by the implementer.

These five were written in 1975 for the relationship between architects and implementation teams. In writing this set of advice, Brooks was thinking about "how to keep a young architect from using their authority to suppress the people actually writing the code."

Reading these five in 2026 produces a strange feeling. They read, almost word for word, like a guide to prompt engineering.

First: don't use the agent as a macro. A prompt that specifies down to every variable name and every line of code structure produces the worst code, because you've stripped away the implementation-level judgment too, and the agent can only mechanically comply, unable to produce an interesting solution (I even go so far as to say, during discussion, don't ask me for function names or exact code — describe the functionality, don't substitute a function name for it).

Second: give a reference implementation, not a dead order. If you want the agent to do something a certain way, the most effective approach is to give it a runnable sample and say "I want something in this style" (even saying "I want the style or architecture of such-and-such application" works, since large models have a concept of many well-known projects), and let it adapt from there. Giving a dead order produces far worse results than giving a sample. At the same time, be ready to accept a solution it comes up with that's different from what you expected but still workable.

Third: threats and all-caps in prompts don't improve accuracy. This has been tested repeatedly across the industry: language like "YOU MUST," "IMPORTANT!," "DO NOT FAIL," or threatening the agent with "serious consequences if you get this wrong," has no clear effect on output quality, and sometimes makes the agent more conservative or more confused instead. Low-key, calm language actually works best.

Fourth: when the agent proposes something better than what you expected, accept it. One of the hardest things to overcome when working with an agent is that, when it gives a solution you didn't anticipate but which is clearly better, your first reaction is "that's not what I wanted." That reaction is wrong. Only by being able to let go of credit for your own approach can you catch what the agent sees and you didn't.

Fifth: read the architectural suggestions an agent proposes carefully. It has seen more open-source code, more patterns, more anti-patterns than any single human. Its critique of your architecture is worth first assuming might have merit, and then deciding whether to adopt.

What Brooks wrote in 1975 was "etiquette for managing the architect-implementer relationship"; fifty years later the original text applies to "managing the human-agent relationship." The grammar of managing intelligence hasn't changed in fifty years. This isn't a coincidence — it's because what Brooks was actually describing is the general principle of "how to let the other party in a collaborative relationship bring their capability to bear." This principle doesn't depend on whether the other party is human or not.

---

## Communicate Early, Communicate Continuously

The first thing Brooks says at the start of this chapter is: communicate early, communicate continuously. He says this gives the architect a better sense of cost and gives the implementer confidence in the design.

In 1975 this took the shape of milestone meetings, formal reviews, weekly reports. By today's standards these forms are slow and expensive, but at the time they were the best form of communication available.

The 2026 conversational collaboration is the limiting form of "communicate early, communicate continuously." The grain of communication has shrunk from "milestone meeting" to "every single reply." Every time you give an agent an instruction and it gives you a reply, that's a complete architectural discussion. You watch implementation progress in real time, give directional adjustments in real time, receive the implementer's feedback in real time. A feedback loop this short would have been unimaginable in 1975.

This proposition holds in the agent era without needing an argument. It holds so completely it nearly overflows: the frequency of communication is so high you have to start worrying about the opposite problem — could too much communication actually undermine the work? Could it interrupt the agent's chain of reasoning? Could interjecting at every single step keep the agent from completing tasks that need coherent, uninterrupted thought?

These questions are all real, and the answer follows directly from Brooks's same five pieces of advice: say less, listen more, give direction rather than orders, be ready to give up your own insistence. There's nothing wrong with the rhythm of conversational collaboration itself — the problem lies in the etiquette between the two collaborating parties. Get the etiquette wrong, and any rhythm falls apart.

---

## The Second-System Effect in Prompts

Now let's cover the first new host of the second-system effect in the agent era: the prompt.

Here's the scenario. The first time you use an agent for some task, you write the prompt simply, because you don't know what pitfalls you'll hit and have no energy to guard against pitfalls you haven't hit yet. You write a few dozen words, the agent does it, success.

This success gives you confidence. You want to systematize this success so it succeeds every time. You start adding things to the prompt: adding output-format requirements (it came out messy the first time), adding edge-case handling (it missed one the first time), adding style conventions (it wrote something off-tone the first time), adding error handling (it didn't handle some error the first time), adding term definitions (it used a word wrong the first time).

Every addition can be justified: "this one is necessary, because last time we didn't have it and it broke." Each one looks reasonable on its own. By the time you're at addition number twenty, your prompt has gone from a few dozen words to a few thousand. You think this is "the more the better" — in reality you're already building a second system.

The symptoms of the second system start to show. Faced with an ultra-long prompt, the agent's behavior becomes conservative and mechanical: it starts strictly following what you wrote, no longer bringing any creative touch. Its ability to handle situations you didn't foresee declines, because your prompt has signaled "strict attention to detail," and it treats every decision as "I'd better follow the rules the user has already written down," and when it hits an undefined case it picks the safest (often the most mediocre) option. On the surface it stops making the previous twenty kinds of mistakes, but underneath it starts making a fresh batch of new mistakes, ones you have no safeguard against because you haven't encountered them yet.

This is the second system. It has installed every "thing I failed to guard against" from the first lesson, at the cost of losing the looseness and creativity of that first success.

Brooks's remedy is self-restraint. He says the architect must keep asking themselves, "is this feature really necessary? What happens if we remove it?" — and must have the courage to remove it.

The self-restraint version for 2026 prompt engineering is: before adding a rule, ask yourself whether this rule is guarding against an extremely rare failure mode. If it is, could it be handled by correcting the individual case in conversation, rather than hard-coding it into the prompt? If it really must be added, could it be added more gently — "usually do it this way, but use your judgment" instead of "you must do this"?

A good long-lived prompt is often shorter than a novice would guess. It writes down only the truly core constraints (safety floors, key interfaces, important terminology), and leaves style and judgment to the agent.

For reference, the project I've written myself is a mid-sized one (close to seventy thousand lines — not exactly small for a solo developer), and I've tried quite a few memory systems (both ones I built myself and Claude Code's built-in one). But in practice, the most important thing still seems to be the corollary of the mythical man-month. The cross-project prompt I use most often reads like this:

"Prioritize thinking through the intent of the instruction I give you, then confirm with me anything you didn't understand or want to confirm, before executing the instruction. Say your doubts out loud, and I'll resolve them."
"Do not write any code until you have 100% confidence in the implementation — keep asking me and discussing until you're certain there's no problem before you write the code."
"Do not execute an action without my confirmation and permission — ask me directly instead."
"Entities should not be multiplied beyond necessity."

---

## The Second-System Effect in Agent Frameworks

The second new host is the agent framework itself.

The "framework" here means the scaffolding layer developers use to build agents: LangChain, AutoGen, CrewAI, various open-source "agent orchestration" projects, or an in-house agent platform a company builds internally. The first version of these frameworks is usually plain: a basic agent loop, a few tools, some prompt templates, enough to run one demo. The developer uses it to produce a first batch of demos, it works well, and then they start on v2.

The v2 plan almost invariably includes: multiple agent types (planner, executor, critic each as their own class), a complex inter-agent communication protocol, task-graph DAG support, a pluggable memory system, multiple planning algorithms, a built-in verifier layer, a customizable scoring function, multimodal support, a visual debugging panel. Every item has its reason. Every item is cool in a demo.

After v2 ships, few people use it. Everyone's still on v1, or just writing their own thing from scratch. Why?

Because v2 is a second system. It stuffed in every "if we'd known agents would be used for this scenario, we should have built this feature," and the result is a feature-complete but not-fit-for-any-particular-scenario abstract framework. When a user wants to do something concrete, they first have to spend a lot of time learning v2's abstraction layer, then discover the concrete thing requires working around v2's abstraction layer to get done at all, and finally give up.

Teams in the industry building agent frameworks, unless unusually self-aware, produce a second version whose level of abstraction is noticeably higher than the first. This isn't coincidence — it's the same second-system effect re-enacting itself across these teams.

The remedy is the same as with prompts: self-restraint. Before adding a layer of abstraction, ask yourself: how many users explicitly need this layer? If there's no explicit user request, don't add it. A good second-version framework is often simpler than the first: it strips out the parts of the first version proven that nobody uses, keeps only the core that's been verified as necessary, and refines that core further. This kind of "simplified v2" is almost nowhere to be found in the industry, because it conflicts with the business logic behind the act of "shipping v2" itself. A team shipping v2 always has to prove to users that "we've built a lot more stuff," and subtraction is never a suitable form for that proof.

Brooks says the second system is the most dangerous system in a designer's career. For a team building an agent framework, your v2 is that dangerous moment.

As an aside, my own project's second system was its memory-system module. And I'm currently planning to cut it.

---

## The Second-System Effect in Your Personal Workflow

The third new host is closer to home: your own personal workflow for using agents also goes through the second-system effect.

Here's the scenario. The first time you use an agent for some kind of work (say, writing a weekly report, fixing bugs, doing code review), you feel your way through it and find a usable pattern: a basic prompt, a rough process, a few frequently used commands. This pattern raises your efficiency.

After a while, you want to systematize this workflow. You start adding things: a set of custom command aliases, a few shell scripts to automate repetitive steps, a "best practices" document recording pitfalls you've hit, a few subagent roles playing different functions, a memory system to carry context across sessions, a checklist to run through before every piece of work.

Every item can be justified: "this one made some past piece of work go more smoothly." But combined, the effect is that before doing actual work, you have to run through your workflow's meta-structure, and this meta-structure itself starts consuming your attention, until eventually the time you spend maintaining the workflow approaches the time you spend on the actual work.

This is the second system. You've fossilized every past lesson, at the cost of losing the direct efficiency of exploratory work: now everything you do has to first pass through the workflow's filter, instead of just being done directly.

There's a ruler for this host that's much harder than "does it feel useful." The preface established a physical fact: every single instruction you type in a conversation is, physically, a separate API call. Workflow automation pushes this fact further — hooks, cron jobs, loops are, at bottom, all mechanisms that fire API calls on your behalf, automatically. Manual calling at least has one natural gate built in: you have to type it yourself, and before typing you weigh whether it's worth it. Automation tears that gate down. So the personal-workflow second-system effect has a form more troublesome than "consuming attention": a batch of API calls that nobody weighed the worth of, firing automatically on a schedule.

So it's fair to say: every step in a workflow should be able to answer, "why is it worth calling the LLM API here?"

Apply this criterion to the currently popular hook, cron, and loop designs, and you easily spot an embarrassing fact: a considerable portion of these calls, at bottom, are just having the LLM read out context it can already see. A scheduled job has the agent "summarize today's commits" every day — but git log already is that information; what the LLM does is paraphrase it. A hook has the agent "check for anything obviously wrong" after every save — the linter and compiler already do exactly this, and deterministically, for free. A loop has the agent "check if CI passed and tell me" every few minutes — a single curl call plus a notification would do. In these steps, no judgment is being made — the output is a restatement of the input. And the irreplaceable value of an LLM call lies precisely in judgment: inducing a pattern that has no ready-made formula, weighing tradeoffs among several conflicting signals, translating situational information into a recommended action. These are things grep cannot write. Wherever a deterministic program can compute the same output from the same input every time, using an LLM isn't just expensive — it's trading determinism for non-determinism: the same commit log can get a different "summary" today than tomorrow, the paraphrase can drop things, and occasionally it'll just make something up. You paid money for a worse cat.

So: LLM calls should only appear where judgment is genuinely needed; wherever a step can be done deterministically by traditional software, give it back to traditional software. This statement doubles as advice for pruning your workflow. Every so often, take stock of your hooks, crons, and loops, ask of each step "why is this worth an API call here," and cut the ones that are just reading context back out loud. Even though this is something you put effort into building, and deleting it feels like waste, an over-engineered workflow is wasting your money and your attention every single day — it's just that the waste hides inside the illusion of "I'm working professionally."

What's left after the cuts is what genuinely needs judgment and a call. Only for those does the next question apply: how much should each call be allowed to spend? That's the budget.

---

## The Discipline of Token-and-Second Budgets

Toward the end of this chapter, Brooks raises something that looks quite technical: assign a priority weight in bytes and microseconds to every feature. He calls this a very valuable disciplining method.

The backdrop was that memory and CPU time on machines of that era were extremely scarce. How many bytes of memory a feature could occupy, how many microseconds it could take to run, was a resource question that had to be planned in advance. Plan it poorly, and as features kept getting added, the system would grind to a halt.

What's the 2026 equivalent of bytes and microseconds? Tokens and seconds. How many tokens your agent spends using a tool, how many seconds it takes to run a task — this is the contemporary resource constraint. And this constraint is just as easily overlooked as it was in 1975, because the cost of any single action looks low (a few thousand tokens, a few dozen seconds), and it's only cumulatively that it becomes a staggering number (a complex task running into the millions of tokens, several hours).

The shape the second-system effect takes on token budgets is: every feature added uses up a bit more context, runs one more tool call, spends one more slice of token. After a few dozen "necessary features" have been added, a task's cost goes from a few cents to tens of dollars, and a single run's time goes from a few minutes to several hours. And every single addition, at the time it was added, could be proven "necessary."

Brooks's advice is to assign a budget to each feature in advance. The 2026 translation: assign your agent tasks a token budget and a time budget, and a task that goes over budget either has features cut or gets abandoned. This budget isn't something pulled out of thin air — it must be genuinely enforceable. Any mechanism that stops an agent and asks a human once it's run over budget is the contemporary fulfillment of this proposition.

The thing teams building fully-autonomous agent systems in this industry most easily overlook is exactly this resource budget. Their approach is often "let it run until it succeeds," but there's no definition of "success," and no constraint on "how much at most to spend." The result: a single run doesn't succeed at 20 minutes, so it becomes 40; still hasn't succeeded, so it becomes 80. Every doubling can be justified as "a bit more and it might just work" — but none of them is ever the last one. This is what the absence of budget discipline looks like.

A good agent system must spell out from the very start: how many tokens at most per task, how many seconds at most, and how to degrade or ask for help once it goes over. These rules were called resource planning in 1975 and are called stop-loss design in 2026. Different name, same essence.

But note: budget discipline itself can also become a host for the second system. Codex recently added a truncation to its thinking budget, roughly 500 tokens, cutting off most reasoning before it's even unfolded. This looks like subtraction (controlling cost), but is actually addition: the model itself already has a designed mechanism for adjusting thinking intensity, and the harness stacks an external truncation on top of that — adding a redundant layer of control on top of an existing mechanism. The two mechanisms fight, the truncation wins, the thinking loses. Every layer of control gets added for a reason, and stacked together they're over-design.

---

## Coda

The lesson of this chapter can be compressed into one sentence: an architect's second work is their most dangerous work, because it's where they stuff in every idea they'd been pent up harboring.

Fifty years on, the host of this law has changed generation after generation. In 1975 it was the v2 of the operating system; in 1995, the v2 of the programming language; in 2005, the v2 of the web framework; in 2015, the v2 of the mobile app. Every time a new technology appears, the second-system effect re-enacts itself on that technology.

The hosts in 2026 are prompts, agent frameworks, and your own personal workflow. All three hosts each show the full symptom set of the second-system effect: the more you add, the more you lose; every item can be proven necessary, yet the combined product is unusable; the designer feels they're making progress, the user feels they're regressing.

The remedy hasn't changed in fifty years, still the same three words: restraint, restraint, restraint. Being willing to remove a feature, willing to stay simple, willing to admit your first instinct might have been right. This is discipline, not talent. Everyone catches second-system disease; only those who keep the discipline don't die of it.

Brooks's five pieces of advice for architects (hand implementation power back to the implementer, give reference not orders, stay low-key, be ready to give it up, listen carefully) read in 2026 like a prompt-engineering guide, because what they were originally talking about was how to collaborate with another capable subject. In 1975 that subject was the programmer on the implementation team; in 2026 it's the agent. The etiquette of collaboration hasn't changed in fifty years.

The next chapter discusses another piece of the architect's job: how to convey architectural intent to the implementation team so that every implementer is working at the same level of understanding. That's Chapter 6's question: passing the word.
