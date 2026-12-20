---
description: Accessibility and performance rules for Angular templates and components
applyTo: "src/**/*.{html,ts,scss}"
---

# Accessibility and performance (base)

- Semantic HTML, correct ARIA, visible focus, full keyboard operability.
- Images always go through `NgOptimizedImage` (`ngSrc`); above-the-fold images set
  `priority`.
- Below-the-fold or expensive sections use `@defer (on viewport)`.
- Respect `prefers-reduced-motion`.
- Targets: Lighthouse accessibility ≥ 95, SEO ≥ 95, a measured LCP/CLS budget.

*Why:* these are cheap to do while writing a component and expensive to retrofit.
