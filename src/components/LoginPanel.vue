<template>
  <section class="login-panel">
    <!-- Header com logo -->
    <header class="login-header">
      <GuessLogo variant="vertical" />
    </header>

    <!-- Formulário de login -->
    <main class="login-main">
      <div class="login-form-wrapper">
        <h1 class="login-title">Guess One – Seguros</h1>
        <p class="login-subtitle">
          Conecte-se à produtividade! Faça o login na nossa plataforma interna
        </p>

        <form @submit.prevent="handleSubmit" class="login-form" novalidate>
          <!-- Campo Email -->
          <div class="form-group">
            <label for="email" class="form-label">Email</label>
            <input
              id="email"
              v-model="form.email"
              type="email"
              class="form-input"
              :class="{ 'input-error': errors.email }"
              placeholder="Digite aqui seu email"
              autocomplete="email"
            />
            <span v-if="errors.email" class="field-error">{{ errors.email }}</span>
          </div>

          <!-- Campo Senha -->
          <div class="form-group">
            <label for="password" class="form-label">Senha</label>
            <div class="input-wrapper">
              <input
                id="password"
                v-model="form.password"
                :type="showPassword ? 'text' : 'password'"
                class="form-input"
                :class="{ 'input-error': errors.password }"
                placeholder="Digite aqui sua senha"
                autocomplete="current-password"
              />
              <button
                type="button"
                class="toggle-password"
                @click="showPassword = !showPassword"
                :aria-label="showPassword ? 'Ocultar senha' : 'Mostrar senha'"
              >
                <!-- Eye Icon -->
                <svg v-if="!showPassword" xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                  <path d="M1 12s4-8 11-8 11 8 11 8-4 8-11 8-11-8-11-8z"/>
                  <circle cx="12" cy="12" r="3"/>
                </svg>
                <!-- Eye-off Icon -->
                <svg v-else xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                  <path d="M17.94 17.94A10.07 10.07 0 0112 20c-7 0-11-8-11-8a18.45 18.45 0 015.06-5.94M9.9 4.24A9.12 9.12 0 0112 4c7 0 11 8 11 8a18.5 18.5 0 01-2.16 3.19m-6.72-1.07a3 3 0 11-4.24-4.24"/>
                  <line x1="1" y1="1" x2="23" y2="23"/>
                </svg>
              </button>
            </div>
            <span v-if="errors.password" class="field-error">{{ errors.password }}</span>
          </div>

          <!-- Lembrar de mim + Esqueci a senha -->
          <div class="form-options">
            <label class="checkbox-label" for="remember">
              <input
                id="remember"
                v-model="form.remember"
                type="checkbox"
                class="form-checkbox"
              />
              <span class="checkbox-text">Lembrar de mim</span>
            </label>
            <button type="button" class="forgot-link" @click="handleForgot">
              Esqueci minha senha
            </button>
          </div>

          <!-- Botão Entrar -->
          <button
            id="btn-entrar"
            type="submit"
            class="btn-primary"
            :disabled="loading"
          >
            <span v-if="!loading">Entrar</span>
            <span v-else class="loading-dots">
              <span></span><span></span><span></span>
            </span>
          </button>

          <!-- Feedback de erro geral -->
          <div v-if="loginError" class="login-error-msg">
            {{ loginError }}
          </div>
        </form>
      </div>
    </main>

    <!-- Footer -->
    <footer class="login-footer">
      <p>2026 Guess One – todos os direitos reservados.</p>
      <div class="footer-icon">
        <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="#4dafda" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
          <circle cx="12" cy="12" r="10"/>
          <line x1="2" y1="12" x2="22" y2="12"/>
          <path d="M12 2a15.3 15.3 0 014 10 15.3 15.3 0 01-4 10 15.3 15.3 0 01-4-10 15.3 15.3 0 014-10z"/>
        </svg>
      </div>
    </footer>
  </section>
</template>

<script setup>
import { ref, reactive } from 'vue'
import GuessLogo from './GuessLogo.vue'

const showPassword = ref(false)
const loading = ref(false)
const loginError = ref('')

const form = reactive({
  email: '',
  password: '',
  remember: true,
})

const errors = reactive({
  email: '',
  password: '',
})

function validate() {
  errors.email = ''
  errors.password = ''
  let valid = true

  if (!form.email) {
    errors.email = 'O email é obrigatório.'
    valid = false
  } else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(form.email)) {
    errors.email = 'Informe um email válido.'
    valid = false
  }

  if (!form.password) {
    errors.password = 'A senha é obrigatória.'
    valid = false
  } else if (form.password.length < 6) {
    errors.password = 'A senha deve ter ao menos 6 caracteres.'
    valid = false
  }

  return valid
}

async function handleSubmit() {
  loginError.value = ''
  if (!validate()) return

  loading.value = true
  // Simula chamada de API
  await new Promise(resolve => setTimeout(resolve, 1500))
  loading.value = false
  loginError.value = 'Credenciais inválidas. Verifique seu email e senha.'
}

function handleForgot() {
  alert('Funcionalidade de recuperação de senha em desenvolvimento.')
}
</script>

<style scoped>
/* =====================
   Layout do Painel
===================== */
.login-panel {
  display: flex;
  flex-direction: column;
  width: 38%;
  min-width: 360px;
  max-width: 480px;
  background: rgba(255, 255, 255, 0.6);
  backdrop-filter: blur(24px);
  -webkit-backdrop-filter: blur(24px);
  border-left: 1px solid rgba(255, 255, 255, 0.8);
  box-shadow: -4px 0 24px rgba(0, 0, 0, 0.04);
  position: relative;
  z-index: 2;
  font-family: var(--font-poppins);
}

