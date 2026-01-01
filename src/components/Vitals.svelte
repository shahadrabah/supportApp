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
.vitals-page {
  padding: 28px 16px;
  background: var(--card, #ffffff);
  border-radius: 18px;
  box-shadow: 0 2px 16px 0 rgba(102, 126, 234, 0.08);
  max-width: 420px;
  margin: 32px auto;
  animation: slideIn 0.6s ease-out;
}

.vitals-page h2 {
  color: var(--primary);
  font-weight: 700;
  margin: 12px 0 20px 0;
  animation: slideIn 0.8s ease-out 0.2s backwards;
}

.back-btn {
  margin-bottom: 18px;
  background: linear-gradient(135deg, var(--primary) 0%, #5a67d8 100%);
  color: #ffffff;
  border: none;
  font-weight: 600;
  font-size: 1em;
  border-radius: 10px;
  padding: 8px 18px;
  box-shadow: 0 2px 8px 0 rgba(102, 126, 234, 0.15);
  cursor: pointer;
  transition: all 0.3s cubic-bezier(0.34, 1.56, 0.64, 1);
  animation: slideIn 0.8s ease-out backwards;
}
.back-btn:hover {
  background: linear-gradient(135deg, #5a67d8 0%, var(--primary) 100%);
  color: #ffffff;
  transform: translateY(-2px);
  box-shadow: 0 8px 16px 0 rgba(102, 126, 234, 0.2);
}

div {
  margin-bottom: 18px;
  animation: slideIn 0.8s ease-out backwards;
}

div:nth-child(2) {
  animation-delay: 0.2s;
}

div:nth-child(3) {
  animation-delay: 0.3s;
}

label {
  display: block;
  margin-bottom: 6px;
  color: var(--accent);
  font-weight: 700;
  letter-spacing: 0.5px;
  position: relative;
}

label::before {
  content: '';
  display: inline-block;
  width: 4px;
  height: 4px;
  background: var(--primary);
  border-radius: 50%;
  margin-right: 8px;
  animation: pulse 2s infinite;
}

input {
  width: 100%;
  padding: 10px;
  border-radius: 10px;
  border: 2px solid var(--primary);
  background: var(--bg-light, #f5f7fa);
  color: var(--text-dark, #2d3748);
  font-size: 1.1em;
  transition: all 0.3s ease;
  font-family: inherit;
}
input:focus {
  border-color: var(--accent);
  outline: none;
  box-shadow: 0 0 0 3px rgba(46, 168, 127, 0.1);
  transform: scale(1.02);
}

.save-btn {
  padding: 12px 20px;
  border: none;
  background: linear-gradient(135deg, var(--accent) 0%, #229876 100%);
  color: #ffffff;
  border-radius: 12px;
  font-size: 1.1em;
  font-weight: bold;
  cursor: pointer;
  box-shadow: 0 2px 8px 0 rgba(46, 168, 127, 0.2);
  transition: all 0.3s cubic-bezier(0.34, 1.56, 0.64, 1);
  animation: slideIn 0.8s ease-out 0.4s backwards;
  position: relative;
  overflow: hidden;
}

.save-btn::before {
  content: '';
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 100%;
  background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.3), transparent);
  transition: left 0.5s;
}

.save-btn:hover::before {
  left: 100%;
}

.save-btn:hover {
  background: linear-gradient(135deg, #229876 0%, var(--accent) 100%);
  color: #ffffff;
  transform: translateY(-3px);
  box-shadow: 0 8px 16px 0 rgba(46, 168, 127, 0.3);
}
</style>
