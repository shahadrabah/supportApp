<script>
  import { createEventDispatcher, onMount } from 'svelte';
  const dispatch = createEventDispatcher();

  let medicines = JSON.parse(localStorage.getItem('medicines')) || [
    { name: "دواء 1", taken: false },
    { name: "دواء 2", taken: false },
    { name: "دواء 3", taken: false }
  ];

  function toggleTaken(index) {
    medicines[index].taken = !medicines[index].taken;
    localStorage.setItem('medicines', JSON.stringify(medicines));
  }

  onMount(() => {
    localStorage.setItem('medicines', JSON.stringify(medicines));
  });
</script>

<div class="med-page">
  <button class="back-btn" on:click={() => dispatch('back')}>⬅️ العودة</button>
  <h2>الأدوية</h2>

  <ul>
    {#each medicines as med, i}
      <li>
        <span>{med.name}</span>
        <button on:click={() => toggleTaken(i)}>
          {med.taken ? '✅ أخذت' : '💊 لم تُؤخذ'}
        </button>
      </li>
    {/each}
  </ul>
</div>

<style>
.med-page {
  padding: 28px 16px;
  background: var(--card, #ffffff);
  border-radius: 18px;
  box-shadow: 0 2px 16px 0 rgba(102, 126, 234, 0.08);
  max-width: 420px;
  margin: 32px auto;
  animation: slideIn 0.6s ease-out;
}

.med-page h2 {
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

ul {
  list-style: none;
  padding: 0;
  margin: 0;
}

li {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 14px;
  padding: 14px;
  background: var(--bg-light, #f5f7fa);
  border-radius: 12px;
  border-left: 4px solid var(--accent);
  box-shadow: 0 1px 4px 0 rgba(102, 126, 234, 0.08);
  transition: all 0.3s ease;
  animation: slideIn 0.6s ease-out backwards;
}

li:nth-child(1) {
  animation-delay: 0.2s;
}

li:nth-child(2) {
  animation-delay: 0.3s;
}

li:nth-child(3) {
  animation-delay: 0.4s;
}

li:hover {
  transform: translateX(4px);
  box-shadow: 0 4px 12px 0 rgba(102, 126, 234, 0.12);
  background: linear-gradient(90deg, var(--bg-light, #f5f7fa), rgba(102, 126, 234, 0.03));
}

li span {
  color: var(--text-dark);
  font-weight: 600;
}

button {
  border: 2px solid var(--primary);
  padding: 8px 14px;
  border-radius: 8px;
  cursor: pointer;
  background: var(--primary);
  color: #ffffff;
  font-weight: 600;
  font-size: 0.95em;
  transition: all 0.3s cubic-bezier(0.34, 1.56, 0.64, 1);
  position: relative;
  overflow: hidden;
}

button::before {
  content: '';
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 100%;
  background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.2), transparent);
  transition: left 0.5s;
}

button:hover::before {
  left: 100%;
}

button:hover {
  background: var(--accent);
  border-color: var(--accent);
  color: #ffffff;
  transform: scale(1.05);
  box-shadow: 0 2px 8px 0 rgba(46, 168, 127, 0.2);
}
</style>
