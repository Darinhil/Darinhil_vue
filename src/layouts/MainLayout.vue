<script setup>
import Navbar from '@/components/ui/Navbar.vue'
</script>
<template>
  <div class="main-layout">
    <Navbar />
    <main class="main-layout__content"><RouterView /></main>
    <footer class="main-layout__footer"><p>© 2026 Vue Practice App</p></footer>
  </div>
</template>
<style scoped>
.main-layout__content { max-width: 960px; margin: 0 auto; padding: 2rem 1rem; }
.main-layout__footer { text-align: center; padding: 1rem; color: #6b7280; border-top: 1px solid #e5e7eb; }
</style>