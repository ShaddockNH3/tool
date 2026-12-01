<script setup lang="ts">
import { computed, onMounted, onUnmounted, ref, watch } from 'vue'
import { Calendar, ChevronLeft, ChevronRight, ChevronsLeft, ChevronsRight } from 'lucide-vue-next'
import { parseISODate, todayISO } from '../../utils/dateDiff'

const WEEKDAY_HEADERS = ['日', '一', '二', '三', '四', '五', '六']

const props = defineProps<{
  modelValue: string
}>()

const emit = defineEmits<{
  'update:modelValue': [value: string]
}>()

const rootRef = ref<HTMLElement | null>(null)
const open = ref(false)
const dropUp = ref(false)
const draft = ref(props.modelValue)

const viewYear = ref(2026)
const viewMonth = ref(1)

const today = computed(() => todayISO())

function syncCalendarMonth(iso: string) {
  try {
    const parsed = parseISODate(iso)
    viewYear.value = parsed.year
    viewMonth.value = parsed.month
  } catch {
    const now = parseISODate(today.value)
    viewYear.value = now.year
    viewMonth.value = now.month
  }
}

syncCalendarMonth(props.modelValue)

watch(
  () => props.modelValue,
  (val) => {
    draft.value = val
    syncCalendarMonth(val)
  },
)

function toISO(year: number, month: number, day: number): string {
  return `${String(year).padStart(4, '0')}-${String(month).padStart(2, '0')}-${String(day).padStart(2, '0')}`
}

interface DayCell {
  iso: string
  day: number
  outside: boolean
}

const cells = computed<DayCell[]>(() => {
  const year = viewYear.value
  const month = viewMonth.value
  const firstDay = new Date(Date.UTC(year, month - 1, 1)).getUTCDay()
  const daysInMonth = new Date(Date.UTC(year, month, 0)).getUTCDate()
  const prevMonthDate = new Date(Date.UTC(year, month - 1, 0))
  const prevYear = prevMonthDate.getUTCFullYear()
  const prevMonth = prevMonthDate.getUTCMonth() + 1
  const prevDays = prevMonthDate.getUTCDate()

  const list: DayCell[] = []
  for (let i = firstDay - 1; i >= 0; i -= 1) {
    const day = prevDays - i
    list.push({ iso: toISO(prevYear, prevMonth, day), day, outside: true })
  }
  for (let day = 1; day <= daysInMonth; day += 1) {
    list.push({ iso: toISO(year, month, day), day, outside: false })
  }
  const nextMonthDate = new Date(Date.UTC(year, month, 1))
  const nextYear = nextMonthDate.getUTCFullYear()
  const nextMonth = nextMonthDate.getUTCMonth() + 1
  let nextDay = 1
  while (list.length < 42) {
    list.push({ iso: toISO(nextYear, nextMonth, nextDay), day: nextDay, outside: true })
    nextDay += 1
  }
  return list
})

function shiftMonth(delta: number) {
  let y = viewYear.value
  let m = viewMonth.value + delta
  while (m < 1) {
    m += 12
    y -= 1
  }
  while (m > 12) {
    m -= 12
    y += 1
  }
  if (y < 1 || y > 9999) return
  viewYear.value = y
  viewMonth.value = m
}

function shiftYear(delta: number) {
  const next = viewYear.value + delta
  if (next >= 1 && next <= 9999) {
    viewYear.value = next
  }
}

function updatePlacement() {
  const el = rootRef.value
  if (!el) return
  const rect = el.getBoundingClientRect()
  dropUp.value = window.innerHeight - rect.bottom < 320 && rect.top > 320
}

function toggleCalendar() {
  if (open.value) {
    open.value = false
    return
  }
  syncCalendarMonth(props.modelValue)
  updatePlacement()
  open.value = true
}

function pickDate(iso: string) {
  draft.value = iso
  emit('update:modelValue', iso)
  open.value = false
}

function handleTextInput(event: Event) {
  const value = (event.target as HTMLInputElement).value
  draft.value = value
  try {
    parseISODate(value)
    emit('update:modelValue', value.trim())
  } catch {
    // 用户输入过程中暂不覆盖合法日期，失焦时恢复或保留
  }
}

