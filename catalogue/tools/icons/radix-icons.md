---
name: 'Radix Icons'
slug: 'radix-icons'
section: 'Icons'
section_slug: 'icons'
source_url: 'https://www.radix-ui.com/icons'
designeer_url: 'https://www.radix-ui.com/icons'
designeer_blurb: 'A crisp set of 15×15 icons designed by the WorkOS team.'
paywall: free
pricing_summary:
  'The complete icon set and React package are free under MIT; no paid tier is
  published.'
open_source: true
license: 'MIT'
category_tags: ['icon-library', 'svg', 'react', 'outline', 'compact']
best_for: ['dense product ui', 'design tools', 'small icon sizes']
stack: ['react', 'svg']
execution_mode: package
surface: ['web-ui']
status: active
agent_friendly: true
last_verified: 2026-12-26
---

# Radix Icons

> A crisp set of 15×15 icons designed by the WorkOS team. Reach for it when a
> dense React interface needs small, sharp glyphs and a short, focused set.

## At a glance

| Field          | Value                                                   |
| -------------- | ------------------------------------------------------- |
| Source         | [radix-ui.com/icons](https://www.radix-ui.com/icons)    |
| Paywall        | **Free** — no paid tier published                       |
| Open source    | Yes — MIT ([GitHub](https://github.com/radix-ui/icons)) |
| Type           | SVG icon library                                        |
| Works with     | React, SVG, Figma                                       |
| Best for       | Dense product UI, design tools, small icon sizes        |
| Agent-friendly | Yes — one npm package, named exports                    |

## What it is

Radix Icons is a single-style icon set from the team behind Radix. Version 1.3.2
of the React package exports 318 icon components.

It is drawn on a 15-pixel grid. Most neighbours in this section use 24 pixels,
so Radix Icons looks sharpest at 15 pixels and its multiples. The site groups
icons by use, including typography, objects, design, components, borders and
corners, and alignment. That mix suits editors and design tools.

## Paywall and pricing

- **Free:** every icon, the React package, the SVG download and the Figma file.
- **Paid:** no paid plan is published.
- **Sign-up required?** No for npm and SVG.
- **Licence for client work:** MIT permits commercial and client projects. Keep
  the licence notice with redistributed source.

Checked 2026-12-26.

## How to use

1. Search the [icon browser](https://www.radix-ui.com/icons) for a symbol.
2. Install the React package. For other frameworks, use **Download SVG** on the
   same page.
3. Import the icon by its PascalCase name plus `Icon`.
4. Render it at 15 or 30 pixels for the sharpest edges. Colour follows
   `currentColor`.
5. Hide decorative icons from screen readers and label icon-only buttons.

```bash
bun add @radix-ui/react-icons
```

```tsx
import { MagnifyingGlassIcon } from '@radix-ui/react-icons'

export function SearchButton() {
  return (
    <button type="button" aria-label="Search">
      <MagnifyingGlassIcon aria-hidden width={15} height={15} />
    </button>
  )
}
```

The import and server render were run with version 1.3.2 on 2026-12-26.

## Examples

- [Icon browser](https://www.radix-ui.com/icons) — the full set by category;
  check coverage here before you commit to it.
- [Radix Themes Icon Button](https://www.radix-ui.com/themes/docs/components/icon-button)
  — icons inside real button sizes and variants.
- [Figma file](https://www.figma.com/community/file/1510053249065427020/radix-icons)
  — the file linked from the official page, for mockups that match the code.

## When to use it

- Use it when the UI is dense, the icon needs are ordinary, and small sizes must
  stay sharp.
- Skip it when you need filled states, several weights or wide coverage. Use
  [Phosphor](../icons/phosphor.md) or [Tabler Icons](../icons/tabler-icons.md).

## Agent notes

- Package: `@radix-ui/react-icons`. Peer range covers React 16 to 19.
- Every export ends in `Icon`, such as `MagnifyingGlassIcon`.
- The `viewBox` is `0 0 15 15`. Do not mix these glyphs with a 24-pixel family:
  stroke weight and alignment will not match.
- Glyphs are filled paths, not strokes, so `strokeWidth` has no useful effect.
- There is one style only. Show selected state with colour or background.
- Radix Primitives do not require this package; any icon set works with them.

## Alternatives in this repo

- [Lucide](../icons/lucide.md) — far more icons, 24-pixel grid, adjustable
  stroke.
- [Heroicons](../icons/heroicons.md) — a similarly small set, with solid and
  compact variants.
- [Phosphor](../icons/phosphor.md) — six weights for clear state changes.

## Sources

- [Official site](https://www.radix-ui.com/icons) — checked 2026-12-26
- [GitHub repository](https://github.com/radix-ui/icons) — checked 2026-12-26
- [npm package metadata](https://registry.npmjs.org/@radix-ui/react-icons/latest)
  — checked 2026-12-26
- No Designeer listing was used; the blurb comes from the official repository.
