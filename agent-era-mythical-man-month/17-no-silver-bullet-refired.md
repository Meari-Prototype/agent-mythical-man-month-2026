# Chapter 17 · "No Silver Bullet" Refired

In the 1995 Anniversary Edition, Brooks added this chapter to audit his 1986 thesis after a decade. Object-oriented programming had gone mainstream, CASE tools had boomed and faded, fourth-generation languages had largely disappeared, expert systems had entered an AI winter, and formal methods had taken root only in narrow safety-critical domains.

Brooks concluded plainly that the shape of the problem had not changed and the 1986 framework still held. Audited again in 2026 across three subsequent decades and the agent wave, the same verdict holds.

## The 1986–1995 Audit

- **Object-oriented programming**: Real improvement in encapsulation, inheritance, and polymorphism—clearing accidental friction rather than delivering a tenfold leap.
- **CASE tools**: High investment and switching cost; focused on assisting expression rather than judgment.
- **Fourth-generation languages (4GL)**: Targeted expression rather than essential difficulty; largely vanished.
- **Expert systems**: Useful in narrow domains (diagnostics, tax rules), unable to cover general-purpose programming judgment.
- **Formal methods**: Valuable in aerospace and nuclear safety; narrow adoption elsewhere.

## The 1995–2026 Audit

- **Agile (Scrum, XP, Kanban)**: Systematized "plan to throw one away" and rapid prototyping, improving work organization without removing the essential difficulty of deciding what to build.
- **CI/CD**: Eliminated manual builds, testing, packaging, and deployments—foundational accidental-difficulty cleanup.
- **Cloud computing**: Cut infrastructure and operations overhead on demand.
- **Microservices**: Useful for large organizational boundaries; in smaller systems often traded single-process complexity for harder distributed complexity.

## Candidate Silver Bullets of the Agent Era

- **LLM coding assistants (Copilot, chat-based Claude/GPT)**: Sharply lowered syntax lookup and code-writing effort while leaving "what to build" to humans.
- **Conversational coding agents (Claude Code, Cursor, Aider, Codex)**: Extended accidental-difficulty cleanup across reading code, checking docs, running tests, and fixing routine errors—the closest tool yet to absorbing routine toil, while leaving architectural judgment human.
- **Fully autonomous agent systems (AI scientists, autonomous research frameworks)**: Attempt to outsource specification, execution, and acceptance together. Viable inside narrow domains with idempotent, automatable criteria; prone to collapse outside them as criteria drift, conceptual integrity disappears, and scorers fall to Goodhart's Law.

One clarification is worth adding here: criticizing opaque autonomous frameworks does not mean opposing agent frameworks or harnesses. Quite the opposite—these tools have made my own coding and writing far more productive, letting me tackle stack transitions (Python to JS to TS) I would not have attempted before. What I object to are black-box harnesses that strip away user control—for instance, Claude Code hiding, refusing to return, or omitting reasoning chains for models after Opus 4.6, making debugging painfully opaque. Imagine if Codex allowed only `/goal`, forced 30-minute runs, and automatically spawned a dozen subagents every time: that is the line between a white-box tool and a black-box cage.

- **MCP and tool use**: Expanded agent reach beyond code into external systems—an extension on the accidental-difficulty side.
- **Multi-agent orchestration frameworks (AutoGen, CrewAI)**: Useful for bulk triage and independent review; on coherent judgment tasks, often reintroduce Babel-style communication overhead.

## Procurement Strategy and Silver Bullets

In 1995, Brooks pointed to one approach closest to a silver bullet: buying ready-made software rather than building it—avoiding essential difficulty on generic parts by not building them. In 2026, this becomes buying model capability via APIs and managed platforms rather than training from scratch. The ceiling remains identical: general capability can be bought, whereas judgment over your specific business context cannot.

## Drift in Custody of Criteria

Beyond Chapter 16's four essential difficulties, the agent era exposes a new mutation: **instability in who actually holds acceptance criteria.**

When an agent handles most implementation and confidently reports "Done," human fatigue tempts teams to accept its self-assessment without thorough inspection. At that point, de facto criteria silently drift to the model's internal defaults. Teams whose quality degrades after six months of agent adoption are rarely seeing worse models—they are seeing lax review discipline. I have to fault myself too: in a recent personal commit I skipped updating the spec doc; although the edits were mostly refactoring and startup fixes rather than requirement changes, plain maintenance fatigue played a part. Models cannot enforce human discipline.

## Summary

Four decades of waves have come and gone without moving Brooks's 1986 boundary. Whenever the next breakthrough arrives, ask which side it attacks: adopt tools that clear accidental difficulty aggressively, and stay skeptical of claims that promise to eliminate specification, judgment, and understanding.
