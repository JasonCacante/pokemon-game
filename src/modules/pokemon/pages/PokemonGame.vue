<template>
  <section v-if="isLoading || randomPokemon.id === null"
    class="flex flex-col justify-center items-center w-screen h-screen">
    <h1 class="text-3xl">Espere por favor</h1>
    <h3 class="animate-pluse">Cargando Pokémons</h3>
  </section>

  <section v-else class="flex flex-col justify-center items-center w-screen h-screen">
    <h1 class="m-5">¿Quién es este Pokémon?</h1>
    <div class="h-20">
      <button v-if="gameStatus !== GameStatus.Playing" @click="getNextRound()"
        class="mb-5 bg-blue-500 hover:bg-blue-700 text-white font-bold py-2 px-4 rounded">
        Jugar de nuevo
      </button>
    </div>
    <!-- Pokemon Picture -->
    <PokemonPicture :pokemon-id="randomPokemon.id" :show-pokemon="gameStatus !== GameStatus.Playing" />
    <!-- Pokemon Options -->
    <PokemonOptions :options="options" :block-buttons="gameStatus !== GameStatus.Playing"
      :correct-answer="randomPokemon.id" @selected-option="checkAnswer" />
  </section>
</template>

<script setup lang="ts">
import { GameStatus } from '@/interfaces';
import PokemonOptions from '../components/PokemonOptions.vue';
import PokemonPicture from '../components/PokemonPicture.vue';
import { usePokemonGame } from '../composables/usePokemonGame';

const { gameStatus, isLoading, randomPokemon, pokemonsOptions: options, checkAnswer, getNextRound } = usePokemonGame();
</script>
