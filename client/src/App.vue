<template>
  <div class="app-shell" :class="{ 'is-collapsed': collapsed }">
    <AppSidebar
      id="app-sidebar"
      :open="sidebarOpen"
      :collapsed="collapsed"
      @navigate="sidebarOpen = false"
      @toggle-collapse="toggleCollapsed"
    />
    <!-- Dims the page behind the mobile drawer; only rendered while it is open -->
    <div
      v-if="sidebarOpen"
      class="sidebar-backdrop"
      aria-hidden="true"
      @click="sidebarOpen = false"
    ></div>

    <div class="app-main">
      <header class="topbar">
        <button
          ref="menuButton"
          type="button"
          class="menu-button"
          :aria-label="t('nav.toggleMenu')"
          aria-controls="app-sidebar"
          :aria-expanded="sidebarOpen ? 'true' : 'false'"
          @click="sidebarOpen = !sidebarOpen"
        >
          <svg viewBox="0 0 24 24" aria-hidden="true">
            <path d="M4 6h16M4 12h16M4 18h16" />
          </svg>
        </button>
        <span class="topbar-brand">{{ t('nav.companyName') }}</span>
        <div class="topbar-actions">
          <LanguageSwitcher />
          <ProfileMenu
            @show-profile-details="showProfileDetails = true"
            @show-tasks="showTasks = true"
          />
        </div>
      </header>
      <FilterBar />
      <main class="main-content">
        <router-view />
      </main>
    </div>

    <ProfileDetailsModal
      :is-open="showProfileDetails"
      @close="showProfileDetails = false"
    />

    <TasksModal
      :is-open="showTasks"
      :tasks="tasks"
      @close="showTasks = false"
      @add-task="addTask"
      @delete-task="deleteTask"
      @toggle-task="toggleTask"
    />
  </div>
</template>

<script>
import { ref, watch, onMounted, onUnmounted, nextTick, computed } from 'vue'
import { useRoute } from 'vue-router'
import { api } from './api'
import { useAuth } from './composables/useAuth'
import { useI18n } from './composables/useI18n'
import FilterBar from './components/FilterBar.vue'
import ProfileMenu from './components/ProfileMenu.vue'
import ProfileDetailsModal from './components/ProfileDetailsModal.vue'
import TasksModal from './components/TasksModal.vue'
import LanguageSwitcher from './components/LanguageSwitcher.vue'
import AppSidebar from './components/AppSidebar.vue'

