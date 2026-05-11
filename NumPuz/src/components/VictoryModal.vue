<template>
  <div class="overlay">
    <div class="modal">
      <h2>Puzzle Solved 🎉</h2>

      <p>Moves: {{ moves }}</p>
      <p>Time: {{ time }} seconds</p>

      <button @click="$emit('restart')">
        Play Again
      </button>
    </div>
  </div>
</template>

<script setup>
defineProps({
  moves: Number,
  time: Number
})
</script>