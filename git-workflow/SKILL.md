---
name: git-workflow
description: Use this skill when modifying a Git repository, especially before and after substantial code changes.
---

# Git Workflow

Before making substantial changes:

1. Run `git status`.
2. Inspect the relevant files.
3. Do not overwrite or discard existing user changes.

After making changes:

1. Run appropriate tests.
2. Run `git diff`.
3. Review the diff for unintended changes.
4. Report the files changed and the tests performed.

Never run destructive commands such as:

- git reset --hard
- git clean -fd
- git checkout -- .
- git restore .

unless the user explicitly requests them.
