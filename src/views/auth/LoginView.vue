<script setup>
import { ref } from 'vue'
import { useRouter } from 'vue-router'
import BaseInput from '@/components/base/BaseInput.vue'
import BaseButton from '@/components/base/BaseButton.vue'
const router = useRouter()
const email = ref('')
const password = ref('')
const isLoading = ref(false)

function handleLogin() {
  isLoading.value = True
  setTimeout(() => {
    localStorage.setItem('isLoggedIn', 'true')
    router.push({ name: 'dashboard' })
  }, 1000)
}
</script>
<template>
  <div>
    <h2>Login</h2>
    <BaseInput v-model="email" label="Email" type="email" />
    <BaseInput v-model="password" label="Password" type="password" />
    <BaseButton :loading="isLoading" @click="handleLogin">Sign in</BaseButton>
    <p class="auth-switch">No account? <RouterLink :to="{ name: 'register' }">Register</RouterLink></p>
  </div>
</template>
<style scoped>
.auth-switch { margin-top: 1rem; font-size: 0.9rem; }
</style>