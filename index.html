<!DOCTYPE html>
<html lang="da">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover" />
  <meta name="theme-color" content="#070b12" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <meta name="apple-mobile-web-app-title" content="Timepriser" />
  <meta name="mobile-web-app-capable" content="yes" />
  <title>Kun Timepriser · Hybrid App (DK2 / DK1)</title>
  <link id="pwaManifestLink" rel="manifest" />
  <link id="appleTouchIconLink" rel="apple-touch-icon" />
  <link id="faviconLink" rel="icon" type="image/png" />
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <style>
    :root {
      color-scheme: dark;
    }

    body {
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background-color: #070b12;
      color: #f8fafc;
      background-image: radial-gradient(circle at 50% -10%, rgba(56, 189, 248, 0.14), transparent 52%);
      margin: 0;
      padding-top: env(safe-area-inset-top);
      padding-bottom: env(safe-area-inset-bottom);
      padding-left: env(safe-area-inset-left);
      padding-right: env(safe-area-inset-right);
    }

    .tabular-nums {
      font-variant-numeric: tabular-nums;
    }

    .tap-btn {
      -webkit-tap-highlight-color: transparent;
      touch-action: manipulation;
      user-select: none;
      transition: transform 0.08s ease, background-color 0.15s ease, border-color 0.15s ease, color 0.15s ease;
    }

    .tap-btn:active {
      transform: scale(0.97);
    }

    body {
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background-color: #070b12;
      color: #f8fafc;
      background-image: radial-gradient(circle at 50% -10%, rgba(56, 189, 248, 0.14), transparent 52%);
      margin: 0;
      padding-top: env(safe-area-inset-top);
      padding-bottom: env(safe-area-inset-bottom);
    }

    .tabular-nums {
      font-variant-numeric: tabular-nums;
    }

    .tap-btn {
      -webkit-tap-highlight-color: transparent;
      touch-action: manipulation;
    }

    ::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }

    ::-webkit-scrollbar-track {
      background: #0b111d;
    }

    ::-webkit-scrollbar-thumb {
      background: #263349;
      border-radius: 9999px;
    }
  </style>
