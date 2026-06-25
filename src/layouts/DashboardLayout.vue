<script setup>
import Sidebar from '@/components/ui/Sidebar.vue'
</script>
<template>
  <div class="dashboard-layout">
    <Sidebar />
    <div class="dashboard-layout__main">
      <header class="dashboard-layout__topbar"><h2>Dashboard</h2></header>
      <section class="dashboard-layout__content"><RouterView /></section>
    </div>
  </div>
</template>
<style scoped>
.dashboard-layout { display: flex; min-height: 100vh; }
.dashboard-layout__main { flex: 1; display: flex; flex-direction: column; }
.dashboard-layout__topbar { padding: 1rem 1.5rem; border-bottom: 1px solid #e5e7eb; background: #fff; }
.dashboard-layout__content { padding: 1.5rem; background: #f9fafb; flex: 1; }
@media (max-width: 640px) { .dashboard-layout { flex-direction: column; } }
</style>