/* =====================
   Header
===================== */
.login-header {
  padding: 28px 40px 0;
}

/* =====================
   Main / Formulário
===================== */
.login-main {
  flex: 1;
  display: flex;
  align-items: center;
  padding: 0 40px;
}

.login-form-wrapper {
  width: 100%;
}

.login-title {
  font-size: 24px;
  font-weight: 700;
  color: var(--color-text-dark);
  margin-bottom: 6px;
  letter-spacing: -0.3px;
}

.login-subtitle {
  font-size: 13px;
  color: var(--color-text-muted);
  margin-bottom: 32px;
  line-height: 1.5;
}

/* =====================
   Form
===================== */
.login-form {
  display: flex;
  flex-direction: column;
  gap: 0;
}

.form-group {
  display: flex;
  flex-direction: column;
  margin-bottom: 16px;
}

.form-label {
  font-size: 13px;
  font-weight: 600;
  color: var(--color-text-label);
  margin-bottom: 6px;
}

.form-input {
  width: 100%;
  padding: 12px 14px;
  border: 1px solid var(--color-border);
  border-radius: var(--radius-sm);
  font-family: var(--font-poppins);
  font-size: 13px;
  color: var(--color-text-dark);
  background: rgba(255, 255, 255, 0.8);
  outline: none;
  transition: border-color var(--transition), box-shadow var(--transition);
}

.form-input::placeholder {
  color: #9ca3af;
  font-size: 13px;
}

.form-input:focus {
  border-color: var(--color-brand-blue);
  box-shadow: 0 0 0 3px rgba(30, 111, 168, 0.12);
}

.form-input.input-error {
  border-color: #ef4444;
  box-shadow: 0 0 0 3px rgba(239, 68, 68, 0.1);
}

.field-error {
  font-size: 11px;
  color: #ef4444;
  margin-top: 4px;
}

/* Input com ícone de olho */
.input-wrapper {
  position: relative;
}

.input-wrapper .form-input {
  padding-right: 42px;
}

.toggle-password {
  position: absolute;
  right: 12px;
  top: 50%;
  transform: translateY(-50%);
  background: none;
  border: none;
  cursor: pointer;
  color: #9ca3af;
  display: flex;
  align-items: center;
  padding: 2px;
  transition: color var(--transition);
}

.toggle-password:hover {
  color: var(--color-brand-blue);
}

/* =====================
   Options (checkbox + link)
===================== */
.form-options {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 20px;
}

.checkbox-label {
  display: flex;
  align-items: center;
  gap: 8px;
  cursor: pointer;
}

.form-checkbox {
  width: 15px;
  height: 15px;
  accent-color: var(--color-checkbox);
  cursor: pointer;
}

.checkbox-text {
  font-size: 13px;
  color: var(--color-text-label);
  user-select: none;
}

.forgot-link {
  background: none;
  border: none;
  font-family: var(--font-poppins);
  font-size: 13px;
  color: var(--color-link);
  cursor: pointer;
  text-decoration: underline;
  text-underline-offset: 2px;
  padding: 0;
  transition: color var(--transition);
}

.forgot-link:hover {
  color: var(--color-brand-dark);
}

/* =====================
   Botão Entrar
===================== */
.btn-primary {
  width: 100%;
  padding: 12px;
  background: var(--color-btn-primary);
  color: #fff;
  border: none;
  border-radius: var(--radius-sm);
  font-family: var(--font-poppins);
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
  letter-spacing: 0.3px;
  transition: background var(--transition), transform 0.1s ease, box-shadow var(--transition);
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  min-height: 44px;
}

.btn-primary:hover:not(:disabled) {
  background: var(--color-btn-hover);
  box-shadow: 0 4px 12px rgba(30, 58, 95, 0.35);
}

.btn-primary:active:not(:disabled) {
  transform: translateY(1px);
}

.btn-primary:disabled {
  opacity: 0.75;
  cursor: not-allowed;
}

/* Loading dots */
.loading-dots {
  display: flex;
  gap: 4px;
  align-items: center;
}

.loading-dots span {
  width: 6px;
  height: 6px;
  background: #fff;
  border-radius: 50%;
  animation: bounce 0.8s infinite;
}

.loading-dots span:nth-child(2) { animation-delay: 0.15s; }
.loading-dots span:nth-child(3) { animation-delay: 0.3s; }

@keyframes bounce {
  0%, 80%, 100% { transform: scale(0.6); opacity: 0.5; }
  40% { transform: scale(1); opacity: 1; }
}

/* Erro geral */
.login-error-msg {
  margin-top: 12px;
  padding: 10px 14px;
  background: #fef2f2;
  border: 1px solid #fecaca;
  border-radius: var(--radius-sm);
  color: #dc2626;
  font-size: 13px;
  text-align: center;
}

/* =====================
   Footer
===================== */
.login-footer {
  padding: 20px 40px;
  text-align: center;
  color: #9ca3af;
  font-size: 12px;
}

.footer-icon {
  margin-top: 6px;
  display: flex;
  justify-content: center;
}

/* =====================
   Responsivo
===================== */
@media (max-width: 768px) {
  .login-panel {
    width: 100%;
    max-width: 100%;
    min-width: 0;
    box-shadow: none;
  }

  .login-main {
    padding: 0 24px;
  }

  .login-header {
    padding: 24px 24px 0;
  }
}
</style>
