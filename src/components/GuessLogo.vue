<template>
  <div class="guess-logo" :class="[variant]">
    <img v-if="variant === 'full'" :src="theme === 'dark' ? '/guess-logo-branca.png' : '/guess-logo.png'" alt="Guess Tech" class="logo-img full" />
    <img v-else-if="variant === 'small'" src="/guess-logo.png" alt="Guess Tech" class="logo-img small" />
    <img v-else-if="variant === 'icon'" src="/guess-logo.png" alt="Guess" class="logo-img icon" />
    <img v-else src="/guess-logo-vertical.png" alt="Guess Tech" class="logo-img vertical" />
  </div>
</template>

<script setup>
defineProps({
  variant: {
    type: String,
    default: 'full', // 'full' | 'small' | 'icon' | 'vertical'
  },
  theme: {
    type: String,
    default: 'light' // Not used for images directly, but kept for compatibility
  }
})
</script>

<style scoped>
.guess-logo {
  display: flex;
  align-items: center;
  justify-content: center;
}

.logo-img {
  object-fit: contain;
  max-width: 100%;
}

.full {
  height: 180px;
}

.small {
  height: 40px;
}

.icon {
  height: 48px;
}

.vertical {
  height: 96px;
}
</style>