</head>
<body class="min-h-screen flex flex-col antialiased selection:bg-sky-500/30 selection:text-sky-100 overflow-x-hidden">
  <div class="w-full max-w-xl mx-auto flex-1 flex flex-col px-3.5 sm:px-5 pt-4 pb-10">

    <!-- Kompakt topbjælke med app-ikon, titel og 4 nøgletal -->
    <header class="rounded-2xl bg-[#0e1524]/95 border border-slate-800/90 p-3.5 sm:p-4 shadow-xl mb-3.5">
      <div class="flex items-start justify-between gap-2 mb-3">
        <div class="flex items-center gap-2.5 min-w-0">
          <!-- Inline SVG app-ikon -->
          <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-sky-400 to-blue-600 text-slate-950 flex items-center justify-center shadow-lg shadow-sky-500/20 shrink-0">
            <svg class="w-6 h-6" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" aria-hidden="true">
              <path stroke-linecap="round" stroke-linejoin="round" d="M13 2L4 14h7l-1 8 10-12h-7l0-8z" />
            </svg>
          </div>
          <div class="min-w-0">
            <div class="flex items-center gap-1.5">
              <h1 class="text-lg sm:text-xl font-extrabold tracking-tight text-white truncate">Kun Timepriser</h1>
              <span id="runtimeModeBadge" class="px-1.5 py-0.5 rounded-md text-[10px] font-bold bg-sky-500/15 text-sky-300 border border-sky-500/30">APP / PWA</span>
            </div>
            <p id="dateSubtitle" class="text-xs text-slate-400 mt-0.5 truncate">Torsdag 3. december 2026 · DK2</p>
          </div>
        </div>

        <div class="flex items-center gap-1.5 shrink-0">
          <span id="statusBadge" class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-full text-[11px] font-semibold bg-sky-500/15 text-sky-300 border border-sky-500/30">
            <span id="statusDot" class="w-1.5 h-1.5 rounded-full bg-sky-400"></span>
            <span id="statusText">Prisprofil</span>
          </span>
          <button id="refreshBtn" type="button" aria-label="Opdater priser" class="tap-btn p-2 rounded-xl bg-slate-800/90 hover:bg-slate-700 text-slate-200 border border-slate-700/80 transition cursor-pointer">
            <svg id="refreshIcon" class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15" />
            </svg>
          </button>
        </div>
      </div>

      <!-- 4 kompakte nøgletal: billigste, døgngns., dyreste samt kl. 18-20 gns. -->
      <div class="grid grid-cols-2 sm:grid-cols-4 gap-2">
        <div class="rounded-xl bg-[#090e18] border border-emerald-500/25 px-2.5 py-2">
          <div class="flex items-center justify-between text-[10px] font-semibold text-emerald-400 uppercase tracking-wider">
            <span>Billigst</span>
            <span id="minHourLabel" class="tabular-nums">02–03</span>
          </div>
          <div id="minPriceVal" class="text-sm sm:text-base font-extrabold text-emerald-300 tabular-nums mt-0.5">–</div>
        </div>

        <div class="rounded-xl bg-[#090e18] border border-slate-800 px-2.5 py-2">
          <div class="text-[10px] font-semibold text-slate-400 uppercase tracking-wider">Døgngns.</div>
          <div id="avgPriceVal" class="text-sm sm:text-base font-extrabold text-white tabular-nums mt-0.5">–</div>
        </div>

        <div class="rounded-xl bg-[#090e18] border border-rose-500/25 px-2.5 py-2">
          <div class="flex items-center justify-between text-[10px] font-semibold text-rose-400 uppercase tracking-wider">
            <span>Dyrest</span>
            <span id="maxHourLabel" class="tabular-nums">17–18</span>
          </div>
          <div id="maxPriceVal" class="text-sm sm:text-base font-extrabold text-rose-300 tabular-nums mt-0.5">–</div>
        </div>

        <div class="rounded-xl bg-[#090e18] border border-amber-400/35 px-2.5 py-2">
          <div class="text-[10px] font-semibold text-amber-300 uppercase tracking-wider">Kl. 18–20 gns.</div>
          <div id="win1820AvgVal" class="text-sm sm:text-base font-extrabold text-amber-200 tabular-nums mt-0.5">–</div>
        </div>
      </div>
    </header>

    <!-- Hurtige kontroller: DK2/DK1, I dag/I morgen, Totalpris vs. Ren spotpris (inkl. moms) og 18-20 markering -->
    <section class="rounded-2xl bg-[#0e1524]/95 border border-slate-800/90 p-3 sm:p-3.5 shadow-lg mb-3.5 space-y-2.5" aria-label="Kontroller">
      <div class="grid grid-cols-2 gap-2">
        <!-- Område: DK2 (Øst) / DK1 (Vest) -->
        <div class="grid grid-cols-2 rounded-xl bg-[#080c14] p-1 border border-slate-800">
          <button id="btnDK2" type="button" aria-pressed="true" class="tap-btn py-2 px-2 rounded-lg text-xs sm:text-sm font-bold bg-sky-500 text-slate-950 transition cursor-pointer">
            DK2 (Øst)
          </button>
          <button id="btnDK1" type="button" aria-pressed="false" class="tap-btn py-2 px-2 rounded-lg text-xs sm:text-sm font-bold text-slate-300 hover:text-white transition cursor-pointer">
            DK1 (Vest)
          </button>
        </div>

        <!-- Dag: I dag / I morgen -->
        <div class="grid grid-cols-2 rounded-xl bg-[#080c14] p-1 border border-slate-800">
          <button id="btnToday" type="button" aria-pressed="true" class="tap-btn py-2 px-2 rounded-lg text-xs sm:text-sm font-bold bg-slate-800 text-white border border-slate-700 transition cursor-pointer">
            I dag
          </button>
          <button id="btnTomorrow" type="button" aria-pressed="false" class="tap-btn py-2 px-2 rounded-lg text-xs sm:text-sm font-bold text-slate-400 hover:text-white transition cursor-pointer">
            I morgen
          </button>
        </div>
      </div>

      <!-- Prisniveau: Totalpris (inkl. tarif, reduceret elvarmeafgift og moms) vs. Ren spotpris (inkl. moms) -->
      <div class="grid grid-cols-2 rounded-xl bg-[#080c14] p-1 border border-slate-800">
        <button id="btnTotalPrice" type="button" aria-pressed="true" class="tap-btn py-2 px-2 rounded-lg text-xs font-bold bg-slate-800 text-sky-300 border border-sky-500/30 transition cursor-pointer">
          Totalpris (inkl. alt)
        </button>
        <button id="btnSpotOnly" type="button" aria-pressed="false" class="tap-btn py-2 px-2 rounded-lg text-xs font-bold text-slate-400 hover:text-white transition cursor-pointer">
          Ren spotpris (inkl. moms)
        </button>
      </div>

      <!-- Til/fra-knap til markering af gulvvarmesænkning kl. 18-20 -->
      <button id="btn1820" type="button" aria-pressed="true" class="tap-btn w-full py-2.5 px-3.5 rounded-xl text-xs sm:text-sm font-extrabold border border-amber-400/60 bg-amber-500/20 text-amber-200 flex items-center justify-between gap-2 transition cursor-pointer">
        <span class="flex items-center gap-2">
          <span class="w-2.5 h-2.5 rounded-full bg-amber-400"></span>
          <span>Gulvvarmesænkning kl. 18–20</span>
        </span>
        <span id="btn1820State" class="px-2 py-0.5 rounded-md text-[11px] bg-amber-400 text-slate-950 font-extrabold">TIL</span>
      </button>

      <div id="priceNoteLine" class="text-[11px] text-slate-400 flex items-center justify-between gap-2 px-0.5">
        <span id="priceBasisLabel">Totalpris inkl. tarif, reduceret elvarmeafgift (0,8 øre) &amp; 25% moms</span>
        <span id="liveClockLabel" class="tabular-nums text-slate-300 font-medium shrink-0"></span>
      </div>
    </section>

    <!-- 24-timers farvekodet oversigt (00-24) -->
    <main class="rounded-2xl bg-[#0e1524]/95 border border-slate-800/90 p-3 sm:p-4 shadow-xl">
      <div class="flex items-center justify-between gap-2 mb-2.5 px-0.5">
        <h2 class="text-sm font-bold text-white">Alle 24 timer (00–24)</h2>
        <div class="flex items-center gap-2.5 text-[11px] text-slate-400">
          <span class="inline-flex items-center gap-1"><span class="w-2 h-2 rounded-full bg-emerald-400"></span>Lav</span>
          <span class="inline-flex items-center gap-1"><span class="w-2 h-2 rounded-full bg-sky-400"></span>Middel</span>
          <span class="inline-flex items-center gap-1"><span class="w-2 h-2 rounded-full bg-rose-500"></span>Høj</span>
        </div>
      </div>

      <div id="hoursList" class="space-y-1.5" role="list" aria-label="Timepriser for døgnet"></div>
    </main>

    <!-- Byg som rigtig Android / iOS App (Capacitor) -->
    <section class="mt-4 rounded-2xl bg-[#0e1524]/95 border border-sky-500/30 p-3.5 sm:p-4 shadow-xl">
      <div class="flex items-center justify-between gap-2">
        <div class="flex items-center gap-2.5 min-w-0">
          <div class="w-9 h-9 rounded-xl bg-sky-500/15 border border-sky-500/30 text-sky-300 flex items-center justify-center shrink-0">
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24" aria-hidden="true">
              <path stroke-linecap="round" stroke-linejoin="round" d="M20 7l-8-4-8 4m16 0l-8 4m8-4v10l-8 4m0-10L4 7m8 4v10M4 7v10l8 4" />
            </svg>
          </div>
          <div class="min-w-0">
            <h2 class="text-xs sm:text-sm font-extrabold text-white truncate">Byg som Android / iOS App (Capacitor)</h2>
            <p class="text-[11px] text-slate-400 truncate">Pak filen som ægte mobil-app (.apk / Xcode) med CapacitorHttp.</p>
          </div>
        </div>
        <button id="toggleCapacitorGuideBtn" type="button" aria-expanded="false" class="tap-btn px-3 py-1.5 rounded-xl text-xs font-bold bg-sky-500 hover:bg-sky-400 text-slate-950 transition cursor-pointer shrink-0">
          Vis opsætning
        </button>
      </div>

      <div id="capacitorGuideDrawer" class="hidden mt-3.5 pt-3.5 border-t border-slate-800/90 space-y-3 text-xs text-slate-300">
        <div class="rounded-xl bg-[#080c14] border border-slate-800 p-3 space-y-2">
          <div class="flex items-center justify-between gap-2">
            <span class="font-bold text-sky-300">1. Terminal-kommandoer (opret &amp; byg app)</span>
            <button type="button" data-copy-target="capTerminalSnippet" class="cap-copy-btn tap-btn px-2.5 py-1 rounded-lg text-[11px] font-bold bg-slate-800 hover:bg-slate-700 text-sky-300 border border-slate-700 cursor-pointer">
              Kopiér
            </button>
          </div>
          <pre id="capTerminalSnippet" class="overflow-x-auto rounded-lg bg-[#05080f] border border-slate-800/80 p-2.5 text-[11px] leading-relaxed text-slate-200 tabular-nums">mkdir kun-timepriser-app && cd kun-timepriser-app
