# GeneXus Architecture & Scope Patterns

Deep reference for GeneXus-specific execution semantics, object selection, query behavior, and transaction boundaries.

## 1. Object-Wide Variable Scope & Web Panel Persistence

In GeneXus, **all variables in an object share object-wide scope within an execution**—there are no `Sub`-local variables.
During a single execution (in a `Procedure`, or within one Web Panel event cycle such as `Start`/`Refresh`/`Load` or a control event calling multiple `Subs`), if `Sub 'calculateTotals'` mutates `&i`, `&aux`, or `&status`, the caller and any sibling `Sub` see the mutated value.

> **Web Panel postback state:** Across separate Web Panel round-trips, a variable preserves its value **only** if it appears on the Form (screen) or in the object's `Parm()` rule. A variable used strictly in code/a `Sub` resets between postbacks.

- Extract business rules, DB mutations, and reusable calculations to a `Procedure` so `Parm(in:..., out:...)` enforces variable isolation.
- Reserve `Subs` for small, UI-only helpers inside a single panel (e.g., `Sub 'toggleFilterPanel'`, `Sub 'clearGridSelection'`).
- Replace ambiguous scratch names (`&aux`, `&var`, `&flag`, `&ret`) with intent-revealing names (`&filteredOrderCount`, `&hasPendingInvoice`).

## 2. Object Selection Matrix

| Responsibility | Target Object | Anti-Pattern to Avoid |
| :--- | :--- | :--- |
| Screen orchestration, button clicks, UI visibility | **Web Panel / Panel** | Business rules and DB mutations directly inside `Event Start` or `&btnSave.Click` |
| Business workflows, calculations, batch updates | **Procedure** | One "God Procedure" combining validation, DB writes, PDF generation, and email |
| Entity integrity & field validation | **Transaction Rules** | Duplicating `Error()` / `If` checks across multiple Web Panels |
| Building structured SDTs / collections from DB | **Data Provider** | Imperative `For Each` + `New()` + `.Add()` loops inside Procedures |
| Programmatic persistence using Transaction rules | **Business Component** | Raw `New` / `For Each` writes that bypass Transaction validation rules |

Structure `Event Start` and control events in three steps:

1. Validate UI preconditions with guard clauses (`If &orderId.IsEmpty() ... Return`).
2. Delegate to focused `Procedures` / `Data Providers`.
3. Display feedback messages or refresh UI state.

## 3. Control Flow & `For Each` Patterns

### Early `Return` Guard Clauses

```genexus
If &customerId.IsEmpty()
    &errorMessage = "Customer is required."
    Return
EndIf

If Not &hasPermission
    &errorMessage = "Insufficient permissions."
    Return
EndIf

// Happy path stays unindented
```

### `For Each` Query Discipline

- Specify `Order` whenever processing sequence matters or when using `break` / control-break logic.
- Filter with `Where` clauses instead of scanning broad tables and skipping rows with `If` inside the loop.
- Handle `When None` whenever a missing record should return an error, set a default, or branch control flow.
- **Short-circuit existence checks**: Always place `Exit` immediately after setting the found flag so GeneXus stops on the first matching row instead of scanning all matches:

```genexus
&isConditionAttended = False
For Each
    Where MyField1 = &condition1
    Where MyField2 = &condition2

    &isConditionAttended = True
    Exit
EndFor
```

*(Inside a dedicated boolean-check `Procedure` whose sole responsibility is returning `&isConditionAttended`, `Return` immediately after `&isConditionAttended = True` works equivalently.)*

## 4. Shared `Procedure` Contracts & Transaction Boundaries

- **Extract duplicated DB/formula logic**: Move repeated `For Each` queries or calculations (appearing 2–3+ times) into a `Procedure` or `Data Provider`, and replace magic literals (`"P"`, `"A"`, `1`, `2`) with **Enumerated Domains** (`OrderStatus.Pending`).
- **Avoid caller-specific flag parameters**: Do not add boolean flags like `&isSpecialCaseFromScreenX` to force divergent behaviors into a shared `Procedure`. Split into separate `Procedures` or extract only the genuinely shared step.
- **Respect `Parm()` qualifiers**: Treat `in:` parameters as read-only inputs; use `out:` for outputs and `inout:` only when intentional mutation is required.
- **Centralize `Commit` / `Rollback`**: Keep `Commit` and `Rollback` in the orchestrating `Procedure` or `Event` rather than inside low-level helper `Procedures` (except autonomous logger/audit units designed to commit independently).

## 5. Scoped Cleanup in GXserver Knowledge Bases

- Fix missing `EndEvent`/`EndSub` comments and un-short-circuited existence-check `For Each` loops **only inside objects you already need to modify**.
- For leftover `Msg()`/`Log.Debug()` traces, hardcoded test IDs, potential dead code, commented-out blocks, or unreferenced variables inside modified objects, **warn the user** rather than deleting them automatically—developers may keep them intentionally to track risky changes and revert easily if needed, and should decide what to discard.
- Do not check out or lock *unrelated* objects solely for cosmetic cleanup during a bug fix or feature change; handle broader KB cleanup as a dedicated task to avoid unnecessary locks and merge conflicts.
