---
name: release-version
description: Automates semantic version bumping, updating pyproject.toml, skin_studio.py, CHANGELOG.md, and creating annotated git tags.
---

### Instructions

When this skill is invoked (or when preparing a release for features or bug fixes), follow these steps:

1. **Inspect Git History & Staged Changes**:
   - Run `git describe --tags --abbrev=0` to identify the current latest tag.
   - Run `git log <latest-tag>..HEAD --oneline` (or `git log -n 15 --oneline` if no tags exist) to examine all commits since the last release.

2. **Determine the Next Semantic Version (`MAJOR.MINOR.PATCH`)**:
   - **`MAJOR`** bump (`X.0.0`): If there are breaking changes, incompatible schema changes, or major architectural overhauls (`BREAKING CHANGE` or `feat!:` / `fix!:`).
   - **`MINOR`** bump (`X.Y.0`): If there are new backwards-compatible features (`feat:` commits).
   - **`PATCH`** bump (`X.Y.Z`): If there are backwards-compatible bug fixes or security patches (`fix:`, `perf:`, `security:` commits).
   *(If multiple types are present, the highest priority takes precedence: MAJOR > MINOR > PATCH).*

3. **Bump Version Across Codebase**:
   - Run `bump-my-version` for the target bump level (`patch`, `minor`, or `major`):

     ```bash
     uv run bump-my-version bump <patch|minor|major>
     ```

     *(This automatically bumps `version` and `current_version` in `pyproject.toml`, `__version__` in `skin_studio.py`, and runs `uv lock` via the post-commit hook to update `uv.lock`).*

4. **Update `CHANGELOG.md`**:
   - Add a new section under `## [Unreleased]` formatted according to Keep a Changelog:

     ```markdown
     ## [X.Y.Z] - YYYY-MM-DD

     ### Added
     - <New features with context>

     ### Fixed
     - <Bugs resolved with context>

     ### Changed
     - <Refactors, updates, UI improvements>

     ### Performance
     - <Performance optimizations>

     ### Security
     - <Security fixes or dependency upgrades>
     ```

5. **Run Verification Suite**:
   - Run `uv run pytest` to guarantee all tests pass.
   - Run `uv run ruff check` to ensure code style compliance.
   - Run `uv run djlint templates/ --check` if any templates were modified.

6. **Commit & Tag the Release**:
   - Stage the version bump and release files:

     ```bash
     git add pyproject.toml skin_studio.py CHANGELOG.md uv.lock
     ```

   - Commit using conventional commit format:

     ```bash
     git commit -m "chore(release): bump version to X.Y.Z"
     ```

   - Create an annotated Git tag:

     ```bash
     git tag -a vX.Y.Z -m "Release vX.Y.Z: <Summary of changes>"
     ```

   - Provide the user with the command to push tags:

     ```bash
     git push origin main --tags
     ```
