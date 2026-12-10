---
name: vue-saas-redesign
description: Redesign a Vue 3 + vue-router application's UI into a modern SaaS-style layout - a fixed vertical sidebar on the left instead of a top nav bar, a slim top bar for user utilities, design tokens for consistent spacing and color, and a polished, professional look. Use when asked to modernize, restyle, or convert a Vue app's navigation to a sidebar layout.
---

# Vue SaaS Redesign

Convert a Vue 3 app from a top navigation bar to a SaaS-style shell: a left sidebar for primary navigation, a slim top bar inside the main column, and a token-based design system applied consistently across pages. The redesign is visual and structural only. Routes, data fetching, and behavior must not change.

Templates for the tokens, sidebar component, shell CSS, and verification checklist are in [reference.md](reference.md). Read it before writing code.

## Step 0: Confirm the design direction

Unless the request already settles them, ask the user with AskUserQuestion before writing code. Recommend the option closest to the app's current palette.

- **Aesthetic:** light and minimal; dark sidebar with light content; or soft and rounded.
- **Sidebar:** flat list of icon + label items; grouped under section headings; or icon rail only.
- **Cards:** bordered and flat; elevated with shadow (no border, tinted page background); or KPI-forward (accented stat tiles).

Their answers override the defaults in reference.md.

## Step 1: Discover

Before changing anything, find and note:

- **Router:** the file calling `createRouter` (usually `src/main.js` or `src/router/index.js`). List every top-level route; these become sidebar items.
- **Root layout:** the component that renders `<router-view>` (usually `App.vue`) and the current nav markup (`<header>`, `<nav>`, `router-link`s).
- **Global styles:** unscoped `<style>` in the root component, or files imported in `main.js` (`style.css`, `assets/*.css`).
- **Nav labels:** whether links use i18n (`t('nav.x')`, `$t(...)`) or raw strings. Note any links that skip i18n while others use it.
- **Header utilities:** user menus, language or theme switchers, notifications. These move to the top bar.
- **Coupled offsets:** search for `position: sticky` and `position: fixed` and their `top:` values. Any `top` equal to the old header height (for example `top: 70px`) is coupled to the header and breaks when the header changes.
- **Existing palette:** the most frequent text, border, background, and accent colors. The new tokens derive from these.
- **Project rules:** read CLAUDE.md files. Follow any required subagent for `.vue` edits, palette rules, emoji bans, or commenting conventions.

## Step 2: Tokens first

Add CSS custom properties on `:root` in the global stylesheet (template in reference.md):

- Spacing on a 4px base: `--space-1` (4px) through `--space-12` (48px).
- Radii, shadows, font sizes, and font weights.
- Neutral colors (`--color-bg`, `--color-surface`, `--color-border`, `--color-text`, `--color-text-muted`) and an accent, derived from the app's existing palette rather than an invented brand.
- Layout tokens: `--sidebar-width`, `--sidebar-collapsed-width`, `--topbar-height`.

Keep semantic status colors (success, warning, danger, info) as tokens too, but keep their existing hues.

## Step 3: Build the shell

1. Create `AppSidebar.vue` from the reference skeleton:
   - Drive the nav items from one config array: `{ path, labelKey | label, icon }`, or, for grouped sections, `[{ groupLabelKey, items: [...] }]`. Icons are inline SVG paths with no icon library. Group headings become thin dividers on the collapsed rail and reappear in the mobile drawer.
   - Use the app's existing i18n for labels. Add missing keys to every locale file instead of hard-coding strings.
   - Show the active state with `router-link`'s `active-class`/`exact-active-class`. Use exact matching for `/` so the home item is not always active.
   - Use `<nav aria-label="...">`, and let `router-link` set `aria-current="page"`.
2. Replace the top header in the root layout with a CSS Grid shell: `sidebar | main column`. The main column holds a slim sticky top bar (page or brand context, then user utilities on the right) and the content area with `<router-view>`.
3. Move header utilities (profile menu, language switcher) into the top bar unchanged. Keep their events and props wired as before.
4. Responsive behavior:
   - **Above 1280px:** full sidebar with labels.
   - **769px to 1280px:** collapsed icon rail. Labels are hidden visually but kept for screen readers and shown as `title` tooltips.
   - **768px and below:** the sidebar becomes an off-canvas drawer, opened by a menu button in the top bar (`aria-expanded`, `aria-controls`). It has a backdrop, closes on backdrop click, on Esc, and on route change, and locks body scroll while open. When closed, give it `visibility: hidden` so its off-screen links can't take keyboard focus. Close it, and release the scroll lock, if the viewport grows past 768px while it is open (a `matchMedia` listener, removed on unmount).

## Step 4: Fix coupled offsets

- Retarget sticky or fixed elements from the old header height to `var(--topbar-height)`, or `0` if they now live inside a scrolling main column.
- Move any `max-width` and centering from the old header container to the content area. The sidebar stays flush left.
- Check dropdowns and modals still layer correctly. The sidebar and top bar need explicit `z-index` values below modals. A sticky top bar with a `z-index` creates a stacking context, so dropdowns inside it only stack against siblings of the top bar. Keep the top bar's own `z-index` above any sticky bar beneath it (filter bars, toolbars).
- Find horizontal overflow at 390px by measuring, not guessing: list the elements whose right edge extends past `document.documentElement.clientWidth`, then fix the widest one with layout rules (`minmax(min(Npx, 100%), 1fr)`, `min-width: 0` on grid and flex children, or `overflow-x: auto` on wide charts and tables).

## Step 5: Consistency pass

Across views and components:

- Normalize page headers (title size and weight, subtitle color, bottom margin), card padding, grid gaps, and button and input heights to the tokens.
- Replace hard-coded neutral colors and spacing with tokens where the value matches or is within a step of a token. Leave semantic status colors and chart data colors alone unless they map exactly to a token. Do this by reading each rule, not with a blind find-and-replace: the same hex is often both an accent and a status color, and only context tells them apart.
- Replace native `<select>` elements in the app chrome (filter bars, toolbars) with a custom, accessible dropdown (`role="listbox"`, `aria-expanded`, keyboard support, closing on outside click). Native select menus are drawn by the operating system: on macOS they ignore the page's font size and can open away from their control, which breaks the polished look. Native selects inside long forms can stay.
- Apply the chosen card style the same way everywhere: one card header pattern (title, optional muted subtitle or actions), one gap between cards, stat tiles with a small muted label above a large value, and tables inside cards with no outer border, only row dividers.
- Remove duplicate or conflicting global rules that the old header relied on.
- Keep scoped styles scoped. Change values, not selectors, unless a selector targeted the removed header.

## Step 6: Verify

Run the app and use Playwright (or the project's browser tool) to work through the checklist in reference.md: every route at 1440, 1024, and 390 widths, active-state tracking, the drawer flow on mobile, header utilities working, no horizontal scroll, and no console errors. Also run the production build. Fix anything off before reporting done, and share the screenshots.

## Don'ts

- Don't add UI frameworks, CSS libraries, or icon packages.
- Don't use emojis as icons or decoration.
- Don't change routes, API calls, stores, or component logic beyond what the layout needs.
- Don't rename or delete existing i18n keys. Only add new ones.
- Don't remove functionality from the old header. Everything it offered must still be reachable.
