d<!DOCTYPE html>
<html lang="zh-Hant" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>夜食指南 MidnightBites — 大學生深夜不踩雷美食地圖</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Chart.js for data visualization -->
  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
  <!-- Google Fonts: Noto Sans TC & Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700;800&family=Noto+Sans+TC:wght@400;500;700;900&display=swap" rel="stylesheet" />

  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['"Inter"', '"Noto Sans TC"', 'sans-serif'],
          },
          colors: {
            night: {
              950: '#0b0f19',
              900: '#111827',
              850: '#161f33',
              800: '#1e293b',
            },
            amberwarm: {
              300: '#fcd34d',
              400: '#fbbf24',
              500: '#f59e0b',
              600: '#d97706',
            }
          }
        }
      }
    };
  </script>

  <style>
    body {
      background-color: #0b0f19;
      color: #f1f5f9;
      overflow-x: hidden;
    }
    /* Subtle midnight radial glow */
    .hero-glow {
      background:
        radial-gradient(circle at 20% 20%, rgba(245, 158, 11, 0.16), transparent 40%),
        radial-gradient(circle at 80% 30%, rgba(217, 119, 6, 0.12), transparent 45%),
        radial-gradient(circle at 50% 80%, rgba(56, 189, 248, 0.08), transparent 50%);
    }
    /* Custom scrollbar */
    ::-webkit-scrollbar {
      width: 8px;
    }
    ::-webkit-scrollbar-track {
      background: #0b0f19;
    }
    ::-webkit-scrollbar-thumb {
      background: #334155;
      border-radius: 9999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #f59e0b;
    }
    /* Toast animation */
    #toast {
      transition: transform 0.3s cubic-bezier(0.16, 1, 0.3, 1), opacity 0.3s ease;
    }
    #toast.show {
      transform: translate(-50%, 0);
      opacity: 1;
      pointer-events: auto;
    }
    #toast.hide {
      transform: translate(-50%, 24px);
      opacity: 0;
      pointer-events: none;
    }
  </style>
