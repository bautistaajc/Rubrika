<script setup>
import { ref } from 'vue'
import LoginForm from './components/LoginForm.vue'
import PerfilUsuario from './components/PerfilUsuario.vue'
import ListaItems from './components/ListaItems.vue'
import DetalleItem from './components/DetalleItem.vue'
import FormularioItem from './components/FormularioItem.vue'
import { enLinea } from './services/conexion.js'

const token = ref(localStorage.getItem('token'))
const itemSeleccionado = ref(null)
const mostrarFormulario = ref(false)
const itemEditando = ref(null)
const recargarPerfil = ref(0)

function alIniciarSesion(nuevoToken) {
  token.value = nuevoToken
}

function alCerrarSesion() {
  localStorage.removeItem('token')

  // Borra las respuestas guardadas de la API para que nadie más las vea
  if ('caches' in window) {
    caches.delete('api-rubrika')
  }

  token.value = null
  itemSeleccionado.value = null
  cerrarFormulario()
}

function verDetalle(id) {
  itemSeleccionado.value = id
}

function volverALista() {
  itemSeleccionado.value = null
}

// Formulario vacío para crear
function nuevoItem() {
  itemEditando.value = null
  mostrarFormulario.value = true
}

// Formulario lleno con los datos del item
function editarItem(item) {
  itemEditando.value = item
  mostrarFormulario.value = true
}

function cerrarFormulario() {
  mostrarFormulario.value = false
  itemEditando.value = null
}

function alGuardar() {
  cerrarFormulario()
  recargarPerfil.value++
}

function alEliminar() {
  recargarPerfil.value++
}
</script>

<template>
  <div class="contenido">
    <p v-if="!enLinea" class="aviso-offline">
      Sin conexión. Estás viendo los últimos datos guardados.
    </p>

    <template v-if="token">
      <PerfilUsuario :key="recargarPerfil" @sesion-cerrada="alCerrarSesion" />

      <FormularioItem
        v-if="mostrarFormulario"
        :item="itemEditando"
        @guardado="alGuardar"
        @cancelar="cerrarFormulario"
      />
      <DetalleItem
        v-else-if="itemSeleccionado"
        :id="itemSeleccionado"
        @volver="volverALista"
      />
      <ListaItems
        v-else
        @ver-detalle="verDetalle"
        @nuevo="nuevoItem"
        @editar="editarItem"
        @eliminado="alEliminar"
      />
    </template>

    <LoginForm v-else @sesion-iniciada="alIniciarSesion" />
  </div>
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

.aviso-offline {
  margin: 0;
  background: #fff3cd;
  color: #664d03;
  padding: 10px 16px;
  border-radius: 10px;
  font-size: 14px;
  font-weight: 500;
}
</style>