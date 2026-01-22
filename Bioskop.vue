<script setup>
import { ref } from 'vue'
import Tiket from './Tiket.vue'

const films = ['Spider-Man', 'Avengers', 'Batman']
const selectedFilm = ref(films[0])
</script>

<template>
  <!-- Navbar Film -->
  <nav class="navbar">
    <button
      v-for="film in films"
      :key="film"
      @click="selectedFilm = film"
    >
      {{ film }}
    </button>
  </nav>

  <!-- Cuma tombol tiket -->
  <Tiket :film="selectedFilm" />
</template>
