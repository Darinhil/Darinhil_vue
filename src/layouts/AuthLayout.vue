<template>
  <div class="auth-layout">
    <div class="auth-layout__card">
      <h1 class="auth-layout__brand">Vue Practice</h1>
      <RouterView />
    </div>
  </div>
</template>
<style scoped>
.auth-layout { min-height: 100vh; display: flex; align-items: center; justify-content: center; background: #f3f4f6; }
.auth-layout__card { width: 100%; max-width: 380px; background: #fff; padding: 2rem; border-radius: 12px; box-shadow: 0 10px 25px rgba(0, 0, 0, 0.08); }
.auth-layout__brand { text-align: center; margin-bottom: 1.5rem; font-size: 1.5rem; }
</style>