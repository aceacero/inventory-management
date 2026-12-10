<script>
let uidCounter = 0
</script>

<script setup>
import { ref, computed, watch, nextTick, onBeforeUnmount } from 'vue'

const props = defineProps({
  modelValue: { type: [String, Number], default: '' },
  // [{ value, label }]
  options: { type: Array, required: true },
  id: { type: String, default: '' },
  ariaLabel: { type: String, default: '' },
  ariaLabelledby: { type: String, default: '' }
})

const emit = defineEmits(['update:modelValue'])

// Unique per instance so aria-controls / option ids never collide
const uid = `base-select-${++uidCounter}`
const listboxId = `${uid}-listbox`
const optionId = (i) => `${uid}-option-${i}`

const triggerRef = ref(null)
const panelRef = ref(null)
const isOpen = ref(false)
const activeIndex = ref(-1)
const panelStyle = ref({})

const selectedIndex = computed(() => props.options.findIndex(o => o.value === props.modelValue))
const selectedLabel = computed(() => {
  const opt = props.options[selectedIndex.value]
  return opt ? opt.label : ''
})
const activeDescendant = computed(() => (isOpen.value && activeIndex.value >= 0 ? optionId(activeIndex.value) : undefined))

const PANEL_MAX_HEIGHT = 280
const GAP = 4
const VIEWPORT_MARGIN = 8

// The panel is teleported to <body> with fixed positioning: the tasks modal body
// scrolls (overflow-y: auto) and would clip an absolutely positioned popup.
const updatePosition = () => {
  const trigger = triggerRef.value
  if (!trigger) return
  const rect = trigger.getBoundingClientRect()
  const panelHeight = Math.min(panelRef.value ? panelRef.value.scrollHeight : PANEL_MAX_HEIGHT, PANEL_MAX_HEIGHT)
  const panelWidth = panelRef.value ? panelRef.value.offsetWidth : rect.width

  const spaceBelow = window.innerHeight - rect.bottom - GAP - VIEWPORT_MARGIN
  const spaceAbove = rect.top - GAP - VIEWPORT_MARGIN
  const placeAbove = spaceBelow < panelHeight && spaceAbove > spaceBelow

  // Keep the panel inside the viewport horizontally (matters at phone widths)
  const maxLeft = window.innerWidth - panelWidth - VIEWPORT_MARGIN
  const left = Math.max(VIEWPORT_MARGIN, Math.min(rect.left, maxLeft))

  const style = {
    left: `${left}px`,
    minWidth: `${rect.width}px`,
    maxHeight: `${Math.max(120, Math.min(PANEL_MAX_HEIGHT, placeAbove ? spaceAbove : spaceBelow))}px`
  }
  if (placeAbove) {
    style.bottom = `${window.innerHeight - rect.top + GAP}px`
  } else {
    style.top = `${rect.bottom + GAP}px`
  }
  panelStyle.value = style
}

const scrollActiveIntoView = () => {
  const el = panelRef.value && panelRef.value.querySelector(`#${optionId(activeIndex.value)}`)
  if (el) el.scrollIntoView({ block: 'nearest' })
}

// Scrolling inside the panel itself must not reposition it (capture phase sees those too)
const onScroll = (e) => {
  if (panelRef.value && e.target instanceof Node && panelRef.value.contains(e.target)) return
  updatePosition()
}

const onDocumentPointerDown = (e) => {
  if (triggerRef.value && triggerRef.value.contains(e.target)) return
  if (panelRef.value && panelRef.value.contains(e.target)) return
  close()
}

// Listeners exist only while the panel is open
const addListeners = () => {
  document.addEventListener('mousedown', onDocumentPointerDown)
  window.addEventListener('resize', updatePosition)
  window.addEventListener('scroll', onScroll, true)
}
const removeListeners = () => {
  document.removeEventListener('mousedown', onDocumentPointerDown)
  window.removeEventListener('resize', updatePosition)
  window.removeEventListener('scroll', onScroll, true)
}

