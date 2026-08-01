<template>
  <main>
    <h1>Backfill Fixture</h1>
    <button @click="count++">count: {{ count }}</button>
  </main>
</template>
<script setup>
import { ref } from 'vue'
const count = ref(0)
</script>
