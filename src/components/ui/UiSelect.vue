<script setup lang="ts">
import { computed, nextTick, onMounted, onUnmounted, ref, watch } from 'vue'
import { Check, ChevronDown } from 'lucide-vue-next'

export interface SelectOption {
  label: string
  value: string | number
}

const props = withDefaults(
  defineProps<{
    modelValue: string | number
    options: SelectOption[]
    ariaLabel?: string
  }>(),
  {
    ariaLabel: '选择选项',
  },
)

const emit = defineEmits<{
  'update:modelValue': [value: string | number]
}>()

const rootRef = ref<HTMLElement | null>(null)
const listRef = ref<HTMLElement | null>(null)
const open = ref(false)
const dropUp = ref(false)
const highlightedIndex = ref(-1)

const selectedIndex = computed(() =>
  props.options.findIndex((opt) => String(opt.value) === String(props.modelValue)),
)

const selectedLabel = computed(
  () => props.options[selectedIndex.value]?.label ?? String(props.modelValue),
)

function updatePlacement() {
  const el = rootRef.value
  if (!el) return
  const rect = el.getBoundingClientRect()
  const spaceBelow = window.innerHeight - rect.bottom
  dropUp.value = spaceBelow < 248 && rect.top > 248
}

function scrollHighlightedIntoView() {
  const list = listRef.value
  if (!list || highlightedIndex.value < 0) return
  const item = list.children[highlightedIndex.value] as HTMLElement | undefined
  item?.scrollIntoView({ block: 'nearest' })
}

async function openMenu() {
  updatePlacement()
  open.value = true
  highlightedIndex.value = selectedIndex.value >= 0 ? selectedIndex.value : 0
  await nextTick()
  scrollHighlightedIntoView()
}

function closeMenu() {
  open.value = false
}

function toggleMenu() {
  if (open.value) {
    closeMenu()
  } else {
    void openMenu()
  }
}

function selectOption(opt: SelectOption) {
  emit('update:modelValue', opt.value)
  closeMenu()
}

function moveHighlight(delta: number) {
  const total = props.options.length
  if (!total) return
  if (highlightedIndex.value < 0) {
    highlightedIndex.value = 0
  } else {
    highlightedIndex.value = (highlightedIndex.value + delta + total) % total
  }
  scrollHighlightedIntoView()
}

function handleKeydown(event: KeyboardEvent) {
  if (!open.value) {
    if (event.key === 'ArrowDown' || event.key === 'ArrowUp' || event.key === 'Enter' || event.key === ' ') {
      event.preventDefault()
      void openMenu()
    }
    return
  }

  switch (event.key) {
    case 'Escape':
      event.preventDefault()
      closeMenu()
      break
    case 'ArrowDown':
      event.preventDefault()
      moveHighlight(1)
      break
    case 'ArrowUp':
      event.preventDefault()
      moveHighlight(-1)
      break
    case 'Home':
      event.preventDefault()
      highlightedIndex.value = 0
      scrollHighlightedIntoView()
      break
    case 'End':
      event.preventDefault()
      highlightedIndex.value = props.options.length - 1
      scrollHighlightedIntoView()
      break
    case 'Enter':
    case ' ': {
      event.preventDefault()
      const opt = props.options[highlightedIndex.value]
      if (opt) selectOption(opt)
      break
    }
    case 'Tab':
      closeMenu()
      break
  }
}

function handlePointerDown(event: PointerEvent) {
  if (!open.value) return
  if (rootRef.value && !rootRef.value.contains(event.target as Node)) {
    closeMenu()
  }
}

watch(
  () => props.options,
  () => {
    if (highlightedIndex.value >= props.options.length) {
      highlightedIndex.value = props.options.length - 1
    }
  },
)

onMounted(() => {
  document.addEventListener('pointerdown', handlePointerDown)
})

onUnmounted(() => {
  document.removeEventListener('pointerdown', handlePointerDown)
})
</script>

