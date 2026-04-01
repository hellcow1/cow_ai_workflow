# Use Case
Analyze And Design Issue

## Purpose

Analyze a Jira issue and current source context, then create a safe implementation design before coding begins.

## Inputs

- Issue
- SourceContext
- Constraints

## Outputs

- DesignPlan
- CommentDraft
- NextAction

## Procedure

1. Read the issue description and comments.
2. Apply requirement clarity rules.
3. Inspect relevant files, modules, and existing patterns.
4. Separate what should change from what should stay.
5. Define the safest implementation direction.
6. Record verification points and risks.
7. Produce a design plan or stop with clarification output.

## Failure Behavior

- Do not guess.
- Do not move to implementation.
- Emit a clarification or user-review comment draft.
