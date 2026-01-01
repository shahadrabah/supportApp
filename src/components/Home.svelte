<script>
  import { createEventDispatcher } from 'svelte';
  const dispatch = createEventDispatcher();

  export let patientName = "أمي";

  function goTo(page) {
    dispatch('navigate', page);
  }
</script>

<main class="app">
  <header>
    <h1 class="title">سند</h1>
    <p class="subtitle">رعاية صحية باهتمام عائلي</p>
  </header>

  <!-- زر التبرع -->
  <button class="btn donate" on:click={() => goTo('donate')}>
    🤍 تبرع لدعم الرعاية
  </button>

  <section class="card">
    <p class="label">المريض</p>
    <h2 class="patient-name">{patientName}</h2>
  </section>

  <section class="buttons">
    <button class="btn medicine" on:click={() => goTo('medicines')}>💊 الأدوية</button>
    <button class="btn vitals" on:click={() => goTo('vitals')}>❤️ القياسات</button>
    <button class="btn emergency" on:click={() => goTo('emergency')}>🚨 طوارئ</button>
  </section>
</main>

<style>
  
.app {
  background: none;
  padding: 20px;
  min-height: 100vh;
  font-family: 'Cairo', Arial, sans-serif;
}

.title {
  text-align: center;
  color: var(--primary);
  font-weight: 700;
  font-size: 2.5em;
  letter-spacing: 1px;
  animation: slideIn 0.8s ease-out;
  background: linear-gradient(135deg, var(--primary) 0%, var(--secondary) 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.subtitle {
  text-align: center;
  font-size: 1.1em;
  color: var(--accent);
  margin-bottom: 18px;
  animation: slideIn 1s ease-out 0.2s backwards;
  font-style: italic;
  font-weight: 500;
}

.card {
  background: var(--card, #ffffff);
  color: var(--text-dark, #2d3748);
  padding: 18px;
  border-radius: 18px;
  text-align: center;
  margin: 24px 0;
  box-shadow: 0 2px 16px 0 rgba(102, 126, 234, 0.08);
  border: 1.5px solid var(--border);
  transition: all 0.3s ease;
  animation: slideIn 0.8s ease-out 0.3s backwards;
}

.card:hover {
  box-shadow: 0 8px 24px 0 rgba(102, 126, 234, 0.12);
  transform: translateY(-5px);
}

.label {
  color: var(--accent);
  font-weight: 700;
  font-size: 1.1em;
  margin-bottom: 4px;
  display: inline-block;
  position: relative;
}

.label::after {
  content: '';
  position: absolute;
  bottom: -4px;
  left: 0;
  right: 0;
  height: 2px;
  background: linear-gradient(90deg, var(--primary), var(--secondary));
  border-radius: 2px;
}

.patient-name {
  color: var(--gold);
  font-size: 1.5em;
  font-weight: bold;
  margin-top: 12px;
  animation: slideIn 0.8s ease-out 0.5s backwards;
}

.buttons {
  display: flex;
  flex-direction: column;
  gap: 14px;
  margin-top: 18px;
}

.btn {
  padding: 16px;
  border: none;
  border-radius: 14px;
  font-size: 1.1em;
  font-weight: 600;
  cursor: pointer;
  background: linear-gradient(135deg, var(--primary) 0%, #5a67d8 100%);
  color: #ffffff;
  box-shadow: 0 2px 8px 0 rgba(102, 126, 234, 0.15);
  transition: all 0.3s cubic-bezier(0.34, 1.56, 0.64, 1);
  position: relative;
  overflow: hidden;
  animation: slideIn 0.8s ease-out backwards;
}

.btn:nth-child(1) {
  animation-delay: 0.4s;
}

.btn:nth-child(2) {
  animation-delay: 0.5s;
}

.btn:nth-child(3) {
  animation-delay: 0.6s;
}

.btn::after {
  content: '';
  position: absolute;
  top: 50%;
  left: 50%;
  width: 0;
  height: 0;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.3);
  transform: translate(-50%, -50%);
  transition: width 0.6s, height 0.6s;
}

.btn:active::after {
  width: 300px;
  height: 300px;
}

.btn:hover {
  background: linear-gradient(135deg, #5a67d8 0%, var(--primary) 100%);
  color: #ffffff;
  transform: translateY(-3px);
  box-shadow: 0 8px 16px 0 rgba(102, 126, 234, 0.25);
}

.donate {
  background: linear-gradient(135deg, var(--accent) 0%, #229876 100%);
  color: #ffffff;
  font-weight: bold;
  box-shadow: 0 2px 8px 0 rgba(46, 168, 127, 0.15);
}
.donate:hover {
  background: linear-gradient(135deg, #229876 0%, var(--accent) 100%);
  color: #ffffff;
  transform: translateY(-3px);
  box-shadow: 0 8px 16px 0 rgba(46, 168, 127, 0.25);
}
.medicine {
  background: linear-gradient(135deg, #4299e1 0%, #3182ce 100%);
  color: #ffffff;
  box-shadow: 0 2px 8px 0 rgba(66, 153, 225, 0.15);
}
.medicine:hover {
  transform: translateY(-3px);
  box-shadow: 0 8px 16px 0 rgba(66, 153, 225, 0.25);
}
.vitals {
  background: linear-gradient(135deg, var(--gold) 0%, #c49060 100%);
  color: #ffffff;
  font-weight: 600;
  box-shadow: 0 2px 8px 0 rgba(212, 165, 116, 0.15);
}
.vitals:hover {
  transform: translateY(-3px);
  box-shadow: 0 8px 16px 0 rgba(212, 165, 116, 0.25);
}
.emergency {
  background: linear-gradient(135deg, #f56565 0%, #e53e3e 100%);
  color: #ffffff;
  font-weight: bold;
  box-shadow: 0 2px 8px 0 rgba(245, 101, 101, 0.2);
  animation: pulse 2s infinite;
}
.emergency:hover {
  transform: translateY(-3px) scale(1.02);
  box-shadow: 0 8px 16px 0 rgba(245, 101, 101, 0.3);
}
</style>
