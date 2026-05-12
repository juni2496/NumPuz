<template>
  <div
    class="board"
    :style="{
      gridTemplateColumns: `repeat(${size}, 1fr)`
    }"
  >
    <Tile
      v-for="(tile, index) in board"
      :key="`${tile}-${index}`"
      :number="tile"
      @click="$emit('move', index)"
    />
  </div>
</template>

<script setup>
import Tile from './Tile.vue'

defineProps({
  board: Array,
  size: Number
})

defineEmits(['move'])
</script>

