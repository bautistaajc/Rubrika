<script setup>
import { ref } from 'vue'
import LoginForm from './components/LoginForm.vue'
import PerfilUsuario from './components/PerfilUsuario.vue'
import ListaItems from './components/ListaItems.vue'
import DetalleItem from './components/DetalleItem.vue'

const token = ref(localStorage.getItem('token'))
const itemSeleccionado = ref(null)

function alIniciarSesion(nuevoToken) {
  token.value = nuevoToken
}

function alCerrarSesion() {
  localStorage.removeItem('token')
  token.value = null
  itemSeleccionado.value = null
}

function verDetalle(id) {
  itemSeleccionado.value = id
}

function volverALista() {
  itemSeleccionado.value = null
}
</script>

<template>
  <div v-if="token" class="contenido">
    <PerfilUsuario @sesion-cerrada="alCerrarSesion" />

    <DetalleItem
      v-if="itemSeleccionado"
      :id="itemSeleccionado"
      @volver="volverALista"
    />
    <ListaItems v-else @ver-detalle="verDetalle" />
  </div>

  <LoginForm v-else @sesion-iniciada="alIniciarSesion" />
</template>

<style>
body {
  margin: 0;
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  background: #15151b;
  font-family: 'Segoe UI', system-ui, sans-serif;
}

.contenido {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 20px;
  padding: 32px 0;
}
</style>