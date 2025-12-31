<script>
  export let token = '';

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

  <button class="donate-btn" on:click={pay}>
    تبرع الآن
  </button>
</div>

<style>
.page {
  padding:20px;
  text-align:center;
}

.donate-btn {
  margin-top:20px;
  padding:14px 20px;
  border:none;
  border-radius:14px;
  background:#2f7d68;
  color:white;
  font-size:18px;
  cursor:pointer;
}
</style>
