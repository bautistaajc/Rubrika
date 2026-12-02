<script setup>
import { ref } from 'vue'
import LoginForm from './components/LoginForm.vue'
import PerfilUsuario from './components/PerfilUsuario.vue'
import ListaItems from './components/ListaItems.vue'
import DetalleItem from './components/DetalleItem.vue'
import FormularioItem from './components/FormularioItem.vue'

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
  <div v-if="token" class="contenido">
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