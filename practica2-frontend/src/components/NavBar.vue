<template>
  <nav class="navbar">
    <div class="nav-brand">🔒 Sistema Auth</div>
    <div class="nav-links">
      <router-link v-if="!auth.isAuthenticated" to="/login" class="link">Iniciar Sesión</router-link>
      <router-link v-if="!auth.isAuthenticated" to="/register" class="link">Registrarse</router-link>

      <span v-if="auth.isAuthenticated" class="welcome-msg">
        Bienvenido, <strong>{{ auth.user?.name }}</strong>
      </span>
      <button v-if="auth.isAuthenticated" @click="handleLogout" class="logout-btn">
        Cerrar Sesión
      </button>
    </div>
  </nav>
</template>

<script setup>
import { useAuthStore } from '../stores/auth'
import { useRouter } from 'vue-router'

const auth = useAuthStore()
const router = useRouter()

const handleLogout = async () => {
  if (confirm('¿Estás seguro de que deseas cerrar sesión?')) {
    await auth.logout()
    router.push('/login')
  }
}
</script>

<style scoped>
.navbar { display: flex; justify-content: space-between; align-items: center; padding: 15px 30px; background: #2c3e50; color: white; margin-bottom: 30px; }
.nav-brand { font-size: 1.2rem; font-weight: bold; }
.nav-links { display: flex; align-items: center; gap: 15px; }
.link { color: #42b983; text-decoration: none; font-weight: bold; }
.welcome-msg { margin-right: 10px; color: #ecf0f1; }
.logout-btn { background: #e74c3c; color: white; border: none; padding: 8px 12px; border-radius: 4px; cursor: pointer; }
</style>