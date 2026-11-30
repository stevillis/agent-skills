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
- **GeneXus Server Hygiene**: Summarizing modified objects, reminding developers to release unused locks in the IDE, cleaning temporary debug traces, flagging potential removable dead code for user review, and warning to inspect object-by-object diffs before committing.

### [`release-version`](./skills/release-version/SKILL.md)

Automates semantic version bumping (`MAJOR.MINOR.PATCH`), `CHANGELOG.md` updates, verification checks, and annotated Git tagging:

- **Semantic Versioning**: Inspects commit history since the latest tag to determine the bump level and updates version files with `uv run bump-my-version bump`.
- **Changelog & Verification**: Adds a Keep a Changelog entry to `CHANGELOG.md` and runs `pytest`, `ruff`, and `djlint` checks before committing.
- **Release Commit & Tagging**: Stages release artifacts (`pyproject.toml`, `skin_studio.py`, `CHANGELOG.md`, `uv.lock`), creates a conventional commit and annotated `vX.Y.Z` tag, and outputs the push command.

### [`single-line-commit`](./skills/single-line-commit/SKILL.md)

Generates a concise, single-line conventional commit message (`type(scope): description`) based exclusively on staged changes (`git diff --cached`):

- **Staged-Only Analysis**: Reviews only `git diff --cached` so unstaged work is excluded.
- **Conventional Format**: Enforces `type(scope): description` in the imperative mood (for example, `feat`, `fix`, `docs`, `refactor`, `chore`).
- **Copy-Ready Output**: Returns only the commit message inside a `bash` code block without extra commentary.

## Repository Structure

```text
agent-skills/
├── .gitignore
├── LICENSE
├── README.md
└── skills/
    ├── genexus-development/
    │   ├── SKILL.md                                     # Core rules, workflow, and quick reference
    │   └── references/
    │       ├── clean-code-and-architecture.md           # GeneXus Clean Code, KISS, DRY, SRP, and scope isolation
    │       ├── formatting-and-naming-examples.md        # Good vs. bad examples and Event/Procedure refactoring
    │       └── gxserver-commit-checklist.md             # GeneXus Server pre-commit and lock-hygiene checklist
    ├── release-version/
    │   └── SKILL.md                                     # Semantic version bumping, changelog, and tagging workflow
    └── single-line-commit/
        └── SKILL.md                                     # Single-line conventional commit message generator
```

## License

[MIT](./LICENSE)
