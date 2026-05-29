<template>
  <div class="auth-container">
    <h2>Crear Cuenta</h2>
    <form @submit.prevent="handleRegister">
      <div class="form-group">
        <label>Nombre:</label>
        <input v-model="form.name" type="text" required placeholder="Tu nombre">
      </div>
      <div class="form-group">
        <label>Email:</label>
        <input v-model="form.email" type="email" required placeholder="correo@ejemplo.com">
      </div>
      <div class="form-group">
        <label>Contraseña:</label>
        <input v-model="form.password" type="password" required placeholder="Mínimo 8 caracteres">
      </div>
      <div class="form-group">
        <label>Confirmar Contraseña:</label>
        <input v-model="form.password_confirmation" type="password" required>
      </div>
      
      <button type="submit" :disabled="auth.loading">
        {{ auth.loading ? 'Registrando...' : 'Registrarse' }}
      </button>
      
      <p v-if="error" class="error">{{ error }}</p>
      <router-link to="/login">¿Ya tienes cuenta? Inicia sesión</router-link>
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

const form = ref({
  name: '',
  email: '',
  password: '',
  password_confirmation: ''
})

const handleRegister = async () => {
  try {
    error.value = null
    await auth.register(form.value)
    router.push('/dashboard')
  } catch (err) {
    error.value = err.response?.data?.message || 'Error al registrarse'
  }
}
</script>