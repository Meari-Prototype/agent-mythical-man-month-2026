# Chapter 10 · The Documentary Hypothesis

This chapter is the methodological hub of *The Mythical Man-Month*, addressing a recurring question: why write documentation?

Most programmers hold an ambivalent view—wanting thorough docs when reading others' code while treating writing their own as redundant labor. Brooks reframed documentation: it is not merely a record after the fact, but the vehicle through which decisions take shape. In the agent era, that mechanism becomes the hinge of human–agent division of labor.

## The Hub Documents

Comparing three distinct organizations—a computer product department, a university department, and a software project—Brooks found nearly identical sets of five essential documents:

1. **Objectives**: what the organization aims to build.
2. **Manual (product specification)**: what the product looks like and how it is used.
3. **Schedule**: what ships when, and current status.
4. **Budget**: available resources and allocation.
5. **Organization**: who owns what, and the decision chain.

Brooks called these five the manager's chief personal tools. Carriers have shifted to shared docs, Jira, and Notion, while the skeleton remains unchanged. In the agent era, the five map cleanly to five core files (the first four introduced in Chapter 7):

1. **Specification**: clause-numbered and addressable, combining objectives and manual so conversations cite clauses directly.
2. **Decision log**: one entry per major decision with rationale and errata history rather than silent overwrites.
3. **Active hotspot**: ongoing and pending items maintained under "delete upon completion."
4. **Collaboration rules**: working agreements reloaded on every new session.
5. **Budget and resource log**: API spend, token usage, and time invested—kept for the human rather than loaded into sessions.

## Writing Forces Decisions into the Open

Brooks observed that preparing each document focuses thought and crystallizes strategy: the act of writing demands hundreds of small decisions that turn vague intentions into explicit policy.

Ideas in the head stay elastic enough to hold mutually contradictory details simultaneously. Putting them into prose removes that ambiguity, forcing concrete calls on terminology, edge cases, interface fields, and error codes. The primary payoff lies in the act of writing itself; reference value afterward is a byproduct.

In 2026 human–agent collaboration, this shows up immediately. Giving an agent a two-sentence prompt leaves wide gaps that it fills with guesses; writing a clear specification first keeps decisions on the human side and lets the agent build accurately to plan.

## Documents as Source Code

Traditional development treats code as the sole source of truth and documentation as commentary. Following Brooks, the actual substance of a project is its set of design decisions, expressed in two forms: documentation upstream (generating and fixing decisions) and code downstream (translating decisions into programming syntax). Hence the contemporary working principle: **documentation is source code; code is the compiled artifact.**

Before 2026, this remained mostly philosophical because translating prose into code required expensive manual labor. Agents supply near-compiler automation for that translation, making "docs as source" practical at scale.

It also introduces a fast verification loop unavailable in 1975: whether an agent compiles your specification into correct code immediately tests whether the specification is clear. Ambiguous prose produces drifting code within minutes; clear prose compiles cleanly on the first pass.

## Source-Level Bug Fixes

Under "docs as source," fixing bugs changes order. Rather than patching a single line of code while leaving the spec untouched—allowing the same conceptual ambiguity to recur elsewhere—first check whether the specification itself was vague or wrong. Fix the spec, then have the agent regenerate or audit all affected code.

Judgment is still needed on granularity: pushing prose to specify every line-level detail defeats the purpose of prose definitions. Micro-level correctness belongs to static typing and automated tests.

## Early Warning

Maintaining hub documents acts as a checksum on reality: whenever documentation diverges from actual project state, it signals an unrecorded change or unaddressed drift. Three habits make this actionable in 2026:
- **Clause citations**: require commits to cite corresponding spec clauses, exposing unrequested behavior or unimplemented clauses.
- **Live hotspot**: "delete upon completion" keeps `NOW.md` matched to current reality.
- **Explicit decision status**: mark superseded decisions as deprecated with pointers to replacements.

## Managerial Routine and the Dashboard Illusion

Brooks closed with four observations on a manager's daily work: keeping everyone moving in the same direction; spending far more time communicating decisions than making them; spending roughly 20 percent of time gathering information and 80 percent broadcasting direction and coordinating; and recognizing that grand "management information systems" mismodel managerial work by assuming managers lack data when their real bottleneck is communication and judgment.

That fourth observation maps directly to the **dashboard illusion** of the agent era. Piling monitoring panels onto autonomous agent systems—node counts, score curves, token spend, success rates—creates false confidence. Dashboards monitor formal metrics, while failure occurs on the prose side (such as the top-scoring node quietly rewriting the problem), where no dashboard exists.

## Summary

Documentation aligns plans and decisions across collaborators. Now that agents make translating prose into code inexpensive, hub documents are no longer just a project manager's tool—they are the daily source code of every developer directing agents.
