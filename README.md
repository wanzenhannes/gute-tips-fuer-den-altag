<!DOCTYPE html>
<html lang="de">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Goodboy, LG H. VonWanze</title>
  <!-- Tailwind CSS für modernes, responsives Layout -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Elegante Schriftart "Inter" & "Playfair Display" -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600&family=Playfair+Display:ital,wght@0,600;1,500&display=swap" rel="stylesheet" />

  <style>
    /* Grundlegendes Styling & animierter dunkler Hintergrund */
    body {
      font-family: 'Inter', sans-serif;
      margin: 0;
      overflow: hidden;
      background: linear-gradient(-45deg, #07070c, #111326, #1a102b, #090c14);
      background-size: 400% 400%;
      animation: gradientShift 16s ease infinite;
      color: #f8fafc;
    }

    @keyframes gradientShift {
      0% { background-position: 0% 50%; }
      50% { background-position: 100% 50%; }
      100% { background-position: 0% 50%; }
    }

    /* Canvas für Partikel & Glitzer/Konfetti */
    #fx-canvas {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      pointer-events: none;
      z-index: 1;
    }

    /* Haupt-Text-Stil mit Glow */
    .hero-title {
      font-family: 'Playfair Display', serif;
      letter-spacing: 0.02em;
      text-shadow: 0 0 24px rgba(167, 139, 250, 0.45), 0 0 60px rgba(99, 102, 241, 0.25);
    }

    /* Sanftes Schweben nach dem Erscheinen */
    .float-active {
      animation: gentleFloat 5s ease-in-out infinite;
    }

    @keyframes gentleFloat {
      0%, 100% { transform: translateY(0px); }
      50% { transform: translateY(-10px); }
    }

    /* Einzelne Buchstaben-Animation */
    .char {
      display: inline-block;
      opacity: 0;
      transform: translateY(24px) scale(0.85);
      filter: blur(8px);
      transition: opacity 0.65s cubic-bezier(0.22, 1, 0.36, 1),
                  transform 0.65s cubic-bezier(0.22, 1, 0.36, 1),
                  filter 0.65s cubic-bezier(0.22, 1, 0.36, 1);
      background: linear-gradient(135deg, #ffffff 0%, #e0e7ff 45%, #c4b5fd 80%, #fde68a 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      background-clip: text;
    }

    .char.visible {
      opacity: 1;
      transform: translateY(0) scale(1);
      filter: blur(0px);
    }

    /* Unterzeile Einblenden */
    .subtitle {
      opacity: 0;
      transform: translateY(14px);
      transition: opacity 0.9s ease, transform 0.9s ease;
    }

    .subtitle.visible {
      opacity: 1;
      transform: translateY(0);
    }

    /* Dezenter Lichtkegel im Hintergrund */
    .ambient-glow {
      position: fixed;
      width: 55vw;
      height: 55vw;
      max-width: 650px;
      max-height: 650px;
      border-radius: 9999px;
      background: radial-gradient(circle, rgba(139, 92, 246, 0.18) 0%, rgba(59, 130, 246, 0.08) 45%, transparent 70%);
      filter: blur(40px);
      pointer-events: none;
      z-index: 0;
      animation: pulseGlow 8s ease-in-out infinite alternate;
    }

    @keyframes pulseGlow {
      0% { transform: scale(0.95); opacity: 0.7; }
      100% { transform: scale(1.12); opacity: 1; }
    }
  </style>
</head>
<body class="min-h-screen w-full flex flex-col items-center justify-center relative select-none px-4 sm:px-6">

  <!-- Dezenter Hintergrund-Lichtkegel -->
  <div class="ambient-glow"></div>

  <!-- Canvas für schwebende Funken & Glitzer/Konfetti -->
  <canvas id="fx-canvas"></canvas>

  <!-- Zentrierter Hauptbereich -->
  <main class="relative z-10 w-full max-w-4xl flex flex-col items-center justify-center text-center">
    <div id="text-wrapper" class="py-6 sm:py-8">
      <!-- Hauptüberschrift (wird per JS in animierte Buchstaben zerlegt) -->
      <h1 id="animated-main"
          class="hero-title text-4xl sm:text-6xl md:text-7xl lg:text-8xl font-semibold leading-tight tracking-tight"
          aria-label="Goodboy, LG H. VonWanze">
      </h1>

      <!-- Dezente dekorative Linie -->
      <div id="divider"
           class="mx-auto mt-6 sm:mt-8 h-px w-0 bg-gradient-to-r from-transparent via-violet-300/70 to-transparent transition-all duration-1000 ease-out">
      </div>

      <!-- Elegante Unterzeile -->
      <p id="animated-sub"
         class="subtitle mt-5 sm:mt-6 text-lg sm:text-2xl md:text-3xl font-light tracking-widest text-indigo-100/90 uppercase">
        LG H. VonWanze
      </p>
    </div>
  </main>

  <script>
    // =========================================================================
    // 1. Canvas Setup & Partikel-/Glitzer-System
    // =========================================================================
    const canvas = document.getElementById('fx-canvas');
    const ctx = canvas.getContext('2d');

    let width = 0;
    let height = 0;
    let ambientParticles = [];
    let burstParticles = [];

    // Canvas-Größe an den Viewport anpassen
    function resizeCanvas() {
      const dpr = Math.min(window.devicePixelRatio || 1, 2);
      width = window.innerWidth;
      height = window.innerHeight;
      canvas.width = width * dpr;
      canvas.height = height * dpr;
      ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
      initAmbientParticles();
    }

    // Sanft schwebende Hintergrund-Funken erstellen
    function initAmbientParticles() {
      const count = Math.min(Math.floor((width * height) / 14000), 85);
      ambientParticles = [];
      for (let i = 0; i < count; i++) {
        ambientParticles.push({
          x: Math.random() * width,
          y: Math.random() * height,
          r: Math.random() * 1.8 + 0.5,
          vx: (Math.random() - 0.5) * 0.25,
          vy: -Math.random() * 0.35 - 0.08,
          alpha: Math.random() * 0.55 + 0.15,
          twinkleSpeed: Math.random() * 0.02 + 0.008,
          phase: Math.random() * Math.PI * 2,
          color: Math.random() > 0.35 ? '196, 181, 253' : '253, 230, 138'
        });
      }
    }

    // Dezentes Glitzer- & Konfetti-Feuerwerk auslösen
    function triggerSparkleBurst(originX = width / 2, originY = height / 2 - 20, count = 65) {
      const palette = [
        '#fde68a', // Gold
        '#c4b5fd', // Lavendel
        '#a5b4fc', // Indigo
        '#f5d0fe', // Rosé-Glanz
        '#ffffff'  // Weiß
      ];

      for (let i = 0; i < count; i++) {
        const angle = Math.random() * Math.PI * 2;
        const speed = Math.random() * 5.5 + 1.8;
        const isRibbon = Math.random() > 0.55;

        burstParticles.push({
          x: originX + (Math.random() - 0.5) * 80,
          y: originY + (Math.random() - 0.5) * 30,
          vx: Math.cos(angle) * speed,
          vy: Math.sin(angle) * speed - 1.8,
          gravity: isRibbon ? 0.07 : 0.045,
          drag: 0.975,
          size: isRibbon ? Math.random() * 6 + 4 : Math.random() * 3 + 1.5,
          rotation: Math.random() * Math.PI * 2,
          rotationSpeed: (Math.random() - 0.5) * 0.2,
          color: palette[Math.floor(Math.random() * palette.length)],
          alpha: 1,
          decay: Math.random() * 0.012 + 0.008,
          isRibbon
        });
      }
    }

    // Animationsschleife für Hintergrund- & Glitzer-Partikel
    function renderCanvas() {
      ctx.clearRect(0, 0, width, height);

      // Hintergrund-Funken zeichnen
      for (let i = 0; i < ambientParticles.length; i++) {
        const p = ambientParticles[i];
        p.x += p.vx;
        p.y += p.vy;
        p.phase += p.twinkleSpeed;

        // Sanftes Wrap-Around an den Rändern
        if (p.y < -10) {
          p.y = height + 10;
          p.x = Math.random() * width;
        }
        if (p.x < -10) p.x = width + 10;
        if (p.x > width + 10) p.x = -10;

        const currentAlpha = p.alpha * (0.65 + 0.35 * Math.sin(p.phase));
        ctx.beginPath();
        ctx.arc(p.x, p.y, p.r, 0, Math.PI * 2);
        ctx.fillStyle = `rgba(${p.color}, ${currentAlpha.toFixed(3)})`;
        ctx.fill();
      }

      // Glitzer- & Konfetti-Partikel zeichnen
      for (let i = burstParticles.length - 1; i >= 0; i--) {
        const b = burstParticles[i];
        b.vx *= b.drag;
        b.vy *= b.drag;
        b.vy += b.gravity;
        b.x += b.vx;
        b.y += b.vy;
        b.rotation += b.rotationSpeed;
        b.alpha -= b.decay;

        if (b.alpha <= 0) {
          burstParticles.splice(i, 1);
          continue;
        }

        ctx.save();
        ctx.translate(b.x, b.y);
        ctx.rotate(b.rotation);
        ctx.globalAlpha = Math.max(0, b.alpha);
        ctx.fillStyle = b.color;

        if (b.isRibbon) {
          // Kleines Konfetti-Plättchen
          ctx.fillRect(-b.size / 2, -b.size / 4, b.size, b.size / 2.2);
        } else {
          // Glitzer-Stern / Funke
          ctx.beginPath();
          ctx.arc(0, 0, b.size / 1.8, 0, Math.PI * 2);
          ctx.fill();
        }
        ctx.restore();
      }

      requestAnimationFrame(renderCanvas);
    }

    // =========================================================================
    // 2. Text-Animation („Goodboy,“ + „LG H. VonWanze“)
    // =========================================================================
    const mainTextEl = document.getElementById('animated-main');
    const subTextEl = document.getElementById('animated-sub');
    const dividerEl = document.getElementById('divider');
    const wrapperEl = document.getElementById('text-wrapper');

    const MAIN_TEXT = 'Goodboy,';
    let animationTimers = [];

    function clearTimers() {
      animationTimers.forEach(id => clearTimeout(id));
      animationTimers = [];
    }

    function playTextAnimation() {
      clearTimers();
      burstParticles = [];

      // Zustände zurücksetzen
      wrapperEl.classList.remove('float-active');
      subTextEl.classList.remove('visible');
      dividerEl.style.width = '0px';
      mainTextEl.innerHTML = '';

      // Buchstaben einzeln erstellen
      const chars = Array.from(MAIN_TEXT).map(ch => {
        const span = document.createElement('span');
        span.textContent = ch === ' ' ? '\u00A0' : ch;
        span.className = 'char';
        mainTextEl.appendChild(span);
        return span;
      });

      // Kurze Verzögerung für sauberen Browser-Reflow
      const startTimer = setTimeout(() => {
        chars.forEach((span, index) => {
          const t = setTimeout(() => {
            span.classList.add('visible');
          }, index * 105);
          animationTimers.push(t);
        });

        const totalCharTime = chars.length * 105;

        // Linie ausfahren
        const lineTimer = setTimeout(() => {
          dividerEl.style.width = 'min(260px, 60vw)';
        }, totalCharTime + 120);
        animationTimers.push(lineTimer);

        // Unterzeile („LG H. VonWanze“) einblenden + Glitzer auslösen
        const subTimer = setTimeout(() => {
          subTextEl.classList.add('visible');
          triggerSparkleBurst(width / 2, height / 2 - 20, 75);
        }, totalCharTime + 320);
        animationTimers.push(subTimer);

        // Zweiter dezenter Glitzer-Impuls & Schweben starten
        const floatTimer = setTimeout(() => {
          wrapperEl.classList.add('float-active');
          triggerSparkleBurst(width / 2, height / 2 - 30, 35);
        }, totalCharTime + 850);
        animationTimers.push(floatTimer);
      }, 60);

      animationTimers.push(startTimer);
    }

    // Resize-Handling
    window.addEventListener('resize', resizeCanvas);

    // Start beim Laden der Seite
    window.addEventListener('load', () => {
      resizeCanvas();
      renderCanvas();
      playTextAnimation();
    });
  </script>
</body>
</html>
