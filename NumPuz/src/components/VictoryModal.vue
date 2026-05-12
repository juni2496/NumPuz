<template>
  <div class="overlay">
    <div class="modal">
      <p class="modal-kicker">{{ difficulty }} cleared</p>
      <h2>Puzzle Solved</h2>
      <p>{{ formatTime(time) }} · {{ moves }} moves</p>
      <div class="modal-actions">
        <button class="secondary-action" type="button" @click="$emit('menu')">Menu</button>
        <button class="primary-action compact" type="button" @click="$emit('restart')">Play Again</button>
      </div>
    </div>
  </div>
</template>

<script setup>
defineProps({
  moves: Number,
  time: Number,
  difficulty: String
})

defineEmits(['restart', 'menu'])

const formatTime = (value) => {
  const minutes = Math.floor(value / 60)
  const seconds = value % 60
  return `${minutes}:${String(seconds).padStart(2, '0')}`
}
</script>

