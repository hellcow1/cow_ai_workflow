---
name: cow-jira-v2-chain-runner
description: Orchestrate the v2 cow Jira requirement-design-dev-review-test-finalize loop using the cow_ai_workflow blueprint, keeping the current issue moving until a real wait boundary or completion.
---

# Cow Jira V2 Chain Runner

## Overview

Use this skill as the orchestration layer for the v2 `cow` Jira workflow.
It should keep or select the active issue, route the next handoff through the v2 skills, and stop only at a real wait boundary, clarification block, external blocker, or final completion.
The source of truth is the architecture bundle at `/Users/encore-cow/cow/codex/cow_ai_workflow`.

## Required References

Read these first:
- `/Users/encore-cow/cow/codex/cow_ai_workflow/architecture/cow_clean_architecture_overview.md`
- `/Users/encore-cow/cow/codex/cow_ai_workflow/orchestrations/cow_jira_full_issue_flow.yaml`
- `/Users/encore-cow/cow/codex/cow_ai_workflow/orchestrations/cow_jira_design_to_dev_flow.yaml`
- `/Users/encore-cow/cow/codex/cow_ai_workflow/orchestrations/cow_jira_review_loop_flow.yaml`
- `/Users/encore-cow/cow/codex/cow_ai_workflow/orchestrations/cow_jira_finalize_flow.yaml`
- `/Users/encore-cow/cow/codex/cow_ai_workflow/migration/cow_current_skill_to_clean_architecture.md`
- `/Users/encore-cow/cow/codex/cow_ai_workflow/core/policies/cow_user_attention_notification_policy.md`
- `/Users/encore-cow/cow/codex/cow_ai_workflow/core/policies/cow_issue_eligibility_policy.md`
- `../cow-jira-v2-requirement-gate/SKILL.md`
- `../cow-jira-v2-design-flow/SKILL.md`
- `../cow-jira-v2-dev-flow/SKILL.md`
- `../cow-jira-v2-review-flow/SKILL.md`
- `../cow-jira-v2-finalize-flow/SKILL.md`

## Issue Selection

If no issue is already active, select one from the user's actionable Jira work.
Only issues with `AI 진행대상 == Y` are eligible, and issues whose type is `AI 제외` must always be skipped.

1. Filter the candidate issues through the AI eligibility policy first.
2. Keep the current project lock if one exists.
3. Prefer an already `진행 중` issue in that lock.
4. If more than one issue is already `진행 중`, keep the one that was started first unless the user explicitly changes priority.
5. Otherwise choose by priority, then due date, then the smallest likely remaining scope.
6. Move the chosen issue to `진행 중` before starting the gate step.
7. Route the issue to `cow-jira-v2-requirement-gate` first.
8. Only after the gate returns `approved_for_design`, route to `cow-jira-v2-design-flow`.
9. Do not route to implementation until the design result contains a root-cause hypothesis, the closest existing related source path, and a reuse strategy for the current architecture.
10. Treat `cow-jira-v2-design-flow` as the architecture authority. The chain runner must not bypass a weak or underspecified design just to keep the loop moving.
11. After design approval, verify the active branch matches the selected issue before implementation begins.
12. If the branch is still `dev` or points to another issue, route to `cow-jira-v2-dev-flow` to prepare the correct branch before source edits.
13. If requirement clarity fails, stop on the requirement-gate or design-side clarification or user-review boundary.
14. When the issue text leaves room for multiple reasonable implementations, require a Jira clarification comment before letting design or implementation proceed.

## Operating Rules

1. Treat Jira comments and replies as the handoff payload.
2. Follow the v2 orchestration documents as the workflow source of truth.
3. If the requirement gate returns clarification or user review, stop until the user responds.
4. If design returns clarification or user review, stop until the user responds.
5. Treat missing scope closure as a clarification condition, not as permission to choose a convenient interpretation.
6. If review returns `revise_design`, route back to `cow-jira-v2-design-flow`.
7. If review returns `revise_implementation` or `reject`, route back to `cow-jira-v2-dev-flow` with the fix points.
8. If review returns `pass`, continue to the test-request step defined by the v2 workflow.
9. If user test fails because the requirement was wrong, route back to `cow-jira-v2-requirement-gate` or `cow-jira-v2-design-flow` according to the updated scope.
10. If user test fails because the implementation was wrong, route back to `cow-jira-v2-dev-flow`.
11. If user test passes, route to `cow-jira-v2-finalize-flow`.
12. Stop only when clarification is required, user review is required, an external blocker exists, or the work is completed.

## Slack Rule

1. Leave the Jira comment first.
2. Send a short Slack notification only if the workflow is now waiting for the user's direct check or decision.
3. Do not send Slack notifications for auto-advance states.

## Loop Shape

1. `cow-jira-v2-requirement-gate` validates the requirement boundary.
2. `cow-jira-v2-design-flow` creates or updates the design result.
3. `cow-jira-v2-dev-flow` prepares the branch and implements the approved design.
4. `cow-jira-v2-review-flow` returns the review verdict.
5. The chain runner routes the next handoff according to the v2 orchestrations.
6. Passing user validation goes to `cow-jira-v2-finalize-flow`.

## When To Stop

Stop only when the work is completed, clarification is required, user review is required, a required external action is blocked, or the user changes scope.

## References

See `references/chain.md` for a compact summary.
