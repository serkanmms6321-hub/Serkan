<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
<title>Lidya, Ravza ve Ayşe'nin Park Oyunu - V5</title>
<style>
  :root{
    --bg:#dff6ff; --panel:#ffffff; --ink:#22303c; --muted:#607080;
    --accent:#ff5d8f; --accent2:#38b000; --gold:#ffb703; --sky:#7bdff2;
    --radius:18px; --shadow:0 10px 28px rgba(0,0,0,.12);
  }
  *{box-sizing:border-box;-webkit-tap-highlight-color:transparent;user-select:none}
  body{
    margin:0; font-family:'Segoe UI',system-ui,-apple-system,sans-serif;
    background:linear-gradient(180deg,#8be0ff 0%,#e9fbff 60%,#b9f29e 100%);
    color:var(--ink); min-height:100vh; overflow-x:hidden;
  }
  header{
    position:sticky; top:0; z-index:40;
    display:flex; flex-wrap:wrap; align-items:center; justify-content:space-between; gap:8px;
    padding:10px 14px; background:rgba(255,255,255,.92); backdrop-filter:blur(8px);
    box-shadow:0 4px 16px rgba(0,0,0,.08);
  }
  .brand{font-weight:800; font-size:16px; color:#e03e73; display:flex; align-items:center; gap:6px}
  .stats{display:flex; flex-wrap:wrap; gap:6px; align-items:center; font-size:13px; font-weight:700}
  .pill{background:#f3f7fa; padding:5px 10px; border-radius:999px; display:flex; align-items:center; gap:4px}
  .nav-btns{display:flex; flex-wrap:wrap; gap:6px}
  button{
    border:0; border-radius:12px; padding:8px 12px; font-weight:700; cursor:pointer;
    transition:.15s transform,.15s filter; font-size:13px;
  }
  button:active{transform:scale(.96)}
  .btn-pink{background:var(--accent); color:#fff}
  .btn-green{background:var(--accent2); color:#fff}
  .btn-gold{background:var(--gold); color:#222}
  .btn-blue{background:#219ebc; color:#fff}
  .btn-soft{background:#edf2f7; color:var(--ink)}
  .btn-danger{background:#ef476f; color:#fff}

  main{max-width:1100px; margin:0 auto; padding:12px}
  .screen{display:none}
  .screen.active{display:block; animation:fade .2s ease}
  @keyframes fade{from{opacity:.3;transform:translateY(6px)}to{opacity:1;transform:translateY(0)}}

  /* GAME CANVAS */
  .game-wrap{
    position:relative; background:linear-gradient(180deg,#89e0ff 0%,#e2f9ff 62%,#8ce06d 62%,#5cb846 100%);
    border-radius:var(--radius); overflow:hidden; box-shadow:var(--shadow);
    height:68vh; min-height:420px; border:4px solid #fff;
  }
  canvas#gameCanvas{display:block; width:100%; height:100%; touch-action:none}
  .hud-top{
    position:absolute; top:10px; left:10px; right:10px; display:flex;
    justify-content:space-between; align-items:center; pointer-events:none; gap:8px; flex-wrap:wrap;
  }
  .hud-box{
    background:rgba(255,255,255,.9); padding:6px 12px; border-radius:14px;
    font-weight:800; font-size:13px; box-shadow:0 4px 12px rgba(0,0,0,.1);
  }
  .overlay{
    position:absolute; inset:0; background:rgba(20,30,45,.55);
    display:flex; align-items:center; justify-content:center; padding:16px; z-index:10;
  }
  .overlay.hidden{display:none}
  .modal{
    background:#fff; border-radius:22px; padding:22px; max-width:440px; width:100%;
    text-align:center; box-shadow:var(--shadow);
  }
  .modal h2{margin:0 0 8px; color:#e03e73}
  .modal p{margin:6px 0 14px; color:var(--muted); font-size:14px}

  /* PARK & GARDEN SEPARATE PAGE */
  .park-page{
    background:linear-gradient(180deg,#87e0ff 0%,#d7f7ff 45%,#92e070 45%,#5bb645 100%);
    border-radius:var(--radius); padding:16px; box-shadow:var(--shadow); border:4px solid #fff;
  }
  .park-header{
    display:flex; justify-content:space-between; align-items:center; flex-wrap:wrap; gap:8px;
    background:rgba(255,255,255,.92); padding:10px 14px; border-radius:14px; margin-bottom:12px;
  }
  .park-scene{
    position:relative; min-height:260px; border-radius:16px; overflow:hidden;
    background:linear-gradient(180deg,#9de8ff 0%,#e5fbff 42%,#9ae878 42%,#63c048 100%);
    border:3px solid rgba(255,255,255,.8); padding:14px;
    display:flex; flex-direction:column; justify-content:flex-end; gap:10px;
  }
  .walk-path{
    height:46px; background:#f3d5a5; border-top:4px solid #d9b27a; border-bottom:4px solid #d9b27a;
    border-radius:12px; display:flex; align-items:center; justify-content:space-around; padding:0 12px;
  }
  .chars-row{display:flex; justify-content:center; align-items:flex-end; gap:16px; flex-wrap:wrap; z-index:2}
  .char-card{
    background:rgba(255,255,255,.92); border-radius:16px; padding:8px 10px; text-align:center;
    box-shadow:0 4px 12px rgba(0,0,0,.08); width:112px;
  }
  .char-card.locked{opacity:.55; filter:grayscale(.7)}
  .char-card small{display:block; font-size:11px; color:var(--muted); font-weight:600}
  .park-items-strip{
    display:flex; flex-wrap:wrap; gap:8px; margin-top:10px; min-height:40px;
    background:rgba(255,255,255,.78); padding:8px; border-radius:12px; align-items:center;
  }
  .shops-grid{display:grid; grid-template-columns:repeat(auto-fit,minmax(260px,1fr)); gap:12px; margin-top:12px}
  .panel{background:#fff; border-radius:var(--radius); padding:14px; box-shadow:var(--shadow)}
  .panel h3{margin:0 0 8px; font-size:16px; display:flex; align-items:center; gap:6px}
  .item-grid{display:grid; grid-template-columns:repeat(auto-fill,minmax(120px,1fr)); gap:8px; max-height:360px; overflow:auto; padding:2px}
  .item-card{
    background:#f8fafc; border:2px solid #e2e8f0; border-radius:14px; padding:8px;
    text-align:center; display:flex; flex-direction:column; gap:4px; align-items:center; font-size:12px;
  }
  .item-card.owned{border-color:#38b000; background:#f2fff0}
  .item-card.equipped{border-color:#ff5d8f; background:#fff0f6}
  .item-icon{width:54px; height:54px; display:flex; align-items:center; justify-content:center}
  .tabs{display:flex; flex-wrap:wrap; gap:6px; margin-bottom:10px}
  .tab{background:#edf2f7; color:var(--ink); padding:7px 12px; border-radius:999px; font-size:12px; font-weight:700}
  .tab.active{background:#ff5d8f; color:#fff}

  /* ROOMS */
  .room-layout{display:grid; grid-template-columns:1.25fr 1fr; gap:14px}
  @media(max-width:820px){.room-layout{grid-template-columns:1fr}}
  .room-stage{
    border-radius:18px; border:4px solid #fff; box-shadow:var(--shadow); overflow:hidden;
    position:relative; aspect-ratio:16/10; min-height:280px; background:#ffe8f0;
  }
  .room-stage svg{width:100%; height:100%; display:block}
  .room-controls{background:#fff; border-radius:18px; padding:14px; box-shadow:var(--shadow)}
  .opt-group{margin-bottom:10px}
  .opt-group label{display:block; font-size:12px; font-weight:800; color:var(--muted); margin-bottom:4px}
  .swatches{display:flex; flex-wrap:wrap; gap:6px}
  .swatch{
    padding:6px 10px; border-radius:10px; border:2px solid #e2e8f0; background:#f8fafc;
    font-size:12px; font-weight:700; cursor:pointer;
  }
  .swatch.active{border-color:#ff5d8f; background:#fff0f6; color:#d62865}

  .toast{
    position:fixed; bottom:18px; left:50%; transform:translateX(-50%);
    background:#1f2937; color:#fff; padding:10px 18px; border-radius:999px;
    font-weight:700; font-size:13px; z-index:99; box-shadow:0 8px 20px rgba(0,0,0,.25);
    opacity:0; pointer-events:none; transition:.25s;
  }
  .toast.show{opacity:1; bottom:24px}
</style>
</head>
<body>

<header>
  <div class="brand">🌸 Lidya, Ravza ve Ayşe'nin Park Oyunu</div>
  <div class="stats">
    <span class="pill">🎯 Bölüm: <b id="uiLevel">1</b>/100</span>
    <span class="pill">⭐ <b id="uiStars">120</b></span>
    <span class="pill">❤️ <b id="uiLives">3</b>/3</span>
    <span class="pill" id="uiTimerPill" style="display:none">⏳ <b id="uiLifeTimer">10:00</b></span>
  </div>
  <div class="nav-btns">
    <button class="btn-pink" onclick="openScreen('game')">🎮 Oyun</button>
    <button class="btn-green" onclick="openParkPause()">🌳 Duraklat / Park</button>
    <button class="btn-blue" onclick="openScreen('rooms')">🛏️ Odalar</button>
    <button class="btn-gold" onclick="openScreen('closet')">👗 Dolap (100+)</button>
  </div>
</header>

<main>
  <!-- 1. OYUN EKRANI -->
  <section id="screen-game" class="screen active">
    <div class="game-wrap" id="gameWrap">
      <div class="hud-top">
        <div class="hud-box">Bölüm <span id="hudLv">1</span> · <span id="hudTask">Meyve Kes</span></div>
        <div class="hud-box">Hedef: <span id="hudDone">0</span> / <span id="hudGoal">6</span> · Kaçan: <span id="hudMiss">0</span>/3</div>
        <div class="hud-box" style="pointer-events:auto; display:flex; gap:6px; align-items:center">
          <span id="hudChar">Lidya</span>
          <button class="btn-soft" style="padding:4px 8px;font-size:12px" onclick="openParkPause()">⏸ Duraklat</button>
        </div>
      </div>
      <canvas id="gameCanvas"></canvas>

      <div id="gameOverlay" class="overlay">
        <div class="modal">
          <h2 id="ovTitle">Bölüm 1 Hazır! 🌸</h2>
          <p id="ovDesc">İlk bölümler çok kolay ve rahat! Meyvelere dokun veya parmağınla çizerek kes. 3 nesne kaçırırsan 1 can gider.</p>
          <div style="display:flex; gap:8px; justify-content:center; flex-wrap:wrap">
            <button class="btn-pink" id="ovBtn" onclick="startLevel()">▶️ Başla</button>
            <button class="btn-green" onclick="openParkPause()">🌳 Park & Bahçe</button>
            <button class="btn-blue" onclick="openScreen('rooms')">🛏️ Odalar</button>
          </div>
        </div>
      </div>
    </div>
    <p style="text-align:center; font-size:12px; color:#335; margin-top:8px; font-weight:600">
      İpucu: 100 bölümün her biri tek aşamalıdır. Bölüm 1–5 çok yavaş ve rahattır. Tüm ilerleme otomatik kaydedilir.
    </p>
  </section>

  <!-- 2. AYRI TAM EKRAN PARK & BAHÇE SAYFASI -->
  <section id="screen-park" class="screen">
    <div class="park-page">
      <div class="park-header">
        <div>
          <h2 style="margin:0; color:#2b8a3e">🌳 Park & Bahçe (Oyun Duraklatıldı)</h2>
          <small style="color:#555">Gez, bahçeni süsle, kahve/tatlı/dondurma al veya köpeğini sev.</small>
        </div>
        <div style="display:flex; gap:8px; flex-wrap:wrap">
          <button class="btn-blue" onclick="openScreen('rooms')">🛏️ Karakter Odaları</button>
          <button class="btn-pink" onclick="resumeFromPark()">▶️ Oyuna Dön</button>
        </div>
      </div>

      <div class="park-scene">
        <div class="chars-row" id="parkChars"></div>
        <div class="walk-path" id="parkPets">
          <span>🌷</span><span>🚶‍♀️ Yürüyüş Yolu</span><span>🌼</span>
        </div>
      </div>

      <div class="park-items-strip" id="parkOwnedStrip">
        <b>Bahçemdeki Eşyalar:</b>
      </div>

      <div class="shops-grid">
        <div class="panel">
          <h3>🌼 Bahçe Mağazası & Köpekler</h3>
          <div class="item-grid" id="shopGarden"></div>
        </div>
        <div class="panel">
          <h3>☕ Kafe & Tatlıcı (10 İçecek + Tatlı)</h3>
          <div class="item-grid" id="shopCafe"></div>
        </div>
        <div class="panel">
          <h3>🍦 Dondurmacı (Külah / Kase + Sos)</h3>
          <div class="opt-group">
            <label>Servis</label>
            <div class="swatches" id="iceType">
              <button class="swatch active" onclick="setIce('type','Külah',this)">🍦 Külah</button>
              <button class="swatch" onclick="setIce('type','Kase',this)">🍨 Kase</button>
            </div>
          </div>
          <div class="opt-group">
            <label>Sos</label>
            <div class="swatches" id="iceSauce">
              <button class="swatch active" onclick="setIce('sauce','Çilek',this)">🍓 Çilek</button>
              <button class="swatch" onclick="setIce('sauce','Çikolata',this)">🍫 Çikolata</button>
              <button class="swatch" onclick="setIce('sauce','Karamel',this)">🍯 Karamel</button>
              <button class="swatch" onclick="setIce('sauce','Yaban Mersini',this)">🫐 Yaban Mersini</button>
            </div>
          </div>
          <button class="btn-pink" style="width:100%" onclick="buyIceCream()">Dondurma Al (8 ⭐)</button>
          <p id="iceLast" style="font-size:12px; color:#555; margin:8px 0 0"></p>
        </div>
      </div>
    </div>
  </section>

  <!-- 3. HER KARAKTERİN AYRI ODASI -->
  <section id="screen-rooms" class="screen">
    <div class="panel">
      <div style="display:flex; justify-content:space-between; align-items:center; flex-wrap:wrap; gap:8px; margin-bottom:10px">
        <h2 style="margin:0; color:#1c7ed6">🛏️ Karakter Odaları (Ayrı Tasarım)</h2>
        <button class="btn-pink" onclick="openScreen('game')">▶️ Oyuna Dön</button>
      </div>
      <div class="tabs" id="roomCharTabs"></div>

      <div class="room-layout">
        <div class="room-stage" id="roomStage"></div>
        <div class="room-controls">
          <h3 id="roomTitle" style="margin-top:0">Lidya'nın Odası</h3>
          <div class="opt-group"><label>Duvar Rengi</label><div class="swatches" id="optWall"></div></div>
          <div class="opt-group"><label>Zemin / Parke</label><div class="swatches" id="optFloor"></div></div>
          <div class="opt-group"><label>Koltuk Takımı</label><div class="swatches" id="optSofa"></div></div>
          <div class="opt-group"><label>Masa & Sandalye</label><div class="swatches" id="optTable"></div></div>
          <div class="opt-group"><label>Halı</label><div class="swatches" id="optRug"></div></div>
          <div class="opt-group"><label>Lamba & Bitki</label><div class="swatches" id="optLamp"></div></div>
          <div class="opt-group"><label>Duvar Dekoru</label><div class="swatches" id="optDecor"></div></div>
          <button class="btn-green" style="width:100%" onclick="saveState(true)">💾 Odayı Kaydet</button>
        </div>
      </div>
    </div>
  </section>

  <!-- 4. DOLAP (100+ BENZERSİZ EŞYA) -->
  <section id="screen-closet" class="screen">
    <div class="panel">
      <div style="display:flex; justify-content:space-between; align-items:center; flex-wrap:wrap; gap:8px; margin-bottom:10px">
        <h2 style="margin:0; color:#e03e73">👗 Dolap & Aksesuarlar (100+ Benzersiz Ürün)</h2>
        <button class="btn-pink" onclick="openScreen('game')">▶️ Oyuna Dön</button>
      </div>
      <div class="tabs" id="closetTabs"></div>
      <div class="item-grid" id="closetGrid" style="max-height:540px"></div>
    </div>
  </section>
</main>

<div id="toast" class="toast"></div>

<script>
// ===================== VERİ VE KAYIT =====================
const SAVE_KEY = 'lra_park_oyunu_v5';
const CHARS = [
  { id:'lidya',   name:'Lidya',   unlockLv:1,  skin:'#ffe1cc', hair:'#4a2c1d', hairStyle:'long',    dress:'#ff6b9d', mood:'peaceful' },
  { id:'ravza',   name:'Ravza',   unlockLv:1,  skin:'#fbd3b6', hair:'#231f20', hairStyle:'ponytail',dress:'#4dabf7', mood:'happy' },
  { id:'ayse',    name:'Ayşe',    unlockLv:1,  skin:'#ffe6d4', hair:'#8d5524', hairStyle:'bob',     dress:'#69db7c', mood:'peaceful' },
  { id:'larisya', name:'Larisya', unlockLv:20, skin:'#ffe0cc', hair:'#b5651d', hairStyle:'wavy',    dress:'#b197fc', mood:'happy' },
  { id:'mira',    name:'Mira',    unlockLv:40, skin:'#f9d4bb', hair:'#1b263b', hairStyle:'twin',    dress:'#ffa94d', mood:'sullen' }
];

const defaultRooms = () => {
  const o = {};
  CHARS.forEach((c, i) => {
    o[c.id] = {
      wall: ['#ffe5ec','#e3f2fd','#e8f5e9','#f3e5f5','#fff3e0'][i],
      floor: ['#f1d4b3','#e6ccb2','#dde5b6','#e0d4fc','#f5cac3'][i],
      sofa: 'Pembe Kadife',
      table: 'Beyaz Yuvarlak',
      rug: 'Yıldızlı',
      lamp: 'Ay Lamba + Çiçek',
      decor: 'Çerçeve Seti'
    };
  });
  return o;
};

let state = {
  level: 1,
  stars: 120,
  lives: 3,
  lifeWaitUntil: 0,
  activeChar: 'lidya',
  equipped: { dress:null, acc:null, sword:null },
  owned: [],
  ownedGarden: [],
  ownedCafe: [],
  pets: [],
  iceCount: 0,
  iceSel: { type:'Külah', sauce:'Çilek' },
  rooms: defaultRooms(),
  selectedRoomChar: 'lidya'
};

function loadState(){
  try {
    const raw = localStorage.getItem(SAVE_KEY);
    if(raw){
      const parsed = JSON.parse(raw);
      state = Object.assign(state, parsed);
      state.rooms = Object.assign(defaultRooms(), parsed.rooms || {});
    }
  } catch(e){}
}
function saveState(notify=false){
  try { localStorage.setItem(SAVE_KEY, JSON.stringify(state)); } catch(e){}
  if(notify) showToast('✅ Tüm ilerleme ve odalar kaydedildi!');
}

function showToast(msg){
  const el = document.getElementById('toast');
  el.textContent = msg;
  el.classList.add('show');
  clearTimeout(el._t);
  el._t = setTimeout(()=>el.classList.remove('show'), 2200);
}

// Ses efekti (Web Audio API)
let actx;
function beep(freq=520, dur=0.09, type='sine'){
  try {
    if(!actx) actx = new (window.AudioContext||window.webkitAudioContext)();
    const o = actx.createOscillator(), g = actx.createGain();
    o.type = type; o.frequency.value = freq;
    g.gain.setValueAtTime(0.12, actx.currentTime);
    g.gain.exponentialRampToValueAtTime(0.001, actx.currentTime + dur);
    o.connect(g); g.connect(actx.destination);
    o.start(); o.stop(actx.currentTime + dur);
  } catch(e){}
}

// ===================== NET YÜZLÜ 2D SVG KARAKTER =====================
function charSVG(c, size=88, customMood=null){
  const m = customMood || c.mood || 'happy';
  const mouth = m === 'sullen'
    ? `<path d="M40 60 Q50 54 60 60" stroke="#b5485d" stroke-width="2.6" fill="none" stroke-linecap="round"/>`
    : m === 'peaceful'
    ? `<path d="M41 58 Q50 63 59 58" stroke="#c94f6d" stroke-width="2.6" fill="none" stroke-linecap="round"/>`
    : `<path d="M39 57 Q50 66 61 57" stroke="#c94f6d" stroke-width="2.8" fill="#ff9bb2" stroke-linecap="round"/>`;
  let hairBack = `<ellipse cx="50" cy="40" rx="28" ry="26" fill="${c.hair}"/>`;
  if(c.hairStyle==='long') hairBack = `<rect x="20" y="26" width="60" height="58" rx="28" fill="${c.hair}"/>`;
  if(c.hairStyle==='twin') hairBack = `<circle cx="18" cy="42" r="14" fill="${c.hair}"/><circle cx="82" cy="42" r="14" fill="${c.hair}"/><ellipse cx="50" cy="36" rx="27" ry="23" fill="${c.hair}"/>`;
  if(c.hairStyle==='ponytail') hairBack = `<ellipse cx="78" cy="36" rx="12" ry="20" fill="${c.hair}" transform="rotate(20 78 36)"/><ellipse cx="50" cy="36" rx="27" ry="23" fill="${c.hair}"/>`;
  return `<svg viewBox="0 0 100 112" width="${size}" height="${size*1.12}">
    ${hairBack}
    <!-- Gövde / Elbise -->
    <path d="M30 110 L36 74 Q50 68 64 74 L70 110 Z" fill="${c.dress}" stroke="#fff" stroke-width="2"/>
    <circle cx="50" cy="82" r="4" fill="#fff" opacity=".7"/>
    <!-- Yüz -->
    <circle cx="50" cy="44" r="24" fill="${c.skin}"/>
    <!-- Kakül -->
    <path d="M26 38 Q35 20 50 22 Q65 20 74 38 Q62 28 50 32 Q38 28 26 38Z" fill="${c.hair}"/>
    <!-- Gözler + Kirpik -->
    <ellipse cx="40" cy="45" rx="4.6" ry="5.5" fill="#222"/>
    <ellipse cx="60" cy="45" rx="4.6" ry="5.5" fill="#222"/>
    <circle cx="41.5" cy="43" r="1.8" fill="#fff"/>
    <circle cx="61.5" cy="43" r="1.8" fill="#fff"/>
    <path d="M34 40 Q40 36 46 40" stroke="#222" stroke-width="1.8" fill="none"/>
    <path d="M54 40 Q60 36 66 40" stroke="#222" stroke-width="1.8" fill="none"/>
    <!-- Allık -->
    <ellipse cx="33" cy="53" rx="5" ry="3" fill="#ff99b4" opacity=".55"/>
    <ellipse cx="67" cy="53" rx="5" ry="3" fill="#ff99b4" opacity=".55"/>
    <!-- Burun & Ağız -->
    <circle cx="50" cy="50" r="1.3" fill="#d9967a"/>
    ${mouth}
  </svg>`;
}

// ===================== 100+ BENZERSİZ DOLAP EŞYASI =====================
const COLORS = ['#ff5d8f','#4dabf7','#69db7c','#ffd43b','#b197fc','#ff922b','#20c997','#f06595','#748ffc','#a9e34b','#e64980','#15aabf'];
const PATTERNS = ['Düz','Puantiyeli','Çizgili','Yıldızlı','Çiçekli'];
const CLOSET_ITEMS = [];
function makeCloset(){
  const defs = [
    { cat:'dress', label:'Elbise', count:30, shape:(col,pat,i)=>{
      const patEl = pat==='Puantiyeli'?`<circle cx="24" cy="34" r="2.5" fill="#fff"/><circle cx="36" cy="36" r="2.5" fill="#fff"/><circle cx="30" cy="45" r="2.5" fill="#fff"/>`
        : pat==='Çizgili'?`<line x1="18"
