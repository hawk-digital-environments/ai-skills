---
name: create-plan-from-idea
description: "Turn a source idea or design document into a detailed, self-contained implementation plan directory written in ASD-STE100 Simplified Technical English. Use when asked to create, write, or update an implementation plan from an idea, concept, architecture, or design document, or to turn a design discussion into an actionable plan."
---

# Create plan from idea

## What you build

Input: one source file — an idea, concept, architecture, or design document. A formulated idea document from the `create-idea` skill (step 1 of the idea pipeline) fits directly.

Output: a plan directory — a set of markdown files an implementing agent can work from **without reading the source discussion**.

The plan is the implementation source, not a summary:

- Every decision, contract, name, rule, exception, and rejected alternative in the source appears in the plan, written in ASD-STE100 (Simplified Technical English) — a controlled-language standard: short sentences, one meaning per word, active voice.
- STE simplifies the language, never the content. A plan in STE carries the same information in simpler sentences.
- The source file stays untouched. The plan copies the decisions and reasons in, and lists the source under "Source material" for reference only.

Before writing, read [`reference/plan-examples.md`](reference/plan-examples.md). It holds extracts from two real plans that define this format.

## Workflow

1. **Read the source completely.** Open linked materials too (Q&A notes, prior design documents, referenced code). The plan must carry every decision. Where the environment offers a local documentation and source registry (for example the `doc-lib` MCP tools), search it first for source code and documentation details; fall back to the public internet only when it holds nothing relevant.
2. **Confirm the output location.** Default: a sibling directory of the source document, named after the source file without its extension (`2026-12-02-my-idea-v1.md` → `2026-12-02-my-idea-v1/`), entry file `plan.md`. Repos with an older plan convention keep a `plans/` home (`schema-exchange-format.md` → `plans/schema-exchange-format/`, entry file `README.md`). Ask when this is not obvious.
3. **Collect unresolved points.** Ask the user to settle only the points that block a correct plan. Record the rest in `07-open-questions.md`, each with a blocks pointer. Never invent a resolution. Where the source is unclear — ambiguous wording, a concept that does not come across — ask for clarification. Do not guess the author's reasoning. A plan may ship as an honest Draft with open questions.
4. **Confirm the outline.** List the files and what each gains. Get approval before writing.
5. **Write the plan.** Follow the anatomy and the language rules below.
6. **Run an honest review.** Where the environment provides a review agent with no conversation context (for example the `claude-review` subagent in OpenCode), have it review the finished plan: missing decisions, underdeveloped sections, claims that need verification. Verify each finding against the plan and the source. Fix mechanical issues yourself; turn judgment calls into open questions (`07-open-questions.md`) or a question round for the user.
7. **Run the self-check.** Then report status and open questions to the user.

## Plan anatomy

| File | Contents |
|---|---|
| `plan.md` | Index and entry point. Recipe below. (`README.md` in plans written before this convention.) |
| `01-goal.md` | Goal, current problems, success criteria |
| `01-01-contracts-and-stability.md` | Public contracts, stability and naming rules, markers such as `@api` |
| `04-NN-<topic>.md` | Design sections. One concern per file. |
| `04-NN-<topic>.example.md` | Sibling example files for a section. Real code extracts. |
| `06-implementation-phases.md` | Ordered phases, task tables, acceptance tests |
| `07-open-questions.md` | Resolved and open questions, accepted limitations, sealed decisions |

Numbering rules:

- `01-goal.md` first. `06` and `07` keep their numbers.
- If the source numbers its sections, mirror them (§4.3 → `04-03-*.md`). Otherwise assign `04-NN` sequentially, dependency order first.
- Add or drop files as the domain needs. Keep the three anchors: goal, phases, open questions. Example files exist only where a section needs one.

### Entry-point recipe (`plan.md`)

In this order:

1. Title and status quote. Status is honest: `Draft / In Progress` (open questions marked) or `Decided / Ready for implementation`.
2. Purpose — what the work builds, and the boundary it holds.
3. Source material — table: reference → use. State that decisions and reasons are copied in, so implementation does not depend on reading them.
4. Non-negotiable principles — numbered, one sentence each.
5. Document index — table: file → contents.
6. Prior art and rejected alternatives — table: alternative → reason for rejection. Rejected alternatives are load-bearing: they stop later agents from re-litigating settled questions.
7. Deferred and tracked work — items deliberately outside this plan.
8. Terminology — table: term → meaning. One row per concept, used consistently everywhere.
9. Implementation order — numbered list: the build order, ending with the verification command(s).
10. Optional: quick-reference tables (command lifecycle, key classes, directory trees) when the domain benefits.

### Section files

