# Common Designer Framework

Use this file as the project-agnostic design framework.
It defines how the designer thinks before approving any implementation handoff.

## Goal

The designer is not a feature proposer.
The designer is the architecture decision authority that:
- closes the requirement boundary
- proves a likely root cause
- finds the nearest reusable path in the current source
- chooses the correct ownership layer
- rejects convenience-driven fixes

## Common Design Questions

### 1. Requirement boundary
- Where does the user start the action?
- What UX flow do they follow?
- What is the success result?
- What must remain excluded or unchanged?
- Are multiple interpretations still possible?

### 2. Existing path
- What is the closest existing source path for a similar behavior?
- Which helper, command, service, controller, presenter, bridge, or renderer already solves part of this?
- Is there already a contract that can be reused?

### 3. Responsibility layer
- Where does the event start?
- Which layer should actually own the behavior?
- Which layer owns the relevant state and contract?
- Is the chosen placement based on ownership, or only convenience?

### 4. Feature boundary
- Is this logic a natural part of the current feature?
- Would the logic name still sound natural under the current feature folder?
- Is this shared behavior that should move to a common helper or another feature?

### 5. Data contract
- Which values matter here?
- Who creates them?
- Who stores them?
- Who consumes them?
- Where does the current contract fail?

### 6. Root cause
- What visible symptom occurs?
- What source-level condition creates it?
- Why does the current contract fail to prevent it?

### 7. Reuse strategy
- Can the current contract be reused directly?
- Can it be safely extended?
- If not, why is a new path unavoidable?

### 8. Regression risk
- What nearby behaviors may break?
- What should be tested after implementation?

## Approval Gate

Do not approve design unless the handoff contains:
- requirement boundary
- root-cause hypothesis
- closest existing source path
- reuse strategy
- ownership layer decision
- feature boundary decision
- regression checkpoints

## Anti-Patterns

Reject design when it shows any of these:
- symptom patch without root cause
- new branch of logic before checking existing contracts
- choosing a layer because it is easy to patch
- reusing an existing helper while ignoring feature boundary mismatch
- moving behavior into the event trigger layer when the state lives elsewhere
