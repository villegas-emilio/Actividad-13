<script setup lang="ts">
import { ref } from 'vue'
import axios from 'axios'

const pokemon = ref(null)
const nombre = ref('')
const error = ref('')

const obtenerPokemon = async () => {
  try {
    error.value = ''
    pokemon.value = null

    const response = await axios.get(
      `https://pokeapi.co/api/v2/pokemon/${nombre.value.toLowerCase()}`
    )

    pokemon.value = response.data

  } catch (err) {
    error.value = 'Pokemon no encontrado'
    pokemon.value = null
  }
}
</script>

<template>
  <h1>Buscador de Pokemons</h1>
  <div>
    <input v-model="nombre" type="text" placeholder="Escribe un Pokemon (ej: pikachu)"/>
    <button @click="obtenerPokemon">Buscar</button>
    <div v-if="error">
      <p>{{ error }}</p>
    </div>

    <div v-if="pokemon">
      <h2>{{ pokemon.name }}</h2>

      <img 
        :src="pokemon.sprites.other['official-artwork'].front_default" 
        :alt="pokemon.name"
      />

      <div v-if="pokemon.cries?.latest">
        <p>Cry:</p>
        <audio controls>
          <source :src="pokemon.cries.latest" type="audio/ogg" />
          El navegador no soporta audio
        </audio>
      </div>
    </div>
  </div>
</template>

<style scoped>
h1{
  color:blue;
}

img {
  width: 200px;
  margin-top: 10px;
}
</style>
