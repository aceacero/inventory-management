<template>
  <aside :id="id" class="sidebar" :class="{ open, collapsed }">
    <div class="sidebar-brand">
      <span class="brand-mark" aria-hidden="true">{{ brandInitial }}</span>
      <span class="brand-text">
        <span class="brand-name">{{ t('nav.companyName') }}</span>
        <span class="brand-subtitle" :title="t('nav.subtitle')">{{ t('nav.subtitle') }}</span>
      </span>
    </div>

    <nav class="sidebar-nav" :aria-label="t('nav.mainNavigation')">
      <div
        v-for="group in groups"
        :key="group.id"
        class="sidebar-group"
        role="group"
        :aria-labelledby="`sidebar-heading-${group.id}`"
      >
        <!-- Visually hidden (not display:none) at the icon rail so the group keeps its accessible name -->
        <h2 :id="`sidebar-heading-${group.id}`" class="sidebar-heading">{{ t(group.labelKey) }}</h2>
        <router-link
          v-for="item in group.items"
          :key="item.path"
          :to="item.path"
          class="sidebar-link"
          :title="t(item.labelKey)"
          active-class=""
          exact-active-class="active"
          @click="$emit('navigate')"
        >
          <svg class="sidebar-icon" viewBox="0 0 24 24" aria-hidden="true">
            <path v-for="d in item.icon" :key="d" :d="d" />
          </svg>
          <span class="sidebar-label">{{ t(item.labelKey) }}</span>
        </router-link>
      </div>
    </nav>

    <div class="sidebar-footer">
      <button
        type="button"
        class="collapse-toggle"
        :aria-label="toggleLabel"
        :title="toggleLabel"
        :aria-controls="id"
        :aria-expanded="collapsed ? 'false' : 'true'"
        @click="$emit('toggle-collapse')"
      >
        <!-- Chevron points left while expanded (collapse) and right while collapsed (expand) -->
        <svg class="sidebar-icon" viewBox="0 0 24 24" aria-hidden="true">
          <path :d="collapsed ? 'M9 6l6 6-6 6' : 'M15 6l-6 6 6 6'" />
        </svg>
      </button>
    </div>
  </aside>
</template>

<script>
import { computed } from 'vue'
import { useI18n } from '../composables/useI18n'

// Single source of truth for the sidebar: groups -> items.
// Icons are stroke paths on a 24x24 viewBox (no icon library).
const NAV_GROUPS = [
  {
    id: 'operations',
    labelKey: 'nav.groupOperations',
    items: [
      {
        path: '/',
        labelKey: 'nav.overview',
        icon: ['M3 3h7v7H3z', 'M14 3h7v7h-7z', 'M14 14h7v7h-7z', 'M3 14h7v7H3z']
      },
      {
        path: '/inventory',
        labelKey: 'nav.inventory',
        icon: ['M21 8l-9-5-9 5v8l9 5 9-5V8z', 'M3.3 7.5l8.7 5 8.7-5', 'M12 22V12.5']
      },
      {
        path: '/orders',
        labelKey: 'nav.orders',
        icon: [
          'M9 3h6a1 1 0 011 1v1a1 1 0 01-1 1H9a1 1 0 01-1-1V4a1 1 0 011-1z',
          'M16 5h2a2 2 0 012 2v12a2 2 0 01-2 2H6a2 2 0 01-2-2V7a2 2 0 012-2h2',
          'M8 11h8',
          'M8 15h5'
        ]
      }
    ]
  },
  {
    id: 'analytics',
    labelKey: 'nav.groupAnalytics',
    items: [
      {
        path: '/spending',
        labelKey: 'nav.finance',
        icon: ['M12 2v20', 'M17 6.5H9.5a3.25 3.25 0 000 6.5h5a3.25 3.25 0 010 6.5H6']
      },
      {
        path: '/demand',
        labelKey: 'nav.demandForecast',
        icon: ['M3 17l6-6 4 4 8-8', 'M15 7h6v6']
      },
      {
        path: '/reports',
        labelKey: 'nav.reports',
        icon: [
          'M14 3H7a2 2 0 00-2 2v14a2 2 0 002 2h10a2 2 0 002-2V8l-5-5z',
          'M14 3v5h5',
          'M9 13h6',
          'M9 17h6'
        ]
      }
    ]
  }
]

export default {
  name: 'AppSidebar',
  props: {
    id: { type: String, default: 'app-sidebar' },
    // Only meaningful at <=768px, where the sidebar is an off-canvas drawer
    open: { type: Boolean, default: false },
    // Icon-rail mode (>768px only; the drawer always shows full labels)
    collapsed: { type: Boolean, default: false }
  },
  emits: ['navigate', 'toggle-collapse'],
  setup(props) {
    const { t } = useI18n()
    // Array.from keeps multi-byte characters (e.g. Japanese) intact
    const brandInitial = computed(() => Array.from(t('nav.companyName'))[0] || '')
    const toggleLabel = computed(() => t(props.collapsed ? 'nav.expandSidebar' : 'nav.collapseSidebar'))
    return { t, groups: NAV_GROUPS, brandInitial, toggleLabel }
  }
}
</script>

