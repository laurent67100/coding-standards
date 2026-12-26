---
description: Engineering principles for every repository, any language
---

# Engineering principles (base)

These apply to every project. A project's own `CONSTITUTION.md` or `CLAUDE.md` adds to them;
where they conflict, the project file must say so explicitly.

They govern new code, and the lines a change already touches. Bringing older code in line is a
ticket of its own.

## Simple first
Write the least code that does what was asked: no speculative options, layers or services.
Reuse what the project has before adding a helper or a dependency.
*Why:* code written for a need that never comes still has to be read and maintained.

## Small, focused changes
Touch only what the task needs. Don't reformat or "improve" the code around it, and keep existing
comments.
*Why:* a reviewer can only check a change they can see.

## Say what you assume
State how you read an unclear request, and show the tradeoffs of a large change instead of picking
one silently. Check that a file, function or setting named in a document still exists before
relying on it.
*Why:* a wrong assumption costs least before the code is written.

## Strictly typed
No `any`, no raw `Object`, no unchecked casts. Data structures crossing a boundary (HTTP,
storage, messages) are typed; when a shape is genuinely unknown, use `unknown` and narrow it.
*Why:* types are the cheapest documentation and the earliest test.

## Tested and green
Every change keeps the build, the linter and the tests green. Prefer small, pure, testable
units; exported helpers that hold logic are unit-tested. While working, run the tests related to
the change; run the full suite once at the end.
*Why:* a red build that "everyone knows about" hides the next real failure.

## Tests that can fail for a good reason
Test our own logic: a calculation, a state change, a permission, an edge case, an error path.
Don't test that the framework works or repeat the code line by line. One test per behaviour,
named after it.
*Why:* a test that only breaks when the code is rewritten costs time and catches nothing.

## Removing something others use
Mark it `@deprecated` first, always naming the replacement. Removing it is a breaking change.
*Why:* a bare "deprecated" tells people to stop without telling them what to do.

## Decisions are written down
Architecture decisions that are hard to reverse get a short ADR; requirements live in specs.
*Why:* the reasoning outlives the conversation where it happened.

## Credit for AI help
Commits made with an AI agent end with an `Assisted-by: <tool>` trailer, e.g.
`Assisted-by: Claude`. Never `Co-Authored-By` for a tool, and no "Generated with" line in commits
or pull requests.
*Why:* the person who reviews and merges the change is its author, and answers for it.
