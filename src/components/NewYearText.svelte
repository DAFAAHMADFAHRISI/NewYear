<script>
  export let show = false;
  export let currentYear = new Date().getFullYear();
  export let targetYear = new Date().getFullYear() + 1;
</script>

{#if show}
  <div class="text-container">
    <h1 class="new-year-text">Happy New Year</h1>
    <div class="year-range">{currentYear} - {targetYear}</div>
  </div>
{/if}

<style>
  .text-container {
    position: relative;
    z-index: 20;
    text-align: center;
  }

  .new-year-text {
    font-size: 4rem;
    font-weight: bold;
    background: linear-gradient(
      45deg,
      #ff0080,
      #ff8c00,
      #ffd700,
      #32cd32,
      #00ced1,
      #1e90ff,
      #8a2be2,
      #ff1493,
      #00ff00,
      #ffff00,
      #ff4500,
      #ff69b4
    );
    background-size: 400% 400%;
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
    animation: 
      gradient 2s ease infinite,
      glow 1.5s ease-in-out infinite,
      bounce 1s ease-in-out,
      shake 0.5s ease-in-out infinite;
    text-shadow: 
      0 0 10px rgba(255, 0, 128, 0.8),
      0 0 20px rgba(255, 140, 0, 0.6),
      0 0 30px rgba(255, 215, 0, 0.4),
      0 0 40px rgba(50, 205, 50, 0.3),
      0 0 50px rgba(0, 206, 209, 0.2);
    letter-spacing: 5px;
    filter: drop-shadow(0 0 30px rgba(255, 255, 255, 0.5));
    margin-bottom: 20px;
  }

  .year-range {
    font-size: 2.5rem;
    font-weight: 600;
    color: rgba(255, 255, 255, 0.9);
    text-shadow: 
      0 0 10px rgba(255, 255, 255, 0.6),
      0 0 20px rgba(255, 255, 255, 0.4),
      0 0 30px rgba(255, 255, 255, 0.2);
    letter-spacing: 3px;
    animation: fadeIn 1s ease-in-out;
  }

  @keyframes gradient {
    0% {
      background-position: 0% 50%;
    }
    50% {
      background-position: 100% 50%;
    }
    100% {
      background-position: 0% 50%;
    }
  }

  @keyframes glow {
    0%, 100% {
      filter: brightness(1);
    }
    50% {
      filter: brightness(1.5);
    }
  }

  @keyframes bounce {
    0% {
      transform: scale(0) rotate(-10deg);
      opacity: 0;
    }
    50% {
      transform: scale(1.15) rotate(5deg);
    }
    100% {
      transform: scale(1) rotate(0deg);
      opacity: 1;
    }
  }

  @keyframes shake {
    0%, 100% {
      transform: translateX(0) translateY(0);
    }
    25% {
      transform: translateX(-2px) translateY(2px);
    }
    75% {
      transform: translateX(2px) translateY(-2px);
    }
  }

  @keyframes fadeIn {
    0% {
      opacity: 0;
      transform: translateY(20px);
    }
    100% {
      opacity: 1;
      transform: translateY(0);
    }
  }

  @media (max-width: 768px) {
    .new-year-text {
      font-size: 2rem;
      letter-spacing: 2px;
      margin-bottom: 15px;
    }

    .year-range {
      font-size: 1.5rem;
      letter-spacing: 2px;
    }
  }
</style>