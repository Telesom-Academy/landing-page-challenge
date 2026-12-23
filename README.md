# [TICKET-W3] Iftiin Solar landing page

**Client:** Iftiin Solar, a startup that sells solar lamps on monthly payment plans
**Week:** 3 · **Time box:** until next week's Session 1

## Context

Iftiin Solar is launching in Hargeisa, Burao and Berbera. Most of their customers will see the site on a phone, so it has to work on small screens first. Their designer made the layout; your job is to build it.

## What to build

A one-page landing site that matches the designs in [`design/`](design/) at three screen widths:

| Width | Design |
| --- | --- |
| 375 px (phone) | [design-375.png](design/design-375.png) |
| 768 px (tablet) | [design-768.png](design/design-768.png) |
| 1280 px (desktop) | [design-1280.png](design/design-1280.png) |

Sections, top to bottom: header with logo and nav, hero, features (3 cards), how it works (3 steps), plans (3 pricing cards, the middle one highlighted), footer.

### Design spec

| Token | Value |
| --- | --- |
| Primary (amber) | `#f59e0b` |
| Primary dark | `#b45309` |
| Text | `#1f2937` |
| Muted text | `#6b7280` |
| Light background | `#fff7ed` |
| Borders | `#e5e7eb` |
| Corner radius | 12px on cards, fully rounded buttons |
| Font | `system-ui` stack (no web font needed) |
| Max content width | 1120px, centred |

All copy is in the design images. The hero illustration (sun and lamp) is built from CSS shapes, not an image; a simple version is fine.

## Acceptance criteria

- [ ] Matches the design at 375, 768 and 1280 px (check with DevTools' device toolbar)
- [ ] Mobile-first: base styles are for phones, and `@media (min-width: …)` adds the larger layouts
- [ ] Features and plans use CSS Grid; the header and buttons use Flexbox
- [ ] Colours, radius and spacing come from CSS variables in `:root`
- [ ] Nav links jump to the matching sections (`#features`, `#how`, `#pricing`)
- [ ] No horizontal scrolling at any width from 320 px up
- [ ] Semantic HTML: `header`, `nav`, `main`, `section`, `footer`, one `h1`
- [ ] Deployed to GitHub Pages, with the live link in your README

## Definition of done

- [ ] All acceptance criteria met
- [ ] Pushed to your fork on a branch, with a pull request open
- [ ] Your own screenshots at the three widths added to the pull request

## Out of scope

JavaScript, a working sign-up, real payment buttons.

## Getting started

```bash
git clone https://github.com/<you>/landing-page-challenge.git
cd landing-page-challenge
git switch -c my-solution
```

Write the HTML for every section first, with no CSS. Then style the phone layout, then add the tablet and desktop media queries.

## Resources

- [CSS-Tricks: A complete guide to Flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)
- [CSS-Tricks: A complete guide to Grid](https://css-tricks.com/snippets/css/complete-guide-grid/)
- [MDN: Using media queries](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_media_queries/Using_media_queries)
- [GitHub Pages](https://pages.github.com/)
