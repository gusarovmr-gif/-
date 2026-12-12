<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>Brawl Runner: Куки и Друзья</title>
<style>
  * {
    box-sizing: border-box;
    user-select: none;
    -webkit-user-select: none;
    touch-action: manipulation;
    margin: 0;
    padding: 0;
  }
  body {
    background: #111827;
    color: #fff;
    font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
    overflow: hidden;
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
    width: 100vw;
  }
  #gameContainer {
    position: relative;
    width: 100%;
    max-width: 500px;
    height: 100vh;
    max-height: 900px;
    background: linear-gradient(180deg, #1e293b 0%, #0f172a 100%);
    overflow: hidden;
    box-shadow: 0 0 30px rgba(0,0,0,0.8);
  }
  canvas {
    display: block;
    width: 100%;
    height: 100%;
  }
  .screen {
    position: absolute;
    inset: 0;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    background: rgba(15, 23, 42, 0.92);
    backdrop-filter: blur(6px);
    padding: 20px;
    z-index: 10;
    transition: opacity 0.2s;
  }
  .hidden {
    display: none !important;
  }
  h1 {
    font-size: 32px;
    font-weight: 900;
    text-align: center;
    text-transform: uppercase;
    background: linear-gradient(90deg, #facc15, #f97316);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    margin-bottom: 10px;
    text-shadow: 0 4px 12px rgba(249, 115, 22, 0.3);
  }
  .stats-bar {
    position: absolute;
    top: 15px;
    left: 15px;
    right: 15px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    z-index: 5;
    pointer-events: none;
  }
  .badge {
    background: rgba(0, 0, 0, 0.65);
    border: 2px solid rgba(255, 255, 255, 0.15);
    padding: 6px 14px;
    border-radius: 20px;
    font-weight: 800;
    font-size: 16px;
    display: flex;
    align-items: center;
    gap: 6px;
  }
  .coin-icon {
    color: #facc15;
  }
  .btn {
    background: linear-gradient(180deg, #facc15 0%, #eab308 100%);
    color: #1e293b;
    border: none;
    border-bottom: 4px solid #a16207;
    border-radius: 14px;
    padding: 14px 28px;
    font-size: 18px;
    font-weight: 900;
    text-transform: uppercase;
    cursor: pointer;
    width: 100%;
    max-width: 280px;
    margin: 8px 0;
    transition: transform 0.1s;
  }
  .btn:active {
    transform: translateY(2px);
    border-bottom-width: 2px;
  }
  .btn-blue {
    background: linear-gradient(180deg, #38bdf8 0%, #0284c7 100%);
    color: #fff;
    border-bottom-color: #0369a1;
  }
  .btn-purple {
    background: linear-gradient(180deg, #c084fc 0%, #9333ea 100%);
    color: #fff;
    border-bottom-color: #6b21a8;
  }
  .btn-red {
    background: linear-gradient(180deg, #f87171 0%, #dc2626 100%);
    color: #fff;
    border-bottom-color: #991b1b;
  }
  .btn-small {
    padding: 10px 16px;
    font-size: 14px;
    max-width: 220px;
  }
  .shop-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 12px;
    width: 100%;
    max-width: 420px;
    max-height: 55vh;
    overflow-y: auto;
    padding: 5px;
    margin: 15px 0;
  }
  .skin-card {
    background: #1e293b;
    border: 2px solid #334155;
    border-radius: 14px;
    padding: 12px;
    display: flex;
    flex-direction: column;
    align-items: center;
    text-align: center;
  }
  .skin-card.selected {
    border-color: #facc15;
    background: #273549;
  }
  .skin-preview {
    width: 54px;
    height: 54px;
    border-radius: 50%;
    margin-bottom: 8px;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 28px;
    box-shadow: 0 4px 10px rgba(0,0,0,0.4);
  }
  .skin-name {
    font-weight: 800;
    font-size: 14px;
    margin-bottom: 4px;
  }
  .skin-desc {
    font-size: 11px;
    color: #94a3b8;
    margin-bottom: 8px;
    min-height: 28px;
  }
  .skin-btn {
    padding: 6px 12px;
    font-size: 12px;
    border-radius: 8px;
    border: none;
    font-weight: 800;
    cursor: pointer;
    width: 100%;
  }
  .skin-btn.buy {
    background: #facc15;
    color: #0f172a;
  }
  .skin-btn.equip {
    background: #38bdf8;
    color: #0f172a;
  }
  .skin-btn.equipped {
    background: #22c55e;
    color: #fff;
  }
  .settings-box {
    background: #1e293b;
    border-radius: 16px;
    padding: 16px;
    width: 100%;
    max-width: 360px;
    margin: 12px 0;
    display: flex;
    flex-direction: column;
    gap: 10px;
  }
  .setting-row {
    display: flex;
    justify-content: space-between;
    align-items: center;
    font-weight: 700;
  }
  textarea {
    width: 100%;
    height: 60px;
    background: #0f172a;
    color: #38bdf8;
    border: 1px solid #334155;
    border-radius: 8px;
    padding: 8px;
    font-size: 11px;
    resize: none;
  }
  .controls-hint {
    margin-top: 14px;
    font-size: 13px;
    color: #94a3b8;
    text-align: center;
    line-height: 1.4;
  }
  #pauseBtn {
    pointer-events: auto;
    background: rgba(0, 0, 0, 0.65);
    border: 2px solid rgba(255,255,255,0.2);
    color: #fff;
    border-radius: 12px;
    padding: 6px 12px;
    font-weight: 800;
    cursor: pointer;
  }
</style>
</head>
<body>

<div id="gameContainer">
  <div class="stats-bar">
    <div class="badge"><span class="coin-icon">🪙</span> <span id="hudCoins">0</span></div>
    <div class="badge" id="hudScoreBox" style="display:none;">🏆 <span id="hudScore">0</span></div>
    <button id="pauseBtn" class="hidden" onclick="togglePause()">⏸</button>
  </div>

  <canvas id="gameCanvas"></canvas>

  <!-- Главное меню -->
  <div id="menuScreen" class="screen">
    <h1>Brawl Runner:<br>Куки и Друзья</h1>
    <div style="margin-bottom: 15px; font-weight: 700; color: #cbd5e1;">
      Рекорд: <span id="menuHighScore" style="color:#facc15;">0</span> | Скин: <span id="menuCurrentSkin" style="color:#38bdf8;">Куки</span>
    </div>
    <button class="btn" onclick="startGame()">▶ Играть</button>
    <button class="btn btn-purple" onclick="openShop()">🎭 Магазин скинов</button>
    <button class="btn btn-blue" onclick="openSettings()">⚙️ Настройки и Сейв</button>
    <div class="controls-hint">
      Управление:<br>
      Свайпы влево / вправо / вверх / вниз<br>
      или стрелки на клавиатуре
    </div>
  </div>

  <!-- Магазин -->
  <div id="shopScreen" class="screen hidden">
    <h1>Магазин Бойцов</h1>
    <div style="font-weight: 800; margin-bottom: 5px;">Ваши монеты: <span id="shopCoins" style="color:#facc15;">0</span> 🪙</div>
    <div class="shop-grid" id="shopGrid"></div>
    <button class="btn btn-blue btn-small" onclick="closeShop()">⬅ Назад в меню</button>
  </div>

  <!-- Настройки и Сохранение -->
  <div id="settingsScreen" class="screen hidden">
    <h1>Настройки</h1>
    <div class="settings-box">
      <div class="setting-row">
        <span>Звуковые эффекты</span>
        <button id="soundToggleBtn" class="btn btn-small" style="max-width:100px; margin:0;" onclick="toggleSound()">ВКЛ</button>
      </div>
      <hr style="border-color:#334155;">
      <div style="font-size:13px; color:#cbd5e1; font-weight:700;">Перенос прогресса (Экспорт / Импорт):</div>
      <textarea id="saveCodeBox" placeholder="Нажмите 'Получить код' для копирования сохранения или вставьте сюда чужой код..."></textarea>
      <div style="display:flex; gap:8px;">
        <button class="btn btn-blue btn-small" style="margin:0;" onclick="exportSave()">📋 Получить код</button>
        <button class="btn btn-small" style="margin:0;" onclick="importSave()">📥 Загрузить</button>
      </div>
    </div>
    <button class="btn btn-blue btn-small" onclick="closeSettings()">⬅ Назад в меню</button>
  </div>

  <!-- Пауза -->
  <div id="pauseScreen" class="screen hidden">
    <h1>Пауза</h1>
    <button class="btn" onclick="togglePause()">▶ Продолжить</button>
    <button class="btn btn-red" onclick="quitToMenu()">🏠 В главное меню</button>
  </div>

  <!-- Экран проигрыша -->
  <div id="gameOverScreen" class="screen hidden">
    <h1>Игра окончена!</h1>
    <div style="font-size: 20px; font-weight: 800; margin: 8px 0;">Счёт: <span id="finalScore" style="color:#38bdf8;">0</span></div>
    <div style="font-size: 18px; font-weight: 800; margin-bottom: 18px;">Собрано монет: +<span id="finalCoins" style="color:#facc15;">0</span> 🪙</div>
    <button class="btn" onclick="startGame()">🔄 Играть снова</button>
    <button class="btn btn-purple" onclick="openShop()">🎭 Магазин скинов</button>
    <button class="btn btn-blue" onclick="quitToMenu()">🏠 В меню</button>
  </div>
</div>

<script>
const SKINS = [
  { id: 'kuki', name: 'Куки (Классик)', price: 0, color: '#f97316', accent: '#fed7aa', emoji: '🍪', desc: 'Быстрая и ловкая печенюшка!' },
  { id: 'kuki_fat', name: 'Куки Жирная', price: 100, color: '#d97706', accent: '#fef08a', emoji: '🥯', desc: 'Большая и мощная! +15% к магниту монет.' },
  { id: 'leon', name: 'Леон', price: 250, color: '#22c55e', accent: '#bbf7d0', emoji: '🦎', desc: 'Мастер скрытности в зелёном худи.' },
  { id: 'angel_leon', name: 'Ангел Леон', price: 500, color: '#38bdf8', accent: '#ffffff', emoji: '👼', desc: 'Небесный облик с крыльями и нимбом!' },
  { id: 'spike', name: 'Спайк', price: 400, color: '#16a34a', accent: '#f43f5e', emoji: '🌵', desc: 'Колючий любимец арены.' },
  { id: 'crow', name: 'Ворон', price: 650, color: '#334155', accent: '#a855f7', emoji: '🦅', desc: 'Легендарный боец ночи.' }
];

let gameData = {
  coins: 0,
  highScore: 0,
  unlockedSkins: ['kuki'],
  selectedSkin: 'kuki',
  sound: true
};

function loadProgress() {
  try {
    const saved = localStorage.getItem('brawlRunnerSave_v1');
    if (saved) {
      const parsed = JSON.parse(saved);
      gameData = { ...gameData, ...parsed };
    }
  } catch (e) {
    console.warn('Ошибка чтения сохранения', e);
  }
  updateUI();
}

function saveProgress() {
ctx.beginPath();
ctx.ellipse(player.x - radius - 8, drawY, 14, 8, -0.3, 0, Math.PI * 2);
ctx.ellipse(player.x + radius + 8, drawY, 14, 8, 0.3, 0, Math.PI * 2);
ctx.fill();
}
// Тело персонажа
ctx.fillStyle = skin.color;
ctx.beginPath();
ctx.arc(player.x, drawY, radius, 0, Math.PI * 2);
ctx.fill();
ctx.lineWidth = 4;
ctx.strokeStyle = skin.accent;
ctx.stroke();
// Нимб для Ангела Леона
if (skin.id === 'angel_leon') {
ctx.strokeStyle = '#facc15';
ctx.lineWidth = 3;
ctx.beginPath();
ctx.ellipse(player.x, drawY - radius - 8, 14, 4, 0, 0, Math.PI * 2);
ctx.stroke();
}
// Эмодзи скина
ctx.font = ${Math.floor(radius * 1.15)}px sans-serif;
ctx.textAlign = 'center';
ctx.textBaseline = 'middle';
ctx.fillText(skin.emoji, player.x, drawY + 2);
requestAnimationFrame(gameLoop);
}
// Инициализация при запуске
loadProgress();
