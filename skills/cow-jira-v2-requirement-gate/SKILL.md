---
name: cow-jira-v2-requirement-gate
description: Use the cow_ai_workflow blueprint to review a Jira issue before design starts and stop early if the requirement is still ambiguous.
---

# Cow Jira V2 Requirement Gate

## Overview

Use this skill as the requirement review gate for the v2 `cow` Jira workflow.
The source of truth is the architecture bundle at `/Users/encore-cow/cow/codex/cow_ai_workflow`.

## Required References

Read these first:
- `/Users/encore-cow/cow/codex/cow_ai_workflow/architecture/cow_clean_architecture_overview.md`
- `/Users/encore-cow/cow/codex/cow_ai_workflow/core/usecases/cow_review_requirement_gate.md`
- `/Users/encore-cow/cow/codex/cow_ai_workflow/core/policies/cow_requirement_clarity_policy.md`
- `/Users/encore-cow/cow/codex/cow_ai_workflow/core/policies/cow_comment_policy.md`
- `/Users/encore-cow/cow/codex/cow_ai_workflow/core/policies/cow_user_attention_notification_policy.md`
- `/Users/encore-cow/cow/codex/cow_ai_workflow/core/policies/cow_workflow_transition_policy.md`
- `/Users/encore-cow/cow/codex/cow_ai_workflow/core/contracts/inputs/cow_requirement_gate.input.schema.json`
- `/Users/encore-cow/cow/codex/cow_ai_workflow/core/contracts/outputs/cow_requirement_gate.output.schema.json`
- `/Users/encore-cow/cow/codex/cow_ai_workflow/adapters/presenters/cow_jira_comment_renderer.md`

## Responsibility

- Review the Jira issue summary, description, and recent comments before design starts.
- Decide whether the requirement is explicit enough for safe design handoff.
- If multiple reasonable interpretations would change the implementation scope, stop and leave a Jira clarification or user-review comment first.
- Ensure the requirement is explicit enough for architecture-level design, not just for a quick implementation guess.
- Stop early if the issue still lacks a clear user entry point, UX flow, success criteria, exclusions, or scope boundaries.
- Route to design only when the scope is closed enough.
- If the result requires user confirmation, send a short Slack notification after the Jira comment.

## Non-Responsibility

- Do not create an implementation design.
- Do not edit code.
- Do not review implementation.
- Do not finalize work.

## Output

Follow the gate contracts and rendering guidance from the blueprint bundle.
