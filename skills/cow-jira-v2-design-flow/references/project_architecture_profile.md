# Project Architecture Profile

Use this file as the project-specific profile for `/Users/encore-cow/IdeaProjects/dataware-alpaca-flutter`.

## Source of Truth

- Business model, commands, and state services are the source of truth.
- Flutter provider/UI layers are orchestration and interaction layers, not the final authority for domain rules.
- Web/GoJS is the rendering and interaction surface, and should not become the main owner of business-side correction rules unless the problem is purely rendering-local.

## Practical Layer Guidance

### Provider / Navigator
- Good for user entry points, selection changes, and passing lightweight intent.
- Avoid putting durable canvas correction policy here.
- If a provider starts an action but does not own the state, prefer passing intent downward.

### Canvas Controller / Canvas Services
- Preferred place for canvas preparation, read/update orchestration, and view-switch behavior.
- Good place to connect current canvas read/update flow with existing business contracts.

### Feature Services
- Keep feature services inside their own use-case boundary.
- Do not place unrelated behavior into a feature service only because the internal logic looks similar.
- If the behavior sounds like another use-case, move it to a better home or split a shared helper.

### Web / GoJS
- Use for rendering, interaction, and local visual behavior.
- Avoid JS-only symptom patches when an existing business-side contract already exists.

## Existing Project Preferences

- Reuse current command/update contracts before adding new state or global exceptions.
- Prefer extending current update pipelines over introducing one-off view-switch hacks.
- Preserve undo/redo boundaries. Do not mutate model state outside normal history unless the behavior is intentionally ephemeral.
- External entry methods usually use `on...`.
- Internal helpers usually use `_...`.

## Feature Boundary Reminder

Before reusing a project helper or service, check both:
1. ownership layer
2. feature ownership

A similar internal algorithm is not enough by itself.
If the use-case name does not fit the feature name, the placement is probably wrong.
