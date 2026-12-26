---
description: CSS rules for Angular components (theme variables, grid and flexbox)
---

# Component styles (base)

## Theme variables, not fixed colours
Colours come from the project's theme variables (`var(--…)`). A fixed colour appears only where the
theme itself is defined, or as the fallback inside `var()`. Don't invent a variable name.
*Why:* a fixed colour breaks the other theme, and an unknown variable fails without an error.

## Grid for layouts, flexbox for a single line
- **Grid** for page layouts, forms, cards, and anything that lines up in rows and columns.
- **Flexbox** for one row or column sized by its content: a toolbar, a list of tags, an icon with
  text.

*Why:* grid keeps the layout in one place, on the parent; flexbox is simpler when nothing has to
line up across rows.
