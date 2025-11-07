<template>
  <section class="clase9">
    <h1>Clase 9 — Mi componente</h1>

    <p>Este es un ejemplo práctico donde puedo interactuar con Vue.</p>

    <label>
      Escribí una tarea:
      <input v-model="tarea" placeholder="Ej: estudiar Vue" />
    </label>

    <button @click="agregarTarea">Agregar</button>

    <ul>
      <li v-for="(t, index) in lista" :key="index">{{ t }}</li>
    </ul>
  </section>
</template>

<script setup>
import { ref } from 'vue'

const tarea = ref('')
const lista = ref([])

function agregarTarea() {
  if (tarea.value.trim() === '') return alert('Escribí algo primero')
  lista.value.push(tarea.value)
  tarea.value = ''
}
</script>

<style scoped>
.clase9 {
  max-width: 600px;
  margin: 30px auto;
  font-family: Arial, sans-serif;
}
input {
  margin-left: 8px;
  padding: 6px;
}
button {
  margin-left: 8px;
  padding: 6px 12px;
  cursor: pointer;
}
ul {
  margin-top: 16px;
}
</style>
