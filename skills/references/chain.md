# Cow Jira V2 Chain Runner Reference

## Flow Summary

1. Select or keep the active issue.
2. Run `cow-jira-v2-requirement-gate`.
3. Run `cow-jira-v2-design-flow` only after the gate approves the requirement boundary.
4. Run `cow-jira-v2-dev-flow` after design approval.
5. Run `cow-jira-v2-review-flow`.
6. Route by verdict:
   - `pass` -> test request / finalize path
   - `revise_design` -> back to design
   - `revise_implementation` -> back to dev
   - `reject` -> stop or return with explicit fix direction
7. Run `cow-jira-v2-finalize-flow` only after approval and successful user validation.

## Stop Boundaries

- clarification required
- user review required
- external blocker
- completed work
