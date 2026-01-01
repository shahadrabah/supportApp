<script>
  export let token = '';
  let showQR = false;
  let qrCodeUrl = '';
  let donationAmount = '';

  async function generateQRCode() {
    try {
      const res = await fetch('https://its.mouamle.space/api/payment', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
          Authorization: token
        }
      });
      const data = await res.json();
      if (data?.url) {
        // استخدام QR code API لتحويل الرابط إلى QR
        qrCodeUrl = `https://api.qrserver.com/v1/create-qr-code/?size=300x300&data=${encodeURIComponent(data.url)}`;
        showQR = true;
      } else {
        alert('لم نتمكن من إنشاء رمز الدفع');
      }
    } catch (err) {
      alert('خطأ في إنشاء QR Code');
    }
  }

  async function pay() {
    const myApi = window.my;
    // وضع اختبار محلي فقط
    if (!myApi) {
      // تجربة محلية: جلب رابط الدفع وعرضه في alert/console
      try {
        const res = await fetch('https://its.mouamle.space/api/payment', {
          method: 'POST',
          headers: {
            'Content-Type': 'application/json',
            Authorization: token
          }
        });
        const data = await res.json();
        if (!data?.url) return alert('لم نحصل على رابط دفع (وضع اختبار)');
        alert('رابط الدفع (وضع اختبار): ' + data.url);
        console.log('رابط الدفع (وضع اختبار):', data.url);
      } catch {
        alert('خطأ في عملية الدفع (وضع اختبار)');
      }
      return;
    }
    // الكود الأصلي للبيئة الحقيقية
    if (!token) return myApi.alert({ content: 'لا يوجد توكن صالح، أعد تسجيل الدخول.' });
    try {
      const res = await fetch('https://its.mouamle.space/api/payment', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
          Authorization: token
        }
      });
      const data = await res.json();
      if (!data?.url) return myApi.alert({ content: 'لم نحصل على رابط الدفع.' });
      myApi.tradePay({
        paymentUrl: data.url,
        success: () => myApi.alert({ content: 'تم التبرع بنجاح 🤍' }),
        fail: () => myApi.alert({ content: 'فشل الدفع' })
      });
    } catch {
      myApi.alert({ content: 'خطأ في عملية الدفع' });
    }
  }
</script>

