<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<title>حاسبة بسيطة</title>
<style>
  body { background:#111; color:#fff; font-family:Tahoma; padding:20px; }
  .box { background:#222; padding:20px; border-radius:10px; max-width:350px; margin:auto; }
  h2 { color:#ff3333; text-align:center; }
  label { display:block; margin:10px 0 5px; }
  input { width:100%; padding:10px; margin-bottom:10px; border:1px solid #444; background:#333; color:#fff; border-radius:8px; }
  button { width:100%; padding:12px; border:0; background:#ff3333; color:white; font-weight:bold; border-radius:8px; cursor:pointer; }
  .result { margin-top:20px; font-size:16px; line-height:1.5; }
</style>
</head>
<body>

<div class="box">
  <h2>حاسبة السعر</h2>

  <label>عدد القطع:</label>
  <input type="number" id="quantity" placeholder="مثال: 1" value="1">

  <button onclick="calculate()">احسب</button>

  <div class="result" id="result"></div>
</div>

<script>
function calculate() {
  const quantity = Number(document.getElementById('quantity').value);

  const unitPrice = 0.650; // سعر القطعة
  const rate = 135; // ضرب الدولار
  const profitRate = 0.2; // ربح 20%
  const delivery = 7; // التوصيل

  const base = quantity * unitPrice * rate; // المبلغ الأصلي
  const profit = base * profitRate; // الربح
  const final = base + profit + delivery + unitPrice; // السعر النهائي

  document.getElementById('result').innerHTML = 
    السعر النهائي: <b>${final.toFixed(2)} د.ع</b><br> +
    تفاصيل الحساب:<br> +
    - المبلغ الأصلي: ${base.toFixed(2)} د.ع<br> +
    - الربح 20٪: ${profit.toFixed(2)} د.ع<br> +
    - التوصيل: ${delivery} د.ع<br> +
    - سعر القطعة: ${unitPrice} د.ع;
}
</script>

</body>
</html>
