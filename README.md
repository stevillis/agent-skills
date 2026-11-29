# GeneXus Development Skill

An AI agent skill for generating, reviewing, and refactoring **GeneXus** code (`Procedures`, `Web Panels`, `Transactions`, `Data Providers`, and `Business Components`) with a focus on predictability, maintainability, safe debugging, and GeneXus Server hygiene.

## Installation

Install using the `skills` CLI:

```bash
npx skills add stevillis/genexus-development
```

Or clone this repository and copy `skills/genexus-development/` into your agent's skills directory (for example, `.agents/skills/genexus-development/`).

## Repository Structure

```text
genexus-development/
├── README.md
├── LICENSE
└── skills/
    └── genexus-development/
        ├── SKILL.md                                     # Core rules, workflow, and quick reference
        └── references/
            ├── clean-code-and-architecture.md           # GeneXus Clean Code, KISS, DRY, SRP, and scope isolation
            ├── formatting-and-naming-examples.md        # Good vs. bad examples and Event/Procedure refactoring
            └── gxserver-commit-checklist.md             # GeneXus Server pre-commit and lock-hygiene checklist
```

## What This Skill Enforces

- **Naming Conventions**: `camelCase` for variables and `Subs` (preserving exact base-attribute casing when a variable is based on a non-`camelCase` attribute like `&PROid`), and `PascalCase` for named events (`Event 'ConfirmOrder'`).
- **Readable Formatting**: Trailing comments on `EndEvent` / `EndSub` blocks (`EndEvent // Start`, `EndSub // mySub`) and multi-line parameter declarations/calls for signatures with `5+` parameters.
- **GeneXus-Specific Clean Code & Architecture**:
  - Avoiding the object-global variable scope trap (`Procedure` vs. `Sub`) and Web Panel postback state pitfalls.
  - SRP across `Web Panels`, `Procedures`, `Transactions`, `Data Providers`, and `Business Components`.
  - Shallow control flow with guard clauses (`Return`) and short-circuiting `For Each` existence checks (`Exit` / `Return`).
  - DRY via `Procedures`, `Data Providers`, and `Enumerated Domains`, plus explicit `Parm()` direction (`in:`, `out:`, `inout:`) and centralized `Commit` boundaries.
  - Scoped **Boy Scout Rule** cleanup inside objects already being modified.
- **GeneXus Server Hygiene**: Frequent `Release Lock` on untouched objects, debug/dead-code cleanup, and mandatory object-by-object diff review before committing.

## License

[MIT](./LICENSE)
