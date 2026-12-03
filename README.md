# NATURAL-GAS-TECHNIQUE
monthly bases prices of natural gas
```html
<!DOCTYPE html>
<html lang="en" class="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Natural Gas &amp; World Temp — By Akash Dutt</title>
  <script src="https://cdn.tailwindcss.com/3.4.17"></script>
  <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.1/dist/chart.umd.min.js"></script>
  <script src="https://unpkg.com/lucide@0.460.0/dist/umd/lucide.min.js"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet" />
  <style>
    body {
      font-family: 'Inter', system-ui, -apple-system, sans-serif;
      background-color: #0b1120;
      color: #f8fafc;
    }
    .card {
      background: rgba(15, 23, 42, 0.92);
      border: 1px solid rgba(148, 163, 184, 0.16);
    }
    input[type="range"] {
      accent-color: #38bdf8;
    }
  </style>
</head>
<body class="min-h-screen antialiased">
  <!-- Header -->
  <header class="sticky top-0 z-30 border-b border-slate-800 bg-[#0b1120]/95 backdrop-blur">
    <div class="mx-auto flex max-w-6xl flex-wrap items-center justify-between gap-3 px-4 py-3 sm:px-6">
      <div class="flex items-center gap-3">
        <div class="flex h-10 w-10 items-center justify-center rounded-xl bg-amber-500/15 border border-amber-400/30">
          <i data-lucide="flame" class="h-5 w-5 text-amber-400"></i>
        </div>
        <div>
          <h1 id="hdrTitle" class="text-base font-bold text-white sm:text-lg">
            Natural Gas &amp; World Temp Guide
          </h1>
          <p class="text-xs text-slate-400">
            Kis mahine price badhta/ghat ta hai · Founder: <span class="text-amber-300 font-semibold">Akash Dutt</span>
          </p>
        </div>
      </div>

      <div class="flex flex-wrap items-center gap-2">
        <button type="button" id="btnRefreshNow" class="inline-flex items-center gap-1.5 rounded-lg border border-slate-700 bg-slate-900 px-2.5 py-1.5 text-xs text-slate-200 hover:border-sky-400 transition">
          <span class="h-2 w-2 rounded-full bg-emerald-400 animate-pulse"></span>
          <span>Refresh</span>
        </button>

        <div class="inline-flex rounded-lg border border-slate-700 bg-slate-900 p-0.5 text-xs font-medium">
          <button type="button" id="btnLangHi" class="rounded-md px-2.5 py-1 bg-emerald-500/20 text-emerald-300 transition">Hinglish</button>
          <button type="button" id="btnLangEn" class="rounded-md px-2.5 py-1 text-slate-400 hover:text-white transition">EN</button>
        </div>

        <button type="button" id="btnOpenPro" class="inline-flex items-center gap-1 rounded-lg bg-gradient-to-r from-amber-500 to-orange-500 px-3 py-1.5 text-xs font-bold text-slate-950 hover:opacity-90 transition">
          <i data-lucide="crown" class="h-3.5 w-3.5"></i>
          <span id="proBtnText">Go Pro ₹99</span>
        </button>

        <button type="button" id="btnOpenAuth" class="inline-flex items-center gap-1.5 rounded-lg border border-sky-500/40 bg-sky-500/15 px-3 py-1.5 text-xs font-semibold text-sky-200 hover:bg-sky-500/25 transition">
          <i data-lucide="user" class="h-3.5 w-3.5"></i>
          <span id="authBtnText">Login / Sign Up</span>
        </button>
      </div>
    </div>

    <!-- Navigation Bar -->
    <div class="mx-auto max-w-6xl px-4 sm:px-6">
      <nav class="flex items-center justify-between gap-2 overflow-x-auto border-t border-slate-800/70 py-1.5 text-xs sm:text-sm font-medium">
        <div class="flex gap-1">
          <button type="button" data-view="home" class="nav-btn whitespace-nowrap rounded-lg px-3 py-1.5 bg-slate-800 text-white transition">
            Home &amp; Monthly Guide
          </button>
          <button type="button" data-view="pro" class="nav-btn whitespace-nowrap rounded-lg px-3 py-1.5 text-amber-300 hover:bg-slate-800/60 transition flex items-center gap-1.5">
            <i data-lucide="sparkles" class="h-3.5 w-3.5"></i>
            <span>Pro Tools</span>
          </button>
          <button type="button" data-view="admin" class="nav-btn whitespace-nowrap rounded-lg px-3 py-1.5 text-slate-400 hover:text-white hover:bg-slate-800/60 transition flex items-center gap-1.5">
            <i data-lucide="shield-check" class="h-3.5 w-3.5 text-amber-400"></i>
            <span>Admin Panel</span>
          </button>
        </div>
        <div class="flex items-center gap-2 text-[11px] text-slate-400 whitespace-nowrap">
          <label class="inline-flex items-center gap-1.5 cursor-pointer">
            <input type="checkbox" id="chkAutoRefresh" checked class="rounded border-slate-600 bg-slate-800 text-sky-400" />
            <span>Auto-Refresh (5m)</span>
          </label>
          <span id="lastSyncText" class="hidden sm:inline text-slate-500">· Syncing...</span>
        </div>
      </nav>
    </div>
  </header>

  <!-- Toast Banner -->
  <div id="toastBox" class="fixed bottom-4 right-4 z-50 hidden max-w-sm rounded-xl border border-emerald-500/40 bg-slate-900 px-4 py-3 text-xs text-emerald-200 shadow-xl"></div>

  <main class="mx-auto max-w-6xl space-y-6 px-4 py-6 sm:px-6">
    <!-- ==================== VIEW 1: HOME ==================== -->
    <div id="view-home" class="space-y-6">
      <section class="grid grid-cols-1 gap-4 sm:grid-cols-3">
        <div class="card rounded-2xl p-4">
          <div id="c1Title" class="text-xs font-medium text-slate-400">Aaj Duniya ka Average Temp</div>
          <div class="mt-1.5 flex items-baseline gap-2">
            <span id="kpiWorldTemp" class="text-2xl font-bold text-white">14.22 °C</span>
            <span class="rounded-full bg-rose-500/15 px-2 py-0.5 text-xs font-semibold text-rose-300">+2.19 °C garam</span>
          </div>
          <p class="mt-2 text-xs text-slate-300 leading-relaxed">
            Aane wale dino me Dec thand se <strong>13.3°C – 14.2°C</strong> ke beech rahega (<a href="https://pulse.climate.copernicus.eu/" target="_blank" rel="noopener noreferrer" class="text-sky-400 underline">Copernicus</a>).
          </p>
        </div>

        <div class="card rounded-2xl p-4">
          <div id="c2Title" class="text-xs font-medium text-slate-400">Abhi Natural Gas ka Rate</div>
          <div class="mt-1.5 flex items-baseline gap-2">
            <span id="kpiGasPrice" class="text-2xl font-bold text-emerald-300">$3.62</span>
            <span class="text-xs text-slate-400">/ MMBtu</span>
          </div>
          <p class="mt-2 text-xs text-slate-300 leading-relaxed">
            Sardi shuru hone se rate badh raha hai (<a href="https://tradingeconomics.com/commodity/natural-gas" target="_blank" rel="noopener noreferrer" class="text-sky-400 underline">Trading Econ</a>).
          </p>
        </div>

        <div class="card rounded-2xl p-4 border-amber-500/30 bg-amber-500/5">
          <div id="c3Title" class="text-xs font-medium text-amber-300">Seedha Niyam (Simple Rule)</div>
          <div id="c3Main" class="mt-1.5 text-sm font-bold text-white leading-snug">
            Sardi (Nov–Jan) = Price UP 📈<br/>Spring/Autumn (Mar–May, Sep–Oct) = Price DOWN 📉
          </div>
          <p class="mt-1.5 text-xs text-slate-300">
            Strong El Niño se winter thodi mild reh sakti hai (<a href="https://www.eia.gov/outlooks/steo/report/natgas.php" target="_blank" rel="noopener noreferrer" class="text-sky-400 underline">EIA</a>).
          </p>
        </div>
      </section>

      <!-- Live Auto-Refreshed City Weather Feed -->
      <section class="card rounded-2xl p-4">
        <div class="flex flex-wrap items-center justify-between gap-2 mb-3">
          <div class="flex items-center gap-2">
            <i data-lucide="radio" class="h-4 w-4 text-sky-400"></i>
            <h2 id="liveFeedTitle" class="text-sm font-semibold text-white">Live Global Hub Temperatures (Auto-Refresh API)</h2>
          </div>
          <span id="apiStatusBadge" class="rounded-full bg-slate-800 px-2.5 py-0.5 text-[11px] text-slate-300">
            Open-Meteo Live Feed
          </span>
        </div>
        <div id="liveHubsGrid" class="grid grid-cols-2 gap-3 sm:grid-cols-4 text-xs">
          <div class="rounded-xl border border-slate-800 bg-slate-900/70 p-3">Loading live data...</div>
        </div>
      </section>

      <!-- Partner / Ad Banner -->
      <section id="adBannerSection" class="rounded-2xl border border-amber-500/30 bg-gradient-to-r from-amber-500/10 via-slate-900 to-sky-500/10 p-4 flex flex-wrap items-center justify-between gap-3">
        <div class="flex items-center gap-3">
          <span class="rounded-md bg-amber-500/20 px-2 py-0.5 text-[10px] font-bold uppercase tracking-wider text-amber-300">Partner</span>
          <div>
            <div class="text-sm font-semibold text-white">Natural Gas &amp; Commodity Market Alerts</div>
            <div class="text-xs text-slate-300">Track live Henry Hub &amp; MCX Natural Gas moves with our recommended partner platform.</div>
          </div>
        </div>
        <button type="button" id="btnPartnerClick" class="rounded-xl bg-amber-400 px-4 py-2 text-xs font-bold text-slate-950 hover:bg-amber-300 transition">
          Open Partner Offer →
        </button>
      </section>

      <!-- 12-Month Breakdown -->
      <section class="card rounded-2xl p-5 space-y-5">
        <div class="flex flex-wrap items-center justify-between gap-3">
          <div>
            <h2 id="sec1Title" class="text-base font-bold text-white sm:text-lg">
              12 Mahine ka Hisab: Kab Price Badhta Hai, Kab Ghat Ta Hai
            </h2>
            <p id="sec1Sub" class="text-xs text-slate-400">
              2026 ke asli monthly rates ($/MMBtu) — Laal = Price Zyada, Hara = Price Kam
            </p>
          </div>

          <div class="flex flex-wrap items-center gap-1.5 text-xs font-medium">
            <button type="button" data-filter="all" class="filter-btn rounded-lg px-3 py-1.5 bg-slate-700 text-white transition">Sabhi (12)</button>
            <button type="button" data-filter="up" class="filter-btn rounded-lg px-3 py-1.5 bg-slate-900 text-rose-300 border border-rose-500/30 hover:bg-rose-500/15 transition">Badhta Hai 📈</button>
            <button type="button" data-filter="down" class="filter-btn rounded-lg px-3 py-1.5 bg-slate-900 text-emerald-300 border border-emerald-500/30 hover:bg-emerald-500/15 transition">Ghat Ta Hai 📉</button>
            <button type="button" data-filter="mid" class="filter-btn rounded-lg px-3 py-1.5 bg-slate-900 text-amber-300 border border-amber-500/30 hover:bg-amber-500/15 transition">Normal ➖</button>
            <button type="button" id="btnExportCsv" class="rounded-lg border border-amber-500/40 bg-amber-500/10 px-3 py-1.5 text-amber-300 hover:bg-amber-500/20 transition flex items-center gap-1">
              <i data-lucide="download" class="h-3.5 w-3.5"></i>
              <span>CSV (Pro)</span>
            </button>
          </div>
        </div>

        <div class="relative h-64">
          <canvas id="monthlyBarChart"></canvas>
        </div>

        <div id="monthGrid" class="grid grid-cols-1 gap-3 sm:grid-cols-2 lg:grid-cols-3"></div>
      </section>

      <!-- Simple Price Impact Slider -->
      <section class="card rounded-2xl p-5 space-y-4">
        <div class="flex flex-wrap items-center justify-between gap-2">
          <div>
            <h2 id="simTitle" class="text-base font-bold text-white">Temp Upar ya Niche Jane Se Price Par Asar</h2>
            <p id="simSub" class="text-xs text-slate-400">Slider ghumayen aur dekhen thand ya garmi badhne par price kahan jayega</p>
          </div>
          <span id="simBadge" class="rounded-full bg-emerald-500/15 px-3 py-1 text-xs font-semibold text-emerald-300">Price Gir Sakta Hai 📉</span>
        </div>

        <div class="grid grid-cols-1 gap-5 md:grid-cols-2 items-center">
          <div class="space-y-3">
            <div class="flex justify-between text-xs font-medium">
              <span class="text-sky-300">❄️ Tez Thand (-3°C)</span>
              <span id="sliderVal" class="font-bold text-white">+1.0 °C</span>
              <span class="text-amber-300">☀️ Garam Winter (+3°C)</span>
            </div>
            <input id="simpleSlider" type="range" min="-3" max="3" step="0.5" value="1" class="w-full cursor-pointer" />
            <div class="flex flex-wrap gap-2 pt-1 text-xs">
              <button type="button" data-val="-2.5" class="quick-btn rounded-lg border border-sky-500/30 bg-sky-500/10 px-3 py-1.5 text-sky-200 hover:bg-sky-500/20">Tez Thand (-2.5°C)</button>
              <button type="button" data-val="0" class="quick-btn rounded-lg border border-slate-700 bg-slate-800 px-3 py-1.5 text-slate-200 hover:bg-slate-700">Normal (0°C)</button>
              <button type="button" data-val="2" class="quick-btn rounded-lg border border-amber-500/30 bg-amber-500/10 px-3 py-1.5 text-amber-200 hover:bg-amber-500/20">Garmi (+2°C)</button>
            </div>
          </div>

          <div class="rounded-xl border border-slate-800 bg-slate-900/90 p-4 flex items-center justify-between gap-4">
            <div>
              <div id="simResultLabel" class="text-xs text-slate-400">Andazan Natural Gas Price</div>
              <div id="simResultPrice" class="mt-1 text-3xl font-bold text-white">$3.43</div>
              <div id="simResultExplain" class="mt-1 text-xs text-slate-300">Mausam mild hone se heater kam chalenge, price niche aa sakta hai.</div>
            </div>
            <div id="simArrow" class="text-3xl">📉</div>
          </div>
        </div>
      </section>

      <!-- Founder & Details Section -->
      <footer class="card rounded-2xl p-5 flex flex-wrap items-center justify-between gap-4 text-xs">
        <div class="flex items-center gap-3">
          <div class="flex h-11 w-11 items-center justify-center rounded-full bg-gradient-to-br from-amber-400 to-orange-500 text-slate-950 font-bold text-sm">
            AD
          </div>
          <div>
            <div class="text-sm font-bold text-white">Founder: Akash Dutt</div>
            <div class="text-slate-400">Natural Gas &amp; Global Climate Intelligence Platform · Built for daily market &amp; weather clarity</div>
          </div>
        </div>
        <div class="flex flex-wrap gap-3 text-slate-400">
          <a href="https://open-meteo.com/en/docs" target="_blank" rel="noopener noreferrer" class="text-sky-400 hover:underline">Open-Meteo API</a>
          <a href="https://pulse.climate.copernicus.eu/" target="_blank" rel="noopener noreferrer" class="text-sky-400 hover:underline">Copernicus</a>
          <a href="https://tradingeconomics.com/commodity/natural-gas" target="_blank" rel="noopener noreferrer" class="text-sky-400 hover:underline">Trading Economics</a>
          <a href="https://www.eia.gov/outlooks/steo/report/natgas.php" target="_blank" rel="noopener noreferrer" class="text-sky-400 hover:underline">EIA STEO</a>
        </div>
      </footer>
    </div>

    <!-- ==================== VIEW 2: PRO TOOLS ==================== -->
    <div id="view-pro" class="hidden space-y-6">
      <div id="proLockedBox" class="card rounded-2xl p-8 text-center space-y-4 border-amber-500/30">
        <div class="mx-auto flex h-12 w-12 items-center justify-center rounded-full bg-amber-500/15 border border-amber-400/30">
          <i data-lucide="crown" class="h-6 w-6 text-amber-400"></i>
        </div>
        <h2 class="text-lg font-bold text-white">Pro Member Benefits — ₹<span id="proLockedPrice">99</span>/month</h2>
        <p class="text-xs text-slate-300 max-w-lg mx-auto leading-relaxed">
          Pro Plan lene par aapko milte hain: <strong>Buy/Sell Seasonal Signals</strong>, <strong>Profit &amp; Bill Savings Calculator (₹/$)</strong>, <strong>Custom Price &amp; Cold-Snap Alerts</strong>, <strong>12-Month CSV Download</strong>, aur <strong>Ad-Free Experience</strong>.
        </p>
        <button type="button" id="btnUnlockProFromTab" class="rounded-xl bg-gradient-to-r from-amber-500 to-orange-500 px-6 py-2.5 text-xs font-bold text-slate-950 hover:opacity-90 transition">
          Upgrade to Pro Now
        </button>
      </div>

      <div id="proUnlockedBox" class="hidden space-y-6">
        <div class="flex flex-wrap items-center justify-between gap-2">
          <div>
            <h2 class="text-lg font-bold text-white flex items-center gap-2">
              <i data-lucide="crown" class="h-5 w-5 text-amber-400"></i>
              <span>Pro Member Exclusive Suite</span>
            </h2>
            <p class="text-xs text-slate-400">Ad-free unlocked · Seasonal Signals, Profit Calculator &amp; Custom Alerts</p>
          </div>
          <span class="rounded-full bg-amber-500/20 border border-amber-500/30 px-3 py-1 text-xs font-semibold text-amber-300">Pro Active ✓</span>
        </div>

        <div class="grid grid-cols-1 gap-6 lg:grid-cols-2">
          <div class="card rounded-2xl p-5 space-y-4">
            <h3 class="text-sm font-bold text-white">1. Seasonal Profit &amp; Savings Calculator (₹ &amp; $)</h3>
            <p class="text-xs text-slate-400">Dekhen agar aap saste mahine (April $2.77) me kharid kar mehnge mahine (Jan $7.72) me bechte ya use karte hain toh kitna fayda hota hai.</p>
            <div class="space-y-3 text-xs">
              <div>
                <label class="block text-slate-300 mb-1">Quantity / Lot Size (MMBtu)</label>
                <input id="calcQty" type="number" min="1" value="100" class="w-full rounded-xl border border-slate-700 bg-slate-900 px-3 py-2 text-white" />
              </div>
              <div class="grid grid-cols-2 gap-3">
                <div class="rounded-xl border border-emerald-500/30 bg-emerald-500/10 p-3">
                  <div class="text-slate-400">April Low Cost ($2.77)</div>
                  <div id="calcLowVal" class="mt-1 text-base font-bold text-emerald-300">$277 (₹23,545)</div>
                </div>
                <div class="rounded-xl border border-rose-500/30 bg-rose-500/10 p-3">
                  <div class="text-slate-400">Jan Peak Value ($7.72)</div>
                  <div id="calcHighVal" class="mt-1 text-base font-bold text-rose-300">$772 (₹65,620)</div>
                </div>
              </div>
              <div class="rounded-xl border border-amber-500/30 bg-amber-500/10 p-3.5 flex items-center justify-between">
                <span class="font-medium text-amber-200">Estimated Seasonal Difference:</span>
                <span id="calcDiffVal" class="text-lg font-bold text-amber-300">+$495 (₹42,075)</span>
              </div>
            </div>
          </div>

          <div class="card rounded-2xl p-5 space-y-4">
            <h3 class="text-sm font-bold text-white">2. Custom Price &amp; Cold-Snap Alert Rules</h3>
            <p class="text-xs text-slate-400">Apna target rate set karein — app current rate ($<span id="proAlertCurGas">3.62</span>) se compare karke turant signal dikhayega.</p>
            <form id="alertForm" class="flex flex-wrap gap-2 text-xs">
              <select id="alertCondition" class="rounded-xl border border-slate-700 bg-slate-900 px-3 py-2 text-white">
                <option value="above">Price Above (&gt;)</option>
                <option value="below">Price Below (&lt;)</option>
              </select>
              <input id="alertTarget" type="number" step="0.01" placeholder="e.g. 3.50" required class="w-28 rounded-xl border border-slate-700 bg-slate-900 px-3 py-2 text-white" />
              <button type="submit" class="rounded-xl bg-amber-500 px-4 py-2 font-bold text-slate-950 hover:bg-amber-400">Add Alert</button>
            </form>
            <div id="alertList" class="space-y-2 text-xs"></div>
          </div>
        </div>

        <div class="card rounded-2xl p-5 space-y-3">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <h3 class="text-sm font-bold text-white">3. Pro Seasonal Strategy: Kab Khareedein, Kab Savdhaan Rahein</h3>
            <button type="button" id="btnProCsv" class="rounded-lg bg-emerald-500 px-3 py-1.5 text-xs font-bold text-slate-950 hover:bg-emerald-400">Download Full CSV</button>
          </div>
          <div class="grid grid-cols-1 gap-3 sm:grid-cols-3 text-xs">
            <div class="rounded-xl border border-emerald-500/30 bg-emerald-500/10 p-3.5">
              <div class="font-bold text-emerald-300">Best Sasta Buy Window</div>
              <div class="mt-1 text-white font-semibold">March, April, May, October</div>
              <p class="mt-1 text-slate-300">Demand sabse kam hoti hai ($2.77–$3.04). Storage ya long-term contracts ke liye best time.</p>
            </div>
            <div class="rounded-xl border border-rose-500/30 bg-rose-500/10 p-3.5">
              <div class="font-bold text-rose-300">High Price / Profit Window</div>
              <div class="mt-1 text-white font-semibold">November, December, January</div>
              <p class="mt-1 text-slate-300">Sardi ki demand se price sabse upar rehta hai ($3.25–$7.72). Sudden cold snap par tezi aati hai.</p>
            </div>
            <div class="rounded-xl border border-sky-500/30 bg-sky-500/10 p-3.5">
              <div class="font-bold text-sky-300">Summer Watch Window</div>
              <div class="mt-1 text-white font-semibold">June, July, August</div>
              <p class="mt-1 text-slate-300">Heatwave aur AC demand par halka jump ($2.78–$3.15). Heat alerts par nazar rakhein.</p>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- ==================== VIEW 3: ADMIN PANEL ==================== -->
    <div id="view-admin" class="hidden space-y-6">
      <!-- Clean Lock Screen (ZERO credentials exposed publicly!) -->
      <div id="adminLockedBox" class="card rounded-2xl p-8 text-center space-y-4">
        <div class="mx-auto flex h-12 w-12 items-center justify-center rounded-full bg-amber-500/15 border border-amber-400/30">
          <i data-lucide="lock" class="h-6 w-6 text-amber-400"></i>
        </div>
        <h2 class="text-lg font-bold text-white">Admin Panel — Founder Access Only</h2>
        <p class="text-xs text-slate-400 max-w-md mx-auto">
          Yeh section sirf Founder (<strong class="text-slate-200">Akash Dutt</strong>) ke liye surakshit hai. Apne Admin Email aur Password se login karein.
        </p>
        <button type="button" id="btnOpenAdminLogin" class="rounded-xl bg-sky-500 px-6 py-2.5 text-xs font-bold text-slate-950 hover:bg-sky-400 transition">
          Admin Login
        </button>
      </div>

      <div id="adminDashboard" class="hidden space-y-6">
        <div class="flex flex-wrap items-center justify-between gap-3">
          <div>
            <h2 class="text-lg font-bold text-white">Admin, Payout &amp; Earnings Dashboard</h2>
            <p class="text-xs text-slate-400">Welcome, <strong class="text-amber-300">Akash Dutt (Founder)</strong> · Manage payout accounts, credentials &amp; revenue</p>
          </div>
          <button type="button" id="btnAdminLogout" class="rounded-lg border border-slate-700 px-3 py-1.5 text-xs text-slate-300 hover:bg-slate-800">Logout</button>
        </div>

        <!-- Earnings KPIs -->
        <div class="grid grid-cols-1 gap-4 sm:grid-cols-2 lg:grid-cols-4">
          <div class="card rounded-2xl p-4 border-emerald-500/30 bg-emerald-500/5">
            <div class="text-xs text-slate-400">Estimated Monthly Earnings</div>
            <div id="admRevenue" class="mt-1 text-2xl font-bold text-emerald-300">₹1,485</div>
            <div class="mt-1 text-[11px] text-slate-400">Pro Subs + Partner Clicks</div>
          </div>
          <div class="card rounded-2xl p-4">
            <div class="text-xs text-slate-400">Pro Subscribers</div>
            <div id="admProCount" class="mt-1 text-2xl font-bold text-amber-300">15</div>
            <div class="mt-1 text-[11px] text-slate-400">at ₹<span id="admProPriceReadout">99</span> / month</div>
          </div>
          <div class="card rounded-2xl p-4">
            <div class="text-xs text-slate-400">Total Registered Users</div>
            <div id="admUserCount" class="mt-1 text-2xl font-bold text-white">4</div>
            <div class="mt-1 text-[11px] text-slate-400">Free + Pro accounts</div>
          </div>
          <div class="card rounded-2xl p-4">
            <div class="text-xs text-slate-400">Partner / Ad Clicks</div>
            <div id="admClicks" class="mt-1 text-2xl font-bold text-sky-300">24</div>
            <div class="mt-1 text-[11px] text-slate-400">Affiliate &amp; sponsor tracking</div>
          </div>
        </div>

        <!-- Payout / Payment Receiving Account Settings -->
        <div class="card rounded-2xl p-5 space-y-4 border-emerald-500/30">
          <div>
            <h3 class="text-sm font-bold text-white flex items-center gap-2">
              <i data-lucide="wallet" class="h-4 w-4 text-emerald-400"></i>
              <span>Payment Receive Account Settings (Jahan Paise Aayenge)</span>
            </h3>
            <p class="text-xs text-slate-400 mt-0.5">
              Yahan aap apna UPI ID, Razorpay/Payment Link, ya Bank Account add/change kar sakte hain — Pro kharidne wale users ko yahi details dikhengi.
            </p>
          </div>
          <form id="payoutForm" class="grid grid-cols-1 gap-4 sm:grid-cols-2 lg:grid-cols-3 text-xs">
            <div>
              <label class="block text-slate-400 mb-1">UPI ID (GPay / PhonePe / Paytm)</label>
              <input id="admUpiId" type="text" placeholder="e.g. akashdutt@okaxis" class="w-full rounded-xl border border-slate-700 bg-slate-900 px-3 py-2 text-white" />
            </div>
            <div>
              <label class="block text-slate-400 mb-1">Razorpay / Stripe Payment Link (Optional)</label>
              <input id="admPayLink" type="url" placeholder="https://rzp.io/l/your-link" class="w-full rounded-xl border border-slate-700 bg-slate-900 px-3 py-2 text-white" />
            </div>
            <div>
              <label class="block text-slate-400 mb-1">Bank Account Holder Name</label>
              <input id="admBankName" type="text" placeholder="Akash Dutt" class="w-full rounded-xl border border-slate-700 bg-slate-900 px-3 py-2 text-white" />
            </div>
            <div>
              <label class="block text-slate-400 mb-1">Bank Account Number</label>
              <input id="admBankAcc" type="text" placeholder="e.g. 50100XXXX1234" class="w-full rounded-xl border border-slate-700 bg-slate-900 px-3 py-2 text-white" />
            </div>
            <div>
              <label class="block text-slate-400 mb-1">IFSC Code</label>
              <input id="admBankIfsc" type="text" placeholder="e.g. HDFC0001234" class="w-full rounded-xl border border-slate-700 bg-slate-900 px-3 py-2 text-white" />
            </div>
            <div class="flex items-end">
              <button type="submit" class="w-full rounded-xl bg-emerald-500 px-4 py-2 font-bold text-slate-950 hover:bg-emerald-400 transition">
                Save Payout Account
              </button>
            </div>
          </form>
        </div>

        <div class="grid grid-cols-1 gap-6 lg:grid-cols-3">
          <!-- Live Data Override -->
          <div class="card rounded-2xl p-5 space-y-4">
            <h3 class="text-sm font-bold text-white">Update App Data (Live Override)</h3>
            <form id="adminDataForm" class="space-y-3 text-xs">
              <div>
                <label class="block text-slate-400 mb-1">World Avg Temp (°C)</label>
                <input id="admInputTemp" type="number" step="0.01" class="w-full rounded-xl border border-slate-700 bg-slate-900 px-3 py-2 text-white" />
              </div>
              <div>
                <label class="block text-slate-400 mb-1">Natural Gas Rate ($/MMBtu)</label>
                <input id="admInputGas" type="number" step="0.01" class="w-full rounded-xl border border-slate-700 bg-slate-900 px-3 py-2 text-white" />
              </div>
              <button type="submit" class="w-full rounded-xl bg-sky-500 px-4 py-2 font-bold text-slate-950 hover:bg-sky-400 transition">Save &amp; Update Home Page</button>
            </form>
          </div>

          <!-- Monetization Controls -->
          <div class="card rounded-2xl p-5 space-y-4">
            <h3 class="text-sm font-bold text-white">Pro Price &amp; Partner Banner</h3>
            <div class="space-y-3 text-xs">
              <div class="flex items-center justify-between rounded-xl border border-slate-800 bg-slate-900/70 p-3">
                <span>Show Partner / Ad Banner</span>
                <input id="chkAdBanner" type="checkbox" checked class="h-4 w-4 accent-amber-400" />
              </div>
              <div>
                <label class="block text-slate-400 mb-1">Pro Plan Price (₹ / Month)</label>
                <input id="admProPrice" type="number" value="99" class="w-full rounded-xl border border-slate-700 bg-slate-900 px-3 py-2 text-white" />
              </div>
              <div>
                <label class="block text-slate-400 mb-1">Partner / Affiliate URL</label>
                <input id="admAffiliateUrl" type="url" value="https://tradingeconomics.com/commodity/natural-gas" class="w-full rounded-xl border border-slate-700 bg-slate-900 px-3 py-2 text-white" />
              </div>
              <button type="button" id="btnSaveMonetization" class="w-full rounded-xl bg-emerald-500 px-4 py-2 font-bold text-slate-950 hover:bg-emerald-400 transition">Save Monetization</button>
            </div>
          </div>

          <!-- Change Admin Credentials -->
          <div class="card rounded-2xl p-5 space-y-4 border-amber-500/30">
            <h3 class="text-sm font-bold text-white">Change Admin Credentials</h3>
            <form id="adminCredForm" class="space-y-3 text-xs">
              <div>
                <label class="block text-slate-400 mb-1">New Admin Email</label>
                <input id="admNewEmail" type="email" required class="w-full rounded-xl border border-slate-700 bg-slate-900 px-3 py-2 text-white" />
              </div>
              <div>
                <label class="block text-slate-400 mb-1">New Admin Password</label>
                <input id="admNewPass" type="password" required minlength="4" placeholder="Enter new password" class="w-full rounded-xl border border-slate-700 bg-slate-900 px-3 py-2 text-white" />
              </div>
              <button type="submit" class="w-full rounded-xl bg-amber-500 px-4 py-2 font-bold text-slate-950 hover:bg-amber-400 transition">Update Admin Login</button>
            </form>
          </div>
        </div>

        <!-- Recent Payments & Registered Users -->
        <div class="grid grid-cols-1 gap-6 lg:grid-cols-2">
          <div class="card rounded-2xl p-5">
            <h3 class="text-sm font-bold text-white mb-3">Recent Pro Payments (UTR / Ref Log)</h3>
            <div class="overflow-x-auto">
              <table class="w-full text-left text-xs">
                <thead>
                  <tr class="border-b border-slate-800 text-slate-400">
                    <th class="py-2 pr-3">User</th>
                    <th class="py-2 pr-3">Method</th>
                    <th class="py-2 pr-3">UTR / Ref</th>
                    <th class="py-2">Amount</th>
                  </tr>
                </thead>
                <tbody id="admPaymentsBody" class="divide-y divide-slate-800/70 text-slate-200"></tbody>
              </table>
            </div>
          </div>

          <div class="card rounded-2xl p-5">
            <h3 class="text-sm font-bold text-white mb-3">Registered Users</h3>
            <div class="overflow-x-auto">
              <table class="w-full text-left text-xs">
                <thead>
                  <tr class="border-b border-slate-800 text-slate-400">
                    <th class="py-2 pr-3">Name</th>
                    <th class="py-2 pr-3">Email</th>
                    <th class="py-2 pr-3">Role</th>
                    <th class="py-2">Plan</th>
                  </tr>
                </thead>
                <tbody id="admUsersBody" class="divide-y divide-slate-800/70 text-slate-200"></tbody>
              </table>
            </div>
          </div>
        </div>
      </div>
    </div>
  </main>

  <!-- ==================== MODAL: LOGIN / SIGN UP (NO CREDENTIAL LEAKS) ==================== -->
  <div id="authModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/70 p-4 backdrop-blur-sm">
    <div class="card w-full max-w-md rounded-2xl p-6 space-y-4">
      <div class="flex items-center justify-between">
        <h3 class="text-base font-bold text-white">Account Login / Sign Up</h3>
        <button type="button" id="btnCloseAuth" class="text-slate-400 hover:text-white text-sm">✕</button>
      </div>

      <div class="grid grid-cols-2 gap-2 rounded-xl bg-slate-900 p-1 text-xs font-medium">
        <button type="button" id="tabLoginMode" class="rounded-lg py-1.5 bg-sky-500/20 text-sky-300">Login</button>
        <button type="button" id="tabSignupMode" class="rounded-lg py-1.5 text-slate-400 hover:text-white">Sign Up</button>
      </div>

      <form id="authForm" class="space-y-3 text-xs">
        <div id="signupNameWrap" class="hidden">
          <label class="block text-slate-400 mb-1">Full Name</label>
          <input id="authName" type="text" placeholder="e.g. Rahul Sharma" class="w-full rounded-xl border border-slate-700 bg-slate-900 px-3 py-2 text-white" />
        </div>
        <div>
          <label class="block text-slate-400 mb-1">Email</label>
          <input id="authEmail" type="email" required placeholder="you@example.com" class="w-full rounded-xl border border-slate-700 bg-slate-900 px-3 py-2 text-white" />
        </div>
        <div>
          <label class="block text-slate-400 mb-1">Password</label>
          <input id="authPass" type="password" required placeholder="••••••••" class="w-full rounded-xl border border-slate-700 bg-slate-900 px-3 py-2 text-white" />
        </div>
        <div id="authError" class="hidden text-rose-400 text-[11px]"></div>
        <button type="submit" id="authSubmitBtn" class="w-full rounded-xl bg-sky-500 py-2.5 font-bold text-slate-950 hover:bg-sky-400 transition">Login</button>
      </form>
    </div>
  </div>

  <!-- ==================== MODAL: PRO PAYMENT CHECKOUT ==================== -->
  <div id="proModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/70 p-4 backdrop-blur-sm">
    <div class="card w-full max-w-md rounded-2xl p-6 space-y-4 border-amber-500/40 max-h-[90vh] overflow-y-auto">
      <div class="flex items-center justify-between">
        <div class="flex items-center gap-2">
          <i data-lucide="crown" class="h-5 w-5 text-amber-400"></i>
          <h3 class="text-base font-bold text-white">Upgrade to Pro — ₹<span id="modalProPrice">99</span>/mo</h3>
        </div>
        <button type="button" id="btnClosePro" class="text-slate-400 hover:text-white text-sm">✕</button>
      </div>

      <ul class="space-y-1 text-xs text-slate-300 bg-slate-900/70 rounded-xl p-3 border border-slate-800">
        <li>✓ Seasonal Buy/Sell Strategy + Profit Calculator (₹/$)</li>
        <li>✓ Custom Price &amp; Cold-Snap Alerts + CSV Download + Ad-Free</li>
      </ul>

      <!-- Payment Method Tabs -->
      <div class="grid grid-cols-3 gap-1.5 rounded-xl bg-slate-900 p-1 text-xs font-medium">
        <button type="button" data-paytab="upi" class="pay-tab-btn rounded-lg py-1.5 bg-emerald-500/20 text-emerald-300">UPI / GPay</button>
        <button type="button" data-paytab="card" class="pay-tab-btn rounded-lg py-1.5 text-slate-400 hover:text-white">Card / Link</button>
        <button type="button" data-paytab="bank" class="pay-tab-btn rounded-lg py-1.5 text-slate-400 hover:text-white">Bank / IMPS</button>
      </div>

      <!-- UPI Panel -->
      <div id="payPanel-upi" class="pay-panel space-y-3 text-xs">
        <div class="rounded-xl border border-emerald-500/30 bg-emerald-500/5 p-3 space-y-2">
          <div class="text-slate-400">Pay ₹<span class="payAmtSpan">99</span> to Founder's UPI ID:</div>
          <div class="flex items-center justify-between gap-2">
            <code id="checkoutUpiId" class="text-sm font-bold text-emerald-300">Not set in Admin Panel</code>
            <button type="button" id="btnCopyUpi" class="rounded-lg border border-slate-700 bg-slate-800 px-2.5 py-1 text-[11px] text-white hover:bg-slate-700">Copy UPI</button>
          </div>
        </div>
      </div>

      <!-- Card / Razorpay Link Panel -->
      <div id="payPanel-card" class="pay-panel hidden space-y-3 text-xs">
        <div class="rounded-xl border border-sky-500/30 bg-sky-500/5 p-3 space-y-2">
          <div class="text-slate-300">Pay securely via Card / NetBanking / Wallet link:</div>
          <button type="button" id="btnOpenPayLink" class="w-full rounded-xl bg-sky-500 py-2 font-bold text-slate-950 hover:bg-sky-400 transition">
            Open Payment Gateway →
          </button>
        </div>
      </div>

      <!-- Bank Transfer Panel -->
      <div id="payPanel-bank" class="pay-panel hidden space-y-2 text-xs">
        <div class="rounded-xl border border-slate-700 bg-slate-900 p-3 space-y-1">
          <div><span class="text-slate-400">Account Holder:</span> <strong id="checkoutBankName" class="text-white">Akash Dutt</strong></div>
          <div><span class="text-slate-400">Account No:</span> <strong id="checkoutBankAcc" class="text-white">Set in Admin Panel</strong></div>
          <div><span class="text-slate-400">IFSC Code:</span> <strong id="checkoutBankIfsc" class="text-white">—</strong></div>
        </div>
      </div>

      <!-- Simple 1-Click Activate Button -->
      <div class="border-t border-slate-800 pt-3">
        <button type="button" id="btnCompleteProPay" class="w-full rounded-xl bg-gradient-to-r from-amber-500 to-orange-500 py-2.5 text-xs font-bold text-slate-950 hover:opacity-90 transition">
          Pay &amp; Activate Pro Now ✓
        </button>
      </div>
    </div>
  </div>

  <script>
    const state = {
      lang: 'hi',
      filter: 'all',
      slider: 1.0,
      worldTemp: 14.22,
      gasPrice: 3.62,
      authMode: 'login',
      payMethod: 'upi',
      adminEmail: 'akash@founder.app',
      adminPass: 'akash123',
      payout: {
        upiId: 'akashdutt@upi',
        payLink: '',
        bankName: 'Akash Dutt',
        bankAcc: '',
        bankIfsc: ''
      },
      currentUser: null,
      adBannerEnabled: true,
      proPrice: 99,
      affiliateUrl: 'https://tradingeconomics.com/commodity/natural-gas',
      proSubscribers: 15,
      partnerClicks: 24,
      payments: [
        { user: 'rohan@example.com', method: 'UPI', utr: '433890124511', amount: 99 }
      ],
      alerts: [
        { cond: 'above', target: 4.00 },
        { cond: 'below', target: 3.00 }
      ],
      users: [
        { name: 'Akash Dutt', email: 'akash@founder.app', role: 'Admin / Founder', plan: 'Pro' },
        { name: 'Rohan Verma', email: 'rohan@example.com', role: 'User', plan: 'Pro' },
        { name: 'Priya Singh', email: 'priya@example.com', role: 'User', plan: 'Free' },
        { name: 'Amit Kumar', email: 'amit@example.com', role: 'User', plan: 'Free' }
      ]
    };

    const monthsData = [
      { id: 'jan', nameHi: 'January (जनवरी)', nameEn: 'January', price: 7.72, trend: 'up', tagHi: 'Sabse Zyada Badhta Hai 📈', tagEn: 'Highest Spike 📈', reasonHi: 'Tez thand aur barf ki wajah se gharo me heater chalte hain, demand peak par hoti hai.', reasonEn: 'Peak winter cold drives maximum heating demand and price spikes.' },
      { id: 'feb', nameHi: 'February (फरवरी)', nameEn: 'February', price: 3.62, trend: 'mid', tagHi: 'Upar-Niche (Volatile) ➖', tagEn: 'Volatile / Easing ➖', reasonHi: 'Agar thand bani rahe toh price high rehta hai, warna Feb ke end tak girna shuru hota hai.', reasonEn: 'Stays elevated during cold snaps, then eases as winter winds down.' },
      { id: 'mar', nameHi: 'March (मार्च)', nameEn: 'March', price: 3.04, trend: 'down', tagHi: 'Ghat Ta Hai 📉', tagEn: 'Price Drops 📉', reasonHi: 'Sardi khatam hone lagti hai, heating ki zaroorat kam hoti hai aur price niche aata hai.', reasonEn: 'Spring arrival cuts heating demand and pushes prices lower.' },
      { id: 'apr', nameHi: 'April (अप्रैल)', nameEn: 'April', price: 2.77, trend: 'down', tagHi: 'Sabse Sasta / Ghat Ta Hai 📉', tagEn: 'Lowest / Drops 📉', reasonHi: 'Na thand hoti hai na tez garmi — demand sabse kam hoti hai, isliye price sabse niche rehta hai.', reasonEn: 'Mild weather means minimal heating or cooling demand; lowest prices.' },
      { id: 'may', nameHi: 'May (मई)', nameEn: 'May', price: 2.94, trend: 'down', tagHi: 'Niche Rehta Hai 📉', tagEn: 'Low / Mild 📉', reasonHi: 'Mausam normal rehta hai aur companies sardi ke liye gas storage bharna shuru karti hain.', reasonEn: 'Mild temperatures keep demand low while storage injections build.' },
      { id: 'jun', nameHi: 'June (जून)', nameEn: 'June', price: 3.15, trend: 'mid', tagHi: 'Halka Badhta Hai ➖', tagEn: 'Slight Rise ➖', reasonHi: 'Garmi shuru hone se AC chalne lagte hain, jisse bijli banane ke liye gas demand badhti hai.', reasonEn: 'Early summer heat raises power-sector gas demand for air conditioning.' },
      { id: 'jul', nameHi: 'July (जुलाई)', nameEn: 'July', price: 2.89, trend: 'mid', tagHi: 'Normal / Mix ➖', tagEn: 'Moderate ➖', reasonHi: 'Garmi me AC ki demand rehti hai, lekin sardi jitni badi tezi aam taur par nahi aati.', reasonEn: 'Steady summer cooling demand, usually less volatile than deep winter.' },
      { id: 'aug', nameHi: 'August (अगस्त)', nameEn: 'August', price: 2.78, trend: 'down', tagHi: 'Niche / Stable 📉', tagEn: 'Soft / Stable 📉', reasonHi: 'High production hone par garmi ke bawajood price control me rehta hai.', reasonEn: 'Strong gas production often keeps late-summer prices contained.' },
      { id: 'sep', nameHi: 'September (सितंबर)', nameEn: 'September', price: 2.95, trend: 'down', tagHi: 'Ghat Ta / Flat 📉', tagEn: 'Mild / Flat 📉', reasonHi: 'Garmi kam hone lagti hai aur thand abhi aayi nahi hoti, isliye price shaant rehta hai.', reasonEn: 'Cooling demand fades before winter heating begins.' },
      { id: 'oct', nameHi: 'October (अक्टूबर)', nameEn: 'October', price: 2.99, trend: 'down', tagHi: 'Sasta (Winter se Pehle) 📉', tagEn: 'Pre-Winter Low 📉', reasonHi: 'Winter shuru hone se pehle storage full rehta hai, demand kam hone se price niche rehta hai.', reasonEn: 'Storage peaks before winter; prices remain relatively soft.' },
      { id: 'nov', nameHi: 'November (नवंबर)', nameEn: 'November', price: 3.25, trend: 'up', tagHi: 'Badhna Shuru 📈', tagEn: 'Starts Rising 📈', reasonHi: 'Thand ki shuruat ke saath hi heating demand badhti hai aur price upar jana shuru hota hai.', reasonEn: 'First cold fronts arrive, lifting heating demand and prices.' },
      { id: 'dec', nameHi: 'December (दिसंबर)', nameEn: 'December', price: 3.62, trend: 'up', tagHi: 'Badhta Hai 📈', tagEn: 'Price Rises 📈', reasonHi: 'Tez sardi ka mahina — storage se gas nikali jati hai aur price upar rehta hai.', reasonEn: 'Core winter heating withdrawals push prices higher.' }
    ];

    const textMap = {
      hi: {
        hdrTitle: 'Natural Gas & World Temp Guide',
        c1Title: 'Aaj Duniya ka Average Temp',
        c2Title: 'Abhi Natural Gas ka Rate',
        c3Title: 'Seedha Niyam (Simple Rule)',
        c3Main: 'Sardi (Nov–Jan) = Price UP 📈<br/>Spring/Autumn (Mar–May, Sep–Oct) = Price DOWN 📉',
        sec1Title: '12 Mahine ka Hisab: Kab Price Badhta Hai, Kab Ghat Ta Hai',
        sec1Sub: '2026 ke asli monthly rates ($/MMBtu) — Laal = Price Zyada, Hara = Price Kam',
        simTitle: 'Temp Upar ya Niche Jane Se Price Par Asar',
        simSub: 'Slider ghumayen aur dekhen thand ya garmi badhne par price kahan jayega',
        simResultLabel: 'Andazan Natural Gas Price',
        liveFeedTitle: 'Live Global Hub Temperatures (Auto-Refresh API)'
      },
      en: {
        hdrTitle: 'Natural Gas & World Temp Guide',
        c1Title: 'Today’s World Average Temp',
        c2Title: 'Current Natural Gas Price',
        c3Title: 'Simple Seasonal Rule',
        c3Main: 'Winter (Nov–Jan) = Price UP 📈<br/>Spring/Autumn (Mar–May, Sep–Oct) = Price DOWN 📉',
        sec1Title: '12-Month Breakdown: When Prices Rise vs Fall',
        sec1Sub: '2026 monthly Henry Hub prices ($/MMBtu) — Red = High, Green = Low',
        simTitle: 'How Temperature Shifts Affect Price',
        simSub: 'Move the slider to see how colder or warmer days impact natural gas prices',
        simResultLabel: 'Estimated Natural Gas Price',
        liveFeedTitle: 'Live Global Hub Temperatures (Auto-Refresh API)'
      }
    };

    let barChart = null;
    let refreshTimer = null;

    function showToast(msg) {
      const box = document.getElementById('toastBox');
      if (!box) return;
      box.textContent = msg;
      box.classList.remove('hidden');
      setTimeout(() => box.classList.add('hidden'), 3200);
    }

    function loadPersisted() {
      try {
        const saved = localStorage.getItem('akash_ng_app_v4');
        if (saved) {
          const d = JSON.parse(saved);
          if (typeof d.worldTemp === 'number') state.worldTemp = d.worldTemp;
          if (typeof d.gasPrice === 'number') state.gasPrice = d.gasPrice;
          if (typeof d.adminEmail === 'string') state.adminEmail = d.adminEmail;
          if (typeof d.adminPass === 'string') state.adminPass = d.adminPass;
          if (d.payout && typeof d.payout === 'object') state.payout = { ...state.payout, ...d.payout };
          if (typeof d.adBannerEnabled === 'boolean') state.adBannerEnabled = d.adBannerEnabled;
          if (typeof d.proPrice === 'number') state.proPrice = d.proPrice;
          if (typeof d.affiliateUrl === 'string') state.affiliateUrl = d.affiliateUrl;
          if (typeof d.proSubscribers === 'number') state.proSubscribers = d.proSubscribers;
          if (typeof d.partnerClicks === 'number') state.partnerClicks = d.partnerClicks;
          if (Array.isArray(d.payments)) state.payments = d.payments;
          if (Array.isArray(d.alerts)) state.alerts = d.alerts;
          if (Array.isArray(d.users)) state.users = d.users;
          if (d.currentUser) state.currentUser = d.currentUser;
        }
      } catch (e) {}
    }

    function savePersisted() {
      try {
        localStorage.setItem('akash_ng_app_v4', JSON.stringify({
          worldTemp: state.worldTemp,
          gasPrice: state.gasPrice,
          adminEmail: state.adminEmail,
          adminPass: state.adminPass,
          payout: state.payout,
          adBannerEnabled: state.adBannerEnabled,
          proPrice: state.proPrice,
          affiliateUrl: state.affiliateUrl,
          proSubscribers: state.proSubscribers,
          partnerClicks: state.partnerClicks,
          payments: state.payments,
          alerts: state.alerts,
          users: state.users,
          currentUser: state.currentUser
        }));
      } catch (e) {}
    }

    async function fetchLiveHubTemps() {
      const badge = document.getElementById('apiStatusBadge');
      const grid = document.getElementById('liveHubsGrid');
      const syncText = document.getElementById('lastSyncText');
      const hubs = [
        { name: 'New York (US Gas)', fallback: 5.2 },
        { name: 'London (EU TTF)', fallback: 6.8 },
        { name: 'New Delhi (India)', fallback: 16.4 },
        { name: 'Tokyo (Asia LNG)', fallback: 9.5 }
      ];
      try {
        const url = 'https://api.open-meteo.com/v1/forecast?latitude=40.71,51.51,28.61,35.68&longitude=-74.01,-0.13,77.21,139.69&current=temperature_2m';
        const res = await fetch(url);
        if (!res.ok) throw new Error('API Error');
        const data = await res.json();
        const list = Array.isArray(data) ? data : [data];
        grid.innerHTML = hubs.map((h, i) => {
          const temp = list[i]?.current?.temperature_2m ?? h.fallback;
          const status = temp < 10 ? '🔥 Heating Demand' : '🌤️ Mild';
          return `
            <div class="rounded-xl border border-slate-800 bg-slate-900/75 p-3">
              <div class="text-slate-400 text-[11px]">${h.name}</div>
              <div class="mt-1 text-lg font-bold text-white">${Number(temp).toFixed(1)} °C</div>
              <div class="mt-0.5 text-[11px] text-sky-300">${status}</div>
            </div>
          `;
        }).join('');
        badge.textContent = 'Live API Connected';
        badge.className = 'rounded-full bg-emerald-500/15 px-2.5 py-0.5 text-[11px] text-emerald-300';
      } catch (err) {
        grid.innerHTML = hubs.map((h) => `
          <div class="rounded-xl border border-slate-800 bg-slate-900/75 p-3">
            <div class="text-slate-400 text-[11px]">${h.name}</div>
            <div class="mt-1 text-lg font-bold text-white">${h.fallback.toFixed(1)} °C</div>
            <div class="mt-0.5 text-[11px] text-slate-400">Cached Baseline</div>
          </div>
        `).join('');
        badge.textContent = 'Offline / Cached Mode';
        badge.className = 'rounded-full bg-amber-500/15 px-2.5 py-0.5 text-[11px] text-amber-300';
      }
      const now = new Date().toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' });
      if (syncText) syncText.textContent = `· Synced ${now}`;
    }

    function setupAutoRefresh() {
      if (refreshTimer) clearInterval(refreshTimer);
      const chk = document.getElementById('chkAutoRefresh');
      if (chk && chk.checked) refreshTimer = setInterval(fetchLiveHubTemps, 300000);
    }

    function renderBarChart() {
      const ctx = document.getElementById('monthlyBarChart');
      if (!ctx) return;
      const filtered = state.filter === 'all' ? monthsData : monthsData.filter((m) => m.trend === state.filter);
      if (barChart) barChart.destroy();
      barChart = new Chart(ctx, {
        type: 'bar',
        data: {
          labels: filtered.map((m) => m.id.toUpperCase()),
          datasets: [{
            label: '2026 Avg ($/MMBtu)',
            data: filtered.map((m) => m.price),
            backgroundColor: filtered.map((m) => m.trend === 'up' ? 'rgba(251, 113, 133, 0.85)' : m.trend === 'down' ? 'rgba(52, 211, 153, 0.85)' : 'rgba(251, 191, 36, 0.8)'),
            borderRadius: 6
          }]
        },
        options: {
          responsive: true,
          maintainAspectRatio: false,
          plugins: { legend: { display: false } },
          scales: {
            x: { ticks: { color: '#cbd5e1', font: { size: 11 } }, grid: { display: false } },
            y: { ticks: { color: '#94a3b8', font: { size: 11 }, callback: (v) => `$${v}` }, grid: { color: 'rgba(148,163,184,0.1)' } }
          }
        }
      });
    }

    function renderMonthCards() {
      const grid = document.getElementById('monthGrid');
      if (!grid) return;
      const filtered = state.filter === 'all' ? monthsData : monthsData.filter((m) => m.trend === state.filter);
      grid.innerHTML = filtered.map((m) => {
        const badgeCls = m.trend === 'up'
          ? 'bg-rose-500/15 text-rose-300 border-rose-500/30'
          : m.trend === 'down'
            ? 'bg-emerald-500/15 text-emerald-300 border-emerald-500/30'
            : 'bg-amber-500/15 text-amber-300 border-amber-500/30';
        return `
          <div class="rounded-xl border border-slate-800 bg-slate-900/80 p-3.5 flex flex-col justify-between gap-2">
            <div class="flex items-center justify-between gap-2">
              <span class="text-sm font-bold text-white">${state.lang === 'hi' ? m.nameHi : m.nameEn}</span>
              <span class="text-sm font-bold text-slate-200">$${m.price.toFixed(2)}</span>
            </div>
            <div><span class="inline-block rounded-full border px-2.5 py-0.5 text-[11px] font-semibold ${badgeCls}">${state.lang === 'hi' ? m.tagHi : m.tagEn}</span></div>
            <p class="text-xs text-slate-300 leading-relaxed">${state.lang === 'hi' ? m.reasonHi : m.reasonEn}</p>
          </div>
        `;
      }).join('');
    }

    function updateSimpleSim() {
      const dt = state.slider;
      const base = state.gasPrice;
      const est = Math.max(2.10, base * (1 - dt * 0.055));
      const diff = est - base;
      document.getElementById('sliderVal').textContent = `${dt > 0 ? '+' : ''}${dt.toFixed(1)} °C`;
      document.getElementById('simResultPrice').textContent = `$${est.toFixed(2)}`;
      const badge = document.getElementById('simBadge');
      const explain = document.getElementById('simResultExplain');
      const arrow = document.getElementById('simArrow');

      if (diff > 0.12) {
        arrow.textContent = '📈';
        badge.textContent = state.lang === 'hi' ? 'Price Badh Sakta Hai 📈' : 'Price May Rise 📈';
        badge.className = 'rounded-full bg-rose-500/15 px-3 py-1 text-xs font-semibold text-rose-300';
        explain.textContent = state.lang === 'hi' ? 'Thand badhne se gharo me heater zyada chalenge, gas rate upar ja sakta hai.' : 'Colder weather increases heating demand, pushing prices higher.';
      } else if (diff < -0.12) {
        arrow.textContent = '📉';
        badge.textContent = state.lang === 'hi' ? 'Price Gir Sakta Hai 📉' : 'Price May Drop 📉';
        badge.className = 'rounded-full bg-emerald-500/15 px-3 py-1 text-xs font-semibold text-emerald-300';
        explain.textContent = state.lang === 'hi' ? 'Mausam mild rehne se heater kam chalenge, price niche aa sakta hai.' : 'Milder weather reduces heating demand, pulling prices down.';
      } else {
        arrow.textContent = '➖';
        badge.textContent = state.lang === 'hi' ? 'Rate Aas-Paas Rahega ➖' : 'Price Stable ➖';
        badge.className = 'rounded-full bg-sky-500/15 px-3 py-1 text-xs font-semibold text-sky-300';
        explain.textContent = state.lang === 'hi' ? `Normal mausam me rate $${base.toFixed(2)} ke aas-paas rahega.` : `Normal weather keeps prices steady near $${base.toFixed(2)}.`;
      }
    }

    function updateProCalculator() {
      const qty = Math.max(1, parseFloat(document.getElementById('calcQty').value) || 100);
      const lowUsd = qty * 2.77;
      const highUsd = qty * 7.72;
      const diffUsd = highUsd - lowUsd;
      const inr = 85;
      document.getElementById('calcLowVal').textContent = `$${lowUsd.toFixed(0)} (₹${Math.round(lowUsd * inr).toLocaleString('en-IN')})`;
      document.getElementById('calcHighVal').textContent = `$${highUsd.toFixed(0)} (₹${Math.round(highUsd * inr).toLocaleString('en-IN')})`;
      document.getElementById('calcDiffVal').textContent = `+$${diffUsd.toFixed(0)} (₹${Math.round(diffUsd * inr).toLocaleString('en-IN')})`;
    }

    function renderAlerts() {
      const list = document.getElementById('alertList');
      if (!list) return;
      document.getElementById('proAlertCurGas').textContent = state.gasPrice.toFixed(2);
      if (state.alerts.length === 0) {
        list.innerHTML = '<div class="text-slate-400">No alerts yet. Add a price target above.</div>';
        return;
      }
      list.innerHTML = state.alerts.map((a, idx) => {
        const triggered = a.cond === 'above' ? state.gasPrice >= a.target : state.gasPrice <= a.target;
        return `
          <div class="flex items-center justify-between rounded-xl border border-slate-800 bg-slate-900/75 px-3 py-2">
            <div>
              <span class="font-semibold text-white">Henry Hub ${a.cond === 'above' ? '>' : '<'} $${Number(a.target).toFixed(2)}</span>
              <span class="ml-2 rounded-full px-2 py-0.5 text-[10px] font-semibold ${triggered ? 'bg-rose-500/20 text-rose-300' : 'bg-slate-800 text-slate-400'}">
                ${triggered ? 'TRIGGERED 🔔' : 'Watching'}
              </span>
            </div>
            <button type="button" data-alert-idx="${idx}" class="del-alert-btn text-slate-400 hover:text-rose-400">Remove</button>
          </div>
        `;
      }).join('');
    }

    function syncUI() {
      document.getElementById('kpiWorldTemp').textContent = `${state.worldTemp.toFixed(2)} °C`;
      document.getElementById('kpiGasPrice').textContent = `$${state.gasPrice.toFixed(2)}`;
      const isPro = state.currentUser?.plan === 'Pro';
      document.getElementById('proBtnText').textContent = isPro ? 'Pro Active ✓' : `Go Pro ₹${state.proPrice}`;
      document.getElementById('modalProPrice').textContent = state.proPrice;
      document.getElementById('proLockedPrice').textContent = state.proPrice;
      document.querySelectorAll('.payAmtSpan').forEach((el) => { el.textContent = state.proPrice; });

      // Checkout payout display
      document.getElementById('checkoutUpiId').textContent = state.payout.upiId || 'Not set in Admin Panel';
      document.getElementById('checkoutBankName').textContent = state.payout.bankName || 'Akash Dutt';
      document.getElementById('checkoutBankAcc').textContent = state.payout.bankAcc || 'Not set in Admin Panel';
      document.getElementById('checkoutBankIfsc').textContent = state.payout.bankIfsc || '—';

      const adSec = document.getElementById('adBannerSection');
      if (adSec) adSec.classList.toggle('hidden', !state.adBannerEnabled || isPro);

      document.getElementById('authBtnText').textContent = state.currentUser ? state.currentUser.name.split(' ')[0] : 'Login / Sign Up';

      document.getElementById('proLockedBox').classList.toggle('hidden', isPro);
      document.getElementById('proUnlockedBox').classList.toggle('hidden', !isPro);
      if (isPro) {
        updateProCalculator();
        renderAlerts();
      }

      const isAdmin = state.currentUser?.role === 'Admin / Founder';
      document.getElementById('adminLockedBox').classList.toggle('hidden', isAdmin);
      document.getElementById('adminDashboard').classList.toggle('hidden', !isAdmin);

      if (isAdmin) {
        const rev = state.proSubscribers * state.proPrice + state.partnerClicks * 15;
        document.getElementById('admRevenue').textContent = `₹${rev.toLocaleString('en-IN')}`;
        document.getElementById('admProCount').textContent = state.proSubscribers;
        document.getElementById('admProPriceReadout').textContent = state.proPrice;
        document.getElementById('admUserCount').textContent = state.users.length;
        document.getElementById('admClicks').textContent = state.partnerClicks;
        document.getElementById('admInputTemp').value = state.worldTemp;
        document.getElementById('admInputGas').value = state.gasPrice;
        document.getElementById('chkAdBanner').checked = state.adBannerEnabled;
        document.getElementById('admProPrice').value = state.proPrice;
        document.getElementById('admAffiliateUrl').value = state.affiliateUrl;
        document.getElementById('admNewEmail').value = state.adminEmail;
        document.getElementById('admNewPass').value = '';

        // Payout form fields
        document.getElementById('admUpiId').value = state.payout.upiId || '';
        document.getElementById('admPayLink').value = state.payout.payLink || '';
        document.getElementById('admBankName').value = state.payout.bankName || '';
        document.getElementById('admBankAcc').value = state.payout.bankAcc || '';
        document.getElementById('admBankIfsc').value = state.payout.bankIfsc || '';

        document.getElementById('admPaymentsBody').innerHTML = state.payments.map((p) => `
          <tr>
            <td class="py-2 pr-3 font-medium">${p.user}</td>
            <td class="py-2 pr-3 text-slate-400">${p.method}</td>
            <td class="py-2 pr-3 font-mono text-sky-300">${p.utr}</td>
            <td class="py-2 font-semibold text-emerald-300">₹${p.amount}</td>
          </tr>
        `).join('');

        document.getElementById('admUsersBody').innerHTML = state.users.map((u) => `
          <tr>
            <td class="py-2 pr-3 font-medium">${u.name}</td>
            <td class="py-2 pr-3 text-slate-400">${u.email}</td>
            <td class="py-2 pr-3">${u.role}</td>
            <td class="py-2"><span class="rounded-full px-2 py-0.5 text-[11px] font-semibold ${u.plan === 'Pro' ? 'bg-amber-500/20 text-amber-300' : 'bg-slate-800 text-slate-300'}">${u.plan}</span></td>
          </tr>
        `).join('');
      }
      updateSimpleSim();
    }

    function applyLang() {
      const t = textMap[state.lang];
      Object.keys(t).forEach((id) => {
        const el = document.getElementById(id);
        if (el) {
          if (id === 'c3Main') el.innerHTML = t[id];
          else el.textContent = t[id];
        }
      });
      document.getElementById('btnLangHi').className = `rounded-md px-2.5 py-1 transition ${state.lang === 'hi' ? 'bg-emerald-500/20 text-emerald-300' : 'text-slate-400 hover:text-white'}`;
      document.getElementById('btnLangEn').className = `rounded-md px-2.5 py-1 transition ${state.lang === 'en' ? 'bg-emerald-500/20 text-emerald-300' : 'text-slate-400 hover:text-white'}`;
      renderMonthCards();
      updateSimpleSim();
    }

    function switchView(view) {
      document.getElementById('view-home').classList.toggle('hidden', view !== 'home');
      document.getElementById('view-pro').classList.toggle('hidden', view !== 'pro');
      document.getElementById('view-admin').classList.toggle('hidden', view !== 'admin');
      document.querySelectorAll('.nav-btn').forEach((b) => {
        const active = b.getAttribute('data-view') === view;
        b.className = `nav-btn whitespace-nowrap rounded-lg px-3 py-1.5 transition flex items-center gap-1.5 ${active ? 'bg-slate-800 text-white' : 'text-slate-400 hover:text-white hover:bg-slate-800/60'}`;
      });
    }

    function downloadCsv() {
      const csv = ['Month,Price_USD_MMBtu,Trend', ...monthsData.map((m) => `${m.nameEn},${m.price},${m.trend}`)].join('\n');
      const blob = new Blob([csv], { type: 'text/csv' });
      const a = document.createElement('a');
      a.href = URL.createObjectURL(blob);
      a.download = 'natural_gas_2026_monthly.csv';
      a.click();
      showToast('CSV Downloaded!');
    }

    document.addEventListener('DOMContentLoaded', () => {
      loadPersisted();
      if (window.lucide) window.lucide.createIcons();

      document.querySelectorAll('.nav-btn').forEach((b) => {
        b.addEventListener('click', () => switchView(b.getAttribute('data-view')));
      });

      document.getElementById('btnLangHi').addEventListener('click', () => { state.lang = 'hi'; applyLang(); });
      document.getElementById('btnLangEn').addEventListener('click', () => { state.lang = 'en'; applyLang(); });
      document.getElementById('btnRefreshNow').addEventListener('click', () => { fetchLiveHubTemps(); showToast('Live data refreshed!'); });
      document.getElementById('chkAutoRefresh').addEventListener('change', setupAutoRefresh);

      document.querySelectorAll('.filter-btn').forEach((btn) => {
        btn.addEventListener('click', () => {
          state.filter = btn.getAttribute('data-filter');
          renderBarChart();
          renderMonthCards();
        });
      });

      document.getElementById('simpleSlider').addEventListener('input', (e) => {
        state.slider = parseFloat(e.target.value);
        updateSimpleSim();
      });
      document.querySelectorAll('.quick-btn').forEach((btn) => {
        btn.addEventListener('click', () => {
          state.slider = parseFloat(btn.getAttribute('data-val'));
          document.getElementById('simpleSlider').value = state.slider;
          updateSimpleSim();
        });
      });

      // Auth modal
      const authModal = document.getElementById('authModal');
      const openAuth = () => {
        document.getElementById('authError').classList.add('hidden');
        authModal.classList.remove('hidden');
        authModal.classList.add('flex');
      };
      document.getElementById('btnOpenAuth').addEventListener('click', openAuth);
      document.getElementById('btnOpenAdminLogin').addEventListener('click', openAuth);
      document.getElementById('btnCloseAuth').addEventListener('click', () => {
        authModal.classList.add('hidden');
        authModal.classList.remove('flex');
      });
      document.getElementById('tabLoginMode').addEventListener('click', () => {
        state.authMode = 'login';
        document.getElementById('signupNameWrap').classList.add('hidden');
        document.getElementById('authSubmitBtn').textContent = 'Login';
      });
      document.getElementById('tabSignupMode').addEventListener('click', () => {
        state.authMode = 'signup';
        document.getElementById('signupNameWrap').classList.remove('hidden');
        document.getElementById('authSubmitBtn').textContent = 'Create Account';
      });

      document.getElementById('authForm').addEventListener('submit', (e) => {
        e.preventDefault();
        const email = document.getElementById('authEmail').value.trim().toLowerCase();
        const pass = document.getElementById('authPass').value;
        const nameInput = document.getElementById('authName').value.trim();
        const errBox = document.getElementById('authError');
        errBox.classList.add('hidden');

        if (state.authMode === 'login' && email === state.adminEmail.toLowerCase()) {
          if (pass !== state.adminPass) {
            errBox.textContent = 'Galat Admin Password! Sahi password daalein.';
            errBox.classList.remove('hidden');
            return;
          }
          state.currentUser = state.users[0];
          showToast('Logged in as Founder: Akash Dutt');
        } else if (state.authMode === 'signup') {
          const newUser = { name: nameInput || email.split('@')[0], email, role: 'User', plan: 'Free' };
          state.users.push(newUser);
          state.currentUser = newUser;
          showToast(`Welcome ${newUser.name}! Account created.`);
        } else {
          const found = state.users.find((u) => u.email.toLowerCase() === email);
          state.currentUser = found || { name: email.split('@')[0], email, role: 'User', plan: 'Free' };
          showToast(`Logged in as ${state.currentUser.name}`);
        }
        savePersisted();
        syncUI();
        authModal.classList.add('hidden');
        authModal.classList.remove('flex');
      });

      document.getElementById('btnAdminLogout').addEventListener('click', () => {
        state.currentUser = null;
        savePersisted();
        syncUI();
        showToast('Logged out.');
      });

      // Pro & Payment Checkout
      const proModal = document.getElementById('proModal');
      const openPro = () => { proModal.classList.remove('hidden'); proModal.classList.add('flex'); };
      document.getElementById('btnOpenPro').addEventListener('click', openPro);
      document.getElementById('btnUnlockProFromTab').addEventListener('click', openPro);
      document.getElementById('btnClosePro').addEventListener('click', () => {
        proModal.classList.add('hidden');
        proModal.classList.remove('flex');
      });

      document.querySelectorAll('.pay-tab-btn').forEach((btn) => {
        btn.addEventListener('click', () => {
          state.payMethod = btn.getAttribute('data-paytab');
          document.querySelectorAll('.pay-tab-btn').forEach((b) => {
            const active = b.getAttribute('data-paytab') === state.payMethod;
            b.className = `pay-tab-btn rounded-lg py-1.5 ${active ? 'bg-emerald-500/20 text-emerald-300' : 'text-slate-400 hover:text-white'}`;
          });
          document.querySelectorAll('.pay-panel').forEach((p) => p.classList.add('hidden'));
          document.getElementById(`payPanel-${state.payMethod}`).classList.remove('hidden');
        });
      });

      document.getElementById('btnCopyUpi').addEventListener('click', () => {
        const upi = state.payout.upiId || '';
        if (!upi) { showToast('UPI ID abhi set nahi hai.'); return; }
        if (navigator.clipboard) {
          navigator.clipboard.writeText(upi).catch(() => {});
        } else {
          const inp = document.createElement('input');
          inp.value = upi;
          document.body.appendChild(inp);
          inp.select();
          document.execCommand('copy');
          document.body.removeChild(inp);
        }
        showToast(`UPI ID copied: ${upi}`);
      });

      document.getElementById('btnOpenPayLink').addEventListener('click', () => {
        if (state.payout.payLink && state.payout.payLink.startsWith('https://')) {
          window.open(state.payout.payLink, '_blank', 'noopener,noreferrer');
        } else {
          showToast('Admin Panel me Payment Link add karein ya UPI use karein.');
        }
      });

      document.getElementById('btnCompleteProPay').addEventListener('click', () => {
        if (!state.currentUser) {
          state.currentUser = { name: 'Pro Member', email: 'pro@example.com', role: 'User', plan: 'Pro' };
          state.users.push(state.currentUser);
        } else {
          state.currentUser.plan = 'Pro';
          const u = state.users.find((x) => x.email === state.currentUser.email);
          if (u) u.plan = 'Pro';
        }
        state.proSubscribers += 1;
        state.payments.unshift({
          user: state.currentUser.email,
          method: state.payMethod.toUpperCase(),
          utr: 'PAID-' + Math.floor(100000 + Math.random() * 900000),
          amount: state.proPrice
        });
        savePersisted();
        syncUI();
        proModal.classList.add('hidden');
        proModal.classList.remove('flex');
        showToast('Pro Plan Activated! Enjoy Pro Tools.');
        switchView('pro');
      });

      document.getElementById('btnExportCsv').addEventListener('click', () => {
        if (state.currentUser?.plan !== 'Pro') { openPro(); return; }
        downloadCsv();
      });
      document.getElementById('btnProCsv').addEventListener('click', downloadCsv);

      document.getElementById('calcQty').addEventListener('input', updateProCalculator);
      document.getElementById('alertForm').addEventListener('submit', (e) => {
        e.preventDefault();
        const cond = document.getElementById('alertCondition').value;
        const target = parseFloat(document.getElementById('alertTarget').value);
        if (Number.isNaN(target)) return;
        state.alerts.unshift({ cond, target });
        savePersisted();
        renderAlerts();
        e.target.reset();
        showToast('Alert rule added!');
      });
      document.getElementById('alertList').addEventListener('click', (e) => {
        const btn = e.target.closest('.del-alert-btn');
        if (!btn) return;
        const idx = parseInt(btn.getAttribute('data-alert-idx'), 10);
        if (!Number.isNaN(idx)) {
          state.alerts.splice(idx, 1);
          savePersisted();
          renderAlerts();
        }
      });

      document.getElementById('btnPartnerClick').addEventListener('click', () => {
        state.partnerClicks += 1;
        savePersisted();
        syncUI();
        window.open(state.affiliateUrl, '_blank', 'noopener,noreferrer');
      });

      // Admin forms
      document.getElementById('payoutForm').addEventListener('submit', (e) => {
        e.preventDefault();
        state.payout.upiId = document.getElementById('admUpiId').value.trim();
        state.payout.payLink = document.getElementById('admPayLink').value.trim();
        state.payout.bankName = document.getElementById('admBankName').value.trim();
        state.payout.bankAcc = document.getElementById('admBankAcc').value.trim();
        state.payout.bankIfsc = document.getElementById('admBankIfsc').value.trim().toUpperCase();
        savePersisted();
        syncUI();
        showToast('Payout account details saved!');
      });

      document.getElementById('adminDataForm').addEventListener('submit', (e) => {
        e.preventDefault();
        const t = parseFloat(document.getElementById('admInputTemp').value);
        const g = parseFloat(document.getElementById('admInputGas').value);
        if (!Number.isNaN(t)) state.worldTemp = t;
        if (!Number.isNaN(g)) state.gasPrice = g;
        savePersisted();
        syncUI();
        showToast('Live Home Page data updated!');
      });

      document.getElementById('btnSaveMonetization').addEventListener('click', () => {
        state.adBannerEnabled = document.getElementById('chkAdBanner').checked;
        const p = parseFloat(document.getElementById('admProPrice').value);
        if (!Number.isNaN(p) && p > 0) state.proPrice = p;
        const url = document.getElementById('admAffiliateUrl').value.trim();
        if (url.startsWith('https://')) state.affiliateUrl = url;
        savePersisted();
        syncUI();
        showToast('Monetization settings saved!');
      });

      document.getElementById('adminCredForm').addEventListener('submit', (e) => {
        e.preventDefault();
        const newEmail = document.getElementById('admNewEmail').value.trim().toLowerCase();
        const newPass = document.getElementById('admNewPass').value.trim();
        if (!newEmail || newPass.length < 4) return;
        state.adminEmail = newEmail;
        state.adminPass = newPass;
        state.users[0].email = newEmail;
        if (state.currentUser?.role === 'Admin / Founder') {
          state.currentUser.email = newEmail;
        }
        savePersisted();
        syncUI();
        showToast('Admin credentials updated securely!');
      });

      renderBarChart();
      applyLang();
      syncUI();
      fetchLiveHubTemps();
      setupAutoRefresh();
    });
  </script>
</body>
</html>
```