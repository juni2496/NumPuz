<template>
  <div
    class="tile"
    :class="{ empty: number === 0 }"
  >
    {{ number !== 0 ? number : '' }}
  </div>
</template>

<script setup>
defineProps({
  number: Number
})
</script>