<script>
  import { onMount, onDestroy } from 'svelte';

  export let targetDate = '2026-01-01T00:00:00';

  let days = 0;
  let hours = 0;
  let minutes = 0;
  let seconds = 0;
  let isExpired = false;
  let interval;

  const targetDateMs = new Date(targetDate).getTime();

  function updateCountdown() {
    const now = new Date().getTime();
    const distance = targetDateMs - now;

    if (distance < 0) {
      isExpired = true;
      days = 0;
      hours = 0;
      minutes = 0;
      seconds = 0;
      return;
    }

    days = Math.floor(distance / (1000 * 60 * 60 * 24));
    hours = Math.floor((distance % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));
    minutes = Math.floor((distance % (1000 * 60 * 60)) / (1000 * 60));
    seconds = Math.floor((distance % (1000 * 60)) / 1000);
  }

  onMount(() => {
    updateCountdown();
    interval = setInterval(updateCountdown, 1000);
  });

  onDestroy(() => {
    if (interval) clearInterval(interval);
  });
</script>

{#if !isExpired}
  <div class="countdown-container">
    <div class="time-unit">
      <div class="number">{String(days).padStart(2, '0')}</div>
      <div class="label">Hari</div>
    </div>
    <div class="separator">:</div>
    <div class="time-unit">
      <div class="number">{String(hours).padStart(2, '0')}</div>
      <div class="label">Jam</div>
    </div>
    <div class="separator">:</div>
    <div class="time-unit">
      <div class="number">{String(minutes).padStart(2, '0')}</div>
      <div class="label">Menit</div>
    </div>
    <div class="separator">:</div>
    <div class="time-unit">
      <div class="number">{String(seconds).padStart(2, '0')}</div>
      <div class="label">Detik</div>
    </div>
  </div>
{/if}

<style>
  .countdown-container {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 20px;
    flex-wrap: wrap;
  }

  .time-unit {
    text-align: center;
    min-width: 100px;
  }

  .number {
    font-size: 4rem;
    font-weight: bold;
    color: #fff;
    text-shadow: 
      0 0 10px rgba(255, 255, 255, 0.8),
      0 0 20px rgba(255, 255, 255, 0.6),
      0 0 30px rgba(255, 255, 255, 0.4);
    animation: pulse 1s ease-in-out infinite;
  }

  .label {
    font-size: 1rem;
    margin-top: 10px;
    color: rgba(255, 255, 255, 0.7);
    text-transform: uppercase;
    letter-spacing: 2px;
  }

  .separator {
    font-size: 3rem;
    color: rgba(255, 255, 255, 0.5);
    animation: blink 1s ease-in-out infinite;
  }

  @keyframes pulse {
    0%, 100% {
      transform: scale(1);
    }
    50% {
      transform: scale(1.05);
    }
  }

  @keyframes blink {
    0%, 100% {
      opacity: 1;
    }
    50% {
      opacity: 0.3;
    }
  }

  @media (max-width: 768px) {
    .number {
      font-size: 2.5rem;
    }

    .separator {
      font-size: 2rem;
    }

    .time-unit {
      min-width: 70px;
    }

    .label {
      font-size: 0.8rem;
    }
  }
</style>