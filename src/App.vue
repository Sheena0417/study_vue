<script setup lang="ts">
  import { ref } from 'vue';

  const message = ref('Hello Vue');
  const count = ref(0);
</script>

<template>
  <p>{{ message }}</p>
  <p>Counter: {{ count }}</p>
  <button @click="message = 'Let\'s change it!'">change message</button>
  <button @click="count++">add counter</button>
</template>

<style scoped></style>
