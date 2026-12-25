---
name: 'Solar'
slug: 'solar'
section: 'Icons'
section_slug: 'icons'
source_url: 'https://solar-icons.dev/'
designeer_url: 'https://solar-icons.dev/'
designeer_blurb:
  'A smooth-cornered icon catalogue in six styles, originally designed by 480
  Design.'
paywall: free
pricing_summary:
  'All icons and packages are free; the original icons are CC BY 4.0 and require
  attribution. No paid tier is published.'
open_source: true
license: 'CC-BY-4.0 (original icons), MIT (code and new icons)'
category_tags:
  ['icon-library', 'svg', 'react', 'duotone', 'multi-style', 'rounded']
best_for: ['soft rounded interfaces', 'duotone styles', 'multi-style systems']
stack: ['react', 'vue', 'svelte', 'svg']
execution_mode: package
surface: ['web-ui', 'mobile-ui']
status: active
agent_friendly: true
last_verified: 2026-12-26
---

# Solar

> A smooth-cornered icon catalogue in six styles, originally designed by 480
> Design. Reach for it when a product needs a soft, distinctive look and can
> carry an attribution line.

## At a glance

| Field          | Value                                                                               |
| -------------- | ----------------------------------------------------------------------------------- |
| Source         | [solar-icons.dev](https://solar-icons.dev/)                                         |
| Paywall        | **Free** — attribution required for the original icons                              |
| Open source    | Yes — CC BY 4.0 icons, MIT code ([GitHub](https://github.com/saoudi-h/solar-icons)) |
| Type           | Multi-style SVG icon library                                                        |
| Works with     | React, Vue, Svelte, Solid, Angular, React Native, Flutter, SVG, Figma               |
| Best for       | Soft rounded interfaces, duotone styles, multi-style systems                        |
| Agent-friendly | Yes — CLI, MCP server, skill, llms.txt                                              |

## What it is

Solar is an icon family by 480 Design with fully smoothed corners. It comes in
six styles: Linear, Line Duotone, Broken, Outline, Bold and Bold Duotone.

Two projects matter. The
[480 Design repository](https://github.com/480-Design/Solar-Icon-Set) holds the
original release, lists 7,479 icons and was last pushed in June 2025. The
maintained project at solar-icons.dev, by Hakim Saoudi, extends it to 1,692
icons across six styles, or 10,152 SVG variations. It also publishes the
framework packages. This doc uses the maintained project.

## Paywall and pricing

- **Free:** every icon, style, package and developer tool.
- **Paid:** no paid plan is published.
- **Sign-up required?** No for npm, the CLI or the MCP server.
- **Licence for client work:** commercial use is allowed. The original icons are
  CC BY 4.0, so visible credit to 480 Design is required. The code and newly
  drawn icons are MIT.

Checked 2026-12-26.

## How to use

1. Search the catalogue at [solar-icons.dev](https://solar-icons.dev/) or with
   the CLI below.
2. Pick one style for the whole interface. A common pair is Linear for default
   and Bold for selected.
3. Install the package for your framework.
4. Import from the style path, so the style is fixed in one place.
5. Add the 480 Design credit to an about, credits or footer page.

```bash
bun add @solar-icons/react
```

```tsx
import { HomeIcon } from '@solar-icons/react/linear'

export function HomeLink() {
  return (
    <a href="/">
      <HomeIcon size={24} strokeWidth={1.5} aria-hidden /> Home
    </a>
  )
}
```

Search from a terminal, with no browser:

```bash
bunx @solar-icons/cli search "home" --limit 10 --json
```

The React import and the CLI search were run on 2026-12-26 with
`@solar-icons/react` 2.8.0.

## Examples

- [React guide](https://solar-icons.dev/docs/v2/packages/react) — style paths,
  `SolarProvider` defaults, CSS variables and duotone colours.
- [AI tools guide](https://solar-icons.dev/docs/v2/ai-tools) — CLI, MCP and
  agent workflows over the same catalogue.
- [Solar on Iconify](https://icon-sets.iconify.design/solar/) — all 10,152
  variations, useful for comparing styles of one symbol.

## When to use it

- Use it when rounded shapes fit the brand, or when you need duotone icons with
  two controllable colours.
- Skip it when you cannot show attribution. Use
  [Phosphor](../icons/phosphor.md), which is MIT and also has duotone.
- Skip it for a neutral, sharp interface. Use [Lucide](../icons/lucide.md).

## Agent notes

- Style paths: `linear`, `line-duotone`, `broken`, `outline`, `bold`,
  `bold-duotone`. Root imports carry the style in the name, such as
  `HomeBoldIcon`.
- For a lighter dev server, import one icon: `@solar-icons/react/bold/heart`.
- `@solar-icons/react` is ESM-only; `require()` does not work.
- `strokeWidth` affects Linear, Broken and Line Duotone only. Duotone styles
  take `secondaryColor` and `secondaryOpacity`.
- MCP server: `npx -y @solar-icons/mcp`. Plain-text docs:
  [llms.txt](https://solar-icons.dev/llms.txt).
- The npm `license` field says MIT. That covers the code, not the original
  icons. Keep the CC BY 4.0 credit.
- Version 2 renamed icons. Do not reuse v1 import names without the official
  codemod.

## Alternatives in this repo

- [Phosphor](../icons/phosphor.md) — six weights including duotone, no visible
  credit required.
- [HugeIcons](../icons/hugeicons.md) — a larger rounded catalogue; most styles
  are paid.
- [Iconsax](../icons/iconsax.md) — another soft, multi-style family.

## Sources

- [Official site](https://solar-icons.dev/) — checked 2026-12-26
- [Maintained repository and licences](https://github.com/saoudi-h/solar-icons)
  — checked 2026-12-26
- [Original 480 Design repository](https://github.com/480-Design/Solar-Icon-Set)
  — checked 2026-12-26
- [React guide](https://solar-icons.dev/docs/v2/packages/react) — checked
  2026-12-26
- [Iconify listing](https://icon-sets.iconify.design/solar/) — checked
  2026-12-26
- No Designeer listing was used; the blurb is written from the official sources.
