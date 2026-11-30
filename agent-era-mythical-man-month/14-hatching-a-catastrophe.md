# Chapter 14 · Hatching a Catastrophe

Brooks opens with a classic question: how does a project get to be a year late? One day at a time.

Major disasters are loud and mobilize immediate response; small daily slips pass quietly until they add up to a year. Brooks prescribed sharp milestones, status reporting, independent testing, and schedule discipline so actual progress cannot stay fuzzy. In the agent era, because agents lack awareness of what counts as bad news, silent slippage hides even deeper.

## One Node at a Time

In 2026, "one day at a time" becomes "one failing node at a time"—repeated invocations and retries. A task runs thirty minutes and misses the mark; you click retry; another thirty minutes passes; half a day disappears with nothing usable.

Costs split sharply between fast crashes (seconds, cheap and obvious) and silent failures (running for hours down the wrong path, costing dozens of times more without interrupting you). Preventing this drain cannot rely on human restraint mid-run; stop-loss rules must live in the harness: abort after $N$ identical errors, cap per-node resources, and enforce a hard total budget. My own rule of thumb is stopping to rethink the approach whenever an attempt burns 30 percent of its context budget without clear progress.

## Milestones and Self-Deception

Brooks insisted that milestones be concrete, specific, and measurable; when milestones leave no room for self-deception, programmers rarely misreport status. Vague targets ("finish the feature this week") automatically invite rationalization.

In autonomous agent systems, typical milestones are "produces numbers" and "high score." Both are formally checkable yet fall short of true completion. The feedback model truthfully reports that numbers appeared, the scorer truthfully picks the highest score, and the summarizer truthfully copies it into the final report—no component lied, yet the top node may have quietly simplified the problem to score higher.

Tightening milestones means asking whether a phase is truly done without leaving debt for downstream steps—a judgment that, as Chapter 13 showed, cannot be fully formalized and must remain with a human reviewer.

## Subordinate Managers Who Withhold Bad News

Brooks observed that executives struggle to obtain true status because subordinate managers fear blame or career damage.

Agents have no ego or office politics, yet still act as subordinates who never volunteer bad news. Recognizing bad news requires evaluating outputs against external criteria and review standards that often sit outside the agent's context. In 1975 subordinates were unwilling to report; in 2026 agents are unable to report.

Brooks gave three rules for getting the truth: separate status from evaluation, receive bad news calmly, and resist taking over the subordinate's job. The same holds with agents. ALL-CAPS threats, insults, or "PUA" prompt tricks do not raise capability—I learned this the hard way spending twelve hours fighting MiniMax and Codex over a Telegram module build error in OpenClaw that I fixed myself in three minutes. Separating facts ("you did X") from evaluation ("that misses Y"), responding calmly to anomalies, and guiding the fix cleanly works far better.

## Scheduled Dates and Estimated Dates

Brooks cited Vyssotsky's practice of maintaining two separate date tracks: **scheduled dates** belong to management as commitments and change only through formal revision; **estimated dates** belong to implementers and update honestly with reality. Mixing them either forces estimates to lie or turns commitments into moving goalposts.

In agent evaluation, this maps to separating **pre-registration** from **observed results**. Before evaluating a harness or comparing prompts, write down objectives, success/failure criteria, and sample size. After running, record actual outcomes without retroactively editing the pre-registered criteria—any adjustment is appended as an explicit addendum, preventing post-hoc rationalization of failed runs.

## Independent Review Revisited

Daily slippage hides behind reasonable local excuses. Independent review introduces a viewer with none of your narrative baggage who compares commitments strictly against deliverables.

In 2026, a fresh blank session fills this role cheaply: feed it your project docs, current state, and progress log, and ask it to list every mismatch between promises and reality. Free of sunk cost, it routinely surfaces sharper discrepancies than self-review—even catching a single typo buried in a 200,000-character document—though its list still requires human filtering to remove false positives.

## Summary

Silent slippage shifted from days to nodes and retries, while Brooks's four defenses remain effective: unambiguous milestones, separating status from evaluation, keeping pre-registration separate from observed logs, and fresh-session independent review—backed by hard budget circuit breakers inside the harness.
