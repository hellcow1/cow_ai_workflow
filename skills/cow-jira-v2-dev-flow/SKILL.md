---
name: cow-jira-v2-dev-flow
description: Use the cow_ai_workflow blueprint to prepare the issue branch and implement an approved design until the change is review-ready.
---

# Cow Jira V2 Dev Flow

## Overview

Use this skill as the v2 implementation entrypoint for the `cow` Jira workflow.
The source of truth is the architecture bundle at `/Users/encore-cow/cow/codex/cow_ai_workflow`.

## Required References

Read these first:
- `/Users/encore-cow/cow/codex/cow_ai_workflow/architecture/cow_clean_architecture_overview.md`
- `/Users/encore-cow/cow/codex/cow_ai_workflow/core/usecases/cow_prepare_issue_branch.md`
- `/Users/encore-cow/cow/codex/cow_ai_workflow/core/usecases/cow_implement_approved_design.md`
- `/Users/encore-cow/cow/codex/cow_ai_workflow/core/policies/cow_branch_policy.md`
- `/Users/encore-cow/cow/codex/cow_ai_workflow/core/policies/cow_requirement_clarity_policy.md`
- `/Users/encore-cow/cow/codex/cow_ai_workflow/core/policies/cow_comment_policy.md`
- `/Users/encore-cow/cow/codex/cow_ai_workflow/core/policies/cow_workflow_transition_policy.md`
- `/Users/encore-cow/cow/codex/cow_ai_workflow/adapters/presenters/cow_jira_comment_renderer.md`

## Responsibility

- Prepare the correct issue branch.
- Implement only the approved design scope.
- Stay inside the approved design's reuse path and architecture boundary.
- Treat the approved design as the implementation contract, not just as a loose suggestion.
- If implementation reveals that a new state, new branching path, or new data flow is required beyond the approved design, stop and return to design instead of improvising architecture in code.
- Hand off in a review-ready state.

## Non-Responsibility

- Do not redefine the architecture direction during implementation.
- Do not make the final review verdict.
- Do not finalize merge or Jira closeout.

## Output

Follow the contracts and rendering guidance from the blueprint bundle.
Keep the issue branch local only during implementation. Do not push the issue branch to origin before final merge.
