<script setup lang="ts">
/**
 * Thermostat Widget
 *
 * HMI-style setpoint entry for user variables (manual/constant), based on the
 * Variable Input widget. Each variable gets a fixed-height row with an always-
 * visible value box and large stacked up/down buttons that step by 1.0.
 *
 * - Arrow press: writes value +/- 1.0 immediately (keeps fractions: 55.5 -> 56.5)
 * - Typed value: written on Enter or when the box loses focus; Escape reverts
 */
import { ref, computed, onMounted, onUnmounted } from 'vue'
import { usePlayground } from '../composables/usePlayground'
import type { WidgetStyle, UserVariable } from '../types'

const props = defineProps<{
  widgetId: string
  label?: string
  variableId?: string       // Specific variable to show (single mode)
  variableIds?: string[]    // Multiple variables to show (list mode)
  style?: WidgetStyle
}>()

const STEP = 1.0
const PENDING_HOLD_MS = 2000   // how long to trust our own write over a stale echo

// Shared user-variable store (fed by useMqtt from variables/config + variables/values)
const playground = usePlayground()

const containerStyle = computed(() => {
  const s: Record<string, string> = {}
  if (props.style?.backgroundColor && props.style.backgroundColor !== 'transparent') {
    s.backgroundColor = props.style.backgroundColor
  }
  return s
})

const displayVariables = computed(() => {
  const all = playground.variablesList.value
  if (props.variableId) return all.filter(v => v.id === props.variableId)
  if (props.variableIds?.length) return all.filter(v => props.variableIds!.includes(v.id))
  return all.filter(v => v.variableType === 'manual' || v.variableType === 'constant')
})

const displayLabel = computed(() => props.label || 'Thermostat')

// ---- editing state -------------------------------------------------------
const focusedId = ref<string | null>(null)
const drafts = ref<Record<string, string>>({})
// Value we just wrote, shown until the backend echoes it (avoids flicker and
// lets rapid arrow presses build on each other instead of on a stale value).
const pending = ref<Record<string, number>>({})
const pendingTimers: Record<string, ReturnType<typeof setTimeout>> = {}

function formatNumber(value: number | undefined): string {
  if (typeof value !== 'number' || !Number.isFinite(value)) return '--'
  const s = parseFloat(value.toFixed(3)).toString()
  return s.includes('.') ? s : `${s}.0`
}

function currentValue(v: UserVariable): number | undefined {
  const p = pending.value[v.id]
  if (p !== undefined) return p   // our write, until the hold timer expires
  return typeof v.value === 'number' ? v.value : undefined
}

function shownText(v: UserVariable): string {
  if (focusedId.value === v.id) return drafts.value[v.id] ?? ''
  return formatNumber(currentValue(v))
}

function writeValue(id: string, value: number) {
  const rounded = Math.round(value * 1e6) / 1e6
  playground.setVariableValue(id, rounded)
  pending.value[id] = rounded
  if (pendingTimers[id]) clearTimeout(pendingTimers[id])
  pendingTimers[id] = setTimeout(() => {
    delete pending.value[id]
    delete pendingTimers[id]
  }, PENDING_HOLD_MS)
}

// ---- typed entry ---------------------------------------------------------
function onFocus(v: UserVariable) {
  focusedId.value = v.id
  const cur = currentValue(v)
  drafts.value[v.id] = cur === undefined ? '' : formatNumber(cur)
}

function onInput(v: UserVariable, event: Event) {
  drafts.value[v.id] = (event.target as HTMLInputElement).value
}

function commitDraft(v: UserVariable) {
  const num = parseFloat(drafts.value[v.id] ?? '')
  if (Number.isFinite(num) && num !== currentValue(v)) {
    writeValue(v.id, num)
  }
}

function onBlur(v: UserVariable) {
  if (focusedId.value === v.id) {
    commitDraft(v)
    focusedId.value = null
  }
}

function onKeydown(v: UserVariable, event: KeyboardEvent) {
  const input = event.target as HTMLInputElement
  if (event.key === 'Enter') {
    input.blur()   // blur commits
  } else if (event.key === 'Escape') {
    focusedId.value = null   // drop the draft so blur doesn't commit it
    input.blur()
  }
}

// ---- arrows --------------------------------------------------------------
function step(v: UserVariable, direction: 1 | -1) {
  // If the box had focus, its blur already committed the typed value (blur
  // fires before click), so currentValue() includes it.
  const base = currentValue(v) ?? 0
  writeValue(v.id, base + direction * STEP)
}

onMounted(() => {
  if (playground.variablesList.value.length === 0) playground.refreshVariables()
})

onUnmounted(() => {
  for (const t of Object.values(pendingTimers)) clearTimeout(t)
})
</script>

