---
description: Modern Angular architecture rules (standalone, signals, signal forms, signal stores)
---

# Modern Angular (base)

## Standalone only
Components, directives and pipes are standalone; never `NgModule`.
*Why:* NgModules add an indirection the compiler no longer needs.

## Signals for state
State lives in signals (`signal`, `computed`, `linkedSignal`). `effect()` is for side
effects only, never to derive state.
*Why:* derived state in an effect runs late and can loop; `computed` is synchronous and lazy.

## Signal-based IO and DI
`input()` / `input.required()` / `output()` / `model()`, never `@Input`/`@Output`.
Dependencies come from `inject()`, not constructor parameters.
*Why:* signal inputs compose with `computed`, and `inject()` works in functions and fields.

## Zoneless and OnPush
Apps are zoneless; every component uses `ChangeDetectionStrategy.OnPush`.
*Why:* change detection is driven by signals, not by patching every async API.

## New control flow
Templates use `@if`, `@for` (always with `track`), `@switch`; never `*ngIf`/`*ngFor`.
Prefer `[class.x]`/`[style.x]` bindings over `ngClass`/`ngStyle`.
*Why:* built-in control flow is faster, type-narrows, and needs no imports.

## Async data
Prefer `httpResource()` / `resource()` over manual `subscribe()`.
*Why:* resources expose loading/error/value as signals and cancel themselves.

## Signal forms
Forms use `@angular/forms/signals` (`form()`, `[formField]`, schema validators). Custom
controls implement `FormValueControl`; never `ControlValueAccessor`, never
`FormControl`/`FormGroup`/`formControlName`.
*Why:* one reactive model for forms and the rest of the app.

## Signal stores
Shared or domain state that outgrows a component is an NgRx Signal Store (`@ngrx/signals`).
Thin component-local state stays plain signals.
*Why:* a store earns its keep only when several consumers share derived state and mutations.

## Structure and naming
Angular 22 file names (`home.ts`, not `home.component.ts`); one component per file; lazy
routes via `loadComponent`/`loadChildren`. Tests run on Vitest.
*Why:* matches the CLI defaults, so generated and hand-written code look the same.
