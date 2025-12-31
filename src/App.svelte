<script>
  import { onMount, onDestroy } from 'svelte';
  import Countdown from './components/Countdown.svelte';
  import Fireworks from './components/Fireworks.svelte';
  import NewYearText from './components/NewYearText.svelte';

  function getNextNewYear() {
    const now = new Date();
    const currentYear = now.getFullYear();
    const currentMonth = now.getMonth();
    const currentDate = now.getDate();
    
    let targetYear = currentYear;
    
    if (currentMonth === 11 && currentDate === 31) {
      targetYear = currentYear + 1;
    } else if (currentMonth === 11 && currentDate < 31) {
      targetYear = currentYear;
    } else {
      targetYear = currentYear + 1;
    }
    
    return `${targetYear}-01-01T00:00:00`;
  }

  function getTargetYear() {
    const targetDate = getNextNewYear();
    return new Date(targetDate).getFullYear();
  }

  function getCurrentYear() {
    return new Date().getFullYear();
  }

  let TARGET_DATE = getNextNewYear();

  let showCelebration = false;
  let interval;
  let targetYear = getTargetYear();
  let currentYear = getCurrentYear();
  let currentTargetDate = TARGET_DATE;

  function checkNewYear() {
    const now = new Date();
    let targetDate = new Date(currentTargetDate);
    currentYear = now.getFullYear();
    
    if (now >= targetDate) {
      showCelebration = true;
      
      const targetYearValue = targetDate.getFullYear();
      
      if (currentYear > targetYearValue) {
        currentTargetDate = getNextNewYear();
        targetYear = getTargetYear();
      }
    } else {
      showCelebration = false;
    }
  }

  onMount(() => {
    checkNewYear();
    interval = setInterval(checkNewYear, 1000);
  });

  onDestroy(() => {
    if (interval) clearInterval(interval);
  });
</script>

<div class="app-container">
  <Fireworks active={showCelebration} />
  
  {#if !showCelebration}
    <Countdown targetDate={currentTargetDate} />
  {:else}
    <NewYearText show={true} currentYear={currentYear} targetYear={targetYear} />
  {/if}

  <div class="credit">By dafaahmadf_</div>
</div>

<style>
  .app-container {
    width: 100%;
    height: 100vh;
    display: flex;
    align-items: center;
    justify-content: center;
    position: relative;
    background: radial-gradient(circle at center, #1a1a2e 0%, #0a0a0a 100%);
  }

  .credit {
    position: absolute;
    bottom: 20px;
    left: 50%;
    transform: translateX(-50%);
    font-size: 0.9rem;
    color: rgba(255, 255, 255, 0.6);
    letter-spacing: 2px;
    text-transform: lowercase;
    z-index: 5;
  }

  @media (max-width: 768px) {
    .credit {
      font-size: 0.8rem;
      bottom: 15px;
    }
  }
</style>