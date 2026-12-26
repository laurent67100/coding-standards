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
web-design         visual design and content rules for websites (framework-agnostic)

<project>/CONSTITUTION.md   what is specific to one project
```

| Package | What it covers |
|---|---|
| [`general`](general/.apm/instructions) | Simple, small changes, strict typing, green builds, useful tests, written decisions (ADRs), credit for AI help |
| [`angular`](angular/.apm/instructions) | Standalone components, file layout and names, signals, zoneless + OnPush, signal forms, NgRx Signal Store, SSR/hydration safety, theme variables and layout, accessibility and performance budgets |
| [`web-design`](web-design/.apm/instructions) | Pages that don't look AI-generated: let the layout explain, never invent numbers, don't stack the usual patterns, check with [Design Slop Cop](https://github.com/AdrianKrebs/design-slop-cop). Based on [daily.dev's benchmark of 1,100 AI-built pages](https://daily.dev/blog/how-to-make-website-not-look-ai-generated/) |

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
    - laurent67100/coding-standards/angular#v2.0.0      # pulls in general too
    - laurent67100/coding-standards/web-design#v2.0.0
```

Then:

```bash
apm install        # writes the rules to .claude/rules/, pins them in apm.lock.yaml
apm audit --ci     # CI: fails if a generated rule was edited by hand
apm update         # later: move to a newer tagged version, review the diff, commit
```

Rules without an `applyTo` are loaded at the start of every agent session; a rule with an
`applyTo` glob loads only once the agent opens a matching file.

The project keeps only what is specific to it in its own `CONSTITUTION.md` (for example
"the backend is the single source of data"), and its `CLAUDE.md` imports that file.

### Angular file names

The CLI leaves `.component`, `.directive` and `.service` out of file names by default. To generate
the names the `angular` package asks for, add this to `angular.json`:

```json
"schematics": {
  "@schematics/angular:component": { "type": "component", "addTypeToClassName": false, "style": "scss" },
  "@schematics/angular:directive": { "type": "directive", "addTypeToClassName": false },
  "@schematics/angular:service": { "type": "service" },
  "@schematics/angular:pipe": { "typeSeparator": "." }
}
```

## Used by

- [portfolio-frontend](https://github.com/laurent67100/portfolio-frontend) — Angular 22 SSR
  portfolio site

## Versioning

Releases are git tags following [semantic versioning](https://semver.org): a new or
stricter rule is a minor version, removing or reversing a rule is a major version.
See [CHANGELOG.md](CHANGELOG.md).

## License

[MIT](LICENSE)
