<template>
  <div class="header">
    <h1>NUMPUZ</h1>

    <div class="stats">
      <p>Moves: {{ moves }}</p>
      <p>Time: {{ time }}s</p>
    </div>

    <button @click="$emit('restart')">
      Restart
    </button>
  </div>
</template>

<script setup>
defineProps({
  moves: Number,
  time: Number,
  difficulty: Number
})
</script>