<script setup>
const props = defineProps({
  variant: { type: String, default: 'primary' },
  disabled: { type: Boolean, default: false },
  loading: { type: Boolean, default: false }
})
const emit = defineEmits(['click'])
function handleClick(event) {
  if (props.disabled || props.loading) return
  emit('click', event)
}
</script>
<template>
  <button class="base-btn" :class="`base-btn--${props.variant}`" :disabled="props.disabled || props.loading" @click="handleClick">
    <span v-if="props.loading">Loading...</span>
    <slot v-else>Button</slot>
  </button>
</template>
<style scoped>
.base-btn { border: none; border-radius: var(--radius); padding: 0.6rem 1.1rem; font-size: 0.95rem; cursor: pointer; width: 100%; margin-top: 0.5rem; }
.base-btn:disabled { opacity: 0.5; cursor: not-allowed; }
.base-btn--primary   { background: var(--color-primary); color: #fff; }
.base-btn--secondary { background: #e5e7eb; color: #111827; }
.base-btn--danger    { background: var(--color-danger); color: #fff; }
</style>