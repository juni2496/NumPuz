<template>
  <header class="header-bar">
    <div class="brand-block">
      <img class="brand-logo" src="../assets/logo.svg" alt="NumPuz logo" />
      <div>
        <div class="brand-title">NUMPUZ</div>
        <div class="brand-subtitle">Sliding Puzzle</div>
      </div>
    </div>

    <div class="header-stats" v-if="showHome">
      <p>Best Score <strong>{{ bestScoreLabel }}</strong></p>
      <p>Puzzles Solved <strong>{{ puzzlesSolved }}</strong></p>
    </div>

    <button v-if="showHome" class="home-button" type="button" @click="$emit('home')" title="Home">
      Home
    </button>
  </header>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({
  moves: Number,
  time: Number,
  difficulty: String,
  bestScore: Number,
  puzzlesSolved: Number,
  showHome: Boolean
})

defineEmits(['home'])

const bestScoreLabel = computed(() => {
  if (props.bestScore === null || props.bestScore === undefined) return '—'

  const minutes = Math.floor(props.bestScore / 60)
  const seconds = props.bestScore % 60
  return `${minutes}:${String(seconds).padStart(2, '0')}`
})
</script>


