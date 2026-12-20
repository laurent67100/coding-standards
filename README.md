# coding-standards

Shared, versioned engineering rules for my projects, packaged with
[APM (Agent Package Manager)](https://github.com/microsoft/apm) so that every repository —
and every AI coding agent working in it — follows the same principles.

Instead of copying the same "how we write Angular" rules into each new project, a project
declares which rule packages it builds on and pins a version, exactly like a code
dependency. Updating the rules is a reviewed version bump, not a copy-paste.

## Layers

```
general            principles for every repo, any language
   └── angular     modern Angular rules (depends on general)
         └── <project>/CONSTITUTION.md   what is specific to one project
```

| Package | What it covers |
|---|---|
| [`general`](general/.apm/instructions) | Polyrepo with published contracts, strict typing, green builds, written decisions (ADRs) |
| [`angular`](angular/.apm/instructions) | Standalone components, signals, zoneless + OnPush, signal forms, NgRx Signal Store, SSR/hydration safety, accessibility and performance budgets |

Every rule states **what** and **why**, so it can be challenged on its reasoning rather
than followed by habit.

## How a project consumes it

A project's `apm.yml`:

```yaml
name: portfolio-frontend
version: 1.0.0
targets: [claude]
dependencies:
  apm:
    - laurent67100/coding-standards/angular#v1.0.0   # pulls in general too
```

Then:

```bash
apm install        # writes the rules to .claude/rules/, pins them in apm.lock.yaml
apm audit --ci     # CI: fails if a generated rule was edited by hand
apm update         # later: move to a newer tagged version, review the diff, commit
```

Core principles are always loaded by the agent; narrower rules (for example accessibility)
load only when it works on matching files.

The project keeps only what is specific to it in its own `CONSTITUTION.md` (for example
"the backend is the single source of data"), and its `CLAUDE.md` imports that file.

## Used by

- [portfolio-frontend](https://github.com/laurent67100/portfolio-frontend) — Angular 22 SSR
  portfolio site

## Versioning

Releases are git tags following [semantic versioning](https://semver.org): a new or
stricter rule is a minor version, removing or reversing a rule is a major version.
See [CHANGELOG.md](CHANGELOG.md).

## License

[MIT](LICENSE)
