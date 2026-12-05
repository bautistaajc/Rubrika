<script setup>
import { ref, onMounted, watch } from 'vue'
import { obtenerItems, eliminarItem } from '../services/api.js'
import { enLinea } from '../services/conexion.js'

// Aviso que enviaremos a App.vue con el id del item elegido
const emit = defineEmits(['ver-detalle', 'nuevo', 'editar', 'eliminado'])

const items = ref([])
const meta = ref(null)
const busqueda = ref('')
const pagina = ref(1)
const cargando = ref(true)
const error = ref('')

async function cargarItems() {
  cargando.value = true
  error.value = ''

  try {
    const respuesta = await obtenerItems(busqueda.value, pagina.value)
    console.log(respuesta)
    items.value = respuesta.data
    meta.value = respuesta.meta
  } catch (e) {
    error.value = e.message
  } finally {
    cargando.value = false
  }
}

// Cada búsqueda nueva empieza en la página 1
function buscar() {
  pagina.value = 1
  cargarItems()
}

function limpiarBusqueda() {
  busqueda.value = ''
  buscar()
}

function irAPagina(numero) {
  pagina.value = numero
  cargarItems()
}

async function borrar(item) {
  const confirmado = confirm(`¿Eliminar "${item.name}"? Esta acción no se puede deshacer.`)
  if (!confirmado) return

  try {
    await eliminarItem(item.id)

    // Si era el único item de la página, regresamos a la anterior
    if (items.value.length === 1 && pagina.value > 1) {
      pagina.value--
    }

    await cargarItems()
    emit('eliminado')
  } catch (e) {
    error.value = e.message
  }
}

// Cuando vuelve Internet, pedimos la lista otra vez para ver datos nuevos
watch(enLinea, (hayConexion) => {
  if (hayConexion) {
    cargarItems()
  }
})

onMounted(cargarItems)
</script>

<template>
  <div class="items-card">
    <div class="encabezado">
      <h2>Mis items</h2>
      <button @click="emit('nuevo')" :disabled="!enLinea" class="btn-principal">+ Nuevo item</button>
    </div>
    <small v-if="!enLinea" class="aviso-botones">Para crear, editar o eliminar necesitas conexión.</small>

    <form @submit.prevent="buscar" class="buscador">
      <input v-model="busqueda" type="search" placeholder="Buscar por nombre" />
      <button type="submit" class="btn-principal">Buscar</button>
      <button type="button" @click="limpiarBusqueda" class="btn-secundario">Limpiar</button>
    </form>

    <p v-if="cargando" class="estado">Cargando items...</p>
    <p v-else-if="error" class="mensaje error">Error: {{ error }}</p>
    <p v-else-if="items.length === 0" class="estado">No hay items para mostrar.</p>

    <template v-else>
      <table>
        <thead>
          <tr>
            <th>Nombre</th>
            <th>Precio</th>
            <th>Cantidad</th>
            <th></th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="item in items" :key="item.id">
            <td>{{ item.name }}</td>
            <td>${{ Number(item.price).toFixed(2) }}</td>
            <td>{{ item.quantity }}</td>
            <td>
              <div class="acciones">
                <button @click="emit('ver-detalle', item.id)" class="btn-detalle">Ver detalle</button>
                <button @click="emit('editar', item)" :disabled="!enLinea" class="btn-detalle">Editar</button>
                <button @click="borrar(item)" :disabled="!enLinea" class="btn-eliminar">Eliminar</button>
              </div>
            </td>
          </tr>
        </tbody>
      </table>

      <div class="paginacion">
        <button :disabled="pagina <= 1" @click="irAPagina(pagina - 1)" class="btn-secundario">
          Anterior
        </button>
        <span>Página {{ meta.page }} de {{ meta.total_pages }} ({{ meta.total }} items)</span>
        <button :disabled="pagina >= meta.total_pages" @click="irAPagina(pagina + 1)" class="btn-secundario">
          Siguiente
        </button>
      </div>
    </template>
  </div>
</template>

<style scoped>
.items-card {
  width: 680px;
  background: #1e1e26;
  border: 1px solid rgba(255, 255, 255, 0.05);
  border-radius: 16px;
  padding: 32px;
  box-sizing: border-box;
}

.encabezado {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 20px;
}

h2 {
  color: #fff;
  margin: 0;
  font-size: 20px;
}

.aviso-botones {
  display: block;
  color: #f5c451;
  font-size: 12px;
  margin: -8px 0 16px 0;
}

.buscador {
  display: flex;
  gap: 8px;
  margin-bottom: 20px;
}

input {
  flex: 1;
  min-width: 0;
  background: #2a2a35;
  border: 1px solid rgba(255, 255, 255, 0.1);
  color: #fff;
  padding: 10px 12px;
  border-radius: 10px;
  font-size: 14px;
  outline: none;
}

input:focus {
  border-color: #a634ff;
}

button {
  padding: 10px 14px;
  border-radius: 10px;
  font-size: 14px;
  font-weight: 500;
  cursor: pointer;
  white-space: nowrap;
}

button:disabled {
  opacity: 0.4;
  cursor: not-allowed;
}

.btn-principal {
  background: linear-gradient(135deg, #a634ff, #7a12ff);
  color: #fff;
  border: none;
}

.btn-secundario {
  background: #2a2a35;
  color: #fff;
  border: 1px solid rgba(255, 255, 255, 0.1);
}

.btn-detalle {
  background: transparent;
  color: #c27bff;
  border: 1px solid rgba(166, 52, 255, 0.4);
  padding: 6px 10px;
  font-size: 13px;
}

table {
  width: 100%;
  border-collapse: collapse;
  font-size: 14px;
}

th {
  color: #8e8e93;
  font-size: 12px;
  font-weight: 500;
  text-align: left;
  padding: 8px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
}

td {
  color: #fff;
  padding: 10px 8px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.05);
}

.acciones {
  display: flex;
  justify-content: flex-end;
  gap: 6px;
}

.btn-eliminar {
  background: transparent;
  color: #ff4d4d;
  border: 1px solid rgba(255, 77, 77, 0.4);
  padding: 6px 10px;
  font-size: 13px;
}

.paginacion {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  margin-top: 20px;
  color: #8e8e93;
  font-size: 13px;
}

.estado {
  color: #8e8e93;
  font-size: 14px;
  margin: 0;
}

.mensaje {
  margin: 0;
  padding: 10px 12px;
  border-radius: 8px;
  font-size: 13px;
}

.mensaje.error {
  background: rgba(255, 77, 77, 0.1);
  color: #ff4d4d;
}

@media (max-width: 720px) {
  .items-card {
    width: calc(100vw - 32px);
    padding: 20px;
  }

  .aviso-botones {
  display: block;
  color: #f5c451;
  font-size: 12px;
  margin: -8px 0 16px 0;
}

.buscador {
    flex-wrap: wrap;
  }

  .paginacion {
    flex-wrap: wrap;
    justify-content: center;
  }

  .acciones {
    flex-direction: column;
  }
}
</style>