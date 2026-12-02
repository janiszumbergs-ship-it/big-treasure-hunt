<!DOCTYPE html>
<html lang="lv">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <meta name="theme-color" content="#f59e0b" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="default" />
  <meta name="apple-mobile-web-app-title" content="BIG TREASURE HUNT" />
  <title>BIG TREASURE HUNT</title>

  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Cinzel+Decorative:wght@700;900&family=Fredoka:wght@500;600;700&family=Plus+Jakarta+Sans:wght@500;600;700;800&display=swap" rel="stylesheet" />

  <style>
    * {
      box-sizing: border-box;
      -webkit-tap-highlight-color: transparent;
    }

    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      min-height: 100vh;
      overflow-x: hidden;
      font-family: 'Plus Jakarta Sans', sans-serif;
      background:
        radial-gradient(circle at 15% 10%, rgba(254, 240, 138, 0.72), transparent 42%),
        radial-gradient(circle at 88% 18%, rgba(125, 211, 252, 0.55), transparent 45%),
        radial-gradient(circle at 50% 95%, rgba(167, 243, 208, 0.52), transparent 50%),
        linear-gradient(180deg, #fffbeb 0%, #fef3c7 52%, #ecfdf5 100%);
      color: #1e293b;
    }

    .font-treasure {
      font-family: 'Cinzel Decorative', serif;
      letter-spacing: 0.04em;
    }

    .font-playful {
      font-family: 'Fredoka', sans-serif;
    }

    .treasure-title {
      background: linear-gradient(180deg, #b45309 0%, #78350f 65%, #451a03 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      filter: drop-shadow(0 2px 0 rgba(255, 255, 255, 0.9)) drop-shadow(0 4px 10px rgba(120, 53, 15, 0.22));
    }

    @keyframes pulseActivePin {
      0%, 100% {
        transform: translate(-50%, -50%) scale(1);
        box-shadow: 0 0 0 0 rgba(34, 197, 94, 0.75), 0 8px 18px rgba(21, 128, 61, 0.45);
      }
      50% {
        transform: translate(-50%, -50%) scale(1.14);
        box-shadow: 0 0 0 13px rgba(34, 197, 94, 0), 0 12px 24px rgba(21, 128, 61, 0.6);
      }
    }

    @keyframes pulseLockedPin {
      0%, 100% {
        transform: translate(-50%, -50%) scale(1);
        box-shadow: 0 0 0 0 rgba(239, 68, 68, 0.45), 0 6px 14px rgba(185, 28, 28, 0.35);
      }
      50% {
        transform: translate(-50%, -50%) scale(1.04);
        box-shadow: 0 0 0 7px rgba(239, 68, 68, 0), 0 8px 16px rgba(185, 28, 28, 0.45);
      }
    }

    .pin-active {
      background: radial-gradient(circle at 30% 28%, #4ade80, #16a34a 72%, #14532d 100%);
      border: 3px solid #ffffff;
      color: #ffffff;
      animation: pulseActivePin 1.45s infinite ease-in-out;
      cursor: pointer;
    }

    .pin-locked {
      background: radial-gradient(circle at 30% 28%, #f87171, #dc2626 72%, #7f1d1d 100%);
      border: 3px solid rgba(255, 255, 255, 0.92);
      color: #ffffff;
      transform: translate(-50%, -50%);
      animation: pulseLockedPin 2.8s infinite ease-in-out;
      cursor: pointer;
    }

    .pin-completed {
      background: radial-gradient(circle at 30% 28%, #38bdf8, #0284c7 75%, #0c4a6e 100%);
      border: 3px solid #ffffff;
      color: #ffffff;
      transform: translate(-50%, -50%);
      box-shadow: 0 6px 14px rgba(2, 132, 199, 0.38);
      cursor: pointer;
    }

    .map-frame {
      box-shadow:
        0 20px 45px -12px rgba(120, 53, 15, 0.25),
        0 0 0 1px rgba(217, 119, 6, 0.25),
        inset 0 2px 10px rgba(255, 255, 255, 0.75);
    }

    .modal-backdrop {
      background: rgba(15, 23, 42, 0.62);
      backdrop-filter: blur(5px);
    }

    @keyframes shakeError {
      0%, 100% { transform: translateX(0); }
      20% { transform: translateX(-7px); }
      40% { transform: translateX(7px); }
      60% { transform: translateX(-5px); }
      80% { transform: translateX(5px); }
    }

    .shake {
      animation: shakeError 0.36s ease-in-out;
    }
  </style>
</head>
<body class="min-h-screen flex flex-col items-center justify-start px-3 py-3 sm:px-6 sm:py-5">

  <!-- Augšējā vadības josla -->
  <header class="w-full max-w-2xl flex items-center justify-between gap-2 mb-3">
    <div class="flex items-center gap-2 bg-white/90 border border-amber-200 rounded-full px-3 py-1.5 shadow-sm">
      <span class="inline-flex h-6 w-6 items-center justify-center rounded-full bg-amber-100 text-amber-800 text-xs font-extrabold">🧭</span>
      <span id="progressBadge" class="text-xs sm:text-sm font-bold text-amber-950">0 / 12</span>
    </div>

    <div class="flex items-center gap-2">
      <button
        id="testModeBtn"
        type="button"
        onclick="toggleTestMode()"
        class="text-xs sm:text-sm font-bold px-3.5 py-1.5 rounded-full border transition shadow-sm bg-white/90 text-slate-700 border-slate-300 hover:bg-slate-50 cursor-pointer"
        aria-pressed="false"
      >
        Testa režīms
      </button>

      <button
        id="resetBtn"
        type="button"
        onclick="resetProgress()"
        title="Sākt no sākuma"
        class="text-xs sm:text-sm font-bold px-3 py-1.5 rounded-full border border-rose-200 bg-white/90 text-rose-700 hover:bg-rose-50 transition shadow-sm cursor-pointer"
      >
        ↺
      </button>
    </div>
  </header>

  <!-- Galvenais saturs -->
  <main class="w-full max-w-2xl flex flex-col items-center">
    <!-- Virsraksts -->
    <h1 class="font-treasure treasure-title text-center text-2xl sm:text-4xl md:text-[2.65rem] font-black leading-tight mb-2.5 select-none">
      BIG TREASURE HUNT
    </h1>

    <!-- Dinamiskais statusa / taimera logs -->
    <div
      id="statusBanner"
      class="w-full max-w-xl rounded-2xl px-4 py-2.5 mb-3.5 text-center font-playful text-base sm:text-xl font-semibold border-2 shadow-sm transition-all duration-300 bg-emerald-50 border-emerald-400 text-emerald-900"
    >
      Saņemies Dita, tu to vari!
    </div>

    <!-- Kartes konteiners ar fiksētiem punktiem -->
    <div class="map-frame relative w-full rounded-3xl overflow-hidden bg-[#fde68a] border-4 border-amber-300/90 select-none">
      <div class="relative w-full aspect-[4/5] sm:aspect-[10/11]">
        <svg
          viewBox="0 0 1000 1250"
          class="w-full h-full block"
          preserveAspectRatio="none"
          aria-hidden="true"
        >
          <defs>
            <linearGradient id="seaGrad" x1="0%" y1="0%" x2="100%" y2="100%">
              <stop offset="0%" stop-color="#38bdf8" />
              <stop offset="55%" stop-color="#0284c7" />
              <stop offset="100%" stop-color="#0369a1" />
            </linearGradient>

            <linearGradient id="islandGrad" x1="15%" y1="5%" x2="85%" y2="95%">
              <stop offset="0%" stop-color="#fef08a" />
              <stop offset="48%" stop-color="#fde047" />
              <stop offset="100%" stop-color="#facc15" />
            </linearGradient>

            <linearGradient id="meadowSoft" x1="0%" y1="0%" x2="100%" y2="100%">
              <stop offset="0%" stop-color="#bbf7d0" stop-opacity="0.75" />
              <stop offset="100%" stop-color="#86efac" stop-opacity="0.55" />
            </linearGradient>

            <linearGradient id="sandBar" x1="0%" y1="0%" x2="100%" y2="0%">
              <stop offset="0%" stop-color="#fef9c3" />
              <stop offset="100%" stop-color="#fde68a" />
            </linearGradient>

            <pattern id="gridDots" width="40" height="40" patternUnits="userSpaceOnUse">
              <circle cx="20" cy="20" r="1.4" fill="#b45309" fill-opacity="0.14" />
            </pattern>
          </defs>

          <!-- Jūra / apkārtne -->
          <rect width="1000" height="1250" fill="url(#seaGrad)" />

          <!-- Dekoratīvi viļņi -->
          <path d="M 55 155 Q 105 140 155 155 T 255 155" fill="none" stroke="#bae6fd" stroke-width="5" stroke-linecap="round" opacity="0.65" />
          <path d="M 740 245 Q 795 230 850 245 T 955 245" fill="none" stroke="#bae6fd" stroke-width="5" stroke-linecap="round" opacity="0.6" />
          <path d="M 65 985 Q 125 970 185 985 T 305 985" fill="none" stroke="#bae6fd" stroke-width="5" stroke-linecap="round" opacity="0.65" />
          <path d="M 710 1090 Q 770 1075 830 1090 T 945 1090" fill="none" stroke="#bae6fd" stroke-width="5" stroke-linecap="round" opacity="0.55" />

          <!-- Smilšu krasts ap salu -->
          <path
            d="M 225 112 C 365 55, 665 65, 790 175 C 905 275, 895 450, 815 575 C 745 685, 885 815, 835 975 C 790 1115, 585 1185, 385 1155 C 205 1128, 110 995, 135 835 C 155 705, 255 635, 210 495 C 165 355, 95 170, 225 112 Z"
            fill="url(#sandBar)"
            opacity="0.88"
          />

          <!-- Galvenā dārgumu sala -->
          <path
            d="M 242 132 C 372 78, 652 88, 768 192 C 875 288, 865 448, 792 568 C 725 678, 860 808, 812 960 C 770 1092, 575 1158, 392 1130 C 225 1105, 138 980, 160 828 C 180 705, 278 632, 232 492 C 188 358, 125 182, 242 132 Z"
            fill="url(#islandGrad)"
            stroke="#d97706"
            stroke-width="8"
          />

          <!-- Smalks tīkla raksts uz salas -->
          <path
            d="M 242 132 C 372 78, 652 88, 768 192 C 875 288, 865 448, 792 568 C 725 678, 860 808, 812 960 C 770 1092, 575 1158, 392 1130 C 225 1105, 138 980, 160 828 C 180 705, 278 632, 232 492 C 188 358, 125 182, 242 132 Z"
            fill="url(#gridDots)"
          />

          <!-- Zaļās pļavas un birzis -->
          <ellipse cx="330" cy="255" rx="95" ry="58" fill="url(#meadowSoft)" />
          <ellipse cx="660" cy="345" rx="110" ry="66" fill="url(#meadowSoft)" />
          <ellipse cx="345" cy="765" rx="105" ry="68" fill="url(#meadowSoft)" />
          <ellipse cx="645" cy="945" rx="115" ry="65" fill="url(#meadowSoft)" />

          <!-- Kalni augšā -->
          <g transform="translate(465, 112)">
            <polygon points="0,78 48,8 96,78" fill="#d97706" stroke="#78350f" stroke-width="4" stroke-linejoin="round" />
            <polygon points="48,8 66,34 48,42 32,33" fill="#fffbeb" />
            <polygon points="68,78 112,18 156,78" fill="#b45309" stroke="#78350f" stroke-width="4" stroke-linejoin="round" />
            <polygon points="112,18 128,40 112,48 98,39" fill="#fffbeb" />
          </g>

          <!-- Kompasa roze augšējā labajā pusē -->
          <g transform="translate(835, 135)">
            <circle cx="0" cy="0" r="46" fill="#fffbeb" fill-opacity="0.92" stroke="#b45309" stroke-width="4" />
            <circle cx="0" cy="0" r="37" fill="none" stroke="#d97706" stroke-width="1.5" stroke-dasharray="4 4" />
            <polygon points="0,-32 8,-8 0,-12 -8,-8" fill="#dc2626" />
            <polygon points="0,32 8,8 0,12 -8,8" fill="#78350f" />
            <polygon points="32,0 8,8 12,0 8,-8" fill="#78350f" />
            <polygon points="-32,0 -8,8 -12,0 -8,-8" fill="#78350f" />
            <circle cx="0" cy="0" r="5" fill="#f59e0b" stroke="#78350f" stroke-width="2" />
            <text x="0" y="-36" text-anchor="middle" font-size="13" font-weight="800" fill="#78350f">Z</text>
          </g>

          <!-- Dekoratīvas eglītes / kociņi -->
          <g fill="#15803d" stroke="#14532d" stroke-width="2.5">
            <polygon points="235,345 253,305 271,345" />
            <polygon points="208,370 226,332 244,370" />
            <polygon points="735,445 753,406 771,445" />
            <polygon points="245,935 263,896 281,935" />
            <polygon points="725,795 743,756 761,795" />
          </g>

          <!-- Dārgumu lāde finišā (12. punkts) -->
          <g transform="translate(495, 1030)">
            <ellipse cx="0" cy="34" rx="46" ry="11" fill="#92400e" opacity="0.28" />
            <rect x="-34" y="-8" width="68" height="38" rx="7" fill="#b45309" stroke="#451a03" stroke-width="4" />
            <path d="M -34 -8 Q 0 -30 34 -8 Z" fill="#d97706" stroke="#451a03" stroke-width="4" stroke-linejoin="round" />
            <rect x="-18" y="-14" width="8" height="44" fill="#fbbf24" stroke="#451a03" stroke-width="2.5" />
            <rect x="10" y="-14" width="8" height="44" fill="#fbbf24" stroke="#451a03" stroke-width="2.5" />
            <rect x="-7" y="4" width="14" height="16" rx="3" fill="#fef08a" stroke="#451a03" stroke-width="2.5" />
          </g>

          <!-- Punktētā taka no 1. līdz 12. punktam -->
          <path
            d="M 240 215
               C 360 175, 490 250, 565 245
               C 655 240, 715 315, 625 385
               C 535 455, 355 415, 335 505
               C 315 595, 560 565, 655 635
               C 745 700, 685 785, 545 775
               C 415 765, 255 755, 255 845
               C 255 930, 465 885, 575 915
               C 675 942, 685 1035, 565 1045
               L 495 1030"
            fill="none"
            stroke="#92400e"
            stroke-width="8"
            stroke-linecap="round"
            stroke-dasharray="1 22"
            opacity="0.72"
          />
        </svg>

        <!-- 12 fiksēti punkti kartē -->
        <div id="pinsLayer" class="absolute inset-0"></div>
      </div>
    </div>
  </main>

  <!-- Uzdevuma modālais logs -->
  <div
    id="taskModal"
    class="fixed inset-0 z-50 hidden items-center justify-center p-3 sm:p-5 modal-backdrop"
    role="dialog"
    aria-modal="true"
    aria-labelledby="modalTitle"
  >
    <div
      id="modalCard"
      class="w-full max-w-lg max-h-[92vh] overflow-y-auto rounded-3xl bg-white border-4 border-amber-300 shadow-2xl p-4 sm:p-6 relative"
    >
      <div class="flex items-center justify-between gap-2 mb-3">
        <span
          id="modalBadge"
          class="inline-flex items-center px-3 py-1 rounded-full text-xs sm:text-sm font-extrabold bg-emerald-100 text-emerald-900 border border-emerald-300"
        >
          1. UZDEVUMS
        </span>
        <button
          type="button"
          onclick="closeModal()"
          aria-label="Aizvērt"
          class="h-9 w-9 rounded-full bg-slate-100 hover:bg-slate-200 text-slate-700 font-bold flex items-center justify-center transition cursor-pointer"
        >
          ✕
        </button>
      </div>

      <h2 id="modalTitle" class="font-playful text-xl sm:text-2xl font-bold text-slate-900 mb-3"></h2>

      <!-- Dinamiskais uzdevuma saturs -->
      <div id="modalBody" class="mb-4"></div>

      <!-- Paroles ievades bloks -->
      <form id="passwordForm" onsubmit="handlePasswordSubmit(event)" class="space-y-2.5">
        <label for="passwordInput" class="block text-xs font-extrabold uppercase tracking-wider text-slate-500">
          Parole nākamā uzdevuma atvēršanai:
        </label>
        <input
          id="passwordInput"
          type="text"
          autocomplete="off"
          placeholder="Ievadi paroli..."
          class="w-full rounded-xl border-2 border-slate-300 focus:border-emerald-500 focus:outline-none px-3.5 py-2.5 text-base font-semibold text-slate-900 bg-slate-50"
        />
        <p id="passwordFeedback" class="text-sm font-bold min-h-[1.25rem] text-rose-600"></p>
        <div class="flex items-center gap-2 pt-1">
          <button
            type="submit"
            class="flex-1 rounded-xl bg-emerald-600 hover:bg-emerald-700 active:scale-[0.99] text-white font-bold py-2.5 px-4 shadow transition cursor-pointer"
          >
            Apstiprināt
          </button>
          <button
            type="button"
            onclick="closeModal()"
            class="rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 font-bold py-2.5 px-4 transition cursor-pointer"
          >
            Aizvērt
          </button>
        </div>
      </form>
    </div>
  </div>

  <script>
    const STORAGE_KEY = 'big_treasure_hunt_dita_state_v1';

    // Fiksētas koordinātas (%) kartē no 1. līdz 12. punktam
    const STAGES = [
      { id: 1, x: 24, y: 17.2, password: '2106' },
      { id: 2, x: 56.5, y: 19.6, password: 'NOEL' },
      { id: 3, x: 62.5, y: 30.8, password: 'SMILTIS' },
      { id: 4, x: 33.5, y: 40.4, password: 'ELINA' },
      { id: 5, x: 65.5, y: 50.8, password: 'DITA5' },
      { id: 6, x: 54.5, y: 62.0, password: 'DITA6' },
      { id: 7, x: 25.5, y: 67.6, password: 'DITA7' },
      { id: 8, x: 57.5, y: 73.2, password: 'DITA8' },
      { id: 9, x: 56.5, y: 83.6, password: 'DITA9' },
      { id: 10, x: 49.5, y: 82.4, password: 'DITA10' },
      { id: 11, x: 42.0, y: 88.0, password: 'DITA11' },
      { id: 12, x: 49.5, y: 92.4, password: 'FINISS' }
    ];

    let state = loadState();
    let activeStageId = null;
    let countdownInterval = null;

    function loadState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (raw) {
          const parsed = JSON.parse(raw);
          return {
            currentStage: typeof parsed.currentStage === 'number' ? Math.min(Math.max(parsed.currentStage, 1), 12) : 1,
            completed: Array.isArray(parsed.completed) ? parsed.completed : [],
            testMode: Boolean(parsed.testMode),
            timerEndAt: typeof parsed.timerEndAt === 'number' ? parsed.timerEndAt : null
          };
        }
      } catch (e) {
        // Ignorējam krātuves kļūdas
      }
      return {
        currentStage: 1,
        completed: [],
        testMode: false,
        timerEndAt: null
      };
    }

    function saveState() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
      } catch (e) {
        // Ignorējam krātuves kļūdas
      }
    }

    function ensureTimerRunning() {
      if (!state.timerEndAt) {
        state.timerEndAt = Date.now() + 45 * 60 * 1000;
        saveState();
      }
    }

    function formatRemaining(ms) {
      const totalSec = Math.max(0, Math.floor(ms / 1000));
      const hours = Math.floor(totalSec / 3600);
      const mins = Math.floor((totalSec % 3600) / 60);
      const secs = totalSec % 60;
      const mm = String(mins).padStart(2, '0');
      const ss = String(secs).padStart(2, '0');
      return hours > 0 ? `${hours}:${mm}:${ss}` : `${mm}:${ss}`;
    }

    function updateStatusBanner() {
      const banner = document.getElementById('statusBanner');
      if (!state.timerEndAt) {
        banner.className =
          'w-full max-w-xl rounded-2xl px-4 py-2.5 mb-3.5 text-center font-playful text-base sm:text-xl font-semibold border-2 shadow-sm transition-all duration-300 bg-emerald-50 border-emerald-400 text-emerald-900';
        banner.textContent = 'Saņemies Dita, tu to vari!';
        return;
      }

      const remaining = state.timerEndAt - Date.now();
      if (remaining > 0) {
        banner.className =
          'w-full max-w-xl rounded-2xl px-4 py-2.5 mb-3.5 text-center font-playful text-base sm:text-xl font-bold border-2 shadow-sm transition-all duration-300 bg-amber-50 border-amber-400 text-amber-950';
        banner.textContent = `Atlikušais laiks: ${formatRemaining(remaining)}`;
      } else {
        banner.className =
          'w-full max-w-xl rounded-2xl px-4 py-2.5 mb-3.5 text-center font-playful text-base sm:text-xl font-bold border-2 shadow-sm transition-all duration-300 bg-emerald-50 border-emerald-500 text-emerald-900';
        banner.textContent = 'Saņemies Dita, tu to vari!';
      }
    }

    function startTicker() {
      if (countdownInterval) clearInterval(countdownInterval);
      updateStatusBanner();
      countdownInterval = setInterval(updateStatusBanner, 1000);
    }

    function renderPins() {
      const layer = document.getElementById('pinsLayer');
      layer.innerHTML = '';

      STAGES.forEach((stage) => {
        const isCompleted = state.completed.includes(stage.id);
        const isCurrent = stage.id === state.currentStage;
        const canOpen = state.testMode || isCurrent || isCompleted;

        const btn = document.createElement('button');
        btn.type = 'button';
        btn.style.left = `${stage.x}%`;
        btn.style.top = `${stage.y}%`;

        let stateClass = 'pin-locked';
        if (isCurrent) {
          stateClass = 'pin-active';
        } else if (isCompleted) {
          stateClass = 'pin-completed';
        }

        btn.className = `absolute w-9 h-9 sm:w-11 sm:h-11 rounded-full font-playful font-bold text-sm sm:text-base flex items-center justify-center transition ${stateClass}`;
        btn.textContent = String(stage.id);
        btn.setAttribute('aria-label', `${stage.id}. punkts`);

        btn.addEventListener('click', () => {
          if (!canOpen) {
            btn.classList.add('shake');
            setTimeout(() => btn.classList.remove('shake'), 380);
            return;
          }
          openStageModal(stage.id);
        });

        layer.appendChild(btn);
      });

      document.getElementById('progressBadge').textContent = `${state.completed.length} / 12`;

      const testBtn = document.getElementById('testModeBtn');
      testBtn.setAttribute('aria-pressed', String(state.testMode));
      if (state.testMode) {
        testBtn.className =
          'text-xs sm:text-sm font-bold px-3.5 py-1.5 rounded-full border transition shadow-sm bg-amber-500 text-white border-amber-600 cursor-pointer';
      } else {
        testBtn.className =
          'text-xs sm:text-sm font-bold px-3.5 py-1.5 rounded-full border transition shadow-sm bg-white/90 text-slate-700 border-slate-300 hover:bg-slate-50 cursor-pointer';
      }
    }

    // Īstās fotogrāfijas faili no repozitorija saknes: map1.jpg un map3.jpg
    function buildStageContent(stageId) {
      if (stageId === 1) {
        return `
          <div class="rounded-2xl overflow-hidden border-2 border-slate-200 bg-slate-100 shadow-inner">
            <img
              src="./map1.jpg"
              alt="1. uzdevuma karte"
              class="w-full max-h-[58vh] object-contain mx-auto block bg-slate-900"
            />
          </div>
        `;
      }

      if (stageId === 2) {
        return `
          <div class="rounded-2xl border-2 border-slate-200 bg-white py-10 px-6 flex items-center justify-center shadow-inner">
            <span class="font-playful text-3xl sm:text-4xl font-bold tracking-wide text-slate-900">
              Noel Noel
            </span>
          </div>
        `;
      }

      if (stageId === 3) {
        return `
          <div class="rounded-2xl overflow-hidden border-2 border-slate-200 bg-slate-100 shadow-inner">
            <img
              src="./map3.jpg"
              alt="3. uzdevuma karte"
              class="w-full max-h-[58vh] object-contain mx-auto block bg-slate-900"
            />
          </div>
        `;
      }

      if (stageId === 4) {
        return `
          <div class="rounded-2xl border-2 border-amber-200 bg-amber-50/70 py-9 px-6 flex items-center justify-center shadow-inner">
            <span class="font-playful text-3xl sm:text-4xl font-bold text-amber-950">
              "Elīna"
            </span>
          </div>
        `;
      }

      return `
        <div class="rounded-2xl border-2 border-dashed border-amber-300 bg-amber-50/60 py-8 px-5 text-center">
          <p class="font-playful text-lg font-bold text-amber-950">${stageId}. uzdevums</p>
        </div>
      `;
    }

    function openStageModal(stageId) {
      ensureTimerRunning();
      updateStatusBanner();

      activeStageId = stageId;
      const stage = STAGES.find((s) => s.id === stageId);
      if (!stage) return;

      document.getElementById('modalBadge').textContent = `${stage.id}. UZDEVUMS`;
      document.getElementById('modalTitle').textContent = `${stage.id}. uzdevums`;
      document.getElementById('modalBody').innerHTML = buildStageContent(stage.id);

      const input = document.getElementById('passwordInput');
      const feedback = document.getElementById('passwordFeedback');
      input.value = state.testMode ? stage.password : '';
      feedback.textContent = '';

      const modal = document.getElementById('taskModal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');

      setTimeout(() => input.focus(), 60);
    }

    function closeModal() {
      const modal = document.getElementById('taskModal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
      activeStageId = null;
    }

    function handlePasswordSubmit(event) {
      event.preventDefault();
      if (!activeStageId) return;

      const stage = STAGES.find((s) => s.id === activeStageId);
      const input = document.getElementById('passwordInput');
      const feedback = document.getElementById('passwordFeedback');
      const card = document.getElementById('modalCard');

      const entered = input.value.trim().toUpperCase();
      const expected = stage.password.toUpperCase();

      if (entered === expected) {
        if (!state.completed.includes(stage.id)) {
          state.completed.push(stage.id);
        }
        if (stage.id < 12 && state.currentStage <= stage.id) {
          state.currentStage = stage.id + 1;
        }
        saveState();
        renderPins();
        closeModal();
      } else {
        feedback.textContent = 'Nepareiza parole!';
        card.classList.remove('shake');
        void card.offsetWidth;
        card.classList.add('shake');
      }
    }

    function toggleTestMode() {
      state.testMode = !state.testMode;
      if (state.testMode) {
        ensureTimerRunning();
      }
      saveState();
      renderPins();
      updateStatusBanner();
    }

    function resetProgress() {
      state = {
        currentStage: 1,
        completed: [],
        testMode: state.testMode,
        timerEndAt: null
      };
      saveState();
      renderPins();
      updateStatusBanner();
    }

    document.getElementById('taskModal').addEventListener('click', (e) => {
      if (e.target.id === 'taskModal') {
        closeModal();
      }
    });

    document.addEventListener('keydown', (e) => {
      if (e.key === 'Escape') {
        closeModal();
      }
    });

    renderPins();
    startTicker();
  </script>
</body>
</html>
