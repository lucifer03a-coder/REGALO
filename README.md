
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover" />
  <title>Feliz Navidad, Dayana</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    html, body {
      width: 100%;
      height: 100%;
      height: 100dvh;
      background: #050505;
      overflow: hidden;
      font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Courier New", monospace;
      color: #f9eef4;
      -webkit-tap-highlight-color: transparent;
      touch-action: none;
      overscroll-behavior: none;
      user-select: none;
      -webkit-user-select: none;
    }
    canvas { display: block; width: 100%; height: 100%; }

    /* Pantalla inicial del regalo - Rojo Navidad */
    .gift-overlay {
      position: fixed;
      inset: 0;
      background: radial-gradient(circle at center, #3b050b 0%, #0d0204 75%);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      z-index: 20;
      cursor: pointer;
      padding: 20px;
      transition: opacity 1.1s ease, visibility 1.1s ease;
    }
    .gift-overlay.opened {
      opacity: 0;
      visibility: hidden;
      pointer-events: none;
    }
    .gift-label {
      margin-bottom: 42px;
      font-size: 15px;
      letter-spacing: 0.12em;
      color: #ffd8d8;
      text-shadow: 0 0 18px rgba(255, 50, 60, 0.85);
      animation: pulseText 2.2s ease-in-out infinite;
    }
    @keyframes pulseText {
      0%, 100% { opacity: 0.75; transform: translateY(0); }
      50% { opacity: 1; transform: translateY(-4px); }
    }

    /* Caja de regalo CSS - Rojo Navidad */
    .gift-box {
      position: relative;
      width: 150px;
      height: 130px;
      transition: transform 0.3s ease;
    }
    .gift-overlay:hover .gift-box { transform: scale(1.06); }
    .gift-body {
      position: absolute;
      bottom: 0;
      width: 150px;
      height: 100px;
      background: linear-gradient(145deg, #c61a27, #7a0912);
      border-radius: 6px;
      box-shadow: 0 18px 45px rgba(220, 30, 45, 0.45), inset 0 -10px 20px rgba(0,0,0,0.3);
    }
    .gift-body::before {
      content: "";
      position: absolute;
      left: 50%;
      top: 0;
      bottom: 0;
      width: 24px;
      transform: translateX(-50%);
      background: linear-gradient(90deg, #ffeaea, #ffb8b8, #ffeaea);
      box-shadow: 0 0 12px rgba(255, 220, 220, 0.6);
    }
    .gift-lid {
      position: absolute;
      top: 0;
      left: -8px;
      width: 166px;
      height: 36px;
      background: linear-gradient(145deg, #e32433, #8f0d17);
      border-radius: 6px;
      box-shadow: 0 8px 20px rgba(0,0,0,0.45);
      z-index: 2;
      transition: transform 0.75s cubic-bezier(0.22, 1, 0.36, 1), opacity 0.65s ease;
    }
    .gift-lid::before {
      content: "";
      position: absolute;
      left: 50%;
      top: 0;
      bottom: 0;
      width: 24px;
      transform: translateX(-50%);
      background: linear-gradient(90deg, #ffeaea, #ffb8b8, #ffeaea);
    }
    .bow {
      position: absolute;
      top: -28px;
      left: 50%;
      transform: translateX(-50%);
      width: 72px;
      height: 32px;
      z-index: 3;
      transition: transform 0.75s cubic-bezier(0.22, 1, 0.36, 1), opacity 0.65s ease;
    }
    .bow::before, .bow::after {
      content: "";
      position: absolute;
      width: 34px;
      height: 26px;
      border: 6px solid #fff0f0;
      border-radius: 50% 50% 0 50%;
      box-shadow: 0 0 14px rgba(255, 200, 200, 0.7);
    }
    .bow::before { left: 0; transform: rotate(22deg); }
    .bow::after { right: 0; border-radius: 50% 50% 50% 0; transform: rotate(-22deg); }

    .gift-overlay.opening .gift-lid {
      transform: translateY(-130px) rotate(-18deg) scale(1.1);
      opacity: 0;
    }
    .gift-overlay.opening .bow {
      transform: translate(-50%, -150px) rotate(-25deg) scale(1.1);
      opacity: 0;
    }
    .gift-overlay.opening .gift-box {
      transform: scale(1.25);
      transition: transform 0.9s ease;
    }
    .gift-hint {
      margin-top: 34px;
      font-size: 11px;
      color: rgba(255, 215, 215, 0.72);
      letter-spacing: 0.08em;
      text-align: center;
      padding: 0 20px;
      line-height: 1.5;
    }

    /* Barra superior de cartas para que NUNCA se encimen con las flores */
    .letters-layer {
      position: fixed;
      top: calc(36px + env(safe-area-inset-top, 0px));
      left: 0;
      right: 0;
      display: flex;
      justify-content: center;
      align-items: center;
      gap: 10px;
      padding: 0 12px;
      pointer-events: none;
      z-index: 5;
      opacity: 0;
      transition: opacity 1.2s ease 0.8s;
    }
    .letters-layer.visible { opacity: 1; }
    .letter-btn {
      position: relative;
      pointer-events: auto;
      background: rgba(255, 190, 220, 0.14);
      border: 1px solid rgba(255, 190, 220, 0.45);
      border-radius: 10px;
      padding: 8px 11px;
      color: #ffe4f0;
      font-size: 16px;
      cursor: pointer;
      backdrop-filter: blur(4px);
      -webkit-backdrop-filter: blur(4px);
      box-shadow: 0 0 18px rgba(255, 118, 178, 0.35);
      transition: transform 0.25s ease, background 0.25s ease, border-color 0.25s ease;
      animation: floatLetter 3.6s ease-in-out infinite;
      display: flex;
      align-items: center;
      gap: 4px;
    }
    .letter-btn span {
      font-size: 10px;
      letter-spacing: 0.05em;
      font-family: inherit;
    }
    .letter-btn:hover {
      transform: scale(1.12) !important;
      background: rgba(255, 120, 180, 0.30);
      border-color: #ffd0e6;
    }
    .letter-btn.read {
      opacity: 0.58;
      border-color: rgba(130, 215, 255, 0.45);
      box-shadow: 0 0 12px rgba(100, 200, 255, 0.22);
    }
    @keyframes floatLetter {
      0%, 100% { transform: translateY(0); }
      50% { transform: translateY(-5px); }
    }

    /* Modal de la carta secreta */
    .letter-modal {
      position: fixed;
      inset: 0;
      background: rgba(5, 2, 8, 0.72);
      backdrop-filter: blur(6px);
      -webkit-backdrop-filter: blur(6px);
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 20px;
      z-index: 30;
      opacity: 0;
      visibility: hidden;
      transition: opacity 0.35s ease, visibility 0.35s ease;
    }
    .letter-modal.open {
      opacity: 1;
      visibility: visible;
    }
    .letter-card {
      position: relative;
      width: 100%;
      max-width: 340px;
      background: linear-gradient(155deg, rgba(40, 14, 28, 0.96), rgba(14, 18, 34, 0.96));
      border: 1px solid rgba(255, 182, 216, 0.55);
      border-radius: 14px;
      padding: 24px 22px 20px;
      box-shadow: 0 20px 60px rgba(255, 100, 170, 0.28);
      text-align: center;
      transform: translateY(18px) scale(0.95);
      transition: transform 0.35s cubic-bezier(0.22, 1, 0.36, 1);
    }
    .letter-modal.open .letter-card {
      transform: translateY(0) scale(1);
    }
    .letter-card h3 {
      font-size: 14px;
      color: #ffd0e6;
      letter-spacing: 0.08em;
      margin-bottom: 12px;
      text-shadow: 0 0 12px rgba(255, 118, 178, 0.6);
    }
    .letter-card p {
      font-size: 13px;
      line-height: 1.6;
      color: #f9eef4;
      margin-bottom: 18px;
    }
    .letter-close {
      background: rgba(255, 120, 180, 0.22);
      border: 1px solid rgba(255, 182, 216, 0.55);
      color: #ffe8f2;
      padding: 7px 18px;
      border-radius: 999px;
      font-family: inherit;
      font-size: 11px;
      letter-spacing: 0.08em;
      cursor: pointer;
    }
    .letter-close:hover {
      background: rgba(255, 120, 180, 0.4);
    }

    /* HUD */
    .hud {
      position: fixed;
      left: 18px;
      right: 18px;
      bottom: calc(18px + env(safe-area-inset-bottom, 0px));
      pointer-events: none;
      text-shadow: 0 0 14px rgba(255, 130, 185, 0.55);
      z-index: 2;
      opacity: 0;
      transition: opacity 1.2s ease 0.4s;
    }
    .hud.visible { opacity: 1; }
    .hud .title { font-size: 16px; font-weight: 700; letter-spacing: 0.06em; }
    .hud .sub { font-size: 11px; color: #e2c5d4; margin-top: 3px; line-height: 1.35; }
    .hint {
      position: fixed;
      top: calc(12px + env(safe-area-inset-top, 0px));
      left: 14px;
      right: 14px;
      font-size: 10px;
      color: rgba(248, 238, 244, 0.58);
      pointer-events: none;
      text-align: center;
      opacity: 0;
      transition: opacity 1.2s ease 0.6s;
      z-index: 2;
    }
    .hint.visible { opacity: 1; }
  </style>
</head>
<body>
  <!-- Caja de regalo inicial -->
  <div class="gift-overlay" id="giftOverlay">
    <div class="gift-label">Para Dayana ✦</div>
    <div class="gift-box">
      <div class="bow"></div>
      <div class="gift-lid"></div>
      <div class="gift-body"></div>
    </div>
    <div class="gift-hint">Esta navidad no podré estar presente contigo, pero siempre estaré para ti.</div>
  </div>

  <!-- Cartas ordenadas arriba para no encimarse con las flores -->
  <div class="letters-layer" id="lettersLayer"></div>

  <!-- Modal para leer cada mensaje secreto -->
  <div class="letter-modal" id="letterModal">
    <div class="letter-card">
      <h3 id="letterTitle">Nota secreta ✦</h3>
      <p id="letterBody"></p>
      <button class="letter-close" id="letterClose">cerrar carta</button>
    </div>
  </div>

  <div class="hint" id="hint">toca: Cambiar de color · Mantén: Pausa · Desliza: Rotar</div>
  <canvas id="c"></canvas>
  <div class="hud" id="hud">
    <div class="title" id="title"> ✦ Feliz Navidad, Dayana ✦</div>
    <div class="sub" id="dedication">Con mucho cariño y amor para ti. De parte de tu querido polito canché.</div>
    <div class="sub" id="stats">De parte de tu querido polito canché</div>
  </div>

  <script>
    const canvas = document.getElementById("c");
    const ctx = canvas.getContext("2d", { alpha: false });
    const statsEl = document.getElementById("stats");
    const giftOverlay = document.getElementById("giftOverlay");
    const hudEl = document.getElementById("hud");
    const hintEl = document.getElementById("hint");
    const lettersLayer = document.getElementById("lettersLayer");
    const letterModal = document.getElementById("letterModal");
    const letterTitle = document.getElementById("letterTitle");
    const letterBody = document.getElementById("letterBody");
    const letterClose = document.getElementById("letterClose");

    // ✦ Mensajes secretos de las cartas ✦
    const SECRET_LETTERS = [
      {
        label: "1",
        title: "Lo que más me gusta de ti ✦",
        body: "Me encanta tu forma de ser, tu sonrisa tan sobresaliente de todas y cómo logras hacer que hasta un día normal se sienta especial.",
        delay: "0s"
      },
      {
        label: "2",
        title: "Mi regalo de Navidad o Reyes",
        body: "Que nunca te falten motivos para sonreír, y ojalá yo pueda seguir siendo parte de muchos de ellos.",
        delay: "0.4s"
      },
      {
        label: "3",
        title: "Un secreto...",
        body: "Cada vez que veo tu nombre en mi teléfono, me sacas una sonrisa sin siquiera intentarlo.",
        delay: "0.8s"
      },
      {
        label: "4",
        title: "Sobre estas flores",
        body: "Se lo mucho que te encantan las flores, así que te hice unas que nunca se apagan y siempre llevan tu nombre.",
        delay: "1.2s"
      },
      {
        label: "5",
        title: "Para ti, Dayana ♥",
        body: "Te quiero mucho, me gustas demasiado y te amo. Gracias por existir y por ser tú.",
        delay: "1.6s"
      }
    ];

    // Crear los botones de las cartas en fila superior sin tapar el ramo
    SECRET_LETTERS.forEach((item) => {
      const btn = document.createElement("button");
      btn.className = "letter-btn";
      btn.style.animationDelay = item.delay;
      btn.innerHTML = `✉<span>${item.label}</span>`;
      btn.addEventListener("click", (e) => {
        e.stopPropagation();
        letterTitle.textContent = item.title;
        letterBody.textContent = item.body;
        letterModal.classList.add("open");
        btn.classList.add("read");
      });
      lettersLayer.appendChild(btn);
    });

    letterClose.addEventListener("click", () => {
      letterModal.classList.remove("open");
    });
    letterModal.addEventListener("click", (e) => {
      if (e.target === letterModal) letterModal.classList.remove("open");
    });

    let giftOpened = false;

    giftOverlay.addEventListener("click", () => {
      if (giftOpened) return;
      giftOpened = true;
      elapsed = 0;
      lastTime = performance.now();
      giftOverlay.classList.add("opening");
      setTimeout(() => {
        giftOverlay.classList.add("opened");
        hudEl.classList.add("visible");
        hintEl.classList.add("visible");
        lettersLayer.classList.add("visible");
      }, 650);
    });

    // Palabras y frases integradas en los materiales ASCII
    const TOKENS = {
      lily:       ["~;", "Dayana", "teamoDayana"],
      stamen:     ["i;", "luz", "01*+"],
      rose:       ["(;)", "megustas", "tequieromucho"],
      leaf:       [";,", "leaf()", "Dayana"],
      wrap:       [":;", "teamo", "DayanaWrapPaper"],
      ribbon:     ["=-", "bow()", "tequieromucho"],
      jellyBlue:  ["~o", "azul*", "DayanaMedusa"],
      jellyPink:  ["~@", "rosa*", "teamoDayana"],
      tentBlue:   ["|:", "luz~", "megustas"],
      tentPink:   ["|;", "teamo~", "tequieromucho"],
      dew:        ["o", "✦", "@teamo"],
      ambient:    ["teamo", "megustas", "tequieromuchoDayana"]
    };

    const THEMES = [
      {
        name: "Rosa & Medusas",
        bg: "#050505",
        lily: [252, 114, 176],
        stamen: [236, 214, 128],
        rose: [246, 152, 156],
        leaf: [98, 160, 80],
        wrap: [236, 156, 180],
        ribbon: [255, 238, 228],
        jellyBlue: [88, 205, 255],
        jellyPink: [255, 110, 195],
        tentBlue: [110, 180, 255],
        tentPink: [255, 145, 210],
        dew: [255, 252, 255],
        glow: "rgba(255, 118, 178, 0.25)"
      },
      {
        name: "Navidad Clásica",
        bg: "#060203",
        lily: [255, 76, 100],
        stamen: [255, 226, 124],
        rose: [230, 48, 66],
        leaf: [56, 158, 94],
        wrap: [220, 180, 124],
        ribbon: [255, 242, 198],
        jellyBlue: [110, 220, 255],
        jellyPink: [255, 125, 185],
        tentBlue: [130, 200, 255],
        tentPink: [255, 150, 200],
        dew: [255, 252, 238],
        glow: "rgba(255, 82, 98, 0.25)"
      },
      {
        name: "Noche Dorada",
        bg: "#050402",
        lily: [255, 206, 120],
        stamen: [255, 244, 188],
        rose: [246, 158, 98],
        leaf: [112, 152, 88],
        wrap: [196, 164, 124],
        ribbon: [255, 248, 230],
        jellyBlue: [120, 215, 255],
        jellyPink: [255, 130, 190],
        tentBlue: [150, 220, 255],
        tentPink: [255, 165, 210],
        dew: [255, 255, 246],
        glow: "rgba(255, 198, 94, 0.23)"
      }
    ];
    let themeIdx = 0;

    let W = 0, H = 0, cols = 0, rows = 0, cellW = 6, cellH = 8, isPortrait = false;
    let paused = false, holdTimer = null;
    let dragX = 0, manualYaw = 0, isDragging = false;
    let lastTime = performance.now();
    let elapsed = 0;

    const GOLDEN = Math.PI * (3 - Math.sqrt(5));
    const pts = [];

    // Solo medusas en el fondo (espaciadas y lejos del ramo)
    const JELLYFISH = [
      { xBase: -3.20, zBase: -4.2, yBase:  1.90, yAmp: 0.35, driftX: 0.28, phase: 0.5, scale: 2.35, pulseRate: 1.5, color: "blue" },
      { xBase:  3.10, zBase: -4.6, yBase:  1.35, yAmp: 0.32, driftX: 0.25, phase: 2.8, scale: 2.60, pulseRate: 1.4, color: "pink" },
      { xBase: -2.40, zBase: -5.4, yBase: -0.95, yAmp: 0.28, driftX: 0.22, phase: 4.3, scale: 1.95, pulseRate: 1.7, color: "pink" },
      { xBase:  2.25, zBase: -5.8, yBase: -0.60, yAmp: 0.30, driftX: 0.24, phase: 1.6, scale: 2.10, pulseRate: 1.6, color: "blue" }
    ];

    const norm3 = (x, y, z) => {
      const l = Math.hypot(x, y, z) || 1;
      return [x / l, y / l, z / l];
    };

    function addPt(x, y, z, mat, shade = 0.85, rim = 0, nx0 = null, ny0 = null, nz0 = null) {
      let nx = nx0, ny = ny0, nz = nz0;
      if (nx === null) [nx, ny, nz] = norm3(x, y - 0.35, z);
      pts.push({ x, y, z, nx, ny, nz, mat, shade, rim });
    }

    const hash2 = (a, b) => {
      const x = Math.sin(a * 127.1 + b * 311.7) * 43758.5453123;
      return x - Math.floor(x);
    };

    function buildBouquetWithDetailedPaper() {
      pts.length = 0;

      // 1) Papel decorativo de 3 capas con pliegues, grano, ribete doble y reflejos
      const paperLayers = [
        [0, 5, 0.20, 0.00, -2.36, 1.56],
        [1, 6, 0.75, 0.10, -2.42, 1.64],
        [2, 7, 0.45, 0.18, -2.48, 1.72]
      ];
      for (const [layer, corners, turn, gap, yBase, rMax] of paperLayers) {
        const layers = 44;
        const segs = 96;
        for (let i = 0; i < layers; i++) {
          const q = i / (layers - 1);
          const y = yBase + q * 3.05 - layer * 0.05;
          for (let j = 0; j < segs; j++) {
            const a = (j / segs) * Math.PI * 2;
            const wedge = Math.abs(((a / (Math.PI * 2) * corners + turn) % 1) * 2 - 1);
            const crease = Math.abs(Math.sin(a * corners * 2 + layer * 1.1));
            const fold = Math.sin(a * corners * 3 + 1.4 * layer) + 0.55 * Math.sin(a * corners * 5 + 2.0 + q * 3.2);
            const grain = (hash2(i * 1.7 + layer, j * 2.3) - 0.5) * 0.14;
            const diagSheen = Math.pow(Math.max(0, Math.sin((a * 2 + q * 6.5) + layer)), 8) * 0.35;
            const r = (0.18 + Math.pow(q, 0.82) * rMax + gap * q) * (1 + 0.05 * fold * q - 0.03 * (1 - crease) * q);

            const isDoubleTrim = (q > 0.91 && q < 0.935) || q > 0.968;
            const isCreaseLine = crease < 0.08 && q > 0.15;
            const [nx, ny, nz] = norm3(Math.cos(a) * 0.86, 0.44 + 0.15 * crease, Math.sin(a) * 0.86);

            addPt(
              r * Math.cos(a), y, r * Math.sin(a),
              "wrap",
              0.38 + 0.52 * q + 0.12 * fold + grain + diagSheen + (isDoubleTrim ? 0.42 : 0) - (isCreaseLine ? 0.22 : 0),
              isDoubleTrim ? 0.72 : (diagSheen > 0.15 ? 0.45 : 0.10 * wedge),
              nx, ny, nz
            );
          }
        }
      }

      // 2) Banda + moño doble + colas onduladas
      for (let j = 0; j < 96; j++) {
        const a = (j / 96) * Math.PI * 2;
        for (let h = -2; h <= 2; h++) {
          const r = 0.56 + 0.03 * Math.cos(a * 8);
          addPt(r * Math.cos(a), -1.56 + h * 0.045, r * Math.sin(a), "ribbon", 0.95, 0.25);
        }
      }
      for (const sign of [-1, 1]) {
        for (let k = 0; k < 80; k++) {
          const t = k / 79;
          const ang = t * Math.PI * 2;
          const lx = sign * (0.26 + 0.58 * Math.sin(ang));
          const ly = -1.52 + 0.32 * Math.sin(ang * 0.5) + 0.08 * Math.cos(t * 10);
          const lz = 0.58 + 0.16 * Math.sin(ang);
          addPt(lx, ly, lz, "ribbon", 0.84 + 0.28 * t, 0.35);
        }
        for (let k = 0; k < 48; k++) {
          const t = k / 47;
          addPt(sign * (0.14 + t * 0.48), -1.62 - t * 0.95, 0.64 + 0.09 * Math.sin(t * 7), "ribbon", 0.72 + 0.25 * t, 0.15);
        }
      }

      // 3) Hojas
      const leafAngles = 24;
      for (let l = 0; l < leafAngles; l++) {
        const baseA = (l / leafAngles) * Math.PI * 2 + 0.12;
        const tilt = 0.48 + (l % 3) * 0.16;
        for (let s = 0; s < 22; s++) {
          const u = s / 21;
          const width = Math.pow(Math.sin(u * Math.PI), 0.8) * 0.26;
          const len = 0.50 + u * 1.18;
          for (let v = -6; v <= 6; v++) {
            const lat = (v / 6) * width;
            const rib = Math.exp(-Math.pow(v / 1.4, 2));
            const x = Math.cos(baseA) * len - Math.sin(baseA) * lat;
            const z = Math.sin(baseA) * len + Math.cos(baseA) * lat;
            const y = -0.58 + Math.sin(tilt) * len * 0.76 - u * u * 0.24 + Math.abs(lat) * 0.2;
            addPt(x, y, z, "leaf", 0.42 + 0.52 * rib + 0.22 * u, rib > 0.75 ? 0.3 : 0);
          }
        }
      }

      // 4) Rosas en espiral de Fibonacci
      const roseSpots = [
        [0.0, 0.96, 0.0, 0.48],
        [0.92, 0.68, 0.44, 0.44],
        [-0.90, 0.66, 0.38, 0.42],
        [0.56, 0.60, -0.88, 0.43],
        [-0.68, 0.56, -0.80, 0.41],
        [0.08, 0.50, 1.00, 0.39],
        [-1.02, 0.46, -0.18, 0.38]
      ];
      for (const [rx, ry, rz, rad] of roseSpots) {
        const layers = 7;
        for (let layer = 0; layer < layers; layer++) {
          const q = (layer + 1) / layers;
          const count = 34 + layer * 14;
          for (let i = 0; i < count; i++) {
            const t = i / count;
            const spiral = GOLDEN * i + layer * 1.4;
            const r = rad * q * (0.72 + 0.28 * Math.sin(t * Math.PI * 5));
            const px = rx + Math.cos(spiral) * r;
            const pz = rz + Math.sin(spiral) * r;
            const py = ry + (1 - q) * 0.28 + 0.07 * Math.cos(t * Math.PI * 7);
            const isRim = i % 5 === 0 || layer === layers - 1;
            const [nx, ny, nz] = norm3(px - rx, 0.65, pz - rz);
            addPt(px, py, pz, "rose", 0.48 + 0.58 * q + (isRim ? 0.28 : 0), isRim ? 0.45 : 0, nx, ny, nz);
          }
        }
      }

      // 5) Lirios + estambres + rocío
      const lilyCenters = [
        [0.0, 1.38, 0.0, 0.0, 1.0, 0.0],
        [0.98, 0.96, 0.36, 0.62, 0.72, 0.25],
        [-0.96, 0.98, 0.40, -0.58, 0.74, 0.30],
        [0.34, 1.00, -0.98, 0.22, 0.75, -0.62],
        [-0.76, 0.92, -0.86, -0.45, 0.70, -0.55],
        [1.12, 0.66, -0.50, 0.74, 0.52, -0.35]
      ];
      for (const [lx, ly, lz, ax, ay, az] of lilyCenters) {
        const [nx, ny, nz] = norm3(ax, ay, az);
        for (let p = 0; p < 6; p++) {
          const baseA = (p * Math.PI * 2) / 6 + (ly > 1.25 ? 0.25 : 0);
          const steps = 22;
          for (let s = 0; s < steps; s++) {
            const u = s / (steps - 1);
            const width = Math.pow(Math.sin(u * Math.PI * 0.94), 0.85) * 0.25 * (p % 2 === 0 ? 1.18 : 0.88);
            const reach = 0.10 + u * 0.88;
            const curveY = Math.sin(u * Math.PI * 0.76) * 0.46 - u * u * 0.28;
            for (let v = -6; v <= 6; v++) {
              const lat = (v / 6) * width;
              const ruffle = 0.05 * Math.sin(u * 17 + Math.sign(v) * 1.2) * Math.pow(Math.abs(v) / 6, 2);
              const ang = baseA + lat * 0.72;
              const px = lx + Math.cos(ang) * reach + nx * 0.16 * u;
              const pz = lz + Math.sin(ang) * reach + nz * 0.16 * u;
              const py = ly + curveY + ny * 0.24 * u + ruffle;
              const edge = Math.abs(v) === 6 || s === steps - 1;
              const vein = Math.abs(v) <= 1;
              const isDew = !edge && ((p * 13 + s * 7 + v * 11 + 19) % 23 === 0);
              addPt(
                px, py, pz,
                isDew ? "dew" : "lily",
                0.52 + 0.52 * u + (vein ? 0.15 : 0) + (edge ? 0.32 : 0),
                edge ? 0.55 : (vein ? 0.15 : 0)
              );
            }
          }
        }
        for (let k = 0; k < 7; k++) {
          const isPistil = k === 6;
          const a = (k * Math.PI * 2) / 6 + 0.5;
          const spread = isPistil ? 0.12 : 0.44;
          const reach = isPistil ? 0.62 : 0.52;
          for (let t = 0; t < 10; t++) {
            const f = t / 9;
            const tip = t >= 8;
            addPt(
              lx + Math.cos(a) * f * spread,
              ly + 0.06 + f * reach - f * f * 0.14,
              lz + Math.sin(a) * f * spread,
              tip ? "dew" : "stamen",
              1.15,
              tip ? 0.7 : 0.3
            );
          }
        }
      }
    }

    function resize() {
      const dpr = Math.min(window.devicePixelRatio || 1, 2);
      W = window.innerWidth;
      H = window.innerHeight;
      isPortrait = H > W;
      canvas.width = W * dpr;
      canvas.height = H * dpr;
      ctx.setTransform(dpr, 0, 0, dpr, 0, 0);

      cellW = W < 480 ? 5 : 6;
      cellH = W < 480 ? 7 : 8;
      cols = Math.ceil(W / cellW);
      rows = Math.ceil(H / cellH);
      ctx.font = `bold ${cellH}px ui-monospace, Menlo, Consolas, monospace`;
      ctx.textBaseline = "top";
    }

    window.addEventListener("resize", resize);
    canvas.addEventListener("pointerdown", (e) => {
      if (!giftOpened) return;
      isDragging = true;
      dragX = e.clientX;
      holdTimer = setTimeout(() => { paused = !paused; holdTimer = null; }, 480);
    });
    window.addEventListener("pointermove", (e) => {
      if (!isDragging || !giftOpened) return;
      const dx = e.clientX - dragX;
      dragX = e.clientX;
      if (Math.abs(dx) > 2 && holdTimer) { clearTimeout(holdTimer); holdTimer = null; }
      manualYaw += dx * 0.012;
    });
    window.addEventListener("pointerup", () => {
      if (!giftOpened) return;
      isDragging = false;
      if (holdTimer) {
        clearTimeout(holdTimer);
        themeIdx = (themeIdx + 1) % THEMES.length;
      }
    });

    buildBouquetWithDetailedPaper();
    resize();

    function project(x, y, z, yaw, tilt, bloom) {
      const scale = 0.85 + 0.15 * bloom;
      x *= scale; y *= scale; z *= scale;
      const cy = Math.cos(yaw), sy = Math.sin(yaw);
      const rx = x * cy + z * sy;
      const rz = -x * sy + z * cy;
      const ct = Math.cos(tilt), st = Math.sin(tilt);
      const ry = y * ct - rz * st;
      const fz = y * st + rz * ct;
      const zCam = (isPortrait ? 6.0 : 5.4) - fz;
      const fov = Math.min(W, H) * (isPortrait ? 1.08 : 0.98);
      const k = fov / Math.max(1.2, zCam);
      // Baja ligeramente el centro del ramo para dejar espacio libre arriba a las cartas
      return [W * 0.5 + rx * k, H * 0.57 - ry * k, zCam];
    }

    function render(now) {
      const dt = Math.min(0.05, (now - lastTime) / 1000);
      lastTime = now;

      if (giftOpened && !paused) elapsed += dt;

      const theme = THEMES[themeIdx];
      ctx.fillStyle = theme.bg;
      ctx.fillRect(0, 0, W, H);

      if (!giftOpened) {
        requestAnimationFrame(render);
        return;
      }

      const grad = ctx.createRadialGradient(W * 0.5, H * 0.52, 20, W * 0.5, H * 0.52, Math.max(W, H) * 0.62);
      grad.addColorStop(0, theme.glow);
      grad.addColorStop(1, "rgba(0,0,0,0)");
      ctx.fillStyle = grad;
      ctx.fillRect(0, 0, W, H);

      const intro = Math.min(1, elapsed / 3.2);
      const bloom = Math.min(1, Math.max(0, (elapsed - 0.5) / 2.4)) * (1 + 0.04 * Math.sin(elapsed * 2));
      const yaw = elapsed * 0.50 + 0.45 + manualYaw;
      const tilt = 0.40;

      const total = cols * rows;
      const zBuf = new Float32Array(total).fill(1e9);
      const cellMat = new Array(total).fill(null);
      const cellLight = new Float32Array(total);
      const cellRim = new Float32Array(total);

      const lx = -0.55, ly = 0.72, lz = 0.42;

      for (let i = 0; i < pts.length; i++) {
        const p = pts[i];
        const scatter = (1 - intro) * (1.75 + (i % 11) * 0.12);
        const px = p.x + Math.cos(i * 1.7 + elapsed) * scatter;
        const py = p.y + Math.sin(i * 2.3 + elapsed) * scatter;
        const pz = p.z + Math.sin(i * 1.1) * scatter;

        const [sx, sy, depth] = project(px, py, pz, yaw, tilt, bloom);
        const c = Math.floor(sx / cellW);
        const r = Math.floor(sy / cellH);
        if (c < 0 || c >= cols || r < 0 || r >= rows) continue;
        const idx = r * cols + c;
        if (depth < zBuf[idx]) {
          zBuf[idx] = depth;
          cellMat[idx] = p.mat;
          const ndl = Math.max(0.24, p.nx * lx + p.ny * ly + p.nz * lz);
          cellLight[idx] = Math.min(1.4, (0.44 + 0.78 * ndl) * p.shade * (0.35 + 0.65 * intro));
          cellRim[idx] = p.rim;
        }
      }

      // Medusas azules y rosas solo en el fondo
      const depthFade = 0.46;
      for (const jf of JELLYFISH) {
        const pulse = Math.sin(elapsed * jf.pulseRate + jf.phase);
        const jx = jf.xBase + Math.sin(elapsed * 0.30 + jf.phase) * jf.driftX;
        const jy = jf.yBase + Math.sin(elapsed * 0.38 + jf.phase) * jf.yAmp + pulse * 0.10;
        const jz = jf.zBase;

        const bellMat = jf.color === "blue" ? "jellyBlue" : "jellyPink";
        const tentMat = jf.color === "blue" ? "tentBlue" : "tentPink";

        const rings = 11;
        const segs = 28;
        for (let i = 0; i <= rings; i++) {
          const v = i / rings;
          const phi = v * Math.PI * 0.54;
          const breathe = 1 + pulse * 0.16 * v;
          const rRing = Math.sin(phi) * 0.24 * jf.scale * breathe;
          const yOff = Math.cos(phi) * 0.18 * jf.scale * (1 - pulse * 0.10);

          for (let j = 0; j < segs; j++) {
            const theta = (j / segs) * Math.PI * 2;
            const scallop = v > 0.85 ? Math.sin(theta * 6) * 0.025 * jf.scale : 0;
            const wx = jx + Math.cos(theta) * rRing;
            const wy = jy + yOff + scallop;
            const wz = jz + Math.sin(theta) * rRing;
            const [sx, sy, depth] = project(wx, wy, wz, 0, 0.24, 1);
            const c = Math.floor(sx / cellW), r = Math.floor(sy / cellH);
            if (c >= 0 && c < cols && r >= 0 && r < rows) {
              const idx = r * cols + c;
              if (depth < zBuf[idx]) {
                zBuf[idx] = depth;
                cellMat[idx] = bellMat;
                const isRim = v > 0.84;
                cellLight[idx] = (isRim ? 1.25 : (0.72 + 0.30 * (1 - v))) * depthFade;
                cellRim[idx] = (isRim ? 0.72 : 0.22) * depthFade;
              }
            }
          }
        }

        const tentCount = 9;
        for (let t = 0; t < tentCount; t++) {
          const baseA = (t / tentCount) * Math.PI * 2 + jf.phase;
          const tRad = 0.13 * jf.scale * (1 + pulse * 0.12);
          const len = (t % 2 === 0 ? 0.62 : 0.46) * jf.scale;
          const steps = 22;
          for (let s = 0; s < steps; s++) {
            const u = s / (steps - 1);
            const wave = Math.sin(u * 5.2 - elapsed * 2.2 + t * 1.1 + jf.phase) * 0.09 * u * jf.scale;
            const wx = jx + Math.cos(baseA) * tRad + wave;
            const wy = jy - u * len;
            const wz = jz + Math.sin(baseA) * tRad + Math.cos(u * 4.5 - elapsed * 1.9 + t) * 0.06 * u * jf.scale;
            const [sx, sy, depth] = project(wx, wy, wz, 0, 0.24, 1);
            const c = Math.floor(sx / cellW), r = Math.floor(sy / cellH);
            if (c >= 0 && c < cols && r >= 0 && r < rows) {
              const idx = r * cols + c;
              if (depth < zBuf[idx]) {
                zBuf[idx] = depth;
                cellMat[idx] = tentMat;
                cellLight[idx] = (1.05 - u * 0.45) * depthFade;
                cellRim[idx] = (u > 0.78 ? 0.55 : 0.18) * depthFade;
              }
            }
          }
        }
      }

      const ambientPhrases = ["Te Amo", "Me gustas", "Te quiero mucho", "Dayana"];
      let letters = 0;

      for (let r = 0; r < rows; r++) {
        for (let c = 0; c < cols; c++) {
          const idx = r * cols + c;
          const mat = cellMat[idx];
          if (!mat) {
            if ((r * 19 + c * 11) % 67 === 0) {
              const phrase = ambientPhrases[(r + c) % ambientPhrases.length];
              const ch = phrase[(c + r) % phrase.length];
              ctx.fillStyle = "rgba(255, 198, 224, 0.14)";
              ctx.fillText(ch, c * cellW, r * cellH);
            }
            continue;
          }
          letters++;
          const light = cellLight[idx];
          const rim = cellRim[idx];
          const group = TOKENS[mat];
          const token = rim > 0.42 ? group[2] : (light > 0.94 ? group[2] : light > 0.62 ? group[1] : group[0]);
          const ch = token[(c + r * 5) % token.length];

          const base = theme[mat] || theme.lily;
          const factor = 0.44 + 0.72 * light;
          const R = Math.min(255, Math.round(base[0] * factor + rim * 62));
          const G = Math.min(255, Math.round(base[1] * factor + rim * 50));
          const B = Math.min(255, Math.round(base[2] * factor + rim * 62));

          ctx.fillStyle = `rgb(${R},${G},${B})`;
          ctx.fillText(ch, c * cellW, r * cellH);
        }
      }

      if (Math.floor(now / 120) % 2 === 0) {
        const deg = ((yaw * 180 / Math.PI) % 360 + 360) % 360;
        statsEl.textContent = `rot ${deg.toFixed(2).padStart(6, "0")}°   bloom ${Math.round(bloom * 100)}%   ${theme.name}   letras ${letters}`;
      }

      requestAnimationFrame(render);
    }

    requestAnimationFrame(render);
  </script>
</body>
</html>
