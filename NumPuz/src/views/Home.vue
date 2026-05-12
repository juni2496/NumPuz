<template>
  <main class="app-shell" :class="{ 'is-playing': screen === 'game' }">
    <HeaderBar
      :moves="moves"
      :time="time"
      :difficulty="currentDifficulty.label"
      :best-score="bestScore"
      :puzzles-solved="scores.length"
      :show-home="screen === 'game'"
      @home="goHome"
    />

    <section v-if="screen !== 'game'" class="menu-view">
      <nav class="tabs" aria-label="Main sections">
        <button
          v-for="tab in tabs"
          :key="tab.id"
          class="tab-button"
          :class="{ active: activeTab === tab.id }"
          type="button"
          @click="activeTab = tab.id"
        >
          {{ tab.label }}
        </button>
      </nav>

      <div v-if="activeTab === 'play'" class="panel play-panel">
        <p class="eyebrow">Slide tiles · Form order · Beat the clock</p>
        <h1>Choose Your<br />Challenge</h1>

        <div class="difficulty-grid">
          <button
            v-for="option in difficulties"
            :key="option.size"
            class="difficulty-card"
            :class="[{ selected: difficulty === option.size }, option.tone]"
            type="button"
            @click="difficulty = option.size"
          >
            <span class="difficulty-kicker">{{ option.kicker }}</span>
            <strong>{{ option.label }}</strong>
            <small>{{ option.size }}x{{ option.size }} grid</small>
          </button>
        </div>

        <button class="primary-action" type="button" @click="startGame">
          Start Puzzle <span aria-hidden="true">?</span>
        </button>
      </div>

      <div v-else-if="activeTab === 'scores'" class="panel scores-panel">
        <h1>Leaderboard</h1>
        <div v-if="scores.length" class="score-list">
          <article v-for="(score, index) in scores" :key="score.id" class="score-row">
            <span class="rank">#{{ index + 1 }}</span>
            <div>
              <strong>{{ score.difficulty }}</strong>
              <small>{{ formatTime(score.time) }} · {{ score.moves }} moves</small>
            </div>
          </article>
        </div>
        <p v-else class="empty-state">No scores yet.<br />Play a game to get on the board!</p>
      </div>

      <div v-else class="panel awards-panel">
        <h1>Achievements</h1>
        <div class="award-grid">
          <article
            v-for="award in awards"
            :key="award.title"
            class="award-card"
            :class="{ unlocked: award.unlocked }"
          >
            <span class="award-icon" aria-hidden="true">{{ award.icon }}</span>
            <div>
              <strong>{{ award.title }}</strong>
              <small>{{ award.description }}</small>
            </div>
          </article>
        </div>
      </div>
    </section>

    <section v-else class="game-view">
      <div class="game-topline">
        <div class="stat-card">
          <span>Time</span>
          <strong>{{ formatTime(time) }}</strong>
        </div>
        <div class="stat-card">
          <span>Moves</span>
          <strong>{{ moves }}</strong>
        </div>
        <span class="difficulty-pill">{{ currentDifficulty.label }}</span>

        <div class="game-actions" aria-label="Puzzle actions">
          <button type="button" class="icon-button" title="Undo" @click="undoMove">?</button>
          <button type="button" class="icon-button active" title="Hint" @click="showHint">??</button>
          <button type="button" class="icon-button" title="Restart" @click="restartGame">?</button>
        </div>
      </div>

      <GameBoard :board="board" :size="size" @move="moveTile" />
    </section>

    <VictoryModal
      v-if="won"
      :moves="moves"
      :time="time"
      :difficulty="currentDifficulty.label"
      @restart="restartGame"
      @menu="goHome"
    />
  </main>
</template>

<script setup>
import { computed, onBeforeUnmount, onMounted, ref } from 'vue'
import GameBoard from '../components/GameBoard.vue'
import HeaderBar from '../components/HeaderBar.vue'
import VictoryModal from '../components/VictoryModal.vue'

const tabs = [
  { id: 'play', label: 'Play' },
  { id: 'scores', label: 'Scores' },
  { id: 'awards', label: 'Awards' }
]

const difficulties = [
  { size: 3, label: 'Easy', kicker: '— Casual —', tone: 'casual' },
  { size: 4, label: 'Medium', kicker: '— Classic —', tone: 'classic' },
  { size: 5, label: 'Hard', kicker: '— Intense —', tone: 'intense' },
  { size: 6, label: 'Expert', kicker: '— Savage —', tone: 'savage' }
]

const activeTab = ref('play')
const screen = ref('menu')
const difficulty = ref(3)
const board = ref([])
const moves = ref(0)
const time = ref(0)
const won = ref(false)
const history = ref([])
const scores = ref([])

let timer

