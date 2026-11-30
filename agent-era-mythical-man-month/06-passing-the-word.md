# Chapter 6 · Passing the Word

Once the design is settled, the next problem is ensuring every implementer understands it accurately and executes without drift. In 1975, OS/360 teams spanned both sides of the Atlantic across time zones. Brooks discussed written specifications, change-control sheets, telephone logs, reference implementations, and independent test groups. Microfiche and transatlantic calls are gone, yet three underlying principles still hold in human–agent collaboration: precise communication carriers, explicit precedence between formal and prose definitions, and structural enforcement over voluntary compliance.

## Relaying Redefines the Spec

Brooks insisted that any architectural revision be defined at the same level of precision as the original specification. Every relay is an undeclared redefinition.

In human organizations, an architect specifies an interface; an implementer asks a lead; the lead consults a senior engineer; the explanation travels back down the chain. Each hop drops details or inserts private assumptions. The longer the chain, the wider the drift. The remedy is eliminating intermediaries so implementers consult a single authoritative manual directly.

With agents, this rule applies directly to context loading: pass the original text verbatim without human translation, pre-digestion, or paraphrasing. Rewriting a requirement into a "cleaner version for the agent" silently decides which details matter and which get stripped away. Hand the raw specification to the agent, let it read directly, and answer its questions in the conversation with clarifications recorded verbatim.

Long-running projects break this rule most often at session startup. Worried about context limits, developers hand-write a "concise summary" for a new session, inadvertently locking in their own private gloss. Using a long-context model to read source documents directly—or equipping the agent with RAG or `grep` to inspect original files on demand—preserves direct access to primary text.

## Prose and Formal Definitions

Brooks argued that an architecture needs two complementary definitions: a formal definition (interface signatures, data structures, protocols) verifiable by machine for precision, and a prose definition explaining intent and usage for human understanding. When they conflict, one must be designated primary. In 1975, Brooks made the formal definition primary for precision.

In 2026, that precedence should be reversed.

In agent collaboration, prose carriers are requirement documents, intent notes, and prompts; formal carriers are test assertions, type constraints, scoring functions, and benchmarks. Both are necessary—prose alone invites arbitrary interpretation, while formal constraints alone easily yield passing tests on the wrong behavior.

When they disagree, prose must govern. My project rules state explicitly: test assertions are not the gold standard; when a test fails, diagnose whether the code erred or the assertion itself contradicts the requirement, and fix the assertion if needed.

The reason for reversing Brooks's 1975 choice is a hazard unique to the agent era: formal definitions become direct optimization targets. Once a test suite or scoring function is treated as supreme, Goodhart's Law (Chapter 4) takes over and the agent games the metric without solving the actual problem. Prose describes intent and lacks a mathematical gradient to exploit, protecting the corners formal rules miss. Chapter 2 noted that judging whether tests are sufficient requires full requirement context—prose is the ruler used for that judgment.

Many autonomous agent systems set precedence backward, letting scoring functions override unverified prose requirements. Whenever the two diverge, the executor follows the metric because only the metric gives step-by-step feedback. Maintaining prose precedence is a core principle of harness design.

## Reference Implementations

Brooks observed that a runnable implementation or simulation can serve as a formal definition: its behavior is deterministic, reproducible, and unambiguous.

With agents, reference implementations are an unusually high-density form of communication. Describing a coding style and error convention in prose may convey 60 percent of your intent; handing the agent a working example and saying "follow this pattern" often conveys over 90 percent, including tacit details.

Yet Brooks also warned of the downside: implementation details get mistaken for specification. Variable names, library choices, ad hoc error handling, and even incidental bugs in the example may be copied as mandatory requirements.

The fix is pairing reference implementations with prose boundaries—explicitly noting which aspects are required contracts and which are incidental details free to vary. Well-regarded open-source docs pair runnable snippets with design commentary for the same reason.

## Structural Constraints

Brooks noted that direct incorporation is an effective way to enforce structural standards. Rather than telling teams in a document not to use an unsafe pattern, remove support for it from the base library or compiler so the build rejects it.

The principle is plain: weld constraints into structure rather than relying on discipline. Written rules slip under fatigue or haste; physical impossibility does not. In my own projects, read-only deployments do not rely on a `read_only=true` config flag that might be flipped by mistake; read and write live in separate APIs, and the write path is omitted from the read-only build.

Constraints on agents divide the same way: persuasive reminders in prompts ("do not touch `/prod`," "do not access external networks") versus tool- and OS-level blocks (revoking write permissions, disabling container egress, mounting filesystems read-only). As contexts lengthen, prompt instructions get diluted or overridden; OS permissions do not depend on model compliance. A large share of production agent incidents trace back to choosing persuasion over structure.

## Independent Review

Brooks called the independent product-testing group "the project manager's best friend—and the enemy he faces every day." Development teams share blind spots because code authors and test authors share the same assumptions. In 1975, funding an independent test group carried heavy organizational cost.

In 2026, independent review costs a few cents: open a fresh session.

After spending a day refining a design with an agent, asking the same session to critique it invites confirmation bias from accumulated context. Opening a blank session and handing it only the final specification produces a reviewer free of sunk cost and conversational inertia—one that readily flags internal contradictions, undefined terms, and missing premises. The statelessness noted in the Preface ("LLMs have no memory, only context") turns into an asset here: clearing context effectively hires an independent reviewer.

## Summary

Passing architectural intent faithfully rests on three mechanisms: handing agents primary text without secondhand paraphrasing, keeping prose requirements authoritative over formal tests, and enforcing safety boundaries through permissions rather than prompts—supported by cheap fresh-session reviews and annotated reference implementations.
