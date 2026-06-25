<template>
  <nav class="navbar">
    <RouterLink :to="{ name: 'home' }" class="navbar__brand">VueApp</RouterLink>
    <div class="navbar__links">
      <RouterLink :to="{ name: 'home' }">Home</RouterLink>
      <RouterLink :to="{ name: 'about' }">About</RouterLink>
      <RouterLink :to="{ name: 'contact' }">Contact</RouterLink>
      <RouterLink :to="{ name: 'login' }">Login</RouterLink>
    </div>
  </nav>
</template>
<style scoped>
.navbar { display: flex; justify-content: space-between; align-items: center; padding: 1rem 1.5rem; border-bottom: 1px solid #e5e7eb; background: #fff; }
.navbar__brand { font-weight: 700; text-decoration: none; color: #111827; }
.navbar__links { display: flex; gap: 1rem; }
.navbar__links a { text-decoration: none; color: #374151; }
.navbar__links a.router-link-exact-active { color: var(--color-primary); font-weight: 600; }
</style>