npm init -y
npm install @capacitor/core @capacitor/cli @capacitor/android @capacitor/ios
npx cap init "Kun Timepriser" "dk.timepriser.app" --web-dir www
mkdir www
# Gem denne HTML-fil som www/index.html
npx cap add android
npx cap add ios
npx cap sync
npx cap open android</pre>
        </div>

        <div class="rounded-xl bg-[#080c14] border border-slate-800 p-3 space-y-2">
          <div class="flex items-center justify-between gap-2">
            <span class="font-bold text-emerald-300">2. capacitor.config.json (aktiverer CapacitorHttp)</span>
            <button type="button" data-copy-target="capConfigSnippet" class="cap-copy-btn tap-btn px-2.5 py-1 rounded-lg text-[11px] font-bold bg-slate-800 hover:bg-slate-700 text-emerald-300 border border-slate-700 cursor-pointer">
              Kopiér
            </button>
          </div>
          <pre id="capConfigSnippet" class="overflow-x-auto rounded-lg bg-[#05080f] border border-slate-800/80 p-2.5 text-[11px] leading-relaxed text-slate-200 tabular-nums">{
  "appId": "dk.timepriser.app",
  "appName": "Kun Timepriser",
  "webDir": "www",
  "bundledWebRuntime": false,
  "plugins": {
    "CapacitorHttp": {
      "enabled": true
    },
    "StatusBar": {
      "style": "DARK",
      "backgroundColor": "#070b12"
    }
  }
}</pre>
        </div>

        <div class="rounded-xl bg-[#080c14] border border-slate-800 p-3 space-y-2">
          <div class="flex items-center justify-between gap-2">
            <span class="font-bold text-amber-300">3. package.json (reference)</span>
            <button type="button" data-copy-target="capPkgSnippet" class="cap-copy-btn tap-btn px-2.5 py-1 rounded-lg text-[11px] font-bold bg-slate-800 hover:bg-slate-700 text-amber-300 border border-slate-700 cursor-pointer">
              Kopiér
            </button>
          </div>
          <pre id="capPkgSnippet" class="overflow-x-auto rounded-lg bg-[#05080f] border border-slate-800/80 p-2.5 text-[11px] leading-relaxed text-slate-200 tabular-nums">{
  "name": "kun-timepriser-app",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "sync": "npx cap sync",
    "android": "npx cap sync android && npx cap open android",
    "ios": "npx cap sync ios && npx cap open ios"
  },
  "dependencies": {
    "@capacitor/android": "^6.0.0",
    "@capacitor/core": "^6.0.0",
    "@capacitor/ios": "^6.0.0"
  },
  "devDependencies": {
    "@capacitor/cli": "^6.0.0"
  }
}</pre>
        </div>
        <div id="capSnippetFeedback" class="hidden text-xs font-semibold text-emerald-300 px-1"></div>
      </div>
    </section>

    <!-- 'Føj til hjemmeskærm'-vejledning (iOS Safari og Android Chrome) -->
    <section class="mt-4 rounded-2xl bg-[#0e1524]/90 border border-slate-800/80 p-3.5 shadow-lg">
      <div class="flex items-center justify-between gap-2">
        <div class="flex items-center gap-2.5">
          <div class="w-8 h-8 rounded-xl bg-sky-500/15 border border-sky-500/30 text-sky-300 flex items-center justify-center shrink-0">
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24" aria-hidden="true">
              <path stroke-linecap="round" stroke-linejoin="round" d="M12 18h.01M8 21h8a2 2 0 002-2V5a2 2 0 00-2-2H8a2 2 0 00-2 2v14a2 2 0 002 2z" />
            </svg>
          </div>
          <div>
            <h2 class="text-xs sm:text-sm font-bold text-slate-200">Føj til hjemmeskærm (som app)</h2>
            <p class="text-[11px] text-slate-400">Installer på iPhone (Safari) eller Android (Chrome).</p>
          </div>
        </div>
        <div class="flex items-center gap-2">
          <button id="nativeInstallBtn" type="button" class="hidden tap-btn px-3 py-1.5 rounded-xl text-xs font-bold bg-emerald-500 hover:bg-emerald-400 text-slate-950 transition cursor-pointer">
            Installer app
          </button>
          <button id="toggleInstallGuideBtn" type="button" aria-expanded="false" class="tap-btn px-3 py-1.5 rounded-xl text-xs font-bold bg-slate-800 hover:bg-slate-700 text-slate-200 border border-slate-700 transition cursor-pointer">
            Vis guide
          </button>
        </div>
      </div>

      <div id="installGuideDrawer" class="hidden mt-3 pt-3 border-t border-slate-800/90 space-y-2.5 text-xs text-slate-300">
        <div class="rounded-xl bg-[#080c14] border border-slate-800 p-3 space-y-1">
          <div class="font-bold text-sky-300">iPhone / iPad (Safari)</div>
          <ol class="list-decimal list-inside space-y-1 text-slate-300 text-[11px] leading-relaxed">
            <li>Åbn filen over HTTPS i <strong>Safari</strong> på din iPhone.</li>
            <li>Tryk på <strong>Del</strong>-ikonet (firkant med pil opad) i bundbjælken.</li>
            <li>Vælg <strong>Føj til hjemmeskærm</strong> og tryk på <strong>Tilføj</strong>.</li>
          </ol>
        </div>

        <div class="rounded-xl bg-[#080c14] border border-slate-800 p-3 space-y-1">
          <div class="font-bold text-emerald-300">Android (Google Chrome)</div>
          <ol class="list-decimal list-inside space-y-1 text-slate-300 text-[11px] leading-relaxed">
            <li>Åbn siden i <strong>Chrome</strong> på din telefon.</li>
            <li>Tryk på menuen med de <strong>tre prikker (⋮)</strong> øverst til højre.</li>
            <li>Vælg <strong>Installer app</strong> eller <strong>Føj til startskærm</strong>.</li>
          </ol>
        </div>
      </div>
    </section>

    <!-- 'Vis / kopiér kode'-sektion -->
    <section class="mt-3.5 rounded-2xl bg-[#0e1524]/90 border border-slate-800/80 p-3.5 shadow-lg">
      <div class="flex items-center justify-between gap-2">
        <div>
          <h2 class="text-xs sm:text-sm font-bold text-slate-200">Vis / kopiér kode</h2>
          <p class="text-[11px] text-slate-400">Kopiér hele den selvstændige PWA HTML-fil.</p>
        </div>
        <div class="flex items-center gap-2">
          <button id="copyCodeBtn" type="button" class="tap-btn px-3 py-1.5 rounded-xl text-xs font-bold bg-sky-500 hover:bg-sky-400 text-slate-950 transition cursor-pointer">
            Kopiér kode
          </button>
          <button id="toggleCodeBtn" type="button" aria-expanded="false" class="tap-btn px-3 py-1.5 rounded-xl text-xs font-bold bg-slate-800 hover:bg-slate-700 text-slate-200 border border-slate-700 transition cursor-pointer">
            Vis kode
          </button>
        </div>
      </div>

      <div id="copyFeedback" class="hidden mt-2 text-xs font-semibold text-emerald-300"></div>

      <div id="codeDrawer" class="hidden mt-3">
        <pre class="max-h-72 overflow-auto rounded-xl bg-[#070b12] border border-slate-800 p-3 text-[11px] leading-relaxed text-slate-300 tabular-nums"><code id="sourceCodeBlock"></code></pre>
      </div>
    </section>

  </div>

  <script>
    /**
     * KUN TIMEPRISER HYBRID APP (Capacitor Android/iOS + PWA)
     * - Understøtter Capacitor.Plugins.CapacitorHttp (nativ HTTP uden CORS) samt standard fetch
     * - Haptisk feedback ved tryk (Capacitor Haptics eller navigator.vibrate)
     * - Indbygget Web App Manifest via Blob URL + Canvas-genererede PNG-ikoner (192x192 og 512x512)
     * - Lokal caching af priser og brugervalg i localStorage
     */
    const STORAGE_KEYS = {
      prefs: 'timepriser_pwa_prefs_v1',
      priceCache: 'timepriser_pwa_cache_v1'
    };

    // Detekterer om appen kører som nativ Capacitor-app (Android/iOS) eller i browser/PWA
    function isCapacitorNative() {
      try {
        return Boolean(
          window.Capacitor &&
          (typeof window.Capacitor.isNativePlatform === 'function'
            ? window.Capacitor.isNativePlatform()
            : window.Capacitor.platform && window.Capacitor.platform !== 'web')
        );
      } catch (_) {
        return false;
      }
    }

    // Blid haptisk feedback på mobil/Capacitor ved tryk på knapper
    function triggerHapticTap() {
      try {
        const haptics = window.Capacitor && window.Capacitor.Plugins && window.Capacitor.Plugins.Haptics;
        if (haptics && typeof haptics.impact === 'function') {
          haptics.impact({ style: 'LIGHT' });
          return;
        }
        if (navigator && typeof navigator.vibrate === 'function') {
          navigator.vibrate(10);
        }
      } catch (_) {
        // Ignorer hvis haptik ikke understøttes
      }
    }

    // Realistiske fallback spotpriser (kr./kWh ex. moms) for december 2026
    const FALLBACK_SPOT_DEC_2026 = {
      DK2: [
        0.48, 0.43, 0.40, 0.42, 0.47, 0.62,
        0.89, 1.15, 1.26, 1.18, 1.04, 0.96,
        0.91, 0.88, 0.93, 1.08, 1.18, 1.29,
        1.21, 1.03, 0.89, 0.84, 0.72, 0.62
      ],
      DK1: [
        0.45, 0.41, 0.39, 0.41, 0.45, 0.59,
        0.83, 1.04, 1.14, 1.06, 0.95, 0.89,
        0.84, 0.82, 0.87, 0.98, 1.07, 1.02,
        0.95, 0.85, 0.76, 0.75, 0.66, 0.58
      ]
    };

    // Samlet tillæg ex. moms: nettarif (vinter) + reduceret elvarmeafgift (0,8 øre) + Energinet + spottillæg
    function getTariffAndTaxExVat(hour, zone) {
      const gridLow = zone === 'DK1' ? 0.135 : 0.121;
      const gridHigh = zone === 'DK1' ? 0.405 : 0.363;
      const gridPeak = zone === 'DK1' ? 1.215 : 1.089;

      let grid = gridHigh;
      if (hour < 6) grid = gridLow;
      else if (hour >= 17 && hour < 21) grid = gridPeak;

      const reducedElvarmeTax = 0.008; // 0,8 øre/kWh ex. moms (>4.000 kWh/år)
      const energinetTariff = 0.135;   // 13,5 øre/kWh ex. moms
      const spotSurcharge = 0.030;     // 3,0 øre/kWh ex. moms
      return grid + reducedElvarmeTax + energinetTariff + spotSurcharge;
    }

    // Genererer 192x192 og 512x512 app-ikoner via Canvas til Apple Touch Icon og Web App Manifest
    function buildAppIconDataUrl(size) {
      try {
        const canvas = document.createElement('canvas');
        canvas.width = size;
        canvas.height = size;
        const ctx = canvas.getContext('2d');
        if (!ctx) return '';

        const r = Math.round(size * 0.22);
        ctx.beginPath();
        ctx.moveTo(r, 0);
        ctx.lineTo(size - r, 0);
        ctx.quadraticCurveTo(size, 0, size, r);
        ctx.lineTo(size, size - r);
        ctx.quadraticCurveTo(size, size, size - r, size);
        ctx.lineTo(r, size);
        ctx.quadraticCurveTo(0, size, 0, size - r);
        ctx.lineTo(0, r);
        ctx.quadraticCurveTo(0, 0, r, 0);
        ctx.closePath();

        const grad = ctx.createLinearGradient(0, 0, size, size);
        grad.addColorStop(0, '#0f172a');
        grad.addColorStop(0.55, '#0284c7');
        grad.addColorStop(1, '#38bdf8');
        ctx.fillStyle = grad;
        ctx.fill();

        // Lyn-symbol i midten
        ctx.fillStyle = '#f8fafc';
        ctx.beginPath();
        ctx.moveTo(size * 0.55, size * 0.18);
        ctx.lineTo(size * 0.28, size * 0.54);
        ctx.lineTo(size * 0.48, size * 0.54);
        ctx.lineTo(size * 0.43, size * 0.82);
        ctx.lineTo(size * 0.72, size * 0.46);
        ctx.lineTo(size * 0.52, size * 0.46);
        ctx.closePath();
        ctx.fill();

        return canvas.toDataURL('image/png');
      } catch (_) {
        return '';
      }
    }

    // Opsætter dynamisk Web App Manifest (Blob URL) og Apple Touch Icon
    function initPwaManifestAndIcons() {
      const icon192 = buildAppIconDataUrl(192);
      const icon512 = buildAppIconDataUrl(512);

      if (icon192) {
        const appleLink = document.getElementById('appleTouchIconLink');
        const favLink = document.getElementById('faviconLink');
        if (appleLink) appleLink.href = icon192;
        if (favLink) favLink.href = icon192;
      }

      try {
        const manifestObj = {
          name: 'Timepriser · DK2 & DK1',
          short_name: 'Timepriser',
          description: 'Danske elpriser time for time (DK2 og DK1) med kl. 18–20 gulvvarmesænkning.',
          start_url: window.location.href,
          display: 'standalone',
          orientation: 'portrait',
          background_color: '#070b12',
          theme_color: '#070b12',
          lang: 'da',
          icons: [
            icon192 ? { src: icon192, sizes: '192x192', type: 'image/png', purpose: 'any maskable' } : null,
            icon512 ? { src: icon512, sizes: '512x512', type: 'image/png', purpose: 'any maskable' } : null
          ].filter(Boolean)
        };

        const blob = new Blob([JSON.stringify(manifestObj)], { type: 'application/manifest+json' });
        const manifestUrl = URL.createObjectURL(blob);
        const manifestLink = document.getElementById('pwaManifestLink');
        if (manifestLink) manifestLink.href = manifestUrl;
      } catch (_) {
        // Ignorer hvis Blob URL ikke understøttes
      }
    }

    function loadSavedPrefs() {
      try {
        const raw = localStorage.getItem(STORAGE_KEYS.prefs);
        if (!raw) return null;
        return JSON.parse(raw);
      } catch (_) {
        return null;
      }
    }

    function savePrefs() {
      try {
        localStorage.setItem(STORAGE_KEYS.prefs, JSON.stringify({
          zone: state.zone,
          includeAllCosts: state.includeAllCosts,
          highlight1820: state.highlight1820
        }));
      } catch (_) {
        // Ignorer kvote-fejl
      }
    }

    function loadPriceCache() {
      try {
        const raw = localStorage.getItem(STORAGE_KEYS.priceCache);
        if (!raw) return {};
        return JSON.parse(raw) || {};
      } catch (_) {
        return {};
      }
    }

    function savePriceCache(cacheObj) {
      try {
        localStorage.setItem(STORAGE_KEYS.priceCache, JSON.stringify(cacheObj));
      } catch (_) {
        // Ignorer kvote-fejl
      }
    }

    const savedPrefs = loadSavedPrefs();
    const state = {
      zone: savedPrefs && (savedPrefs.zone === 'DK1' || savedPrefs.zone === 'DK2') ? savedPrefs.zone : 'DK2',
      dayOffset: 0, // 0 = I dag, 1 = I morgen
      includeAllCosts: savedPrefs && typeof savedPrefs.includeAllCosts === 'boolean' ? savedPrefs.includeAllCosts : true,
      highlight1820: savedPrefs && typeof savedPrefs.highlight1820 === 'boolean' ? savedPrefs.highlight1820 : true,
      spotPrices: [...FALLBACK_SPOT_DEC_2026.DK2],
      sourceMode: 'fallback', // 'live_cap' | 'live' | 'cached' | 'fallback'
      cache: loadPriceCache()
    };

    const krFormatter = new Intl.NumberFormat('da-DK', {
      minimumFractionDigits: 2,
      maximumFractionDigits: 2
    });

    const formatKr = (val) => `${krFormatter.format(val)} kr.`;
    const pad2 = (n) => String(n).padStart(2, '0');

    function getTargetDate(offsetDays) {
      const base = new Date();
      base.setHours(12, 0, 0, 0);
      base.setDate(base.getDate() + (offsetDays || 0));
      return base;
    }

    function toApiDateParts(dateObj) {
      const yyyy = String(dateObj.getFullYear());
      const mm = pad2(dateObj.getMonth() + 1);
      const dd = pad2(dateObj.getDate());
      return {
        yyyy,
        mm,
        dd,
        iso: `${yyyy}-${mm}-${dd}`
      };
    }

    function formatDanishDate(dateObj) {
      try {
        const formatted = new Intl.DateTimeFormat('da-DK', {
          weekday: 'long',
          day: 'numeric',
          month: 'long',
          year: 'numeric'
        }).format(dateObj);
        return formatted.charAt(0).toUpperCase() + formatted.slice(1);
      } catch (_) {
        return `${pad2(dateObj.getDate())}.${pad2(dateObj.getMonth() + 1)}.${dateObj.getFullYear()}`;
      }
    }

    // Henter spotpriser via Capacitor.Plugins.CapacitorHttp (hvis nativ app) eller standard fetch
    async function fetchSpotFor(zone, dayOffset, forceRefresh = false) {
      const targetDate = getTargetDate(dayOffset);
      const { yyyy, mm, dd, iso } = toApiDateParts(targetDate);
      const cacheKey = `${zone}_${iso}`;

      if (!forceRefresh && state.cache[cacheKey] && Array.isArray(state.cache[cacheKey].prices) && state.cache[cacheKey].prices.length === 24) {
        return { prices: state.cache[cacheKey].prices, sourceMode: 'cached' };
      }

      const url = `https://www.elprisenligenu.dk/api/v1/prices/${yyyy}/${mm}-${dd}_${zone}.json`;
      const capHttp = window.Capacitor && window.Capacitor.Plugins && window.Capacitor.Plugins.CapacitorHttp;

      try {
        let json = null;
        let usedCapacitorHttp = false;

        if (capHttp && typeof capHttp.get === 'function') {
          const capRes = await capHttp.get({
            url,
            connectTimeout: 2500,
            readTimeout: 2500,
            headers: { Accept: 'application/json' }
          });
          if (capRes && capRes.status >= 200 && capRes.status < 300) {
            json = typeof capRes.data === 'string' ? JSON.parse(capRes.data) : capRes.data;
            usedCapacitorHttp = true;
          } else {
            throw new Error('CapacitorHttp HTTP ' + (capRes && capRes.status));
          }
        } else {
          const controller = new AbortController();
          const timeoutId = setTimeout(() => controller.abort(), 2400);
          try {
            const res = await fetch(url, { signal: controller.signal });
            clearTimeout(timeoutId);
            if (!res.ok) throw new Error('HTTP ' + res.status);
            json = await res.json();
          } catch (err) {
            clearTimeout(timeoutId);
            throw err;
          }
        }

        if (!Array.isArray(json) || json.length < 24) {
          throw new Error('Ufuldstændigt datasæt');
        }

        const hourly = new Array(24).fill(0);
        json.slice(0, 24).forEach((entry, idx) => {
          const parsedHour = entry && entry.time_start ? new Date(entry.time_start).getHours() : idx;
          const h = Number.isNaN(parsedHour) ? idx : parsedHour;
          const dkk = Number(entry && entry.DKK_per_kWh);
          if (h >= 0 && h < 24 && !Number.isNaN(dkk)) {
            hourly[h] = dkk;
          }
        });

        state.cache[cacheKey] = {
          prices: hourly,
          fetchedAt: Date.now()
        };
        savePriceCache(state.cache);
        return { prices: hourly, sourceMode: usedCapacitorHttp ? 'live_cap' : 'live' };
      } catch (_) {
        if (state.cache[cacheKey] && Array.isArray(state.cache[cacheKey].prices) && state.cache[cacheKey].prices.length === 24) {
          return { prices: state.cache[cacheKey].prices, sourceMode: 'cached' };
        }

        const baseFallback = FALLBACK_SPOT_DEC_2026[zone] || FALLBACK_SPOT_DEC_2026.DK2;
        const fallbackPrices = dayOffset === 1
          ? baseFallback.map((p, h) => {
              const delta = h >= 1 && h <= 4 ? -0.04 : h >= 17 && h <= 19 ? -0.05 : -0.02;
              return Math.max(0.05, Number((p + delta).toFixed(4)));
            })
          : [...baseFallback];

        return { prices: fallbackPrices, sourceMode: 'fallback' };
      }
    }

    // Beregner enten Totalpris (inkl. tarif, reduceret elvarmeafgift og moms) eller Ren spotpris (inkl. moms)
    function getDisplayPrices() {
      return state.spotPrices.map((spotExVat, hour) => {
        if (!state.includeAllCosts) {
          return spotExVat * 1.25;
        }
        const addOnExVat = getTariffAndTaxExVat(hour, state.zone);
        return (spotExVat + addOnExVat) * 1.25;
      });
    }

    function getBarColorClass(price, minP, maxP) {
      const span = maxP - minP;
      if (span < 0.02) return 'bg-sky-400';
      const ratio = (price - minP) / span;
      if (ratio <= 0.28) return 'bg-emerald-400';
      if (ratio <= 0.72) return 'bg-sky-400';
      return 'bg-rose-500';
    }

    function updateClockLabel() {
      const now = new Date();
      document.getElementById('liveClockLabel').textContent =
        `Kl. ${pad2(now.getHours())}:${pad2(now.getMinutes())}`;
    }

    function renderView() {
      const targetDate = getTargetDate(state.dayOffset);
      const dayLabel = state.dayOffset === 0 ? 'I dag' : 'I morgen';
      document.getElementById('dateSubtitle').textContent =
        `${dayLabel} · ${formatDanishDate(targetDate)} · ${state.zone}`;

      const statusBadge = document.getElementById('statusBadge');
      const statusDot = document.getElementById('statusDot');
      const statusText = document.getElementById('statusText');

      if (state.sourceMode === 'live_cap' || state.sourceMode === 'live') {
        statusBadge.className = 'inline-flex items-center gap-1.5 px-2.5 py-1 rounded-full text-[11px] font-semibold bg-emerald-500/15 text-emerald-300 border border-emerald-500/30';
        statusDot.className = 'w-1.5 h-1.5 rounded-full bg-emerald-400';
        statusText.textContent = state.sourceMode === 'live_cap' ? 'Nativ Live' : 'Live API';
      } else if (state.sourceMode === 'cached') {
        statusBadge.className = 'inline-flex items-center gap-1.5 px-2.5 py-1 rounded-full text-[11px] font-semibold bg-sky-500/15 text-sky-300 border border-sky-500/30';
        statusDot.className = 'w-1.5 h-1.5 rounded-full bg-sky-400';
        statusText.textContent = 'Gemt lokalt';
      } else {
        statusBadge.className = 'inline-flex items-center gap-1.5 px-2.5 py-1 rounded-full text-[11px] font-semibold bg-sky-500/15 text-sky-300 border border-sky-500/30';
        statusDot.className = 'w-1.5 h-1.5 rounded-full bg-sky-400';
        statusText.textContent = 'Dec. 2026 profil';
      }

      document.getElementById('priceBasisLabel').textContent = state.includeAllCosts
        ? `Totalpris inkl. ${state.zone}-tarif, reduceret elvarmeafgift (0,8 øre) & 25% moms`
        : 'Ren spotpris inkl. 25% moms (ex. nettarif og elafgift)';

      const prices = getDisplayPrices();
      let minIdx = 0;
      let maxIdx = 0;
      let sum = 0;

      prices.forEach((p, i) => {
        if (p < prices[minIdx]) minIdx = i;
        if (p > prices[maxIdx]) maxIdx = i;
        sum += p;
      });

      const minP = prices[minIdx];
      const maxP = prices[maxIdx];
      const avgP = sum / 24;
      const avg1820 = ((prices[18] ?? 0) + (prices[19] ?? 0)) / 2;

      document.getElementById('minHourLabel').textContent = `${pad2(minIdx)}–${pad2((minIdx + 1) % 24)}`;
      document.getElementById('minPriceVal').textContent = formatKr(minP);
      document.getElementById('avgPriceVal').textContent = formatKr(avgP);
      document.getElementById('maxHourLabel').textContent = `${pad2(maxIdx)}–${pad2((maxIdx + 1) % 24)}`;
      document.getElementById('maxPriceVal').textContent = formatKr(maxP);
      document.getElementById('win1820AvgVal').textContent = formatKr(avg1820);

      const now = new Date();
      const currentHour = state.dayOffset === 0 ? now.getHours() : -1;
      const listEl = document.getElementById('hoursList');
      listEl.innerHTML = '';

      const maxScale = Math.max(maxP * 1.05, 0.1);

      prices.forEach((price, hour) => {
        const nextHour = (hour + 1) % 24;
        const is1820Window = state.highlight1820 && (hour === 18 || hour === 19);
        const isNow = hour === currentHour;
        const widthPct = Math.max(8, Math.min(100, Math.round((price / maxScale) * 100)));
        const barColor = getBarColorClass(price, minP, maxP);

        const row = document.createElement('div');
        row.setAttribute('role', 'listitem');

        let rowClasses = 'flex items-center gap-2.5 sm:gap-3 px-2.5 py-2 rounded-xl border transition ';
        if (is1820Window && isNow) {
          rowClasses += 'bg-amber-500/20 border-amber-300 ring-1 ring-sky-400';
        } else if (is1820Window) {
          rowClasses += 'bg-amber-500/15 border-amber-400/55';
        } else if (isNow) {
          rowClasses += 'bg-sky-500/15 border-sky-400 ring-1 ring-sky-400/50';
        } else {
          rowClasses += 'bg-[#090e18]/90 border-slate-800/80';
        }
        row.className = rowClasses;

        const timeLabel = document.createElement('div');
        timeLabel.className = 'w-16 sm:w-20 shrink-0 text-xs sm:text-sm font-bold tabular-nums flex items-center gap-1';
        timeLabel.innerHTML = `
          <span class="${is1820Window ? 'text-amber-200' : isNow ? 'text-sky-300' : 'text-slate-200'}">${pad2(hour)}–${pad2(nextHour)}</span>
          ${isNow ? '<span class="px-1 py-0.2 rounded bg-sky-400 text-slate-950 text-[9px] font-extrabold uppercase">Nu</span>' : ''}
        `;

        const barTrack = document.createElement('div');
        barTrack.className = 'flex-1 h-3 rounded-full bg-slate-800/90 overflow-hidden';

        const barFill = document.createElement('div');
        barFill.style.width = `${widthPct}%`;
        barFill.className = `h-full rounded-full ${barColor} transition-all duration-200`;
        barTrack.appendChild(barFill);

        const priceLabel = document.createElement('div');
        priceLabel.className = `w-20 sm:w-24 shrink-0 text-right text-xs sm:text-sm font-extrabold tabular-nums ${
          is1820Window ? 'text-amber-200' : 'text-white'
        }`;
        priceLabel.textContent = formatKr(price);

        row.appendChild(timeLabel);
        row.appendChild(barTrack);
        row.appendChild(priceLabel);
        listEl.appendChild(row);
      });
    }

    async function loadAndRender(forceRefresh = false) {
      const icon = document.getElementById('refreshIcon');
      icon.classList.add('animate-spin');

      const data = await fetchSpotFor(state.zone, state.dayOffset, forceRefresh);
      state.spotPrices = data.prices;
      state.sourceMode = data.sourceMode;

      icon.classList.remove('animate-spin');
      updateClockLabel();
      renderView();
    }

    function syncButtonStates() {
      const btnDK2 = document.getElementById('btnDK2');
      const btnDK1 = document.getElementById('btnDK1');
      const btnToday = document.getElementById('btnToday');
      const btnTomorrow = document.getElementById('btnTomorrow');
      const btnTotalPrice = document.getElementById('btnTotalPrice');
      const btnSpotOnly = document.getElementById('btnSpotOnly');
      const btn1820 = document.getElementById('btn1820');
      const btn1820State = document.getElementById('btn1820State');

      const isDK2 = state.zone === 'DK2';
      btnDK2.setAttribute('aria-pressed', String(isDK2));
      btnDK1.setAttribute('aria-pressed', String(!isDK2));
      btnDK2.className = isDK2
        ? 'tap-btn py-2 px-2 rounded-lg text-xs sm:text-sm font-bold bg-sky-500 text-slate-950 transition cursor-pointer'
        : 'tap-btn py-2 px-2 rounded-lg text-xs sm:text-sm font-bold text-slate-300 hover:text-white transition cursor-pointer';
      btnDK1.className = !isDK2
        ? 'tap-btn py-2 px-2 rounded-lg text-xs sm:text-sm font-bold bg-sky-500 text-slate-950 transition cursor-pointer'
        : 'tap-btn py-2 px-2 rounded-lg text-xs sm:text-sm font-bold text-slate-300 hover:text-white transition cursor-pointer';

      const isToday = state.dayOffset === 0;
      btnToday.setAttribute('aria-pressed', String(isToday));
      btnTomorrow.setAttribute('aria-pressed', String(!isToday));
      btnToday.className = isToday
        ? 'tap-btn py-2 px-2 rounded-lg text-xs sm:text-sm font-bold bg-slate-800 text-white border border-slate-700 transition cursor-pointer'
        : 'tap-btn py-2 px-2 rounded-lg text-xs sm:text-sm font-bold text-slate-400 hover:text-white transition cursor-pointer';
      btnTomorrow.className = !isToday
        ? 'tap-btn py-2 px-2 rounded-lg text-xs sm:text-sm font-bold bg-slate-800 text-white border border-slate-700 transition cursor-pointer'
        : 'tap-btn py-2 px-2 rounded-lg text-xs sm:text-sm font-bold text-slate-400 hover:text-white transition cursor-pointer';

      btnTotalPrice.setAttribute('aria-pressed', String(state.includeAllCosts));
      btnSpotOnly.setAttribute('aria-pressed', String(!state.includeAllCosts));
      btnTotalPrice.className = state.includeAllCosts
        ? 'tap-btn py-2 px-2 rounded-lg text-xs font-bold bg-slate-800 text-sky-300 border border-sky-500/30 transition cursor-pointer'
        : 'tap-btn py-2 px-2 rounded-lg text-xs font-bold text-slate-400 hover:text-white transition cursor-pointer';
      btnSpotOnly.className = !state.includeAllCosts
        ? 'tap-btn py-2 px-2 rounded-lg text-xs font-bold bg-slate-800 text-sky-300 border border-sky-500/30 transition cursor-pointer'
        : 'tap-btn py-2 px-2 rounded-lg text-xs font-bold text-slate-400 hover:text-white transition cursor-pointer';

      btn1820.setAttribute('aria-pressed', String(state.highlight1820));
      btn1820.className = state.highlight1820
        ? 'tap-btn w-full py-2.5 px-3.5 rounded-xl text-xs sm:text-sm font-extrabold border border-amber-400/60 bg-amber-500/20 text-amber-200 flex items-center justify-between gap-2 transition cursor-pointer'
        : 'tap-btn w-full py-2.5 px-3.5 rounded-xl text-xs sm:text-sm font-extrabold border border-slate-700 bg-[#080c14] text-slate-400 flex items-center justify-between gap-2 transition cursor-pointer';
      btn1820State.textContent = state.highlight1820 ? 'TIL' : 'FRA';
      btn1820State.className = state.highlight1820
        ? 'px-2 py-0.5 rounded-md text-[11px] bg-amber-400 text-slate-950 font-extrabold'
        : 'px-2 py-0.5 rounded-md text-[11px] bg-slate-800 text-slate-400 font-extrabold';
    }

    // Event listeners med haptisk feedback
    document.getElementById('btnDK2').addEventListener('click', () => {
      if (state.zone === 'DK2') return;
      triggerHapticTap();
      state.zone = 'DK2';
      savePrefs();
      syncButtonStates();
      loadAndRender(false);
    });

    document.getElementById('btnDK1').addEventListener('click', () => {
      if (state.zone === 'DK1') return;
      triggerHapticTap();
      state.zone = 'DK1';
      savePrefs();
      syncButtonStates();
      loadAndRender(false);
    });

    document.getElementById('btnToday').addEventListener('click', () => {
      if (state.dayOffset === 0) return;
      triggerHapticTap();
      state.dayOffset = 0;
      syncButtonStates();
      loadAndRender(false);
    });

    document.getElementById('btnTomorrow').addEventListener('click', () => {
      if (state.dayOffset === 1) return;
      triggerHapticTap();
      state.dayOffset = 1;
      syncButtonStates();
      loadAndRender(false);
    });

    document.getElementById('btnTotalPrice').addEventListener('click', () => {
      triggerHapticTap();
      state.includeAllCosts = true;
      savePrefs();
      syncButtonStates();
      renderView();
    });

    document.getElementById('btnSpotOnly').addEventListener('click', () => {
      triggerHapticTap();
      state.includeAllCosts = false;
      savePrefs();
      syncButtonStates();
      renderView();
    });

    document.getElementById('btn1820').addEventListener('click', () => {
      triggerHapticTap();
      state.highlight1820 = !state.highlight1820;
      savePrefs();
      syncButtonStates();
      renderView();
    });

    document.getElementById('refreshBtn').addEventListener('click', () => {
      triggerHapticTap();
      loadAndRender(true);
    });

    // Capacitor Build Guide skuffe & kopiering af konfigurationsfiler
    const capacitorGuideDrawer = document.getElementById('capacitorGuideDrawer');
    const toggleCapacitorGuideBtn = document.getElementById('toggleCapacitorGuideBtn');
    const capSnippetFeedback = document.getElementById('capSnippetFeedback');

    toggleCapacitorGuideBtn.addEventListener('click', () => {
      triggerHapticTap();
      const willOpen = capacitorGuideDrawer.classList.contains('hidden');
      capacitorGuideDrawer.classList.toggle('hidden', !willOpen);
      toggleCapacitorGuideBtn.setAttribute('aria-expanded', String(willOpen));
      toggleCapacitorGuideBtn.textContent = willOpen ? 'Skjul opsætning' : 'Vis opsætning';
    });

    function copyPlainText(text) {
      const ta = document.createElement('textarea');
      ta.value = text;
      ta.setAttribute('readonly', '');
      ta.style.position = 'fixed';
      ta.style.opacity = '0';
      document.body.appendChild(ta);
      ta.select();
      let ok = false;
      try {
        ok = document.execCommand('copy');
      } catch (_) {
        ok = false;
      }
      document.body.removeChild(ta);
      return ok;
    }

    document.querySelectorAll('.cap-copy-btn').forEach((btn) => {
      btn.addEventListener('click', () => {
        triggerHapticTap();
        const targetId = btn.getAttribute('data-copy-target');
        const el = targetId ? document.getElementById(targetId) : null;
        if (!el) return;
        const ok = copyPlainText(el.textContent || '');
        capSnippetFeedback.textContent = ok
          ? 'Kopieret til udklipsholderen!'
          : 'Markér og kopiér teksten i feltet ovenfor.';
        capSnippetFeedback.classList.remove('hidden');
        setTimeout(() => capSnippetFeedback.classList.add('hidden'), 2400);
      });
    });

    // Føj til hjemmeskærm-vejledning & native PWA install prompt
    const installGuideDrawer = document.getElementById('installGuideDrawer');
    const toggleInstallGuideBtn = document.getElementById('toggleInstallGuideBtn');
    const nativeInstallBtn = document.getElementById('nativeInstallBtn');
    let deferredInstallPrompt = null;

    toggleInstallGuideBtn.addEventListener('click', () => {
      const willOpen = installGuideDrawer.classList.contains('hidden');
      installGuideDrawer.classList.toggle('hidden', !willOpen);
      toggleInstallGuideBtn.setAttribute('aria-expanded', String(willOpen));
      toggleInstallGuideBtn.textContent = willOpen ? 'Skjul guide' : 'Vis guide';
    });

    window.addEventListener('beforeinstallprompt', (e) => {
      e.preventDefault();
      deferredInstallPrompt = e;
      nativeInstallBtn.classList.remove('hidden');
    });

    nativeInstallBtn.addEventListener('click', async () => {
      if (!deferredInstallPrompt) return;
      deferredInstallPrompt.prompt();
      try {
        await deferredInstallPrompt.userChoice;
      } catch (_) {}
      deferredInstallPrompt = null;
      nativeInstallBtn.classList.add('hidden');
    });

    // Vis / kopiér kode-sektion
    const codeDrawer = document.getElementById('codeDrawer');
    const toggleCodeBtn = document.getElementById('toggleCodeBtn');
    const copyCodeBtn = document.getElementById('copyCodeBtn');
    const copyFeedback = document.getElementById('copyFeedback');
    const sourceCodeBlock = document.getElementById('sourceCodeBlock');

    function getFullHtmlSource() {
      return '<!DOCTYPE html>\n' + document.documentElement.outerHTML;
    }

    toggleCodeBtn.addEventListener('click', () => {
      const willOpen = codeDrawer.classList.contains('hidden');
      if (willOpen) {
        sourceCodeBlock.textContent = getFullHtmlSource();
        codeDrawer.classList.remove('hidden');
        toggleCodeBtn.setAttribute('aria-expanded', 'true');
        toggleCodeBtn.textContent = 'Skjul kode';
      } else {
        codeDrawer.classList.add('hidden');
        toggleCodeBtn.setAttribute('aria-expanded', 'false');
        toggleCodeBtn.textContent = 'Vis kode';
      }
    });

    function showCopyFeedback(msg, isSuccess) {
      copyFeedback.textContent = msg;
      copyFeedback.className = isSuccess
        ? 'mt-2 text-xs font-semibold text-emerald-300'
        : 'mt-2 text-xs font-semibold text-amber-300';
      copyFeedback.classList.remove('hidden');
      setTimeout(() => {
        copyFeedback.classList.add('hidden');
      }, 2600);
    }

    copyCodeBtn.addEventListener('click', () => {
      const fullCode = getFullHtmlSource();
      const ta = document.createElement('textarea');
      ta.value = fullCode;
      ta.setAttribute('readonly', '');
      ta.style.position = 'fixed';
      ta.style.opacity = '0';
      document.body.appendChild(ta);
      ta.select();

      let copied = false;
      try {
        copied = document.execCommand('copy');
      } catch (_) {
        copied = false;
      }
      document.body.removeChild(ta);

      if (copied) {
        showCopyFeedback('HTML-koden er kopieret til udklipsholderen.', true);
      } else {
        sourceCodeBlock.textContent = fullCode;
        codeDrawer.classList.remove('hidden');
        toggleCodeBtn.setAttribute('aria-expanded', 'true');
        toggleCodeBtn.textContent = 'Skjul kode';
        showCopyFeedback('Markér og kopiér koden i feltet nedenfor.', false);
      }
    });

    // Opstart
    if (isCapacitorNative()) {
      const runtimeBadge = document.getElementById('runtimeModeBadge');
      if (runtimeBadge) {
        runtimeBadge.textContent = 'NATIV APP';
        runtimeBadge.className = 'px-1.5 py-0.5 rounded-md text-[10px] font-bold bg-emerald-500/15 text-emerald-300 border border-emerald-500/30';
      }
    }
    initPwaManifestAndIcons();
    syncButtonStates();
    loadAndRender(false);
    setInterval(updateClockLabel, 30000);
  </script>
</body>
</html>
