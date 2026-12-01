<script setup lang="ts">
import { computed, ref } from 'vue'
import { ArrowDownUp, Trash2, Copy, Check } from 'lucide-vue-next'
import ToolShell from '../components/ToolShell.vue'
import { UiButton, UiCard, UiChip, UiCodeOutput, UiSelect, UiTextarea } from '../components/ui'
import type { SelectOption } from '../components/ui'
import type { ToolAction } from '../utils/action'
import { useToolProcessor } from '../composables/useToolProcessor'
import { useCopyFeedback } from '../composables/useCopyFeedback'
import { convertBase } from '../utils/base'

const baseOptions: SelectOption[] = Array.from({ length: 35 }, (_, index) => ({
  label: `${index + 2} 进制`,
  value: index + 2,
}))
const quickBases = [2, 8, 10, 16, 36]

const fromBase = ref(10)
const toBase = ref(16)
const { copied, copy } = useCopyFeedback()

const { input, output, error } = useToolProcessor<string, string>({
  initial: '123456789012345678901234567890',
  process: (text) => convertBase(text, fromBase.value, toBase.value),
  extra: [fromBase, toBase],
})

function setFrom(value: string | number) {
  fromBase.value = Number(value) || 10
}

function setTo(value: string | number) {
  toBase.value = Number(value) || 10
}

function swap() {
  const previousFrom = fromBase.value
  fromBase.value = toBase.value
  toBase.value = previousFrom
  if (!error.value && output.value !== undefined) {
    input.value = output.value
  }
}

const actions = computed<ToolAction[]>(() => [
  {
    label: '清空',
    icon: Trash2,
    disabled: !input.value,
    run: () => { input.value = '' },
  },
  {
    label: '复制结果',
    activeLabel: '已复制',
    icon: Copy,
    activeIcon: Check,
    active: copied.value,
    primary: true,
    disabled: !output.value,
    run: () => { void copy(output.value ?? '') },
  },
])
</script>

<template>
  <ToolShell :actions="actions" :error="error">
    <UiCard title="输入" :meta="`${fromBase} 进制`">
      <template #header-extra>
        <div class="base-select-box">
          <UiSelect
            :model-value="fromBase"
            :options="baseOptions"
            aria-label="选择源进制"
            @update:model-value="setFrom"
          />
        </div>
      </template>
      <UiTextarea
        v-model="input"
        mono
        compact
        :rows="2"
        placeholder="输入待转换数字…"
      />
    </UiCard>

    <div class="base-swap">
      <UiButton variant="regular" circle aria-label="交换进制与数值" title="交换进制与数值" @click="swap">
        <template #icon><ArrowDownUp :size="16" /></template>
      </UiButton>
    </div>

    <UiCard title="输出" :meta="`${toBase} 进制`">
      <template #header-extra>
        <div class="base-select-box">
          <UiSelect
            :model-value="toBase"
            :options="baseOptions"
            aria-label="选择目标进制"
            @update:model-value="setTo"
          />
        </div>
      </template>
      <UiCodeOutput :value="output" compact accent placeholder="转换结果将显示在这里" />

      <div class="chips">
        <UiChip
          v-for="base in quickBases"
          :key="base"
          shape="rectangle"
          :active="toBase === base"
          @click="setTo(base)"
        >
          {{ base }} 进制
        </UiChip>
      </div>
    </UiCard>
  </ToolShell>
</template>

<style scoped>
.base-select-box {
  width: 124px;
}

.base-swap {
  display: flex;
  justify-content: center;
  margin: -2px 0;
}
</style>
