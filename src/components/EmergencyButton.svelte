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
    padding: 18px;
    border-radius: 14px;
    border: 2px solid #f56565;
    background: linear-gradient(135deg, #f56565 0%, #e53e3e 100%);
    color: #ffffff;
    font-size: 1.2em;
    font-weight: bold;
    cursor: pointer;
    box-shadow: 0 2px 12px 0 rgba(245, 101, 101, 0.2);
    transition: all 0.3s cubic-bezier(0.34, 1.56, 0.64, 1);
    animation: pulse 2s infinite;
    position: relative;
    overflow: hidden;
  }

  .emergency-btn::before {
    content: '';
    position: absolute;
    top: 0;
    left: -100%;
    width: 100%;
    height: 100%;
    background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.3), transparent);
    transition: left 0.5s;
  }

  .emergency-btn:hover::before {
    left: 100%;
  }

  .emergency-btn:hover {
    background: linear-gradient(135deg, #e53e3e 0%, #f56565 100%);
    color: #ffffff;
    transform: scale(1.05);
    box-shadow: 0 8px 20px 0 rgba(245, 101, 101, 0.35);
  }

  .emergency-btn:active {
    transform: scale(0.98);
  }
</style>
