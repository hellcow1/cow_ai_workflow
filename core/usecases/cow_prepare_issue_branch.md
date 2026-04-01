# Use Case
Prepare Issue Branch

## Purpose

Prepare the correct issue branch before implementation starts.

## Inputs

- Issue
- BranchContext
- WorkingTreeState

## Outputs

- BranchContext
- CommentDraft
- NextAction

## Procedure

1. Derive the expected issue branch name from the issue key.
2. Confirm the current branch is not `dev` for implementation work.
3. Create or switch to the expected issue branch.
4. Stop if the branch cannot be prepared safely.