<template>
  <div ref="rootRef" class="ui-select" @keydown="handleKeydown">
    <button
      type="button"
      class="ui-select-trigger"
      :class="{ 'is-open': open }"
      :aria-label="ariaLabel"
      :aria-expanded="open"
      aria-haspopup="listbox"
      @click="toggleMenu"
    >
      <span class="ui-select-value">{{ selectedLabel }}</span>
      <ChevronDown :size="16" class="ui-select-arrow" :class="{ 'is-open': open }" />
    </button>

    <Transition name="select-pop">
      <div
        v-if="open"
        ref="listRef"
        role="listbox"
        :aria-label="ariaLabel"
        class="ui-select-menu"
        :class="{ 'is-up': dropUp }"
      >
        <button
          v-for="(opt, index) in options"
          :key="opt.value"
          type="button"
          role="option"
          :aria-selected="String(opt.value) === String(modelValue)"
          class="ui-select-option"
          :class="{
            'is-selected': String(opt.value) === String(modelValue),
            'is-highlighted': index === highlightedIndex,
          }"
          @mouseenter="highlightedIndex = index"
          @click="selectOption(opt)"
        >
          <span>{{ opt.label }}</span>
          <Check v-if="String(opt.value) === String(modelValue)" :size="15" class="ui-select-check" />
        </button>
      </div>
    </Transition>
  </div>
</template>

<style scoped>
.ui-select {
  position: relative;
  width: 100%;
}

.ui-select-trigger {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  width: 100%;
  height: 38px;
  padding: 0 12px;
  border: 1px solid transparent;
  border-radius: var(--radius-md);
  background: var(--muted);
  color: var(--deep-text);
  font-family: inherit;
  font-size: 14px;
  font-weight: 500;
  cursor: pointer;
  text-align: left;
  transition: border-color var(--duration-fast) var(--ease-standard),
    background-color var(--duration-fast) var(--ease-standard);
}

.ui-select-trigger:hover {
  background: var(--muted-hover);
}

.ui-select-trigger.is-open {
  border-color: var(--primary);
  background: var(--card-bg);
}

.ui-select-value {
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.ui-select-arrow {
  flex: none;
  color: var(--content-meta);
  transition: transform var(--duration-fast) var(--ease-standard);
}

.ui-select-arrow.is-open {
  transform: rotate(180deg);
}

.ui-select-menu {
  position: absolute;
  left: 0;
  right: 0;
  top: calc(100% + 6px);
  z-index: 30;
  max-height: 240px;
  overflow-y: auto;
  padding: 4px;
  display: flex;
  flex-direction: column;
  gap: 2px;
  background: var(--card-bg);
  border: 1px solid var(--line-divider);
  border-radius: var(--radius-md);
  box-shadow: 0 10px 28px rgba(0, 0, 0, 0.12);
}

.ui-select-menu.is-up {
  top: auto;
  bottom: calc(100% + 6px);
}

:root.dark .ui-select-menu {
  box-shadow: 0 12px 32px rgba(0, 0, 0, 0.45);
}

.ui-select-option {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  width: 100%;
  padding: 8px 10px;
  border: none;
  border-radius: var(--radius-sm);
  background: transparent;
  color: var(--deep-text);
  font-family: inherit;
  font-size: 14px;
  font-weight: 400;
  text-align: left;
  cursor: pointer;
  transition: background-color var(--duration-fast) var(--ease-standard),
    color var(--duration-fast) var(--ease-standard);
}

.ui-select-option.is-highlighted:not(.is-selected) {
  background: var(--muted);
}

.ui-select-option.is-selected {
  background: var(--btn-regular-bg);
  color: var(--btn-content);
  font-weight: 600;
}

.ui-select-check {
  flex: none;
}

.select-pop-enter-active,
.select-pop-leave-active {
  transition: opacity var(--duration-fast) var(--ease-standard),
    transform var(--duration-fast) var(--ease-standard);
}

.select-pop-enter-from,
.select-pop-leave-to {
  opacity: 0;
  transform: translateY(-4px);
}

.ui-select-menu.is-up.select-pop-enter-from,
.ui-select-menu.is-up.select-pop-leave-to {
  transform: translateY(4px);
}
</style>
