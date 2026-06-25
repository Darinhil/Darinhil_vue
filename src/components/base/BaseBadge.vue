<script setup>
defineProps({ variant: { type: String, default: 'success' } })
</script>
<template>
  <span class="base-badge" :class="`base-badge--${variant}`"><slot /></span>
</template>
<style scoped>
.base-badge { display: inline-block; padding: 0.25rem 0.5rem; font-size: 0.75rem; font-weight: 600; border-radius: 4px; text-transform: uppercase; }
.base-badge--success { background-color: #d1fae5; color: #065f46; }
.base-badge--warning { background-color: #fef3c7; color: #92400e; }
.base-badge--danger  { background-color: #fee2e2; color: #991b1b; }
</style>