<template>
  <div class="filters-bar">
    <div class="filters-container">
      <div class="filters-grid">
        <div class="filter-group">
          <label id="filter-period-label" for="filter-period">{{ t('filters.timePeriod') }}</label>
          <BaseSelect id="filter-period" v-model="selectedPeriod" :options="periodOptions" aria-labelledby="filter-period-label" />
        </div>

        <div class="filter-group">
          <label id="filter-location-label" for="filter-location">{{ t('filters.location') }}</label>
          <BaseSelect id="filter-location" v-model="selectedLocation" :options="locationOptions" aria-labelledby="filter-location-label" />
        </div>

        <div class="filter-group">
          <label id="filter-category-label" for="filter-category">{{ t('filters.category') }}</label>
          <BaseSelect id="filter-category" v-model="selectedCategory" :options="categoryOptions" aria-labelledby="filter-category-label" />
        </div>

        <div class="filter-group">
          <label id="filter-status-label" for="filter-status">{{ t('filters.orderStatus') }}</label>
          <BaseSelect id="filter-status" v-model="selectedStatus" :options="statusOptions" aria-labelledby="filter-status-label" />
        </div>
      </div>

      <button
        class="reset-filters-btn"
        @click="resetFilters"
        :disabled="!hasActiveFilters"
        :title="t('filters.resetAll')" :aria-label="t('filters.resetAll')"
      >
        <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 20 20" fill="currentColor">
          <path fill-rule="evenodd" d="M4 2a1 1 0 011 1v2.101a7.002 7.002 0 0111.601 2.566 1 1 0 11-1.885.666A5.002 5.002 0 005.999 7H9a1 1 0 010 2H4a1 1 0 01-1-1V3a1 1 0 011-1zm.008 9.057a1 1 0 011.276.61A5.002 5.002 0 0014.001 13H11a1 1 0 110-2h5a1 1 0 011 1v5a1 1 0 11-2 0v-2.101a7.002 7.002 0 01-11.601-2.566 1 1 0 01.61-1.276z" clip-rule="evenodd" />
        </svg>
      </button>
    </div>
  </div>
</template>

<script>
import { useFilters } from '../composables/useFilters'
import { computed } from 'vue'
import { useI18n } from '../composables/useI18n'
import BaseSelect from './BaseSelect.vue'

export default {
  name: 'FilterBar',
  components: { BaseSelect },
  setup() {
    const {
      selectedPeriod,
      selectedLocation,
      selectedCategory,
      selectedStatus,
      hasActiveFilters,
      resetFilters
    } = useFilters()

    const { t } = useI18n()

    const months = ['january', 'february', 'march', 'april', 'may', 'june', 'july', 'august', 'september', 'october', 'november', 'december']

    const periodOptions = computed(() => [
      { value: 'all', label: t('filters.allMonths') },
      ...months.map((m, i) => ({ value: `2025-${String(i + 1).padStart(2, '0')}`, label: t(`months.${m}`) }))
    ])

    const locationOptions = computed(() => [
      { value: 'all', label: t('filters.all') },
      { value: 'San Francisco', label: t('warehouses.sanFrancisco') },
      { value: 'London', label: t('warehouses.london') },
      { value: 'Tokyo', label: t('warehouses.tokyo') }
    ])

    const categoryOptions = computed(() => [
      { value: 'all', label: t('filters.all') },
      { value: 'circuit boards', label: t('categories.circuitBoards') },
      { value: 'sensors', label: t('categories.sensors') },
      { value: 'actuators', label: t('categories.actuators') },
      { value: 'controllers', label: t('categories.controllers') },
      { value: 'power supplies', label: t('categories.powerSupplies') }
    ])

    const statusOptions = computed(() => [
      { value: 'all', label: t('filters.all') },
      { value: 'delivered', label: t('status.delivered') },
      { value: 'shipped', label: t('status.shipped') },
      { value: 'processing', label: t('status.processing') },
      { value: 'backordered', label: t('status.backordered') }
    ])

    return {
      t,
      periodOptions,
      locationOptions,
      categoryOptions,
      statusOptions,
      selectedPeriod,
      selectedLocation,
      selectedCategory,
      selectedStatus,
      hasActiveFilters,
      resetFilters
    }
  }
}
</script>

<style scoped>
/* Reads as part of the page chrome: a white strip directly under the top bar */
.filters-bar {
  background: var(--color-surface);
  border-bottom: 1px solid var(--color-border);
  padding: var(--space-3) 0;
  position: sticky;
  top: var(--topbar-height);
  z-index: var(--z-filterbar);
}

.filters-container {
  max-width: var(--content-max-width);
  margin: 0 auto;
  padding: 0 var(--content-padding);
  display: flex;
  align-items: center;
  gap: var(--space-4);
}

.filters-grid {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: var(--space-3) var(--space-5);
  flex: 1;
  min-width: 0;
}

.filter-group {
  display: flex;
  align-items: center;
  gap: var(--space-2);
}

.filter-group label {
  font-size: var(--text-xs);
  font-weight: 500;
  color: var(--color-text-muted);
  white-space: nowrap;
}

.reset-filters-btn {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 34px;
  height: 34px;
  background: var(--color-surface);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-md);
  color: var(--color-text-muted);
  cursor: pointer;
  transition: all 0.15s;
  flex-shrink: 0;
}

.reset-filters-btn:hover:not(:disabled) {
  background: var(--color-surface-muted);
  border-color: var(--color-border-strong);
  color: var(--color-text);
}

.reset-filters-btn:focus-visible {
  outline: 2px solid var(--color-accent);
  outline-offset: 2px;
}

.reset-filters-btn:disabled {
  opacity: 0.3;
  cursor: not-allowed;
}

.reset-filters-btn svg {
  width: 18px;
  height: 18px;
}

/* Next to the icon rail there is not enough width for inline labels, so stack
   each label above its select; this keeps all four filters on a single row. */
@media (max-width: 1280px) {
  .filter-group {
    flex-direction: column;
    align-items: stretch;
    gap: var(--space-1);
  }

  .filters-container {
    align-items: flex-end;
  }

  .filters-grid {
    align-items: flex-end;
  }
}

/* Phones: a 2x2 grid. Not sticky - four filters would otherwise eat a large
   part of a small viewport. */
@media (max-width: 768px) {
  .filters-bar {
    position: static;
  }

  .filters-grid {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: var(--space-3);
  }

  .filter-group {
    min-width: 0;
  }
}
</style>
