# Use Case
Review Implementation

## Purpose

Review whether the implementation matches both the requirement and the existing architecture.

## Inputs

- Issue
- DesignPlan
- CodeChange
- Constraints

## Outputs

- ReviewReport
- CommentDraft
- NextAction

## Procedure

1. Read the issue and relevant design context.
2. Inspect the touched code and surrounding patterns.
3. Apply the review policy.
4. Decide one of the workflow verdicts.
5. Produce a review report and handoff comment draft.

## Failure Behavior

- Do not approve early.
- Return an explicit clarification-needed result if evidence is insufficient.
