---
name: lim-move-check
description: Verify that a moved local project or workspace is intact and check whether known launchers, integrations, and other consumers still resolve it. Use after a folder move or rename.
---

# Verify a moved workspace

1. Identify the intended project, its previous path, and its current path from the request and available records. Verify the actual project root and distinguish the main checkout from worktrees, installed copies, and compatibility links. Ask one focused question if multiple plausible targets remain.
2. Compare the current project with the best available pre-move evidence. Use the recorded commit and relevant refs or worktree records for Git, and use manifests, hashes, recovery records, or other evidence for important local files, including ignored assets and build outputs. Account for documented edits since the move. If there is no baseline, report what you can verify about the current state and leave pre-move equivalence unverified.
3. Check known consumers and scoped references to the former path. Follow the evidence to relevant launchers, application settings, or build scripts. Determine which references are active and broken, still resolve through a compatibility path, or occur only in historical or generated material. Keep observations about unrelated settings separate.
4. Use proportionate read-only checks. Avoid refreshing Git indexes as a side effect. Use a local smoke check only when it is safe, in scope, and has no persistent side effects. Keep credentials and private values out of the report.
5. Change paths only when the user explicitly authorizes fixes. Save a recoverable before-image, update only confirmed stale settings within scope, and verify that the new targets resolve. Keep moves, deployments, and unrelated changes outside this workflow.

Report the current path and a concise verdict. Say what matched and which evidence supports it, list confirmed active breaks or repairs, and call out material checks that remain unverified. A valid path and a successful application launch are separate checks.