</head>
<body class="font-sans antialiased selection:bg-amber-400 selection:text-slate-950">

  <!-- Toast 通知元件 (取代 alert) -->
  <div id="toast" class="hide fixed bottom-6 left-1/2 z-50 flex items-center gap-3 rounded-2xl border border-amber-400/40 bg-slate-900/95 px-5 py-3.5 text-sm font-medium text-amber-200 shadow-2xl shadow-amber-500/20 backdrop-blur-md">
    <span class="flex h-6 w-6 items-center justify-center rounded-full bg-amber-400/20 text-amber-300">✓</span>
    <span id="toast-message">已複製到剪貼簿！</span>
  </div>

  <!-- 1. 導覽列 Navbar -->
  <header class="sticky top-0 z-40 border-b border-slate-800/80 bg-night-950/85 backdrop-blur-lg">
    <div class="mx-auto flex max-w-7xl items-center justify-between px-4 py-3.5 sm:px-6 lg:px-8">
      <!-- Logo -->
      <a href="#" class="flex items-center gap-2.5 group">
        <div class="flex h-10 w-10 items-center justify-center rounded-xl bg-gradient-to-br from-amber-400 to-orange-500 text-slate-950 shadow-lg shadow-amber-500/25 transition-transform group-hover:scale-105">
          <!-- Moon & Bowl SVG Icon -->
          <svg class="h-6 w-6" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M21 12.79A9 9 0 1111.21 3 7 7 0 0021 12.79z" />
          </svg>
        </div>
        <div>
          <span class="block text-base font-extrabold tracking-tight text-white leading-tight">夜食指南</span>
          <span class="block text-[11px] font-semibold uppercase tracking-widest text-amber-400 leading-tight">MidnightBites</span>
        </div>
      </a>

      <!-- Desktop Nav Links -->
      <nav class="hidden items-center gap-7 md:flex text-sm font-medium text-slate-300">
        <a href="#theme-features" class="hover:text-amber-400 transition-colors">主題與功能</a>
        <a href="#sitemap" class="hover:text-amber-400 transition-colors">網站架構地圖</a>
        <a href="#results" class="hover:text-amber-400 transition-colors">實際效果數據</a>
        <a href="#conclusion" class="hover:text-amber-400 transition-colors">結論與未來展望</a>
      </nav>

      <!-- Right CTA & Mobile Menu Toggle -->
      <div class="flex items-center gap-3">
        <a href="#interactive-map" class="hidden sm:inline-flex items-center gap-1.5 rounded-xl bg-amber-400 px-4 py-2 text-sm font-bold text-slate-950 shadow-lg shadow-amber-500/20 transition hover:bg-amber-300 active:scale-95">
          <span>立即找宵夜</span>
          <svg class="h-4 w-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M13 7l5 5m0 0l-5 5m5-5H6" />
          </svg>
        </a>
        <button id="mobile-menu-btn" aria-label="開啟選單" class="inline-flex h-10 w-10 items-center justify-center rounded-xl border border-slate-700 bg-slate-900 text-slate-200 md:hidden">
          <svg class="h-5 w-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16" />
          </svg>
        </button>
      </div>
    </div>

    <!-- Mobile Dropdown Menu -->
    <div id="mobile-menu" class="hidden border-t border-slate-800 bg-night-900/95 px-4 py-4 md:hidden">
      <div class="flex flex-col space-y-3 text-sm font-medium text-slate-200">
        <a href="#theme-features" class="mobile-link rounded-lg px-3 py-2 hover:bg-slate-800 hover:text-amber-400">主題與功能</a>
        <a href="#sitemap" class="mobile-link rounded-lg px-3 py-2 hover:bg-slate-800 hover:text-amber-400">網站架構地圖</a>
        <a href="#results" class="mobile-link rounded-lg px-3 py-2 hover:bg-slate-800 hover:text-amber-400">實際效果數據</a>
        <a href="#conclusion" class="mobile-link rounded-lg px-3 py-2 hover:bg-slate-800 hover:text-amber-400">結論與未來展望</a>
        <a href="#interactive-map" class="mobile-link mt-1 rounded-xl bg-amber-400 px-3 py-2.5 text-center font-bold text-slate-950">立即找宵夜</a>
      </div>
    </div>
  </header>

  <!-- 2. Hero 主視覺與 (1) 主題與關鍵功能 -->
  <section class="hero-glow relative overflow-hidden pt-16 pb-20 sm:pt-24 sm:pb-24">
    <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
      <div class="grid items-center gap-12 lg:grid-cols-12">
        <!-- Left Content -->
        <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
          <div class="inline-flex items-center gap-2 rounded-full border border-amber-400/30 bg-amber-400/10 px-4 py-1.5 text-xs font-semibold tracking-wide text-amber-300">
            <span class="h-2 w-2 rounded-full bg-amber-400 animate-pulse"></span>
            數位內容行銷期末提案實作網站
          </div>

          <h1 class="text-3xl font-black tracking-tight text-white sm:text-5xl lg:text-[3.25rem] leading-[1.2]">
            夜食指南 <span class="text-transparent bg-clip-text bg-gradient-to-r from-amber-300 via-amber-400 to-orange-400">MidnightBites</span>
            <span class="mt-2 block text-2xl sm:text-3xl lg:text-4xl font-bold text-slate-200">大學生深夜不踩雷美食地圖</span>
          </h1>

          <p class="mx-auto max-w-2xl text-base leading-relaxed text-slate-300 sm:text-lg lg:mx-0">
            專為夜貓族與北大 / 三峽周邊學生打造的深夜美食內容平台，整合在地 SEO 關鍵字與情緒共鳴特輯，解決半夜不知道吃什麼、怕踩雷的覓食痛點。
          </p>

          <div class="flex flex-col justify-center gap-3 pt-2 sm:flex-row lg:justify-start">
            <a href="#interactive-map" class="inline-flex items-center justify-center gap-2 rounded-2xl bg-gradient-to-r from-amber-400 to-orange-400 px-7 py-3.5 text-base font-bold text-slate-950 shadow-xl shadow-amber-500/20 transition hover:brightness-110 active:scale-95">
              探索宵夜地圖
              <svg class="h-5 w-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z" />
                <path stroke-linecap="round" stroke-linejoin="round" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z" />
              </svg>
            </a>
            <a href="#results" class="inline-flex items-center justify-center gap-2 rounded-2xl border border-slate-700 bg-slate-900/70 px-7 py-3.5 text-base font-semibold text-slate-200 transition hover:border-amber-400/50 hover:text-amber-300">
              查看行銷成效數據
            </a>
          </div>
        </div>

        <!-- Right Editorial Illustration Card -->
        <div class="lg:col-span-5">
          <div class="relative mx-auto max-w-md rounded-3xl border border-slate-800 bg-night-850/90 p-6 shadow-2xl">
            <div class="absolute -top-3 -right-3 rounded-2xl border border-amber-400/40 bg-amber-400 px-3.5 py-1.5 text-xs font-extrabold text-slate-950 shadow-lg rotate-3">
              21:00 – 03:00 黃金覓食
            </div>
            <!-- SVG Night Noodle Bowl Illustration -->
            <div class="flex flex-col items-center justify-center rounded-2xl bg-gradient-to-b from-slate-900 to-night-950 p-6 border border-slate-800/80">
              <svg class="h-44 w-44" viewBox="0 0 200 200" fill="none" xmlns="http://www.w3.org/2000/svg">
                <!-- Stars -->
                <circle cx="38" cy="40" r="2.5" fill="#FCD34D" opacity="0.8"/>
                <circle cx="160" cy="35" r="3" fill="#FBBF24" opacity="0.9"/>
                <circle cx="172" cy="70" r="2" fill="#FDE68A" opacity="0.7"/>
                <!-- Steam -->
                <path d="M75 76C75 64 85 60 85 48" stroke="#FCD34D" stroke-width="3.5" stroke-linecap="round" opacity="0.75"/>
                <path d="M100 72C100 58 112 54 112 40" stroke="#F59E0B" stroke-width="3.5" stroke-linecap="round" opacity="0.85"/>
                <path d="M126 76C126 65 135 61 135 50" stroke="#FCD34D" stroke-width="3.5" stroke-linecap="round" opacity="0.65"/>
                <!-- Chopsticks -->
                <line x1="55" y1="88" x2="155" y2="62" stroke="#FDE68A" stroke-width="5" stroke-linecap="round"/>
                <line x1="58" y1="96" x2="160" y2="75" stroke="#D97706" stroke-width="4.5" stroke-linecap="round"/>
                <!-- Soup & Bowl -->
                <ellipse cx="100" cy="105" rx="68" ry="18" fill="#1E293B" stroke="#F59E0B" stroke-width="3"/>
                <ellipse cx="100" cy="106" rx="58" ry="12" fill="#F59E0B" opacity="0.85"/>
                <!-- Toppings -->
                <ellipse cx="82" cy="104" rx="11" ry="6" fill="#FEF3C7"/>
                <ellipse cx="82" cy="104" rx="5.5" ry="3.5" fill="#EA580C"/>
                <rect x="108" y="99" width="18" height="9" rx="4" fill="#92400E"/>
                <circle cx="132" cy="107" r="3" fill="#22C55E"/>
                <circle cx="122" cy="110" r="2.5" fill="#4ADE80"/>
                <!-- Bowl Body -->
                <path d="M32 105C32 146 60 168 100 168C140 168 168 146 168 105" fill="#1E293B" stroke="#FBBF24" stroke-width="3"/>
                <path d="M50 132C64 148 136 148 150 132" stroke="#F59E0B" stroke-width="2" stroke-dasharray="6 6" opacity="0.5"/>
                <!-- Base -->
                <rect x="78" y="166" width="44" height="9" rx="4" fill="#D97706"/>
              </svg>
              <div class="mt-4 w-full space-y-2 text-center">
                <p class="text-sm font-bold text-amber-300">「今晚 23:30，北大周邊還有 6 家精選營業中」</p>
                <div class="flex flex-wrap justify-center gap-2 text-xs text-slate-400">
                  <span class="rounded-lg bg-slate-800/90 px-2.5 py-1">#北大宵夜銅板價</span>
                  <span class="rounded-lg bg-slate-800/90 px-2.5 py-1">#期末續命咖啡</span>
                  <span class="rounded-lg bg-slate-800/90 px-2.5 py-1">#三峽深夜滷味</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- (1) 主題與關鍵功能：3欄卡片 -->
      <div id="theme-features" class="mt-20 scroll-mt-24">
        <div class="mb-10 flex flex-col items-start justify-between gap-4 sm:flex-row sm:items-end">
          <div>
            <span class="text-xs font-bold uppercase tracking-widest text-amber-400">Section 01</span>
            <h2 class="mt-1 text-2xl font-extrabold text-white sm:text-3xl">行銷網站的「主題」與「關鍵功能」</h2>
          </div>
          <p class="max-w-md text-sm text-slate-400">主打「零門檻實作、高實用價值」，讓使用者從搜尋到決定吃哪家只需 30 秒。</p>
        </div>

        <div class="grid gap-6 md:grid-cols-3">
          <!-- Feature 1 -->
          <div class="group rounded-3xl border border-slate-800 bg-night-900/80 p-6 transition hover:-translate-y-1 hover:border-amber-400/50">
            <div class="mb-4 inline-flex h-12 w-12 items-center justify-center rounded-2xl bg-amber-400/15 text-amber-400">
              <svg class="h-6 w-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M9 20l-5.447-2.724A1 1 0 013 16.382V5.618a1 1 0 011.447-.894L9 7m0 13l6-3m-6 3V7m6 10l4.553 2.276A1 1 0 0021 18.382V7.618a1 1 0 00-.553-.894L15 4m0 13V4m0 0L9 7" />
              </svg>
            </div>
            <h3 class="text-lg font-bold text-white">嵌入式互動宵夜地圖</h3>
            <p class="mt-2 text-sm leading-relaxed text-slate-400">
              依地理位置與營業時段標記（可搭配 Google My Maps 嵌入），點擊地標即可查看招牌菜色與步行距離，降低深夜覓食踩雷率。
            </p>
          </div>

          <!-- Feature 2 -->
          <div class="group rounded-3xl border border-slate-800 bg-night-900/80 p-6 transition hover:-translate-y-1 hover:border-amber-400/50">
            <div class="mb-4 inline-flex h-12 w-12 items-center justify-center rounded-2xl bg-orange-400/15 text-orange-400">
              <svg class="h-6 w-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M7 7h.01M7 3h5c.512 0 1.024.195 1.414.586l7 7a2 2 0 010 2.828l-7 7a2 2 0 01-2.828 0l-7-7A1.994 1.994 0 013 12V7a4 4 0 014-4z" />
              </svg>
            </div>
            <h3 class="text-lg font-bold text-white">夜貓情境與價格標籤篩選</h3>
            <p class="mt-2 text-sm leading-relaxed text-slate-400">
              針對學生真實情境分類：「百元銅板價」、「半夜 2 點後」、「炸物滷味」、「期末讀書續命」，快速鎖定當下最需要的宵夜。
            </p>
          </div>

          <!-- Feature 3 -->
          <div class="group rounded-3xl border border-slate-800 bg-night-900/80 p-6 transition hover:-translate-y-1 hover:border-amber-400/50">
            <div class="mb-4 inline-flex h-12 w-12 items-center justify-center rounded-2xl bg-sky-400/15 text-sky-400">
              <svg class="h-6 w-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M8.684 13.342C8.886 12.938 9 12.482 9 12c0-.482-.114-.938-.316-1.342m0 2.684a3 3 0 110-2.684m0 2.684l6.632 3.316m-6.632-6l6.632-3.316m0 0a3 3 0 105.367-2.684 3 3 0 00-5.367 2.684zm0 9.316a3 3 0 105.368 2.684 3 3 0 00-5.368-2.684z" />
              </svg>
            </div>
            <h3 class="text-lg font-bold text-white">一鍵揪團與食記評分圖卡</h3>
            <p class="mt-2 text-sm leading-relaxed text-slate-400">
              清楚列出罪惡指數與 CP 值星等，並內建「複製 LINE 揪團文案」按鈕，自動帶入店名、時段與必點，大幅降低群組揪團門檻。
            </p>
          </div>
        </div>
      </div>

      <!-- 互動宵夜篩選器與店家卡片 -->
      <div id="interactive-map" class="mt-16 scroll-mt-24 rounded-3xl border border-slate-800 bg-night-900/70 p-6 sm:p-8">
        <div class="flex flex-col gap-4 md:flex-row md:items-center md:justify-between">
          <div>
            <h3 class="text-xl font-extrabold text-white sm:text-2xl">互動宵夜地圖篩選器（北大 / 三峽精選）</h3>
            <p class="mt-1 text-sm text-slate-400">點擊下方情境標籤即時篩選店家，點擊「複製 LINE 揪團文案」即可貼到群組約吃宵夜。</p>
          </div>
          <span id="store-count" class="inline-flex w-fit items-center rounded-full border border-amber-400/30 bg-amber-400/10 px-3.5 py-1 text-xs font-bold text-amber-300">
            顯示 6 間店家
          </span>
        </div>

        <!-- Filter Buttons -->
        <div id="filter-container" class="mt-6 flex flex-wrap gap-2.5">
          <button data-filter="all" class="filter-btn active rounded-xl bg-amber-400 px-4 py-2 text-sm font-bold text-slate-950 transition">全部</button>
          <button data-filter="budget" class="filter-btn rounded-xl border border-slate-700 bg-slate-800/80 px-4 py-2 text-sm font-semibold text-slate-200 transition hover:border-amber-400/50">百元銅板</button>
          <button data-filter="late" class="filter-btn rounded-xl border border-slate-700 bg-slate-800/80 px-4 py-2 text-sm font-semibold text-slate-200 transition hover:border-amber-400/50">半夜 2 點後</button>
          <button data-filter="fried" class="filter-btn rounded-xl border border-slate-700 bg-slate-800/80 px-4 py-2 text-sm font-semibold text-slate-200 transition hover:border-amber-400/50">炸物滷味</button>
          <button data-filter="cafe" class="filter-btn rounded-xl border border-slate-700 bg-slate-800/80 px-4 py-2 text-sm font-semibold text-slate-200 transition hover:border-amber-400/50">讀書咖啡廳</button>
        </div>

        <!-- Cards Grid -->
        <div id="store-grid" class="mt-8 grid gap-6 sm:grid-cols-2 lg:grid-cols-3">
          <!-- Populated dynamically by JavaScript -->
        </div>
      </div>
    </div>
  </section>

  <!-- 3. (2) 數位內容網站之「架構地圖」（Sitemap） -->
  <section id="sitemap" class="scroll-mt-20 border-t border-slate-800/80 bg-night-900/50 py-20">
    <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
      <div class="mb-12 text-center">
        <span class="text-xs font-bold uppercase tracking-widest text-amber-400">Section 02</span>
        <h2 class="mt-1 text-2xl font-extrabold text-white sm:text-3xl">數位內容網站之「架構地圖」（Sitemap）</h2>
        <p class="mx-auto mt-3 max-w-2xl text-sm text-slate-400 sm:text-base">
          清晰的兩層式資訊架構，確保學生在深夜滑手機時能以最少點擊次數找到目標內容。
        </p>
      </div>

      <!-- Visual Tree Root -->
      <div class="flex flex-col items-center">
        <div class="relative z-10 rounded-2xl border-2 border-amber-400 bg-gradient-to-r from-amber-400/20 to-orange-400/20 px-8 py-4 text-center shadow-lg shadow-amber-500/10">
          <span class="block text-xs font-bold uppercase tracking-widest text-amber-300">Root Node</span>
          <span class="text-lg font-black text-white">夜食指南 MidnightBites</span>
        </div>

        <!-- Vertical connector -->
        <div class="h-8 w-0.5 bg-slate-700"></div>

        <!-- Horizontal line (Desktop) -->
        <div class="hidden h-0.5 w-3/4 bg-slate-700 lg:block"></div>

        <!-- 4 Main Nodes Grid -->
        <div class="mt-4 grid w-full gap-6 sm:grid-cols-2 lg:mt-0 lg:grid-cols-4">
          <!-- Node 1 -->
          <div class="flex flex-col items-center">
            <div class="hidden h-6 w-0.5 bg-slate-700 lg:block"></div>
            <div class="w-full flex-1 rounded-3xl border border-slate-800 bg-night-850 p-5 shadow-xl transition hover:border-amber-400/40">
              <div class="mb-3 flex items-center justify-between">
                <span class="rounded-lg bg-amber-400/15 px-2.5 py-1 text-xs font-extrabold text-amber-300">01</span>
                <span class="text-xs font-medium text-slate-400">Home</span>
              </div>
              <h3 class="text-lg font-bold text-white">首頁</h3>
              <ul class="mt-4 space-y-2.5 text-sm text-slate-300">
                <li class="flex items-start gap-2"><span class="mt-1.5 h-1.5 w-1.5 shrink-0 rounded-full bg-amber-400"></span><span>主視覺 Banner</span></li>
                <li class="flex items-start gap-2"><span class="mt-1.5 h-1.5 w-1.5 shrink-0 rounded-full bg-amber-400"></span><span>核心互動地圖</span></li>
                <li class="flex items-start gap-2"><span class="mt-1.5 h-1.5 w-1.5 shrink-0 rounded-full bg-amber-400"></span><span>本週精選 Top 5</span></li>
                <li class="flex items-start gap-2"><span class="mt-1.5 h-1.5 w-1.5 shrink-0 rounded-full bg-amber-400"></span><span>讀者投稿牆</span></li>
              </ul>
            </div>
          </div>

          <!-- Node 2 -->
          <div class="flex flex-col items-center">
            <div class="hidden h-6 w-0.5 bg-slate-700 lg:block"></div>
            <div class="w-full flex-1 rounded-3xl border border-slate-800 bg-night-850 p-5 shadow-xl transition hover:border-orange-400/40">
              <div class="mb-3 flex items-center justify-between">
                <span class="rounded-lg bg-orange-400/15 px-2.5 py-1 text-xs font-extrabold text-orange-300">02</span>
                <span class="text-xs font-medium text-slate-400">Categories</span>
              </div>
              <h3 class="text-lg font-bold text-white">宵夜分類庫</h3>
              <ul class="mt-4 space-y-2.5 text-sm text-slate-300">
                <li class="flex items-start gap-2"><span class="mt-1.5 h-1.5 w-1.5 shrink-0 rounded-full bg-orange-400"></span><span>營業時段（24H / 02:00後）</span></li>
                <li class="flex items-start gap-2"><span class="mt-1.5 h-1.5 w-1.5 shrink-0 rounded-full bg-orange-400"></span><span>美食種類（炸物滷味 / 熱湯麵食 / 甜品豆漿）</span></li>
                <li class="flex items-start gap-2"><span class="mt-1.5 h-1.5 w-1.5 shrink-0 rounded-full bg-orange-400"></span><span>預算專區（銅板百元有找）</span></li>
              </ul>
            </div>
          </div>

          <!-- Node 3 -->
          <div class="flex flex-col items-center">
            <div class="hidden h-6 w-0.5 bg-slate-700 lg:block"></div>
            <div class="w-full flex-1 rounded-3xl border border-slate-800 bg-night-850 p-5 shadow-xl transition hover:border-sky-400/40">
              <div class="mb-3 flex items-center justify-between">
                <span class="rounded-lg bg-sky-400/15 px-2.5 py-1 text-xs font-extrabold text-sky-300">03</span>
                <span class="text-xs font-medium text-slate-400">Editorial</span>
              </div>
              <h3 class="text-lg font-bold text-white">特輯專欄</h3>
              <ul class="mt-4 space-y-2.5 text-sm text-slate-300">
                <li class="flex items-start gap-2"><span class="mt-1.5 h-1.5 w-1.5 shrink-0 rounded-full bg-sky-400"></span><span>期末考讀書續命地圖</span></li>
                <li class="flex items-start gap-2"><span class="mt-1.5 h-1.5 w-1.5 shrink-0 rounded-full bg-sky-400"></span><span>月底錢包哭泣特輯</span></li>
                <li class="flex items-start gap-2"><span class="mt-1.5 h-1.5 w-1.5 shrink-0 rounded-full bg-sky-400"></span><span>在地老饕避坑清單</span></li>
              </ul>
            </div>
          </div>

          <!-- Node 4 -->
          <div class="flex flex-col items-center">
            <div class="hidden h-6 w-0.5 bg-slate-700 lg:block"></div>
            <div class="w-full flex-1 rounded-3xl border border-slate-800 bg-night-850 p-5 shadow-xl transition hover:border-emerald-400/40">
              <div class="mb-3 flex items-center justify-between">
                <span class="rounded-lg bg-emerald-400/15 px-2.5 py-1 text-xs font-extrabold text-emerald-300">04</span>
                <span class="text-xs font-medium text-slate-400">About &amp; Community</span>
              </div>
              <h3 class="text-lg font-bold text-white">關於與合作</h3>
              <ul class="mt-4 space-y-2.5 text-sm text-slate-300">
                <li class="flex items-start gap-2"><span class="mt-1.5 h-1.5 w-1.5 shrink-0 rounded-full bg-emerald-400"></span><span>評測標準說明</span></li>
                <li class="flex items-start gap-2"><span class="mt-1.5 h-1.5 w-1.5 shrink-0 rounded-full bg-emerald-400"></span><span>推薦私房店家表單</span></li>
              </ul>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- 4. (3) 品牌內容行銷之「實際」效果呈現 -->
  <section id="results" class="scroll-mt-20 border-t border-slate-800/80 py-20">
    <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
      <div class="mb-10 flex flex-col items-start justify-between gap-4 sm:flex-row sm:items-end">
        <div>
          <span class="text-xs font-bold uppercase tracking-widest text-amber-400">Section 03</span>
          <h2 class="mt-1 text-2xl font-extrabold text-white sm:text-3xl">品牌內容行銷之「實際」效果呈現</h2>
          <p class="mt-2 text-xs text-slate-400">※ 期末提案展示用模擬數據（可替換為實際後台報表）</p>
        </div>
        <div class="rounded-xl border border-emerald-500/30 bg-emerald-500/10 px-4 py-2 text-xs font-bold text-emerald-300">
          四項核心指標均超越期中設定目標 ✓
        </div>
      </div>

      <!-- KPI Summary Cards (4 Cards) -->
      <div class="grid gap-5 sm:grid-cols-2 lg:grid-cols-4">
        <!-- KPI 1 -->
        <div class="rounded-3xl border border-slate-800 bg-night-900 p-6">
          <div class="flex items-center justify-between text-xs font-semibold text-slate-400">
            <span>指標 1｜瀏覽數 (PV)</span>
            <span class="rounded-full bg-emerald-500/15 px-2.5 py-0.5 text-emerald-300">達成率 128%</span>
          </div>
          <p class="mt-3 text-3xl font-black text-white">1,284 <span class="text-sm font-medium text-slate-400">人次</span></p>
          <p class="mt-1 text-xs text-slate-400">期中目標：首月 1,000 人次</p>
          <div class="mt-4 h-2 w-full overflow-hidden rounded-full bg-slate-800">
            <div class="h-full w-full rounded-full bg-gradient-to-r from-amber-400 to-orange-500"></div>
          </div>
        </div>

        <!-- KPI 2 -->
        <div class="rounded-3xl border border-slate-800 bg-night-900 p-6">
          <div class="flex items-center justify-between text-xs font-semibold text-slate-400">
            <span>指標 2｜分享數 (Shares)</span>
            <span class="rounded-full bg-emerald-500/15 px-2.5 py-0.5 text-emerald-300">達成率 127%</span>
          </div>
          <p class="mt-3 text-3xl font-black text-white">38 <span class="text-sm font-medium text-slate-400">次 / 篇</span></p>
          <p class="mt-1 text-xs text-slate-400">期中目標：平均 30 次 / 篇</p>
          <div class="mt-4 h-2 w-full overflow-hidden rounded-full bg-slate-800">
            <div class="h-full w-full rounded-full bg-gradient-to-r from-orange-400 to-rose-400"></div>
          </div>
        </div>

        <!-- KPI 3 -->
        <div class="rounded-3xl border border-slate-800 bg-night-900 p-6">
          <div class="flex items-center justify-between text-xs font-semibold text-slate-400">
            <span>指標 3｜GEO 黃金深夜造訪率</span>
            <span class="rounded-full bg-amber-400/15 px-2.5 py-0.5 text-amber-300">新指標達標</span>
          </div>
          <p class="mt-3 text-3xl font-black text-amber-300">62<span class="text-xl">%</span></p>
          <p class="mt-1 text-xs text-slate-400">21:00–03:00（目標 ≥ 55%）</p>
          <div class="mt-4 h-2 w-full overflow-hidden rounded-full bg-slate-800">
            <div class="h-full w-[62%] rounded-full bg-amber-400"></div>
          </div>
        </div>

        <!-- KPI 4 -->
        <div class="rounded-3xl border border-slate-800 bg-night-900 p-6">
          <div class="flex items-center justify-between text-xs font-semibold text-slate-400">
            <span>指標 4｜地圖導航落地率</span>
            <span class="rounded-full bg-sky-400/15 px-2.5 py-0.5 text-sky-300">互動轉換</span>
          </div>
          <p class="mt-3 text-3xl font-black text-sky-300">18.5<span class="text-xl">%</span></p>
          <p class="mt-1 text-xs text-slate-400">點擊導航或複製揪團文案</p>
          <div class="mt-4 h-2 w-full overflow-hidden rounded-full bg-slate-800">
            <div class="h-full w-[74%] rounded-full bg-sky-400"></div>
          </div>
        </div>
      </div>

      <!-- Charts Grid -->
      <div class="mt-8 grid gap-6 lg:grid-cols-12">
        <!-- Traffic Source Doughnut Chart -->
        <div class="rounded-3xl border border-slate-800 bg-night-900 p-6 lg:col-span-5">
          <h3 class="text-base font-bold text-white">流量來源比例分布</h3>
          <p class="mt-1 text-xs text-slate-400">社群引流與在地 SEO 關鍵字合計貢獻 85% 流量</p>
          <div class="relative mx-auto mt-6 h-64 w-full max-w-xs">
            <canvas id="trafficSourceChart"></canvas>
          </div>
          <p class="mt-4 text-center text-[11px] text-slate-500">期末提案展示用模擬數據</p>
        </div>

        <!-- 24H Traffic Line/Bar Chart -->
        <div class="rounded-3xl border border-slate-800 bg-night-900 p-6 lg:col-span-7">
          <div class="flex flex-col justify-between gap-2 sm:flex-row sm:items-center">
            <div>
              <h3 class="text-base font-bold text-white">24 小時造訪流量分布（GEO / 深夜指標驗證）</h3>
              <p class="mt-1 text-xs text-slate-400">黃色區段為 21:00–03:00 黃金深夜時段，佔全天總流量 62%</p>
            </div>
          </div>
          <div class="relative mt-6 h-64 w-full">
            <canvas id="hourlyTrafficChart"></canvas>
          </div>
          <p class="mt-4 text-right text-[11px] text-slate-500">期末提案展示用模擬數據</p>
        </div>
      </div>

      <!-- Top Shared Editorial Highlights -->
      <div class="mt-6 rounded-3xl border border-slate-800 bg-night-900/80 p-6">
        <h3 class="text-base font-bold text-white">高分享特輯表現 Top 2（拉動平均 38 次 / 篇）</h3>
        <div class="mt-4 grid gap-4 sm:grid-cols-2">
          <div class="flex items-center justify-between rounded-2xl border border-slate-800 bg-night-850 p-4">
            <div>
              <span class="text-xs font-bold text-amber-400">情緒共鳴特輯 #1</span>
              <p class="mt-0.5 text-sm font-bold text-white">期末考讀書續命地圖（插座 / 營業晚）</p>
            </div>
            <span class="rounded-xl bg-amber-400/15 px-3 py-1.5 text-sm font-extrabold text-amber-300">52 次分享</span>
          </div>
          <div class="flex items-center justify-between rounded-2xl border border-slate-800 bg-night-850 p-4">
            <div>
              <span class="text-xs font-bold text-orange-400">情緒共鳴特輯 #2</span>
              <p class="mt-0.5 text-sm font-bold text-white">月底錢包哭泣！百元飽腹宵夜特輯</p>
            </div>
            <span class="rounded-xl bg-orange-400/15 px-3 py-1.5 text-sm font-extrabold text-orange-300">46 次分享</span>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- 5. (4) 結論與未來展望 + 推薦私房宵夜表單 -->
  <section id="conclusion" class="scroll-mt-20 border-t border-slate-800/80 bg-night-900/50 py-20">
    <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
      <div class="mb-12 text-center">
        <span class="text-xs font-bold uppercase tracking-widest text-amber-400">Section 04</span>
        <h2 class="mt-1 text-2xl font-extrabold text-white sm:text-3xl">結論與未來展望</h2>
      </div>

      <!-- Conclusion Summary Box -->
      <div class="mx-auto max-w-4xl rounded-3xl border border-amber-400/30 bg-gradient-to-br from-amber-400/10 via-night-900 to-night-900 p-6 sm:p-8 text-center">
        <h3 class="text-lg font-extrabold text-amber-300 sm:text-xl">核心結論</h3>
        <p class="mt-3 text-sm leading-relaxed text-slate-200 sm:text-base">
          我們成功從大學生深夜覓食的真實痛點出發，結合在地 SEO 關鍵字與高共鳴情緒特輯，打造出低維護成本、高傳播力的數位內容行銷網站。透過數據驗證，網站成功建立「<span class="font-bold text-amber-300">線上內容 → 線下覓食</span>」的轉換價值，讓夜貓族不再踩雷。
        </p>
      </div>

      <!-- Future Roadmap (3 Cards) -->
      <div class="mt-10 grid gap-6 md:grid-cols-3">
        <div class="rounded-3xl border border-slate-800 bg-night-850 p-6">
          <span class="inline-block rounded-lg bg-amber-400/15 px-3 py-1 text-xs font-extrabold text-amber-300">短期｜1–3 個月</span>
          <h4 class="mt-4 text-lg font-bold text-white">社群共創擴充店家庫</h4>
          <p class="mt-2 text-sm leading-relaxed text-slate-400">
            開放「推薦私房店家」表單與讀者打卡回饋機制，持續補充最新營業時段與菜單資訊，目標擴充至 30+ 間在地店家。
          </p>
        </div>

        <div class="rounded-3xl border border-slate-800 bg-night-850 p-6">
          <span class="inline-block rounded-lg bg-orange-400/15 px-3 py-1 text-xs font-extrabold text-orange-300">中期｜3–6 個月</span>
          <h4 class="mt-4 text-lg font-bold text-white">在地店家異業合作</h4>
          <p class="mt-2 text-sm leading-relaxed text-slate-400">
            洽談 3–5 家北大/三峽宵夜名店合作，推出「出示夜食指南畫面即贈小菜或折價」專屬優惠碼，實際驗證帶客力。
          </p>
        </div>

        <div class="rounded-3xl border border-slate-800 bg-night-850 p-6">
          <span class="inline-block rounded-lg bg-sky-400/15 px-3 py-1 text-xs font-extrabold text-sky-300">長期｜6–12 個月</span>
          <h4 class="mt-4 text-lg font-bold text-white">商業變現與跨校拓展</h4>
          <p class="mt-2 text-sm leading-relaxed text-slate-400">
            導入外送平台聯盟行銷（Affiliate Links）建立永續收益，並將這套內容架構複製拓展至更多大學商圈。
          </p>
        </div>
      </div>

      <!-- Interactive Form: 推薦你的私房宵夜 -->
      <div class="mx-auto mt-14 max-w-2xl rounded-3xl border border-slate-800 bg-night-900 p-6 sm:p-8 shadow-2xl">
        <h3 class="text-xl font-extrabold text-white text-center">推薦你的私房宵夜 🍜</h3>
        <p class="mt-1 text-center text-sm text-slate-400">有半夜常吃的口袋名單嗎？填寫後將由編輯團隊優先實測收錄！（展示用前端表單）</p>

        <form id="recommend-form" class="mt-6 space-y-4">
          <div class="grid gap-4 sm:grid-cols-2">
            <div>
              <label for="shop-name" class="mb-1.5 block text-xs font-semibold text-slate-300">店名 *</label>
              <input id="shop-name" type="text" required placeholder="例如：阿明深夜鹽酥雞" class="w-full rounded-xl border border-slate-700 bg-night-950 px-4 py-2.5 text-sm text-white placeholder-slate-500 focus:border-amber-400 focus:outline-none focus:ring-1 focus:ring-amber-400" />
            </div>
            <div>
              <label for="shop-area" class="mb-1.5 block text-xs font-semibold text-slate-300">區域 *</label>
              <input id="shop-area" type="text" required placeholder="例如：北大側門 / 三峽老街" class="w-full rounded-xl border border-slate-700 bg-night-950 px-4 py-2.5 text-sm text-white placeholder-slate-500 focus:border-amber-400 focus:outline-none focus:ring-1 focus:ring-amber-400" />
            </div>
          </div>
          <div>
            <label for="shop-reason" class="mb-1.5 block text-xs font-semibold text-slate-300">推薦原因與必點 *</label>
            <textarea id="shop-reason" rows="3" required placeholder="例如：營業到凌晨兩點半，百元內可以吃很飽，推炸魷魚跟四季豆！" class="w-full rounded-xl border border-slate-700 bg-night-950 px-4 py-2.5 text-sm text-white placeholder-slate-500 focus:border-amber-400 focus:outline-none focus:ring-1 focus:ring-amber-400"></textarea>
          </div>
          <button type="submit" class="w-full rounded-xl bg-gradient-to-r from-amber-400 to-orange-400 py-3 text-sm font-extrabold text-slate-950 shadow-lg shadow-amber-500/20 transition hover:brightness-110 active:scale-[0.99]">
            送出推薦名單
          </button>
        </form>
      </div>
    </div>
  </section>

  <!-- 6. 頁尾 Footer -->
  <footer class="border-t border-slate-800 bg-night-950 py-10">
    <div class="mx-auto flex max-w-7xl flex-col items-center justify-between gap-4 px-4 text-center sm:flex-row sm:px-6 sm:text-left lg:px-8">
      <div>
        <p class="text-sm font-bold text-white">夜食指南 MidnightBites</p>
        <p class="mt-0.5 text-xs text-slate-400">© 2026 夜食指南 MidnightBites — 數位內容行銷期末專案展示。</p>
      </div>
      <div class="flex items-center gap-4 text-xs text-slate-400">
        <a href="#theme-features" class="hover:text-amber-400">主題與功能</a>
        <a href="#sitemap" class="hover:text-amber-400">架構地圖</a>
        <a href="#results" class="hover:text-amber-400">效果數據</a>
      </div>
    </div>
  </footer>

  <!-- JavaScript: Interactivity & Charts -->
  <script>
    // 1. Toast Notification Helper
    let toastTimer = null;
    function showToast(message) {
      const toast = document.getElementById('toast');
      const msg = document.getElementById('toast-message');
      msg.textContent = message;
      toast.classList.remove('hide');
      toast.classList.add('show');
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => {
        toast.classList.remove('show');
        toast.classList.add('hide');
      }, 2800);
    }

    // 2. Copy Text Helper (using document.execCommand('copy') for iFrame compatibility)
    function copyToClipboard(text) {
      try {
        const tempInput = document.createElement('textarea');
        tempInput.value = text;
        tempInput.style.position = 'fixed';
        tempInput.style.opacity = '0';
        document.body.appendChild(tempInput);
        tempInput.select();
        document.execCommand('copy');
        document.body.removeChild(tempInput);
        showToast('已複製 LINE 揪團文案，快去貼給室友！');
      } catch (err) {
        showToast('複製失敗，請手動選取文字複製');
      }
    }

    // 3. Mobile Menu Toggle
    const mobileMenuBtn = document.getElementById('mobile-menu-btn');
    const mobileMenu = document.getElementById('mobile-menu');
    mobileMenuBtn.addEventListener('click', () => {
      mobileMenu.classList.toggle('hidden');
    });
    document.querySelectorAll('.mobile-link').forEach(link => {
      link.addEventListener('click', () => mobileMenu.classList.add('hidden'));
    });

    // 4. Mock Data for 6 NTPU / Sanxia Midnight Food Spots
    const stores = [
      {
        name: '學府路深夜鹽酥雞',
        area: '北大側門商圈',
        hours: '18:30 – 02:30',
        price: 'NT$ 70 – 130',
        mustOrder: '無骨鹹酥雞、酥炸魷魚、四季豆',
        sin: 5,
        cp: 5,
        tags: ['budget', 'late', 'fried'],
        tagLabels: ['百元銅板', '半夜2點後', '炸物滷味'],
        emoji: '🍗'
      },
      {
        name: '三峽老饕加熱滷味',
        area: '大觀路附近',
        hours: '17:00 – 01:30',
        price: 'NT$ 65 – 110',
        mustOrder: '科學麵、手工甜不辣、鴨血豆腐',
        sin: 3,
        cp: 5,
        tags: ['budget', 'fried'],
        tagLabels: ['百元銅板', '炸物滷味'],
        emoji: '🍢'
      },
      {
        name: '夜光貓讀書咖啡廳',
        area: '國際一街',
        hours: '13:00 – 03:00',
        price: 'NT$ 120 – 190',
        mustOrder: '黑糖海鹽拿鐵、深夜起司貝果',
        sin: 2,
        cp: 4,
        tags: ['late', 'cafe'],
        tagLabels: ['半夜2點後', '讀書咖啡廳'],
        emoji: '☕'
      },
      {
        name: '永和古早味深夜豆漿',
        area: '復興路',
        hours: '20:00 – 09:00',
        price: 'NT$ 45 – 95',
        mustOrder: '起司蛋餅加蔥、冰豆漿紅茶',
        sin: 4,
        cp: 5,
        tags: ['budget', 'late'],
        tagLabels: ['百元銅板', '半夜2點後'],
        emoji: '🥛'
      },
      {
        name: '轉角炭烤雞排攤',
        area: '學成路',
        hours: '19:00 – 01:00',
        price: 'NT$ 85 – 120',
        mustOrder: '蜜汁炭烤雞排、百頁豆腐',
        sin: 5,
        cp: 4,
        tags: ['fried'],
        tagLabels: ['炸物滷味'],
        emoji: '🔥'
      },
      {
        name: '拾光靜謐插座書房',
        area: '大學路',
        hours: '14:00 – 02:30',
        price: 'NT$ 130 – 200',
        mustOrder: '手沖肯亞咖啡、抹茶生乳捲',
        sin: 3,
        cp: 4,
        tags: ['late', 'cafe'],
        tagLabels: ['半夜2點後', '讀書咖啡廳'],
        emoji: '📚'
      }
    ];

    function renderStars(count) {
      return '★'.repeat(count) + '☆'.repeat(5 - count);
    }

    function renderStores(filter) {
      const grid = document.getElementById('store-grid');
      const countBadge = document.getElementById('store-count');
      const filtered = filter === 'all' ? stores : stores.filter(s => s.tags.includes(filter));

      countBadge.textContent = `顯示 ${filtered.length} 間店家`;
      grid.innerHTML = filtered.map(store => {
        const lineText = `【夜食指南揪團】今晚要不要衝「${store.name}」(${store.area})？\n⏰ 營業：${store.hours}\n💰 價位：${store.price}\n🔥 必點：${store.mustOrder}`;
        return `
          <article class="flex flex-col justify-between rounded-2xl border border-slate-800 bg-night-950/90 p-5 transition hover:border-amber-400/50">
            <div>
              <div class="flex items-start justify-between gap-2">
                <div class="flex items-center gap-2.5">
                  <span class="flex h-10 w-10 items-center justify-center rounded-xl bg-amber-400/10 text-xl">${store.emoji}</span>
                  <div>
                    <h4 class="font-bold text-white">${store.name}</h4>
                    <p class="text-xs text-slate-400">${store.area}</p>
                  </div>
                </div>
                <span class="rounded-lg bg-slate-800 px-2 py-1 text-[11px] font-semibold text-amber-300 whitespace-nowrap">${store.price}</span>
              </div>

              <div class="mt-4 space-y-1.5 text-xs text-slate-300">
                <p><span class="text-slate-500">營業時間：</span>${store.hours}</p>
                <p><span class="text-slate-500">推薦必點：</span>${store.mustOrder}</p>
              </div>

              <div class="mt-3 flex flex-wrap gap-1.5">
                ${store.tagLabels.map(lbl => `<span class="rounded-md bg-slate-800/90 px-2 py-0.5 text-[11px] text-slate-300">#${lbl}</span>`).join('')}
              </div>

              <div class="mt-4 flex items-center justify-between border-t border-slate-800/80 pt-3 text-xs">
                <span class="text-slate-400">罪惡指數：<strong class="text-orange-400 tracking-wider">${renderStars(store.sin)}</strong></span>
                <span class="text-slate-400">CP值：<strong class="text-amber-300 tracking-wider">${renderStars(store.cp)}</strong></span>
              </div>
            </div>

            <button
              type="button"
              onclick='copyToClipboard(${JSON.stringify(lineText)})'
              class="mt-4 flex w-full items-center justify-center gap-2 rounded-xl border border-amber-400/40 bg-amber-400/10 py-2.5 text-xs font-bold text-amber-300 transition hover:bg-amber-400 hover:text-slate-950 active:scale-95"
            >
              <svg class="h-4 w-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M8 16H6a2 2 0 01-2-2V6a2 2 0 012-2h8a2 2 0 012 2v2m-6 12h8a2 2 0 002-2v-8a2 2 0 00-2-2h-8a2 2 0 00-2 2v8a2 2 0 002 2z" />
              </svg>
              複製 LINE 揪團文案
            </button>
          </article>
        `;
      }).join('');
    }

    // Filter Button Events
    document.querySelectorAll('.filter-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        document.querySelectorAll('.filter-btn').forEach(b => {
          b.classList.remove('active', 'bg-amber-400', 'text-slate-950', 'font-bold');
          b.classList.add('border', 'border-slate-700', 'bg-slate-800/80', 'text-slate-200', 'font-semibold');
        });
        btn.classList.add('active', 'bg-amber-400', 'text-slate-950', 'font-bold');
        btn.classList.remove('border', 'border-slate-700', 'bg-slate-800/80', 'text-slate-200', 'font-semibold');
        renderStores(btn.dataset.filter);
      });
    });

    // 5. Recommend Form Handler
    document.getElementById('recommend-form').addEventListener('submit', (e) => {
      e.preventDefault();
      const name = document.getElementById('shop-name').value.trim();
      e.target.reset();
      showToast(`感謝推薦「${name}」！編輯團隊將盡快前往實測。`);
    });

    // 6. Initialize Charts & Store Grid on Load
    window.addEventListener('DOMContentLoaded', () => {
      renderStores('all');

      // Doughnut Chart: 流量來源比例
      const ctxSource = document.getElementById('trafficSourceChart').getContext('2d');
      new Chart(ctxSource, {
        type: 'doughnut',
        data: {
          labels: ['社群引流 (IG / Threads)', '在地 SEO 關鍵字', '直接與論壇 (Dcard / LINE)'],
          datasets: [{
            data: [45, 40, 15],
            backgroundColor: ['#fbbf24', '#fb923c', '#38bdf8'],
            borderColor: '#111827',
            borderWidth: 4,
            hoverOffset: 6
          }]
        },
        options: {
          responsive: true,
          maintainAspectRatio: false,
          cutout: '62%',
          plugins: {
            legend: {
              position: 'bottom',
              labels: {
                color: '#cbd5e1',
                font: { family: 'Noto Sans TC, Inter, sans-serif', size: 12 },
                padding: 16
              }
            }
          }
        }
      });

      // Bar Chart: 24小時造訪流量分布
      const hours = ['00h','02h','04h','06h','08h','10h','12h','14h','16h','18h','20h','22h'];
      const visits = [165, 92, 24, 15, 18, 30, 62, 54, 48, 86, 130, 210];
      const barColors = hours.map((h) => (['00h','02h','20h','22h'].includes(h) ? '#fbbf24' : '#334155'));

      const ctxHourly = document.getElementById('hourlyTrafficChart').getContext('2d');
      new Chart(ctxHourly, {
        type: 'bar',
        data: {
          labels: hours,
          datasets: [{
            label: '造訪人次',
            data: visits,
            backgroundColor: barColors,
            borderRadius: 6,
            borderSkipped: false
          }]
        },
        options: {
          responsive: true,
          maintainAspectRatio: false,
          plugins: {
            legend: { display: false },
            tooltip: {
              backgroundColor: '#0f172a',
              titleColor: '#fbbf24',
              bodyColor: '#f8fafc',
              borderColor: '#334155',
              borderWidth: 1
            }
          },
          scales: {
            x: {
              grid: { display: false },
              ticks: { color: '#94a3b8', font: { size: 11 } }
            },
            y: {
              grid: { color: 'rgba(148, 163, 184, 0.12)' },
              ticks: { color: '#94a3b8', font: { size: 11 } }
            }
          }
        }
      });
    });
  </script>
</body>
</html>
