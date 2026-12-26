# card-smell-<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Карта с запахом — за копейки</title>
<style>
  /* ============================================
     НАСТРОЙКИ САЙТА — МЕНЯЙ ЗДЕСЬ
     ============================================ */
  :root {
    /* Цвета */
    --color-primary: #a855f7;      /* фиолетовый (основной) */
    --color-secondary: #6366f1;    /* синий (вторичный) */
    --color-accent: #3b82f6;       /* голубой (акцент) */
    --color-bg-dark: #05030d;      /* фон (тёмный) */
    --color-bg-mid: #0a0618;       /* фон (средний) */
    --color-bg-light: #1a0b3d;     /* фон (светлый) */
    --color-text: #ffffff;         /* текст (белый) */
    --color-text-muted: #b8b3d1;   /* текст (приглушённый) */
    --color-card-bg: #1a1a1f;      /* карта (фон) */
    --color-card-border: rgba(168, 85, 247, 0.35); /* карта (рамка) */

    /* Карта */
    --card-width: 420px;
    --card-height: 264px;
    --card-radius: 18px;
    --card-spin-duration: 12s;     /* скорость вращения */

    /* Частицы */
    --particle-count: 40;
    --particle-color-1: #a855f7;
    --particle-color-2: #6366f1;

    /* Кнопка */
    --btn-radius: 50px;
    --btn-padding: 18px 48px;
    --btn-font-size: 18px;
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  body {
    font-family: 'Segoe UI', system-ui, sans-serif;
    background: radial-gradient(ellipse at 50% 30%, var(--color-bg-light) 0%, var(--color-bg-mid) 45%, var(--color-bg-dark) 100%);
    color: var(--color-text);
    min-height: 100vh;
    overflow-x: hidden;
    display: flex;
    flex-direction: column;
    align-items: center;
  }

  /* === Анимированные частицы === */
  .particles {
    position: fixed; inset: 0; pointer-events: none; z-index: 0;
  }
  .particle {
    position: absolute;
    width: 4px; height: 4px;
    background: var(--color-primary);
    border-radius: 50%;
    opacity: 0.4;
    animation: float linear infinite;
  }
  @keyframes float {
    from { transform: translateY(100vh) scale(0.5); opacity: 0; }
    10% { opacity: 0.5; }
    90% { opacity: 0.3; }
    to { transform: translateY(-10vh) scale(1.2); opacity: 0; }
  }

  /* === Шапка === */
  header {
    position: relative; z-index: 2;
    text-align: center;
    padding: 60px 20px 20px;
  }
  .badge {
    display: inline-block;
    padding: 8px 20px;
    border: 1px solid var(--color-card-border);
    border-radius: 50px;
    background: rgba(168, 85, 247, 0.1);
    color: var(--color-primary);
    font-size: 14px;
    letter-spacing: 2px;
    text-transform: uppercase;
    animation: pulse 2s ease-in-out infinite;
  }
  @keyframes pulse {
    0%, 100% { box-shadow: 0 0 10px rgba(168, 85, 247, 0.3); }
    50% { box-shadow: 0 0 25px rgba(168, 85, 247, 0.6); }
  }

  h1 {
    margin-top: 24px;
    font-size: clamp(32px, 6vw, 64px);
    font-weight: 800;
    background: linear-gradient(90deg, var(--color-primary), var(--color-secondary), var(--color-accent), var(--color-primary));
    background-size: 300% 100%;
    -webkit-background-clip: text;
    background-clip: text;
    color: transparent;
    animation: gradient 4s linear infinite;
  }
  @keyframes gradient {
    to { background-position: 300% 0; }
  }

  .subtitle {
    margin-top: 16px;
    font-size: clamp(16px, 2.5vw, 22px);
    color: var(--color-text-muted);
  }
  .subtitle b { color: var(--color-primary); }

  /* === 3D-карта === */
  .card-stage {
    position: relative; z-index: 2;
    perspective: 1200px;
    margin: 60px 0 40px;
  }
  .card {
    width: var(--card-width); height: var(--card-height);
    max-width: 85vw;
    position: relative;
    transform-style: preserve-3d;
    animation: spin var(--card-spin-duration) linear infinite;
    cursor: grab;
  }
  .card:active { cursor: grabbing; animation-play-state: paused; }
  @keyframes spin {
    from { transform: rotateY(0deg) rotateX(8deg); }
    to { transform: rotateY(360deg) rotateX(8deg); }
  }

  .card-face {
    position: absolute; inset: 0;
    border-radius: var(--card-radius);
    backface-visibility: hidden;
    background: linear-gradient(135deg, var(--color-card-bg) 0%, #0d0d10 50%, #16161c 100%);
    border: 1px solid var(--color-card-border);
    box-shadow:
      0 0 40px rgba(168, 85, 247, 0.25),
      0 0 80px rgba(59, 130, 246, 0.15),
      inset 0 1px 0 rgba(255,255,255,0.08);
    padding: 24px;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
  }
  .card-face.back {
    transform: rotateY(180deg);
    background: linear-gradient(135deg, #0d0d10 0%, var(--color-card-bg) 100%);
  }
  .card-face.back::before {
    content: '';
    position: absolute; top: 30px; left: 0; right: 0; height: 44px;
    background: #000;
  }

  .chip {
    width: 48px; height: 36px;
    border-radius: 6px;
    background: linear-gradient(135deg, var(--color-primary), var(--color-secondary));
    box-shadow: 0 0 15px rgba(168, 85, 247, 0.5);
  }
  .card-top { display: flex; justify-content: space-between; align-items: flex-start; }
  .card-label {
    font-size: 13px; letter-spacing: 3px;
    color: var(--color-primary); text-transform: uppercase;
  }
  .card-number {
    font-size: clamp(18px, 4vw, 24px);
    letter-spacing: 3px;
    font-family: 'Courier New', monospace;
    color: #e5e1f5;
  }
  .card-bottom { display: flex; justify-content: space-between; align-items: flex-end; }
  .card-holder { font-size: 14px; color: #8b85a8; letter-spacing: 1px; }
  .card-smart {
    font-size: 12px; color: var(--color-secondary);
    text-shadow: 0 0 10px rgba(99, 102, 241, 0.8);
  }

  /* === Кнопка === */
  .cta {
    position: relative; z-index: 2;
    display: inline-block;
    padding: var(--btn-padding);
    font-size: var(--btn-font-size); font-weight: 700;
    color: var(--color-text); text-decoration: none;
    border-radius: var(--btn-radius);
    background: linear-gradient(90deg, var(--color-primary), var(--color-secondary));
    box-shadow: 0 0 30px rgba(168, 85, 247, 0.5);
    transition: transform 0.2s, box-shadow 0.2s;
    animation: glow 2s ease-in-out infinite;
  }
  @keyframes glow {
    0%, 100% { box-shadow: 0 0 20px rgba(168, 85, 247, 0.4); }
    50% { box-shadow: 0 0 45px rgba(99, 102, 241, 0.7); }
  }
  .cta:hover { transform: scale(1.05); }

  .hint {
    position: relative; z-index: 2;
    margin-top: 16px;
    font-size: 13px; color: #6b6488;
  }

  footer {
    position: relative; z-index: 2;
    margin-top: auto;
    padding: 30px;
    font-size: 12px; color: #4a4560;
    text-align: center;
  }
</style>
</head>
<body>

<div class="particles" id="particles"></div>

<header>
  <span class="badge">🔥 Только сегодня</span>
  <h1>Получи карту с запахом<br>за копейки</h1>
  <p class="subtitle">Кэшбэк до <b>30%</b> · Обслуживание <b>бесплатно</b> · Оформление за <b>2 минуты</b></p>
</header>

<div class="card-stage">
  <div class="card" id="card">
    <div class="card-face front">
      <div class="card-top">
        <div class="chip"></div>
        <div class="card-label">Premium</div>
      </div>
      <div class="card-number">•••• •••• •••• 4242</div>
      <div class="card-bottom">
        <div class="card-holder">YOUR NAME</div>
        <div class="card-smart">✦ SMART</div>
      </div>
    </div>
    <div class="card-face back"></div>
  </div>
</div>

<a class="cta" href="https://www.tbank.ru/cards/debit-cards/" target="_blank" rel="noopener">
  Забрать карту →
</a>
<p class="hint">Нажми на карту — она остановится. Отпусти — закрутится снова.</p>

<footer>© 2026 · Промо-страница. Условия и актуальные предложения — на сайте банка.</footer>

<script>
  // Частицы
  const container = document.getElementById('particles');
  const particleCount = parseInt(getComputedStyle(document.documentElement).getPropertyValue('--particle-count'));
  const color1 = getComputedStyle(document.documentElement).getPropertyValue('--particle-color-1');
  const color2 = getComputedStyle(document.documentElement).getPropertyValue('--particle-color-2');

  for (let i = 0; i < particleCount; i++) {
    const p = document.createElement('div');
    p.className = 'particle';
    p.style.left = Math.random() * 100 + '%';
    p.style.animationDuration = (8 + Math.random() * 12) + 's';
    p.style.animationDelay = (Math.random() * 10) + 's';
    p.style.background = Math.random() > 0.5 ? color1 : color2;
    container.appendChild(p);
  }

  // Ручное вращение карты
  const card = document.getElementById('card');
  let dragging = false, startX = 0, rotY = 0;

  card.addEventListener('pointerdown', e => {
    dragging = true;
    startX = e.clientX;
    card.style.animationPlayState = 'paused';
  });
  window.addEventListener('pointermove', e => {
    if (!dragging) return;
    rotY += (e.clientX - startX) * 0.5;
    startX = e.clientX;
    card.style.transform = `rotateY(${rotY}deg) rotateX(8deg)`;
  });
  window.addEventListener('pointerup', () => {
    if (!dragging) return;
    dragging = false;
    card.style.animationPlayState = 'running';
  });
</script>

</body>
</html>
