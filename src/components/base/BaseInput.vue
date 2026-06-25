<script setup>
defineProps({
  modelValue: { type: [String, Number], default: '' },
  label:      { type: String, default: '' },
  type:       { type: String, default: 'text' }
})
const emit = defineEmits(['update:modelValue'])
</script>
<template>
  <label class="base-input">
    <span v-if="label" class="base-input__label">{{ label }}</span>
    <input class="base-input__field" :type="type" :value="modelValue" @input="emit('update:modelValue', $event.target.value)" />
  </label>
</template>
<style scoped>
.base-input { display: block; margin-bottom: 1rem; }
.base-input__label { display: block; font-size: 0.85rem; margin-bottom: 0.3rem; color: #374151; }
.base-input__field { width: 100%; padding: 0.55rem 0.7rem; border: 1px solid #d1d5db; border-radius: var(--radius); box-sizing: border-box; }
</style>