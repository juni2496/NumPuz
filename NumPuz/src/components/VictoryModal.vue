<template>
  <div class="overlay">
    <div class="modal" :class="{ 'game-over': result === 'lost' }">
      <p class="modal-kicker">{{ difficulty }} {{ result === 'won' ? 'cleared' : 'expired' }}</p>
      <h2>{{ result === 'won' ? 'Puzzle Solved' : 'Game Over' }}</h2>
      <p v-if="result === 'won'">{{ formatTime(time) }} · {{ moves }} moves</p>
      <p v-else>Time ran out. Try the puzzle again.</p>
      <div class="modal-actions">
        <button class="secondary-action" type="button" @click="$emit('menu')">Menu</button>
        <button class="primary-action compact" type="button" @click="$emit('restart')">
          {{ result === 'won' ? 'Play Again' : 'Retry' }}
        </button>
      </div>
    </div>
  </div>
</template>

<script setup>
defineProps({
  moves: Number,
  time: Number,
  difficulty: String,
  result: {
    type: String,
    default: 'won'
  }
})

defineEmits(['restart', 'menu'])

const formatTime = (value) => {
  const minutes = Math.floor(value / 60)
  const seconds = value % 60
  return `${minutes}:${String(seconds).padStart(2, '0')}`
}
</script>
