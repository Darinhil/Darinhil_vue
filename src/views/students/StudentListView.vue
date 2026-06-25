<script setup>
import { ref } from 'vue'
import { STUDENTS } from '@/constants/students.js'
import { useToggle } from '@/composables/useToggle.js'
import BaseModal from '@/components/base/BaseModal.vue'
import BaseBadge from '@/components/base/BaseBadge.vue'
import BaseButton from '@/components/base/BaseButton.vue'

const { isOpen, open, close } = useToggle()
const selectedStudent = ref(null)

function quickView(student) {
  selectedStudent.value = student
  open()
}
function getGradeVariant(grade) {
  if (grade === 'A') return 'success'
  if (grade === 'B') return 'warning'
  return 'danger'
}
</script>
<template>
  <div>
    <h1>Students</h1>
    <ul class="student-list">
      <li v-for="student in STUDENTS" :key="student.id" class="student-item">
        <RouterLink :to="{ name: 'student-detail', params: { id: student.id } }">{{ student.name }}</RouterLink>
        <BaseButton variant="secondary" class="quick-view-btn" @click="quickView(student)">Quick View</BaseButton>
      </li>
    </ul>
    <BaseModal :show="isOpen" @close="close">
      <div v-if="selectedStudent">
        <h2>{{ selectedStudent.name }}</h2>
        <hr class="divider" />
        <p><strong>Email:</strong> {{ selectedStudent.email }}</p>
        <p class="grade-row"><strong>Status:</strong> <BaseBadge :variant="getGradeVariant(selectedStudent.grade)">Grade {{ selectedStudent.grade }}</BaseBadge></p>
        <BaseButton variant="primary" @click="close">Close</BaseButton>
      </div>
    </BaseModal>
  </div>
</template>
<style scoped>
.student-list { list-style: none; padding: 0; }
.student-item { display: flex; justify-content: space-between; align-items: center; padding: 0.75rem 0; border-bottom: 1px solid #e5e7eb; }
.quick-view-btn { width: auto; margin-top: 0; font-size: 0.85rem; padding: 0.4rem 0.8rem; }
.divider { margin: 1rem 0; border: 0; border-top: 1px solid #e5e7eb; }
.grade-row { margin: 0.5rem 0 1.5rem 0; }
</style>