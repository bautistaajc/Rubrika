<script setup>
import { ref, onMounted } from 'vue'
import { obtenerItem } from '../services/api.js'

// Dato que recibe este componente desde App.vue
const props = defineProps({
  id: { type: [Number, String], required: true }
})

// Aviso para regresar a la lista
const emit = defineEmits(['volver'])

const item = ref(null)
const cargando = ref(true)
const error = ref('')

function formatearFecha(fecha) {
  return new Date(fecha).toLocaleString('es-MX')
}

onMounted(async () => {
  try {
    const respuesta = await obtenerItem(props.id)
    console.log(respuesta)
    // Si la API envía el item dentro de "data", lo sacamos de ahí
    item.value = respuesta.data || respuesta
  } catch (e) {
    error.value = e.message
  } finally {
    cargando.value = false
  }
})
</script>

<template>
  <div class="detalle-card">
    <h2>Detalle del item</h2>

    <p v-if="cargando" class="estado">Cargando item...</p>
    <p v-else-if="error" class="mensaje error">Error: {{ error }}</p>

    <dl v-else-if="item">
      <dt>ID</dt>
      <dd>{{ item.id }}</dd>

      <dt>Nombre</dt>
      <dd>{{ item.name }}</dd>

      <dt>Descripción</dt>
      <dd>{{ item.description || 'Sin descripción' }}</dd>

      <dt>Precio</dt>
      <dd>${{ Number(item.price).toFixed(2) }}</dd>

      <dt>Cantidad</dt>
      <dd>{{ item.quantity }}</dd>

      <dt>Creado</dt>
      <dd>{{ formatearFecha(item.created_at) }}</dd>

      <dt>Actualizado</dt>
      <dd>{{ formatearFecha(item.updated_at) }}</dd>
    </dl>

    <button @click="emit('volver')" class="btn-secundario">Volver a la lista</button>
  </div>
</template>

<style scoped>
.detalle-card {
  width: 560px;
  background: #1e1e26;
  border: 1px solid rgba(255, 255, 255, 0.05);
  border-radius: 16px;
  padding: 32px;
  box-sizing: border-box;
}

h2 {
  color: #fff;
  margin: 0 0 20px 0;
  font-size: 20px;
}

dl {
  display: grid;
  grid-template-columns: 120px 1fr;
  margin: 0 0 20px 0;
  background: #2a2a35;
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 10px;
  padding: 6px 14px;
}

dt,
dd {
  padding: 9px 0;
  font-size: 14px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.05);
}

dt {
  color: #8e8e93;
}

dd {
  color: #fff;
  margin: 0;
}

dt:last-of-type,
dd:last-of-type {
  border-bottom: none;
}

button {
  width: 100%;
  padding: 12px;
  border-radius: 10px;
  font-size: 14px;
  font-weight: 500;
  cursor: pointer;
}

.btn-secundario {
  background: #2a2a35;
  color: #fff;
  border: 1px solid rgba(255, 255, 255, 0.1);
}

.estado {
  color: #8e8e93;
  font-size: 14px;
  margin: 0 0 16px 0;
}

.mensaje {
  margin: 0 0 16px 0;
  padding: 10px 12px;
  border-radius: 8px;
  font-size: 13px;
}

.mensaje.error {
  background: rgba(255, 77, 77, 0.1);
  color: #ff4d4d;
}

@media (max-width: 600px) {
  .detalle-card {
    width: calc(100vw - 32px);
    padding: 20px;
  }

  dl {
    grid-template-columns: 100px 1fr;
  }
}
</style>