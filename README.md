# The-Keepers
<!doctype html>

<html lang="ru">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>The Keepers</title>
  <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@300;500;700;900&family=Playfair+Display:wght@400;700&display=swap" rel="stylesheet">
  <style>
    :root{
      --bg:#0f1115;
      --card:#111317;
      --muted:#9aa1aa;
      --accent:#8ab4ff;
      --accent-2:#c9a3ff;
      --glass: rgba(255,255,255,0.03);
    }
    *{box-sizing:border-box}
    body{
      margin:0;
      font-family:Montserrat, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
      background: radial-gradient(1200px 600px at 10% 10%, rgba(137,163,255,0.06), transparent),
                  linear-gradient(180deg,#071018 0%, var(--bg) 100%);
      color:#e6eef8;
      -webkit-font-smoothing:antialiased;
      -moz-osx-font-smoothing:grayscale;
      line-height:1.5;
    }
    header{
      padding:28px 6vw;
      display:flex;
      align-items:center;
      justify-content:space-between;
      gap:20px;
    }
    .brand{
      display:flex;align-items:center;gap:14px;
    }
    .logo{
      width:56px;height:56px;display:grid;place-items:center;border-radius:12px;background:linear-gradient(135deg,var(--accent),var(--accent-2));font-weight:900;color:#071425;font-family:'Playfair Display', serif;font-size:18px;box-shadow:0 6px 24px rgba(138,180,255,0.06), inset 0 -6px 18px rgba(255,255,255,0.06);
    }
    .site-title{font-family:'Playfair Display', serif;font-weight:700;font-size:20px;}
    nav a{color:var(--muted);text-decoration:none;margin-left:20px;font-weight:500}
    .hero{
      display:grid;grid-template-columns:1fr 420px;gap:48px;padding:40px 6vw 80px;align-items:center;
    }
    .hero-card{
      background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));
      padding:36px;border-radius:16px;backdrop-filter: blur(6px);box-shadow:0 8px 40px rgba(2,6,23,0.6);
    }
    h1{margin:0;font-size:44px;letter-spacing:-1px;color:#f8fbff}
    p.lead{color:var(--muted);font-size:16px;margin-top:14px}
    .actions{margin-top:22px;display:flex;gap:12px}
    .btn{padding:12px 18px;border-radius:12px;border:0;cursor:pointer;font-weight:600}
    .btn-primary{background:linear-gradient(90deg,var(--accent),var(--accent-2));color:#051023}
    .btn-ghost{background:transparent;border:1px solid rgba(255,255,255,0.06);color:var(--muted)}.card-side{background:var(--card);padding:26px;border-radius:12px}
.card-side h3{margin:0 0 10px 0;font-size:18px}
.meta{color:var(--muted);font-size:14px}

main{padding:0 6vw 80px}
.grid{display:grid;grid-template-columns:repeat(3,1fr);gap:18px;margin-top:28px}
.tile{background:linear-gradient(180deg,var(--glass),transparent);padding:18px;border-radius:12px;border:1px solid rgba(255,255,255,0.03)}
.tile h4{margin:0 0 8px 0}
footer{padding:28px 6vw;border-top:1px solid rgba(255,255,255,0.02);color:var(--muted);display:flex;justify-content:space-between;align-items:center}

/* responsive */
@media (max-width:1000px){.hero{grid-template-columns:1fr 340px}}
@media (max-width:820px){
  .hero{grid-template-columns:1fr}
  .grid{grid-template-columns:1fr 1fr}
}
@media (max-width:540px){
  header{padding:18px}
  .hero{padding:18px}
  h1{font-size:32px}
  .grid{grid-template-columns:1fr}
  nav a{margin-left:12px;font-size:14px}
}

/* small animated emblem */
.sigil{width:86px;height:86px;border-radius:10px;display:grid;place-items:center;background:transparent;border:1px solid rgba(255,255,255,0.04);box-shadow:0 6px 30px rgba(12,16,26,0.6), inset 0 1px 0 rgba(255,255,255,0.02)}
.sigil svg{width:56px;height:56px;opacity:0.95}

  </style>
</head>
<body>
  <header>
    <div class="brand">
      <div class="logo">TK</div>
      <div>
        <div class="site-title">The Keepers</div>
        <div style="font-size:12px;color:var(--muted)">Где хранятся ключи памяти</div>
      </div>
    </div>
    <nav>
      <a href="#lore">Лор</a>
      <a href="#locations">Локации</a>
      <a href="#keepers">Хранители</a>
      <a href="#contact">Контакты</a>
    </nav>
  </header>  <section class="hero">
    <div class="hero-card">
      <h1>The Keepers</h1>
      <p class="lead">Тёмный мир, где ключи хранят души и памяти. Создайте свою историю, представьте персонажа и ведите ролевую игру прямо здесь.</p>
      <div class="actions">
        <button class="btn btn-primary" onclick="openDemo()">Открыть демо</button>
        <button class="btn btn-ghost" onclick="document.getElementById('lore').scrollIntoView({behavior:'smooth'})">Узнать больше</button>
      </div><div style="margin-top:18px;display:flex;gap:12px;align-items:center">
    <div class="sigil" title="Эмблема Хранителей">
      <svg viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
        <path d="M12 2v4" stroke="white" stroke-opacity="0.9" stroke-width="1.2" stroke-linecap="round" stroke-linejoin="round"/>
        <circle cx="12" cy="13" r="6" stroke="white" stroke-opacity="0.9" stroke-width="1.2"/>
        <path d="M9.5 12.5L12 10l2.5 2.5" stroke="white" stroke-opacity="0.9" stroke-width="1.2" stroke-linecap="round" stroke-linejoin="round"/>
      </svg>
    </div>
    <div style="color:var(--muted);font-size:13px">Версия демо · 1.0 · Нажмите "Открыть демо" для быстрого примера страницы персонажа</div>
  </div>
</div>

<aside class="card-side">
  <h3>Быстрые ссылки</h3>
  <div class="meta">Создать персонажа · Начать сессию · Галерея</div>

  <div style="margin-top:18px">
    <strong style="display:block;margin-bottom:8px">Текущая кампания</strong>
    <div style="font-size:13px;color:var(--muted)">Последний чекпоинт: Проникновение в Хранилище Теней</div>
  </div>
</aside>

  </section>  <main>
    <section id="lore">
      <h2 style="font-family:'Playfair Display', serif;margin:0;font-size:28px">Лор</h2>
      <p style="color:var(--muted);margin-top:8px">Ключи. Память. Хранители. Мир, где на каждом перекрёстке спрятана чёрная шкатулка — а в ней судьба человека. Система контрактов и утраченые воспоминания создают основу конфликта и драматических поворотных моментов.</p><div class="grid">
    <div class="tile">
      <h4>Правила</h4>
      <p style="color:var(--muted);font-size:14px">Ключи связывают слуг с владельцами. Потеря ключа — потеря памяти. Мана ограничена. Магия через предметы, слуги — без предметов.</p>
    </div>
    <div class="tile">
      <h4>Фракции</h4>
      <p style="color:var(--muted);font-size:14px">Совет Магов · Революционный фронт · Хранители — нейтральная гильдия, собиратели ключей.</p>
    </div>
    <div class="tile">
      <h4>Как играть</h4>
      <p style="color:var(--muted);font-size:14px">Создайте персонажа, выберите ключ и свяжитесь с мастером сессии. Правила гибки — мастер решает спорные моменты.</p>
    </div>
  </div>
</section>

<section id="locations" style="margin-top:28px">
  <h2 style="font-family:'Playfair Display', serif;font-size:22px">Локации</h2>
  <div style="margin-top:12px;color:var(--muted)">
    <ul>
      <li>Золотой лес — скрытые поляны и древние руины.</li>
      <li>Школа Магии — место обучения и интриг.</li>
      <li>Подпольный рынок — сделки и тёмные товары.</li>
    </ul>
  </div>
</section>

<section id="keepers" style="margin-top:28px">
  <h2 style="font-family:'Playfair Display', serif;font-size:22px">Хранители</h2>
  <div style="color:var(--muted);margin-top:12px">Краткие карточки персонажей, их ключи и статус. (Демо: Ника — Хранительница, ключ: Зеркальный Флакон)</div>
</section>

<section id="contact" style="margin-top:28px;padding:18px;background:linear-gradient(180deg,rgba(255,255,255,0.01),transparent);border-radius:12px;border:1px solid rgba(255,255,255,0.02)">
  <h2 style="font-family:'Playfair Display', serif;font-size:20px;margin:0">Контакты</h2>
  <p style="color:var(--muted);margin-top:8px">Хотите правки, дополнительные страницы или подключение базы данных? Напишите: <strong>keeper@example.local</strong></p>
</section>

  </main>  <footer>
    <div>© The Keepers — 2025</div>
    <div style="font-size:13px;color:var(--muted)">Сделано с любовью к ролевым мирам</div>
  </footer>  <script>
    function openDemo(){
      const demo = `data:text/html,<!doctype html><meta charset="utf-8"><title>Демо — Персонаж</title><style>body{background:#0b0d10;color:#eaf0ff;font-family:Montserrat,Arial;padding:28px} .card{background:#0f1318;padding:22px;border-radius:12px;max-width:760px} h1{font-family:'Playfair Display',serif}</style><div class="card"><h1>Ника — Хранительница</h1><p>Ключ: Зеркальный Флакон</p><p>Статус: В пути</p></div>`;window.open(demo, '_blank');
}

  </script>
</body>
</html>
