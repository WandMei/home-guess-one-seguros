<template>
  <section class="hero-panel" aria-hidden="true">
    <ParticlesBackground />
    <div class="hero-content">
      <GuessLogo variant="full" theme="dark" />
      <p class="hero-tagline">
        <h4>O match perfeito entre tecnologia e mercado imobiliário</h4>
      </p>
    </div>
    <div class="hero-footer">
      <p>A tecnologia que transforma o mercado imobiliário 
        <br> através da inteligência, integração e inovação</p>
    </div>
  </section>  
</template>

<script setup>
import GuessLogo from './GuessLogo.vue'
import ParticlesBackground from './ParticlesBackground.vue'
</script>

<style scoped>
.hero-panel {
  flex: 1;
  background: linear-gradient(rgba(0, 34, 51, 0.34), rgba(0, 34, 51, 0.53)), url('/background.png');
  background-size: cover;
  background-position: center;
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
  overflow: hidden;
  min-height: 100vh;
}

.hero-content {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 48px 56px;
  z-index: 1;
  position: relative;
  width: 100%;
  max-width: 700px;
}

.hero-tagline {
  margin-top: 1px;
  font-family: var(--font-poppins);
  font-size: 19px;
  font-weight: 200;
  color: rgba(255, 255, 255, 0.98);
  letter-spacing: 0.5px;
  text-align: left;
}

.hero-footer {
  position: absolute;
  bottom: 48px;
  left: 0;
  width: 100%;
  text-align: center;
  z-index: 2;
}

.hero-footer p {
  font-family: var(--font-poppins);
  font-size: 19px;
  font-weight: 300;
  color: rgba(255, 255, 255, 0.98);
  letter-spacing: 1px;
}

/* Sutis destaques de luz */
.hero-glow {
  position: absolute;
  border-radius: 50%;
  filter: blur(80px);
  pointer-events: none;
  z-index: 0;
}

.hero-glow--top {
  width: 320px;
  height: 320px;
  background: radial-gradient(circle, rgba(77, 175, 218, 0.18) 0%, transparent 70%);
  top: -60px;
  left: -60px;
}

.hero-glow--bottom {
  width: 260px;
  height: 260px;
  background: radial-gradient(circle, rgba(30, 111, 168, 0.12) 0%, transparent 70%);
  bottom: -40px;
  right: 40px;
}

@media (max-width: 768px) {
  .hero-panel {
    display: none;
  }
}
</style>
