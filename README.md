# Agent Skills

A collection of reusable AI agent skills following the `SKILL.md` standard.

## Installation

Install using the `skills` CLI:

```bash
# Install all skills in this repository
npx skills add stevillis/agent-skills

# Or install a specific skill
npx skills add stevillis/agent-skills --skill genexus-development
```

Or clone this repository and copy a skill folder (for example, `skills/genexus-development/`) into your agent's skills directory (such as `.agents/skills/genexus-development/`).

## Available Skills

### [`genexus-development`](./skills/genexus-development/SKILL.md)

Guides generating, reviewing, and refactoring **GeneXus** code (`Procedures`, `Web Panels`, `Transactions`, `Data Providers`, and `Business Components`) for predictability, maintainability, safe debugging, and GeneXus Server hygiene:

- **Naming & Formatting**: `camelCase` for variables and `Subs` (preserving exact base-attribute casing like `&PROid`), `PascalCase` for named events, trailing comments on `EndEvent` / `EndSub`, and multi-line signatures for `5+` parameters.
- **GeneXus Clean Code & Architecture**: Object-global scope isolation (`Procedure` vs. `Sub`), SRP across GeneXus object types, shallow control flow (`Return` / short-circuit `Exit`), DRY via `Procedures`, `Data Providers`, and `Enumerated Domains`, explicit `Parm()` direction qualifiers, centralized `Commit` boundaries, and scoped **Boy Scout Rule** cleanup.
- **GeneXus Server Hygiene**: Releasing unused locks, cleaning debug/dead code, and inspecting object-by-object diffs before committing.

## Repository Structure

```text
agent-skills/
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

## License

[MIT](./LICENSE)
