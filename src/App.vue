<script setup>

import HabilidadesComponente from './components/HabilidadesComponente.vue';
import NosotrosComponente from './components/NosotrosComponente.vue';

</script>


<template>
  <div id="app">
    <Clase9Component />
  </div>

  <main>
    <section id="habilidades">
      <!--Componente Habilidades-->
      <h2>Habilidades</h2>
      <HabilidadesComponente />
    </section>

    <section id="nosotros">
      <!--Componente Nosotros-->
      <h2>Nuestro Equipo</h2>
      <NosotrosComponente />
    </section>

  </main>
</template>

<script setup>
</script>
