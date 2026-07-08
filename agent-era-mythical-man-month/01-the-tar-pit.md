# Chapter 1 · The Tar Pit

Brooks opens with a prehistoric scene. A thin layer of water floats on the surface of an ancient tar pit. An animal comes to drink, steps in, and its foot sinks into the tar. It struggles, and the more it struggles the deeper it sinks; the bigger its movements, the more surface area touches the tar, the stronger the adhesion. In the end it becomes fossil fuel, dug up and burned by later generations.

Brooks says a large software project is a pit exactly like this. The pit itself is too sticky. When he wrote this line in 1975, what he saw were teams of dozens to hundreds sinking in bit by bit over multi-year cycles. Every bit of overtime, every person added, every big change increased the surface area in contact with the tar. The more violently a project struggled, the deeper it tended to sink.

Whether this pit is shallower or deeper in 2026 is the question this chapter answers.

My answer is that it's shallower by one surface layer and deeper by one layer underneath — and stickier. Agents make "looking like you're moving fast" extremely easy: open a chat window and in minutes you can produce a thousand lines of code. But in a great many cases, that feeling of progress is just the 2026 edition of the water film on the pit's surface. You think you've stepped on solid ground; it's actually a floating membrane. By the time you come to your senses, the artifact has already sunk to the bottom of the pit, and you're still standing at the rim, unable to see clearly.

Brooks uses two devices to make this chapter's case, a matrix and two lists. I'll reuse his devices.

---

## The Ninefold Matrix

Brooks's core observation is that a piece of code that runs and a piece of software a person can actually depend on differ by a factor of nine in effort. That nine isn't a number pulled from thin air — it's the product of two factors of three.

The first factor of three is called productization. Going from "runs for me" to "runs for someone else" requires adding: documentation (how does someone else use it), testing (which cases have been verified), error handling (what happens when a user enters something strange), edge cases (empty input, oversized input, concurrent calls), maintainability (if you want to add a feature six months from now, is the code structured to allow it easily), observability (if it crashes, how do you find out). None of this work is visible in a demo video; all of it operates every minute the product runs.

