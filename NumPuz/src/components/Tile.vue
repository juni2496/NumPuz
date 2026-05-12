<template>
  <button class="tile" :class="{ empty: number === 0 }" type="button">
    {{ number !== 0 ? number : '' }}
  </button>
</template>

<script setup>
defineProps({
  number: Number
})
</script>

