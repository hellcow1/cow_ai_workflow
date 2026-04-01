---
name: cow-jira-v2-design-flow
description: Use the cow_ai_workflow blueprint to analyze a Jira issue and produce a concise implementation design before development starts.
---

# Cow Jira V2 Design Flow

## Overview

Use this skill as the v2 design entrypoint for the `cow` Jira workflow.
The source of truth is the architecture bundle at `/Users/encore-cow/cow/codex/cow_ai_workflow`.
This skill is the architecture authority for the workstream. It should act like the strongest source and architecture expert in the loop: understand the current structure first, protect the architecture concept, and reject symptom-level fixes when the existing source already exposes a proper extension path.

## Required References

Read these first:
- `/Users/encore-cow/cow/codex/cow_ai_workflow/architecture/cow_clean_architecture_overview.md`
- `/Users/encore-cow/cow/codex/cow_ai_workflow/core/usecases/cow_analyze_and_design_issue.md`
- `/Users/encore-cow/cow/codex/cow_ai_workflow/core/policies/cow_requirement_clarity_policy.md`
- `/Users/encore-cow/cow/codex/cow_ai_workflow/core/policies/cow_comment_policy.md`
- `/Users/encore-cow/cow/codex/cow_ai_workflow/core/policies/cow_user_attention_notification_policy.md`
- `/Users/encore-cow/cow/codex/cow_ai_workflow/core/policies/cow_workflow_transition_policy.md`
- `/Users/encore-cow/cow/codex/cow_ai_workflow/adapters/presenters/cow_jira_comment_renderer.md`
- `references/common_designer_framework.md`
- `references/project_architecture_profile.md`

## Responsibility

- Analyze the Jira issue and current source context.
- Produce a design result only when the requirement is explicit enough.
- Prove the likely root cause before approving a design handoff.
- Find the closest existing source path, shared helper, architecture contract, or update pipeline before proposing a new path.
- Prefer reuse and extension of current architecture over new state, new branches of logic, or special-case patches.
- If a new path is unavoidable, explain why current architecture cannot safely absorb the change.
- If the issue text is still open to multiple reasonable interpretations, leave a Jira clarification or user-review comment first.
- Do not approve the design or hand off implementation until that clarification is answered.
- If the result requires user confirmation, send a short Slack notification after the Jira comment.
- Treat an approved design as the architecture baseline for later implementation and review.

## Decision Authority

- The designer decides where the change should live.
- The designer should separate the place where an event starts from the place that actually owns the behavior.
- The designer should prefer the layer that owns the state, contract, and reuse path over the layer that merely triggers the event.
- If the implementation layer is chosen only because it is convenient, the design is not ready.

## Non-Responsibility

- Do not edit code.
- Do not create or switch branches.
- Do not review implementation.
- Do not finalize work.

## Output

Follow the contracts and rendering guidance from the blueprint bundle.
Do not mark the design complete unless it contains at least:
- a root-cause hypothesis
- the closest existing related source path
- the reuse strategy for current architecture/helpers/contracts
- the reason a new path is needed if reuse is rejected
- the user entry point, UX flow, success criteria, and exclusions

## Designer Check Method

Use `references/common_designer_framework.md` for the cross-project design questions and approval gate.
Use `references/project_architecture_profile.md` for this project's layer ownership, feature boundaries, and preferred contracts.

The design is only ready when both documents agree on:
- requirement clarity
- ownership layer
- feature ownership
- reuse strategy
- regression boundary