function handleBlur() {
  try {
    parseISODate(draft.value)
  } catch {
    draft.value = props.modelValue
  }
}

function handleKeydown(event: KeyboardEvent) {
  if (event.key === 'Escape' && open.value) {
    event.preventDefault()
    open.value = false
  }
}

function handlePointerDown(event: PointerEvent) {
  if (!open.value) return
  if (rootRef.value && !rootRef.value.contains(event.target as Node)) {
    open.value = false
  }
}

onMounted(() => {
  document.addEventListener('pointerdown', handlePointerDown)
})

onUnmounted(() => {
  document.removeEventListener('pointerdown', handlePointerDown)
})
</script>

<template>
  <div ref="rootRef" class="ui-date" @keydown="handleKeydown">
    <div class="ui-date-wrap" :class="{ 'is-open': open }">
      <input
        type="text"
        inputmode="numeric"
        maxlength="10"
        placeholder="YYYY-MM-DD"
        aria-label="输入日期 YYYY-MM-DD"
        :value="draft"
        class="ui-date-input"
        @input="handleTextInput"
        @blur="handleBlur"
      />
      <button
        type="button"
        class="ui-date-btn"
        aria-label="打开日历选择"
        :aria-expanded="open"
        @click="toggleCalendar"
      >
        <Calendar :size="16" />
      </button>
    </div>

    <Transition name="date-pop">
      <div v-if="open" class="ui-date-popover" :class="{ 'is-up': dropUp }" role="dialog" aria-label="日历">
        <div class="ui-cal-head">
          <div class="ui-cal-nav">
            <button type="button" class="ui-cal-nav-btn" aria-label="上一年" @click="shiftYear(-1)">
              <ChevronsLeft :size="15" />
            </button>
            <button type="button" class="ui-cal-nav-btn" aria-label="上一月" @click="shiftMonth(-1)">
              <ChevronLeft :size="15" />
            </button>
          </div>
          <span class="ui-cal-title">{{ viewYear }} 年 {{ viewMonth }} 月</span>
          <div class="ui-cal-nav">
            <button type="button" class="ui-cal-nav-btn" aria-label="下一月" @click="shiftMonth(1)">
              <ChevronRight :size="15" />
            </button>
            <button type="button" class="ui-cal-nav-btn" aria-label="下一年" @click="shiftYear(1)">
              <ChevronsRight :size="15" />
            </button>
          </div>
        </div>

        <div class="ui-cal-weekdays">
          <span v-for="w in WEEKDAY_HEADERS" :key="w">{{ w }}</span>
        </div>

        <div class="ui-cal-grid">
          <button
            v-for="cell in cells"
            :key="cell.iso"
            type="button"
            class="ui-cal-day"
            :class="{
              'is-outside': cell.outside,
              'is-today': cell.iso === today,
              'is-selected': cell.iso === modelValue,
            }"
            @click="pickDate(cell.iso)"
          >
            {{ cell.day }}
          </button>
        </div>

        <div class="ui-cal-foot">
          <button type="button" class="ui-cal-today" @click="pickDate(today)">回到今天</button>
        </div>
      </div>
    </Transition>
  </div>
</template>

<style scoped>
.ui-date {
  position: relative;
  width: 100%;
}

.ui-date-wrap {
  display: flex;
  align-items: center;
  height: 38px;
  padding: 0 6px 0 12px;
  gap: 6px;
  border: 1px solid transparent;
  border-radius: var(--radius-md);
  background: var(--muted);
  transition: border-color var(--duration-fast) var(--ease-standard),
    background-color var(--duration-fast) var(--ease-standard);
}

.ui-date-wrap:focus-within,
.ui-date-wrap.is-open {
  border-color: var(--primary);
  background: var(--card-bg);
}

.ui-date-input {
  width: 100%;
  min-width: 0;
  border: none;
  background: transparent;
  color: var(--deep-text);
  font-family: var(--font-mono);
  font-size: 14px;
  outline: none;
}

