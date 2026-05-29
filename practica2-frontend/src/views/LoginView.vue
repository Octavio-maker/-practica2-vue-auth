<template>
  <div class="auth-container">
    <h2>Iniciar Sesión</h2>
    <form @submit.prevent="handleLogin">
      <div class="form-group">
        <label>Email:</label>
        <input v-model="form.email" type="email" required>
      </div>
      <div class="form-group">
        <label>Contraseña:</label>
        <input v-model="form.password" type="password" required>
      </div>
      
      <button type="submit" :disabled="auth.loading">
        {{ auth.loading ? 'Entrando...' : 'Entrar' }}
      </button>
      
      <p v-if="error" class="error">{{ error }}</p>
      <router-link to="/register">¿No tienes cuenta? Regístrate</router-link>
    </form>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import { useAuthStore } from '../stores/auth'
import { useRouter } from 'vue-router'

const auth = useAuthStore()
const router = useRouter()
const error = ref(null)

const form = ref({ email: '', password: '' })

const handleLogin = async () => {
  try {
    error.value = null
    await auth.login(form.value)
    router.push('/dashboard')
  } catch (err) {
    error.value = err.response?.data?.message || 'Credenciales incorrectas'
  }
}
</script>

<style>
.auth-container { max-width: 400px; margin: 50px auto; padding: 20px; border: 1px solid #ddd; border-radius: 8px; }
.form-group { margin-bottom: 15px; display: flex; flex-direction: column; }
.error { color: red; margin-top: 10px; }
button { padding: 10px; background: #42b983; color: white; border: none; cursor: pointer; border-radius: 4px; }
button:disabled { background: #ccc; }
</style>