# Policy
Requirement Clarity Policy

## Purpose

Determine whether a requirement is explicit enough to move into design or implementation safely.

## Required Dimensions

- user entry point
- user flow
- target scope
- success criteria
- exclusions or unchanged scope

## Clarification-First Rule

If the task is not explicit enough to execute safely, do not infer the missing scope.
Ask for clarification first.

## Must Stop Cases

Stop with clarification or user-review output when any of the following is true:
- any required dimension is unclear
- the issue text looks like an example list rather than a closed scope
- the issue implies more work may exist but does not state whether this ticket includes it
- the implementation boundary is ambiguous enough that different reasonable interpretations would change the work
- the request does not say what should happen for adjacent or similar actions

## Required Behavior On Unclear Input

- do not guess
- do not silently narrow or widen the scope
- write a Jira clarification comment first
- list the exact points that need confirmation
- wait for the user response before treating the requirement as approved
