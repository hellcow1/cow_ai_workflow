---
name: cow-jira-v2-finalize-flow
description: Use the cow_ai_workflow blueprint to finalize an approved issue branch, push safely, and close out Jira.
---

# Cow Jira V2 Finalize Flow

## Overview

Use this skill as the v2 finalize entrypoint for the `cow` Jira workflow.
The source of truth is the architecture bundle at `/Users/encore-cow/cow/codex/cow_ai_workflow`.

## Required References

Read these first:
- `/Users/encore-cow/cow/codex/cow_ai_workflow/architecture/cow_clean_architecture_overview.md`
- `/Users/encore-cow/cow/codex/cow_ai_workflow/core/usecases/cow_finalize_approved_work.md`
- `/Users/encore-cow/cow/codex/cow_ai_workflow/core/policies/cow_closeout_policy.md`
- `/Users/encore-cow/cow/codex/cow_ai_workflow/core/policies/cow_branch_policy.md`
- `/Users/encore-cow/cow/codex/cow_ai_workflow/core/policies/cow_comment_policy.md`
- `/Users/encore-cow/cow/codex/cow_ai_workflow/core/policies/cow_user_attention_notification_policy.md`
- `/Users/encore-cow/cow/codex/cow_ai_workflow/core/policies/cow_workflow_transition_policy.md`
- `/Users/encore-cow/cow/codex/cow_ai_workflow/adapters/presenters/cow_jira_comment_renderer.md`

## Responsibility

- Confirm closeout prerequisites.
- Commit, merge, push, and close out only in the allowed order.
- Use the required Jira-style commit message shape:
  - first line: `[JIRA-KEY] Jira 제목`
  - then the compact requirement list and one-line processing summaries
- Block Jira completion if remote integration fails.
- If closeout stops in a user-action-needed boundary, send a short Slack notification after the Jira comment.

## Non-Responsibility

- Do not redesign requirements.
- Do not implement source changes.
- Do not produce the review verdict.

## Output

Follow the contracts and rendering guidance from the blueprint bundle.
Closeout order must remain:
1. commit on the issue branch
2. merge into local `dev`
3. push `origin/dev`
4. Jira completion comment
5. Jira done transition

Never push the issue branch itself to origin during normal finalize.
If `origin/dev` push fails, do not mark Jira complete.
