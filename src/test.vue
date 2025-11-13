<script setup lang="ts">
import { ref } from 'vue'

defineProps<{
  msg: string
}>()

const counter = ref(0)

const increment = () => {
  counter.value++
}

const decrement = () => {
  counter.value--
}
</script>

<template>
  <h1>Test</h1>
  <p>{{ msg }}</p>
  <div>
    <p>Counter: {{ counter }}</p>
    <button @click="increment">+</button>
    <button @click="decrement">-</button>
  </div>
</template>

<style scoped></style>
