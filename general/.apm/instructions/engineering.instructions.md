---
description: Engineering principles for every repository, any language
---

# Engineering principles (base)

These apply to every project. A project's own `CONSTITUTION.md` adds to them; where they
conflict, the project constitution must say so explicitly.

## Polyrepo, published contracts
Each service or library is its own repository. Reuse across repositories goes through
**published, versioned artifacts** (a package, an image, an HTTP API), never relative source
imports across repo boundaries.
*Why:* it keeps every repo independently buildable and deployable, and makes every
cross-repo change an explicit version bump instead of a silent edit.

## Strictly typed
No `any`, no raw `Object`, no unchecked casts. Data structures crossing a boundary (HTTP,
storage, messages) are typed; when a shape is genuinely unknown, use `unknown` and narrow it.
*Why:* types are the cheapest documentation and the earliest test.

## Tested and green
Every change keeps the build, the linter and the tests green. Prefer small, pure, testable
units; exported helpers and constants are unit-tested.
*Why:* a red build that "everyone knows about" hides the next real failure.

## Decisions are written down
Architecture decisions that are hard to reverse get a short ADR; requirements live in specs.
*Why:* the reasoning outlives the conversation where it happened.
