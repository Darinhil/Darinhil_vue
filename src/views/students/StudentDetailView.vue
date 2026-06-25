<script setup>
import { computed } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { STUDENTS } from '@/constants/students.js'
const route = useRoute()
const router = useRouter()
const student = computed(() => STUDENTS.find((s) => s.id === Number(route.params.id)))
</script>
<template>
  <div v-if="student">
    <button @click="router.back()" class="back-link">← Back to list</button>
    <h1>{{ student.name }}</h1>
    <p>Grade: {{ student.grade }}</p>
    <p>Email: {{ student.email }}</p>
  </div>
  <div v-else><p>Student not found.</p></div>
</template>
<style scoped>
.back-link { background: none; border: none; color: var(--color-primary); cursor: pointer; font-size: 1rem; padding: 0; margin-bottom: 1rem; }
</style>