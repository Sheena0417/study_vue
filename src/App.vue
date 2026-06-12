<script setup lang="ts">
  import { ref } from 'vue';

  const message = ref('Hello Vue');
  const count = ref(0);
  const isOn = ref(false);
</script>

<template>
  <p>{{ message }}</p>
  <button @click="message = 'Let\'s change it!'">change message</button>

  <p>Counter: {{ count }}</p>
  <button @click="count++">add counter</button>

  <p>Status: {{ isOn ? 'on' : 'off' }}</p>
  <button @click="isOn = !isOn">toggle</button>
</template>

<style scoped></style>
