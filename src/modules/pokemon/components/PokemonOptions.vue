<template>
  <section class="mt-5 flex flex-col">
    <button v-for="{ name, id } in options" :key="id" :class="['capitalize disabled:shadow-none disabled:bg-gray-100', {
      correct: id === correctAnswer && blockButtons,
      wrong: id !== correctAnswer && blockButtons,
    }]" :disabled="blockButtons" @click="$emit('selectedOption', id)">
      {{ name }}
    </button>
  </section>
</template>

<script setup lang="ts">
import type { Pokemon } from '@/interfaces';

interface Props {
  options: Pokemon[];
  blockButtons: boolean;
  correctAnswer: number;
}
defineProps<Props>();

const emit = defineEmits<{
  selectedOption: [id: number]
}>()

</script>

<style scoped>
@reference "tailwindcss";

button {
  @apply bg-white shadow-md rounded-lg p-3 m-2 cursor-pointer w-40 text-center transition-all hover:bg-gray-100;
}

.correct {
  @apply bg-green-500 text-white;
}

.wrong {
  @apply bg-red-100 opacity-70;
}
</style>
