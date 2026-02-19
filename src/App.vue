<script setup>
import { ref } from 'vue'
import MiHeader from './components/MiHeader.vue'
import TarjetaConImagen from './components/TarjetaConImagen.vue'
import TablaDeDatos from './components/TablaDeDatos.vue'
import MiFooter from './components/MiFooter.vue'

const foto1 = ref('https://picsum.photos/id/1/600/400')
const foto2 = ref('https://picsum.photos/id/2/600/400')

const cambiarImagenes = () => {
  foto1.value = `https://picsum.photos/id/${Math.floor(Math.random() * 500)}/600/400`
  foto2.value = `https://picsum.photos/id/${Math.floor(Math.random() * 500)}/600/400`
}
</script>

<template>
  <MiHeader />

  <main class="container my-5">
    <section class="row mb-5">
      <TarjetaConImagen
        :url="foto1"
        titulo="Imagen 1"
        texto="Al presionar el botón de hasta abajo, esta imagen cambia."
      />
      <TarjetaConImagen
        :url="foto2"
        titulo="Imagen 2"
        texto="Al presionar el botón de hasta abajo, esta imagen cambia."
      />
    </section>

    <section class="row justify-content-center">
      <div class="col-12">
        <TablaDeDatos />
        <div class="text-center mt-4">
          <button class="btn btn-success px-5 py-2" @click="cambiarImagenes">Cambiar imagen</button>
        </div>
      </div>
    </section>
  </main>

  <MiFooter />
</template>
