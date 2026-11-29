---
name: genexus-development
description: >-
  Guides GeneXus code generation, refactoring, code review, and team versioning.
  Use when writing, reviewing, or refactoring GeneXus objects (Procedures, Web Panels,
  Transactions, Data Providers, Business Components), enforcing naming and formatting
  standards, applying Clean Code/KISS/DRY/SRP in GeneXus, or preparing commits for GeneXus Server.
---

# GeneXus Development Standards

Generate, review, and refactor GeneXus code for **predictability, maintainability, and safe debugging**.
In GeneXus, fragile code usually comes from object-global variable scope, monolithic `Event Start` / `Sub` blocks, hidden side effects, and noisy diffs. Follow these rules whenever authoring or reviewing GeneXus objects.

## Workflow

1. **Identify the Object & Responsibility**: Determine whether logic belongs in a `Transaction` (entity rules), `Data Provider` (structured read/SDT assembly), `Procedure` (isolated business logic or mutation), or `Web Panel` (thin UI orchestration).
2. **Isolate Scope Before Writing Logic**: Prefer a dedicated `Procedure` with explicit `Parm()` over a large `Sub` whenever logic has business rules, database writes, or reuse potential.
3. **Apply Naming & Formatting Rules**: Follow the strict casing, block-closing comments, and multi-line parameter conventions below.
4. **Apply Clean Code / KISS / DRY / SRP Checks**: Keep nesting shallow with early `Return`, eliminate magic literals with Domains, and avoid mutating shared object variables across `Subs`.
5. **Run the Versioning Checklist**: Before committing to GeneXus Server, clean debug logs, release unused locks, and inspect every object diff.

## 1. Naming Conventions

| Element | Convention | Good | Avoid |
| :--- | :--- | :--- | :--- |
| **Variables** | `camelCase` | `&orderTotal`, `&isValid` | `&OrderTotal`, `&order_total` |
| **Variables based on an Attribute** | Match exact casing of the base Attribute if it is not `camelCase` | `&PROid` (from `PROid`), `&CLIcod` | `&proId`, `&pro_id` |
| **Subroutines (`Sub`)** | `camelCase` | `Sub 'loadFilters'` | `Sub 'LoadFilters'`, `Sub 'load_filters'` |
| **Named Events** | `PascalCase` | `Event 'ConfirmOrder'` | `Event 'confirmOrder'`, `Event 'confirm_order'` |
| **System / Control Events** | Standard GeneXus casing | `Event Start`, `Event &btnSave.Click` | — |

## 2. Formatting Rules

### Block Closing Comments

Always append a comment on `EndEvent` and `EndSub` naming the event or subroutine so long blocks remain scannable:

```genexus
Event Start
    // ...
EndEvent // Start

Event 'MyEvent1'
    // ...
EndEvent // MyEvent1

Event &button.Click
    // ...
EndEvent // &button.Click

Sub 'mySub'
    // ...
EndSub // mySub
```

### Multi-line Parameters and Calls

When a Procedure, Web Panel, or Data Provider has **many parameters** (e.g., 5+ parameters or a long signature), break lines in both `Parm(...)` rules and `.Call()` / `.Udp()` / `Submit` invocations. This makes it easy to match each argument at the call site against its corresponding `Parm()` position:

```genexus
// Rules of MyProcedure
Parm(
    in:&inputParam1,
    in:&inputParam2,
    // ...
    in:&inputParam10,
    out:&outputResult
);

// Call site
&outputResult = MyProcedure.Udp(&inputParam1,
                                &inputParam2,
                                // ...
                                &inputParam10)
```

- Always declare explicit direction qualifiers (`in:`, `out:`, `inout:`) in `Parm()`.

## 3. Clean Code, KISS, DRY & SRP in GeneXus

Because **all variables in a GeneXus object share object-wide scope** (there are no `Sub`-local variables), monolithic objects break unpredictably when modified:

- **SRP — Thin UI Events, Focused Procedures**: Keep `Event Start`, `Event Refresh`, `Event Load`, and control events focused on UI state and delegation. Extract business logic and multi-step `For Each` workflows into single-purpose `Procedures`.
- **Procedure vs. `Sub`**: Use `Subs` only for small, UI-local helpers within a single panel. Never use `Subs` for business calculations or shared mutation logic—use a `Procedure` with `Parm()` to enforce an explicit contract and isolate variables.
- **KISS — Shallow Nesting**: Use guard clauses with early `Return` (or `Exit` in loops) instead of deeply nested `If / Else` blocks. Keep `For Each` blocks minimal with explicit `Order` and `Where`.
- **Short-Circuit Existence Checks**: Whenever a `For Each` only checks whether at least one matching row exists, always include `Exit` (or `Return` in a dedicated check Procedure) after setting the flag so it stops on the first match instead of scanning every matching row.
- **DRY — Reuse via Objects & Domains**: Extract duplicated `For Each` queries or calculations into a `Procedure` or `Data Provider`. Replace magic strings/numbers with **Enumerated Domains**. Put entity validation in `Transaction` Rules so both UI and `Business Component` callers share it.
- **Explicit Side Effects**: Do not scatter `Commit` inside low-level helper Procedures; manage transaction boundaries at the orchestrating Procedure/Event level.
- **Boy Scout Rule (Scoped Cleanup)**: Always leave the object you are editing cleaner than you found it—remove dead/commented code, clear unused variables, add missing `EndEvent`/`EndSub` comments, or add `Exit` to existence-check `For Each` loops—while keeping cleanup scoped to objects you already need to modify so you avoid extra locks and noisy diffs.

## 4. Versioning & GeneXus Server Hygiene

Before every commit:

- **Release unused locks**: Check active object locks frequently and run **Release Lock** on anything you are not actively changing.
- **Remove debug noise**: Remove (or clean up) temporary debug logs (`msg()`, `Log.Debug()`, etc.), hardcoded test values, and commented-out dead code.
- **Inspect every diff**: Review the diff of every modified object before committing and **Revert** objects modified unnecessarily (e.g., accidental form/property touches).

## References

- Detailed architectural and refactoring guidance: [Clean Code & Architecture in GeneXus](./references/clean-code-and-architecture.md)
- Complete Good vs. Bad syntax and refactoring examples: [Formatting & Naming Examples](./references/formatting-and-naming-examples.md)
- Team Development pre-commit checklist: [GXserver Commit Checklist](./references/gxserver-commit-checklist.md)
