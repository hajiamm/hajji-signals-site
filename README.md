# hajji-signals-site
<!DOCTYPE html>
<html lang="fa">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>سیگنال حاجی</title>
  <style>
    :root{
      --green-dark: #0f3a2f;
      --gold: #d4a13a;
      --bg: #f9faf9;
    }
    body{margin:0;font-family:Tahoma, Arial, sans-serif;background:var(--bg);color:#111;line-height:1.6}
    header{background:var(--green-dark);color:#fff;display:flex;align-items:center;justify-content:space-between;padding:12px 24px}
    header .brand{display:flex;align-items:center;gap:12px}
    header img{height:50px;width:50px;object-fit:contain;border-radius:8px}
    header h1{margin:0;font-size:22px}
    header .social a{margin-left:10px;color:var(--gold);text-decoration:none;font-weight:bold}
    .container{max-width:1100px;margin:20px auto;padding:0 16px}
    .price-card{background:#fff;border-radius:12px;padding:16px;box-shadow:0 4px 14px rgba(0,0,0,0.08);margin-bottom:24px}
    .price-row{display:flex;align-items:center;justify-content:space-between;padding:8px 0;border-bottom:1px solid #eee}
    .price-row:last-child{border-bottom:none}
    .coin-change.positive{color:#0a8a5f}
    .coin-change.negative{color:#c43d3d}
    .edu-section article{background:#fff;padding:14px;border-radius:10px;margin-bottom:12px;box-shadow:0 4px 10px rgba(0,0,0,0.05)}
    footer{background:#0b2e23;color:#dfeee5;text-align:center;padding:16px;margin-top:30px}
  </style>
</head>
<body>

<header>
  <div class="brand">
    <img src="IMG_20250531_174020_811.webp" alt="لوگو سیگنال حاجی">
    <h1>سیگنال حاجی</h1>
  </div>
  <div class="social">
    <a href="https://t.me/hajjitrades" target="_blank">تلگرام</a>
    <a href="https://www.instagram.com/hajji.signals" target="_blank">اینستاگرام</a>
  </div>
</header>

<main class="container">
  <section class="price-card">
    <h2>قیمت لحظه‌ای ۱۰ ارز برتر</h2>
    <div id="coin-list">در حال بارگذاری...</div>
  </section>

  <section class="edu-section">
    <h2>مطالب آموزشی</h2>
    <article>
      <h3>اولین مطلب آموزشی</h3>
      <p>اینجا می‌تونی محتوای آموزشی ترید یا کریپتو بذاری. (این بخش رو میشه دستی آپدیت کرد)</p>
    </article>
  </section>
</main>

<footer>
  <p>© ۲۰۲۵ سیگنال حاجی — تمام حقوق محفوظ است</p>
</footer>

<script>
async function fetchTop10(){
  try{
    const res = await fetch('https://api.coingecko.com/api/v3/coins/markets?vs_currency=usd&order=market_cap_desc&per_page=10&page=1&sparkline=false');
    const data = await res.json();
    renderCoins(data);
  }catch(err){
    document.getElementById('coin-list').innerHTML = '<p style="color:red">خطا در دریافت قیمت‌ها</p>';
  }
}

function renderCoins(coins){
  const container = document.getElementById('coin-list');
  container.innerHTML = '';
  coins.forEach(c => {
    const row = document.createElement('div');
    row.className = 'price-row';
    const changeClass = c.price_change_percentage_24h >= 0 ? 'positive':'negative';
    row.innerHTML = `
      <div style="display:flex;align-items:center;gap:8px">
        <img src="${c.image}" style="width:24px;height:24px;border-radius:6px">
        <div>${c.name} (${c.symbol.toUpperCase()})</div>
      </div>
      <div style="text-align:right">
        <div>$${c.current_price.toLocaleString()}</div>
        <div class="coin-change ${changeClass}">${c.price_change_percentage_24h.toFixed(2)}%</div>
      </div>
    `;
    container.appendChild(row);
  });
}

fetchTop10();
</script>
</body>
</html>
