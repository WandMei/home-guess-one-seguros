<template>
  <canvas ref="canvas" class="particles-canvas"></canvas>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue'

const canvas = ref(null)
let ctx = null
let animationId = null
let particles = []
let mouse = { x: -1000, y: -1000 }

// Configurações
const particleCount = 120
const connectDistance = 120
const mouseRadius = 150
const baseColor = '182, 244, 83' // #b6f453

class Particle {
  constructor(x, y, angle) {
    this.baseX = x
    this.baseY = y
    this.x = x
    this.y = y
    this.vx = (Math.random() - 0.5) * 0.5
    this.vy = (Math.random() - 0.5) * 0.5
    this.size = Math.random() * 3 + 2
    this.angle = angle
    this.rotation = Math.random() * Math.PI * 2
    this.rotationSpeed = (Math.random() - 0.5) * 0.05
  }

  update() {
    // Interação com o mouse (repulsão suave)
    const dx = mouse.x - this.x
    const dy = mouse.y - this.y
    const distance = Math.sqrt(dx * dx + dy * dy)

    if (distance < mouseRadius) {
      const forceDirectionX = dx / distance
      const forceDirectionY = dy / distance
      const force = (mouseRadius - distance) / mouseRadius
      const directionX = forceDirectionX * force * -2
      const directionY = forceDirectionY * force * -2
      
      this.x += directionX
      this.y += directionY
    }

    // Retorno à posição base
    this.x += (this.baseX - this.x) * 0.02
    this.y += (this.baseY - this.y) * 0.02

    // Movimento orbital suave
    this.angle += 0.005
    this.baseX += Math.cos(this.angle) * 0.5
    this.baseY += Math.sin(this.angle) * 0.5

    this.rotation += this.rotationSpeed
  }

  draw() {
    ctx.save()
    ctx.translate(this.x, this.y)
    ctx.rotate(this.rotation)
    ctx.beginPath()
    // Desenha um triângulo
    ctx.moveTo(0, -this.size)
    ctx.lineTo(this.size * 0.866, this.size * 0.5)
    ctx.lineTo(-this.size * 0.866, this.size * 0.5)
    ctx.closePath()
    ctx.fillStyle = `rgba(${baseColor}, 0.8)`
    ctx.fill()
    ctx.restore()
  }
}

function init() {
  particles = []
  const cx = canvas.value.width / 2
  const cy = canvas.value.height / 2
  
  // Golden angle
  const goldenAngle = Math.PI * (3 - Math.sqrt(5))
  const hollowRadius = 140
  
  for (let i = 0; i < particleCount; i++) {
    const r = hollowRadius + Math.sqrt(i) * 28 // Espaçamento da espiral com centro vazado
    const theta = i * goldenAngle
    const x = cx + r * Math.cos(theta)
    const y = cy + r * Math.sin(theta)
    
    particles.push(new Particle(x, y, theta))
  }
}

function animate() {
  ctx.clearRect(0, 0, canvas.value.width, canvas.value.height)

  for (let i = 0; i < particles.length; i++) {
    particles[i].update()
    particles[i].draw()

    // Conexões (Constelação)
    for (let j = i; j < particles.length; j++) {
      const dx = particles[i].x - particles[j].x
      const dy = particles[i].y - particles[j].y
      const distance = Math.sqrt(dx * dx + dy * dy)

      if (distance < connectDistance) {
        ctx.beginPath()
        ctx.strokeStyle = `rgba(${baseColor}, ${1 - distance / connectDistance})`
        ctx.lineWidth = 1
        ctx.moveTo(particles[i].x, particles[i].y)
        ctx.lineTo(particles[j].x, particles[j].y)
        ctx.stroke()
      }
    }
  }

  animationId = requestAnimationFrame(animate)
}

function handleResize() {
  if (canvas.value && canvas.value.parentElement) {
    canvas.value.width = canvas.value.parentElement.offsetWidth
    canvas.value.height = canvas.value.parentElement.offsetHeight
    init()
  }
}

function handleMouseMove(e) {
  // Ajusta as coordenadas do mouse considerando a posição do canvas na tela
  const rect = canvas.value.getBoundingClientRect()
  mouse.x = e.clientX - rect.left
  mouse.y = e.clientY - rect.top
}

function handleMouseLeave() {
  mouse.x = -1000
  mouse.y = -1000
}

onMounted(() => {
  ctx = canvas.value.getContext('2d')
  handleResize()
  window.addEventListener('resize', handleResize)
  window.addEventListener('mousemove', handleMouseMove)
  window.addEventListener('mouseleave', handleMouseLeave)
  animate()
})

onBeforeUnmount(() => {
  window.removeEventListener('resize', handleResize)
  window.removeEventListener('mousemove', handleMouseMove)
  window.removeEventListener('mouseleave', handleMouseLeave)
  cancelAnimationFrame(animationId)
})
</script>

<style scoped>
.particles-canvas {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: 0;
  pointer-events: auto; /* Permite captar o mouse */
}
</style>
