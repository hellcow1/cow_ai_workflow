# Use Case
Finalize Approved Work

## Purpose

Commit, merge, push, and close out an approved issue safely.

## Inputs

- Issue
- BranchContext
- ApprovalState
- WorkingTreeState

## Outputs

- CloseoutResult
- CommentDraft
- NextAction

## Procedure

1. Confirm approval.
2. Confirm the correct issue branch is active.
3. Commit using the shared message pattern.
4. Merge into local `dev`.
5. Push local `dev` to `origin`.
6. Allow completion comment and issue transition only after push succeeds.

## Failure Behavior

- Do not transition the issue to done if remote push fails.
- Produce a blocked closeout comment instead.
