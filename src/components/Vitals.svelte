<script>
  import { createEventDispatcher, onMount } from 'svelte';
  const dispatch = createEventDispatcher();

  let vitals = JSON.parse(localStorage.getItem('vitals')) || { bp:'', sugar:'' };
  let bloodPressure = vitals.bp;
  let sugar = vitals.sugar;

  function saveVitals() {
    vitals = { bp: bloodPressure, sugar };
    localStorage.setItem('vitals', JSON.stringify(vitals));
    alert(`تم حفظ القياسات: ضغط=${bloodPressure}, سكر=${sugar}`);
  }
</script>

<div class="vitals-page">
  <button class="back-btn" on:click={() => dispatch('back')}>⬅️ العودة</button>

  <h2>القياسات</h2>

  <div>
    <label>ضغط الدم</label>
    <input type="text" bind:value={bloodPressure} placeholder="مثلاً 120/80" />
  </div>

  <div>
    <label>السكر</label>
    <input type="text" bind:value={sugar} placeholder="مثلاً 90" />
  </div>

  <button class="save-btn" on:click={saveVitals}>💾 حفظ القياسات</button>
</div>

<style>
.vitals-page { padding:20px; }
.back-btn { margin-bottom:12px; }
div { margin-bottom:12px; }
input { width:100%; padding:6px; border-radius:8px; border:1px solid #ccc; }
.save-btn { padding:10px 14px; border:none; background:#2f7d68; color:white; border-radius:10px; cursor:pointer; }
</style>
