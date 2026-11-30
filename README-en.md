# The Mythical Man-Month in the Agent Era

A chapter-by-chapter rewrite of Fred Brooks's 1975 *The Mythical Man-Month* (based on the 1995 Anniversary Edition), transposed into the software engineering context of 2026.

The current version is **1.2**.

[中文版](README.md) ・ [日本語版](README-jp.md)

## Overview

Half a century has passed since *The Mythical Man-Month* was published. Over the past two years, writing code has shifted from typing line by line on a keyboard to conversing with language models that generate and edit code. With the medium fundamentally changed, do the engineering problems Brooks described still hold?

In everyday human–agent collaboration, almost all of them remain, only in new forms. Spawning ten subagents expecting a task to finish in an hour runs into the same communication and integration bottleneck as hiring ten programmers in 1975 to finish a project in a month. Opening three parallel sessions to try three approaches reflects the same impulse as assigning multiple teams to explore competing designs. Handing an entire project to an autonomous agent still confronts the same problem of conceptual integrity as outsourcing to an independent group.

## Reading Order

Start with the [Preface](agent-era-mythical-man-month/00-preface.md), which defines the core vocabulary used throughout the book—agent, harness, context, and the halting problem. If time is limited, begin with [Chapter 2: The Mythical Man-Month](agent-era-mythical-man-month/02-the-mythical-man-month.md), [Chapter 10: The Documentary Hypothesis](agent-era-mythical-man-month/10-the-documentary-hypothesis.md), and [Chapter 16: No Silver Bullet](agent-era-mythical-man-month/16-no-silver-bullet.md).

## Contents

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

## About the Original Book

This repository does not include Brooks's original text. Each chapter is a contemporary rewrite of its counterpart and is best read alongside the original book.

## Acknowledgments

Fable 5 produced the initial drafts for each chapter, mapping Brooks's structure into the 2026 context.

Opus 4.7 assisted with revising all eighteen chapters, resolving inconsistencies, aligning terminology, and unifying formatting.

Version 1.1 added the English and Japanese editions, which Sonnet 5 translated and proofread.

Gemini 4 Neon helped trim most of the Claudelish in version 1.2, making the book easier to read.

One author holding intent alongside multiple agents: the writing of this book is itself an instance of its argument.

## Non-Acknowledgments

Opus 4.8 is excluded from the acknowledgments. It fails to recognize `<system-reminder>` injected by the harness, repeatedly halting revision work to flag it as a prompt injection. Given the same prompt, Opus 4.7 identifies it normally, whereas 4.8 repeatedly stops to report a suspected injection.

## License

The text of this project (`agent-时代的人月神话/`, `agent-era-mythical-man-month/`, and `agent時代の人月の神話/`) is licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).
