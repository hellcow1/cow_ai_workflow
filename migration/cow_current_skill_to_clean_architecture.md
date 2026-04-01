# Migration
Current Skill To Clean Architecture

## Purpose

Define how existing `cow-jira-*` skills map into the new Clean Architecture structure.

## Migration Principle

- Do not treat the current skills as the new core.
- Extract workflow logic into use cases.
- Extract shared decision rules into policies.
- Move Jira, Git, and runtime behavior into adapters or infrastructure.
- Reduce the existing skills into thin wrappers.

## Mapping Table

### `cow-jira-design-flow`

- Main use case: `cow_analyze_and_design_issue`
- Policies:
  - `cow_requirement_clarity_policy`
  - `cow_comment_policy`
  - `cow_workflow_transition_policy`
- Entities:
  - `cow_issue`
  - `cow_requirement`
  - `cow_design_plan`
  - `cow_comment_draft`
- Adapters:
  - `cow_jira_comment_renderer`

### `cow-jira-dev-flow`

- Main use cases:
  - `cow_prepare_issue_branch`
  - `cow_implement_approved_design`
- Policies:
  - `cow_branch_policy`
  - `cow_requirement_clarity_policy`
  - `cow_comment_policy`
  - `cow_workflow_transition_policy`
- Entities:
  - `cow_branch_context`
  - `cow_design_plan`
  - `cow_implementation_state`
  - `cow_comment_draft`

### `cow-jira-review-flow`

- Main use case: `cow_review_implementation`
- Policies:
  - `cow_review_policy`
  - `cow_comment_policy`
  - `cow_workflow_transition_policy`
- Entities:
  - `cow_issue`
  - `cow_review_report`
  - `cow_comment_draft`

### `cow-jira-finalize-flow`

- Main use case: `cow_finalize_approved_work`
- Policies:
  - `cow_closeout_policy`
  - `cow_branch_policy`
  - `cow_comment_policy`
  - `cow_workflow_transition_policy`
- Entities:
  - `cow_branch_context`
  - `cow_closeout_result`
  - `cow_comment_draft`

### `cow-jira-contract`

Reclassified as shared policy and presenter content.

- Policies:
  - `cow_comment_policy`
  - `cow_project_lock_policy`
  - `cow_branch_policy`
  - `cow_closeout_policy`
  - `cow_workflow_transition_policy`
- Presenter:
  - `cow_jira_comment_renderer`

## Migration Phases

1. Extract shared policies and comment rendering rules.
2. Stabilize design, review, and finalize use cases.
3. Split dev flow into branch preparation and implementation.
4. Rebuild Codex as a thin runtime adapter.
5. Add other runtime adapters later.
