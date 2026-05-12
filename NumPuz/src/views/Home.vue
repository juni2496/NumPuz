<template>
  <main class="app-shell" :class="{ 'is-playing': screen === 'game' }">
    <HeaderBar
      :moves="moves"
      :time="elapsedTime"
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
          @click="setActiveTab(tab.id)"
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
            @click="selectDifficulty(option.size)"
          >
            <span class="difficulty-kicker">{{ option.kicker }}</span>
            <strong>{{ option.label }}</strong>
            <small>{{ option.size }}x{{ option.size }} grid · {{ formatTime(option.limit) }}</small>
          </button>
        </div>

        <button class="primary-action" type="button" @click="startGame">
          Start Puzzle <span aria-hidden="true">-&gt;</span>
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
        <div class="stat-card" :class="{ danger: time <= 10 }">
          <span>Time Left</span>
          <strong>{{ formatTime(time) }}</strong>
        </div>
        <div class="stat-card">
          <span>Moves</span>
          <strong>{{ moves }}</strong>
        </div>
        <span class="difficulty-pill">{{ currentDifficulty.label }}</span>

        <div class="game-actions" aria-label="Puzzle actions">
          <button type="button" class="icon-button" title="Undo" @click="undoMove">Undo</button>
          <button type="button" class="icon-button active" title="Hint" @click="showHint">Hint</button>
          <button type="button" class="icon-button" title="Restart" @click="restartGame">Reset</button>
          <button
            type="button"
            class="icon-button sfx-button"
            :class="{ active: sfxEnabled }"
            :title="sfxEnabled ? 'Sound effects on' : 'Sound effects off'"
            @click="toggleSfx"
          >
            SFX
          </button>
          <button
            type="button"
            class="icon-button music-button"
            :class="{ active: musicEnabled }"
            :title="musicEnabled ? 'Music on' : 'Music off'"
            @click="toggleMusic"
          >
            Music
          </button>
        </div>
      </div>

      <GameBoard :board="board" :size="size" @move="moveTile" />
    </section>

    <VictoryModal
      v-if="won || gameOver"
      :moves="moves"
      :time="won ? elapsedTime : 0"
      :difficulty="currentDifficulty.label"
      :result="won ? 'won' : 'lost'"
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
  { size: 3, label: 'Easy', kicker: '- Casual -', tone: 'casual', limit: 90 },
  { size: 4, label: 'Medium', kicker: '- Classic -', tone: 'classic', limit: 180 },
  { size: 5, label: 'Hard', kicker: '- Intense -', tone: 'intense', limit: 300 },
  { size: 6, label: 'Expert', kicker: '- Savage -', tone: 'savage', limit: 420 }
]

const activeTab = ref('play')
const screen = ref('menu')
const difficulty = ref(3)
const board = ref([])
const moves = ref(0)
const time = ref(90)
const won = ref(false)
const gameOver = ref(false)
const history = ref([])
const scores = ref([])
const sfxEnabled = ref(true)
const musicEnabled = ref(true)

let timer
let audioContext
let musicTimer

const size = computed(() => Number(difficulty.value))
const currentDifficulty = computed(() => (
  difficulties.find((option) => option.size === size.value) || difficulties[0]
))
const elapsedTime = computed(() => Math.max(0, currentDifficulty.value.limit - time.value))
const bestScore = computed(() => scores.value[0]?.time ?? null)
const awards = computed(() => [
  {
    icon: 'KEY',
    title: 'First Step',
    description: 'Complete your first puzzle',
    unlocked: scores.value.length > 0
  },
  {
    icon: 'BOLT',
    title: 'Speed Master',
    description: 'Finish in under 60 seconds',
    unlocked: scores.value.some((score) => score.time < 60)
  },
  {
    icon: 'MIND',
    title: 'Smart Mover',
    description: 'Use fewer than 20 moves on Easy',
    unlocked: scores.value.some((score) => score.size === 3 && score.moves < 20)
  },
  {
    icon: '100',
    title: 'Century Club',
    description: 'Solve 10 puzzles',
    unlocked: scores.value.length >= 10
  },
  {
    icon: 'CROWN',
    title: 'Puzzle King',
    description: 'Solve an Expert puzzle',
    unlocked: scores.value.some((score) => score.size === 6)
  },
  {
    icon: 'TARGET',
    title: 'Grid Warrior',
    description: 'Solve a Medium puzzle',
    unlocked: scores.value.some((score) => score.size === 4)
  }
])

