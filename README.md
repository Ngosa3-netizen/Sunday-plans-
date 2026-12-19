<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Date With Martha 💕 | For Ahmed Humeida</title>

  <!-- Load Tailwind CSS for responsive layout & utility styling -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Load playful & romantic Google Fonts -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link
    href="https://fonts.googleapis.com/css2?family=Fredoka:wght@400;500;600;700&family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap"
    rel="stylesheet"
  />

  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            display: ['"Fredoka"', 'cursive', 'sans-serif'],
            sans: ['"Plus Jakarta Sans"', 'sans-serif'],
          },
          colors: {
            blush: {
              50: '#fff5f8',
              100: '#ffe8f0',
              200: '#ffd1e2',
              300: '#ffaac9',
              400: '#ff74a6',
              500: '#f73d82',
              600: '#e41d66',
            },
          },
        },
      },
    };
  </script>

  <style>
    /* Custom ambient background & floating animations */
    body {
      font-family: 'Plus Jakarta Sans', sans-serif;
      background: linear-gradient(155deg, #fff0f6 0%, #ffe3ef 48%, #ffd6e8 100%);
      min-height: 100vh;
      overflow-x: hidden;
    }

    h1, h2, h3, .font-display {
      font-family: 'Fredoka', cursive, sans-serif;
    }

    @keyframes floatSlow {
      0%, 100% {
        transform: translateY(0px) rotate(0deg);
      }
      50% {
        transform: translateY(-10px) rotate(3deg);
      }
    }

    @keyframes floatHeart {
      0% {
        transform: translateY(100vh) scale(0.7) rotate(0deg);
        opacity: 0;
      }
      15% {
        opacity: 0.55;
      }
      85% {
        opacity: 0.45;
      }
      100% {
        transform: translateY(-12vh) scale(1.15) rotate(24deg);
        opacity: 0;
      }
    }

    @keyframes pulseGlow {
      0%, 100% {
        box-shadow: 0 10px 28px -6px rgba(247, 61, 130, 0.35);
      }
      50% {
        box-shadow: 0 14px 36px -4px rgba(247, 61, 130, 0.55);
      }
    }

    @keyframes stepReveal {
      from {
        opacity: 0;
        transform: translateY(14px) scale(0.99);
      }
      to {
        opacity: 1;
        transform: translateY(0) scale(1);
      }
    }

    .animate-float-slow {
      animation: floatSlow 4.5s ease-in-out infinite;
    }

    .animate-pulse-glow {
      animation: pulseGlow 2.4s ease-in-out infinite;
    }

    .step-enter {
      animation: stepReveal 0.38s cubic-bezier(0.22, 1, 0.36, 1) forwards;
    }

    .floating-heart {
      position: fixed;
      bottom: -40px;
      pointer-events: none;
      z-index: 0;
      animation: floatHeart linear infinite;
    }

    .glass-card {
      background: rgba(255, 255, 255, 0.86);
      backdrop-filter: blur(14px);
      -webkit-backdrop-filter: blur(14px);
      border: 2px solid rgba(255, 170, 201, 0.55);
    }

    .photo-polaroid {
      background: #ffffff;
      padding: 10px 10px 22px 10px;
      border-radius: 22px;
      box-shadow: 0 14px 30px -10px rgba(228, 29, 102, 0.18), 0 0 0 2px rgba(255, 194, 217, 0.65);
    }
  </style>
</head>
<body class="text-rose-950 antialiased selection:bg-pink-300 selection:text-rose-950">

  <!-- Ambient floating hearts layer -->
  <div id="ambient-hearts" aria-hidden="true"></div>

  <!-- Main responsive wrapper -->
  <div class="relative z-10 max-w-4xl mx-auto px-4 sm:px-6 py-6 sm:py-10 min-h-screen flex flex-col justify-between">

    <!-- Top Brand Header & Step Progress Indicator -->
    <header class="mb-6">
      <div class="flex flex-wrap items-center justify-between gap-3 mb-4">
        <button
          type="button"
          onclick="goToStep(0)"
          class="inline-flex items-center gap-2 bg-white/80 hover:bg-white text-rose-600 font-semibold px-4 py-2 rounded-full border border-pink-200 shadow-sm transition cursor-pointer text-sm sm:text-base"
        >
          <span>💖</span>
          <span class="font-display tracking-wide">Martha × Ahmed</span>
        </button>

        <div class="inline-flex items-center gap-2 bg-white/80 px-3.5 py-1.5 rounded-full border border-pink-200 text-xs sm:text-sm font-semibold text-rose-600 shadow-sm">
          <span>Step</span>
          <span id="step-counter-text">1 of 7</span>
        </div>
      </div>

      <!-- Interactive Step Dots / Bar -->
      <div class="glass-card rounded-3xl p-3 sm:p-4 shadow-sm">
        <div class="flex items-center justify-between gap-1.5 sm:gap-2" id="step-progress-bar">
          <!-- Populated dynamically via JS for smooth accessibility & click navigation -->
        </div>
        <div class="mt-2.5 flex items-center justify-between text-xs sm:text-sm text-rose-500 font-medium px-1">
          <span id="step-label-text">Cheeky Welcome</span>
          <span id="step-percent-text">14% ready</span>
        </div>
      </div>
    </header>

    <!-- Main Interactive Stage -->
    <main id="app-stage" class="flex-1 flex flex-col justify-center">
      <!-- Dynamic step content renders here -->
    </main>

    <!-- Bottom Navigation Controls (Back / Next) -->
    <footer class="mt-7 pt-2">
      <div class="glass-card rounded-3xl p-3.5 sm:p-4 flex items-center justify-between gap-3 shadow-md">
        <button
          id="btn-back"
          type="button"
          onclick="prevStep()"
          class="inline-flex items-center justify-center gap-2 px-4 sm:px-6 py-3 rounded-2xl font-display font-semibold text-rose-700 bg-pink-100 hover:bg-pink-200 disabled:opacity-40 disabled:pointer-events-none transition cursor-pointer text-sm sm:text-base"
        >
          <span>←</span>
          <span>Back</span>
        </button>

        <div id="selection-pill-summary" class="hidden md:flex items-center gap-2 text-xs sm:text-sm font-semibold text-rose-600 bg-pink-50 px-4 py-2 rounded-full border border-pink-200">
          <!-- Live mini recap pill -->
        </div>

        <button
          id="btn-next"
          type="button"
          onclick="nextStep()"
          class="inline-flex items-center justify-center gap-2 px-5 sm:px-7 py-3 rounded-2xl font-display font-semibold text-white bg-gradient-to-r from-pink-500 via-rose-500 to-pink-600 hover:from-pink-600 hover:to-rose-600 shadow-md hover:shadow-lg transition cursor-pointer text-sm sm:text-base"
        >
          <span id="btn-next-label">Next Stop</span>
          <span>→</span>
        </button>
      </div>
    </footer>

  </div>

  <!-- Toast / Message Box (replaces alert()) -->
  <div
    id="toast-banner"
    role="status"
    aria-live="polite"
    class="fixed bottom-24 left-1/2 -translate-x-1/2 z-50 pointer-events-none opacity-0 translate-y-3 transition-all duration-300 max-w-md w-[90%]"
  >
    <div class="bg-rose-900/95 text-pink-50 px-5 py-3.5 rounded-2xl shadow-xl border border-pink-300/40 text-center text-sm font-medium flex items-center justify-center gap-2">
      <span id="toast-icon">💌</span>
      <span id="toast-message">Cheeky note!</span>
    </div>
  </div>

  <script>
    // =========================================================================
    // 1. APPLICATION STATE & CONFIGURATION
    // =========================================================================
    const STEPS = [
      { id: 0, title: 'Welcome', short: 'Welcome' },
      { id: 1, title: 'Pick a Date', short: 'Date' },
      { id: 2, title: 'Pick a Time', short: 'Time' },
      { id: 3, title: 'Pick an Activity', short: 'Activity' },
      { id: 4, title: 'Cable Car', short: 'Cable Car' },
      { id: 5, title: 'Enjoying the View', short: 'The View' },
      { id: 6, title: 'Summary & Prize', short: 'Summary' },
    ];

    const state = {
      currentStep: 0,
      dateConfirmed: true, // Only one option: Sunday the 20th
      selectedTime: '5:00 PM', // 4:30 PM, 5:00 PM, or 6:00 PM
      selectedActivity: 'Go Karting', // 'Go Karting' or 'Bowling'
      cheekyModeCounter: 0,
      bookingConfirmed: false,
    };

    const TIME_SLOTS = [
      {
        label: '4:30 PM',
        vibe: 'Earlier start',
        note: 'Plenty of daylight to get things rolling.',
        badge: '4:30 Slot',
      },
      {
        label: '5:00 PM',
        vibe: 'Middle ground',
        note: 'Solid timing for games and a ride.',
        badge: '5:00 Slot',
      },
      {
        label: '6:00 PM',
        vibe: 'Evening lights',
        note: 'Cooler air and evening views.',
        badge: '6:00 Slot',
      },
    ];

    const ACTIVITIES = [
      {
        id: 'Go Karting',
        name: 'Go Karting',
        tagline: 'Sharp turns, speed, and full bragging rights',
        note: 'Keep up on the corners.',
        perks: ['Fast laps', 'Track rivalry', 'Winner picks prize'],
      },
      {
        id: 'Bowling',
        name: 'Bowling',
        tagline: 'Lanes, pins, and zero excuses',
        note: 'Aim for the middle pins.',
        perks: ['Lane action', 'Strike talk', 'Winner picks prize'],
      },
    ];

    // =========================================================================
    // 2. CUSTOM ILLUSTRATED SVG SCENES (Offline-safe, vibrant & charming)
    // =========================================================================
    function svgHeroIllustration() {
      return `
        <svg viewBox="0 0 360 230" class="w-full h-48 sm:h-56 rounded-2xl bg-gradient-to-br from-pink-100 via-rose-50 to-pink-200" role="img" aria-label="Playful pink illustration with sunglasses, stars, and hearts">
          <!-- Soft sky clouds -->
          <ellipse cx="75" cy="52" rx="34" ry="15" fill="#ffffff" opacity="0.85"/>
          <ellipse cx="285" cy="46" rx="38" ry="16" fill="#ffffff" opacity="0.85"/>
          <!-- Sparkles -->
          <path d="M52 102 L56 112 L66 116 L56 120 L52 130 L48 120 L38 116 L48 112 Z" fill="#f73d82"/>
          <path d="M312 96 L315 104 L323 107 L315 110 L312 118 L309 110 L301 107 L309 104 Z" fill="#ff74a6"/>
          <!-- Central badge -->
          <circle cx="180" cy="116" r="68" fill="#ffe0ec" stroke="#ff8cb8" stroke-width="3"/>
          <path d="M180 156 C180 156 132 126 132 95 C132 79 145 68 160 68 C170 68 177 73 180 80 C183 73 190 68 200 68 C215 68 228 79 228 95 C228 126 180 156 180 156 Z" fill="#f73d82"/>
          <!-- Cool sunglasses inside badge -->
          <rect x="147" y="92" width="28" height="16" rx="5" fill="#4a0e2e"/>
          <rect x="185" y="92" width="28" height="16" rx="5" fill="#4a0e2e"/>
          <line x1="175" y1="98" x2="185" y2="98" stroke="#4a0e2e" stroke-width="3"/>
          <path d="M168 118 Q180 126 192 118" stroke="#fff5f8" stroke-width="3.5" stroke-linecap="round" fill="none"/>
          <!-- Side emojis -->
          <text x="86" y="172" font-size="22">😎</text>
          <text x="256" y="172" font-size="22">✨</text>
          <!-- Banner at bottom -->
          <rect x="92" y="184" width="176" height="28" rx="14" fill="#ffffff" stroke="#ff9ec2" stroke-width="2"/>
          <text x="180" y="203" text-anchor="middle" font-family="Fredoka, sans-serif" font-size="13" font-weight="600" fill="#be185d">PLANNER BY MARTHA</text>
        </svg>
      `;
    }

    function svgCalendarIllustration() {
      return `
        <svg viewBox="0 0 360 200" class="w-full h-44 sm:h-52 rounded-2xl bg-gradient-to-br from-rose-100 via-pink-50 to-fuchsia-100" role="img" aria-label="Illustrated pink calendar highlighting Sunday the 20th">
          <!-- Calendar card -->
          <rect x="105" y="24" width="150" height="152" rx="20" fill="#ffffff" stroke="#ff74a6" stroke-width="3"/>
          <!-- Top pink header -->
          <path d="M105 44 Q105 24 125 24 L235 24 Q255 24 255 44 L255 62 L105 62 Z" fill="#f73d82"/>
          <!-- Binding rings -->
          <rect x="135" y="14" width="10" height="22" rx="5" fill="#9d174d"/>
          <rect x="215" y="14" width="10" height="22" rx="5" fill="#9d174d"/>
          <text x="180" y="48" text-anchor="middle" font-family="Fredoka, sans-serif" font-size="14" font-weight="600" fill="#ffffff">SUNDAY</text>
          <!-- Big 20 -->
          <text x="180" y="118" text-anchor="middle" font-family="Fredoka, sans-serif" font-size="54" font-weight="700" fill="#e41d66">20</text>
          <!-- Label -->
          <text x="180" y="148" text-anchor="middle" font-family="Plus Jakarta Sans, sans-serif" font-size="11" font-weight="700" fill="#db2777">ONLY OPTION</text>
          <!-- Decorative stars -->
          <circle cx="62" cy="85" r="14" fill="#ffaac9" opacity="0.7"/>
          <circle cx="298" cy="115" r="16" fill="#ff8cb8" opacity="0.65"/>
        </svg>
      `;
    }

    function svgClockIllustration() {
      return `
        <svg viewBox="0 0 360 190" class="w-full h-44 sm:h-48 rounded-2xl bg-gradient-to-br from-pink-100 via-rose-50 to-pink-200" role="img" aria-label="Pink clock illustration for choosing date time">
          <!-- Soft backdrop -->
          <circle cx="180" cy="95" r="68" fill="#ffffff" stroke="#ff74a6" stroke-width="3.5"/>
          <circle cx="180" cy="95" r="56" fill="#fff0f6"/>
          <!-- Clock ticks -->
          <circle cx="180" cy="46" r="3.5" fill="#f73d82"/>
          <circle cx="229" cy="95" r="3.5" fill="#f73d82"/>
          <circle cx="180" cy="144" r="3.5" fill="#f73d82"/>
          <circle cx="131" cy="95" r="3.5" fill="#f73d82"/>
          <!-- Hands -->
          <line x1="180" y1="95" x2="180" y2="62" stroke="#be185d" stroke-width="4.5" stroke-linecap="round"/>
          <line x1="180" y1="95" x2="208" y2="108" stroke="#f73d82" stroke-width="4.5" stroke-linecap="round"/>
          <circle cx="180" cy="95" r="6.5" fill="#e41d66"/>
          <!-- Side icons -->
          <text x="64" y="70" font-size="24">⏰</text>
          <text x="272" y="132" font-size="24">⚡</text>
        </svg>
      `;
    }

    function svgGoKartIllustration() {
      return `
        <svg viewBox="0 0 320 165" class="w-full h-36 sm:h-40 rounded-2xl bg-gradient-to-br from-rose-100 to-pink-200" role="img" aria-label="Pink go kart racing illustration">
          <!-- Track stripe -->
          <rect x="0" y="128" width="320" height="37" fill="#fbcfe8"/>
          <line x1="16" y1="146" x2="304" y2="146" stroke="#f472b6" stroke-width="3" stroke-dasharray="14 12"/>
          <!-- Speed lines -->
          <line x1="26" y1="74" x2="68" y2="74" stroke="#f73d82" stroke-width="3" stroke-linecap="round"/>
          <line x1="18" y1="92" x2="58" y2="92" stroke="#ff74a6" stroke-width="3" stroke-linecap="round"/>
          <!-- Kart body -->
          <path d="M88 106 L112 76 L210 76 L236 102 L236 118 L84 118 Z" fill="#f73d82"/>
          <path d="M122 76 L138 56 L176 56 L192 76 Z" fill="#ffaac9"/>
          <!-- Driver helmet -->
          <circle cx="156" cy="50" r="16" fill="#ffffff" stroke="#be185d" stroke-width="3"/>
          <path d="M144 48 Q156 42 168 48" stroke="#f73d82" stroke-width="3" fill="none" stroke-linecap="round"/>
          <!-- Wheels -->
          <circle cx="114" cy="118" r="18" fill="#4a0e2e" stroke="#ff8cb8" stroke-width="3"/>
          <circle cx="114" cy="118" r="7" fill="#fbcfe8"/>
          <circle cx="208" cy="118" r="18" fill="#4a0e2e" stroke="#ff8cb8" stroke-width="3"/>
          <circle cx="208" cy="118" r="7" fill="#fbcfe8"/>
          <!-- Flag -->
          <text x="256" y="54" font-size="26">🏁</text>
        </svg>
      `;
    }

    function svgBowlingIllustration() {
      return `
        <svg viewBox="0 0 320 165" class="w-full h-36 sm:h-40 rounded-2xl bg-gradient-to-br from-pink-100 to-rose-200" role="img" aria-label="Pink bowling ball and pins illustration">
          <!-- Lane floor -->
          <rect x="0" y="126" width="320" height="39" fill="#f9a8d4"/>
          <line x1="160" y1="126" x2="110" y2="165" stroke="#ffffff" stroke-width="2" opacity="0.7"/>
          <line x1="160" y1="126" x2="210" y2="165" stroke="#ffffff" stroke-width="2" opacity="0.7"/>
          <!-- Bowling ball -->
          <circle cx="105" cy="106" r="28" fill="#be185d"/>
          <circle cx="96" cy="96" r="4.5" fill="#ffe4ef"/>
          <circle cx="108" cy="93" r="4.5" fill="#ffe4ef"/>
          <circle cx="103" cy="104" r="4.5" fill="#ffe4ef"/>
          <!-- Bowling pins -->
          <g transform="translate(185, 58)">
            <rect x="6" y="0" width="12" height="14" rx="5" fill="#ffffff" stroke="#e41d66" stroke-width="2.5"/>
            <path d="M4 14 Q20 14 22 36 Q24 58 12 64 Q0 58 2 36 Z" fill="#ffffff" stroke="#e41d66" stroke-width="2.5"/>
            <rect x="3" y="24" width="18" height="5" rx="2" fill="#f73d82"/>
          </g>
          <g transform="translate(222, 64)">
            <rect x="6" y="0" width="11" height="12" rx="4" fill="#ffffff" stroke="#e41d66" stroke-width="2.5"/>
            <path d="M4 12 Q18 12 20 32 Q22 52 11 58 Q0 52 2 32 Z" fill="#ffffff" stroke="#e41d66" stroke-width="2.5"/>
            <rect x="3" y="21" width="16" height="4.5" rx="2" fill="#ff74a6"/>
          </g>
          <text x="54" y="54" font-size="25">🎳</text>
          <text x="256" y="50" font-size="22">💥</text>
        </svg>
      `;
    }

    function svgCableCarIllustration() {
      return `
        <svg viewBox="0 0 360 215" class="w-full h-48 sm:h-56 rounded-2xl bg-gradient-to-b from-pink-200 via-rose-100 to-amber-50" role="img" aria-label="Cable car gliding above hills">
          <!-- Sun / soft glow -->
          <circle cx="292" cy="52" r="26" fill="#ffd1e2"/>
          <!-- Cable line -->
          <line x1="0" y1="34" x2="360" y2="78" stroke="#9d174d" stroke-width="3"/>
          <!-- Hanger arm -->
          <line x1="185" y1="56" x2="185" y2="96" stroke="#831843" stroke-width="3.5"/>
          <circle cx="185" cy="56" r="7" fill="#f73d82" stroke="#831843" stroke-width="2"/>
          <!-- Cable car cabin -->
          <rect x="136" y="96" width="98" height="64" rx="18" fill="#ffffff" stroke="#f73d82" stroke-width="3.5"/>
          <rect x="148" y="108" width="32" height="24" rx="7" fill="#ffe0ec" stroke="#ff8cb8" stroke-width="2"/>
          <rect x="188" y="108" width="32" height="24" rx="7" fill="#ffe0ec" stroke="#ff8cb8" stroke-width="2"/>
          <text x="185" y="149" text-anchor="middle" font-family="Fredoka, sans-serif" font-size="11" font-weight="600" fill="#e41d66">CABLE CAR</text>
          <!-- Rolling hills below -->
          <path d="M0 175 Q95 140 190 172 T360 164 L360 215 L0 215 Z" fill="#f9a8d4"/>
          <path d="M0 192 Q130 168 250 190 T360 184 L360 215 L0 215 Z" fill="#f472b6"/>
        </svg>
      `;
    }

    function svgEnjoyingViewIllustration() {
      return `
        <svg viewBox="0 0 360 215" class="w-full h-48 sm:h-56 rounded-2xl bg-gradient-to-b from-fuchsia-100 via-pink-100 to-rose-200" role="img" aria-label="Bench overlooking a scenic horizon">
          <!-- Horizon glow -->
          <circle cx="180" cy="128" r="46" fill="#ffd1e2" opacity="0.9"/>
          <!-- Distant hills -->
          <path d="M0 145 Q90 118 180 140 T360 132 L360 215 L0 215 Z" fill="#f472b6" opacity="0.65"/>
          <!-- Terrace / ground -->
          <rect x="0" y="158" width="360" height="57" fill="#fbcfe8"/>
          <!-- Park bench -->
          <rect x="112" y="128" width="136" height="10" rx="5" fill="#be185d"/>
          <rect x="112" y="144" width="136" height="10" rx="5" fill="#9d174d"/>
          <line x1="124" y1="154" x2="124" y2="178" stroke="#831843" stroke-width="5" stroke-linecap="round"/>
          <line x1="236" y1="154" x2="236" y2="178" stroke="#831843" stroke-width="5" stroke-linecap="round"/>
          <text x="72" y="84" font-size="22">🌤️</text>
          <text x="272" y="82" font-size="22">👀</text>
        </svg>
      `;
    }

    function svgWinnerTrophyIllustration() {
      return `
        <svg viewBox="0 0 360 190" class="w-full h-44 sm:h-48 rounded-2xl bg-gradient-to-br from-pink-100 via-rose-50 to-amber-100" role="img" aria-label="Pink and gold trophy illustration">
          <!-- Confetti dots -->
          <circle cx="64" cy="52" r="6" fill="#f73d82"/>
          <circle cx="96" cy="36" r="5" fill="#fbbf24"/>
          <circle cx="274" cy="48" r="6" fill="#e41d66"/>
          <circle cx="302" cy="76" r="5" fill="#f472b6"/>
          <text x="54" y="118" font-size="22">🎯</text>
          <text x="284" y="124" font-size="22">🏆</text>
          <!-- Trophy cup -->
          <path d="M142 42 H218 V92 C218 118 202 134 180 134 C158 134 142 118 142 92 Z" fill="#f73d82" stroke="#be185d" stroke-width="3"/>
          <!-- Trophy handles -->
          <path d="M142 56 H122 C122 80 132 92 144 94" fill="none" stroke="#e41d66" stroke-width="5" stroke-linecap="round"/>
          <path d="M218 56 H238 C238 80 228 92 216 94" fill="none" stroke="#e41d66" stroke-width="5" stroke-linecap="round"/>
          <!-- Trophy stem & base -->
          <rect x="171" y="134" width="18" height="20" fill="#be185d"/>
          <rect x="148" y="154" width="64" height="14" rx="7" fill="#831843"/>
          <!-- Star on trophy -->
          <path d="M180 72 L185 84 L198 85 L188 93 L191 106 L180 99 L169 106 L172 93 L162 85 L175 84 Z" fill="#fff5f8"/>
        </svg>
      `;
    }

    // =========================================================================
    // 3. STEP RENDERERS (7 DISTINCT STEPS)
    // =========================================================================
    function renderStep(stepIndex) {
      const stage = document.getElementById('app-stage');
      let html = '';

      switch (stepIndex) {
        case 0:
          html = `
            <section class="step-enter glass-card rounded-[2rem] p-6 sm:p-10 shadow-xl text-center">
              <div class="inline-flex items-center gap-2 bg-pink-100 text-rose-600 font-bold text-xs sm:text-sm px-4 py-1.5 rounded-full mb-4 border border-pink-200">
                <span>🎟️</span>
                <span>EXCLUSIVE VIP DATE PASS</span>
              </div>

              <h1 class="font-display text-3xl sm:text-5xl font-bold text-rose-900 leading-tight mb-3">
                Welcome, <span class="text-transparent bg-clip-text bg-gradient-to-r from-pink-500 via-rose-500 to-pink-600">Ahmed Humeida</span>!
              </h1>

              <p class="font-display text-xl sm:text-2xl text-rose-600 font-semibold mb-4">
                Ready to go and have fun with the coolest girl ever? 😎
              </p>

              <p class="max-w-xl mx-auto text-rose-800/85 text-sm sm:text-base leading-relaxed mb-7">
                Martha put together a pink-approved lineup—pick the time, pick the game, hop on the cable car, soak in the view, and see who takes the crown.
              </p>

              <div class="max-w-md mx-auto mb-7">
                <div class="photo-polaroid animate-float-slow">
                  ${svgHeroIllustration()}
                  <p class="mt-2.5 font-display text-sm text-rose-700 font-semibold">
                    Official Martha Date Planner • Zero boring moments allowed
                  </p>
                </div>
              </div>

              <div class="flex flex-col sm:flex-row items-center justify-center gap-3 sm:gap-4">
                <button
                  type="button"
                  onclick="goToStep(1)"
                  class="w-full sm:w-auto animate-pulse-glow inline-flex items-center justify-center gap-2.5 bg-gradient-to-r from-pink-500 via-rose-500 to-pink-600 hover:from-pink-600 hover:to-rose-600 text-white font-display font-bold text-base sm:text-lg px-8 py-4 rounded-2xl transition transform hover:-translate-y-0.5 cursor-pointer"
                >
                  <span>Let’s Plan This Date</span>
                  <span>→</span>
                </button>

                <button
                  type="button"
                  onclick="cycleCheekyRemark()"
                  class="w-full sm:w-auto inline-flex items-center justify-center gap-2 bg-pink-100 hover:bg-pink-200 text-rose-700 font-display font-semibold text-sm sm:text-base px-6 py-4 rounded-2xl border border-pink-200 transition cursor-pointer"
                >
                  <span>😏</span>
                  <span>Cheeky Comment</span>
                </button>
              </div>
            </section>
          `;
          break;

        case 1:
          html = `
            <section class="step-enter glass-card rounded-[2rem] p-6 sm:p-10 shadow-xl">
              <div class="text-center max-w-2xl mx-auto mb-7">
                <span class="inline-block bg-pink-100 text-rose-600 font-bold text-xs sm:text-sm px-4 py-1.5 rounded-full mb-3 border border-pink-200">
                  📅 STEP 2 • PICK THE DATE
                </span>
                <h2 class="font-display text-3xl sm:text-4xl font-bold text-rose-900 mb-2">
                  Which day are we making this happen?
                </h2>
                <p class="text-rose-800/85 text-sm sm:text-base">
                  Spoiler alert: there’s only one option on the calendar—<strong class="text-rose-600">Sunday the 20th</strong>!
                </p>
              </div>

              <div class="grid grid-cols-1 md:grid-cols-2 gap-6 items-center max-w-3xl mx-auto">
                <div class="photo-polaroid">
                  ${svgCalendarIllustration()}
                  <p class="mt-2.5 text-center font-display text-sm text-rose-700 font-semibold">
                    Sunday the 20th is officially circled in pink ✨
                  </p>
                </div>

                <!-- Single Date Option Card -->
                <button
                  type="button"
                  onclick="confirmSingleDate()"
                  class="text-left p-6 sm:p-7 rounded-3xl border-4 border-pink-500 bg-gradient-to-br from-white via-pink-50 to-rose-100 shadow-lg transition transform hover:-translate-y-1 cursor-pointer"
                >
                  <div class="flex items-center justify-between gap-2 mb-3">
                    <span class="bg-pink-500 text-white font-display font-semibold text-xs px-3 py-1 rounded-full">
                      ✓ ONLY OPTION
                    </span>
                    <span class="text-2xl">📆</span>
                  </div>

                  <h3 class="font-display text-2xl sm:text-3xl font-bold text-rose-900 mb-1">
                    Sunday the 20th
                  </h3>
                  <p class="text-rose-600 font-semibold text-sm mb-4">
                    No other choices—and honestly, no need for them 😉
                  </p>

                  <div class="bg-white/90 rounded-2xl p-3.5 border border-pink-200 text-xs sm:text-sm text-rose-800">
                    “Keep that Sunday wide open—Martha’s orders.”
                  </div>
                </button>
              </div>
            </section>
          `;
          break;

        case 2:
          html = `
            <section class="step-enter glass-card rounded-[2rem] p-6 sm:p-10 shadow-xl">
              <div class="text-center max-w-2xl mx-auto mb-6">
                <span class="inline-block bg-pink-100 text-rose-600 font-bold text-xs sm:text-sm px-4 py-1.5 rounded-full mb-3 border border-pink-200">
                  ⏰ STEP 3 • PICK A TIME
                </span>
                <h2 class="font-display text-3xl sm:text-4xl font-bold text-rose-900 mb-2">
                  What time works best on Sunday the 20th?
                </h2>
                <p class="text-rose-800/85 text-sm sm:text-base">
                  Pick between <strong class="text-rose-600">4:30 PM</strong>, <strong class="text-rose-600">5:00 PM</strong>, or <strong class="text-rose-600">6:00 PM</strong>—just don’t show up fashionably late!
                </p>
              </div>

              <div class="max-w-xs mx-auto mb-7">
                <div class="photo-polaroid">
                  ${svgClockIllustration()}
                  <p class="mt-2 text-center font-display text-xs sm:text-sm text-rose-700 font-semibold">
                    Currently locked in: <span class="text-pink-600 font-bold">${state.selectedTime}</span>
                  </p>
                </div>
              </div>

              <div class="grid grid-cols-1 sm:grid-cols-3 gap-4 max-w-3xl mx-auto">
                ${TIME_SLOTS.map((slot) => {
                  const active = state.selectedTime === slot.label;
                  return `
                    <button
                      type="button"
                      onclick="selectTime('${slot.label}')"
                      class="text-left p-5 rounded-3xl transition transform hover:-translate-y-1 cursor-pointer border-2 ${
                        active
                          ? 'border-pink-500 bg-gradient-to-b from-white to-pink-100 shadow-lg ring-4 ring-pink-200/70'
                          : 'border-pink-200 bg-white/85 hover:border-pink-400 shadow-sm'
                      }"
                    >
                      <div class="flex items-center justify-between gap-2 mb-2">
                        <span class="text-xs font-bold px-2.5 py-1 rounded-full ${
                          active ? 'bg-pink-500 text-white' : 'bg-pink-100 text-rose-600'
                        }">
                          ${slot.badge}
                        </span>
                        ${active ? '<span class="text-pink-600 font-bold text-sm">✓ Picked</span>' : ''}
                      </div>
                      <div class="font-display text-2xl sm:text-3xl font-bold text-rose-900 mb-1">
                        ${slot.label}
                      </div>
                      <div class="text-xs font-bold uppercase tracking-wide text-pink-600 mb-2">
                        ${slot.vibe}
                      </div>
                      <p class="text-xs sm:text-sm text-rose-800/80 leading-relaxed">
                        ${slot.note}
                      </p>
                    </button>
                  `;
                }).join('')}
              </div>
            </section>
          `;
          break;

        case 3:
          html = `
            <section class="step-enter glass-card rounded-[2rem] p-6 sm:p-10 shadow-xl">
              <div class="text-center max-w-2xl mx-auto mb-7">
                <span class="inline-block bg-pink-100 text-rose-600 font-bold text-xs sm:text-sm px-4 py-1.5 rounded-full mb-3 border border-pink-200">
                  🎮 STEP 4 • ACTIVITY SHOWDOWN
                </span>
                <h2 class="font-display text-3xl sm:text-4xl font-bold text-rose-900 mb-2">
                  Go Karting or Bowling — are you ready to lose? 😂
                </h2>
                <p class="text-rose-800/85 text-sm sm:text-base">
                  Pick your battlefield! The winner gets decided <strong class="text-rose-600">after the game</strong>, and they get a prize of their liking.
                </p>
              </div>

              <div class="grid grid-cols-1 md:grid-cols-2 gap-6 max-w-3xl mx-auto">
                ${ACTIVITIES.map((act) => {
                  const selected = state.selectedActivity === act.id;
                  const art = act.id === 'Go Karting' ? svgGoKartIllustration() : svgBowlingIllustration();
                  return `
                    <button
                      type="button"
                      onclick="selectActivity('${act.id}')"
                      class="text-left p-5 rounded-3xl transition transform hover:-translate-y-1 cursor-pointer border-2 flex flex-col justify-between ${
                        selected
                          ? 'border-pink-500 bg-gradient-to-b from-white to-pink-100 shadow-xl ring-4 ring-pink-200/75'
                          : 'border-pink-200 bg-white/85 hover:border-pink-400 shadow-sm'
                      }"
                    >
                      <div>
                        <div class="photo-polaroid mb-4">
                          ${art}
                        </div>
                        <div class="flex items-center justify-between gap-2 mb-1">
                          <h3 class="font-display text-2xl font-bold text-rose-900">${act.name}</h3>
                          <span class="text-xs font-bold px-3 py-1 rounded-full ${
                            selected ? 'bg-pink-500 text-white' : 'bg-pink-100 text-rose-600'
                          }">
                            ${selected ? '✓ Selected' : 'Choose'}
                          </span>
                        </div>
                        <p class="text-sm font-semibold text-pink-600 mb-2">${act.tagline}</p>
                        <p class="text-xs sm:text-sm text-rose-800/85 mb-4">${act.note}</p>
                      </div>

                      <div class="flex flex-wrap gap-1.5 pt-2 border-t border-pink-100">
                        ${act.perks.map((p) => `
                          <span class="text-xs bg-white/90 text-rose-700 border border-pink-200 px-2.5 py-1 rounded-full font-medium">
                            ⚡ ${p}
                          </span>
                        `).join('')}
                      </div>
                    </button>
                  `;
                }).join('')}
              </div>
            </section>
          `;
          break;

        case 4:
          html = `
            <section class="step-enter glass-card rounded-[2rem] p-6 sm:p-10 shadow-xl">
              <div class="text-center max-w-2xl mx-auto mb-6">
                <span class="inline-block bg-pink-100 text-rose-600 font-bold text-xs sm:text-sm px-4 py-1.5 rounded-full mb-3 border border-pink-200">
                  🚡 STEP 5 • CABLE CAR RIDE
                </span>
                <h2 class="font-display text-3xl sm:text-4xl font-bold text-rose-900 mb-2">
                  Next stop: Cable Car!
                </h2>
                <p class="text-rose-800/85 text-sm sm:text-base">
                  Right after <strong class="text-rose-600">${state.selectedActivity}</strong>, we hop on the cable car and float above the action.
                </p>
              </div>

              <div class="grid grid-cols-1 md:grid-cols-2 gap-6 items-center max-w-3xl mx-auto">
                <div class="photo-polaroid animate-float-slow">
                  ${svgCableCarIllustration()}
                  <p class="mt-2.5 text-center font-display text-sm text-rose-700 font-semibold">
                    Mid-air victory laps (or post-game excuses) 🚡
                  </p>
                </div>

                <div class="bg-white/90 rounded-3xl p-6 border-2 border-pink-200 shadow-sm space-y-4">
                  <div class="inline-flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-pink-600 bg-pink-50 px-3 py-1 rounded-full">
                    <span>🚡</span>
                    <span>Skyward Stop</span>
                  </div>
                  <h3 class="font-display text-2xl font-bold text-rose-900">
                    No escaping the post-game trash talk up here!
                  </h3>
                  <p class="text-rose-800/85 text-sm sm:text-base leading-relaxed">
                    Once we’re suspended in a cable car, you’ve got nowhere to run while we recap every turn or strike from ${state.selectedActivity}.
                  </p>
                  <ul class="space-y-2 text-sm text-rose-800 font-medium">
                    <li class="flex items-center gap-2"><span>📸</span><span>Prime photo ops in the sky</span></li>
                    <li class="flex items-center gap-2"><span>😂</span><span>Guaranteed laughs between stops</span></li>
                    <li class="flex items-center gap-2"><span>🌤️</span><span>Smooth ride to the next hangout</span></li>
                  </ul>
                </div>
              </div>
            </section>
          `;
          break;

        case 5:
          html = `
            <section class="step-enter glass-card rounded-[2rem] p-6 sm:p-10 shadow-xl">
              <div class="text-center max-w-2xl mx-auto mb-6">
                <span class="inline-block bg-pink-100 text-rose-600 font-bold text-xs sm:text-sm px-4 py-1.5 rounded-full mb-3 border border-pink-200">
                  👀 STEP 6 • ENJOYING THE VIEW
                </span>
                <h2 class="font-display text-3xl sm:text-4xl font-bold text-rose-900 mb-2">
                  Sitting for a bit &amp; enjoying the view
                </h2>
                <p class="text-rose-800/85 text-sm sm:text-base">
                  Time to sit down for a bit, catch our breath, and enjoy the view together.
                </p>
              </div>

              <div class="grid grid-cols-1 md:grid-cols-2 gap-6 items-center max-w-3xl mx-auto">
                <div class="bg-white/90 rounded-3xl p-6 border-2 border-pink-200 shadow-sm space-y-4 order-2 md:order-1">
                  <div class="inline-flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-pink-600 bg-pink-50 px-3 py-1 rounded-full">
                    <span>🪑</span>
                    <span>Chill &amp; Scenic</span>
                  </div>
                  <h3 class="font-display text-2xl font-bold text-rose-900">
                    Kick back and take in the scenery.
                  </h3>
                  <p class="text-rose-800/85 text-sm sm:text-base leading-relaxed">
                    After racing or knocking down pins and riding the cable car, we get a nice spot to sit for a bit, chat, and enjoy the view.
                  </p>
                  <div class="bg-pink-50 border border-pink-200 rounded-2xl p-3.5 text-xs sm:text-sm text-rose-700 font-medium">
                    Pro tip: Enjoy the view while you can—winner’s prize gets picked after the game!
                  </div>
                </div>

                <div class="photo-polaroid order-1 md:order-2">
                  ${svgEnjoyingViewIllustration()}
                  <p class="mt-2.5 text-center font-display text-sm text-rose-700 font-semibold">
                    Sitting for a bit &amp; soaking in the view ✨
                  </p>
                </div>
              </div>
            </section>
          `;
          break;

        case 6:
        default:
          html = `
            <section class="step-enter glass-card rounded-[2rem] p-6 sm:p-10 shadow-xl">
              <div class="text-center max-w-2xl mx-auto mb-6">
                <span class="inline-block bg-pink-100 text-rose-600 font-bold text-xs sm:text-sm px-4 py-1.5 rounded-full mb-3 border border-pink-200">
                  🏆 STEP 7 • WINNER &amp; PRIZE
                </span>
                <h2 class="font-display text-3xl sm:text-4xl font-bold text-rose-900 mb-2">
                  Locked In for <span class="text-pink-600">Ahmed Humeida</span>!
                </h2>
                <p class="text-rose-800/85 text-sm sm:text-base">
                  The winner will be determined <strong class="text-rose-600">after the game</strong>, and the prize will be <strong class="text-rose-600">a prize of the winner’s liking</strong>!
                </p>
              </div>

              <div class="max-w-xs mx-auto mb-6">
                <div class="photo-polaroid">
                  ${svgWinnerTrophyIllustration()}
                  <p class="mt-2 text-center font-display text-sm text-rose-700 font-semibold">
                    Winner decided after the game • Prize of winner’s liking 🏆
                  </p>
                </div>
              </div>

              <!-- Winner & Prize Highlight Box -->
              <div class="max-w-2xl mx-auto bg-pink-100/85 border-2 border-pink-300 rounded-3xl p-4 sm:p-5 mb-6 text-center">
                <p class="font-display text-base sm:text-lg font-bold text-rose-900 mb-1">
                  🎁 How the Winner &amp; Prize Work
                </p>
                <p class="text-xs sm:text-sm text-rose-800">
                  We play <strong>${state.selectedActivity}</strong> first—the winner is decided <strong>after the game</strong>, and they get <strong>a prize of the winner’s liking</strong>.
                </p>
              </div>

              <!-- Complete Date Itinerary Recap Card -->
              <div class="max-w-2xl mx-auto bg-gradient-to-br from-pink-50 via-white to-rose-50 rounded-3xl p-5 sm:p-7 border-2 border-pink-300 shadow-md mb-6">
                <div class="flex flex-wrap items-center justify-between gap-2 pb-4 mb-4 border-b border-pink-200">
                  <div>
                    <p class="text-xs font-bold uppercase tracking-wider text-pink-600">Date Recap</p>
                    <h3 class="font-display text-xl sm:text-2xl font-bold text-rose-900">
                      Ahmed Humeida &amp; Martha
                    </h3>
                  </div>
                  <span class="bg-pink-500 text-white font-display text-xs sm:text-sm font-semibold px-3.5 py-1.5 rounded-full">
                    Sunday the 20th • ${state.selectedTime}
                  </span>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 text-sm text-rose-900">
                  <div class="bg-white rounded-2xl p-3.5 border border-pink-100">
                    <span class="text-xs font-bold text-pink-500 block">DATE &amp; TIME</span>
                    <span class="font-semibold">Sunday the 20th at ${state.selectedTime}</span>
                  </div>
                  <div class="bg-white rounded-2xl p-3.5 border border-pink-100">
                    <span class="text-xs font-bold text-pink-500 block">ACTIVITY</span>
                    <span class="font-semibold">${state.selectedActivity}</span>
                  </div>
                  <div class="bg-white rounded-2xl p-3.5 border border-pink-100">
                    <span class="text-xs font-bold text-pink-500 block">NEXT STOPS</span>
                    <span class="font-semibold">Cable Car → Sitting &amp; Enjoying the View</span>
                  </div>
                  <div class="bg-white rounded-2xl p-3.5 border border-pink-100">
                    <span class="text-xs font-bold text-pink-500 block">WINNER &amp; PRIZE</span>
                    <span class="font-bold text-rose-600">Decided after game • Prize of winner’s liking</span>
                  </div>
                </div>
              </div>

              <!-- Action Buttons: Copy Recap or Start Over -->
              <div class="flex flex-col sm:flex-row items-center justify-center gap-3">
                <button
                  type="button"
                  onclick="copyDateSummary()"
                  class="w-full sm:w-auto inline-flex items-center justify-center gap-2 bg-gradient-to-r from-pink-500 via-rose-500 to-pink-600 hover:from-pink-600 hover:to-rose-600 text-white font-display font-bold px-6 py-3.5 rounded-2xl shadow-md transition cursor-pointer"
                >
                  <span>📋</span>
                  <span>Copy Date Summary</span>
                </button>

                <button
                  type="button"
                  onclick="goToStep(0)"
                  class="w-full sm:w-auto inline-flex items-center justify-center gap-2 bg-white hover:bg-pink-50 text-rose-700 font-display font-bold px-6 py-3.5 rounded-2xl border-2 border-pink-300 shadow-sm transition cursor-pointer"
                >
                  <span>↺</span>
                  <span>Play Through Again</span>
                </button>
              </div>
            </section>
          `;
          break;
      }

      stage.innerHTML = html;
      updateChrome();
    }

    // =========================================================================
    // 4. NAVIGATION, INTERACTIONS & UI CHROME UPDATES
    // =========================================================================
    function updateChrome() {
      const step = state.currentStep;
      const total = STEPS.length;

      document.getElementById('step-counter-text').textContent = `${step + 1} of ${total}`;
      document.getElementById('step-label-text').textContent = STEPS[step].title;
      const pct = Math.round(((step + 1) / total) * 100);
      document.getElementById('step-percent-text').textContent = `${pct}% ready`;

      // Render progress segments
      const bar = document.getElementById('step-progress-bar');
      bar.innerHTML = STEPS.map((s, idx) => {
        const completedOrCurrent = idx <= step;
        return `
          <button
            type="button"
            onclick="goToStep(${idx})"
            title="Go to ${s.title}"
            aria-label="Go to step ${idx + 1}: ${s.title}"
            class="h-2.5 flex-1 rounded-full transition-all duration-300 cursor-pointer ${
              completedOrCurrent
                ? 'bg-gradient-to-r from-pink-500 to-rose-500 shadow-sm'
                : 'bg-pink-200/70 hover:bg-pink-300'
            }"
          ></button>
        `;
      }).join('');

      // Back / Next button states
      const btnBack = document.getElementById('btn-back');
      const btnNext = document.getElementById('btn-next');
      const btnNextLabel = document.getElementById('btn-next-label');

      btnBack.disabled = step === 0;
      if (step === total - 1) {
        btnNextLabel.textContent = 'Date Booked';
        btnNext.onclick = () => markDateBooked();
      } else {
        btnNextLabel.textContent = step === 0 ? 'Pick Date' : 'Next Stop';
        btnNext.onclick = nextStep;
      }

      // Live summary pill on medium+ screens
      const pill = document.getElementById('selection-pill-summary');
      if (pill) {
        pill.innerHTML = `
          <span>Sun 20th</span>
          <span>•</span>
          <span>${state.selectedTime}</span>
          <span>•</span>
          <span>${state.selectedActivity}</span>
          <span>•</span>
          <span>🏆 Prize After Game</span>
        `;
      }
    }

    function goToStep(index) {
      const clamped = Math.max(0, Math.min(STEPS.length - 1, index));
      state.currentStep = clamped;
      renderStep(clamped);
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    function nextStep() {
      if (state.currentStep < STEPS.length - 1) {
        goToStep(state.currentStep + 1);
      }
    }

    function prevStep() {
      if (state.currentStep > 0) {
        goToStep(state.currentStep - 1);
      }
    }

    function confirmSingleDate() {
      state.dateConfirmed = true;
      showToast('📅', 'Sunday the 20th selected.');
      renderStep(state.currentStep);
    }

    function selectTime(timeLabel) {
      state.selectedTime = timeLabel;
      showToast('⏰', `Time set to ${timeLabel} on Sunday the 20th.`);
      renderStep(state.currentStep);
    }

    function selectActivity(activityName) {
      state.selectedActivity = activityName;
      showToast('🎮', `${activityName} picked. Ready to see who takes the win?`);
      renderStep(state.currentStep);
    }

    function markDateBooked() {
      state.bookingConfirmed = true;
      showToast('✅', `Date Booked: Sunday the 20th at ${state.selectedTime} (${state.selectedActivity}).`);
      renderStep(state.currentStep);
    }

    function cycleCheekyRemark() {
      const remarks = [
        'Are you ready to lose? Warm up your excuses now 😂',
        'Cable car ride first, sitting & enjoying the view next!',
        'Winner is decided after the game—prize of the winner’s liking 🏆',
      ];
      const msg = remarks[state.cheekyModeCounter % remarks.length];
      state.cheekyModeCounter += 1;
      showToast('😏', msg);
    }

    function copyDateSummary() {
      const summaryText = [
        'Date Plan: Ahmed Humeida & Martha',
        'Date: Sunday the 20th',
        `Time: ${state.selectedTime}`,
        `Activity: ${state.selectedActivity}`,
        'Stops: Cable Car -> Sitting & Enjoying the View',
        'Winner & Prize: Determined after the game; prize of the winner’s liking',
      ].join('\n');

      try {
        const tempArea = document.createElement('textarea');
        tempArea.value = summaryText;
        tempArea.setAttribute('readonly', '');
        tempArea.style.position = 'absolute';
        tempArea.style.left = '-9999px';
        document.body.appendChild(tempArea);
        tempArea.select();
        document.execCommand('copy');
        document.body.removeChild(tempArea);
        showToast('📋', 'Date summary copied to clipboard!');
      } catch (err) {
        showToast('📋', `Sunday the 20th at ${state.selectedTime} • ${state.selectedActivity}`);
      }
    }

    let toastTimer = null;
    function showToast(icon, message) {
      const banner = document.getElementById('toast-banner');
      document.getElementById('toast-icon').textContent = icon;
      document.getElementById('toast-message').textContent = message;

      banner.classList.remove('opacity-0', 'translate-y-3');
      banner.classList.add('opacity-100', 'translate-y-0');

      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => {
        banner.classList.remove('opacity-100', 'translate-y-0');
        banner.classList.add('opacity-0', 'translate-y-3');
      }, 2800);
    }

    // =========================================================================
    // 5. AMBIENT FLOATING HEARTS INITIALIZATION
    // =========================================================================
    function initAmbientHearts() {
      const container = document.getElementById('ambient-hearts');
      const symbols = ['💕', '💖', '🌸', '✨'];
      const count = 5;

      for (let i = 0; i < count; i++) {
        const el = document.createElement('span');
        el.className = 'floating-heart';
        el.textContent = symbols[i % symbols.length];
        el.style.left = `${(i * 21 + 8) % 92}%`;
        el.style.fontSize = `${16 + (i % 3) * 4}px`;
        el.style.animationDuration = `${9 + (i % 4) * 2.5}s`;
        el.style.animationDelay = `${(i * 1.4) % 6}s`;
        container.appendChild(el);
      }
    }

    // Boot application
    document.addEventListener('DOMContentLoaded', () => {
      initAmbientHearts();
      renderStep(state.currentStep);
    });
  </script>
</body>
</html>
