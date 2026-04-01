# Architecture
Cow Clean Architecture Overview

## Purpose

`cow` Jira workflow system can be shared across multiple AI runtimes by separating workflow logic, policies, presentation, and external integrations.

## Primary Goal

- Keep the system workflow-driven.
- Preserve the same behavior across AI platforms.
- Push Jira, Git, and runtime-specific behavior outside the core.
- Keep skills as thin entrypoints.

## Design Principles

- Design around use cases.
- Separate policy from procedure.
- Hide external integrations behind adapters.
- Standardize inputs and outputs with contracts.
- Keep runtime rules out of core workflow logic.

## Layer Overview

### Core Entities

Shared workflow data definitions.

Examples:
- Issue
- Requirement
- DesignPlan
- BranchContext
- ReviewReport
- CloseoutResult
- CommentDraft

### Core Use Cases

Workflow actions.

Examples:
- `cow_review_requirement_gate`
- `cow_analyze_and_design_issue`
- `cow_prepare_issue_branch`
- `cow_implement_approved_design`
- `cow_review_implementation`
- `cow_request_user_test`
- `cow_finalize_approved_work`

### Core Policies

Decision rules and safety gates.

Examples:
- `cow_requirement_clarity_policy`
- `cow_review_policy`
- `cow_comment_policy`
- `cow_branch_policy`
- `cow_closeout_policy`
- `cow_workflow_transition_policy`
- `cow_user_attention_notification_policy`
- `cow_issue_eligibility_policy`

### Core Contracts

Input and output schema definitions.

### Adapters

Presentation and runtime binding.

- Presenter: `cow_jira_comment_renderer`
- Runtime: `codex`, future `claude`, `chatgpt`
- Optional notifier target: Slack DM or team channel integration

### Infrastructure

External integrations.

Examples:
- Jira Rovo MCP
- Jira REST
- Git CLI
- Filesystem access

### Orchestrations

Workflow chaining and return paths.

### Skills

Thin entrypoints that bind use cases, policies, contracts, presenters, and runtimes.

## Dependency Direction

- Skills depend on orchestrations and runtime adapters.
- Runtime adapters depend on use cases, policies, contracts, and presenters.
- Use cases depend on entities, policies, and contracts.
- Infrastructure may depend on core contracts and entities.
- Core must not directly depend on Codex, Jira, Git, or MCP function names.

## Workflow Standard

1. Review requirement gate
2. Analyze and design issue
3. Prepare issue branch
4. Implement approved design
5. Review implementation
6. Request user test
7. Finalize approved work

Return paths:
- unclear requirements -> clarification or user review
- design mismatch -> design revisit
- implementation defect -> implementation revise
- remote push failure -> closeout blocked

## Operational Rule

- Prefer Atlassian Rovo MCP for Jira work when available.
- Only select issues where `AI 진행대상 == Y`.
- Exclude issues whose issue type is `AI 제외`.
- Use fallback integrations only when necessary.
- Do not guess if requirement clarity rules fail.
- Do not bypass branch or closeout policies.
- When a Jira comment leaves the workflow in a user-check state, send a short Slack notification.