const getAudioContext = () => {
  if (typeof window === 'undefined') return null

  const AudioContextConstructor = window.AudioContext || window.webkitAudioContext
  if (!AudioContextConstructor) return null

  if (!audioContext) audioContext = new AudioContextConstructor()
  if (audioContext.state === 'suspended') audioContext.resume()

  return audioContext
}

const playTone = ({ frequency, duration = 0.08, delay = 0, type = 'sine', volume = 0.045 }) => {
  if (!sfxEnabled.value) return

  const context = getAudioContext()
  if (!context) return

  const oscillator = context.createOscillator()
  const gain = context.createGain()
  const start = context.currentTime + delay
  const end = start + duration

  oscillator.type = type
  oscillator.frequency.setValueAtTime(frequency, start)
  gain.gain.setValueAtTime(0.0001, start)
  gain.gain.exponentialRampToValueAtTime(volume, start + 0.012)
  gain.gain.exponentialRampToValueAtTime(0.0001, end)

  oscillator.connect(gain)
  gain.connect(context.destination)
  oscillator.start(start)
  oscillator.stop(end + 0.03)
}

const playMusicTone = ({ frequency, start, duration, volume = 0.012, type = 'sine' }) => {
  const context = getAudioContext()
  if (!context || !musicEnabled.value) return

  const oscillator = context.createOscillator()
  const gain = context.createGain()
  const filter = context.createBiquadFilter()
  const end = start + duration

  oscillator.type = type
  oscillator.frequency.setValueAtTime(frequency, start)
  filter.type = 'lowpass'
  filter.frequency.setValueAtTime(900, start)
  gain.gain.setValueAtTime(0.0001, start)
  gain.gain.exponentialRampToValueAtTime(volume, start + 0.35)
  gain.gain.setValueAtTime(volume, Math.max(start + 0.36, end - 0.55))
  gain.gain.exponentialRampToValueAtTime(0.0001, end)

  oscillator.connect(filter)
  filter.connect(gain)
  gain.connect(context.destination)
  oscillator.start(start)
  oscillator.stop(end + 0.04)
}

const scheduleMusicLoop = () => {
  const context = getAudioContext()
  if (!context || !musicEnabled.value) return

  const start = context.currentTime + 0.08
  const chords = [
    [261.63, 329.63, 392.0],
    [220.0, 329.63, 392.0],
    [246.94, 293.66, 369.99],
    [196.0, 293.66, 349.23]
  ]
  const melody = [659.25, 587.33, 523.25, 440.0]

  chords.forEach((chord, chordIndex) => {
    const chordStart = start + chordIndex * 1.8
    chord.forEach((frequency) => {
      playMusicTone({ frequency, start: chordStart, duration: 1.65, volume: 0.0065, type: 'sine' })
    })
    playMusicTone({
      frequency: melody[chordIndex],
      start: chordStart + 0.9,
      duration: 0.82,
      volume: 0.0075,
      type: 'triangle'
    })
  })
}

const startMusic = () => {
  if (!musicEnabled.value || musicTimer) return

  scheduleMusicLoop()
  musicTimer = window.setInterval(scheduleMusicLoop, 7200)
}

const stopMusic = () => {
  clearInterval(musicTimer)
  musicTimer = null
}

