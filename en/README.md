# Adaptive Token-Efficient AI Rules for Software Projects

This repository helps AI coding assistants use less unnecessary context while preserving correctness, security and project-specific behavior.

Unlike a fixed generic prompt, the rule first infers the project from repository files, asks only a few missing high-impact questions, and activates only the relevant profile.

## Workflow

1. Read repository instructions and build manifests.
2. Infer project type and stack.
3. Ask at most 5 short questions only when required.
4. Activate only the matching project profile.
5. Search files and symbols narrowly.
6. Make the smallest safe change.
7. Run risk-appropriate validation.
8. Return a concise reviewable result.

## Profiles

- Web frontend
- Backend/API
- Mobile
- IoT/embedded
- Data/AI
- DevOps/platform

For monorepos, activate only profiles relevant to the current task.

## Why Questions Are Limited

The assistant does not run a long questionnaire. It avoids questions when answers are available in the repository, never repeats known information, and asks only what changes the implementation decision.

The central principle is:

**Not the fewest tokens, but the minimum sufficient tokens for a correct result.**

## Files

- [`adaptive-token-efficient-rule.md`](adaptive-token-efficient-rule.md)
- [`project-context.template.md`](project-context.template.md)
- [`profiles/`](profiles/)

Keep the core rule always active and load profiles only for matching paths or tasks.
