---
description: Rules for server-side rendering and hydration in Angular apps
---

# SSR and hydration (base; applies when the app uses @angular/ssr)

- Server and client render the same DOM: no `Date.now()`, `Math.random()` or DOM
  measurement during render.
- Guard browser-only APIs (`window`, `localStorage`, `IntersectionObserver`) with
  `isPlatformBrowser(inject(PLATFORM_ID))` or run them in `afterNextRender()`.
- Data fetched on the server is reused on the client through the HTTP transfer cache;
  never fetch it twice.
- Pages needing live data render per request (`RenderMode.Server`); static pages are
  prerendered.

*Why:* a hydration mismatch throws away the server render and costs the user a full
client re-render.
