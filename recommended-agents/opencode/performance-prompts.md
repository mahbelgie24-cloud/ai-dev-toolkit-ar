# OpenCode Performance Prompts

## 1. Analyze Project Without Editing

```text
Analyze this repository before making any changes.

Return:
1. Project type and main technologies.
2. Main folders and their purpose.
3. Important files related to the requested task.
4. Existing scripts for lint, typecheck, build, and test.
5. Risks of changing this area.
6. Recommended next steps.

Do not edit any files yet.
```

## 2. Create Safe Implementation Plan

```text
Create a safe implementation plan for this task:
[TASK]

Do not edit files yet.
Include:
1. Files likely to change.
2. Files that must not change.
3. Step-by-step plan.
4. Verification commands.
5. Acceptance criteria.
```

## 3. Implement Smallest Safe Change

```text
Implement the smallest safe change for:
[TASK]

Rules:
- Modify only relevant files.
- Do not refactor unrelated code.
- Do not change auth, database schema, routing, or API contracts unless required.
- Run available checks after editing.
- Provide a final report.
```

## 4. Review Current Git Diff

```text
Review the current git diff as a senior engineer.

Focus on:
1. Bugs.
2. Unrelated changes.
3. Security risks.
4. Missing tests.
5. Behavior changes.

Do not edit files.
```

## 5. UI-only Improvement

```text
Improve UI only for:
[PAGE_OR_FILES]

Allowed:
- Layout, spacing, typography, colors, accessibility, responsive behavior.

Disallowed:
- Business logic, API calls, database schema, authentication, routing, state management.

Confirm in the final report that the change is UI-only.
```

## 6. Debug Error Safely

```text
Debug this error safely:
[ERROR]

First explain the likely root cause.
Then inspect relevant files only.
Apply the smallest fix.
Run the failing command again if available.
Do not hide the error or disable checks without explaining why.
```

## 7. Final Report

```text
Write a final report:
1. Summary.
2. Files changed.
3. Why each change was needed.
4. Verification commands and results.
5. Risks or follow-up.
```

