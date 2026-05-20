# Gemini CLI Performance Prompts

## Repository Understanding

```text
Explain this repository to me in Arabic.
Do not edit files.
Include project purpose, stack, main folders, important files, available scripts, and risks.
```

## Documentation Boost

```text
Review the current documentation and suggest improvements.
Do not invent features.
Return missing sections, unclear setup steps, and practical README improvements.
```

## Safe Implementation

```text
Implement this task safely:
[TASK]

Rules:
- Inspect relevant files first.
- Do not modify unrelated files.
- Do not invent commands.
- Preserve existing behavior.
- Run available checks.
```

## Learning Mode

```text
Teach me how this part of the project works:
[FILE_OR_FEATURE]

Explain like I am a beginner.
Include the flow, important functions, and what I should not change.
```

## Review Diff

```text
Review the current git diff.
Do not edit files.
Find bugs, unrelated changes, security risks, missing tests, and behavior changes.
```

## Debug Build Error

```text
Debug this build error:
[ERROR]

Explain the root cause first.
Inspect relevant files.
Apply the smallest fix only if needed.
Do not disable checks without explaining why.
```

## Create Task Breakdown

```text
Break this feature into small safe tasks:
[FEATURE]

For each task include scope, files likely changed, acceptance criteria, and verification.
```

## Explain Code File

```text
Explain this file:
[FILE_PATH]

Return:
1. What it does.
2. Main functions/components.
3. External dependencies.
4. Risks when editing it.
5. How to test changes.
```

