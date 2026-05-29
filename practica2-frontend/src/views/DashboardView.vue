<template>
  <div class="dashboard-container">
    <h2>🎯 Panel de Control (Protegido)</h2>
    <hr>
    <div class="user-card" v-if="auth.user">
      <h3>Datos de tu perfil (Desde Pinia):</h3>
      <p><strong>ID de Usuario:</strong> {{ auth.user.id }}</p>
      <p><strong>Nombre completo:</strong> {{ auth.user.name }}</p>
      <p><strong>Correo Electrónico:</strong> {{ auth.user.email }}</p>
      <p><strong>Cuenta creada el:</strong> {{ new Date(auth.user.created_at).toLocaleDateString() }}</p>
    </div>

    <div class="info-box">
      <p>🔐 Token Bearer actual enviado en los Headers de Axios:</p>
      <code class="token-string">{{ auth.token }}</code>
    </div>
  </div>
</template>

<script setup>
import { useAuthStore } from '../stores/auth'

const auth = useAuthStore()
</script>

<style>
.dashboard-container { max-width: 600px; margin: 0 auto; padding: 20px; border: 1px solid #ddd; border-radius: 8px; background: #fafafa; }
.user-card { background: white; padding: 15px; border-radius: 6px; box-shadow: 0 2px 4px rgba(0,0,0,0.05); margin-top: 15px; }
.info-box { margin-top: 20px; padding: 12px; background: #e8f8f5; border-left: 4px solid #1abc9c; border-radius: 0 4px 4px 0; }
.token-string { display: block; word-break: break-all; background: #34495e; color: #f1c40f; padding: 10px; margin-top: 5px; border-radius: 4px; font-size: 0.85rem; }
</style>