<template>
  <div class="base-card">
    <header v-if="$slots.header" class="base-card__header"><slot name="header" /></header>
    <div class="base-card__body"><slot /></div>
  </div>
</template>
<style scoped>
.base-card { background: #fff; border: 1px solid #e5e7eb; border-radius: 12px; overflow: hidden; }
.base-card__header { padding: 0.75rem 1rem; border-bottom: 1px solid #e5e7eb; font-weight: 600; }
.base-card__body { padding: 1rem; }
</style>