<style scoped>
.sidebar {
  position: sticky;
  top: 0;
  height: 100vh;
  height: 100dvh;
  display: flex;
  flex-direction: column;
  overflow-y: auto;
  /* Keeps labels from causing a horizontal scrollbar while the width animates */
  overflow-x: hidden;
  background: var(--color-surface);
  border-right: 1px solid var(--color-border);
  z-index: var(--z-sidebar);
}

.sidebar-brand {
  display: flex;
  align-items: center;
  gap: var(--space-3);
  height: var(--topbar-height);
  padding: 0 var(--space-5);
  flex-shrink: 0;
}

.brand-mark {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 32px;
  height: 32px;
  flex-shrink: 0;
  border-radius: var(--radius-md);
  background: var(--color-accent);
  color: #ffffff;
  font-size: var(--text-sm);
  font-weight: 700;
}

.brand-text {
  display: flex;
  flex-direction: column;
  min-width: 0;
  line-height: 1.25;
}

.brand-name {
  font-size: var(--text-sm);
  font-weight: 600;
  color: var(--color-text);
  letter-spacing: -0.01em;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.brand-subtitle {
  font-size: 0.6875rem;
  color: var(--color-text-muted);
  /* Keep the brand block to one line each; the full text is in the title attribute */
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.sidebar-nav {
  display: flex;
  flex-direction: column;
  gap: var(--space-5);
  padding: var(--space-4) 0 var(--space-6);
}

.sidebar-group {
  display: flex;
  flex-direction: column;
  gap: 2px;
}

.sidebar-heading {
  margin: 0 var(--space-5) var(--space-1);
  font-size: 0.6875rem;
  font-weight: 600;
  letter-spacing: 0.06em;
  text-transform: uppercase;
  color: var(--color-text-subtle);
}

.sidebar-link {
  display: flex;
  align-items: center;
  gap: var(--space-3);
  height: 38px;
  padding: 0 var(--space-3);
  margin: 0 var(--space-3);
  border-radius: var(--radius-md);
  color: var(--color-text-muted);
  font-size: var(--text-sm);
  font-weight: 500;
  text-decoration: none;
  transition: background-color 0.15s ease, color 0.15s ease;
}

.sidebar-link:hover {
  background: var(--color-surface-muted);
  color: var(--color-text);
}

.sidebar-link.active {
  background: var(--color-accent-soft);
  color: var(--color-accent);
}

.sidebar-link:focus-visible {
  outline: 2px solid var(--color-accent);
  outline-offset: 2px;
}

.sidebar-icon {
  width: 20px;
  height: 20px;
  flex-shrink: 0;
  fill: none;
  stroke: currentColor;
  stroke-width: 1.75;
  stroke-linecap: round;
  stroke-linejoin: round;
}

.sidebar-label {
  white-space: nowrap;
}

.sidebar-footer {
  margin-top: auto;
  flex-shrink: 0;
  padding: var(--space-3);
  border-top: 1px solid var(--color-border);
}

.collapse-toggle {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 36px;
  height: 36px;
  margin-left: auto;
  background: transparent;
  border: 1px solid var(--color-border);
  border-radius: var(--radius-md);
  color: var(--color-text-secondary);
  cursor: pointer;
}

.collapse-toggle:hover {
  background: var(--color-surface-muted);
  color: var(--color-text);
}

.collapse-toggle:focus-visible {
  outline: 2px solid var(--color-accent);
  outline-offset: 2px;
}

/* Icon rail. Scoped to >768px so the off-canvas drawer never inherits it and
   always shows full labels, whatever the stored preference is. */
@media (min-width: 769px) {
  /* Visually hidden (not display:none) so labels and headings keep their accessible names */
  .sidebar.collapsed .sidebar-label,
  .sidebar.collapsed .brand-text,
  .sidebar.collapsed .sidebar-heading {
    position: absolute;
    width: 1px;
    height: 1px;
    margin: 0;
    overflow: hidden;
    clip: rect(0 0 0 0);
    white-space: nowrap;
  }

  .sidebar.collapsed .sidebar-brand {
    justify-content: center;
    padding: 0;
  }

  .sidebar.collapsed .sidebar-nav {
    gap: 0;
  }

  /* A thin divider takes the place of the group headings */
  .sidebar.collapsed .sidebar-group + .sidebar-group {
    margin-top: var(--space-3);
    padding-top: var(--space-3);
    border-top: 1px solid var(--color-border);
  }

  .sidebar.collapsed .sidebar-link {
    justify-content: center;
    padding: 0;
  }

  .sidebar.collapsed .collapse-toggle {
    margin: 0 auto;
  }
}

/* Off-canvas drawer */
@media (max-width: 768px) {
  .sidebar {
    position: fixed;
    inset: 0 auto 0 0;
    width: var(--sidebar-width);
    max-width: 85vw;
    transform: translateX(-100%);
    /* visibility flips after the slide-out finishes, so closed links can't take keyboard focus */
    visibility: hidden;
    transition: transform 0.2s ease, visibility 0s linear 0.2s;
  }

  .sidebar.open {
    transform: translateX(0);
    visibility: visible;
    box-shadow: var(--shadow-lg);
    transition: transform 0.2s ease, visibility 0s;
  }

  /* The drawer is always full width; collapsing is a desktop-only concept */
  .sidebar-footer {
    display: none;
  }
}

@media (prefers-reduced-motion: reduce) {
  .sidebar,
  .sidebar.open {
    transition: none;
  }
}
</style>