const playVoiceRumble = () => {
  if (!sfxEnabled.value) return

  const context = getAudioContext()
  if (!context) return

  const start = context.currentTime
  const end = start + 4.1
  const master = context.createGain()
  const filter = context.createBiquadFilter()

  filter.type = 'lowpass'
  filter.frequency.setValueAtTime(180, start)
  master.gain.setValueAtTime(0.0001, start)
  master.gain.exponentialRampToValueAtTime(0.032, start + 0.22)
  master.gain.setValueAtTime(0.032, end - 0.5)
  master.gain.exponentialRampToValueAtTime(0.0001, end)
  filter.connect(master)
  master.connect(context.destination)

  ;[
    { frequency: 43, type: 'sawtooth' },
    { frequency: 58, type: 'triangle' },
    { frequency: 86, type: 'sine' }
  ].forEach(({ frequency, type }) => {
    const oscillator = context.createOscillator()
    oscillator.type = type
    oscillator.frequency.setValueAtTime(frequency, start)
    oscillator.frequency.exponentialRampToValueAtTime(frequency * 0.72, end)
    oscillator.connect(filter)
    oscillator.start(start)
    oscillator.stop(end + 0.05)
  })
}

const speakGameOverTaunt = () => {
  if (!sfxEnabled.value || typeof window === 'undefined' || !window.speechSynthesis) return

  window.speechSynthesis.cancel()
  playVoiceRumble()

  const utterance = new SpeechSynthesisUtterance('Haaa... haaa... haaa... Pathetic.')
  const voices = window.speechSynthesis.getVoices()
  const deepVoice = voices.find((voice) => /david|mark|daniel|alex|male|english/i.test(voice.name))

  utterance.voice = deepVoice || null
  utterance.volume = 1
  utterance.rate = 0.34
  utterance.pitch = 0.01

  window.speechSynthesis.speak(utterance)
}

const playSfx = (name) => {
  const sounds = {
    tab: [
      { frequency: 420, duration: 0.045, type: 'triangle' },
      { frequency: 560, duration: 0.055, delay: 0.035, type: 'triangle' }
    ],
    select: [
      { frequency: 360, duration: 0.055, type: 'square', volume: 0.025 },
      { frequency: 620, duration: 0.075, delay: 0.045, type: 'triangle' }
    ],
    start: [
      { frequency: 330, duration: 0.06, type: 'triangle' },
      { frequency: 495, duration: 0.07, delay: 0.055, type: 'triangle' },
      { frequency: 660, duration: 0.09, delay: 0.11, type: 'triangle' }
    ],
    move: [
      { frequency: 520, duration: 0.04, type: 'square', volume: 0.025 },
      { frequency: 760, duration: 0.05, delay: 0.035, type: 'triangle', volume: 0.035 }
    ],
    invalid: [
      { frequency: 150, duration: 0.12, type: 'sawtooth', volume: 0.025 }
    ],
    undo: [
      { frequency: 540, duration: 0.05, type: 'triangle' },
      { frequency: 340, duration: 0.075, delay: 0.04, type: 'triangle' }
    ],
    hint: [
      { frequency: 880, duration: 0.055, type: 'sine' },
      { frequency: 1180, duration: 0.1, delay: 0.055, type: 'sine', volume: 0.035 }
    ],
    tick: [
      { frequency: 980, duration: 0.045, type: 'square', volume: 0.025 },
      { frequency: 490, duration: 0.035, delay: 0.055, type: 'square', volume: 0.018 }
    ],
    timeout: [
      { frequency: 196, duration: 0.18, type: 'sawtooth', volume: 0.04 },
      { frequency: 123, duration: 0.32, delay: 0.16, type: 'sawtooth', volume: 0.035 },
      { frequency: 82, duration: 0.52, delay: 0.42, type: 'triangle', volume: 0.05 },
      { frequency: 41, duration: 1.1, delay: 0.72, type: 'sine', volume: 0.04 }
    ],
    victory: [
      { frequency: 440, duration: 0.08, type: 'triangle' },
      { frequency: 554, duration: 0.08, delay: 0.08, type: 'triangle' },
      { frequency: 659, duration: 0.08, delay: 0.16, type: 'triangle' },
      { frequency: 880, duration: 0.22, delay: 0.24, type: 'triangle', volume: 0.05 }
    ]
  }

  sounds[name]?.forEach(playTone)
}

