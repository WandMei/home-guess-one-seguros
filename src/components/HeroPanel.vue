<template>
  <section class="hero-panel" aria-hidden="true">
    <ParticlesBackground />
    <div class="hero-content">
      <GuessLogo variant="full" theme="dark" />
      <p class="hero-tagline">
        <h5>A conexão inteligente entre tecnologia <br> proteção e segurança para o mercado imobiliário</h5>
      </p>
    </div>
    <div class="hero-footer">
      <p>Imobiliárias, corretores e seguradoras conectados<br>com inteligência, segurança e velocidade</p>
    </div>

    <!-- Container de parceiros no canto inferior direito -->
    <div class="partners-container">
      <div class="partner-item chave-garantida-item">
        <img src="/chave-garantida-logo.png" alt="Chave Garantida" class="partner-logo chave-logo" />
        <span class="partner-text">Partners Business</span>
      </div>
    </div>
    <!-- Container de seguradoras no canto inferior esquerdo -->
    <div class="seguradoras-container">
      <div class="partner-item seguradoras-item">
        <img src="/logos-seguradoras.png" alt="Seguradoras" class="partner-logo seguradoras-logo" />
        <span class="seguradoras-text">Seguradoras Parceiras</span>
      </div>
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
  background: linear-gradient(rgba(0, 0, 0, 0.34), rgba(0, 0, 0, 0.53)), url('/background.png');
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
  text-align: center;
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

/* Área dos Parceiros no Canto Inferior Direito */
.partners-container {
  position: absolute;
  bottom: 64px;
  right: 40px;
  display: flex;
  align-items: center;
  gap: 32px;
  z-index: 10;
  
  /* Parâmetros (variáveis) para ajuste de tamanho facilitado */
  --chave-logo-width: 200px;
  --seguradoras-logo-width: 180px;
  --partner-text-size: 12px;
}

.seguradoras-container {
  position: absolute;
  bottom: 32px;
  left: 40px;
  display: flex;
  align-items: center;
  gap: 32px;
  z-index: 10;

    /* Parâmetros (variáveis) para ajuste de tamanho facilitado */
  --seguradoras-text-size: 10px;
}

.partner-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
}

.chave-logo {
  width: var(--chave-logo-width);
  height: auto;
  object-fit: contain;
}

.seguradoras-logo {
  width: var(--seguradoras-logo-width);
  height: 240px;
  object-fit: contain;
}

.partner-text {
  font-family: var(--font-poppins, 'Poppins', sans-serif);
  font-size: var(--partner-text-size);
  color: rgba(255, 255, 255, 0.8);
  margin-top: 1pxx;
  letter-spacing: 0.5px;
  text-transform: uppercase;
  font-weight: 500;
}

.seguradoras-text {
  font-family: var(--font-poppins, 'Poppins', sans-serif);
  font-size: var(--seguradoras-text-size);
  color: rgba(255, 255, 255, 0.8);
  margin-top: 1pxx;
  letter-spacing: 0.5px;
  text-transform: uppercase;
  font-weight: 500;
}

@media (max-width: 768px) {
  .hero-panel {
    display: none;
  }
}
</style>