.ui-date-btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 28px;
  height: 28px;
  flex: none;
  border: none;
  border-radius: var(--radius-sm);
  background: transparent;
  color: var(--content-meta);
  cursor: pointer;
  transition: background-color var(--duration-fast) var(--ease-standard),
    color var(--duration-fast) var(--ease-standard);
}

.ui-date-btn:hover {
  background: var(--btn-plain-bg-hover);
  color: var(--primary);
}

.ui-date-popover {
  position: absolute;
  left: 0;
  top: calc(100% + 6px);
  z-index: 30;
  width: 284px;
  max-width: calc(100vw - 24px);
  padding: 12px;
  background: var(--card-bg);
  border: 1px solid var(--line-divider);
  border-radius: var(--radius-large);
  box-shadow: 0 12px 32px rgba(0, 0, 0, 0.12);
}

.ui-date-popover.is-up {
  top: auto;
  bottom: calc(100% + 6px);
}

:root.dark .ui-date-popover {
  box-shadow: 0 12px 32px rgba(0, 0, 0, 0.45);
}

.ui-cal-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 10px;
}

.ui-cal-nav {
  display: flex;
  align-items: center;
  gap: 2px;
}

.ui-cal-nav-btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 28px;
  height: 28px;
  border: none;
  border-radius: var(--radius-sm);
  background: transparent;
  color: var(--text-2);
  cursor: pointer;
}

.ui-cal-nav-btn:hover {
  background: var(--btn-plain-bg-hover);
  color: var(--deep-text);
}

.ui-cal-title {
  font-size: 14px;
  font-weight: 600;
  color: var(--deep-text);
  font-variant-numeric: tabular-nums;
}

.ui-cal-weekdays {
  display: grid;
  grid-template-columns: repeat(7, 1fr);
  margin-bottom: 4px;
  text-align: center;
  font-size: 12px;
  font-weight: 500;
  color: var(--content-meta);
}

.ui-cal-grid {
  display: grid;
  grid-template-columns: repeat(7, 1fr);
  gap: 2px;
}

.ui-cal-day {
  height: 32px;
  border: 1px solid transparent;
  border-radius: var(--radius-sm);
  background: transparent;
  color: var(--deep-text);
  font-family: inherit;
  font-size: 13px;
  font-variant-numeric: tabular-nums;
  cursor: pointer;
  transition: background-color var(--duration-fast) var(--ease-standard),
    color var(--duration-fast) var(--ease-standard);
}

.ui-cal-day.is-outside {
  color: var(--content-meta);
  opacity: 0.5;
}

.ui-cal-day:hover:not(.is-selected) {
  background: var(--muted);
}

.ui-cal-day.is-today:not(.is-selected) {
  border-color: var(--primary);
  color: var(--primary);
  font-weight: 600;
}

.ui-cal-day.is-selected {
  background: var(--btn-primary-bg);
  color: var(--btn-primary-content);
  border-color: var(--btn-primary-border);
  font-weight: 600;
}

.ui-cal-foot {
  margin-top: 8px;
  padding-top: 8px;
  border-top: 1px solid var(--line-divider);
  display: flex;
  justify-content: flex-end;
}

.ui-cal-today {
  border: none;
  background: transparent;
  color: var(--btn-content);
  font-family: inherit;
  font-size: 13px;
  font-weight: 500;
  padding: 4px 8px;
  border-radius: var(--radius-sm);
  cursor: pointer;
}

.ui-cal-today:hover {
  background: var(--btn-plain-bg-hover);
}

.date-pop-enter-active,
.date-pop-leave-active {
  transition: opacity var(--duration-fast) var(--ease-standard),
    transform var(--duration-fast) var(--ease-standard);
}

.date-pop-enter-from,
.date-pop-leave-to {
  opacity: 0;
  transform: translateY(-4px);
}

.ui-date-popover.is-up.date-pop-enter-from,
.ui-date-popover.is-up.date-pop-leave-to {
  transform: translateY(4px);
}
</style>
