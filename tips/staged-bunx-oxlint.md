## Validate staged Bun and Oxlint hooks
**Date:** 2026-11-16
**Context:** Harbor, Git hooks, Lefthook
**Tags:** git, bunx, oxlint, lint-staged

### Problem / Observation

A Lefthook formatter using stage_fixed can modify the index before a later lint job fails. Checking the exit code alone misses that change.

### Resolution / Insight

Use a single lint-staged invocation for formatting and linting. With normal stash behavior it restores staged and unstaged bytes on failure. Verify both with a partially staged file that contains an unrelated unstaged hunk, and repeat with the lint error staged and unstaged.

### Commands / Code

    bunx --no-install lint-staged
    bunx --no-install oxlint --format=agent --deny-warnings file.ts
    git hook run pre-commit
    git show :file.ts
    git diff -- file.ts
