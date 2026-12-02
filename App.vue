<script setup>
import { ref } from 'vue'

const count = ref(0)
</script>

<template>
  <main class="page">
    <h1>你好，Vue 👋</h1>
    <p>这是一个最简的 Vue 3 + Vite 项目。</p>
    <button @click="count++">点击次数：{{ count }}</button>
  </main>
</template>

<style>
body {
  margin: 0;
  font-family: system-ui, -apple-system, "Segoe UI", sans-serif;
  background: #f6f7fb;
}

.page {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 12px;
  color: #2c3e50;
}

button {
  padding: 8px 16px;
  font-size: 14px;
  border: none;
  border-radius: 6px;
  background: #e53935;
  color: #fff;
  cursor: pointer;
}

button:hover {
  background: #c62828;
}
</style>
