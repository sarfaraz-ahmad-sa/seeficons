<div align="center">

# SEEF Icons

### 66 hand-crafted line icons. One calm grid. MIT licensed.

[![Icons](https://img.shields.io/badge/icons-66-2B7FFF.svg)](#the-set)
[![License: MIT](https://img.shields.io/badge/license-MIT-18181B.svg)](LICENSE)
[![Dependencies](https://img.shields.io/badge/dependencies-0-16A34A.svg)](#)
[![Offline](https://img.shields.io/badge/works-offline-52525B.svg)](#)

**🌐 Live gallery:** <https://sarfaraz-ahmad-sa.github.io/seeficons/>  
**💻 Source:** <https://github.com/sarfaraz-ahmad-sa/seeficons>

*Made by [Sarfarazahmad](https://github.com/sarfaraz-ahmad-sa)*

</div>

> **✨ New: SEEF Icons Pro** — 112 brand-new original icons across 9 categories, with SVG, sprite, CSS masks and a React component. Commercial licence, one-time payment from $19.
> **→ [Explore SEEF Icons Pro](https://sarfaraz-ahmad-sa.github.io/seeficons/pro/)**

## What is SEEF Icons?

SEEF Icons is a free set of **66 line icons** designed on a single **20×20 grid** with one consistent **1.5px stroke**, round caps and no fills. They take the colour of their context through `currentColor`, so they look right in any menu, toolbar, card or status chip.

The set was designed originally for the **SEEF Ops** CRM interface and is now shared with everyone under the MIT licence.

![SEEF Icons gallery](screenshot.png)

## Live gallery features

The [live page](https://sarfaraz-ahmad-sa.github.io/seeficons/) is a full icon workbench:

- **Search** by name — press `/` to focus, `Esc` to clear
- **Categories** — All (66), Essentials (26), Business (26), Actions (14)
- **Live controls** — size (14–48px), stroke weight (1–2.4), 7 colour options, light/dark preview
- **One-click copy** — click any icon to copy clean ready-to-use SVG
- **Download SVG** — every card has a download button (`seef-dashboard.svg`, …)
- **Code formats** — HTML, JSX / React, and SVG sprite (`<symbol>` + `<use>`)
- **Copy code** — copy the highlighted snippet with licence header included
- **Zero dependencies** — pure HTML + CSS + vanilla JS, works offline

## Quick start

### Use the SVG files

All 66 icons are in [`icons/`](icons/) as standalone files:

```html
<img src="icons/dashboard.svg" width="24" height="24" alt="">
```

For inline use (recommended — inherits colour via `currentColor`):

```html
<svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 20 20"
     fill="none" stroke="currentColor" stroke-width="1.5"
     stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
  <rect x="3.5" y="4" width="13" height="12" rx="2.5"/>
  <path d="M6.8 12.6l2.8-3 2.4 2 3.6-4.1"/>
</svg>
```

### React / JSX

Copy from the **JSX / React** tab in the gallery, or convert manually:

```jsx
export function IconDashboard({ size = 24, strokeWidth = 1.5, ...props }) {
  return (
    <svg xmlns="http://www.w3.org/2000/svg" width={size} height={size} viewBox="0 0 20 20"
         fill="none" stroke="currentColor" strokeWidth={strokeWidth}
         strokeLinecap="round" strokeLinejoin="round" aria-hidden="true" {...props}>
      <rect x="3.5" y="4" width="13" height="12" rx="2.5" />
      <path d="M6.8 12.6l2.8-3 2.4 2 3.6-4.1" />
    </svg>
  );
}
```

### SVG sprite

```html
<svg xmlns="http://www.w3.org/2000/svg" style="display:none">
  <symbol id="i-dashboard" viewBox="0 0 20 20" fill="none" stroke="currentColor"
          stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
    <rect x="3.5" y="4" width="13" height="12" rx="2.5"/>
    <path d="M6.8 12.6l2.8-3 2.4 2 3.6-4.1"/>
  </symbol>
</svg>

<svg width="24" height="24" aria-hidden="true"><use href="#i-dashboard"/></svg>
```

### Run the gallery locally

```bash
git clone https://github.com/sarfaraz-ahmad-sa/seeficons.git
cd seeficons
open index.html        # or: python3 -m http.server 8000
```

## The set

| Category | Count | Icons |
|---|---:|---|
| **Essentials** | 26 | dashboard, clock, grid, list, table, search, filter, sliders, refresh, check, x, plus, minus, dot, info, alert, sparkle, lightning, more, chevron-right, chevron-down, arrow-right, arrow-up-right, external, home, folder |
| **Business** | 26 | funnel, route, tag, users, user, user-plus, building, shield, lock, target, trending-up, trending-down, money, percent, receipt, ledger, ticket, calendar, pin, phone, mail, message, bell, star, flag, timer |
| **Actions** | 14 | database, copy, shuffle, file, box, check-circle, x-circle, pencil, trash, export, import, print, chart, pie |

`icons.json` contains the manifest (name, version, grid, stroke width and list of icons).

## Design rules

- **Grid:** 20×20 units, 2px safe padding, live area 16×16 (2–18)
- **Stroke:** 1.5px, round caps and joins, `fill="none"` (a few solid dots are tiny circles)
- **Colour:** always `currentColor` — never hard-coded
- **Compatibility:** plain inline SVG — works in HTML, React, Vue, Svelte, PHP, WordPress, etc.
- **No icon font, no CDN, no build step**

## Customisation

- **Size:** change `width`/`height` or use CSS `width: 1.25em; height: 1.25em`
- **Stroke:** change `stroke-width` (1.25 for dense UIs, 1.75–2 for large hero icons)
- **Colour:** set CSS `color` on the parent — the icon follows
- **Icon requests / bugs:** open an issue or PR on [GitHub](https://github.com/sarfaraz-ahmad-sa/seeficons)

## More free tools by Sarfarazahmad

- **[SEEF Ops CRM](https://sarfaraz-ahmad-sa.github.io/seefops-crm/)** — open-source machinery sales CRM built on Dolibarr 24.0.4
- **[GymSlip](https://sarfaraz-ahmad-sa.github.io/gymslip/)** — free gym fee slip & receipt generator
- **[CraneQuote](https://sarfaraz-ahmad-sa.github.io/cranequote/)** — free crane & machinery rental quotation generator

## Licence & credit

- Designed and built by **Sarfarazahmad** — © 2026 Sarfarazahmad
- Released under the [MIT License](LICENSE)
- Every SVG carries a short comment with the licence and credit. Please keep the copyright notice and credit when you redistribute the set.

<div align="center"><sub>Free icon set by Sarfarazahmad · If SEEF Icons helped your project, a star or a share is appreciated.</sub></div>
