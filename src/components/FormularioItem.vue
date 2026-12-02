<script setup>
import { ref } from 'vue'
import { crearItem, actualizarItem } from '../services/api.js'

// Si recibe un item, el formulario es para editar; si no, para crear
const props = defineProps({
  item: { type: Object, default: null }
})

const emit = defineEmits(['guardado', 'cancelar'])

const editando = props.item !== null

// Los campos empiezan con los datos del item, o vacíos si es nuevo
const nombre = ref(editando ? props.item.name : '')
const descripcion = ref(editando ? (props.item.description || '') : '')
const precio = ref(editando ? Number(props.item.price) : 0)
const cantidad = ref(editando ? props.item.quantity : 0)

const guardando = ref(false)
const error = ref('')
const errores = ref({})

async function guardar() {
  guardando.value = true
  error.value = ''
  errores.value = {}

  // Usamos los nombres de campo que pide la API
  const datos = {
    name: nombre.value,
    description: descripcion.value || null,
    price: precio.value,
    quantity: cantidad.value
  }

  try {
    if (editando) {
      await actualizarItem(props.item.id, datos)
    } else {
      await crearItem(datos)
    }
    emit('guardado')
  } catch (e) {
    error.value = e.message
    errores.value = e.detalles || {}
  } finally {
    guardando.value = false
  }
}
</script>

<template>
  <div class="form-card">
    <h2>{{ editando ? 'Editar item' : 'Nuevo item' }}</h2>

    <form @submit.prevent="guardar">
      <label>Nombre</label>
      <input v-model="nombre" type="text" :class="{ invalido: errores.name }" />
      <small v-if="errores.name">{{ errores.name.join(', ') }}</small>

      <label>Descripción (opcional)</label>
      <textarea v-model="descripcion" rows="3" :class="{ invalido: errores.description }"></textarea>
      <small v-if="errores.description">{{ errores.description.join(', ') }}</small>

      <div class="fila">
        <div class="campo">
          <label>Precio</label>
          <input v-model.number="precio" type="number" step="0.01" :class="{ invalido: errores.price }" />
          <small v-if="errores.price">{{ errores.price.join(', ') }}</small>
        </div>

        <div class="campo">
          <label>Cantidad</label>
          <input v-model.number="cantidad" type="number" step="1" :class="{ invalido: errores.quantity }" />
          <small v-if="errores.quantity">{{ errores.quantity.join(', ') }}</small>
        </div>
      </div>

      <button type="submit" :disabled="guardando" class="btn-principal">
        {{ guardando ? 'Guardando...' : 'Guardar' }}
      </button>
      <button type="button" @click="emit('cancelar')" class="btn-secundario">Cancelar</button>
    </form>

    <p v-if="error" class="mensaje error">Error: {{ error }}</p>
  </div>
</template>

<style scoped>
.form-card {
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

form {
  display: flex;
  flex-direction: column;
}

.fila {
  display: flex;
  gap: 12px;
}

.campo {
  flex: 1;
  display: flex;
  flex-direction: column;
  min-width: 0;
}

label {
  color: #8e8e93;
  font-size: 12px;
  margin-bottom: 6px;
}

input,
textarea {
  background: #2a2a35;
  border: 1px solid rgba(255, 255, 255, 0.1);
  color: #fff;
  padding: 12px;
  border-radius: 10px;
  font-size: 14px;
  font-family: inherit;
  margin-bottom: 16px;
  outline: none;
  resize: vertical;
}

input:focus,
textarea:focus {
  border-color: #a634ff;
}

input.invalido,
textarea.invalido {
  border-color: #ff4d4d;
  margin-bottom: 4px;
}

small {
  color: #ff4d4d;
  font-size: 12px;
  margin-bottom: 14px;
}

button {
  width: 100%;
  padding: 12px;
  border-radius: 10px;
  font-size: 14px;
  font-weight: 500;
  cursor: pointer;
}

button:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.btn-principal {
  background: linear-gradient(135deg, #a634ff, #7a12ff);
  color: #fff;
  border: none;
  margin-top: 4px;
}

.btn-secundario {
  background: #2a2a35;
  color: #fff;
  border: 1px solid rgba(255, 255, 255, 0.1);
  margin-top: 10px;
}

.mensaje {
  margin: 16px 0 0 0;
  padding: 10px 12px;
  border-radius: 8px;
  font-size: 13px;
}

.mensaje.error {
  background: rgba(255, 77, 77, 0.1);
  color: #ff4d4d;
}

@media (max-width: 600px) {
  .form-card {
    width: calc(100vw - 32px);
    padding: 20px;
  }

  .fila {
    flex-direction: column;
    gap: 0;
  }
}
</style>