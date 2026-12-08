---
name: genexus-development
description: "Use this skill whenever writing, reviewing, debugging, or refactoring GeneXus code or objects (Procedures, Web Panels, Panels, Transactions, Data Providers, Business Components, SDTs, Domains), including For Each queries, Parm() signatures, Event Start or Sub blocks, variable naming, or preparing pending changes and locks for GeneXus Server (GXserver). Do not use for non-GeneXus languages or generated C#/Java runtime code unless editing the underlying GeneXus source."
license: MIT
---

# GeneXus Development Standards

Write, review, and refactor GeneXus objects for variable isolation, predictable side effects, fast database access, and clean GeneXus Server diffs.

## Reference Loading (Read On Demand)

Read only the reference file needed for the current task:

- **Choosing object types, Web Panel postback state, `Sub` vs. `Procedure` scope, `For Each` patterns, or `Commit` boundaries**: Read [clean-code-and-architecture.md](references/clean-code-and-architecture.md).
- **Full Good vs. Bad syntax examples or Event-to-Procedure refactoring**: Read [formatting-and-naming-examples.md](references/formatting-and-naming-examples.md).
- **GeneXus Server pre-commit checks, lock hygiene, or pending-changes review**: Read [gxserver-commit-checklist.md](references/gxserver-commit-checklist.md).

## Naming & Formatting

| Element | Convention | Good | Avoid |
| :--- | :--- | :--- | :--- |
| **Variables** | `camelCase` | `&orderTotal`, `&isValid` | `&OrderTotal`, `&order_total` |
| **Attribute-based variables** | Preserve base Attribute casing if not `camelCase` | `&PROid` (from `PROid`), `&CLIcod` | `&proId`, `&pro_id` |
| **Subroutines (`Sub`)** | `camelCase` | `Sub 'loadFilters'` | `Sub 'LoadFilters'`, `Sub 'load_filters'` |
| **Named Events** | `PascalCase` | `Event 'ConfirmOrder'` | `Event 'confirmOrder'`, `Event 'confirm_order'` |
| **System / Control Events** | Standard GeneXus casing | `Event Start`, `Event &btnSave.Click` | — |

- **Closing comments**: Append `// <Name>` to every `EndEvent` and `EndSub` (e.g., `EndEvent // Start`, `EndEvent // &button.Click`, `EndSub // loadFilters`).
- **Explicit `Parm()` directions**: Qualify every parameter with `in:`, `out:`, or `inout:`.
- **Multi-line signatures (5+ parameters or long lines)**: Put one parameter per line in both `Parm(...)` rules and `.Call()` / `.Udp()` / `Submit` call sites so positions align.

## GeneXus Verification Checklist

Apply and report against every item when generating, refactoring, or reviewing GeneXus objects:

- [ ] **Object responsibility**: Keep `Web Panel` / `Panel` events thin (UI state and delegation); put business rules and DB mutations in `Procedures`, shared entity validation in `Transaction` Rules, structured SDT reads in `Data Providers`, and programmatic entity saves in `Business Components`.
- [ ] **Variable isolation**: Keep `Subs` UI-local only; move business logic or DB writes into a `Procedure` with `Parm()` because all variables in an object share execution-wide scope. Avoid generic scratch names (`&aux`, `&var`, `&flag`, `&ret`).
- [ ] **Control flow & `For Each`**: Use guard clauses with early `Return`; specify explicit `Where` and `Order` (where sequence/control-break matters); handle `When None` when missing rows affect logic; always short-circuit existence-check `For Each` loops with `Exit` (or `Return` in a boolean-check `Procedure`).
- [ ] **Domains & transaction boundaries**: Replace magic strings/numbers with **Enumerated Domains**; keep `Commit` / `Rollback` in the orchestrating `Procedure` or `Event`, not low-level helper `Procedures`.
- [ ] **Scoped review & GXserver hygiene**: Avoid touching unrelated objects; inside objects already being edited, **warn the user** about temporary debug `Msg()`/`Log.Debug()` traces, hardcoded test IDs, potential dead code, commented-out blocks, or unused variables that may be safe to discard instead of deleting them automatically (developers may keep them intentionally to track risky changes and simplify rollback); list which objects changed, warn the user to inspect diffs before committing, and remind them to release unneeded locks per [gxserver-commit-checklist.md](references/gxserver-commit-checklist.md).
