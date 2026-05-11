<template>
  <div class="container">
    <HeaderBar
      :moves="moves"
      :time="time"
      :difficulty="difficulty"
      @restart="restartGame"
    />

    <div class="controls">
      <select v-model="difficulty" @change="startGame">
        <option value="3">Easy 3x3</option>
        <option value="4">Medium 4x4</option>
        <option value="5">Hard 5x5</option>
        <option value="6">Expert 6x6</option>
      </select>

      <button @click="undoMove">Undo</button>
      <button @click="showHint">Hint</button>
    </div>

    <GameBoard
      :board="board"
      :size="size"
      @move="moveTile"
    />

    <VictoryModal
      v-if="won"
      :moves="moves"
      :time="time"
      @restart="restartGame"
    />
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import GameBoard from '../components/GameBoard.vue'
import HeaderBar from '../components/HeaderBar.vue'
import VictoryModal from '../components/VictoryModal.vue'

const difficulty = ref(3)
const size = computed(() => Number(difficulty.value))

const board = ref([])
const moves = ref(0)
const time = ref(0)
const won = ref(false)
const history = ref([])

let timer

const solvedBoard = () => {
  const arr = []

  for (let i = 1; i < size.value * size.value; i++) {
    arr.push(i)
  }

  arr.push(0)

  return arr
}

const shuffleBoard = () => {
  const arr = solvedBoard()

  for (let i = arr.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1))
    ;[arr[i], arr[j]] = [arr[j], arr[i]]
  }

  board.value = arr
}

const startGame = () => {
  clearInterval(timer)

  shuffleBoard()

  moves.value = 0
  time.value = 0
  won.value = false
  history.value = []

  timer = setInterval(() => {
    time.value++
  }, 1000)
}

const restartGame = () => {
  startGame()
}

const moveTile = (index) => {
  const emptyIndex = board.value.indexOf(0)

  const validMoves = [
    emptyIndex - 1,
    emptyIndex + 1,
    emptyIndex - size.value,
    emptyIndex + size.value
  ]

  if (!validMoves.includes(index)) return

  history.value.push([...board.value])

  ;[board.value[index], board.value[emptyIndex]] =
    [board.value[emptyIndex], board.value[index]]

  moves.value++

  checkWin()
}

const checkWin = () => {
  const solved = solvedBoard()

  if (JSON.stringify(board.value) === JSON.stringify(solved)) {
    won.value = true
    clearInterval(timer)
  }
}

const undoMove = () => {
  if (history.value.length > 0) {
    board.value = history.value.pop()
    moves.value--
  }
}

const showHint = () => {
  alert('Try moving tiles closer to their correct position.')
}

onMounted(() => {
  startGame()
})
</script>