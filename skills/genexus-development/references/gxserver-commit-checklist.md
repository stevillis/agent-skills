# GeneXus Server (GXserver) Versioning & Pre-Commit Checklist

Use this checklist to guide the developer before every commit to GeneXus Server—summarize which objects changed, warn them to inspect diffs, and remind them to release any unneeded locks in the GeneXus IDE to prevent broken builds, blocked teammates, and noisy object histories.

## 1. Lock Hygiene (Developer Reminder)

- [ ] List the objects touched during the task and remind the developer to review their active locks in the Knowledge Base.
- [ ] Remind the developer to use **Release Lock** in the GeneXus IDE on any object that was only inspected or is no longer actively being modified.
- [ ] Warn against holding locks on shared objects (Master Pages, common Domains, core Procedures) unnecessarily.

## 2. Debug Cleanup & Dead Code Review

- [ ] Remove temporary debug `Msg(...)`, `Log.Debug(...)`, `Log.Info(...)`, or console trace calls added during investigation, along with any hardcoded test IDs or credentials.
- [ ] **Flag, do not auto-delete** possible removable dead code, commented-out old implementations, and unused variables—notify the user so they can decide whether to remove them or keep them to identify and revert risky changes.

## 3. Object-by-Object Diff Review

- [ ] Summarize which objects were modified and warn the developer to inspect the diff for **every** object in the Pending Changes / Commit window before committing—never commit blindly.
- [ ] Warn about unintended GeneXus side-effect edits (opening a Web Panel or Transaction and saving/closing can dirty layout properties, timestamps, or XML metadata without real logic changes).
- [ ] Flag any object that appears modified unnecessarily or contains only incidental noise so the developer can decide whether to discard those changes in the GeneXus IDE.
- [ ] Verify all modified `Parm()` signatures still match their callers across the KB (check cross-references / build).

## 4. Commit Message

- [ ] Write a clear commit message describing **what** changed and **why** (referencing the ticket/issue if applicable).
