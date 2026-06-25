<template>
  <div class="not-found">
    <h1>404</h1>
    <p>This page doesn't exist.</p>
    <RouterLink :to="{ name: 'home' }">Go home</RouterLink>
  </div>
</template>
<style scoped>
.not-found { text-align: center; padding: 4rem 1rem; }
.not-found h1 { font-size: 4rem; margin: 0; }
</style>