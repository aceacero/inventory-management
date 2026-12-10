<template>
  <aside :id="id" class="sidebar" :class="{ open }">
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
    open: { type: Boolean, default: false }
  },
  emits: ['navigate'],
  setup() {
    const { t } = useI18n()
    // Array.from keeps multi-byte characters (e.g. Japanese) intact
    const brandInitial = computed(() => Array.from(t('nav.companyName'))[0] || '')
    return { t, groups: NAV_GROUPS, brandInitial }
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

/* Icon rail: labels, brand text and headings stay readable by screen readers only */
@media (max-width: 1280px) {
  .sidebar-label,
  .brand-text,
  .sidebar-heading {
    position: absolute;
    width: 1px;
    height: 1px;
    margin: 0;
    overflow: hidden;
    clip: rect(0 0 0 0);
    white-space: nowrap;
  }

  .sidebar-brand {
    justify-content: center;
    padding: 0;
  }

  .sidebar-nav {
    gap: 0;
  }

  /* A thin divider takes the place of the group headings */
  .sidebar-group + .sidebar-group {
    margin-top: var(--space-3);
    padding-top: var(--space-3);
    border-top: 1px solid var(--color-border);
  }

  .sidebar-link {
    justify-content: center;
    padding: 0;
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

  /* Restore labels and headings inside the drawer */
  .sidebar .sidebar-label,
  .sidebar .brand-text,
  .sidebar .sidebar-heading {
    position: static;
    width: auto;
    height: auto;
    clip: auto;
    overflow: visible;
  }

  .sidebar .brand-text {
    overflow: hidden;
    /* the rail rule above sets nowrap; undo it so the subtitle can wrap in the drawer */
    white-space: normal;
  }

  .sidebar .sidebar-heading {
    margin: 0 var(--space-5) var(--space-1);
  }

  .sidebar .sidebar-brand {
    justify-content: flex-start;
    padding: 0 var(--space-5);
  }

  .sidebar .sidebar-nav {
    gap: var(--space-5);
  }

  .sidebar .sidebar-group + .sidebar-group {
    margin-top: 0;
    padding-top: 0;
    border-top: none;
  }

  .sidebar .sidebar-link {
    justify-content: flex-start;
    padding: 0 var(--space-3);
  }
}

@media (prefers-reduced-motion: reduce) {
  .sidebar,
  .sidebar.open {
    transition: none;
  }
}
</style>
