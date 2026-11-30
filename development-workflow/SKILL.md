---
name: development-workflow
description: Use this skill when implementing features, fixing bugs, refactoring code, or making substantial changes to a software project.
---

# Development Workflow

When implementing a task, follow this workflow.

## 1. Understand

Before changing anything:

- Read the relevant project structure.
- Read the relevant source files.
- Identify existing patterns and conventions.
- Understand the expected behavior.
- Check existing tests.

Do not immediately start editing code.

## 2. Plan

For non-trivial tasks:

- Explain the intended approach briefly.
- Identify the files that need to change.
- Identify potential risks.

Keep the plan proportional to the task.

## 3. Implement

- Make the smallest reasonable changes.
- Follow existing project conventions.
- Do not modify unrelated files.
- Reuse existing abstractions when appropriate.
- Avoid unnecessary refactoring.

## 4. Test

After implementation:

- Run the most relevant tests.
- Run formatting and linting when available.
- If tests fail, investigate the cause.
- Fix the underlying problem instead of weakening tests.

## 5. Review

Before finishing:

- Inspect `git diff`.
- Check for accidental changes.
- Check for debugging code.
- Check error handling.
- Check whether the implementation actually satisfies the request.

## 6. Report

Summarize:

- What was changed.
- Which files were changed.
- What tests were run.
- Whether the tests passed.
- Any remaining concerns.
