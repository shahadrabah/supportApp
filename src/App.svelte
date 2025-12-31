<script>
  import Home from './components/Home.svelte';
  import MedicineList from './components/MedicineList.svelte';
  import Vitals from './components/Vitals.svelte';
  import EmergencyButton from './components/EmergencyButton.svelte';
  import Donate from './components/Donate.svelte';

  let currentPage = 'home';
  let patientName = localStorage.getItem('patientName') || 'أمي';

  function updatePatientName(newName) {
    patientName = newName;
    localStorage.setItem('patientName', newName);
  }
</script>

<div class="mobile-wrapper">
  {#if currentPage === 'home'}
    <Home 
      {patientName} 
      on:updateName={e => updatePatientName(e.detail)}
      on:navigate={e => currentPage=e.detail} />
  {/if}

  {#if currentPage === 'medicines'}
    <MedicineList on:back={() => currentPage='home'} />
  {/if}

  {#if currentPage === 'vitals'}
    <Vitals on:back={() => currentPage='home'} />
  {/if}

  {#if currentPage === 'emergency'}
    <EmergencyButton on:back={() => currentPage='home'} />
  {/if}

  {#if currentPage === 'donate'}
  <Donate token={token} />
{/if}

</div>

<style>
.mobile-wrapper {
  min-height: 100vh;
  background: #e9efec;
  display: flex;
  justify-content: center;
  align-items: center;
}

div.mobile-wrapper > * {
  width: 100%;
  max-width: 390px;
}
</style>
