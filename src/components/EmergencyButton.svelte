<script>
  function sendEmergency() {
    const myApi = window.my;

    // حماية إذا مو MiniApp
    if (!myApi) {
      alert('⚠️ زر الطوارئ يعمل داخل MiniApp فقط');
      return;
    }

    // 📍 لوكيشن ثابت (Mock Location)
    const latitude = 33.3152;
    const longitude = 44.3661;
    const locationName = 'Baghdad - Karrada';

    // 🔗 رابط Google Maps
    const mapsLink = `https://www.google.com/maps?q=${latitude},${longitude}`;

    myApi.alert({
      content:
        `🚨 حالة طوارئ!\n\n` +
        `📍 الموقع:\n${locationName}\n\n` +
        `🔗 Google Maps:\n${mapsLink}`
    });

    // مستقبلاً تكدرين ترسلينه لسيرفر
    // fetch('/api/emergency', { ... })
  }
</script>

<button class="emergency-btn" on:click={sendEmergency}>
  🚨 وضع الطوارئ
</button>

<style>
  .emergency-btn {
    width: 100%;
    padding: 16px;
    border-radius: 14px;
    border: none;
    background: #dc2626;
    color: white;
    font-size: 18px;
    font-weight: bold;
    cursor: pointer;
  }
</style>