const open = async (index) => {
  if (isOpen.value || !props.options.length) return
  isOpen.value = true
  activeIndex.value = index ?? (selectedIndex.value >= 0 ? selectedIndex.value : 0)
  addListeners()
  await nextTick()
  updatePosition()
  scrollActiveIntoView()
}

const close = (returnFocus = false) => {
  if (!isOpen.value) return
  isOpen.value = false
  removeListeners()
  if (returnFocus && triggerRef.value) triggerRef.value.focus()
}

const choose = (index) => {
  const opt = props.options[index]
  if (!opt) return
  emit('update:modelValue', opt.value)
  close(true)
}

const moveActive = (next) => {
  const last = props.options.length - 1
  activeIndex.value = Math.max(0, Math.min(last, next))
  nextTick(scrollActiveIntoView)
}

// Type-ahead like a native select: keystrokes within 500ms build a prefix; repeating one
// letter cycles through the options starting with it. When closed it selects directly
// (starting from the selected option) instead of opening the panel.
const TYPE_AHEAD_RESET_MS = 500
let typeBuffer = ''
let typeTimer = null

const typeAhead = (char) => {
  const n = props.options.length
  if (!n) return
  clearTimeout(typeTimer)
  typeTimer = setTimeout(() => { typeBuffer = '' }, TYPE_AHEAD_RESET_MS)
  typeBuffer += char.toLowerCase()

  const cycling = [...typeBuffer].every(c => c === typeBuffer[0])
  const needle = cycling ? typeBuffer[0] : typeBuffer
  const from = isOpen.value ? activeIndex.value : selectedIndex.value
  // A single letter (or a run of the same letter) moves to the NEXT match; a longer prefix
  // may keep the current option if it still matches.
  const firstStep = cycling ? 1 : 0
  for (let step = firstStep; step < firstStep + n; step++) {
    const i = (from + step + n) % n
    if (String(props.options[i].label).toLowerCase().startsWith(needle)) {
      if (isOpen.value) moveActive(i)
      else emit('update:modelValue', props.options[i].value)
      return
    }
  }
}

const onTriggerClick = () => (isOpen.value ? close() : open())

const onKeydown = (e) => {
  const key = e.key
  if (!isOpen.value) {
    if (key === 'ArrowDown' || key === 'ArrowUp' || key === 'Enter' || key === ' ') {
      e.preventDefault()
      open()
    } else if (key.length === 1 && !e.ctrlKey && !e.metaKey && !e.altKey) {
      typeAhead(key)
    }
    return
  }
  switch (key) {
    case 'ArrowDown': e.preventDefault(); moveActive(activeIndex.value + 1); break
    case 'ArrowUp': e.preventDefault(); moveActive(activeIndex.value - 1); break
    case 'Home': e.preventDefault(); moveActive(0); break
    case 'End': e.preventDefault(); moveActive(props.options.length - 1); break
    case 'Enter':
    case ' ':
      e.preventDefault()
      choose(activeIndex.value)
      break
    case 'Escape':
      // Stop the Esc reaching the App drawer's window keydown listener, which would
      // otherwise close the drawer along with the dropdown
      e.preventDefault()
      e.stopPropagation()
      close(true)
      break
    case 'Tab':
      close()
      break
    default:
      if (key.length === 1 && !e.ctrlKey && !e.metaKey && !e.altKey) typeAhead(key)
  }
}

watch(() => props.options, (opts) => {
  if (!isOpen.value) return
  if (!opts.length) {
    close()
    return
  }
  // Options can shrink while open (e.g. locale or filter change); keep the active index valid
  activeIndex.value = Math.min(activeIndex.value, opts.length - 1)
  nextTick(updatePosition)
})

onBeforeUnmount(() => {
  removeListeners()
  clearTimeout(typeTimer)
})
</script>

