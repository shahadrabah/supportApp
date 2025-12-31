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
  background:#f7f9f8;
  padding:20px;
  min-height:100vh;
  font-family:Arial;
}

.title { text-align:center; color:#2f7d68; }
.subtitle { text-align:center; font-size:14px; color:#555; }

.card {
  background:white;
  padding:16px;
  border-radius:14px;
  text-align:center;
  margin:20px 0;
}

.buttons {
  display:flex;
  flex-direction:column;
  gap:12px;
}

.btn {
  padding:14px;
  border:none;
  border-radius:14px;
  font-size:16px;
  cursor:pointer;
}

.donate { background:#e8f5e9; font-weight:bold; }
.medicine { background:#e3f2ff; }
.vitals { background:#ffe9e9; }
.emergency { background:#ffdddd; color:#b00020; font-weight:bold; }
</style>
