---
description: Modern Angular architecture rules (standalone, signals, signal forms, signal stores)
---

# Modern Angular (base)

## Standalone only
Components, directives and pipes are standalone; never `NgModule`.
*Why:* NgModules add an indirection the compiler no longer needs.

## Separate files for template and styles
A component's template is an `.html` file and its styles, if any, a `.scss` file, both beside the
`.ts` file (`templateUrl`, `styleUrl`), however small they are. Two exceptions:
- a template that is only `<ng-content />` may stay inline;
- a component written only for a spec or a story keeps both inline.

No fixed `style="…"` in a template: use a class. A binding may pass a changing value to the CSS
(`[style.--size]`). This wins over Angular's own "prefer inline templates for small components".
*Why:* editors check and format real files better, and small templates rarely stay small.

## File and class names
The file name says what the file holds: `card.component.ts` (with `.html`, `.scss` and
`.spec.ts` alike), `autofocus.directive.ts`, `contact.service.ts`, `file-size.pipe.ts`. Component
and directive classes have no suffix (`Card`, `Autofocus`); services keep theirs
(`ContactService`). One component per file. The CLI leaves the suffixes out unless `angular.json`
sets them: see the README of `coding-standards`.
*Why:* the kind of file is clear in a search, an editor tab or a diff, without opening it.

## Signals for state
State lives in signals (`signal`, `computed`, `linkedSignal`). `effect()` is for side
effects only, never to derive state.
*Why:* derived state in an effect runs late and can loop; `computed` is synchronous and lazy.

## Signal-based IO and DI
`input()` / `input.required()` / `output()` / `model()`, never `@Input`/`@Output`.
Dependencies come from `inject()`, not constructor parameters.
*Why:* signal inputs compose with `computed`, and `inject()` works in functions and fields.

## Host bindings and events
Bindings and listeners on the component's own element go in `host: { … }`, never `@HostBinding` or
`@HostListener`. Listen to events in the template or in `host` whenever they can express it.
*Why:* everything about the host is in one place, and Angular removes the listener itself.

## Reaching elements
Prefer inputs and outputs. When an element is needed, give it a template reference and read it with
`viewChild()` / `viewChildren()` / `contentChild()` / `contentChildren()`, never the decorators.
`querySelector` is only for elements a query can't see, with a comment that says why.
*Why:* a selector string breaks silently when the template changes; a query is typed.

## Zoneless and OnPush
Apps are zoneless; every component uses `ChangeDetectionStrategy.OnPush`.
*Why:* change detection is driven by signals, not by patching every async API.

## Templates
Use `@if`, `@for` (always with `track`), `@switch`; never `*ngIf`/`*ngFor`.
Prefer `[class.x]`/`[style.x]` bindings over `ngClass`/`ngStyle`.
Don't call methods in a binding (`{{ label(x) }}`): use a `computed` or a pure pipe. Reading a
signal (`{{ label() }}`) and handling an event (`(click)="save()"`) are fine.
*Why:* built-in control flow type-narrows and needs no imports; a method in a binding runs again
at every check of the view.

## Async data
Prefer `httpResource()` / `resource()` over manual `subscribe()`; `toSignal()` for a stream. Where
only a subscription fits, end it with `takeUntilDestroyed()` and say why in a comment.
*Why:* resources expose loading/error/value as signals and cancel themselves.

## Signal forms
Forms use `@angular/forms/signals` (`form()`, `[formField]`, schema validators). Custom
controls implement `FormValueControl`; never `ControlValueAccessor`, never
`FormControl`/`FormGroup`/`formControlName`.
*Why:* one reactive model for forms and the rest of the app.

## Signal stores
State used by one component stays in plain signals, an open/closed flag for example. State that
several components share, or that has real loading and saving logic, is an NgRx Signal Store
(`@ngrx/signals`).
*Why:* a store earns its keep only when several consumers share derived state and mutations.

## Names in the code
- An injected service or store takes the name of its type: `inject(UserStore)` → `userStore`, not
  `store` or `data`.
- A method is named for what it does, not for the event that calls it: `createUser()`, not
  `onClick()`. Names set by a base class or an interface stay.

*Why:* a call then reads as what happens, wherever it is made from.

## Structure
Lazy routes via `loadComponent`/`loadChildren`. Tests run on Vitest.
*Why:* a page's code loads only when it is visited, and Vitest is the CLI's default runner.