<template>
  <div class="base-select">
    <button
      :id="id || undefined"
      ref="triggerRef"
      type="button"
      class="base-select-trigger"
      aria-haspopup="listbox"
      :aria-expanded="isOpen ? 'true' : 'false'"
      :aria-controls="isOpen ? listboxId : undefined"
      :aria-label="ariaLabel || undefined"
      :aria-labelledby="ariaLabelledby || undefined"
      :aria-activedescendant="activeDescendant"
      @click="onTriggerClick"
      @keydown="onKeydown"
    >
      <span class="base-select-value">{{ selectedLabel }}</span>
      <svg class="base-select-chevron" :class="{ open: isOpen }" viewBox="0 0 20 20" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
        <path d="M5 7.5l5 5 5-5" />
      </svg>
    </button>

    <Teleport to="body">
      <ul
        v-if="isOpen"
        :id="listboxId"
        ref="panelRef"
        class="base-select-panel"
        role="listbox"
        tabindex="-1"
        :aria-label="ariaLabel || undefined"
        :aria-labelledby="ariaLabelledby || undefined"
        :style="panelStyle"
      >
        <li
          v-for="(opt, i) in options"
          :id="optionId(i)"
          :key="opt.value"
          role="option"
          class="base-select-option"
          :class="{ active: i === activeIndex, selected: opt.value === modelValue }"
          :aria-selected="opt.value === modelValue ? 'true' : 'false'"
          @mouseenter="activeIndex = i"
          @click="choose(i)"
        >
          <span class="base-select-option-label">{{ opt.label }}</span>
          <svg v-if="opt.value === modelValue" class="base-select-check" viewBox="0 0 20 20" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <path d="M4.5 10.5l3.5 3.5 7.5-8" />
          </svg>
        </li>
      </ul>
    </Teleport>
  </div>
</template>

<style scoped>
.base-select {
  position: relative;
  display: inline-block;
  min-width: 0;
}

.base-select-trigger {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: var(--space-2);
  width: 100%;
  height: 34px;
  min-width: 140px;
  padding: 0 var(--space-3);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-md);
  background: var(--color-surface);
  color: var(--color-text);
  font-family: inherit;
  font-size: var(--text-sm);
  font-weight: 500;
  text-align: left;
  cursor: pointer;
  transition: border-color 0.15s, box-shadow 0.15s;
}

.base-select-trigger:hover {
  border-color: var(--color-border-strong);
}

.base-select-trigger:focus-visible,
.base-select-trigger[aria-expanded='true'] {
  outline: none;
  border-color: var(--color-accent);
  box-shadow: 0 0 0 3px rgba(37, 99, 235, 0.15);
}

.base-select-value {
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.base-select-chevron {
  width: 16px;
  height: 16px;
  flex-shrink: 0;
  color: var(--color-text-muted);
  transition: transform 0.15s;
}

.base-select-chevron.open {
  transform: rotate(180deg);
}

@media (max-width: 768px) {
  .base-select {
    display: block;
  }

  .base-select-trigger {
    min-width: 0;
  }
}
</style>

<!-- The panel is teleported to body, so scoped styles do not apply; use a prefixed global block. -->
<style>
.base-select-panel {
  position: fixed;
  /* Above modals (z-index 1000/2000) as well as the sticky filter bar */
  z-index: 3000;
  margin: 0;
  padding: 4px;
  list-style: none;
  overflow-y: auto;
  background: var(--color-surface);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-md);
  box-shadow: var(--shadow-lg);
  font-family: var(--font-sans);
  font-size: var(--text-sm);
  color: var(--color-text);
  outline: none;
}

.base-select-option {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: var(--space-3);
  min-height: 34px;
  padding: 0 var(--space-3);
  border-radius: var(--radius-sm);
  cursor: pointer;
  white-space: nowrap;
}

.base-select-option.active {
  background: var(--color-surface-muted);
}

.base-select-option.selected {
  color: var(--color-accent);
  font-weight: 600;
}

.base-select-check {
  width: 14px;
  height: 14px;
  flex-shrink: 0;
}
</style>
