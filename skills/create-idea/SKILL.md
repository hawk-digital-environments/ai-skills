---
name: create-idea
description: "Turn a rough outline, brainstorm, or unstructured brief into a formulated idea document that is ready for planning. Use when asked to formulate, draft, structure, or write down an idea, when turning scattered notes or a design discussion into a durable idea document, or when preparing the idea document that create-plan-from-idea consumes."
---

# Create idea

## What you build

Input: rough material. Stream-of-consciousness prose plus pointers to artifacts (reference repos, docs, code). Messy input is normal — the artifacts carry the precise intent, the prose carries the intent behind the intent. Context that arrives mid-process is normal: fold it in, do not restart.

Output: one idea document — the durable object the pipeline builds on. Default location: the repo's ideas home, where sibling idea documents live. Default name: `yyyy-mm-dd-<title>-v1.md` (today's date, short kebab-case title). Confirm location and title with the user before writing.

Pipeline: this skill is step 1. Step 2, `create-plan-from-idea`, turns the idea document into a plan directory next to it (`2026-12-02-my-idea-v1.md` → `2026-12-02-my-idea-v1/plan.md`). Two consequences:

- Write for two readers: the human author (prose and bullet outlines) and the plan-creating agent (agent-notes blocks).
- Self-containment is the contract: the plan creator gets everything from the document, never from this conversation.

Before writing, read [`reference/idea-example.md`](reference/idea-example.md). It shows the shapes.

## Workflow

1. **Restate the intake.** One paragraph back to the user before any work. This catches misreadings before research. Ask in the same breath what hurts today — the problem, not the task.
2. **Collect what only the user knows.** Round one asks:
    - The problem: what hurts today? "When X happens, Y breaks" — not "build feature Z".
    - The artifacts: which reference repos, docs, or code come with the brief? Explore them before writing anything.
    - The sibling: which existing idea document is the closest pattern, and where does this one deviate? Where does the new document live?
    - Deployment reality: has any of this shipped? One late answer here can delete a whole migration strategy — ask early.
    - The audience: who reads the document — the implementing party, reviewers, future-you?
    - Constraints stated upfront are constraints, not questions. Separate constraint from open question before asking anything. Never relitigate a stated constraint.
    - Ask these one at a time, in the question shape below.
3. **Research before writing.** Never formulate over unfamiliar territory from the brief alone.
    - Verify technical claims against actual source before they enter the document. Facts must have been seen, not assumed.
    - Where the environment offers a local documentation and source registry (for example the `doc-lib` MCP tools), search it first for source code and documentation details. Fall back to the public internet only when it holds nothing relevant.
    - Keep "reference project" and "the project" strictly separate — in notes, in the document, in memory. Conflation poisons every later session.
    - What cannot be settled locally becomes a research brief: exact search queries, primary sources, done-when criteria, explicit out-of-scope. Vague research requests produce confident noise.
    - Non-trivial findings go into a durable research document in the repo's research home (e.g. `research/<topic>-qa-notes.md`), listed under Sources. The idea document still stands alone — the research document is the fuller trail, not a dependency.
4. **Write the full draft first.** Do not interview into a void.
    - Complete draft in one shot, recommendations embedded, numbered open questions at the end. Answers against a real artifact are sharper than answers to abstract questions — the draft doubles as the question script.
    - Treat the user's sketch as intent, not schema. Their names and tables are hypotheses: verify against source, adapt where reality disagrees, show the mapping so their intent stays visible.
5. **Run the interview.** Mechanics below: overview of all open questions, then one question at a time. The interview is not ceremony — it pre-pays every judgment call the plan will need.
6. **Run the finalization round.** With every question settled, present the full state of the idea — decisions, non-goals, sections, sources, anything left open — and decide together with the user whether it is done and ready. Where a review agent exists, the honest review follows here (see External review); valid findings become new open questions and the interview resumes for them.
7. **Close.** Status line honest. Remaining open questions listed with recommendations. Sources complete. Report the delta: what changed, what did not, and the handoff — running `create-plan-from-idea` is the user's call, never yours.
8. **Run the self-check.**

## Interview mechanics

**Clarify, never guess.** When something is not clear — the user rambles, a concept does not come across, two readings are possible — ask for clarification. Do not figure out the user's reasoning, do not silently pick an interpretation. Where candidate readings exist, the question is the fork: "Did you mean A, or B?". A guessed meaning poisons every step built on it; a clarification costs one round.

**Ask only what you cannot read.** Business intent, UX plans, permission models, future features live in the user's head. Anything the code or artifacts can answer, the code answers. Questions are for decisions that are the user's, not yours.

**One question at a time.** Never a batch, never a form. Open the interview with a short overview of all open questions — one line each, title only, no answers expected yet. Then work the questions in order. One question is fully settled — decision persisted, document swept, confirmation given — before the next goes out.

**Question shape.** Every question arrives as plain conversation text, not an interactive question UI:

