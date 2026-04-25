<script setup lang="ts">
import { ref } from 'vue';
import axios from 'axios';

const phoneNumber = ref();
const textMessage = ref("");

/* ---- */

const pokemon = ref(null);
const busqueda = ref("");

const obtenerPokemon = async () => {
  try {
    const response = await axios.get(`https://pokeapi.co/api/v2/pokemon/${busqueda.value.toLowerCase()}`);
    pokemon.value = response.data;
  } catch (error) {
    console.log(error);
    pokemon.value = null;
  }
}

</script>

<template>
  <h1>Whatsapp link generator</h1>

  <label>Phone Number *</label> <br>
  <input type="text" v-model="phoneNumber"> <br><br>

  <label>Text Message *</label> <br>
  <input type="text" v-model="textMessage">

  <p>https://wa.me/{{ phoneNumber }}?text={{ textMessage.replaceAll(" ", "+") }}</p>
  
  <br><br>

  <hr>

  <h1>Buscador de Pokémon</h1>

  <label>Nombre del Pokémon *</label> <br>
  <input type="text" v-model="busqueda" placeholder="pikachu">
  <button @click="obtenerPokemon">Buscar</button>

  <div v-if="pokemon">
    <h2>{{ pokemon.name }}</h2>
    <img :src="pokemon.sprites.other['official-artwork'].front_default" :alt="pokemon.name">
    <br>
    <audio controls :src="pokemon.cries.latest"></audio>
  </div>
  <div v-else>
    <p>No se ha encontrado el Pokémon</p>
  </div>

</template>

<style scoped>
h1 {
  color: blue;
}
</style>