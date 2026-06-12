<script setup lang="ts">
  import { ref } from 'vue';

  const message = ref('Hello Vue');
  const count = ref(0);
  const isOn = ref(false);
  const inputText = ref('');
</script>

<template>
  <p>{{ message }}</p>
  <button @click="message = 'Let\'s change it!'">change message</button>

  <p>Counter: {{ count }}</p>
  <button @click="count++">add counter</button>

  <p>Status: {{ isOn ? 'on' : 'off' }}</p>
  <button @click="isOn = !isOn">toggle</button>

  <p>Input Text: {{ inputText }}</p>
  <input v-model="inputText">
  <input v-model="inputText">
</template>

<style scoped></style>
