# Vue SaaS Redesign: Reference

Starting templates. Adapt names, colors, and i18n calls to the target app.

## Design tokens

```css
:root {
  /* Spacing (4px base) */
  --space-1: 4px;
  --space-2: 8px;
  --space-3: 12px;
  --space-4: 16px;
  --space-5: 20px;
  --space-6: 24px;
  --space-8: 32px;
  --space-12: 48px;

  /* Radii */
  --radius-sm: 6px;
  --radius-md: 8px;
  --radius-lg: 12px;

  /* Shadows */
  --shadow-sm: 0 1px 2px rgba(15, 23, 42, 0.05);
  --shadow-md: 0 4px 12px rgba(15, 23, 42, 0.08);
  --shadow-lg: 0 12px 32px rgba(15, 23, 42, 0.12);

  /* Typography */
  --font-sans: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  --text-xs: 0.75rem;
  --text-sm: 0.875rem;
  --text-base: 0.9375rem;
  --text-lg: 1.125rem;
  --text-xl: 1.375rem;
  --text-2xl: 1.75rem;

  /* Neutrals: derive from the app's existing palette */
  --color-bg: #f8fafc;
  --color-surface: #ffffff;
  --color-surface-muted: #f1f5f9;
  --color-border: #e2e8f0;
  --color-text: #0f172a;
  --color-text-muted: #64748b;

  /* Accent */
  --color-accent: #2563eb;
  --color-accent-soft: #eff6ff;

  /* Status: keep the app's existing hues */
  --color-success: #16a34a;
  --color-warning: #d97706;
  --color-danger: #dc2626;
  --color-info: #2563eb;

  /* Layout */
  --sidebar-width: 248px;
  --sidebar-collapsed-width: 72px;
  --topbar-height: 60px;
  --z-sidebar: 200;
  --z-topbar: 150;
  --z-backdrop: 190;
}
```

## Sidebar component skeleton

```vue
<template>
  <aside :id="id" class="sidebar" :class="{ open }">
    <div class="sidebar-brand">
      <span class="brand-mark" aria-hidden="true">{{ brandInitial }}</span>
      <span class="brand-text">{{ brandName }}</span>
    </div>
    <nav class="sidebar-nav" :aria-label="navLabel">
      <router-link
        v-for="item in items"
        :key="item.path"
        :to="item.path"
        class="sidebar-link"
        :title="item.label"
        active-class=""
        exact-active-class="active"
        @click="$emit('navigate')"
      >
        <svg class="sidebar-icon" viewBox="0 0 24 24" aria-hidden="true">
          <path :d="item.icon" />
        </svg>
        <span class="sidebar-label">{{ item.label }}</span>
      </router-link>
    </nav>
  </aside>
</template>
```

Notes:
- If routes have children (`/orders/123`), use `active-class="active"` with `exact-active-class` on `/` only, so parent items stay highlighted.
- Use stroke-style icon paths (24x24 viewBox, `fill: none; stroke: currentColor; stroke-width: 1.75`) so they inherit the link color.

## Shell CSS

```css
.app-shell {
  display: grid;
  grid-template-columns: var(--sidebar-width) minmax(0, 1fr);
  min-height: 100vh;
}

.sidebar {
  position: sticky;
  top: 0;
  height: 100vh;
  overflow-y: auto;
  background: var(--color-surface);
  border-right: 1px solid var(--color-border);
  z-index: var(--z-sidebar);
}

.sidebar-link {
  display: flex;
  align-items: center;
  gap: var(--space-3);
  height: 40px;
  padding: 0 var(--space-3);
  margin: 0 var(--space-3);
  border-radius: var(--radius-md);
  color: var(--color-text-muted);
  font-size: var(--text-sm);
  font-weight: 500;
  text-decoration: none;
}
.sidebar-link:hover { background: var(--color-surface-muted); color: var(--color-text); }
.sidebar-link.active { background: var(--color-accent-soft); color: var(--color-accent); }
.sidebar-link:focus-visible { outline: 2px solid var(--color-accent); outline-offset: 2px; }

.topbar {
  position: sticky;
  top: 0;
  height: var(--topbar-height);
  display: flex;
  align-items: center;
  gap: var(--space-4);
  padding: 0 var(--space-8);
  background: var(--color-surface);
  border-bottom: 1px solid var(--color-border);
  z-index: var(--z-topbar);
}

.content {
  width: 100%;
  max-width: 1440px;
  margin: 0 auto;
  padding: var(--space-6) var(--space-8);
}

/* Collapsed rail */
@media (max-width: 1280px) {
  .app-shell { grid-template-columns: var(--sidebar-collapsed-width) minmax(0, 1fr); }
  .sidebar-label, .brand-text { position: absolute; width: 1px; height: 1px; overflow: hidden; clip: rect(0 0 0 0); }
  .sidebar-link { justify-content: center; padding: 0; }
}

/* Off-canvas drawer */
@media (max-width: 768px) {
  .app-shell { grid-template-columns: minmax(0, 1fr); }
  .sidebar {
    position: fixed;
    inset: 0 auto 0 0;
    width: var(--sidebar-width);
    transform: translateX(-100%);
    transition: transform 0.2s ease;
  }
  .sidebar.open { transform: translateX(0); box-shadow: var(--shadow-lg); }
  /* Restore labels inside the drawer */
  .sidebar .sidebar-label, .sidebar .brand-text { position: static; width: auto; height: auto; clip: auto; }
  .sidebar .sidebar-link { justify-content: flex-start; padding: 0 var(--space-3); }
  .content { padding: var(--space-4); }
  .topbar { padding: 0 var(--space-4); }
}

@media (prefers-reduced-motion: reduce) {
  .sidebar { transition: none; }
}
```

## Drawer behavior (root layout)

```js
const sidebarOpen = ref(false)
const route = useRoute()

// Close the drawer whenever navigation happens, so mobile users land on the new page.
watch(() => route.fullPath, () => { sidebarOpen.value = false })

// Lock body scroll only while the drawer is open on small screens.
watch(sidebarOpen, (open) => { document.body.style.overflow = open ? 'hidden' : '' })

const onKeydown = (e) => { if (e.key === 'Escape') sidebarOpen.value = false }
onMounted(() => window.addEventListener('keydown', onKeydown))
onUnmounted(() => window.removeEventListener('keydown', onKeydown))
```

## Verification checklist

- [ ] Production build succeeds.
- [ ] Every route renders at 1440, 1024, and 390 widths (take a screenshot of each).
- [ ] The sidebar active item matches the current route, and the home item is not always active.
- [ ] Collapsed rail: icons are centered, tooltips show labels, and focus rings are visible.
- [ ] Mobile: the menu button opens the drawer; backdrop click, Esc, and choosing a link all close it.
- [ ] Former header utilities (profile, language, etc.) still work from the top bar.
- [ ] Sticky elements sit directly under the top bar with no gap or overlap.
- [ ] Dropdowns and modals appear above the sidebar and top bar.
- [ ] No horizontal page scroll at 390px.
- [ ] No console errors or warnings introduced.
- [ ] Switching locales (if the app has i18n) updates sidebar labels.