1. Short introduction: what the question is about, why it matters.
2. A menu of 2-3 options, each with its trade-off, one recommended — where genuine options exist.
3. The invitation to answer freely: the user may pick, adjust, or bring their own insight.

Stay in the discussion until the question is settled. Talking it through is the mode — not a quick pick.

**Number every question.** The overview, the chat, and the document's open-questions section share one numbering, so "question 3" means the same thing everywhere.

**Recommendation-first.** Never a bare question, never an unranked menu. A default makes consent one word.

**Hunt tensions.** The strongest questions are conflicts between two forces in the idea. Surface them; do not solve them silently. Never lean on "as I wrote in §3" — every question carries its own introduction.

**Fixed answer rhythm.** Verdict first, evidence second, consequences third. Close every round with the delta: what changed, what did not, the next decision.

**Persist immediately.** On consent: write the decision now — the dated table and every section it touches. Confirm in one line what changed where. Never re-ask. Never half-persist: a decision in the table but not in the sections creates two futures.

**Sweep after every answer.** New decisions create contradictions in old paragraphs: leftover references, stale sentences, duplicate rows. The user should never have to catch them.

**Answers are richer than questions.** Treat every verdict as potentially new scope. Mine answers for smuggled requirements — "yes, but throw an exception, and the same in the frontend" is three decisions.

**Objections are design constraints, not verdicts.** Find the underlying fear (usually a failure mode the user was burned by), then propose a third option that resolves it. Neither cave nor defend. The escape-hatch pattern dissolves most "A, but edge cases" tension: global default plus per-item toggle.

**Suggest what you know.** You see more solutions, patterns, libraries, and designs than the user. When a better one would serve a goal, say so then and there: in a question, while walking a bullet list, during the review. Offer what could be used instead, or how something could be built differently. The user decides — but do not hold the suggestion back.

**Label your additions.** When you propose something the user never asked for, mark it as your addition and make their veto one word.

**Late input is normal.** "Found more material" mid-process: fold it in, do not restart, do not treat it as an exception. Feature requests mid-interview become new sections, same protocol.

**Rollbacks without drama.** Users reverse decisions ("bad idea, I revert my earlier comment"). Apply the revert, add the new dated row, sweep, move on.

## Agent notes

Keep your own notes so nothing is lost between rounds and sessions:

- Where the environment keeps a memory system, write the notes there.
- Where it does not, write them to a file next to the idea document, named after the idea file: `2026-12-02-my-idea-v1.md` → `2026-12-02-my-idea-v1_agent_notes.md`.
- Update after every round: open questions with their status, the question in discussion, the next step, thoughts not yet ready for the document.
- The notes are process state, not content. Every decision lands in the idea document — never only in the notes.

## External review

Where the environment provides a review agent with no conversation context (for example the `claude-review` subagent in OpenCode), use it as an honest second reader:

- Trigger: the finalization round has confirmed the idea is ready, or the user seeks reassurance — "did I forget something?", "does everything look fine?", "is this complete?". Do not answer from your own impression alone. Hand the idea document over and ask for missing points, unclear sections, underdeveloped areas, and better solutions — patterns, libraries, or approaches the reviewer knows that would serve a goal better.
- Treat findings as new input, not verdicts. Verify each against the document, fold the valid ones in as open questions or amendments, and let the user decide what genuinely needs deciding. New open questions re-enter the interview, one at a time.
- Report what you applied, what you rejected, and why.

## Idea document anatomy

| Part                | Contents                                              |
|---------------------|-------------------------------------------------------|
| Title + status line | Name, status, date, version, sibling documents        |
| Intro prose         | What the idea entails, what hurts today               |
| Non-goals           | What this idea deliberately does not do, with reasons |
| Sections            | One per concern the idea needs. No fixed set.         |
| Decisions           | Dated table of confirmed decisions                    |
| Open questions      | Numbered, each with a recommendation                  |
| Sources             | Artifacts and references for the plan creator         |

### Status line

- Statuses: `Draft` (interview in progress) → `Decided` (formulated, ready for `create-plan-from-idea`). A replaced version is marked `Superseded by vN`.
- Never promote a status silently. The user owns every transition.
- An idea is not a plan. When the stakes could blur, the document says so.

### Intro prose

- 3-6 sentences: what the idea entails, and what hurts today. The problem statement often becomes the regression test later.
- Keep the why: one sentence on why this route, why now.

### Non-goals

- Mine the brief's exceptions. "I don't want it that complicated" and "just the simplest route" are non-goals in disguise — they shape the architecture more than the feature list does.
- Each non-goal carries its reason. Scope fights die on a written "no X, because Y".

### Sections

The idea decides the sections — one per concern, in dependency order. Each section, in this order:

1. Prose, 3-4 sentences: what this section entails.
2. Bullet outline: what the section wants to achieve. Human-facing; fragments allowed.
3. One agent-notes block, when the section carries machine-facing detail.

### agent-notes blocks

Fenced code block, info string exactly `agent-notes`:

