# Idea document examples

Shapes from a real idea document, reformatted into this skill's convention. Paths are placeholders. "…" marks omissions. Match these shapes.

## Contents

1. [Status line and intro prose](#1-status-line-and-intro-prose)
2. [Non-goals](#2-non-goals)
3. [A section: prose, outline, agent-notes](#3-a-section-prose-outline-agent-notes)
4. [Decisions table](#4-decisions-table)
5. [Open questions](#5-open-questions)
6. [Sources](#6-sources)

## 1. Status line and intro prose

Note: status, date, version, sibling documents in one line. Intro prose: what the idea entails, what hurts today.

```markdown
# Idea: Generic user favorites (namespace / type / identifier)

**Status:** Draft. **Date:** 2026-09-03. **Version:** v1.
**Sibling:** `user-settings-and-config-schema.md` — same architecture family.
This idea borrows its patterns and stays much simpler.

This idea introduces generic user favorites: per-user, database-backed
set-membership records addressed by a triple of `namespace`, `type`, and
`identifier`. One mechanism serves every favorite use case in the frontend
and the backend. The existing `ModelFavoritesStore` is localStorage-only,
per-browser, and includes guests. It breaks when a user switches devices,
and it cannot back server-side features.
```

## 2. Non-goals

Note: each non-goal carries its reason.

```markdown
## Non-goals

- No registry of allowed namespaces and types. Free-form validated strings
  are enough; a registry can be added later as plugin groundwork.
- No migration of existing localStorage favorites. The experimental
  picker's data is dropped.
- No reusable "favorite star" UI component. Each consumer composes its own
  from the existing primitives.
```

## 3. A section: prose, outline, agent-notes

The core shape. Note the split: prose and bullets for the human author, the agent-notes block for the plan-creating agent. Prose is 3-4 sentences; bullets are the outline; the block carries identifiers, verified facts, and sources.

````markdown
## Part 1 — Backend domain layer

Favorites need one repository and one service. The layout mirrors the
settings domain without its complexity: no castable objects, no
storage-backend selection, no diff engine. One row is one favorite. Guests
get no favorites at all.

- New domain: `App\Services\Users\Favorites\`, repository under
  `App\Services\Users\Repositories\`
- Model gains the contextual-scope guard the settings model has
- Service resolves the user per call; guests throw
- Mutations invalidate the per-user cache

```agent-notes
- Repository: extends AbstractRepositoryWithContextualScopes. The name
  suffix-stripping resolves UserFavoriteValue without #[UseModel].
- Repository methods (User explicit in every method, no auth-guard
  dependence):
  getForUser(User, ?type, ?namespace) · existsForUser(User, type,
  identifier, namespace) · createForUser(...) idempotent ·
  deleteForUser(...) · deleteAllForUser(User)
- Service: #[Singleton], @api, injects UserContext + repository, never
  Auth::user().
- Service API: isFavorite(type, identifier, namespace?) ·
  markAsFavorite(...) idempotent · removeAsFavorite(...) idempotent ·
  getFavorites(?type, ?namespace). namespace = null resolves to
  DEFAULT_NAMESPACE = 'app-core'.
- Identity map keyed by USER ID, never a single slot: a user switch
  inside a long-lived worker must not leak another user's set
  (settings lesson, verified in app/Services/Users/Settings/).
- Listener: DeleteUserFavoriteValues handles UserRemovedEvent ->
  deleteAllForUser. UserRemovedEvent is not dispatched anywhere yet; the
  cleanup activates when the user-removal flow gets wired.
- Source: app/Services/Users/Settings/ — the layout this part mirrors.
```
````

## 4. Decisions table

Note: confirmed rows only, dated. The table is history — a revert adds a new row.

```markdown
## Decisions

| Question | Decision | Date |
|---|---|---|
| Guest behavior | Every service method throws MissingAuthenticatedUserException, read and write. The frontend surfaces the failure state. | 2026-09-03 |
| Default namespace | `null` resolves to `app-core` on the backend and the frontend. Both layers agree. | 2026-09-03 |
| Duplicate POST | Idempotent: creating an existing favorite returns the existing row. The unique index `(namespace, type, identifier, user_id)` is the guard. | 2026-09-03 |
| localStorage migration | None. Existing per-browser favorites are dropped. | 2026-09-03 |
| Debounced writes | 500 ms per favorite key; rapid toggles coalesce. | 2026-09-04 |
```

## 5. Open questions

Note: numbered, recommendation-first, each with an alternative. A default makes consent one word.

```markdown
## Open questions

1. **Validation depth.** Free-form strings with format and length checks
   only (recommended — a registry of allowed values adds plugin coupling
   this idea does not need). Alternative: a config-driven registry per
   namespace.
2. **Failure surfacing.** Failed writes surface as toasts via
   `useToastContext()` (recommended — console warnings hide failures from
   the user). Alternative: inline component state per consumer.
```

## 6. Sources

Note: exact paths, one row per reference, research notes included.

```markdown
## Sources

| Reference | Use |
|---|---|
| `research/user-favorites-qa-notes.md` | Q&A and evidence trail from formulation |
| `ideas/user-settings-and-config-schema.md` | The architecture family this idea mirrors |
| `app/Services/Users/Settings/` | Verified layout of the settings domain |
```
