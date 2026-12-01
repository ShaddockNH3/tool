<script setup lang="ts">
import { Toolbox } from 'lucide-vue-next'

withDefaults(defineProps<{ size?: number }>(), { size: 22 })
</script>

<template>
  <Toolbox :size="size" :stroke-width="2" class="brand-mark" aria-hidden="true" />
</template>

<style scoped>
.brand-mark {
  display: block;
  flex: none;
  color: var(--primary);
}
</style>
