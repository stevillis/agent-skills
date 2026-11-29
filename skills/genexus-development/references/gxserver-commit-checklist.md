# GeneXus Server (GXserver) Versioning & Pre-Commit Checklist

Use this checklist before every commit to GeneXus Server to prevent broken builds, blocked teammates, and noisy object histories.

## 1. Lock Hygiene

- [ ] Review your active object locks in the Knowledge Base regularly.
- [ ] Run **Release Lock** on any object you only inspected or are no longer actively modifying.
- [ ] Never hold locks on shared objects (Master Pages, common Domains, core Procedures) unnecessarily.

## 2. Debug & Dead Code Cleanup

- [ ] Remove temporary debug `Msg(...)`, `Log.Debug(...)`, `Log.Info(...)`, or console trace calls added during investigation.
- [ ] Remove unused variables from the object's Variables tab (when safe and unreferenced).
- [ ] Remove commented-out old implementations and hardcoded test IDs/credentials.

## 3. Object-by-Object Diff Review

- [ ] Open the diff for **every** object listed in the Pending Changes / Commit window—never commit blindly.
- [ ] Watch for unintended GeneXus side-effect edits (opening a Web Panel or Transaction and saving/closing can dirty layout properties, timestamps, or XML metadata without real logic changes).
- [ ] **Revert** any object that was modified unnecessarily or has only incidental noise.
- [ ] Verify all modified `Parm()` signatures still match their callers across the KB (check cross-references / build).

## 4. Commit Message

- [ ] Write a clear commit message describing **what** changed and **why** (referencing the ticket/issue if applicable).
