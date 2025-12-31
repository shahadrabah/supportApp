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
.med-page { padding:20px; }
.back-btn { margin-bottom:12px; }
ul { list-style:none; padding:0; }
li { display:flex; justify-content:space-between; margin-bottom:12px; }
button { border:none; padding:6px 10px; border-radius:8px; cursor:pointer; }
</style>
