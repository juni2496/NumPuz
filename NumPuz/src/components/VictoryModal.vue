<template>
  <div class="overlay">
    <div class="modal" :class="{ 'game-over': result === 'lost' }">
      <p class="modal-kicker">{{ difficulty }} {{ result === 'won' ? 'cleared' : 'expired' }}</p>
      <h2>{{ result === 'won' ? 'Congratulations!' : 'Game Over' }}</h2>
      <div v-if="result === 'won'" class="reward-summary">
        <p>{{ formatTime(time) }} · {{ moves }} moves</p>
        <strong>+{{ coinsEarned }} coins</strong>
        <small v-if="nextLevelUnlocked">Next level unlocked</small>
        <small v-else>Level complete</small>
      </div>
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
  coinsEarned: {
    type: Number,
    default: 0
  },
  nextLevelUnlocked: {
    type: Boolean,
    default: false
  },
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
