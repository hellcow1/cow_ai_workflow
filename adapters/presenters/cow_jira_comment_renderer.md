# Presenter
Cow Jira Comment Renderer

## Purpose

Render workflow output into Jira comment format.

## Required Header

```text
cow-ai-Codex
@성세현
작성 스킬: <skill-name>
대상 프로젝트: <project-key>
```

## Required Progress Fields

```text
단계: <stage>
상태: <status>
다음: <next-action>
```

## Rendering Rules

- Use Korean by default.
- Keep the comment compact and scannable.
- Preserve the project lock value within the same workflow.
- Render domain output only; do not decide workflow logic here.
