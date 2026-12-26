# Changelog

All notable changes to these rule packages. Versions are git tags (`vX.Y.Z`).

## [2.0.0] - 2026-12-26

### Changed (breaking)
- `angular`: file names carry their kind again (`card.component.ts`, `contact.service.ts`); 1.x
  asked for `home.ts`. Class names don't change.

### Removed (breaking)
- `general`: "Polyrepo, published contracts". It is an architecture choice, so it belongs to the
  projects that made it.

### Added
- `general`: simple first, small changes, stated assumptions, tests that can fail for a good
  reason, deprecation, credit for AI help (`Assisted-by`). The rules govern new code.
- `angular`: separate `.html` and `.scss` files, `host` instead of `@HostBinding`/`@HostListener`,
  signal queries instead of `querySelector`, no method calls in bindings, names in the code.
- `angular`: component styles (theme variables, when to use grid or flexbox).

### Clarified
- `general`: only exported helpers that hold logic need a unit test; run the full suite once, at
  the end.
- `angular`: when state deserves a signal store, and when a manual subscription is acceptable.

## [1.2.0] - 2026-12-20

### Changed
- `general`: "Strictly typed" is strict again — no `any` at all (the 1.0.0 wording allowed
  it with a justification); use `unknown` and narrow instead.
- `angular`: the accessibility and performance rule is now always loaded (no `applyTo`), so
  it guides page planning and scaffolding, not only edits to existing files.

## [1.1.0] - 2026-12-20

### Added
- `web-design` package: let the layout do the explaining, never invent content, don't
  stack common AI-look patterns, derive identity from the project, check pages with
  Design Slop Cop (pinned commit). Based on daily.dev's benchmark of 1,100 AI-built pages.

## [1.0.0] - 2026-12-20

### Added
- `general` package: polyrepo with published contracts, strict typing, tested and green,
  decisions written down.
- `angular` package (depends on `general`): modern Angular core rules, SSR/hydration rules,
  accessibility and performance rules (scoped to `src/**`).
- Rules extracted from the `portfolio-frontend` constitution (v1.0.0).
