# Cow AI Workflow Blueprint

This directory contains a platform-neutral architecture draft for the `cow` Jira workflow system.

## Purpose

- Keep workflow logic independent from Codex-specific behavior.
- Make the workflow reusable across other AI runtimes.
- Separate business rules, rendering, orchestration, and infrastructure concerns.

## Directory Layout

- `architecture/`: top-level architecture guidance
- `migration/`: mapping from current skills to the new structure
- `core/`: entities, use cases, policies, and contracts
- `adapters/`: presenters and runtime wrappers
- `orchestrations/`: workflow chaining rules
- `skills/<skill-name>/SKILL.md`: canonical skill entrypoints
- `skills/<skill-name>/references/`: skill-local reference material
- `skills/*.md`: compatibility pointers for older docs

## Notes

- This bundle now mirrors the installed Codex skill layout so the repository can act as the canonical source.
- The flat `skills/*.md` files remain only as compatibility pointers while docs and tooling migrate.
- The bundle is intended for review, refinement, and cross-AI validation.
- User-check states can optionally trigger a short Slack notification after the Jira comment.
