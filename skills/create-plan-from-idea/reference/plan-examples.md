# Plan format examples

Extracts from the two exemplar plans that define this format: the plugins plan (Draft status) and the schema-exchange-format plan (Decided status). The plan text is copied in, so nothing outside this skill directory is needed. Extracts are sometimes shortened; paths inside them are generic placeholders. "…" marks omissions. Match these shapes.

Note: newer plans name the entry file `plan.md` and live as sibling directories of their idea document. The extracts below show the older `README.md` name — the recipe is the same.

## Contents

1. [README: index and entry point](#1-readme-index-and-entry-point)
2. [Goal file](#2-goal-file)
3. [Section prose in STE](#3-section-prose-in-ste)
4. [Example files](#4-example-files)
5. [Phase task tables](#5-phase-task-tables)
6. [Open questions](#6-open-questions)

## 1. README: index and entry point

From the schema-exchange-format plan README (Decided status), plus one piece from the plugins plan README (Draft status).

### Status and self-contained statement

```markdown
# Resource Schema Exchange Format — Implementation Plan

> Status: **Decided / Ready for implementation**
>
> This plan is the implementation source. It is self-contained: an implementing
> agent does **not** need the design conversation, the Q&A notes, or the earlier
> architecture document to implement the work.
```

Draft variant, from the plugins plan:

```markdown
# HAWKI Plugin Architecture

> Status: **Draft / In Progress** — open questions are marked with `[?]`
```

### Source material

Note the sentence that makes the plan independent of its sources.

```markdown
## Source material

These files are historical references. The decisions and reasons are copied
into this plan, so implementation does not depend on reading them.

| Reference | Use |
|---|---|
| `ideas/<topic>.md` | The accepted concept document. |
| `research/<topic>-qa-notes.md` | The Q&A and evidence trail. |
```

### Principles, index, rejected alternatives, terminology

Note: each principle is one sentence. Each rejection carries its reason.

```markdown
## Non-negotiable principles

1. The backend owns data semantics. The frontend owns presentation.
2. One descriptor declaration has many projections.
3. Fields are self-describing runtime objects, not arrays or vendor wrappers.
…

## Document index

| File | Contents |
|---|---|
| [`01-goal.md`](01-goal.md) | Goal, current problems, success criteria |
| [`04-01-descriptors.md`](04-01-descriptors.md) | Descriptor families, registry, CRUD, relationships, lifecycle |
| [`04-01-descriptors.example.md`](04-01-descriptors.example.md) | Descriptor, CRUD, relationship, and registry examples |
| [`06-implementation-phases.md`](06-implementation-phases.md) | Ordered phases and acceptance tests |
| [`07-open-questions.md`](07-open-questions.md) | Items that require implementation feedback |

## Prior art and rejected alternatives

| Alternative | Reason for rejection |
|---|---|
| Symfony form engine | HAWKI needs a JSON-first projection consumed by several frontend systems, not a server-rendered form abstraction. |
| Server-owned JSON Forms UI schemas | JSON Forms couples the schema to one UI framework. HAWKI keeps presentation in the frontend and uses neutral field documentation. |

## Terminology

| Term | Meaning |
|---|---|
| Descriptor | The HAWKI declaration that owns a resource's API surface. |
| Projection | A typed representation built from a descriptor graph. |
```

### Quick-reference tables (plugins plan)

Optional README addition for domains with a lifecycle or a class inventory:

```markdown
| Action | What happens |
|--------|-------------|
| `composer require vendor/plugin` | Composer installs the package. `post-update-cmd` fires automatically, running `hawki:plugins:composer:post-update` which: scans `composer.lock` for `type:hawki-plugin` packages, writes `bootstrap/cache/plugins.php`, runs plugin migrations, publishes plugin public assets |
```

## 2. Goal file

From the plugins plan. Short: one goal paragraph, one capability list.

```markdown
# 1. Goal

Make the HAWKI Laravel application extensible by third parties (e.g. university IT departments, internal HAWK teams) without requiring changes to the core codebase. A plugin should be able to:

- React to domain events (room created, message sent, user removed, …)
- Add new API routes and controllers
- Register custom SyncLog handlers (push real-time state to connected clients)
- Register custom AI Tools
- Extend the health-check result set
- Contribute frontend configuration / feature flags
- Optionally: add database migrations and model observers
```

The schema-exchange-format plan adds a "Current problem" section (drift table: defect → result), a "Target" section, and a "Success criteria" list — use that shape when the source discusses existing pain.

## 3. Section prose in STE

From the schema-exchange-format plan. Note the contract bullets, the is/is-not list, and the imperative rules.

````markdown
# 4.3 Exchange Document

## Contract

The exchange document:

- is generated per actor,
- is generated per request,
- contains one node per resource,
- uses standard JSON Schema draft 2020-12 keywords,
- places HAWKI metadata under `x-hawki`,
- omits empty members.

The exchange format rejects `If-Match` and ETag concurrency. It has no
`versioned` flag and no `HasConcurrency` concern. Writes are last-write-wins
unless a resource domain deliberately implements stricter policy.

## Versioning

`version` is the exchange document contract. It is not:

- the descriptor revision,
- the record version,
- the API version.

Rules:

- add a member without a major bump only if a v2 client can ignore it safely,
- change a member meaning with `3.0`,
- …
- reject a client request for an unsupported document version.

## Properties

`properties` is the single data-contract source.

Use JSON Schema keywords:

```text
type, enum, const, format, minimum, maximum, minLength,
maxLength, pattern, default, readOnly, nullable types
```

Do not create a second attribute map with a private HAWKI vocabulary.

`opis/json-schema` is the test oracle. Each emitted document must validate.
````

## 4. Example files

Two real patterns. Both state shape-not-implementation, and both give each block prose context.

### Pattern A: one example file per section

From the schema-exchange-format plan: one example file per section.

````markdown
# 4.1 Descriptor Examples

These examples show contracts and declaration shape. They are not complete
implementations.

## Eloquent descriptor

```php
class SystemModelDescriptor extends EloquentDescriptor
{
    public static function type(): string
    {
        return 'system-models';
    }

    /** @return class-string<SystemModel> */
    public static function model(): string
    {
        return SystemModel::class;
    }

    public function fields(EloquentFieldBuilderInterface $f): void
    {
        $f->string('modelType', 'model_type')
            ->validate([
                'required',
                'string',
                'max:255',
            ])
            ->sortable();
    }

    public function crud(CrudConfigurator $crud): void
    {
        $crud->read();
        $crud->write(destroy: true);
        $crud->canManage();
    }
}
```
````

### Pattern B: one example file per concern

From the plugins plan: one example file per concern. Title names the concern, code leads, prose after each block explains the load-bearing lines.

````markdown
# Example: Minimal Plugin Implementation

```php
// plugin/DeeplPlugin.php
namespace Hawk\DeeplPlugin;

class DeeplPlugin extends AbstractHawkiPlugin
{
    public function getDisplayName(): string { return __('hawk/deepl-plugin::plugin.name'); }
    public function getDescription(): string { return __('hawk/deepl-plugin::plugin.description'); }
    public function getServiceProviders(): array { return [Providers\DeeplServiceProvider::class]; }
}
```

`getDisplayName()` and `getDescription()` call the Laravel `__()` helper directly. Translation is resolved at call time — no intermediate registry method is involved.

`DeeplPlugin` does not declare a constructor — it inherits the one from `AbstractHawkiPlugin`.
````

## 5. Phase task tables

From the plugins plan. Note the phase goal line, the sub-phase intro sentence, and the dotted task ids.

```markdown
## Phase 1 — Core Plugin Infrastructure

> **Goal:** The Laravel application can discover, load, and manage plugins via Composer. Plugins have a stable entry-point contract, service provider wiring, translation loading, asset publishing, and database-backed configuration. The Docker entrypoint supports runtime plugin installation.

### Phase 1.1 — Plugin Entry-Point Contract

Define the `@api` plugin interface before any other component depends on it.

| #     | Task                                    | Dependencies | Notes |
|-------|-----------------------------------------|--------------|-------|
| 1.1.1 | Implement `HawkiPluginInterface` with `pluginName`, `pluginVersion`, `getNamespace()`, `getServiceProviders()`, … | — | Minimal interface; all methods are read-only |
| 1.1.2 | Implement `AbstractHawkiPlugin` with sensible defaults for all interface methods; `getNamespace()` normalizes from Composer package name | 1.1.1 | Plugin authors extend this, not implement the interface directly |
| 1.1.4 | Write "Hello World" reference plugin demonstrating `AbstractHawkiPlugin`, a ServiceProvider, a translation file, and an optional frontend bundle | 1.1.2 | Used as the reference for all later integration tests |
```

Appendix pattern, same file — every open question gets a blocks pointer:

```markdown
## Appendix: Open Questions That Block Specific Tasks

| #  | Question                                                | Blocks                                                |
|----|---------------------------------------------------------|-------------------------------------------------------|
| #4 | Frontend slot/zone model and `slotRegistry` API surface | Phase 4 entirely                                      |
| #7 | `storagePath()` and Flysystem convention for plugins    | Finalize `AbstractHawkiPlugin::storagePath()` default |
```

## 6. Open questions

From the schema-exchange-format plan. Note the three sections: feedback to collect, accepted limitations, sealed decisions.

```markdown
# 7. Open Questions

There are no design questions that block implementation. The following items
need implementation feedback during the phases.

## Implementation observations to collect

| Area | Required feedback |
|---|---|
| Vendor schema adapters | Which vendor hooks need a typed base override instead of `configureField()`? |
| OpenAPI serializer | Which upstream warnings occur with `Mode::SPEC` and OpenAPI `3.2`? |

## Known accepted limitations

- No schema cache tier at all in v1; descriptors are built fresh per request.
- Admin-panel GUI generation from config schemas is a later unit of work.

## Decisions that must not be reopened casually

- No generated runtime PHP.
- No route-table inference for descriptor endpoints.
- No frontend Laravel-rule mirror.
```
