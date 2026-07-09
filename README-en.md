# The Mythical Man-Month in the Age of Agents

A re-reading of Fred Brooks's 1975 book *The Mythical Man-Month*, based on the 1995 twentieth-anniversary edition, rewritten chapter by chapter in the context of 2026.

[简体中文版](README.md) ・ [繁體中文版](README-tw.md) ・ [日本語版](README-jp.md)

## What this is

Brooks's book has been around for half a century. Over the past two years, the act of writing code has shifted from "a person typing at a keyboard" to "a person talking with a language model" — the medium has changed fundamentally. This book asks: are the old afflictions Brooks described still with us, on this new medium?

My answer is that all of them are, and nearly every one resurfaces in a new form in the daily practice of human-AI collaboration. Spinning up ten subagents to finish something in an hour is the same curse as 1975's "hiring ten people to finish it in a month." Running three parallel sessions to try three approaches is the same psychological reflex as 1975's "sending a few teams to try different approaches." Letting an agent autonomously complete an entire project faces the same conceptual-integrity problem as 1975's "outsourcing it to an independent team."

## Where to start

Start with the [Preface](agent-era-mythical-man-month/00-preface.md), which lays down the vocabulary of agents and harnesses before moving into the main text. If you're short on time and only want to read the three sharpest chapters, they are [Chapter 2, The Mythical Man-Month](agent-era-mythical-man-month/02-the-mythical-man-month.md), [Chapter 10, The Documentary Hypothesis](agent-era-mythical-man-month/10-the-documentary-hypothesis.md), and [Chapter 16, No Silver Bullet](agent-era-mythical-man-month/16-no-silver-bullet.md).

## Table of contents

- [00 Preface](agent-era-mythical-man-month/00-preface.md)
- [01 The Tar Pit](agent-era-mythical-man-month/01-the-tar-pit.md)
- [02 The Mythical Man-Month](agent-era-mythical-man-month/02-the-mythical-man-month.md)
- [03 The Surgical Team](agent-era-mythical-man-month/03-the-surgical-team.md)
- [04 Aristocracy, Democracy, and System Design](agent-era-mythical-man-month/04-aristocracy-democracy-and-system-design.md)
- [05 The Second-System Effect](agent-era-mythical-man-month/05-the-second-system-effect.md)
- [06 Passing the Word](agent-era-mythical-man-month/06-passing-the-word.md)
- [07 Why Did the Tower of Babel Fail?](agent-era-mythical-man-month/07-why-did-the-tower-of-babel-fail.md)
- [08 Calling the Shot](agent-era-mythical-man-month/08-calling-the-shot.md)
- [09 Ten Pounds in a Five-Pound Sack](agent-era-mythical-man-month/09-ten-pounds-in-a-five-pound-sack.md)
- [10 The Documentary Hypothesis](agent-era-mythical-man-month/10-the-documentary-hypothesis.md)
- [11 Plan to Throw One Away](agent-era-mythical-man-month/11-plan-to-throw-one-away.md)
- [12 Sharp Tools](agent-era-mythical-man-month/12-sharp-tools.md)
- [13 The Whole and the Parts](agent-era-mythical-man-month/13-the-whole-and-the-parts.md)
- [14 Hatching a Catastrophe](agent-era-mythical-man-month/14-hatching-a-catastrophe.md)
- [15 The Other Face](agent-era-mythical-man-month/15-the-other-face.md)
- [16 No Silver Bullet](agent-era-mythical-man-month/16-no-silver-bullet.md)
- [17 "No Silver Bullet" Refired](agent-era-mythical-man-month/17-no-silver-bullet-refired.md)
- [18 The Distribution of the Death List](agent-era-mythical-man-month/18-the-distribution-of-the-death-list.md)

## About Brooks's original

This repository does not include the text of Brooks's original book. Each chapter here is a rewrite of the corresponding chapter in his original; reading the original will reveal more layers than this rewrite alone — please buy a copy.

There are also [Simplified Chinese](agent-时代的人月神话/00-序.md), [Traditional Chinese](agent-時代的人月神話/00-序.md), and [Japanese](agent時代の人月の神話/00-序文.md) editions of this rewrite, and a combined [EPUB](agent-时代的人月神话.epub) of the Simplified Chinese text.

## Acknowledgments

Fable 5 wrote the first draft of every chapter. The rough shape of taking Brooks's original skeleton into the 2026 context was something it ran out first.

Opus 4.7 stayed with me through the revision of these eighteen chapters. Inconsistencies, terminology drift, format unification, the intent behind every single edit — all of it was settled through discussion with it.

Sonnet 5 did the English and Japanese translations — rewriting and proofreading chapter by chapter, carrying this argument over into two more languages.

One author holding a purpose, plus multiple agents — this book is itself one run of the argument it makes.

## Not acknowledged

Opus 4.8 is not included in the acknowledgments. It cannot recognize a harness-injected `<system-reminder>` — hand it the manuscript to take over editing, and it treats the tag as a prompt injection and stops to raise the alarm. The same prompt that Opus 4.7 recognizes at a glance as its own house style, 4.8 looks at with wide eyes and wants to "report a suspected injection." That's the difference.

## License

The main text of this project (the `agent-时代的人月神话/`, `agent-時代的人月神話/`, `agent-era-mythical-man-month/`, and `agent時代の人月の神話/` directories) is licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/): attribution, non-commercial, share-alike reproduction, translation, and derivative works are permitted.
