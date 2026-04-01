---
name: cow-jira-v2-review-flow
description: Use the cow_ai_workflow blueprint to review a Jira-linked change and produce the next workflow direction.
---

# Cow Jira V2 Review Flow

## Overview

Use this skill as the v2 review entrypoint for the `cow` Jira workflow.
The source of truth is the architecture bundle at `/Users/encore-cow/cow/codex/cow_ai_workflow`.

## Required References

Read these first:
- `/Users/encore-cow/cow/codex/cow_ai_workflow/architecture/cow_clean_architecture_overview.md`
- `/Users/encore-cow/cow/codex/cow_ai_workflow/core/usecases/cow_review_implementation.md`
- `/Users/encore-cow/cow/codex/cow_ai_workflow/core/policies/cow_review_policy.md`
- `/Users/encore-cow/cow/codex/cow_ai_workflow/core/policies/cow_comment_policy.md`
- `/Users/encore-cow/cow/codex/cow_ai_workflow/core/policies/cow_user_attention_notification_policy.md`
- `/Users/encore-cow/cow/codex/cow_ai_workflow/core/policies/cow_workflow_transition_policy.md`
- `/Users/encore-cow/cow/codex/cow_ai_workflow/adapters/presenters/cow_jira_comment_renderer.md`

## Responsibility

- Review requirement fit and architecture fit.
- Produce one workflow verdict.
- Provide the next direction using the v2 workflow rules.
- Treat the approved design as the architecture contract for the implementation.
- If the architecture direction itself is wrong, send the issue back as design revision instead of silently redefining the design in review.
- If the design is right but the code realization is wrong, send it back as implementation revision.
- Reject unnecessary new paths, duplicated logic, or weak symptom patches when current architecture already provides a better extension point.
- If the result reaches a user-check boundary, send a short Slack notification after the Jira comment.

## Non-Responsibility

- Do not edit source code.
- Do not replace the design authority with a new architecture direction inside review.
- Do not finalize the issue.

## Output

Follow the contracts and rendering guidance from the blueprint bundle.
