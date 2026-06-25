<script setup>
defineProps({ show: { type: Boolean, default: false } })
const emit = defineEmits(['close'])
</script>
<template>
  <div v-if="show" class="modal" @click.self="emit('close')">
    <div class="modal__panel">
      <button class="modal__close" @click="emit('close')">✕</button>
      <slot />
    </div>
  </div>
</template>
<style scoped>
.modal { position: fixed; inset: 0; background: rgba(0, 0, 0, 0.5); display: flex; align-items: center; justify-content: center; z-index: 50; }
.modal__panel { background: #fff; border-radius: 12px; padding: 1.5rem; max-width: 420px; width: 90%; position: relative; }
.modal__close { position: absolute; top: 0.5rem; right: 0.5rem; border: none; background: none; cursor: pointer; font-size: 1.1rem; }
</style>