export default {
  name: 'App',
  components: {
    FilterBar,
    ProfileMenu,
    ProfileDetailsModal,
    TasksModal,
    LanguageSwitcher,
    AppSidebar
  },
  setup() {
    const { currentUser } = useAuth()
    const { t } = useI18n()
    const showProfileDetails = ref(false)
    const showTasks = ref(false)
    const apiTasks = ref([])

    // Merge mock tasks from currentUser with API tasks
    const tasks = computed(() => {
      return [...currentUser.value.tasks, ...apiTasks.value]
    })

    const loadTasks = async () => {
      try {
        apiTasks.value = await api.getTasks()
      } catch (err) {
        console.error('Failed to load tasks:', err)
      }
    }

    const addTask = async (taskData) => {
      try {
        const newTask = await api.createTask(taskData)
        // Add new task to the beginning of the array
        apiTasks.value.unshift(newTask)
      } catch (err) {
        console.error('Failed to add task:', err)
      }
    }

    const deleteTask = async (taskId) => {
      try {
        // Check if it's a mock task (from currentUser)
        const isMockTask = currentUser.value.tasks.some(t => t.id === taskId)

        if (isMockTask) {
          // Remove from mock tasks
          const index = currentUser.value.tasks.findIndex(t => t.id === taskId)
          if (index !== -1) {
            currentUser.value.tasks.splice(index, 1)
          }
        } else {
          // Remove from API tasks
          await api.deleteTask(taskId)
          apiTasks.value = apiTasks.value.filter(t => t.id !== taskId)
        }
      } catch (err) {
        console.error('Failed to delete task:', err)
      }
    }

    const toggleTask = async (taskId) => {
      try {
        // Check if it's a mock task (from currentUser)
        const mockTask = currentUser.value.tasks.find(t => t.id === taskId)

        if (mockTask) {
          // Toggle mock task status
          mockTask.status = mockTask.status === 'pending' ? 'completed' : 'pending'
        } else {
          // Toggle API task
          const updatedTask = await api.toggleTask(taskId)
          const index = apiTasks.value.findIndex(t => t.id === taskId)
          if (index !== -1) {
            apiTasks.value[index] = updatedTask
          }
        }
      } catch (err) {
        console.error('Failed to toggle task:', err)
      }
    }

    // --- Mobile drawer ---
    const sidebarOpen = ref(false)
    const menuButton = ref(null)
    const route = useRoute()

    // Close the drawer on any navigation so mobile users land on the new page
    watch(() => route.fullPath, () => { sidebarOpen.value = false })

    // Lock body scroll only while the drawer is open
    watch(sidebarOpen, (open, wasOpen) => {
      document.body.style.overflow = open ? 'hidden' : ''
      // Hand focus back to the toggle when the drawer closes (Esc, backdrop, link)
      if (wasOpen && !open) nextTick(() => menuButton.value && menuButton.value.focus({ preventScroll: true }))
    })

    const onKeydown = (e) => {
      if (e.key === 'Escape' && sidebarOpen.value) sidebarOpen.value = false
    }

    // The drawer only exists at <=768px. If the window grows past that while it is
    // open, close it so the body scroll lock is released and no backdrop lingers.
    const desktopQuery = window.matchMedia('(min-width: 769px)')
    const onViewportChange = (e) => {
      if (e.matches) sidebarOpen.value = false
    }

    // --- Collapsible sidebar (icon rail, >768px) ---
    const COLLAPSE_KEY = 'sidebar-collapsed'
    // Storage can throw (blocked cookies, private mode); the app must work without it
    const readPref = () => {
      try {
        const v = localStorage.getItem(COLLAPSE_KEY)
        return v === 'true' ? true : v === 'false' ? false : null
      } catch (e) {
        return null
      }
    }
    // null = user never toggled, so the screen-size default applies
    const userPref = ref(readPref())
    const wideQuery = window.matchMedia('(min-width: 1281px)')
    const isWide = ref(wideQuery.matches)
    const onWideChange = (e) => { isWide.value = e.matches }
    const collapsed = computed(() => (userPref.value === null ? !isWide.value : userPref.value))

    const toggleCollapsed = () => {
      userPref.value = !collapsed.value
      try {
        localStorage.setItem(COLLAPSE_KEY, String(userPref.value))
      } catch (e) {
        // Choice still applies for this session
      }
    }

    onMounted(() => {
      loadTasks()
      wideQuery.addEventListener('change', onWideChange)
      window.addEventListener('keydown', onKeydown)
      desktopQuery.addEventListener('change', onViewportChange)
    })

    onUnmounted(() => {
      window.removeEventListener('keydown', onKeydown)
      desktopQuery.removeEventListener('change', onViewportChange)
      wideQuery.removeEventListener('change', onWideChange)
      document.body.style.overflow = ''
    })

    return {
      t,
      sidebarOpen,
      collapsed,
      toggleCollapsed,
      menuButton,
      showProfileDetails,
      showTasks,
      tasks,
      addTask,
      deleteTask,
      toggleTask
    }
  }
}
</script>

<style>
/* ==========================================================================
   Design tokens
   ========================================================================== */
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

  /* One gap between cards / tiles everywhere */
  --grid-gap: var(--space-5);
  --card-padding: var(--space-6);

  /* Radii */
  --radius-sm: 6px;
  --radius-md: 8px;
  --radius-lg: 14px;

  /* Shadows: cards have no borders, depth comes from two soft layers */
  --shadow-sm: 0 1px 2px rgba(15, 23, 42, 0.05);
  --shadow-card: 0 1px 2px rgba(15, 23, 42, 0.04), 0 4px 16px rgba(15, 23, 42, 0.06);
  --shadow-card-hover: 0 2px 4px rgba(15, 23, 42, 0.06), 0 8px 24px rgba(15, 23, 42, 0.1);
  --shadow-lg: 0 12px 32px rgba(15, 23, 42, 0.14);

  /* Typography */
  --font-sans: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
  --text-xs: 0.75rem;
  --text-sm: 0.875rem;
  --text-base: 0.9375rem;
  --text-lg: 1.0625rem;
  --text-xl: 1.375rem;
  --text-2xl: 1.75rem;

  /* Neutrals (slate) */
  --color-bg: #f5f7fb;
  --color-surface: #ffffff;
  --color-surface-muted: #f1f5f9;
  --color-border: #e2e8f0;
  --color-border-strong: #cbd5e1;
  --color-text: #0f172a;
  --color-text-body: #334155;
  --color-text-secondary: #475569;
  --color-text-muted: #64748b;
  --color-text-subtle: #94a3b8;

  /* Accent */
  --color-accent: #2563eb;
  --color-accent-hover: #1d4ed8;
  --color-accent-soft: #eff6ff;

  /* Status (existing hues) */
  --color-success: #059669;
  --color-warning: #ea580c;
  --color-danger: #dc2626;
  --color-info: #2563eb;

  /* Layout */
  --sidebar-width: 248px;
  --sidebar-collapsed-width: 72px;
  --topbar-height: 60px;
  --content-max-width: 1440px;
  --content-padding: var(--space-8);

  /* Stacking: topbar sits above the sticky filter bar so its dropdowns are never covered;
     the drawer sits above the topbar; modals (z-index 1000/2000) sit above everything. */
  --z-filterbar: 90;
  --z-topbar: 150;
  --z-backdrop: 190;
  --z-sidebar: 200;
}

