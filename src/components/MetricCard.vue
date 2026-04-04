<script setup lang="ts">
defineProps<{
  label: string
  value: string
  change: number | null
}>()
</script>

<template>
  <v-card variant="tonal" rounded="lg" class="pa-4">
    <div class="text-caption text-medium-emphasis mb-1">{{ label }}</div>
    <div class="text-h5 font-weight-bold">{{ value }}</div>
    <div v-if="change !== null" class="text-caption mt-1">
      <v-icon
        :icon="change >= 0 ? 'mdi-arrow-up' : 'mdi-arrow-down'"
        :color="change >= 0 ? 'success' : 'error'"
        size="small"
      />
      <span :class="change >= 0 ? 'text-success' : 'text-error'">
        {{ Math.abs(change).toFixed(1) }}%
      </span>
      <span class="text-medium-emphasis"> vs prev month</span>
    </div>
  </v-card>
</template>