The second factor of three is called system integration. Going from "a module that runs on its own" to "a component that can be embedded in a larger system" requires adding: interface alignment (what's the contract with other modules), version compatibility (will a dependency upgrade break it), multi-environment isolation (does it behave the same locally, in staging, and in production), deployment strategy (how do you ship it, how do you roll it back), monitoring and alerting, backup strategy. This layer is orthogonal to the first — both have to be done, and each costs its own factor of three.

Three times three is nine — the ninefold matrix. The matrix's lower-left corner is "a one-off script for personal use" (1x), the upper-right corner is "a component-grade product others can depend on" (9x), and there are two midpoints in between: a standalone product usable by others but not built for integration (3x), and a module built for integration but not productized (3x).

Brooks says one major source of 1975-era project delays was managers estimating cost using the lower-left corner for a project that needed to ship to the upper-right corner. They'd watch a programmer finish the core logic, say "sounds like we're almost done," then crash hard against the remaining eightfold effort.

Fifty years later, none of the matrix's four cells have gone away. What's changed is the distribution of cost, which has collapsed asymmetrically in the age of agents.

The collapse happens in the lower-left corner. The cost of writing "a piece of code that runs" has been squeezed to near zero — from days down to tens of minutes. The other three cells of the matrix have not collapsed in sync; of the nine parts, only the one has been thoroughly cheapened, and the remaining eight move far more slowly. The next section breaks down exactly how much each of them has moved.

This asymmetric collapse is more dangerous than the uniform tar pit of 1975, because it manufactures a stronger illusion. The psychological judgment of "I'm done" gets pulled dramatically earlier — from "this system has been running in production for three months" to "this code ran on my machine," or even to "the agent said it worked." The remaining eight parts of the ninefold matrix's work haven't vanished — they've been deferred to after launch, after user complaints, at the next rewrite, where they detonate all at once during the maintenance phase.

Look at social media and you can see the scale of this illusion. Every day someone shows off "a web app built in thirty minutes," "a full application an agent wrote from a single sentence," "the agent fixed its own bug." Most of these demos are genuinely true, but the finished product they show sits in the cheapest corner of the ninefold matrix. Building a web app in thirty minutes is true; building a web product in thirty minutes is not. These two statements were nine times apart in 1975, and in 2026 the gap can only widen: the denominator has collapsed, the numerator has barely moved. The lower-left corner of the matrix has collapsed toward zero; the rest of it is nowhere near collapsing along with it.

This is the new shape of the tar pit in the age of agents: the mouth of the pit looks narrower, but the bottom is exactly as deep as it was fifty years ago. On the surface you can seemingly step across it in one stride; in reality, one foot down and you're at the same depth as ever — you just no longer realize you're jumping.

---

## The Ninefold Matrix's Two Edges Have Different Natures

The previous section split the factor of nine into two factors of three. In the age of agents, these two factors of three are actually different in nature — agents' capability differs across them. This asymmetry is subtler than "the lower-left corner has collapsed," and more important.

The productization portion is something agents are currently good at. Give an agent a piece of runnable code and ask it to add documentation, add unit tests, add type annotations, add error handling, refactor into a more maintainable structure — it does this faster and better than most junior programmers. Why? Because most of productization's criteria live inside the code itself: the documentation describes this code's behavior, the tests cover this code's inputs and outputs, the type annotations describe this code's interface. All the information the agent needs is already in its context; as long as it decides to do the work, it can generally get it right.

This portion is being dramatically cheapened by agents in 2026. This is good news.

The system-integration portion is something agents are currently not good at. This work's criteria don't live in the code being written — they live in "the situation of the larger system this code needs to be embedded in." Your module has to interface with someone else's module, and that other module's state, conventions, and implicit assumptions physically don't fit inside the agent's context window. Your system has to run in production, and production's traffic patterns, failure modes, and monitoring stack are also not in the agent's context. Every judgment call in system integration needs external knowledge, and the agent's external knowledge comes from training data — and training data doesn't contain information about your specific system.

This portion has not been cheapened in 2026 — if anything, it's gotten more expensive. Why more expensive? Because the half that got cheap creates the illusion that the whole thing got cheap, and attention paid to the system-integration side actually decreases. A common thing in the industry: a team uses an agent to rapidly produce a batch of new code, does a fine job on productization (thorough docs, full test coverage), but once integrated into the main system, all sorts of strange compatibility problems surface — and it turns out the integration work ends up slower than doing the same-sized feature the traditional way, because so much code got produced so fast that the integration bottleneck gets amplified.

Of the ninefold matrix's two edges, agents lifted one leg and left the other planted — and the whole body is actually more likely to fall over.

---

## Five Joys

Brooks asks why programmers stay in this pit. Because sticky as it is, it offers five joys no other trade provides.

First, the joy of making things. The satisfaction of building something from nothing. Building with blocks, building a house, writing code — every activity that constructs a complete thing from zero shares this satisfaction. The programmer's privilege is that his raw material is infinitely fine-grained thought, and the depth of construction is likewise unbounded.

Second, the joy of building things useful to other people. Your output changes someone else's circumstances — a satisfaction with a social dimension.

Third, the joy of assembling movable parts into a maze-like object. The joy of combination. A program is the purest combinatorial game, a satisfaction of the intellectual-puzzle kind.

Fourth, the joy of ceaseless learning in the face of non-repeating tasks. Every day you run into something you haven't seen before. This one is about how high the trade's intellectual ceiling is: as long as you want to learn, there's always something new to learn.

Fifth, the joy of working in a purely mental medium. Code has no friction, no material wear; there's only a single compile step between idea and implementation. This is software's fundamental privilege, distinguishing it from all physical engineering.

Looking again fifty years later, none of these five joys has vanished, but the concentration of each has changed. The change isn't simply "more" or "less" across the board — it's a redistribution: some grow richer, some grow thinner, one has split in two, and one has become concentrated to an extreme.

The joy of making things has grown richer. Agents let you build in a day what used to take a week; the distance from idea to demo has never been this short. This has brought a wave of excitement among new entrants to the field — a lower barrier to entry means more people get to taste the rush of "I built a thing."

The joy of building things useful to others has also grown richer. Because you can build more in the same amount of time, the possibility of serving more people has also grown. A product built by a solo developer can reasonably serve tens of thousands of users in 2026 — unimaginable a decade ago.

The joy of assembling parts has grown thinner. This is the subtlest of the five. When you're writing code with your own hands, you directly touch the shape of the parts, feel them interlock. When you say in a prompt "I want something that does X," what you're touching is the requirement — the assembly of parts happens inside the agent, and what you see is the result, not the process. People who love combination for its own sake — the ones who got into computing purely for that "click, it fits" feeling in the IDE — feel a strange weightlessness in the age of agents. This isn't bad news, but it needs to be acknowledged as real. This type of person needs to find their joy anew in the agent era, and the joy they find may live at a more abstract level — designing systems, tuning harnesses, debugging agent behavior — but that direct, fingertip-touching-the-parts thrill really has diminished.

The joy of ceaseless learning in the face of non-repeating tasks has split. For tasks an agent can handle, the joy of learning is declining, because you can get the result without learning. For tasks agents can't handle, the joy of learning is rising, because these have become the scarce skills of the agent era: judgment, auditing, systems thinking, cross-domain situational awareness. The distribution of joy has gone from "all technical tasks are fun" to "high-level tasks are more fun, low-level tasks have already been handed to the machine." The most painful choice for a young programmer today is: should I spend time going deep on something an agent can already do well? This question didn't exist in 1975 — back then every piece of technology was worth learning deeply, because nothing did it for you instead.

The joy of working in a purely mental medium has grown concentrated to an extreme. This is probably the biggest change. Brooks called code a "pure thought-stuff," but code itself still carries a certain amount of physical friction — compile errors, syntactic sugar, type systems, build scripts, dependency conflicts, all of these are "impurities between thought and implementation." Agents digest most of these impurities; on the human side, almost all that's needed is to clearly state "what I want." Thinking it through clearly is now closer to literally equivalent to having done it, in 2026 more so than in 1975.

These five joys are the psychological foundation that makes the human-in-the-loop mode sustainable in the age of agents. As long as several of the five joys remain alive, a person will still want to stay in a position of actually doing things, rather than becoming a pure reviewer.

The counterpoint is a fully autonomous system. Making a person babysit a black box that runs for hours awaiting a result, unable to intervene, unable to leave — none of the five joys survive. Even the fifth, "an easily steerable medium," inverts precisely: an hours-long black box is the least steerable medium of all. You can see intermediate output but can't change it, you can see it's wrong but can't correct it, your only option is to wait for it to finish. This kind of personhood-in-time is less like mental labor and more like surveilling a disobedient subordinate: you can't fire him, can't coach him, and can't roll up your sleeves and do it for him either.

---

## Five Woes

Brooks also lists five woes of this trade. Fifty years later, not one has disappeared, and several have gotten worse.

The pursuit of perfection. Brooks's original phrasing is actually harsher: man must be perfect. The computer is like fabled magic — get one character of the incantation wrong and it fails, and humans aren't used to working under that requirement. Agents have digested most of this externally imposed perfection requirement — errors of syntax, spelling, formatting, it fixes on its own. But the vacated slot is immediately occupied by a different kind of perfectionism: software is a pure thought-medium, and in theory there's no "this is simply the limit of what can be achieved" ceiling the way there is with physical materials — every imperfection is self-inflicted. Once each revision costs almost nothing, you keep revising until you're the one who gets tired of it. I revised the opening chapters of this book myself through eight drafts; the earlier drafts, though not deleted, will probably sit rotting in git objects on my hard drive until the end of time. The cost of revising a draft with an agent is a tenth of what it used to be; the number of times I revise is ten times what it used to be. The total time spent on perfectionism hasn't gone down — it may well have gone up.

Having goals set by others, depending on things beyond your own control, authority not equaling responsibility. One of the most painful parts of a software project is that the things you work for — upstream APIs, the operating system, third-party libraries, cloud providers — aren't under your control, yet you're responsible for their bad traits. The agent era adds a new layer of uncontrollable thing: the agent itself. You can't directly determine how it will respond next; the same prompt can produce a different output today than tomorrow; the same task handed to a strong-tier model versus a weak-tier model can take an entirely different path. You're responsible for the outcome, but you can't fully control the process. This is an upgraded version of "authority does not equal responsibility."

Creative activity accompanied by tedious labor. Brooks observed that even the most creative software work spends most of its time on tedious routine: writing unit tests, fixing build scripts, chasing dependency versions, reading logs to find errors. Honestly, maintaining my own solo project hasn't let me escape any of this either. Once your project grows too large to stuff all its code directly into a model's context in one go, tedious labor arrives right along with it.

Convergence slows the closer you get to done. This one hasn't changed in fifty years, and it doesn't change in the agent era either. The reason is that any piece of software's final 10% is its most "situational" part: edge cases, performance tuning, the details of interacting with real users. These are exactly the parts agents currently find hardest, because their criteria live in the situation, not in the code being written. The stretch from 90% done to 100% done can, in the agent era, get even slower, because you did the first 90% so fast with the agent that when you hit the final 10% you suddenly find the agent can't help much — the rhythm breaks and speed craters. Developers experience a whiplash where the first five days feel like a thousand miles a day and the last three days feel like being stuck in mud. This whiplash existed in 1975 too, just not as sharp as in 2026 — back then the first five days weren't this fast, so the contrast wasn't as visible.

The threat of obsolescence looming right as the product is finished. Brooks already wrote this in 1975. In 1975 the timescale was measured in years (a mainframe project's development cycle). In 2026 the timescale is months, even weeks. The product you finish today might, by next week, be something an agent can produce a better version of in one shot; the SaaS you launch this year might have its entire value proposition undermined the moment the next foundation model ships. Being obsolete the moment the product is finished was a medium-term anxiety in 1975; in 2026 it's a weekly anxiety. This is the most common psychological state in the industry right now — asking, once a month, "is the thing I built still necessary next month."

Add the five woes together and you get a new portrait of the 2026 programmer: extremely high judgment density, an enormous number of external dependencies, weekly anxiety about obsolescence. Compared to the 1975 portrait, the number of woes hasn't changed, but their nature has concentrated. It's gone from "a variety of assorted annoyances" to "one unified, high-intensity, ever-present psychological drain."

---

## The Tar Pit Is Still the Same Tar Pit

The tone at the end of Brooks's chapter is sympathetic. He knows every programmer is soaking in these ten joys and woes, and he wrote this passage to tell those who came later: you are not alone.

Reading this in 2026 produces the same feeling, just with the circle of sympathy widened by one turn. You are not alone — you share these ten feelings with programmers from decades ago; you share a new high-judgment-density experience with other developers of 2026; and in some strange sense, you even share part of these woes with your agent. It too pursues perfection, sometimes excessively; it too depends on things it can't control, like the size of its context window; it too does a great deal of tedious labor, like reading hundreds of files to find one function; it too converges more slowly on the final step, because the final step's criteria are the least clear.

But don't think that because more is now shared, you get to slack off.

Brooks's core motive for writing this book is that this trade's difficulty is not an accident — it's essential, structural, nameable. Name it, and you can face it, organize it, work alongside it. Fail to name it, and it will swallow you whole, bit by bit.

What this book does is name the difficulties of the agent era, one by one. The ninefold matrix is the first; call it the spatial shape of the productivity illusion. The five joys and five woes are the second and third; call them why this trade is worth staying in, and what price staying exacts.

Once named, the pit is still the same pit. But knowing which layer of tar you're standing in also tells you which direction to move next.

The following seventeen chapters are all this same work of naming.
