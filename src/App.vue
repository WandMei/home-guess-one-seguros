<template>
  <div class="app-layout">
    <HeroPanel />
    <LoginPanel />
  </div>
</template>

<script setup>
import HeroPanel from './components/HeroPanel.vue'
import LoginPanel from './components/LoginPanel.vue'
</script>

<style scoped>
.app-layout {
  display: flex;
  width: 100%;
  height: 100vh;
  overflow: hidden;
  position: relative;
}
</style>
