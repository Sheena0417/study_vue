<script setup lang="ts">
  import { ref } from 'vue';

  const message = ref('Hello Vue');
</script>

<template>
  <p>{{ message }}</p>
  <button @click="message = 'Let\'s change it!'">change message</button>
</template>

<style scoped></style>
