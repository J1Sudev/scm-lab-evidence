# Session 2 Reflection

## Q1. How do Issues and pull requests together support change control?
Issue records business reason, context and acceptance criteria before any code is written. A pull request links the proposed branch changes directly to that Issue using keywords like 'Closes #1' so reviewers can inspect the diff against original requirements. Together they create end-to-end audit trail connecting why change was requested to how it was verified and merged.

## Q2. Why did conflict in Part 4 happen and how could a team reduce such conflicts?
The conflict happened because branch-a and branch-b both started from same base commit on main and modified exact same line in conflict-demo.md differently. Since Git cannot guess which version is right, it paused the merge for manual resolution. A team can reduce conflicts by pulling from main frequently, keeping branches short-lived, focused on small tasks and communicating when editing shared files.

## Q3. What would be lost if people merged straight into main without a pull request?
Merging directly into main without PR removes the review checkpoint where bugs, broken syntax or accidental secrets are caught before reaching shared codebase. It also breaks traceability because commits would no longer be grouped or automatically linked to their origin Issues. Over time, main would become unstable and maintainers could struggle to understand why past changes were made.