<template>
  <div class="thermostat-widget" :style="containerStyle">
    <div class="header">
      <span class="title">{{ displayLabel }}</span>
      <span class="count">({{ displayVariables.length }})</span>
    </div>

    <div class="rows" v-if="displayVariables.length > 0">
      <div v-for="v in displayVariables" :key="v.id" class="row" :class="{ focused: focusedId === v.id }">
        <div class="value-block">
          <div class="var-label">
            <span class="var-name">{{ v.displayName || v.name }}</span>
            <span v-if="v.units" class="var-units">{{ v.units }}</span>
          </div>
          <input
            class="value-input no-drag"
            type="text"
            inputmode="decimal"
            :value="shownText(v)"
            :title="`Type a value, then Enter or click away. Arrows step by ${STEP.toFixed(1)}.`"
            @focus="onFocus(v)"
            @input="onInput(v, $event)"
            @blur="onBlur(v)"
            @keydown="onKeydown(v, $event)"
          />
        </div>

        <div class="arrows">
          <button class="arrow up no-drag" type="button" :title="`+${STEP.toFixed(1)}`" @click="step(v, 1)">
            <svg viewBox="0 0 24 12" preserveAspectRatio="none" aria-hidden="true">
              <polyline points="3,10 12,2 21,10" vector-effect="non-scaling-stroke" />
            </svg>
          </button>
          <button class="arrow down no-drag" type="button" :title="`-${STEP.toFixed(1)}`" @click="step(v, -1)">
            <svg viewBox="0 0 24 12" preserveAspectRatio="none" aria-hidden="true">
              <polyline points="3,2 12,10 21,2" vector-effect="non-scaling-stroke" />
            </svg>
          </button>
        </div>
      </div>
    </div>

    <div v-else class="empty-state">
      <span>No variables configured</span>
      <span class="hint">Add manual/constant variables in Variables tab</span>
    </div>
  </div>
</template>

<style scoped>
.thermostat-widget {
  display: flex;
  flex-direction: column;
  height: 100%;
  padding: 8px;
  background: var(--bg-widget);
  border-radius: 4px;
  border: 1px solid var(--border-color);
  overflow: hidden;
}

.header {
  display: flex;
  align-items: center;
  gap: 6px;
  margin-bottom: 8px;
  padding-bottom: 6px;
  border-bottom: 1px solid var(--border-color);
}

.title {
  font-size: 0.75rem;
  font-weight: 600;
  color: #9ca3af;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.count {
  font-size: 0.65rem;
  color: #6b7280;
}

.rows {
  flex: 1;
  overflow-y: auto;
  display: flex;
  flex-direction: column;
  gap: 6px;
}

/* Fixed row height: vertical size stays constant, only width scales */
.row {
  flex: 0 0 70px;
  height: 70px;
  display: flex;
  align-items: stretch;
  gap: 6px;
  padding: 6px 6px 6px 10px;
  background: rgba(255, 255, 255, 0.03);
  border: 1px solid transparent;
  border-radius: 4px;
  box-sizing: border-box;
}

.row.focused {
  background: rgba(59, 130, 246, 0.1);
  border-color: rgba(59, 130, 246, 0.3);
}

.value-block {
  flex: 1;
  min-width: 0;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
}

.var-label {
  display: flex;
  align-items: baseline;
  gap: 6px;
  min-width: 0;
}

.var-name {
  font-size: 0.8rem;
  color: #e5e7eb;
  font-weight: 500;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.var-units {
  font-size: 0.7rem;
  color: #6b7280;
}

.value-input {
  width: 100%;
  min-width: 0;
  height: 34px;
  box-sizing: border-box;
  padding: 0 8px;
  background: #1f2937;
  border: 1px solid var(--border-color);
  border-radius: 4px;
  color: var(--color-accent-light);
  font-size: 1.25rem;
  font-weight: 600;
  font-family: 'JetBrains Mono', monospace;
  text-align: right;
}

.value-input:focus {
  outline: none;
  border-color: var(--color-accent-light);
  box-shadow: 0 0 0 2px rgba(59, 130, 246, 0.2);
  color: var(--text-primary);
}

/* Stacked arrows: width scales with the widget, height fixed by the row */
.arrows {
  flex: 0 0 26%;
  min-width: 40px;
  max-width: 160px;
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.arrow {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 0;
  background: #374151;
  border: 1px solid #4b5563;
  border-radius: 4px;
  color: #e5e7eb;
  cursor: pointer;
  transition: background 0.12s;
}

.arrow:hover {
  background: #4b5563;
}

.arrow:active {
  background: var(--color-accent);
  border-color: var(--color-accent-light);
}

.arrow svg {
  width: 60%;
  height: 55%;
  fill: none;
  stroke: currentColor;
  stroke-width: 3;
  stroke-linecap: round;
  stroke-linejoin: round;
}

.empty-state {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 4px;
  color: #6b7280;
  font-size: 0.75rem;
}

.empty-state .hint {
  font-size: 0.65rem;
  color: #4b5563;
}
</style>
