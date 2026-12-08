# GeneXus Server (GXserver) Versioning & Pre-Commit Checklist

Use this checklist to guide the developer before every commit to GeneXus Server—summarize which objects changed, warn them to inspect diffs, and remind them to release any unneeded locks in the GeneXus IDE to prevent broken builds, blocked teammates, and noisy object histories.

## 1. Lock Hygiene (Developer Reminder)

- [ ] List the objects touched during the task and remind the developer to review their active locks in the Knowledge Base.
- [ ] Remind the developer to use **Release Lock** in the GeneXus IDE on any object that was only inspected or is no longer actively being modified.
- [ ] Warn against holding locks on shared objects (Master Pages, common Domains, core Procedures) unnecessarily.

## 2. Debug Traces & Dead Code Review

- [ ] **Warn, do not auto-delete**: Flag any temporary debug `Msg(...)`, `Log.Debug(...)`, `Log.Info(...)`, or console trace calls, as well as hardcoded test IDs or placeholder values, so the user can decide whether they are safe to discard before committing.
- [ ] **Warn about possible dead code**: Flag commented-out old implementations, unreachable blocks, and unused variables that may no longer be needed—notify the user so they can decide whether to discard them or keep them to identify and revert risky changes.

## 3. Object-by-Object Diff Review

- [ ] Summarize which objects were modified and warn the developer to inspect the diff for **every** object in the Pending Changes / Commit window before committing—never commit blindly.
- [ ] Remind the developer to manually verify in the Pending Changes window that no environment-specific configuration or temporary test data is included before committing.
- [ ] Warn about unintended GeneXus side-effect edits (opening a Web Panel or Transaction and saving/closing can dirty layout properties, timestamps, or XML metadata without real logic changes).
- [ ] Flag any object that appears modified unnecessarily or contains only incidental noise so the developer can decide whether to discard those changes in the GeneXus IDE.
- [ ] Verify all modified `Parm()` signatures still match their callers across the KB (check cross-references / build).

## 4. Commit Message

- [ ] Write a clear commit message describing **what** changed and **why** (referencing the ticket/issue if applicable).