const toggleSfx = () => {
  sfxEnabled.value = !sfxEnabled.value
  localStorage.setItem('numpuz-sfx', String(sfxEnabled.value))
  if (sfxEnabled.value) playSfx('select')
}

const toggleMusic = () => {
  musicEnabled.value = !musicEnabled.value
  localStorage.setItem('numpuz-music', String(musicEnabled.value))

  if (musicEnabled.value) {
    playSfx('select')
    startMusic()
  } else {
    stopMusic()
  }
}

const setActiveTab = (tab) => {
  if (activeTab.value !== tab) playSfx('tab')
  activeTab.value = tab
}

const selectDifficulty = (nextDifficulty) => {
  if (difficulty.value !== nextDifficulty) playSfx('select')
  difficulty.value = nextDifficulty
}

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

const endGame = () => {
  clearInterval(timer)
  gameOver.value = true
  playSfx('timeout')
  speakGameOverTaunt()
}

const startTimer = () => {
  clearInterval(timer)
  timer = setInterval(() => {
    time.value = Math.max(0, time.value - 1)

    if (time.value > 0 && time.value <= 10) playSfx('tick')
    if (time.value === 0) endGame()
  }, 1000)
}

const startGame = () => {
  playSfx('start')
  startMusic()
  shuffleBoard()
  moves.value = 0
  time.value = currentDifficulty.value.limit
  won.value = false
  gameOver.value = false
  history.value = []
  screen.value = 'game'
  startTimer()
}

const restartGame = () => {
  startGame()
}

const goHome = () => {
  playSfx('tab')
  clearInterval(timer)
  screen.value = 'menu'
  activeTab.value = 'play'
  won.value = false
  gameOver.value = false
}

const moveTile = (index) => {
  if (won.value || gameOver.value) return

  const emptyIndex = board.value.indexOf(0)
  const sameRow = Math.floor(index / size.value) === Math.floor(emptyIndex / size.value)
  const isHorizontal = sameRow && Math.abs(index - emptyIndex) === 1
  const isVertical = Math.abs(index - emptyIndex) === size.value

  if (!isHorizontal && !isVertical) {
    playSfx('invalid')
    return
  }

  history.value.push([...board.value])
  ;[board.value[index], board.value[emptyIndex]] = [board.value[emptyIndex], board.value[index]]
  moves.value++
  playSfx('move')
  checkWin()
}

const checkWin = () => {
  if (JSON.stringify(board.value) !== JSON.stringify(solvedBoard())) return

  won.value = true
  clearInterval(timer)
  saveScore()
  playSfx('victory')
}

const undoMove = () => {
  if (gameOver.value || won.value) return

  const previous = history.value.pop()
  if (!previous) {
    playSfx('invalid')
    return
  }

  board.value = previous
  moves.value = Math.max(0, moves.value - 1)
  playSfx('undo')
}

const showHint = () => {
  if (gameOver.value || won.value) return

  playSfx('hint')
  const nextTile = board.value.find((tile, index) => tile !== 0 && tile !== solvedBoard()[index])
  if (nextTile) window.alert(`Look for a move that brings ${nextTile} closer to its home spot.`)
}

const saveScore = () => {
  const nextScores = [
    ...scores.value,
    {
      id: globalThis.crypto?.randomUUID?.() || String(Date.now()),
      size: size.value,
      difficulty: currentDifficulty.value.label,
      moves: moves.value,
      time: elapsedTime.value
    }
  ]
    .sort((a, b) => a.time - b.time || a.moves - b.moves)
    .slice(0, 8)

  scores.value = nextScores
  localStorage.setItem('numpuz-scores', JSON.stringify(nextScores))
}

const loadPreferences = () => {
  sfxEnabled.value = localStorage.getItem('numpuz-sfx') !== 'false'
  musicEnabled.value = localStorage.getItem('numpuz-music') !== 'false'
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

onMounted(() => {
  loadPreferences()
  loadScores()
})

onBeforeUnmount(() => {
  clearInterval(timer)
  stopMusic()
  window.speechSynthesis?.cancel()
  audioContext?.close()
})
</script>