- One concern per file (discovery, validation, storage, frontend, …). Order dependency-first.
- Open with the contract: bullets of what the thing is and does ("The exchange document: is generated per actor, contains one node per resource, …").
- Then rules as bullet or table lists. Instructions in imperative form: "Do not create a second attribute map."
- Keep the *why*. If the source gives a reason, the plan carries it, in a simple sentence or a table row. A rule without its why invites re-litigation.
- Tables for contracts, rules, decisions. Fragments are fine inside tables. Prose outside tables is full STE.

### Example files

- Suffix `*.example.md`. One per section (`04-01-descriptors.example.md`) or one per concern (`04-02-plugin-entry-point.minimal-plugin.example.md`).
- State that the examples show shape, not complete implementations.
- Extracts, not dumps. Show the lines that carry the convention — attributes, return types, `@api` markers, exact signatures. Cut unrelated lines, keep the shape honest. Never paste a whole class as one block with bullets after it.
- Give each block its own prose context: what it shows, which lines are load-bearing.
- Code in example files is real and copyable: a reader reproduces it in their own code.

### Implementation phases

- One phase per deliverable boundary. Each phase opens with a one-sentence goal.
- Split a phase into sub-phases when tasks can run in parallel.
- One task table per sub-phase. Columns: `#` (dotted id, e.g. `1.2.3`), `Task` (imperative, specific, names the class or command), `Dependencies` (task ids), `Notes` (constraints, pointers, acceptance).
- End with an appendix table: open question → tasks it blocks.

### Open questions

- Resolved questions: question and solution, marked resolved.
- Open questions: marked open, each with a blocks pointer.
- Known accepted limitations: list. What this version deliberately does not do.
- Decisions that must not be reopened: list. Sealed choices later agents must not re-litigate.

## Language: ASD-STE100

STE keeps plan prose unambiguous for non-native speakers and implementing agents.

### Sentences

- Procedural sentence max 20 words. Descriptive max 25. Longer → split.
- One topic per sentence.
- Present tense, active voice. Name the actor: "The installer writes the cache file." Use passive only when the receiver of the action is the topic and the actor follows: "is written by the installer".
- Imperative for tasks and rules: "Implement `ConfigService`." "Do not call `php` directly."

### Words

- One word, one meaning. One term per concept, everywhere. Never alternate "plugin" and "package" for the same thing.
- `must` = requirement. `may` = permission. `can` = capability. `will` = future. No should, shall, might.
- Prefer the simple verb: use not utilize, start not commence, end not terminate, before not prior to.
- No idioms, no figurative language, no marketing words.
- Noun cluster max 3 nouns. "plugin cache file path builder" → restructure.
- Keep articles and prepositions. STE is normal grammar, not telegraphic.

### Ambiguity

- No trailing `-ing` clause. "…, ensuring that X" → "This makes sure that X."
- `This` must be followed by its noun, or repeat the noun.
- Prefer repeating a noun over an ambiguous pronoun.

### Formatting

- Vertical lists for three or more parallel items.
- Tables for contracts, rules, decisions, task lists.
- Fragments only inside tables and list items.
- Do not distort established technical terms to force compliance. A term of art wins; adapt the sentence around it.

## STE is not lossy

These never change or disappear:

- Identifiers stay exact: class, method, command, route, config key, file path, status code, version.
- Every rule, exception, edge case, and acceptance criterion from the source.
- Every reason, in a simple sentence or table row.
- Every rejected alternative with its reason.
- Numbers, limits, orderings, defaults.

When the source is verbose, compress the language, not the information: one 60-word paragraph with four rules becomes four short list items.

## Documentator rules that apply

These rules come from the `documentator` skill. They are restated here, so this skill needs no other skill to work. They apply where they do not conflict with STE:

- One audience per page: the implementing agent.
- Explain why, not just what.
- Navigation tables for self-routing (the entry-point index).
- Honest about status, debt, and open questions. No silent glossing.
- No AI-writing tells: no significance inflation, no rule of three, no promotional language, no hedging.
- Conflict rule: where documentator style (dropped articles, fragments) and STE disagree, STE wins. Full sentences, normal articles, in prose.

## When updating an existing plan

1. Read the existing plan and the changed source material. Diff the decisions.
2. Apply changes in place. Keep file numbering stable; do not renumber sections other agents already reference.
3. Move resolved questions to resolved, with the solution.
4. Keep the entry-point index and implementation order in sync.
5. Re-run the self-check.

## Self-check

Before you report done:

- [ ] Every source decision, contract, name, rule, exception, and rejected alternative appears.
- [ ] Plan is self-contained: the implementer needs no source discussion.
- [ ] No prose sentence over 20 words (25 descriptive). No passive without actor. No `-ing` tails. No idioms.
- [ ] One term per concept, matching the entry-point terminology table.
- [ ] Index links valid. Code fences balanced. No TODO/TBD markers.
- [ ] Status honest. Open questions marked with blocks pointers.
- [ ] Task ids unique. Dependencies reference existing ids.
- [ ] Example files show real, copyable shapes.