@media (max-width: 768px) {
  :root {
    --card-padding: var(--space-4);
    --content-padding: var(--space-4);
    --grid-gap: var(--space-4);
  }
}

/* ==========================================================================
   Base
   ========================================================================== */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: var(--font-sans);
  background: var(--color-bg);
  color: var(--color-text);
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

/* ==========================================================================
   App shell: sidebar | main column
   ========================================================================== */
.app-shell {
  display: grid;
  grid-template-columns: var(--sidebar-width) minmax(0, 1fr);
  min-height: 100vh;
  transition: grid-template-columns 0.2s ease;
}

.app-main {
  /* min-width: 0 lets wide children (tables, charts) scroll inside instead of stretching the page */
  min-width: 0;
  display: flex;
  flex-direction: column;
}

.topbar {
  position: sticky;
  top: 0;
  z-index: var(--z-topbar);
  display: flex;
  align-items: center;
  gap: var(--space-4);
  height: var(--topbar-height);
  padding: 0 var(--content-padding);
  background: var(--color-surface);
  border-bottom: 1px solid var(--color-border);
}

.topbar-actions {
  display: flex;
  align-items: center;
  gap: var(--space-3);
  margin-left: auto;
}

.topbar-brand,
.menu-button {
  display: none;
}

.menu-button {
  align-items: center;
  justify-content: center;
  width: 36px;
  height: 36px;
  flex-shrink: 0;
  background: transparent;
  border: 1px solid var(--color-border);
  border-radius: var(--radius-md);
  color: var(--color-text-secondary);
  cursor: pointer;
}

.menu-button:hover {
  background: var(--color-surface-muted);
  color: var(--color-text);
}

.menu-button:focus-visible {
  outline: 2px solid var(--color-accent);
  outline-offset: 2px;
}

.menu-button svg {
  width: 20px;
  height: 20px;
  fill: none;
  stroke: currentColor;
  stroke-width: 1.75;
  stroke-linecap: round;
}

.topbar-brand {
  font-size: var(--text-sm);
  font-weight: 600;
  color: var(--color-text);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
  min-width: 0;
}

.main-content {
  flex: 1;
  width: 100%;
  max-width: var(--content-max-width);
  margin: 0 auto;
  padding: var(--space-6) var(--content-padding) var(--space-8);
}

.sidebar-backdrop {
  position: fixed;
  inset: 0;
  z-index: var(--z-backdrop);
  background: rgba(15, 23, 42, 0.4);
}

/* Icon rail: driven by state (default by width, overridable by the user), not a bare media query */
@media (min-width: 769px) {
  .app-shell.is-collapsed {
    grid-template-columns: var(--sidebar-collapsed-width) minmax(0, 1fr);
  }
}

@media (prefers-reduced-motion: reduce) {
  .app-shell {
    transition: none;
  }
}

/* Off-canvas drawer */
@media (max-width: 768px) {
  .app-shell {
    grid-template-columns: minmax(0, 1fr);
  }

  .menu-button {
    display: inline-flex;
  }

  .topbar-brand {
    display: block;
  }

  .topbar {
    gap: var(--space-3);
  }

  .main-content {
    padding-top: var(--space-4);
    padding-bottom: var(--space-6);
  }
}

/* Very narrow phones: collapse the language and profile buttons to icon/avatar only.
   Clipped (not display:none) so the buttons keep their accessible names. */
@media (max-width: 480px) {
  .topbar-actions .language-label,
  .topbar-actions .profile-name {
    position: absolute;
    width: 1px;
    height: 1px;
    overflow: hidden;
    clip: rect(0 0 0 0);
    white-space: nowrap;
  }
}

/* ==========================================================================
   Page header
   ========================================================================== */
.page-header {
  margin-bottom: var(--space-6);
}

