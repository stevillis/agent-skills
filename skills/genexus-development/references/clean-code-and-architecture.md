# Clean Code, KISS, DRY, and SRP in GeneXus

Most bugs in legacy GeneXus Knowledge Bases happen because a small change in one `Sub` or `Event` silently alters state expected by another block. These guidelines translate software engineering principles directly into GeneXus mechanics.

## 1. The Variable Scope Trap (`Sub` vs. `Procedure`)

In GeneXus, **variables have object-level scope within an execution**, not block-level or `Sub`-level scope.
During a single execution (in a Procedure, or within one Web Panel event cycle such as `Start`/`Refresh`/`Load` or an event calling multiple `Subs`), if `Sub 'calculateTotals'` modifies `&i`, `&aux`, or `&status`, the caller and any other `Sub` running in that cycle see the mutated value.

> **Web Panel state note:** Across separate Web Panel event loopings (postbacks), a variable only preserves its value if it is placed on the screen (Form) or declared as a `Parm()` parameter in Rules. A variable used only inside code/a `Sub` (neither on screen nor in `Parm()`) is **not** preserved between event round-trips.

**Rules:**

- **Extract business logic to a `Procedure`**: A `Procedure` gives you true variable isolation and an explicit `Parm(in:..., out:...)` interface.
- **Keep `Sub`s small and UI-focused**: Reserve `Sub`s for thin screen helpers (e.g., `Sub 'toggleFilterPanel'`, `Sub 'clearGridSelection'`) inside a single Web Panel.
- **Never share scratch variables silently**: Avoid generic names like `&aux`, `&var`, `&flag`, or `&ret`. Name variables for their exact purpose (`&filteredOrderCount`, `&hasPendingInvoice`).

## 2. Single Responsibility Principle (SRP) by Object Type

Assign each piece of logic to the GeneXus object built for it:

| Responsibility | Right GeneXus Object | Anti-Pattern to Avoid |
| :--- | :--- | :--- |
| Screen orchestration, button clicks, UI visibility | **Web Panel / Panel** | 1,000+ lines of business rules and DB mutations in `Event Start` or `&btnSave.Click` |
| Business workflows, calculations, batch updates | **Procedure** | Monolithic "God Procedure" doing validation + DB writes + PDF + email in one source |
| Entity integrity & field validation | **Transaction Rules** | Duplicating the same `Error()` / `If` checks across 4 Web Panels |
| Building structured SDTs / collections from DB | **Data Provider** | Imperative `For Each` + `New()` + `.Add()` boilerplate inside Procedures |
| Programmatic entity persistence using Transaction rules | **Business Component** | Raw `New` / `For Each` updates that bypass Transaction validation rules |

### Keep `Event Start` and Control Events Thin

An `Event Start` or `&btnConfirm.Click` should read like a high-level table of contents:

1. Validate UI preconditions (guard clauses).
2. Delegate work to focused Procedures / Data Providers.
3. Render feedback messages or refresh UI state.

## 3. KISS (Keep It Simple, Stupid)

### Use Guard Clauses and Early `Return`

Deeply nested `If / Else` chains hide the main execution path and make diffs dangerous.

**Prefer:**

```genexus
If &customerId.IsEmpty()
    &errorMessage = "Customer is required."
    Return
EndIf

If Not &hasPermission
    &errorMessage = "Insufficient permissions."
    Return
EndIf

// Main happy path stays unindented
```

### Keep `For Each` Blocks Predictable and Fast

- Always specify `Order` when processing sequence matters or when using `break` / control-break logic.
- Always filter with explicit `Where` conditions instead of loading broad rows and skipping with `If` inside the loop.
- Avoid deep `For Each` nesting inside UI events; move complex multi-table queries into a `Data Provider` or `Procedure`.
- **Short-circuit existence checks with `Exit`**: When a `For Each` only checks whether at least one matching row exists, leaving out `Exit` forces GeneXus to iterate through every matching row—degrading performance as the table grows.

**Prefer:**

```genexus
&isConditionAttended = False
For Each
    Where MyField1 = &condition1
    Where MyField2 = &condition2

    &isConditionAttended = True
    Exit
EndFor
```

*(If the `For Each` lives in a dedicated boolean-check Procedure whose only job is returning `&isConditionAttended`, `Return` right after `&isConditionAttended = True` is equally effective.)*

## 4. DRY (Don't Repeat Yourself) — Without Over-Engineering

- **Extract at 2–3 occurrences**: If the same `For Each` query, discount formula, or permission check appears in multiple objects, extract a dedicated `Procedure` or `Data Provider`.
- **Replace Magic Literals with Domains**: Use **Enumerated Domains** (e.g., `OrderStatus.Pending`, `OrderStatus.Approved`) instead of `"P"`, `"A"`, `1`, `2` scattered in `Where` and `If` statements.
- **Avoid Premature Flags**: Do not add boolean flags like `&isSpecialCaseFromScreenX` to a shared Procedure to force two unrelated behaviors into one object. Split into two clear Procedures or extract the truly shared step.

## 5. Predictable Data Contracts & Transaction Boundaries

- **Always qualify `Parm()`**: Explicitly specify `in:`, `out:`, or `inout:` for every parameter.
- **Respect `in:` semantics**: Treat `in:` parameters as read-only inputs. Use `out:` for return values and `inout:` only when mutation is explicitly intended.
- **Centralize `Commit` / `Rollback`**: Low-level helper Procedures should perform database operations without issuing unexpected `Commit`s, letting the orchestrating Procedure or caller control the unit of work (unless the Procedure is explicitly designed as an autonomous logger/unit).

## 6. The Boy Scout Rule (Scoped Continuous Cleanup)

Always leave the code you touch cleaner than you found it—without turning a focused change into a risky KB-wide refactor:

- **Clean up inside objects you are already modifying**:
  - Remove dead commented-out blocks, leftover debug `Msg()`/`Log.Debug()` calls, and unreferenced variables.
  - Add missing `EndEvent // ...` and `EndSub // ...` closing comments on touched blocks.
  - Fix obvious local issues in the block you are editing (e.g., adding `Exit` to an existence-check `For Each`, clarifying a cryptic variable name, or flattening an unnecessary `If / Else` with an early `Return`).
- **Keep cleanup scoped to avoid GXserver friction**: Do not lock and edit *unrelated* objects just for cosmetic cleanup during a bug fix or feature task—that creates unnecessary locks, merge conflicts, and harder-to-review commits. If broader cleanup is needed, handle it as its own dedicated task.
