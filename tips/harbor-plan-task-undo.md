## Preserve task Undo across view changes and failed writes
**Date:** 2026-11-12
**Context:** Harbor dashboard, React, browser-local workspace
**Tags:** harbor, tasks, undo, notifications, persistence, playwright

### Problem / Observation

Restoring a captured whole workspace would discard edits made after task deletion. A notification action also outlives the plan view when a family navigates elsewhere.

### Resolution / Insight

Capture the deleted task and index inside the workspace updater. Restore by inserting that task into the updater's current task list. Keep a consumed flag in the notification callback and set it only after update returns true. Failed storage writes leave Undo retryable. Dashboard-owned notifications retain the callback after PlanView unmounts.

The generic restore error must describe an item rather than a place because the same notification action supports shortlist entries and tasks.

### Commands / Code

```sh
cd /Users/dansullivan/workspace/eldercare-concierge-poc
PLAYWRIGHT_CHROMIUM_EXECUTABLE_PATH="/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
PLAYWRIGHT_BASE_URL=http://127.0.0.1:4329 \
npx playwright test tests/e2e/plan-task-undo.spec.ts tests/e2e/dashboard-notifications.spec.ts \
  --reporter=list --output=/tmp/harbor-task-undo-final-e2e
npx tsc --noEmit --incremental false
```

The task tests cover full fields and ordering, intervening edits, navigation, reload, repeated Undo, independent deletions, and rejected delete/restore writes.