<div class="page">
  <h2>🤍 التبرع</h2>
  <p>تبرعك يساعد في دعم رعاية كبار السن</p>

  <div class="amounts">
    <button 
      class="amount-btn" 
      class:active={donationAmount === '50'}
      on:click={() => donationAmount = '50'}
    >
      ₪50
    </button>
    <button 
      class="amount-btn" 
      class:active={donationAmount === '100'}
      on:click={() => donationAmount = '100'}
    >
      ₪100
    </button>
    <button 
      class="amount-btn" 
      class:active={donationAmount === '200'}
      on:click={() => donationAmount = '200'}
    >
      ₪200
    </button>
  </div>

  {#if showQR}
    <div class="qr-container">
      <h3>📱 امسح الباركود للدفع</h3>
      <img src={qrCodeUrl} alt="QR Code" class="qr-code" />
      <p class="qr-info">امسح هذا الباركود برنامج المحفظة الرقمية</p>
      <button class="close-qr-btn" on:click={() => showQR = false}>إغلاق</button>
    </div>
  {:else}
    <button class="donate-btn" on:click={pay}>
      تبرع الآن
    </button>
    <button class="qr-btn" on:click={generateQRCode}>
      📲 أو ادفع عبر الباركود
    </button>
  {/if}
</div>

<style>
  
.page {
  padding: 28px 16px;
  text-align: center;
  background: var(--card, #ffffff);
  border-radius: 18px;
  box-shadow: 0 2px 16px 0 rgba(102, 126, 234, 0.08);
  max-width: 420px;
  margin: 32px auto;
  animation: slideIn 0.6s ease-out;
}

.page h2 {
  color: var(--primary);
  font-weight: 700;
  margin: 0 0 16px 0;
  animation: slideIn 0.8s ease-out 0.2s backwards;
}

.page p {
  color: var(--text-dark);
  font-size: 1.05em;
  line-height: 1.6;
  margin: 12px 0 24px 0;
  animation: slideIn 0.8s ease-out 0.3s backwards;
}

.amounts {
  display: flex;
  gap: 10px;
  margin-bottom: 24px;
  justify-content: center;
  animation: slideIn 0.8s ease-out 0.35s backwards;
}

.amount-btn {
  padding: 10px 16px;
  border: 2px solid var(--primary);
  background: #ffffff;
  color: var(--primary);
  border-radius: 10px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  font-size: 0.95em;
}

.amount-btn:hover {
  background: var(--primary);
  color: #ffffff;
  transform: scale(1.05);
}

.amount-btn.active {
  background: var(--primary);
  color: #ffffff;
  box-shadow: 0 2px 8px 0 rgba(102, 126, 234, 0.3);
}

.donate-btn {
  margin-top: 16px;
  margin-bottom: 12px;
  padding: 16px 28px;
  border: none;
  border-radius: 14px;
  background: linear-gradient(135deg, var(--accent) 0%, #229876 100%);
  color: #ffffff;
  font-size: 1.2em;
  font-weight: bold;
  cursor: pointer;
  box-shadow: 0 2px 8px 0 rgba(46, 168, 127, 0.2);
  transition: all 0.3s cubic-bezier(0.34, 1.56, 0.64, 1);
  animation: slideIn 0.8s ease-out 0.4s backwards;
  position: relative;
  overflow: hidden;
  width: 100%;
}

.donate-btn::before {
  content: '';
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 100%;
  background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.3), transparent);
  transition: left 0.5s;
}

.donate-btn:hover::before {
  left: 100%;
}

.donate-btn:hover {
  background: linear-gradient(135deg, #229876 0%, var(--accent) 100%);
  color: #ffffff;
  transform: translateY(-3px);
  box-shadow: 0 8px 16px 0 rgba(46, 168, 127, 0.3);
}

.qr-btn {
  margin-top: 8px;
  padding: 12px 20px;
  border: 2px solid var(--primary);
  background: #ffffff;
  color: var(--primary);
  border-radius: 12px;
  font-size: 1em;
  font-weight: 600;
  cursor: pointer;
  box-shadow: 0 1px 4px 0 rgba(102, 126, 234, 0.1);
  transition: all 0.3s ease;
  animation: slideIn 0.8s ease-out 0.45s backwards;
  width: 100%;
}

.qr-btn:hover {
  background: var(--primary);
  color: #ffffff;
  transform: translateY(-2px);
  box-shadow: 0 4px 12px 0 rgba(102, 126, 234, 0.2);
}

.qr-container {
  animation: slideIn 0.5s ease-out;
  padding: 20px;
  background: linear-gradient(135deg, rgba(102, 126, 234, 0.05), rgba(46, 168, 127, 0.05));
  border-radius: 14px;
  margin-top: 20px;
}

.qr-container h3 {
  color: var(--primary);
  font-weight: 700;
  margin: 0 0 16px 0;
  font-size: 1.1em;
}

.qr-code {
  width: 280px;
  height: 280px;
  border: 3px solid var(--primary);
  border-radius: 12px;
  padding: 8px;
  background: #ffffff;
  box-shadow: 0 4px 16px 0 rgba(102, 126, 234, 0.15);
  margin: 16px auto;
}

.qr-info {
  color: var(--text-dark);
  font-size: 0.95em;
  margin: 12px 0;
  font-weight: 500;
}

.close-qr-btn {
  margin-top: 16px;
  padding: 10px 24px;
  border: none;
  background: var(--primary);
  color: #ffffff;
  border-radius: 10px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
}

.close-qr-btn:hover {
  background: #5a67d8;
  transform: translateY(-2px);
  box-shadow: 0 4px 12px 0 rgba(102, 126, 234, 0.2);
}
</style>
