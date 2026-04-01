# Policy
Review Policy

## Priority

1. requirement fit
2. architecture fit
3. reuse of existing abstractions
4. correct extension point
5. duplication avoidance
6. local consistency

## Verdict Rules

- `pass`: requirement and architecture both fit cleanly
- `revise_design`: the implementation is clean but the design intent is wrong
- `revise_implementation`: the requirement is right but the code is wrong
- `reject`: structural or requirement failure is too large to accept
- `needs_clarification`: evidence is insufficient
