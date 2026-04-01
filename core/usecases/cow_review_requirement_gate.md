# Use Case
Review Requirement Gate

## Purpose

Review a Jira issue before design starts and decide whether the requirement is explicit enough to continue.

## Inputs

- Issue
- RecentComments
- Constraints

## Outputs

- RequirementGateResult
- CommentDraft
- NextAction

## Procedure

1. Read the issue summary, description, and recent Jira comments.
2. Apply requirement clarity rules.
3. Check whether priority, in-scope items, out-of-scope items, and completion criteria are explicit enough.
4. If multiple reasonable interpretations would change the implementation scope, stop and prepare clarification questions.
5. If the issue is explicit enough, summarize the confirmed scope for design handoff.
6. Emit one of the allowed gate verdicts and the next action.

## Allowed Verdicts

- approved_for_design
- needs_clarification
- needs_user_review

## Failure Behavior

- Do not guess.
- Do not produce an implementation design.
- Leave a Jira clarification or user-review comment first.
- Wait for the user response before routing to design.