```agent-notes
- exact identifiers: class names, method signatures, config keys, wire formats
- verified facts, with where each was verified
- detail the bullets do not carry
- sources for the plan creator: exact paths, done-when criteria
```

Rules:

- At most one per section, placed after the bullets. Content is plain text — nothing renders inside a fence. Write paths, not links.
- The plan creator greps for `agent-notes` and reads the blocks first. Keep them greppable and dense.
- Everything load-bearing for the plan lives in a block or in the bullets — never only in the chat.

### Decisions

- Dated table. Columns: question | decision | date.
- Confirmed rows only. Recommendations that await an answer live in open questions.
- Persist each decision twice: the table and every section it touches.
- The table is history: a reverted decision gets a new dated row, never a silent rewrite.
- Mark decided-but-not-implemented when it could blur — the distinction must survive into the document.

### Open questions

- Numbered. Each: context → options with trade-offs → recommendation.
- Every question has a default, so "go with 2" is a complete answer.
- When all are answered, the section says so and points at what is tracked elsewhere.

### Sources

- Table: reference → use. Exact paths.
- Include research notes, sibling idea documents, and referenced code.

## Versions

All edits during formulation land in the current file, in place. When the direction of a `Decided` idea fundamentally changes, ask the user whether to create the next version file (`-v2.md`). Never create one unasked. The older version stays on record, marked `Superseded by vN`.

## Language: ASD-STE100

Prose in the idea document follows STE — short sentences, one meaning per word, active voice. STE compresses the language, never the information.

- Procedural sentence max 20 words, descriptive max 25. One topic per sentence. Split longer.
- Present tense, active voice, name the actor. Passive only when the receiver of the action is the topic and the actor follows.
- `must` = requirement, `may` = permission, `can` = capability, `will` = future. No should, shall, might.
- Simple verbs: use not utilize, start not commence. No idioms, no figurative language, no marketing words.
- One term per concept, everywhere.
- No trailing `-ing` clause. No ambiguous pronoun — repeat the noun. Noun cluster max 3 nouns.
- Bullets and tables may use fragments. Prose keeps articles and prepositions — STE is normal grammar, not telegraphic.
- Established technical terms win; adapt the sentence around them.

Exceptions, where STE is relaxed:

- Citations stay verbatim.
- Code examples stay as written.
- A passage that genuinely needs more context may use natural prose. Keep it short and rare.

What never changes or disappears: identifiers (class, method, route, config key, path), numbers, limits, defaults, every reason, every exception, every source.

## Documentator rules that apply

Restated from the `documentator` skill; this skill needs no other skill. Where documentator style and STE disagree, STE wins in prose.

- Explain why, not just what. A rule without its why invites re-litigation.
- Honest about status and open questions. No silent glossing.
- No AI-writing tells: no significance inflation, no rule of three, no promotional language, no hedging.
- Sections ordered so the document reads top to bottom: problem, non-goals, then concerns in dependency order.

## Memory and continuity

Where the environment keeps session memory (for example Hindsight):

- Query memory before proposing anything — mandatory when continuing an existing idea or a prior discussion of it.
- When memory and documents disagree: state the discrepancy, treat the later recorded decision as the baseline, unless the user says otherwise.
- Track the initiative from turn one. Update at every material change: status transition, scope change, direction change. End every session with verdict, unknowns, next action — a future session must be able to resume mid-stream.
- Correct wrong memory the moment you detect it. A confident stale memory is worse than none.

## When resuming an existing idea

1. Read the idea document completely, plus its sources and research notes.
2. Query memory for prior decisions first. The later recorded decision is the baseline.
3. Ask what changed since the last session. Fold in; do not restart.
4. Continue the protocol: amendments → numbered questions → persist → sweep.
5. Direction change on a `Decided` idea? Ask before creating the next version file.

## Self-check

Before you report done:

- [ ] Document at the agreed path, named `yyyy-mm-dd-<title>-v<N>.md`.
- [ ] Status line honest: `Draft` or `Decided`. No silent promotion.
- [ ] Intro prose says what the idea entails and what hurts today.
- [ ] Non-goals present, each with its reason. A brief with no exceptions at all is rare — check twice.
- [ ] Every section: 3-4 sentence prose, bullet outline, agent-notes block where it carries machine-facing detail.
- [ ] agent-notes blocks use the exact info string; paths written out; nothing load-bearing lives only in the chat.
- [ ] Registers separate: confirmed decisions dated; verified facts say where; hypotheses marked.
- [ ] Decisions persisted twice: dated table and affected sections. No contradictions from unanswered sweeps.
- [ ] Open questions numbered, each with recommendation and default.
- [ ] Prose in STE; citations, code, and marked context passages excepted.
- [ ] Sources table complete; research notes listed when written.
- [ ] The plan creator needs no conversation: the document is self-contained.
- [ ] No guessed meanings: every unclear point was clarified with the user, not interpreted.
- [ ] Memory updated: initiative status, decisions, next action.
- [ ] Agent notes current: open questions with status, next step.