.page-header h2 {
  font-size: var(--text-2xl);
  font-weight: 700;
  color: var(--color-text);
  margin-bottom: var(--space-1);
  letter-spacing: -0.025em;
}

.page-header p {
  color: var(--color-text-muted);
  font-size: var(--text-base);
}

@media (max-width: 768px) {
  .page-header h2 {
    font-size: var(--text-xl);
  }
}

/* ==========================================================================
   Stat / KPI tiles
   ========================================================================== */
.stats-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 220px), 1fr));
  gap: var(--grid-gap);
  margin-bottom: var(--grid-gap);
}

.stat-card {
  background: var(--color-surface);
  padding: var(--card-padding);
  border-radius: var(--radius-lg);
  box-shadow: var(--shadow-card);
}

.stat-label {
  color: var(--color-text-muted);
  font-size: var(--text-sm);
  font-weight: 500;
  margin-bottom: var(--space-2);
}

.stat-value {
  font-size: var(--text-2xl);
  font-weight: 700;
  color: var(--color-text);
  letter-spacing: -0.025em;
  line-height: 1.15;
}

.stat-card.warning .stat-value {
  color: var(--color-warning);
}

.stat-card.success .stat-value {
  color: var(--color-success);
}

.stat-card.danger .stat-value {
  color: var(--color-danger);
}

.stat-card.info .stat-value {
  color: var(--color-info);
}

/* ==========================================================================
   Cards
   ========================================================================== */
.card {
  background: var(--color-surface);
  border-radius: var(--radius-lg);
  padding: var(--card-padding);
  box-shadow: var(--shadow-card);
  margin-bottom: var(--grid-gap);
}

/* Shared header pattern: title (+ optional .card-subtitle) on the left, actions on the right */
.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: var(--space-3) var(--space-4);
  margin-bottom: var(--space-4);
}

.card-title {
  font-size: var(--text-lg);
  font-weight: 600;
  color: var(--color-text);
  letter-spacing: -0.01em;
}

.card-subtitle {
  margin-top: var(--space-1);
  font-size: var(--text-sm);
  color: var(--color-text-muted);
}

.table-container {
  overflow-x: auto;
}

/* ==========================================================================
   Tables: no outer border, light row dividers, muted uppercase header
   ========================================================================== */
table {
  width: 100%;
  border-collapse: collapse;
}

thead {
  background: transparent;
}

th {
  text-align: left;
  padding: var(--space-2) var(--space-3);
  font-weight: 600;
  color: var(--color-text-muted);
  font-size: var(--text-xs);
  text-transform: uppercase;
  letter-spacing: 0.05em;
  border-bottom: 1px solid var(--color-border);
}

td {
  padding: var(--space-3);
  border-top: 1px solid var(--color-surface-muted);
  color: var(--color-text-body);
  font-size: var(--text-sm);
}

/* IDs, key figures and badges stay on one line; .table-container scrolls sideways when space runs out */
td strong,
.badge {
  white-space: nowrap;
}

tbody tr:first-child td {
  border-top: none;
}

tbody tr {
  transition: background-color 0.15s ease;
}

tbody tr:hover {
  background: #f8fafc;
}

/* ==========================================================================
   Badges (status colors unchanged)
   ========================================================================== */
.badge {
  display: inline-block;
  padding: 0.313rem 0.75rem;
  border-radius: var(--radius-sm);
  font-size: var(--text-xs);
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.025em;
}

.badge.success {
  background: #d1fae5;
  color: #065f46;
}

.badge.warning {
  background: #fed7aa;
  color: #92400e;
}

.badge.danger {
  background: #fecaca;
  color: #991b1b;
}

.badge.info {
  background: #dbeafe;
  color: #1e40af;
}

.badge.increasing {
  background: #d1fae5;
  color: #065f46;
}

.badge.decreasing {
  background: #fecaca;
  color: #991b1b;
}

.badge.stable {
  background: #e0e7ff;
  color: #3730a3;
}

.badge.high {
  background: #fecaca;
  color: #991b1b;
}

.badge.medium {
  background: #fed7aa;
  color: #92400e;
}

.badge.low {
  background: #dbeafe;
  color: #1e40af;
}

.loading {
  text-align: center;
  padding: var(--space-12);
  color: var(--color-text-muted);
  font-size: var(--text-base);
}

.error {
  background: #fef2f2;
  border: 1px solid #fecaca;
  color: #991b1b;
  padding: var(--space-4);
  border-radius: var(--radius-md);
  margin: var(--space-4) 0;
  font-size: var(--text-base);
}
</style>
