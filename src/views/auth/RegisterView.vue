<script setup>
import BaseInput from '@/components/base/BaseInput.vue'
import BaseButton from '@/components/base/BaseButton.vue'
import { ref } from 'vue'
const name = ref('')
const email = ref('')
</script>
<template>
  <div>
    <h2>Register</h2>
    <BaseInput v-model="name" label="Full name" />
    <BaseInput v-model="email" label="Email" type="email" />
    <BaseButton>Create account</BaseButton>
    <p class="auth-switch">Have an account? <RouterLink :to="{ name: 'login' }">Login</RouterLink></p>
  </div>
</template>
<style scoped>
.auth-switch { margin-top: 1rem; font-size: 0.9rem; }
</style>