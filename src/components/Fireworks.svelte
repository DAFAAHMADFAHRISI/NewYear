<script>
  import { onMount, onDestroy } from 'svelte';
  export let active = false;

  let particles = [];
  let animationFrameId;
  let explosionInterval;
  let frameCount = 0;
  const MAX_PARTICLES = 80;

  const brightColors = [
    '#FF0080', '#FF8C00', '#FFD700', '#32CD32', '#00CED1',
    '#1E90FF', '#8A2BE2', '#FF1493', '#00FF00', '#FFFF00',
    '#FF4500', '#FF69B4', '#00FA9A', '#00BFFF', '#9370DB'
  ];

  function createParticle(x, y, isExplosion = false) {
    const angle = Math.random() * Math.PI * 2;
    const speed = isExplosion ? Math.random() * 7 + 3 : Math.random() * 5 + 1;
    const color = brightColors[Math.floor(Math.random() * brightColors.length)];
    
    return {
      x: x || Math.random() * window.innerWidth,
      y: y || Math.random() * window.innerHeight,
      vx: Math.cos(angle) * speed,
      vy: Math.sin(angle) * speed,
      color: color,
      size: isExplosion ? Math.random() * 5 + 2 : Math.random() * 3 + 1.5,
      life: 1,
      decay: Math.random() * 0.025 + 0.01
    };
  }

  function createExplosion(x, y) {
    const particleCount = Math.floor(Math.random() * 20) + 15;
    return Array.from({ length: particleCount }, () => createParticle(x, y, true));
  }

  function initParticles() {
    particles = Array.from({ length: 40 }, () => createParticle());
  }

  function addRandomExplosion() {
    if (!active || particles.length >= MAX_PARTICLES) return;
    const x = Math.random() * window.innerWidth;
    const y = Math.random() * window.innerHeight;
    const newParticles = createExplosion(x, y);
    particles = [...particles, ...newParticles].slice(0, MAX_PARTICLES);
  }

  function animateParticles() {
    if (!active) return;
    
    frameCount++;
    
    particles = particles.map(p => ({
      ...p,
      x: p.x + p.vx,
      y: p.y + p.vy,
      vx: p.vx * 0.98,
      vy: p.vy * 0.98,
      life: p.life - p.decay,
      size: p.size * 0.995
    })).filter(p => p.life > 0 && p.size > 0.3);

    if (particles.length < 50 && frameCount % 60 === 0) {
      particles.push(...Array.from({ length: 10 }, () => createParticle()));
    }

    if (particles.length > MAX_PARTICLES) {
      particles = particles.slice(0, MAX_PARTICLES);
    }

    animationFrameId = requestAnimationFrame(animateParticles);
  }

  $: if (active) {
    initParticles();
    frameCount = 0;
    if (animationFrameId) cancelAnimationFrame(animationFrameId);
    if (explosionInterval) clearInterval(explosionInterval);
    animationFrameId = requestAnimationFrame(animateParticles);
    explosionInterval = setInterval(addRandomExplosion, 1000);
  } else {
    if (animationFrameId) {
      cancelAnimationFrame(animationFrameId);
      animationFrameId = null;
    }
    if (explosionInterval) {
      clearInterval(explosionInterval);
      explosionInterval = null;
    }
    particles = [];
  }

  onDestroy(() => {
    if (animationFrameId) cancelAnimationFrame(animationFrameId);
    if (explosionInterval) clearInterval(explosionInterval);
  });
</script>

{#if active}
  <div class="fireworks-container">
    {#each particles as particle, i (i)}
      <div
        class="particle"
        style="left: {particle.x}px; top: {particle.y}px; background: {particle.color}; opacity: {particle.life}; width: {particle.size}px; height: {particle.size}px; box-shadow: 0 0 {particle.size * 2}px {particle.color}, 0 0 {particle.size * 4}px {particle.color};"
      ></div>
    {/each}
  </div>
{/if}

<style>
  .fireworks-container {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    pointer-events: none;
    z-index: 10;
    overflow: hidden;
  }

  .particle {
    position: absolute;
    border-radius: 50%;
    animation: sparkle 0.5s ease-out;
    transform-origin: center;
    will-change: transform, opacity;
  }

  @keyframes sparkle {
    0% {
      transform: scale(0) rotate(0deg);
    }
    50% {
      transform: scale(1.8) rotate(180deg);
    }
    100% {
      transform: scale(1) rotate(360deg);
    }
  }

  @keyframes pulse {
    0%, 100% {
      transform: scale(1);
    }
    50% {
      transform: scale(1.2);
    }
  }
</style>