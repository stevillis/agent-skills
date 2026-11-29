---
name: single-line-commit
description: Generates a concise, single-line conventional commit message based on the current changes.
---

### Instructions

When this skill is invoked, follow these steps:

1. Run `git diff --cached` to review ONLY the staged changes in the user's workspace. Generate the commit message based exclusively on these staged changes.
2. Generate a **single-line** conventional commit message summarizing the change.
3. The format MUST be exactly: `type(scope): description`.
    - `type`: e.g., feat, fix, docs, style, refactor, perf, test, chore
    - `scope`: optional but recommended (e.g., what part of the code changed)
    - `description`: clear, concise, imperative mood (e.g., "add", not "added")
4. Output **ONLY** the generated commit message inside a markdown bash code block so the user can easily copy it. Do not add any extra commentary, XML, or explanations.

### Example Output

```bash
feat(chatbot): expand input area to three lines and add scrolling
```