const size = computed(() => Number(difficulty.value))
const currentDifficulty = computed(() => (
  difficulties.find((option) => option.size === size.value) || difficulties[0]
))
const bestScore = computed(() => scores.value[0]?.time ?? null)
const awards = computed(() => [
  {
    icon: '??',
    title: 'First Step',
    description: 'Complete your first puzzle',
    unlocked: scores.value.length > 0
  },
  {
    icon: '?',
    title: 'Speed Master',
    description: 'Finish in under 60 seconds',
    unlocked: scores.value.some((score) => score.time < 60)
  },
  {
    icon: '??',
    title: 'Smart Mover',
    description: 'Use fewer than 20 moves on Easy',
    unlocked: scores.value.some((score) => score.size === 3 && score.moves < 20)
  },
  {
    icon: '??',
    title: 'Century Club',
    description: 'Solve 10 puzzles',
    unlocked: scores.value.length >= 10
  },
  {
    icon: '??',
    title: 'Puzzle King',
    description: 'Solve an Expert puzzle',
    unlocked: scores.value.some((score) => score.size === 6)
  },
  {
    icon: '??',
    title: 'Grid Warrior',
    description: 'Solve a Medium puzzle',
    unlocked: scores.value.some((score) => score.size === 4)
  }
])

const solvedBoard = () => {
  return Array.from({ length: size.value * size.value }, (_, index) => {
    const number = index + 1
    return number === size.value * size.value ? 0 : number
  })
}

const inversionCount = (tiles) => {
  const numbers = tiles.filter(Boolean)
  let inversions = 0

  for (let i = 0; i < numbers.length; i++) {
    for (let j = i + 1; j < numbers.length; j++) {
      if (numbers[i] > numbers[j]) inversions++
    }
  }

  return inversions
}

const isSolvable = (tiles) => {
  const inversions = inversionCount(tiles)
  if (size.value % 2 === 1) return inversions % 2 === 0

  const emptyRowFromBottom = size.value - Math.floor(tiles.indexOf(0) / size.value)
  return emptyRowFromBottom % 2 === 0 ? inversions % 2 === 1 : inversions % 2 === 0
}

const shuffleBoard = () => {
  let shuffled = solvedBoard()

  do {
    shuffled = [...shuffled].sort(() => Math.random() - 0.5)
  } while (!isSolvable(shuffled) || JSON.stringify(shuffled) === JSON.stringify(solvedBoard()))

  board.value = shuffled
}

const startTimer = () => {
  clearInterval(timer)
  timer = setInterval(() => {
    time.value++
  }, 1000)
}

const startGame = () => {
  shuffleBoard()
  moves.value = 0
  time.value = 0
  won.value = false
  history.value = []
  screen.value = 'game'
  startTimer()
}

const restartGame = () => {
  startGame()
}

const goHome = () => {
  clearInterval(timer)
  screen.value = 'menu'
  activeTab.value = 'play'
  won.value = false
}

const moveTile = (index) => {
  if (won.value) return

  const emptyIndex = board.value.indexOf(0)
  const sameRow = Math.floor(index / size.value) === Math.floor(emptyIndex / size.value)
  const isHorizontal = sameRow && Math.abs(index - emptyIndex) === 1
  const isVertical = Math.abs(index - emptyIndex) === size.value

  if (!isHorizontal && !isVertical) return

  history.value.push([...board.value])
  ;[board.value[index], board.value[emptyIndex]] = [board.value[emptyIndex], board.value[index]]
  moves.value++
  checkWin()
}

const checkWin = () => {
  if (JSON.stringify(board.value) !== JSON.stringify(solvedBoard())) return

  won.value = true
  clearInterval(timer)
  saveScore()
}

const undoMove = () => {
  const previous = history.value.pop()
  if (!previous) return

  board.value = previous
  moves.value = Math.max(0, moves.value - 1)
}

const showHint = () => {
  const nextTile = board.value.find((tile, index) => tile !== 0 && tile !== solvedBoard()[index])
  if (nextTile) window.alert(`Look for a move that brings ${nextTile} closer to its home spot.`)
}

const saveScore = () => {
  const nextScores = [
    ...scores.value,
    {
      id: crypto.randomUUID ? crypto.randomUUID() : String(Date.now()),
      size: size.value,
      difficulty: currentDifficulty.value.label,
      moves: moves.value,
      time: time.value
    }
  ]
    .sort((a, b) => a.time - b.time || a.moves - b.moves)
    .slice(0, 8)

  scores.value = nextScores
  localStorage.setItem('numpuz-scores', JSON.stringify(nextScores))
}

const loadScores = () => {
  try {
    scores.value = JSON.parse(localStorage.getItem('numpuz-scores') || '[]')
  } catch {
    scores.value = []
  }
}

const formatTime = (value) => {
  const minutes = Math.floor(value / 60)
  const seconds = value % 60
  return `${minutes}:${String(seconds).padStart(2, '0')}`
}

onMounted(loadScores)
onBeforeUnmount(() => clearInterval(timer))
</script>

