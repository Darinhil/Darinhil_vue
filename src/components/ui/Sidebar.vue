<script setup>
import { useRouter } from 'vue-router'
import { DASHBOARD_MENU } from '@/constants/menu.js'
const router = useRouter()
function handleLogout() {
  localStorage.removeItem('isLoggedIn')
  router.replace({ name: 'login' })
}
</script>
<template>
  <aside class="sidebar">
    <div>
      <h3 class="sidebar__title">Menu</h3>
      <nav class="sidebar__nav">
        <RouterLink v-for="item in DASHBOARD_MENU" :key="item.routeName" :to="{ name: item.routeName }" class="sidebar__link">
          {{ item.label }}
        </RouterLink>
      </nav>
    </div>
    <button @click="handleLogout" class="sidebar__logout">Log Out</button>
  </aside>
</template>
<style scoped>
.sidebar { width: 220px; background: #111827; color: #e5e7eb; padding: 1.25rem; display: flex; flex-direction: column; justify-content: space-between; }
.sidebar__title { font-size: 0.8rem; text-transform: uppercase; color: #9ca3af; }
.sidebar__nav { display: flex; flex-direction: column; gap: 0.25rem; margin-top: 1rem; }
.sidebar__link { color: #e5e7eb; text-decoration: none; padding: 0.5rem 0.75rem; border-radius: 6px; }
.sidebar__link:hover { background: #1f2937; }
.sidebar__link.router-link-active { background: var(--color-primary); color: #fff; }
.sidebar__logout { background: none; border: 1px solid #dc2626; color: #f87171; padding: 0.5rem; border-radius: 6px; cursor: pointer; transition: 0.2s; }
.sidebar__logout:hover { background: #dc2626; color: white; }
@media (max-width: 640px) { .sidebar { width: 100%; box-sizing: border-box; } }
</style>