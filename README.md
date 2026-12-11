# <!DOCTYPE html>
<html lang="tr" class="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>FİNANS KOKPİTİ — PDF Ekstre &amp; Harcama Analizi</title>

  <!-- Fonts: Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet" />

  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', '-apple-system', 'sans-serif'],
          },
          colors: {
            bg: '#0B0D10',
            card: '#14181F',
            surface: '#1A2029',
            border: '#232934',
            gold: '#D4AF37',
          },
        },
      },
    };
  </script>

  <!-- Chart.js 4.x CDN -->
  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>

  <!-- PDF.js 3.11.174 CDN (Client-Side Yapı Kredi PDF Parsing) -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js"></script>

  <style>
    body {
      background-color: #0B0D10;
      color: #F3F4F6;
      font-family: 'Inter', system-ui, -apple-system, sans-serif;
      -webkit-font-smoothing: antialiased;
    }
    .tabular-nums {
      font-variant-numeric: tabular-nums;
    }
    ::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    ::-webkit-scrollbar-track {
      background: #0B0D10;
    }
    ::-webkit-scrollbar-thumb {
      background: #232934;
      border-radius: 9999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #333C4D;
    }
  </style>
</head>
<body class="min-h-screen bg-[#0B0D10] text-gray-100 selection:bg-[#D4AF37]/30 selection:text-[#D4AF37]">

  <!-- Global Full-Window Drag & Drop Overlay -->
  <div id="globalDropOverlay" class="pointer-events-none fixed inset-0 z-50 hidden items-center justify-center bg-[#0B0D10]/90 backdrop-blur-md transition-opacity">
    <div class="mx-4 flex max-w-lg flex-col items-center rounded-2xl border-2 border-dashed border-[#D4AF37] bg-[#14181F] px-10 py-12 text-center shadow-2xl">
      <div class="mb-4 flex h-14 w-14 items-center justify-center rounded-xl border border-[#D4AF37]/40 bg-[#D4AF37]/10 text-[#D4AF37]">
        <svg class="h-7 w-7" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6">
          <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"></path>
          <polyline points="17 8 12 3 7 8"></polyline>
          <line x1="12" y1="3" x2="12" y2="15"></line>
        </svg>
      </div>
      <h2 class="text-lg font-semibold text-white">PDF veya JSON Ekstre Dosyalarını Buraya Bırakın</h2>
      <p class="mt-1.5 text-xs text-gray-400">Yapı Kredi KoçAilem Worldcard (TL / EUR) PDF ekstreleri tarayıcınızda yerel olarak ayrıştırılır.</p>
    </div>
  </div>

  <!-- Toast Notification -->
  <div id="toast" class="fixed top-5 right-5 z-50 hidden max-w-sm rounded-xl border border-[#232934] bg-[#14181F] px-4 py-3 text-sm text-gray-100 shadow-2xl">
    <div class="flex items-center gap-2.5">
      <span id="toastDot" class="h-2 w-2 shrink-0 rounded-full bg-[#34D399]"></span>
      <span id="toastMsg">Bildirim</span>
    </div>
  </div>

  <!-- Top Sticky Header -->
  <header class="sticky top-0 z-40 border-b border-[#232934] bg-[#0B0D10]/92 backdrop-blur-md">
    <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
      <div class="flex flex-col gap-3 py-3.5 lg:flex-row lg:items-center lg:justify-between">
        <div class="flex items-center justify-between gap-4">
          <div class="flex items-center gap-3">
            <!-- Geometric Gold SVG Emblem -->
            <div class="flex h-9 w-9 shrink-0 items-center justify-center rounded-xl border border-[#D4AF37]/40 bg-[#D4AF37]/10">
              <svg class="h-5 w-5 text-[#D4AF37]" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7">
                <polygon points="12 2 22 12 12 22 2 12 12 2"></polygon>
                <circle cx="12" cy="12" r="2.5" fill="currentColor"></circle>
              </svg>
            </div>
            <div>
              <h1 class="text-base font-semibold tracking-tight text-white sm:text-lg">
                FİNANS KOKPİTİ
              </h1>
              <p id="headerSubtitle" class="text-[11px] text-gray-400">
                Yapı Kredi KoçAilem Worldcard • 14 Dönem
              </p>
            </div>
          </div>

          <!-- Mobile Upload Button -->
          <label class="inline-flex cursor-pointer items-center gap-1.5 rounded-lg bg-[#D4AF37] px-3 py-2 text-xs font-semibold text-[#0B0D10] transition hover:opacity-90 lg:hidden">
            <span>+ PDF Yükle</span>
            <input type="file" accept=".pdf,.json" multiple onchange="handleFileInput(event)" class="hidden" />
          </label>
        </div>

        <!-- 4 Navigation Tabs + Desktop Upload Button -->
        <div class="flex flex-wrap items-center justify-between gap-3">
          <nav class="flex flex-1 overflow-x-auto rounded-xl border border-[#232934] bg-[#14181F] p-1 lg:flex-none" aria-label="Ana Sekmeler">
            <button onclick="switchTab('overview')" id="tabBtn-overview" class="tab-btn whitespace-nowrap rounded-lg px-3 py-1.5 text-xs font-medium transition">Genel Bakış</button>
            <button onclick="switchTab('transactions')" id="tabBtn-transactions" class="tab-btn whitespace-nowrap rounded-lg px-3 py-1.5 text-xs font-medium transition">İşlemler &amp; Düzenleme</button>
            <button onclick="switchTab('cards')" id="tabBtn-cards" class="tab-btn whitespace-nowrap rounded-lg px-3 py-1.5 text-xs font-medium transition">Kartlar &amp; İşletmeler</button>
            <button onclick="switchTab('manage')" id="tabBtn-manage" class="tab-btn whitespace-nowrap rounded-lg px-3 py-1.5 text-xs font-medium transition">Ekstre Yönetimi &amp; Yedek</button>
          </nav>

          <label class="hidden cursor-pointer items-center gap-2 rounded-xl bg-[#D4AF37] px-4 py-2 text-xs font-semibold text-[#0B0D10] shadow-lg shadow-[#D4AF37]/10 transition hover:opacity-90 lg:inline-flex">
            <svg class="h-3.5 w-3.5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2">
              <line x1="12" y1="5" x2="12" y2="19"></line>
              <line x1="5" y1="12" x2="19" y2="12"></line>
            </svg>
            <span>+ PDF Ekstre Yükle</span>
            <input type="file" accept=".pdf,.json" multiple onchange="handleFileInput(event)" class="hidden" />
          </label>
        </div>
      </div>
    </div>
  </header>

  <!-- Persistent Global Filter Bar -->
  <section class="border-b border-[#232934] bg-[#14181F]/65">
    <div class="mx-auto max-w-7xl px-4 py-3 sm:px-6 lg:px-8">
      <div class="flex flex-wrap items-center justify-between gap-3">

        <!-- Period Selector Dropdown -->
        <div class="flex items-center gap-2">
          <span class="text-[11px] font-medium uppercase tracking-wider text-gray-400">Dönem:</span>
          <select id="globalPeriodSelect" onchange="setPeriodFilter(this.value)" class="rounded-lg border border-[#232934] bg-[#0B0D10] px-3 py-1.5 text-xs font-medium text-gray-100 focus:border-[#D4AF37] focus:outline-none">
            <option value="all">Tüm Dönemler</option>
          </select>
        </div>

        <!-- Scope Toggle -->
        <div class="flex items-center gap-2">
          <span class="text-[11px] font-medium uppercase tracking-wider text-gray-400">Kapsam:</span>
          <div class="flex rounded-lg border border-[#232934] bg-[#0B0D10] p-0.5">
            <button onclick="setSpendScope('all')" id="scope-all" class="scope-btn rounded-md px-2.5 py-1 text-xs font-medium transition">Tümü</button>
            <button onclick="setSpendScope('routine')" id="scope-routine" class="scope-btn rounded-md px-2.5 py-1 text-xs font-medium transition">Sadece Rutin Yaşam</button>
            <button onclick="setSpendScope('oneoff')" id="scope-oneoff" class="scope-btn rounded-md px-2.5 py-1 text-xs font-medium transition">Sadece Tek Seferlik</button>
          </div>
        </div>

        <!-- Live EUR/TL Rate + Include EUR + Monthly Budget Target -->
        <div class="flex flex-wrap items-center gap-2.5">
          <label class="flex cursor-pointer items-center gap-2 rounded-lg border border-[#232934] bg-[#0B0D10] px-2.5 py-1.5 text-xs text-gray-300">
            <input type="checkbox" id="includeEurCheckbox" checked onchange="toggleIncludeEur()" class="h-3.5 w-3.5 rounded border-gray-600 bg-[#14181F] accent-[#34D399]" />
            <span>EUR'yu TL'ye Dahil Et</span>
          </label>

          <div class="flex items-center gap-1.5 rounded-lg border border-[#232934] bg-[#0B0D10] px-2.5 py-1">
            <span class="text-[11px] text-gray-400">EUR/TL:</span>
            <input type="number" id="eurRateInput" step="0.05" min="1" value="57.45" oninput="updateEurRate(this.value)" class="tabular-nums w-16 bg-transparent text-right text-xs font-semibold text-[#34D399] focus:outline-none" />
          </div>

          <div class="flex items-center gap-1.5 rounded-lg border border-[#232934] bg-[#0B0D10] px-2.5 py-1">
            <span class="text-[11px] text-gray-400">Hedef:</span>
            <input type="number" id="budgetTargetInput" step="1000" min="0" value="30000" oninput="updateBudgetTarget(this.value)" class="tabular-nums w-20 bg-transparent text-right text-xs font-semibold text-[#D4AF37] focus:outline-none" />
            <span class="text-[11px] text-gray-500">TL</span>
          </div>
        </div>

      </div>
    </div>
  </section>

  <!-- Main Content -->
  <main class="mx-auto max-w-7xl px-4 py-6 sm:px-6 lg:px-8">

    <!-- ==================== TAB 1: GENEL BAKIŞ ==================== -->
    <div id="panel-overview" class="tab-panel space-y-6">

      <!-- 4 KPI Cards -->
      <div class="grid grid-cols-1 gap-4 sm:grid-cols-2 lg:grid-cols-4">
        <div class="rounded-xl border border-[#232934] bg-[#14181F] p-5">
          <div class="flex items-center justify-between">
            <span class="text-[11px] font-medium uppercase tracking-wider text-gray-400">Toplam Harcama</span>
            <span class="h-2 w-2 rounded-full bg-[#D4AF37]"></span>
          </div>
          <div id="kpiTotal" class="tabular-nums mt-2 text-2xl font-bold text-white">--</div>
          <div id="kpiTotalSub" class="tabular-nums mt-1.5 text-xs text-gray-400">--</div>
        </div>

        <div class="rounded-xl border border-[#232934] bg-[#14181F] p-5">
          <div class="flex items-center justify-between">
            <span class="text-[11px] font-medium uppercase tracking-wider text-gray-400">Aylık Ortalama &amp; Sapma</span>
            <span class="h-2 w-2 rounded-full bg-[#38BDF8]"></span>
          </div>
          <div id="kpiAvg" class="tabular-nums mt-2 text-2xl font-bold text-white">--</div>
          <div id="kpiAvgSub" class="tabular-nums mt-1.5 text-xs text-gray-400">--</div>
        </div>

        <div class="rounded-xl border border-[#232934] bg-[#14181F] p-5">
          <div class="flex items-center justify-between">
            <span class="text-[11px] font-medium uppercase tracking-wider text-gray-400">Rutin Yaşam / Tek Seferlik</span>
            <span class="h-2 w-2 rounded-full bg-[#34D399]"></span>
          </div>
          <div id="kpiRatio" class="tabular-nums mt-2 text-2xl font-bold text-white">--</div>
          <div id="kpiRatioSub" class="tabular-nums mt-1.5 text-xs text-gray-400">--</div>
        </div>

        <div class="rounded-xl border border-[#232934] bg-[#14181F] p-5">
          <div class="flex items-center justify-between">
            <span class="text-[11px] font-medium uppercase tracking-wider text-gray-400">İşlem &amp; Dönem Sayısı</span>
            <span class="h-2 w-2 rounded-full bg-[#A78BFA]"></span>
          </div>
          <div id="kpiCount" class="tabular-nums mt-2 text-2xl font-bold text-white">--</div>
          <div id="kpiCountSub" class="tabular-nums mt-1.5 text-xs text-gray-400">--</div>
        </div>
      </div>

      <!-- Monthly Trend Stacked Bar Chart -->
      <div class="rounded-xl border border-[#232934] bg-[#14181F] p-5">
        <div class="mb-4 flex flex-col justify-between gap-2 sm:flex-row sm:items-center">
          <div>
            <h2 class="text-base font-semibold text-white">Aylık Harcama Trendi (TL)</h2>
            <p class="text-xs text-gray-400">Bir ay sütununa tıklayarak tüm dashboard'u o aya filtreleyebilirsiniz (tekrar tıklamak sıfırlar).</p>
          </div>
          <div class="flex flex-wrap items-center gap-3 text-xs text-gray-400">
            <span class="flex items-center gap-1.5"><span class="h-2.5 w-2.5 rounded-sm bg-[#38BDF8]"></span>Rutin Yaşam</span>
            <span class="flex items-center gap-1.5"><span class="h-2.5 w-2.5 rounded-sm bg-[#D4AF37]"></span>Tek Seferlik</span>
            <span class="flex items-center gap-1.5"><span class="h-2.5 w-2.5 rounded-sm bg-[#34D399]"></span>EUR (TL)</span>
          </div>
        </div>
        <div class="relative h-72 w-full sm:h-80">
          <canvas id="monthlyTrendChart"></canvas>
        </div>
      </div>

      <!-- Category Donut + Table + Adjacent Category Monthly Trend Line Chart -->
      <div class="grid grid-cols-1 gap-6 lg:grid-cols-12">
        <div class="rounded-xl border border-[#232934] bg-[#14181F] p-5 lg:col-span-7">
          <div class="mb-4 flex items-center justify-between">
            <div>
              <h2 class="text-base font-semibold text-white">Kategori Bazlı Dağılım</h2>
              <p class="text-xs text-gray-400">Aylık trendini görmek için bir kategoriye tıklayın.</p>
            </div>
            <span id="catTotalBadge" class="tabular-nums rounded-lg border border-[#232934] bg-[#0B0D10] px-2.5 py-1 text-xs font-semibold text-[#D4AF37]">--</span>
          </div>

          <div class="grid grid-cols-1 items-center gap-6 sm:grid-cols-12">
            <div class="relative h-56 sm:col-span-5">
              <canvas id="categoryDonutChart"></canvas>
            </div>
            <div class="max-h-64 overflow-y-auto pr-1 sm:col-span-7">
              <table class="w-full text-left text-xs">
                <thead class="sticky top-0 bg-[#14181F] text-[11px] uppercase tracking-wider text-gray-500">
                  <tr class="border-b border-[#232934]">
                    <th class="pb-2 font-medium">Kategori</th>
                    <th class="pb-2 text-right font-medium">Tutar</th>
                    <th class="pb-2 text-right font-medium">Pay</th>
                  </tr>
                </thead>
                <tbody id="categoryTableBody" class="divide-y divide-[#232934]/60"></tbody>
              </table>
            </div>
          </div>
        </div>

        <div class="rounded-xl border border-[#232934] bg-[#14181F] p-5 lg:col-span-5">
          <div class="mb-3 flex items-center justify-between">
            <div>
              <h2 class="text-base font-semibold text-white">Kategori Aylık Trendi</h2>
              <p id="selectedCatSubtitle" class="text-xs font-medium text-[#D4AF37]">Yeme-İçme</p>
            </div>
            <span id="selectedCatTotal" class="tabular-nums text-xs font-semibold text-gray-300">--</span>
          </div>
          <div class="relative h-64 w-full">
            <canvas id="categoryTrendChart"></canvas>
          </div>
        </div>
      </div>

    </div>

    <!-- ==================== TAB 2: İŞLEMLER & DÜZENLEME ==================== -->
    <div id="panel-transactions" class="tab-panel hidden space-y-5">
      <div class="rounded-xl border border-[#232934] bg-[#14181F] p-5">
        <div class="mb-4 flex flex-col justify-between gap-3 lg:flex-row lg:items-center">
          <div>
            <h2 class="text-base font-semibold text-white">İşlemler &amp; Satır İçi Düzenleme</h2>
            <p class="mt-0.5 text-xs text-gray-400">Herhangi bir işlemin kategorisini veya Rutin/Tek Seferlik durumunu doğrudan tablodan değiştirin; tüm grafikler anında güncellenir.</p>
          </div>
          <div class="flex flex-wrap items-center gap-2">
            <button onclick="openManualModal()" class="rounded-lg bg-[#D4AF37] px-3.5 py-2 text-xs font-semibold text-[#0B0D10] transition hover:opacity-90">
              + Manuel İşlem Ekle
            </button>
            <button onclick="exportTransactionsCsv()" class="rounded-lg border border-[#232934] bg-[#0B0D10] px-3.5 py-2 text-xs font-medium text-gray-200 transition hover:border-gray-500">
              CSV İndir
            </button>
          </div>
        </div>

        <!-- Filters -->
        <div class="mb-4 grid grid-cols-1 gap-3 sm:grid-cols-2 lg:grid-cols-5">
          <input type="text" id="txnSearch" oninput="renderTransactionsTable()" placeholder="İşletme veya tarih ara..." class="rounded-lg border border-[#232934] bg-[#0B0D10] px-3 py-2 text-xs text-gray-100 placeholder-gray-500 focus:border-[#D4AF37] focus:outline-none lg:col-span-2" />
          <select id="txnCatFilter" onchange="renderTransactionsTable()" class="rounded-lg border border-[#232934] bg-[#0B0D10] px-3 py-2 text-xs text-gray-200 focus:border-[#D4AF37] focus:outline-none">
            <option value="all">Tüm Kategoriler</option>
          </select>
          <select id="txnCardFilter" onchange="renderTransactionsTable()" class="rounded-lg border border-[#232934] bg-[#0B0D10] px-3 py-2 text-xs text-gray-200 focus:border-[#D4AF37] focus:outline-none">
            <option value="all">Tüm Kartlar</option>
          </select>
          <select id="txnTypeFilter" onchange="renderTransactionsTable()" class="rounded-lg border border-[#232934] bg-[#0B0D10] px-3 py-2 text-xs text-gray-200 focus:border-[#D4AF37] focus:outline-none">
            <option value="all">Rutin &amp; Tek Seferlik</option>
            <option value="routine">Sadece Rutin</option>
            <option value="oneoff">Sadece Tek Seferlik</option>
          </select>
        </div>

        <!-- Table -->
        <div class="overflow-x-auto rounded-lg border border-[#232934]">
          <table class="w-full text-left text-xs">
            <thead class="border-b border-[#232934] bg-[#0B0D10] text-[11px] uppercase tracking-wider text-gray-400">
              <tr>
                <th class="cursor-pointer px-3.5 py-3 font-medium hover:text-white" onclick="sortTransactions('d')">Tarih / Dönem</th>
                <th class="cursor-pointer px-3.5 py-3 font-medium hover:text-white" onclick="sortTransactions('m')">İşletme</th>
                <th class="px-3.5 py-3 font-medium">Kategori (Düzenlenebilir)</th>
                <th class="px-3.5 py-3 font-medium">Kart</th>
                <th class="px-3.5 py-3 font-medium">Tür</th>
                <th class="cursor-pointer px-3.5 py-3 text-right font-medium hover:text-white" onclick="sortTransactions('tl')">Tutar (TL)</th>
              </tr>
            </thead>
            <tbody id="txnTableBody" class="divide-y divide-[#232934]/70 bg-[#14181F]"></tbody>
          </table>
        </div>

        <div class="mt-3 flex flex-wrap items-center justify-between gap-2 text-xs text-gray-400">
          <span id="txnCountInfo">--</span>
          <span id="txnSumInfo" class="tabular-nums font-semibold text-gray-100">--</span>
        </div>
      </div>
    </div>

    <!-- ==================== TAB 3: KARTLAR & İŞLETMELER ==================== -->
    <div id="panel-cards" class="tab-panel hidden space-y-6">
      <div class="grid grid-cols-1 gap-6 lg:grid-cols-12">
        <div class="rounded-xl border border-[#232934] bg-[#14181F] p-5 lg:col-span-7">
          <h2 class="mb-1 text-base font-semibold text-white">Kart Bazlı Harcama Dağılımı</h2>
          <p class="mb-4 text-xs text-gray-400">Seçili dönem ve kur ayarlarına göre kartların net TL hacmi.</p>
          <div class="relative h-64 w-full">
            <canvas id="cardsBarChart"></canvas>
          </div>
        </div>
        <div class="rounded-xl border border-[#232934] bg-[#14181F] p-5 lg:col-span-5">
          <h2 class="mb-4 text-base font-semibold text-white">Kart Özetleri</h2>
          <div id="cardStatsList" class="space-y-3.5"></div>
        </div>
      </div>

      <div class="rounded-xl border border-[#232934] bg-[#14181F] p-5">
        <div class="mb-4 flex flex-col justify-between gap-2 sm:flex-row sm:items-center">
          <div>
            <h2 class="text-base font-semibold text-white">En Çok Harcama Yapılan 20 İşletme</h2>
            <p id="merchantsSourceNote" class="text-xs text-gray-400">Tüm dönemler genelinde birleştirilmiş net harcama sıralaması.</p>
          </div>
          <span class="rounded-lg border border-[#232934] bg-[#0B0D10] px-2.5 py-1 text-xs text-gray-400">İlk 20 İşletme</span>
        </div>
        <div id="topMerchantsGrid" class="grid grid-cols-1 gap-x-8 gap-y-3 md:grid-cols-2"></div>
      </div>
    </div>

    <!-- ==================== TAB 4: EKSTRE YÖNETİMİ & YEDEK ==================== -->
    <div id="panel-manage" class="tab-panel hidden space-y-6">
      <!-- Dedicated Drag & Drop Zone -->
      <div class="rounded-xl border border-[#232934] bg-[#14181F] p-6">
        <div id="manageDropZone" class="flex flex-col items-center justify-center rounded-xl border-2 border-dashed border-[#232934] bg-[#0B0D10] px-6 py-10 text-center transition hover:border-[#D4AF37]/70">
          <div class="mb-3 flex h-12 w-12 items-center justify-center rounded-xl border border-[#D4AF37]/40 bg-[#D4AF37]/10 text-[#D4AF37]">
            <svg class="h-6 w-6" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6">
              <path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"></path>
              <polyline points="14 2 14 8 20 8"></polyline>
              <line x1="12" y1="18" x2="12" y2="12"></line>
              <line x1="9" y1="15" x2="15" y2="15"></line>
            </svg>
          </div>
          <h2 class="text-base font-semibold text-white">Yapı Kredi KoçAilem PDF Ekstrelerini Sürükleyip Bırakın</h2>
          <p class="mt-1 max-w-md text-xs text-gray-400">
            TL ve EUR ekstrelerinizi tek tek veya toplu olarak yükleyebilirsiniz. Tüm ayrıştırma işlemi %100 tarayıcınızda (PDF.js) yapılır, verileriniz hiçbir sunucuya gönderilmez.
          </p>
          <div class="mt-5 flex flex-wrap justify-center gap-3">
            <label class="cursor-pointer rounded-lg bg-[#D4AF37] px-4 py-2 text-xs font-semibold text-[#0B0D10] transition hover:opacity-90">
              <span>PDF veya JSON Dosyası Seç</span>
              <input type="file" accept=".pdf,.json" multiple onchange="handleFileInput(event)" class="hidden" />
            </label>
          </div>
        </div>

        <div class="mt-5 flex flex-wrap items-center justify-between gap-3 border-t border-[#232934] pt-4">
          <div class="text-xs text-gray-400" id="storageStatusText">Yerel depolama (localStorage) aktif.</div>
          <div class="flex flex-wrap items-center gap-2">
            <button onclick="exportFullJson()" class="rounded-lg border border-[#232934] bg-[#0B0D10] px-3 py-1.5 text-xs font-medium text-gray-200 hover:border-gray-500">
              Tüm Veriyi JSON Yedekle
            </button>
            <label class="cursor-pointer rounded-lg border border-[#232934] bg-[#0B0D10] px-3 py-1.5 text-xs font-medium text-gray-200 hover:border-gray-500">
              <span>JSON Yedek Geri Yükle</span>
              <input type="file" accept=".json" onchange="handleFileInput(event)" class="hidden" />
            </label>
            <button id="resetBaselineBtn" onclick="resetToBaseline()" class="rounded-lg border border-red-500/40 bg-red-500/10 px-3 py-1.5 text-xs font-medium text-red-400 hover:bg-red-500/20">
              Başlangıç Verisine Sıfırla
            </button>
          </div>
        </div>
      </div>

      <!-- Loaded Periods Management Table -->
      <div class="rounded-xl border border-[#232934] bg-[#14181F] p-5">
        <div class="mb-4 flex items-center justify-between">
          <div>
            <h2 class="text-base font-semibold text-white">Yüklü Ekstre Dönemleri</h2>
            <p class="text-xs text-gray-400">Herhangi bir dönemi silebilir veya üzerine yeni PDF sürükleyerek güncelleyebilirsiniz.</p>
          </div>
          <span id="periodsCountBadge" class="tabular-nums rounded-lg border border-[#232934] bg-[#0B0D10] px-2.5 py-1 text-xs text-gray-300">--</span>
        </div>

        <div class="overflow-x-auto rounded-lg border border-[#232934]">
          <table class="w-full text-left text-xs">
            <thead class="border-b border-[#232934] bg-[#0B0D10] text-[11px] uppercase tracking-wider text-gray-400">
              <tr>
                <th class="px-4 py-3 font-medium">Dönem</th>
                <th class="px-4 py-3 font-medium">Kesim Tarihi</th>
                <th class="px-4 py-3 text-right font-medium">TL Toplam</th>
                <th class="px-4 py-3 text-right font-medium">EUR Toplam</th>
                <th class="px-4 py-3 text-right font-medium">İşlem</th>
                <th class="px-4 py-3 font-medium">Kaynak</th>
                <th class="px-4 py-3 text-right font-medium">İşlem</th>
              </tr>
            </thead>
            <tbody id="periodsManageBody" class="divide-y divide-[#232934]/70 bg-[#14181F]"></tbody>
          </table>
        </div>
      </div>
    </div>

  </main>

  <!-- ==================== MODAL: PDF IMPORT PREVIEW & RECONCILIATION ==================== -->
  <div id="importModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/80 p-4 backdrop-blur-sm">
    <div class="flex max-h-[90vh] w-full max-w-4xl flex-col overflow-hidden rounded-2xl border border-[#232934] bg-[#14181F] shadow-2xl">
      <div class="flex items-center justify-between border-b border-[#232934] px-6 py-4">
        <div>
          <h2 class="text-base font-semibold text-white">Ekstre Önizleme &amp; Mutabakat</h2>
          <p class="text-xs text-gray-400">Ayrıştırılan işlemleri kontrol edin, gerekirse kategori veya Tek Seferlik durumunu düzenleyip kaydedin.</p>
        </div>
        <button onclick="closeImportModal()" class="rounded-lg border border-[#232934] bg-[#0B0D10] p-1.5 text-gray-400 hover:text-white" aria-label="Kapat">
          <svg class="h-4 w-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8">
            <line x1="18" y1="6" x2="6" y2="18"></line>
            <line x1="6" y1="6" x2="18" y2="18"></line>
          </svg>
        </button>
      </div>

      <div id="importPreviewBody" class="flex-1 space-y-5 overflow-y-auto p-6"></div>

      <div class="flex items-center justify-between border-t border-[#232934] bg-[#0B0D10]/70 px-6 py-4">
        <span id="importSummaryFooter" class="text-xs text-gray-400">--</span>
        <div class="flex items-center gap-2.5">
          <button onclick="closeImportModal()" class="rounded-lg border border-[#232934] bg-[#14181F] px-4 py-2 text-xs font-medium text-gray-300 hover:text-white">Vazgeç</button>
          <button onclick="commitPendingImports()" class="rounded-lg bg-[#D4AF37] px-5 py-2 text-xs font-semibold text-[#0B0D10] transition hover:opacity-90">Dashboard'a Kaydet</button>
        </div>
      </div>
    </div>
  </div>

  <!-- ==================== MODAL: MANUAL EXPENSE ENTRY ==================== -->
  <div id="manualModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/80 p-4 backdrop-blur-sm">
    <div class="w-full max-w-md rounded-2xl border border-[#232934] bg-[#14181F] p-6 shadow-2xl">
      <div class="mb-4 flex items-center justify-between">
        <h2 class="text-base font-semibold text-white">Manuel İşlem Ekle</h2>
        <button onclick="closeManualModal()" class="rounded-lg border border-[#232934] bg-[#0B0D10] p-1.5 text-gray-400 hover:text-white" aria-label="Kapat">
          <svg class="h-4 w-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8">
            <line x1="18" y1="6" x2="6" y2="18"></line>
            <line x1="6" y1="6" x2="18" y2="18"></line>
          </svg>
        </button>
      </div>

      <div class="space-y-3">
        <div class="grid grid-cols-2 gap-3">
          <div>
            <label class="mb-1 block text-[11px] text-gray-400">Tarih</label>
            <input type="date" id="manDate" class="w-full rounded-lg border border-[#232934] bg-[#0B0D10] px-3 py-2 text-xs text-gray-100 focus:border-[#D4AF37] focus:outline-none" />
          </div>
          <div>
            <label class="mb-1 block text-[11px] text-gray-400">Dönem (YYYY-AA)</label>
            <input type="month" id="manPeriod" class="w-full rounded-lg border border-[#232934] bg-[#0B0D10] px-3 py-2 text-xs text-gray-100 focus:border-[#D4AF37] focus:outline-none" />
          </div>
        </div>
        <div>
          <label class="mb-1 block text-[11px] text-gray-400">İşletme / Açıklama</label>
          <input type="text" id="manMerchant" placeholder="ör. Carrefour Levent veya AJet Uçuş" class="w-full rounded-lg border border-[#232934] bg-[#0B0D10] px-3 py-2 text-xs text-gray-100 focus:border-[#D4AF37] focus:outline-none" />
        </div>
        <div class="grid grid-cols-2 gap-3">
          <div>
            <label class="mb-1 block text-[11px] text-gray-400">Tutar</label>
            <input type="number" step="0.01" id="manAmount" placeholder="0.00" class="tabular-nums w-full rounded-lg border border-[#232934] bg-[#0B0D10] px-3 py-2 text-xs text-gray-100 focus:border-[#D4AF37] focus:outline-none" />
          </div>
          <div>
            <label class="mb-1 block text-[11px] text-gray-400">Para Birimi</label>
            <select id="manCurrency" class="w-full rounded-lg border border-[#232934] bg-[#0B0D10] px-3 py-2 text-xs text-gray-100 focus:border-[#D4AF37] focus:outline-none">
              <option value="TL">TL</option>
              <option value="EUR">EUR</option>
            </select>
          </div>
        </div>
        <div class="grid grid-cols-2 gap-3">
          <div>
            <label class="mb-1 block text-[11px] text-gray-400">Kategori</label>
            <select id="manCategory" class="w-full rounded-lg border border-[#232934] bg-[#0B0D10] px-3 py-2 text-xs text-gray-100 focus:border-[#D4AF37] focus:outline-none"></select>
          </div>
          <div>
            <label class="mb-1 block text-[11px] text-gray-400">Kart</label>
            <select id="manCard" class="w-full rounded-lg border border-[#232934] bg-[#0B0D10] px-3 py-2 text-xs text-gray-100 focus:border-[#D4AF37] focus:outline-none">
              <option value="Ana Kart">Ana Kart</option>
              <option value="Ek Kart (0780)">Ek Kart (0780)</option>
              <option value="EUR Kart (9943)">EUR Kart (9943)</option>
              <option value="Dijital (1454)">Dijital (1454)</option>
            </select>
          </div>
        </div>
        <label class="flex cursor-pointer items-center gap-2 pt-1 text-xs text-gray-300">
          <input type="checkbox" id="manOneOff" class="h-3.5 w-3.5 rounded accent-[#D4AF37]" />
          <span>Tek Seferlik / Büyük Harcama olarak işaretle</span>
        </label>
      </div>

      <div class="mt-5 flex justify-end gap-2">
        <button onclick="closeManualModal()" class="rounded-lg border border-[#232934] bg-[#0B0D10] px-4 py-2 text-xs font-medium text-gray-300 hover:text-white">Vazgeç</button>
        <button onclick="saveManualTransaction()" class="rounded-lg bg-[#D4AF37] px-4 py-2 text-xs font-semibold text-[#0B0D10] hover:opacity-90">Kaydet</button>
      </div>
    </div>
  </div>

  <script>
    /* =========================================================================
       1. CONSTANTS, CATEGORIES & VERIFIED 14-MONTH BASELINE
       ========================================================================= */
    const STORAGE_KEY = 'finans_kokpiti_v2';
    const DEFAULT_EUR_RATE = 57.45;
    const DEFAULT_BUDGET_TARGET = 30000;

    const CATEGORIES = [
      'Yeme-İçme',
      'Alışveriş & Elektronik',
      'Vergi & Kamu',
      'Market & Gıda',
      'Seyahat & Konaklama',
      'Sigorta, BES & Finansal',
      'Kafe & Sosyal',
      'Ulaşım & Yakıt',
      'Sağlık, Spor & Bakım',
      'Dijital & Fatura',
      'Kültür & Etkinlik',
      'Diğer / Muhtelif',
      'İade & Kampanya'
    ];

    const CAT_COLORS = {
      'Yeme-İçme': '#34D399',
      'Alışveriş & Elektronik': '#D4AF37',
      'Vergi & Kamu': '#F87171',
      'Market & Gıda': '#60A5FA',
      'Seyahat & Konaklama': '#38BDF8',
      'Sigorta, BES & Finansal': '#FB923C',
      'Kafe & Sosyal': '#F472B6',
      'Ulaşım & Yakıt': '#A78BFA',
      'Sağlık, Spor & Bakım': '#2DD4BF',
      'Dijital & Fatura': '#818CF8',
      'Kültür & Etkinlik': '#E879F9',
      'Diğer / Muhtelif': '#94A3B8',
      'İade & Kampanya': '#10B981'
    };

    const TR_MONTHS = {
      'Ocak': { num: '01', short: 'Oca' },
      'Şubat': { num: '02', short: 'Şub' },
      'Mart': { num: '03', short: 'Mar' },
      'Nisan': { num: '04', short: 'Nis' },
      'Mayıs': { num: '05', short: 'May' },
      'Haziran': { num: '06', short: 'Haz' },
      'Temmuz': { num: '07', short: 'Tem' },
      'Ağustos': { num: '08', short: 'Ağu' },
      'Eylül': { num: '09', short: 'Eyl' },
      'Ekim': { num: '10', short: 'Eki' },
      'Kasım': { num: '11', short: 'Kas' },
      'Aralık': { num: '12', short: 'Ara' }
    };

    const MONTH_NUM_TO_SHORT = {
      '01': 'Oca', '02': 'Şub', '03': 'Mar', '04': 'Nis', '05': 'May', '06': 'Haz',
      '07': 'Tem', '08': 'Ağu', '09': 'Eyl', '10': 'Eki', '11': 'Kas', '12': 'Ara'
    };

    const BASELINE_MONTHLY_DATA = [{"p":"2025-04","l":"Nis 25","k":"4 Nisan 2025","n":60,"src":"Ön Yüklü","tl_r":{"Ulaşım & Yakıt":1190.95,"Kültür & Etkinlik":1765.1,"Market & Gıda":4956.89,"İade & Kampanya":-346.0,"Yeme-İçme":9839.0,"Kafe & Sosyal":3837.9,"Dijital & Fatura":1376.4,"Sağlık, Spor & Bakım":1226.0,"Alışveriş & Elektronik":1058.2},"tl_o":{"Alışveriş & Elektronik":23005.85,"Vergi & Kamu":455.68,"Sağlık, Spor & Bakım":7600.0},"eur_r":{},"eur_o":{},"cards_tl":{"Ana Kart":55705.97,"Dijital (1454)":260.0},"eur_total":0},{"p":"2025-07","l":"Tem 25","k":"24 Temmuz 2025","n":62,"src":"Ön Yüklü","tl_r":{"İade & Kampanya":-398.75,"Ulaşım & Yakıt":1297.47,"Yeme-İçme":8339.0,"Market & Gıda":5278.02,"Kafe & Sosyal":3277.6,"Sigorta, BES & Finansal":4727.5,"Diğer / Muhtelif":1000.0,"Sağlık, Spor & Bakım":1056.6},"tl_o":{"Seyahat & Konaklama":2855.15,"Vergi & Kamu":3079.31,"Sigorta, BES & Finansal":8911.03},"eur_r":{},"eur_o":{},"cards_tl":{"Ana Kart":39422.93},"eur_total":0},{"p":"2025-08","l":"Ağu 25","k":"24 Ağustos 2025","n":52,"src":"Ön Yüklü","tl_r":{"Yeme-İçme":5905.0,"Ulaşım & Yakıt":2941.16,"Market & Gıda":6463.41,"Diğer / Muhtelif":1458.95,"Kafe & Sosyal":1014.0,"Alışveriş & Elektronik":399.99,"Sigorta, BES & Finansal":4727.5,"İade & Kampanya":-166.0},"tl_o":{"Vergi & Kamu":1039.03,"Sigorta, BES & Finansal":8911.04,"Seyahat & Konaklama":1995.15},"eur_r":{},"eur_o":{},"cards_tl":{"Ana Kart":34689.23},"eur_total":0},{"p":"2025-10","l":"Eki 25","k":"24 Ekim 2025","n":102,"src":"Ön Yüklü","tl_r":{"Market & Gıda":3817.81,"Yeme-İçme":24016.82,"Kafe & Sosyal":4590.0,"Alışveriş & Elektronik":1830.0,"Diğer / Muhtelif":911.8,"İade & Kampanya":-1113.6,"Kültür & Etkinlik":1752.0,"Ulaşım & Yakıt":3287.07,"Sağlık, Spor & Bakım":1013.0,"Sigorta, BES & Finansal":1250.0},"tl_o":{"Seyahat & Konaklama":1010.0,"Dijital & Fatura":4163.85},"eur_r":{},"eur_o":{},"cards_tl":{"Ana Kart":46528.75},"eur_total":0},{"p":"2025-11","l":"Kas 25","k":"24 Kasım 2025","n":78,"src":"Ön Yüklü","tl_r":{"Ulaşım & Yakıt":7908.16,"Yeme-İçme":16960.4,"İade & Kampanya":-128.0,"Market & Gıda":5143.55,"Sağlık, Spor & Bakım":2216.7,"Alışveriş & Elektronik":3198.36,"Dijital & Fatura":704.85,"Kafe & Sosyal":3470.5,"Diğer / Muhtelif":4420.0,"Kültür & Etkinlik":150.0,"Sigorta, BES & Finansal":1250.0},"tl_o":{"Dijital & Fatura":4290.77},"eur_r":{},"eur_o":{},"cards_tl":{"Ana Kart":49585.29},"eur_total":0},{"p":"2025-12","l":"Ara 25","k":"24 Aralık 2025","n":69,"src":"Ön Yüklü","tl_r":{"Yeme-İçme":8527.0,"Market & Gıda":6797.82,"Ulaşım & Yakıt":1865.19,"Alışveriş & Elektronik":4298.91,"Diğer / Muhtelif":695.0,"İade & Kampanya":-348.0,"Kafe & Sosyal":3848.0,"Sigorta, BES & Finansal":1250.0,"Dijital & Fatura":537.0,"Kültür & Etkinlik":115.0},"tl_o":{"Vergi & Kamu":665.0,"Yeme-İçme":14490.0,"Dijital & Fatura":4177.8,"Seyahat & Konaklama":13052.41,"Alışveriş & Elektronik":50450.78,"Sigorta, BES & Finansal":7329.23},"eur_r":{},"eur_o":{},"cards_tl":{"Ana Kart":117751.14},"eur_total":0},{"p":"2026-01","l":"Oca 26","k":"25 Ocak 2026","n":69,"src":"Ön Yüklü","tl_r":{"Ulaşım & Yakıt":1777.91,"Market & Gıda":7940.25,"Yeme-İçme":13132.0,"Kafe & Sosyal":993.0,"Sağlık, Spor & Bakım":740.0,"Kültür & Etkinlik":895.6,"İade & Kampanya":-457.54,"Sigorta, BES & Finansal":4720.79,"Alışveriş & Elektronik":4055.49,"Dijital & Fatura":338.55},"tl_o":{"Vergi & Kamu":1071.81,"Dijital & Fatura":92.87,"Sigorta, BES & Finansal":7329.23},"eur_r":{},"eur_o":{},"cards_tl":{"Ana Kart":42629.96},"eur_total":0},{"p":"2026-04","l":"Nis 26","k":"24 Nisan 2026","n":93,"src":"Ön Yüklü","tl_r":{"Ulaşım & Yakıt":4263.14,"Yeme-İçme":21896.0,"Market & Gıda":12582.19,"Kafe & Sosyal":2052.0,"İade & Kampanya":-2624.0,"Sağlık, Spor & Bakım":1970.5,"Dijital & Fatura":200.0,"Sigorta, BES & Finansal":3782.7,"Diğer / Muhtelif":403.2},"tl_o":{"Vergi & Kamu":13757.82,"Seyahat & Konaklama":6905.73,"Dijital & Fatura":2036.45},"eur_r":{},"eur_o":{},"cards_tl":{"Ana Kart":67225.73},"eur_total":0},{"p":"2026-06","l":"Haz 26","k":"10 Haziran 2026","n":76,"src":"Ön Yüklü","tl_r":{"Ulaşım & Yakıt":3613.73,"Alışveriş & Elektronik":4201.42,"Sağlık, Spor & Bakım":2271.99,"Market & Gıda":6471.34,"Kafe & Sosyal":2503.0,"Yeme-İçme":12621.0,"Diğer / Muhtelif":1785.56,"İade & Kampanya":-509.0,"Dijital & Fatura":850.5,"Sigorta, BES & Finansal":3911.86},"tl_o":{"Vergi & Kamu":1085.2,"Seyahat & Konaklama":2666.66,"Yeme-İçme":26155.0,"Alışveriş & Elektronik":-2749.95},"eur_r":{},"eur_o":{},"cards_tl":{"Ana Kart":64878.31},"eur_total":0},{"p":"2026-07","l":"Tem 26","k":"10 Temmuz 2026","n":93,"src":"Ön Yüklü","tl_r":{"Sağlık, Spor & Bakım":2100.0,"Market & Gıda":6010.93,"Yeme-İçme":13599.5,"Ulaşım & Yakıt":5567.16,"Diğer / Muhtelif":1700.0,"Kafe & Sosyal":10472.0,"İade & Kampanya":-1372.0,"Alışveriş & Elektronik":2474.99,"Kültür & Etkinlik":50.0,"Dijital & Fatura":842.62,"Sigorta, BES & Finansal":5946.82},"tl_o":{"Alışveriş & Elektronik":23566.24},"eur_r":{},"eur_o":{},"cards_tl":{"Ana Kart":70958.26},"eur_total":0},{"p":"2026-08","l":"Ağu 26","k":"10 Ağustos 2026","n":74,"src":"Ön Yüklü","tl_r":{"Sağlık, Spor & Bakım":4608.3,"İade & Kampanya":-706.0,"Market & Gıda":9570.67,"Yeme-İçme":14890.5,"Ulaşım & Yakıt":5059.66,"Kafe & Sosyal":5061.0,"Alışveriş & Elektronik":5614.6,"Dijital & Fatura":2208.99,"Sigorta, BES & Finansal":2910.48,"Diğer / Muhtelif":760.0},"tl_o":{"Vergi & Kamu":26943.99,"Seyahat & Konaklama":18106.83,"Alışveriş & Elektronik":4491.6},"eur_r":{},"eur_o":{},"cards_tl":{"Ana Kart":99520.62},"eur_total":0},{"p":"2026-09","l":"Eyl 26","k":"10 Eylül 2026","n":73,"src":"Ön Yüklü","tl_r":{"Kafe & Sosyal":5790.0,"Sağlık, Spor & Bakım":2100.0,"Sigorta, BES & Finansal":8044.88,"Ulaşım & Yakıt":2077.95,"Yeme-İçme":31194.0,"Diğer / Muhtelif":1699.9,"Market & Gıda":9112.99,"Kültür & Etkinlik":1600.0,"İade & Kampanya":-2639.75,"Alışveriş & Elektronik":3708.67,"Dijital & Fatura":1786.65},"tl_o":{"Alışveriş & Elektronik":38270.5,"Vergi & Kamu":38206.93,"Kültür & Etkinlik":3010.0},"eur_r":{},"eur_o":{},"cards_tl":{"Ana Kart":143962.72},"eur_total":0},{"p":"2026-11","l":"Kas 26","k":"10 Kasım 2026","n":135,"src":"Ön Yüklü","tl_r":{"Market & Gıda":8786.8,"Ulaşım & Yakıt":2417.76,"Yeme-İçme":16593.06,"İade & Kampanya":-100.0,"Alışveriş & Elektronik":1698.0,"Dijital & Fatura":1759.62,"Sigorta, BES & Finansal":7328.94,"Kültür & Etkinlik":117.16,"Kafe & Sosyal":3673.95,"Diğer / Muhtelif":70.0},"tl_o":{"Seyahat & Konaklama":28485.69,"Vergi & Kamu":4633.9,"Sigorta, BES & Finansal":15161.01,"Ulaşım & Yakıt":2306.83,"Alışveriş & Elektronik":7837.5},"eur_r":{},"eur_o":{},"cards_tl":{"Ana Kart":87906.85,"Ek Kart (0780)":12863.37},"eur_total":0},{"p":"2026-12","l":"Ara 26","k":"10 Aralık 2026","n":174,"src":"Ön Yüklü","tl_r":{"İade & Kampanya":-50.0,"Sağlık, Spor & Bakım":3992.58,"Kafe & Sosyal":10350.0,"Ulaşım & Yakıt":4201.37,"Market & Gıda":8664.28,"Yeme-İçme":14414.0,"Diğer / Muhtelif":4219.05,"Kültür & Etkinlik":1852.4,"Alışveriş & Elektronik":270.0,"Dijital & Fatura":2452.37,"Sigorta, BES & Finansal":4323.14},"tl_o":{"Seyahat & Konaklama":23078.85,"Alışveriş & Elektronik":11080.0,"Vergi & Kamu":91294.13,"Ulaşım & Yakıt":2306.83},"eur_r":{"Yeme-İçme":93.22,"Market & Gıda":183.72,"Kafe & Sosyal":43.85,"Kültür & Etkinlik":92.95},"eur_o":{"Seyahat & Konaklama":213.3,"Alışveriş & Elektronik":411.53},"cards_tl":{"Ana Kart":170175.66,"Ek Kart (0780)":12273.34},"eur_total":1038.57}];

    const BASELINE_TOP_MERCHANTS = [{"name":"Beşiktaş Vergi Dairesi","total":178092.02,"count":19,"cat":"Vergi & Kamu"},{"name":"NMR Elektronik","total":58635.02,"count":2,"cat":"Alışveriş & Elektronik"},{"name":"Divan Restoranlar","total":39572.0,"count":25,"cat":"Kafe & Sosyal"},{"name":"AJet Havayolları","total":32805.72,"count":4,"cat":"Seyahat & Konaklama"},{"name":"KK'dan Havale (Taksit)","total":32480.53,"count":4,"cat":"Sigorta, BES & Finansal"},{"name":"Pozitif Teknoloji","total":29999.0,"count":1,"cat":"Alışveriş & Elektronik"},{"name":"Pegasus Havayolları","total":28900.41,"count":4,"cat":"Seyahat & Konaklama"},{"name":"Migros / MoneyPay","total":25664.0,"count":46,"cat":"Market & Gıda"},{"name":"File Market","total":23465.52,"count":7,"cat":"Market & Gıda"},{"name":"Best Buy (US)","total":23005.85,"count":2,"cat":"Alışveriş & Elektronik"},{"name":"Yeni Lokanta","total":21270.0,"count":2,"cat":"Yeme-İçme"},{"name":"Allianz BES","total":18680.0,"count":13,"cat":"Sigorta, BES & Finansal"},{"name":"MSA'nın Restoranı","total":17823.8,"count":4,"cat":"Yeme-İçme"},{"name":"Taksi (BiTaksi/POS)","total":17744.42,"count":33,"cat":"Ulaşım & Yakıt"},{"name":"Dorukan Gıda","total":17640.0,"count":1,"cat":"Yeme-İçme"},{"name":"Uniqlo (Amsterdam)","total":17235.0,"count":1,"cat":"Alışveriş & Elektronik"},{"name":"CarrefourSA","total":16176.69,"count":81,"cat":"Market & Gıda"},{"name":"Google Store","total":15382.0,"count":2,"cat":"Alışveriş & Elektronik"},{"name":"UniCredit ATM (Viyana)","total":15161.01,"count":2,"cat":"Sigorta, BES & Finansal"},{"name":"Kalder (Net)","total":12725.29,"count":5,"cat":"Dijital & Fatura"}];

    const BASELINE_NOTABLE_TXNS = [{"id":"b1","p":"2026-12","pl":"Ara 26","d":"17.11.26","m":"BESIKTAS V.D. ADANA TR","a":90503.13,"c":"TL","cat":"Vergi & Kamu","card":"Ana Kart","one":1},{"id":"b2","p":"2025-12","pl":"Ara 25","d":"19.12.25","m":"NMR ELEKTRONİK İSTANBUL TR","a":50450.78,"c":"TL","cat":"Alışveriş & Elektronik","card":"Ana Kart","one":1},{"id":"b3","p":"2026-09","pl":"Eyl 26","d":"17.08.26","m":"BESIKTAS V.D. ADANA TR","a":37415.93,"c":"TL","cat":"Vergi & Kamu","card":"Ana Kart","one":1},{"id":"b4","p":"2026-09","pl":"Eyl 26","d":"14.08.26","m":"S/POZİTİF TEKNOLOJİ İSTANBUL TR","a":29999.0,"c":"TL","cat":"Alışveriş & Elektronik","card":"Ana Kart","one":1},{"id":"b5","p":"2026-08","pl":"Ağu 26","d":"24.07.26","m":"BESIKTAS V.D. ADANA TR","a":24354.29,"c":"TL","cat":"Vergi & Kamu","card":"Ana Kart","one":1},{"id":"b6","p":"2026-12","pl":"Ara 26","d":"11.11.26","m":"TKPAY/ *AJET ISTANBUL TR","a":22746.96,"c":"TL","cat":"Seyahat & Konaklama","card":"Ana Kart","one":1},{"id":"b7","p":"2025-04","pl":"Nis 25","d":"06.03.25","m":"BESTBUYCOM807038426071 888BESTBUY MNUS","a":19369.59,"c":"TL","cat":"Alışveriş & Elektronik","card":"Ana Kart","one":1},{"id":"b8","p":"2026-06","pl":"Haz 26","d":"30.05.26","m":"DORUKAN GIDA YEMEK HIZ.ISTANBUL TR","a":17640.0,"c":"TL","cat":"Yeme-İçme","card":"Ana Kart","one":1},{"id":"b9","p":"2026-12","pl":"Ara 26","d":"04.12.26","m":"UNIQLO EUROPE LTD DUTCHAMSTERDAM NL","a":300.0,"c":"EUR","cat":"Alışveriş & Elektronik","card":"EUR Kart (9943)","one":1},{"id":"b10","p":"2026-11","pl":"Kas 26","d":"23.10.26","m":"PEGASUS HAVA TASIMACILIGIISTANBUL TR","a":15848.0,"c":"TL","cat":"Seyahat & Konaklama","card":"Ana Kart","one":1},{"id":"b11","p":"2025-12","pl":"Ara 25","d":"26.11.25","m":"YENİ LOKANTA İSTANBUL TR","a":14490.0,"c":"TL","cat":"Yeme-İçme","card":"Ana Kart","one":1},{"id":"b12","p":"2026-04","pl":"Nis 26","d":"03.04.26","m":"BESIKTAS V.D. ADANA TR","a":12966.82,"c":"TL","cat":"Vergi & Kamu","card":"Ana Kart","one":1},{"id":"b13","p":"2026-12","pl":"Ara 26","d":"16.11.26","m":"ILHAN KILIC KUYUMCULUK LIESKISEHIR TR","a":11080.0,"c":"TL","cat":"Alışveriş & Elektronik","card":"Ana Kart","one":1},{"id":"b14","p":"2026-07","pl":"Tem 26","d":"01.07.26","m":"GOOGLE *GOOGLE STORE G.CO/HELPPAY#CAUS","a":10254.83,"c":"TL","cat":"Alışveriş & Elektronik","card":"Ana Kart","one":1},{"id":"b15","p":"2026-08","pl":"Ağu 26","d":"29.07.26","m":"TKPAY. *AJET ISTANBUL 79","a":9726.87,"c":"TL","cat":"Seyahat & Konaklama","card":"Ana Kart","one":1},{"id":"b16","p":"2026-11","pl":"Kas 26","d":"24.10.26","m":"UNICREDIT BANK AUSTRIA WIEN AT","a":9016.62,"c":"TL","cat":"Sigorta, BES & Finansal","card":"Ana Kart","one":1},{"id":"b17","p":"2025-08","pl":"Ağu 25","d":"24.06.25","m":"KK DAN HAVALE-TR140006701000000055211664","a":8911.04,"c":"TL","cat":"Sigorta, BES & Finansal","card":"Ana Kart","one":1},{"id":"b18","p":"2025-07","pl":"Tem 25","d":"24.06.25","m":"KK DAN HAVALE-TR140006701000000055211664","a":8911.03,"c":"TL","cat":"Sigorta, BES & Finansal","card":"Ana Kart","one":1},{"id":"b19","p":"2026-06","pl":"Haz 26","d":"10.06.26","m":"DA MARİO DA MARIO ETİLER İSTANBUL TR","a":8515.0,"c":"TL","cat":"Yeme-İçme","card":"Ana Kart","one":1},{"id":"b20","p":"2026-07","pl":"Tem 26","d":"18.06.26","m":"NMR ELEKTRONİK İSTANBUL TR","a":8184.24,"c":"TL","cat":"Alışveriş & Elektronik","card":"Ana Kart","one":1},{"id":"b21","p":"2026-11","pl":"Kas 26","d":"03.10.26","m":"BEYMEN CLB BUYAKA CLUB BEİSTANBUL TR","a":7837.5,"c":"TL","cat":"Alışveriş & Elektronik","card":"Ana Kart","one":1},{"id":"b22","p":"2025-04","pl":"Nis 25","d":"04.04.25","m":"ISTA ISTANBUL TENIS AKADEISTANBUL TR","a":7600.0,"c":"TL","cat":"Sağlık, Spor & Bakım","card":"Ana Kart","one":1},{"id":"b23","p":"2025-12","pl":"Ara 25","d":"04.12.25","m":"KK DAN HAVALE-TR140006701000000055211664","a":7329.23,"c":"TL","cat":"Sigorta, BES & Finansal","card":"Ana Kart","one":1},{"id":"b24","p":"2026-01","pl":"Oca 26","d":"04.12.25","m":"KK DAN HAVALE-TR140006701000000055211664","a":7329.23,"c":"TL","cat":"Sigorta, BES & Finansal","card":"Ana Kart","one":1},{"id":"b25","p":"2026-09","pl":"Eyl 26","d":"25.08.26","m":"YENİ LOKANTA İSTANBUL TR","a":6780.0,"c":"TL","cat":"Yeme-İçme","card":"Ana Kart","one":0},{"id":"b26","p":"2026-04","pl":"Nis 26","d":"04.04.26","m":"PLAZA OTELCILIK ANKARA TR","a":6605.73,"c":"TL","cat":"Seyahat & Konaklama","card":"Ana Kart","one":1},{"id":"b27","p":"2026-11","pl":"Kas 26","d":"24.10.26","m":"UNICREDIT BANK AUSTRIA WIEN AT","a":6144.39,"c":"TL","cat":"Sigorta, BES & Finansal","card":"Ana Kart","one":1},{"id":"b28","p":"2025-10","pl":"Eki 25","d":"16.10.25","m":"MSA NIN RESTORANI İSTANBUL TR","a":5992.0,"c":"TL","cat":"Yeme-İçme","card":"Ana Kart","one":0},{"id":"b29","p":"2026-08","pl":"Ağu 26","d":"03.08.26","m":"DAIRE 5 TURIZM VE TIC.AISTANBUL TU","a":5970.0,"c":"TL","cat":"Seyahat & Konaklama","card":"Ana Kart","one":1},{"id":"b30","p":"2026-08","pl":"Ağu 26","d":"24.07.26","m":"FILE MARKET ISTANBUL TR","a":5969.06,"c":"TL","cat":"Market & Gıda","card":"Ana Kart","one":0},{"id":"b31","p":"2025-11","pl":"Kas 25","d":"09.11.25","m":"MSA NIN RESTORANI İSTANBUL TR","a":5756.8,"c":"TL","cat":"Yeme-İçme","card":"Ana Kart","one":0},{"id":"b32","p":"2026-11","pl":"Kas 26","d":"24.10.26","m":"SOUVENIRS ZAK WIEN AT","a":5744.96,"c":"TL","cat":"Seyahat & Konaklama","card":"Ana Kart","one":1},{"id":"b33","p":"2025-12","pl":"Ara 25","d":"14.12.25","m":"PEGASUS HAVA TASIMACILIGIISTANBUL TR","a":5726.0,"c":"TL","cat":"Seyahat & Konaklama","card":"Ana Kart","one":1},{"id":"b34","p":"2026-12","pl":"Ara 26","d":"05.12.26","m":"DOUGLAS079TILBURG TILBURG NL","a":98.4,"c":"EUR","cat":"Alışveriş & Elektronik","card":"EUR Kart (9943)","one":1},{"id":"b35","p":"2025-12","pl":"Ara 25","d":"13.12.25","m":"PEGASUS HAVA TASIMACILIGIISTANBUL TR","a":5130.0,"c":"TL","cat":"Seyahat & Konaklama","card":"Ana Kart","one":1},{"id":"b36","p":"2026-07","pl":"Tem 26","d":"01.07.26","m":"GOOGLE STORE 650-2530000 CAUS","a":5127.17,"c":"TL","cat":"Alışveriş & Elektronik","card":"Ana Kart","one":1},{"id":"b37","p":"2026-09","pl":"Eyl 26","d":"19.08.26","m":"FILE MARKET ISTANBUL TR","a":5109.31,"c":"TL","cat":"Market & Gıda","card":"Ana Kart","one":0},{"id":"b38","p":"2026-11","pl":"Kas 26","d":"26.10.26","m":"URART GÜMRÜKSÜZ MAĞA İSTANBUL TR","a":4895.46,"c":"TL","cat":"Seyahat & Konaklama","card":"Ana Kart","one":1},{"id":"b39","p":"2026-04","pl":"Nis 26","d":"01.04.26","m":"DİVAN LOTUS BY DİVAN İSTANBUL TR","a":4670.0,"c":"TL","cat":"Yeme-İçme","card":"Ana Kart","one":0},{"id":"b40","p":"2025-04","pl":"Nis 25","d":"14.03.25","m":"ITSUMI ISTANBUL TR","a":4645.0,"c":"TL","cat":"Yeme-İçme","card":"Ana Kart","one":0}];

    /* =========================================================================
       2. APPLICATION STATE & STORAGE
       ========================================================================= */
    let state = {
      tab: 'overview',
      periodFilter: 'all',
      spendScope: 'all', // 'all' | 'routine' | 'oneoff'
      includeEur: true,
      eurRate: DEFAULT_EUR_RATE,
      budgetTarget: DEFAULT_BUDGET_TARGET,
      selectedCategory: 'Yeme-İçme',
      monthlyData: JSON.parse(JSON.stringify(BASELINE_MONTHLY_DATA)),
      transactions: JSON.parse(JSON.stringify(BASELINE_NOTABLE_TXNS)),
      fullPeriods: [], // Period keys that have complete transaction-level data (PDF or JSON)
      sortCol: 'tl',
      sortAsc: false
    };

    let pendingImports = []; // Array of parsed PDF results waiting in preview modal
    let resetConfirmPending = false;
    let charts = { monthly: null, donut: null, catTrend: null, cardsBar: null };

    // Configure PDF.js worker safely
    if (window.pdfjsLib) {
      pdfjsLib.GlobalWorkerOptions.workerSrc = 'https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.worker.min.js';
    }

    function saveToStorage() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify({
          eurRate: state.eurRate,
          budgetTarget: state.budgetTarget,
          monthlyData: state.monthlyData,
          transactions: state.transactions,
          fullPeriods: state.fullPeriods
        }));
      } catch (e) {
        showToast('Yerel depolama limiti aşıldı, JSON yedeği almanız önerilir.', 'error');
      }
    }

    function loadFromStorage() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (!raw) return;
        const parsed = JSON.parse(raw);
        if (Array.isArray(parsed.monthlyData) && parsed.monthlyData.length > 0) {
          state.monthlyData = parsed.monthlyData;
        }
        if (Array.isArray(parsed.transactions)) {
          state.transactions = parsed.transactions;
        }
        if (Array.isArray(parsed.fullPeriods)) {
          state.fullPeriods = parsed.fullPeriods;
        }
        if (parsed.eurRate) state.eurRate = Number(parsed.eurRate);
        if (parsed.budgetTarget !== undefined) state.budgetTarget = Number(parsed.budgetTarget);
      } catch (e) {
        console.warn('Storage load skipped:', e);
      }
    }

    /* =========================================================================
       3. FORMATTING & HELPERS
       ========================================================================= */
    function fmtTL(val) {
      return new Intl.NumberFormat('tr-TR', { minimumFractionDigits: 2, maximumFractionDigits: 2 }).format(val || 0) + ' TL';
    }

    function fmtTLShort(val) {
      return new Intl.NumberFormat('tr-TR', { maximumFractionDigits: 0 }).format(val || 0) + ' TL';
    }

    function fmtEUR(val) {
      return new Intl.NumberFormat('tr-TR', { minimumFractionDigits: 2, maximumFractionDigits: 2 }).format(val || 0) + ' EUR';
    }

    function escapeHtml(str) {
      return String(str || '').replace(/[&<>"']/g, s => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' }[s]));
    }

    function parseTrNumber(str) {
      if (!str) return 0;
      const clean = String(str).replace(/\./g, '').replace(',', '.');
      return parseFloat(clean) || 0;
    }

    let toastTimer = null;
    function showToast(msg, type = 'success') {
      const el = document.getElementById('toast');
      const dot = document.getElementById('toastDot');
      document.getElementById('toastMsg').textContent = msg;
      dot.className = 'h-2 w-2 shrink-0 rounded-full ' + (type === 'error' ? 'bg-red-400' : (type === 'warn' ? 'bg-amber-400' : 'bg-[#34D399]'));
      el.classList.remove('hidden');
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => el.classList.add('hidden'), 3500);
    }

    /* =========================================================================
       4. TURKISH MERCHANT CATEGORIZATION ENGINE (13 CATEGORIES)
       ========================================================================= */
    function categorizeTransaction(merchantRaw, amount, currency) {
      const m = String(merchantRaw || '').toLocaleLowerCase('tr-TR');
      const absAmt = Math.abs(Number(amount) || 0);
      const isEur = currency === 'EUR';

      // 13. İade & Kampanya (negative credits/discounts)
      if (amount < 0 && (m.includes('kampanya') || m.includes('indirim') || m.includes('iade') || m.includes('koçailem') || m.includes('kocailem'))) {
        return { cat: 'İade & Kampanya', one: 0 };
      }

      // 3. Vergi & Kamu
      if (/(besiktas v\.d|beşiktaş v\.d|nakil vasita|vergi|tüvtürk|tuvturk|büyükşehir|buyuksehir|cikis harci|çıkış harcı)/i.test(m)) {
        return { cat: 'Vergi & Kamu', one: 1 };
      }

      // 5. Seyahat & Konaklama
      if (/(ajet|pegasus|turkish airlines|tcdd|otel|hotel|duty free|gümrüksüz|gumruksuz|turizm|oebb|wiener linien|ns reizigers|ovpay|souvenirs|bulldog rockshop|gateway management)/i.test(m)) {
        return { cat: 'Seyahat & Konaklama', one: 1 };
      }

      // 6. Sigorta, BES & Finansal
      if (/(allianz|axa sigorta|anadolu sigorta|dönem faizi|donem faizi|taksitlendirme işlem faizi|kk dan havale|nakit çekim|nakit cekim|nakit avans|unicredit bank austria)/i.test(m)) {
        const isOne = /(kk dan havale|unicredit bank austria)/i.test(m) ? 1 : 0;
        return { cat: 'Sigorta, BES & Finansal', one: isOne };
      }

      // 8. Ulaşım & Yakıt
      if (/(poaş|poas|petrol|shell|opet|aytemiz|total |akaryakıt|akaryakit|mehmetçik vakfı|mehmetcik vakfi|bitaksi|sitaxi|taksi|paytax|belbim|istanbulkart|toplu taşıma|toplu tasima|avis\.com|vale)/i.test(m)) {
        const isOne = /avis/i.test(m) ? 1 : 0;
        return { cat: 'Ulaşım & Yakıt', one: isOne };
      }

      // 9. Sağlık, Spor & Bakım
      if (/(momentum|diş|dis |eczane|supplementler|dikey vitamin|decathlon|tenis|kuaför|kuafor|hamam|arcadium life|crs spor)/i.test(m)) {
        return { cat: 'Sağlık, Spor & Bakım', one: (!isEur && absAmt >= 5000) ? 1 : 0 };
      }

      // 10. Dijital & Fatura
      if (/(vodafone|turknet|turk\.net|google workspace|google one|google\*one|apple\.com|netflix|mubi|playstation|kalder|condolife|fium|mokaunited)/i.test(m) || (m.includes('amazon') && !isEur && absAmt < 100)) {
        const isOne = /(kalder|mubi)/i.test(m) ? 1 : 0;
        return { cat: 'Dijital & Fatura', one: isOne };
      }

      // 11. Kültür & Etkinlik
      if (/(rijksmuseum|natuurmuseum|museum|passo|biletix|paribucineverse|kanyon gise|kanyon-gise|nezih|kırtasiye|kirtasiye|kitabevi|kültür yayın|kultur yayi|dr istanbul|d&r|sabtek|msa mesleki|sürekli eğitim|surekli egitim|prontophot)/i.test(m)) {
        return { cat: 'Kültür & Etkinlik', one: (!isEur && absAmt >= 2500) ? 1 : 0 };
      }

      // 4. Market & Gıda
      if (/(albert heijn|ah to|file market|fİle|carrefour|migros|macrocenter|macrocentr|usmar|simar|sİmar|getir|a101|a-101|şok |sok |kipa|billa|moneypay|provendors|otomat|kasap|gerçektitiz|gercektitiz|manav|tekel|bzc gıda|bzc gida|salik gida|dilaver gida|dane yayik|ceviz gida|kardeşler|belgrad yoresel)/i.test(m)) {
        return { cat: 'Market & Gıda', one: 0 };
      }

      // 7. Kafe & Sosyal
      if (/(caffe nero|starbucks|sbux|kahve|coffee|milke|espresso lab|kronotrop|segafrado|tchibo|cafe|kafe|pub|bar |coffeeshop|vakkorama|minoa|good mood|varuna|dunkin|pastane|mua |cremeria|van stapele|divanbella|joker no5|dekk akmerkez|sleepless|sticky s)/i.test(m)) {
        return { cat: 'Kafe & Sosyal', one: 0 };
      }

      // 1. Yeme-İçme
      if (/(yemekhane|koç üni|koc uni|burger|mcdonald|mc donald|dürümle|durumle|döner|doner|köfte|kofte|kebap|pizza|sushico|divan|msa nin|yeni lokanta|da mario|eataly|wagamama|numnum|big chefs|itsumi|zula|ranchero|kızılkayalar|kizilkayalar|kazım büfe|kazim bufe|kokoreç|kokorec|taco|five guys|akkol|baydar|kumpir|tantuni|balık|balik|mantı|manti|börek|borek|pide|lokma|etibol|element of food|barba|dorukan|akfen|trendyol yemek|subway|friteshuys|febo|slagroom|bakkerswinke|nove case|bursa garaj|cam gobegi|ayten usta|düveroğlu|duveroglu|kuşgözü|kusgozu|peka gida|zermat|chicken club|fatih-bufe|büfe|bufe|restoran|lokanta|mutfak)/i.test(m)) {
        return { cat: 'Yeme-İçme', one: (!isEur && absAmt >= 8000) ? 1 : 0 };
      }

      // 2. Alışveriş & Elektronik
      if (/(uniqlo|douglas|hema |kuyumculuk|pandora|nmr elektronik|pozitif teknoloji|bestbuy|google store|beymen|boyner|marks&spencer|under armour|barçın|barcin|sportive|penti|ikea|paşabahçe|pasabahce|chakra|atasun|muscent|lego|n11|trendyol|amazon|tedi|özdilek|ozdilek|çiçek|cicek|tanı pazarlama|tani pazarla|elektrik|over game|cam cadisi|takinak|vavmen|make-a-wish|guhnen)/i.test(m)) {
        return { cat: 'Alışveriş & Elektronik', one: (isEur || absAmt >= 2500) ? 1 : 0 };
      }

      // Fallback: 12. Diğer / Muhtelif
      return { cat: 'Diğer / Muhtelif', one: (!isEur && absAmt >= 5000) ? 1 : 0 };
    }

    /* =========================================================================
       5. CLIENT-SIDE YAPI KREDİ PDF PARSER (PDF.js)
       ========================================================================= */
    async function parseYapiKrediPdf(file) {
      if (!window.pdfjsLib) {
        throw new Error('PDF.js kütüphanesi yüklenemedi. İnternet bağlantınızı kontrol edin.');
      }

      const arrayBuffer = await file.arrayBuffer();
      let pdf;
      try {
        pdf = await pdfjsLib.getDocument({ data: arrayBuffer }).promise;
      } catch (workerErr) {
        // Fallback if sandboxed iframe blocks CDN web worker
        pdf = await pdfjsLib.getDocument({ data: arrayBuffer, disableWorker: true }).promise;
      }

      let periodKey = null;
      let periodLabel = '';
      let kesimDate = '';
      let sonOdeme = '';
      let currency = 'TL';
      let officialTotal = 0;
      let officialBorc = 0;
      let activeCard = 'Ana Kart';
      let stopParsing = false;
      const transactions = [];

      const trDateRegex = /^(\d{2})\s+(Ocak|Şubat|Mart|Nisan|Mayıs|Haziran|Temmuz|Ağustos|Eylül|Ekim|Kasım|Aralık)\s+(\d{4})\s+(.*)$/;
      const amountRegex = /([+\-]?\d{1,3}(?:\.\d{3})*,\d{2})/;
      const cardRegex = /(?:Dijital\s+)?Kart\s+Numarası\s*:\s*[\d\*\s]+\*(\d{4})/i;

      for (let pageNum = 1; pageNum <= pdf.numPages; pageNum++) {
        if (stopParsing) break;
        const page = await pdf.getPage(pageNum);
        const content = await page.getTextContent();

        // Group text items into visual rows within 3.5px Y-tolerance
        const rows = [];
        for (const item of content.items) {
          const str = (item.str || '').trim();
          if (!str) continue;
          const x = item.transform[4];
          const y = item.transform[5];
          let row = rows.find(r => Math.abs(r.y - y) <= 3.5);
          if (!row) {
            row = { y, items: [] };
            rows.push(row);
          }
          row.items.push({ x, str });
        }

        // Sort top-to-bottom (descending Y), items left-to-right (ascending X)
        rows.sort((a, b) => b.y - a.y);
        const lines = rows.map(r => {
          r.items.sort((a, b) => a.x - b.x);
          return r.items.map(i => i.str).join(' ').replace(/\s+/g, ' ').trim();
        });

        for (const line of lines) {
          // Stop markers
          if (line.includes('PUAN ÖZETİ') || line.includes('MESAJINIZ VAR') || line.includes('KOÇAİLEM WORLDCARD KULLANIMIYLA')) {
            stopParsing = true;
            break;
          }

          // Page 1 Metadata Extraction
          if (pageNum === 1) {
            const kesimMatch = line.match(/Hesap Kesim Tarihi\s*:?\s*(\d{1,2}\s+(?:Ocak|Şubat|Mart|Nisan|Mayıs|Haziran|Temmuz|Ağustos|Eylül|Ekim|Kasım|Aralık)\s+\d{4})/i);
            if (kesimMatch) {
              kesimDate = kesimMatch[1].trim();
              const parts = kesimDate.split(/\s+/);
              const mInfo = TR_MONTHS[parts[1]];
              if (mInfo) {
                periodKey = `${parts[2]}-${mInfo.num}`;
                periodLabel = `${mInfo.short} ${parts[2].slice(2)}`;
              }
            }

            const sonMatch = line.match(/Son Ödeme Tarihi\s*:?\s*(\d{1,2}\s+(?:Ocak|Şubat|Mart|Nisan|Mayıs|Haziran|Temmuz|Ağustos|Eylül|Ekim|Kasım|Aralık)\s+\d{4})/i);
            if (sonMatch) sonOdeme = sonMatch[1].trim();

            if (/Tutar\s*\(\s*EUR\s*\)/i.test(line) || /Dönem Borcu.*EUR/i.test(line)) {
              currency = 'EUR';
            }

            const harcMatch = line.match(/Dönem İçi Harcamalar\s*:?\s*([+\-]?\d{1,3}(?:\.\d{3})*,\d{2})\s*(TL|EUR)?/i);
            if (harcMatch) {
              officialTotal = parseTrNumber(harcMatch[1]);
              if (harcMatch[2]) currency = harcMatch[2].toUpperCase();
            }

            const borcMatch = line.match(/Dönem Borcu\s*:?\s*([+\-]?\d{1,3}(?:\.\d{3})*,\d{2})\s*(TL|EUR)?/i);
            if (borcMatch) {
              officialBorc = parseTrNumber(borcMatch[1]);
              if (borcMatch[2]) currency = borcMatch[2].toUpperCase();
            }
          }

          // Track active card across pages
          const cMatch = line.match(cardRegex);
          if (cMatch) {
            const last4 = cMatch[1];
            if (currency === 'EUR') activeCard = 'EUR Kart (9943)';
            else if (last4 === '9943' || last4 === '7353') activeCard = 'Ana Kart';
            else if (last4 === '0780') activeCard = 'Ek Kart (0780)';
            else activeCard = `Dijital (${last4})`;
            continue;
          }

          // Strip leading contactless symbols: )), >>)), ))), )
          const cleaned = line.replace(/^[>)\s]+/, '').trim();
          const dMatch = cleaned.match(trDateRegex);
          if (!dMatch) continue;

          const dayStr = dMatch[1];
          const monName = dMatch[2];
          const yearStr = dMatch[3];
          const rest = dMatch[4].trim();

          // Skip payment lines
          if (/ÖDEME-İNTERNET BANKACILIĞI/i.test(rest) || /^ÖDEME-/i.test(rest)) continue;

          const amtMatch = rest.match(amountRegex);
          if (!amtMatch) continue;

          const rawAmtStr = amtMatch[1];
          let numericAmt = parseTrNumber(rawAmtStr);
          // In Yapı Kredi statements, leading '+' means credit/refund/discount -> negative expense
          if (rawAmtStr.startsWith('+')) {
            numericAmt = -Math.abs(numericAmt);
          }

          // Extract merchant text before the amount
          const amtIdx = rest.indexOf(rawAmtStr);
          let merchant = rest.slice(0, amtIdx).replace(/[>)]+$/, '').trim();
          if (!merchant) merchant = rest.replace(rawAmtStr, '').trim() || 'Belirsiz İşlem';

          const mNum = TR_MONTHS[monName]?.num || '01';
          const shortDate = `${dayStr}.${mNum}.${yearStr.slice(2)}`;
          const cardLabel = currency === 'EUR' ? 'EUR Kart (9943)' : activeCard;
          const { cat, one } = categorizeTransaction(merchant, numericAmt, currency);

          transactions.push({
            id: `pdf_${Date.now()}_${Math.random().toString(36).slice(2, 7)}`,
            p: periodKey || `${yearStr}-${mNum}`,
            pl: periodLabel || `${TR_MONTHS[monName]?.short || monName} ${yearStr.slice(2)}`,
            d: shortDate,
            m: merchant,
            a: numericAmt,
            c: currency,
            cat,
            card: cardLabel,
            one
          });
        }
      }

      if (!periodKey && transactions.length > 0) {
        periodKey = transactions[0].p;
        periodLabel = transactions[0].pl;
      }
      if (!periodKey) {
        throw new Error(`"${file.name}" dosyasından Yapı Kredi hesap özeti dönemi okunamadı.`);
      }

      // Ensure all transactions carry the resolved statement periodKey
      transactions.forEach(t => {
        t.p = periodKey;
        t.pl = periodLabel;
      });

      const parsedTotal = transactions.reduce((s, t) => s + t.a, 0);

      return {
        fileName: file.name,
        periodKey,
        periodLabel,
        kesimDate: kesimDate || periodLabel,
        sonOdeme,
        currency,
        officialTotal: officialTotal || officialBorc,
        parsedTotal,
        transactions
      };
    }

    /* =========================================================================
       6. FILE UPLOAD & DRAG-AND-DROP HANDLERS
       ========================================================================= */
    async function handleFiles(fileList) {
      const files = Array.from(fileList || []);
      if (!files.length) return;

      const pdfFiles = files.filter(f => f.name.toLowerCase().endsWith('.pdf'));
      const jsonFiles = files.filter(f => f.name.toLowerCase().endsWith('.json'));

      for (const jf of jsonFiles) {
        await importJsonFile(jf);
      }

      if (pdfFiles.length > 0) {
        showToast(`${pdfFiles.length} PDF dosyası ayrıştırılıyor...`);
        pendingImports = [];
        for (const pf of pdfFiles) {
          try {
            const parsed = await parseYapiKrediPdf(pf);
            pendingImports.push(parsed);
          } catch (err) {
            showToast(err.message || `${pf.name} okunamadı.`, 'error');
          }
        }
        if (pendingImports.length > 0) {
          openImportModal();
        }
      }
    }

    function handleFileInput(event) {
      handleFiles(event.target.files);
      event.target.value = '';
    }

    async function importJsonFile(file) {
      return new Promise((resolve) => {
        const reader = new FileReader();
        reader.onload = (e) => {
          try {
            const parsed = JSON.parse(e.target.result);
            if (!parsed || (!Array.isArray(parsed.transactions) && !Array.isArray(parsed.monthlyData))) {
              throw new Error('Geçersiz JSON formatı.');
            }
            if (parsed.default_eur_rate || parsed.eurRate) {
              state.eurRate = Number(parsed.default_eur_rate || parsed.eurRate);
              document.getElementById('eurRateInput').value = state.eurRate;
            }
            if (parsed.budgetTarget !== undefined) {
              state.budgetTarget = Number(parsed.budgetTarget);
              document.getElementById('budgetTargetInput').value = state.budgetTarget;
            }
            if (Array.isArray(parsed.monthlyData) && parsed.monthlyData.length > 0) {
              state.monthlyData = parsed.monthlyData;
            }
            if (Array.isArray(parsed.transactions) && parsed.transactions.length > 0) {
              // Ensure every transaction has an id
              state.transactions = parsed.transactions.map((t, idx) => ({
                id: t.id || `imp_${Date.now()}_${idx}`,
                ...t
              }));
              const pSet = new Set(state.transactions.map(t => t.p));
              state.fullPeriods = Array.from(pSet);
              rebuildMonthlyFromTransactions(pSet, 'JSON');
            }
            saveToStorage();
            populateGlobalPeriodSelect();
            renderAll();
            showToast(`${file.name} başarıyla yüklendi (${state.transactions.length} işlem).`);
          } catch (err) {
            showToast(`JSON hatası: ${err.message}`, 'error');
          }
          resolve();
        };
        reader.readAsText(file);
      });
    }

    /* =========================================================================
       7. IMPORT PREVIEW & RECONCILIATION MODAL
       ========================================================================= */
    function openImportModal() {
      const body = document.getElementById('importPreviewBody');
      let totalTxns = 0;

      body.innerHTML = pendingImports.map((imp, fIdx) => {
        totalTxns += imp.transactions.length;
        const diff = Math.abs(imp.officialTotal - imp.parsedTotal);
        const isExact = imp.officialTotal > 0 && diff <= 1.0;
        const exists = state.monthlyData.some(m => m.p === imp.periodKey);
        const fmtFn = imp.currency === 'EUR' ? fmtEUR : fmtTL;

        // Category summary for this file
        const catMap = {};
        imp.transactions.forEach(t => {
          catMap[t.cat] = (catMap[t.cat] || 0) + t.a;
        });
        const catBadges = Object.entries(catMap)
          .sort((a, b) => b[1] - a[1])
          .slice(0, 6)
          .map(([c, v]) => `<span class="rounded-md border border-[#232934] bg-[#14181F] px-2 py-0.5 text-[11px] text-gray-300">${escapeHtml(c)}: <strong class="tabular-nums text-white">${fmtFn(v)}</strong></span>`)
          .join('');

        const rowsHtml = imp.transactions.map((t, tIdx) => `
          <tr class="hover:bg-[#1A2029]">
            <td class="tabular-nums whitespace-nowrap px-3 py-2 text-gray-400">${escapeHtml(t.d)}</td>
            <td class="max-w-[200px] truncate px-3 py-2 font-medium text-gray-200" title="${escapeHtml(t.m)}">${escapeHtml(t.m)}</td>
            <td class="px-3 py-2">
              <select onchange="updatePendingTxn(${fIdx}, ${tIdx}, 'cat', this.value)" class="rounded border border-[#232934] bg-[#0B0D10] px-2 py-1 text-[11px] text-gray-200 focus:border-[#D4AF37] focus:outline-none">
                ${CATEGORIES.map(c => `<option value="${escapeHtml(c)}" ${t.cat === c ? 'selected' : ''}>${escapeHtml(c)}</option>`).join('')}
              </select>
            </td>
            <td class="px-3 py-2">
              <button onclick="togglePendingOneOff(${fIdx}, ${tIdx})" class="rounded px-2 py-0.5 text-[10px] font-medium ${t.one ? 'bg-[#D4AF37]/20 text-[#D4AF37]' : 'bg-[#38BDF8]/15 text-[#38BDF8]'}">
                ${t.one ? 'Tek Seferlik' : 'Rutin'}
              </button>
            </td>
            <td class="tabular-nums whitespace-nowrap px-3 py-2 text-right font-semibold ${t.a < 0 ? 'text-[#34D399]' : 'text-gray-100'}">${fmtFn(t.a)}</td>
          </tr>
        `).join('');

        return `
          <div class="rounded-xl border border-[#232934] bg-[#0B0D10] p-4">
            <div class="flex flex-wrap items-start justify-between gap-3 border-b border-[#232934] pb-3">
              <div>
                <div class="flex flex-wrap items-center gap-2">
                  <span class="text-sm font-semibold text-white">${escapeHtml(imp.periodLabel)} (${imp.currency})</span>
                  <span class="rounded-md px-2 py-0.5 text-[10px] font-semibold ${exists ? 'bg-amber-500/15 text-amber-400' : 'bg-[#34D399]/15 text-[#34D399]'}">
                    ${exists ? 'Mevcut dönem güncellenecek' : 'Yeni dönem'}
                  </span>
                  <span class="rounded-md px-2 py-0.5 text-[10px] font-semibold ${isExact ? 'bg-[#34D399]/15 text-[#34D399]' : 'bg-amber-500/15 text-amber-400'}">
                    ${isExact ? 'Birebir Eşleşti' : `Fark: ${fmtFn(diff)}`}
                  </span>
                </div>
                <p class="mt-1 text-[11px] text-gray-400">${escapeHtml(imp.fileName)} • Kesim: ${escapeHtml(imp.kesimDate)} • ${imp.transactions.length} işlem</p>
              </div>
              <div class="text-right">
                <div class="text-[11px] text-gray-400">Resmi Toplam: <span class="tabular-nums font-semibold text-gray-200">${fmtFn(imp.officialTotal)}</span></div>
                <div class="text-[11px] text-gray-400">Ayrıştırılan: <span class="tabular-nums font-semibold text-[#D4AF37]">${fmtFn(imp.parsedTotal)}</span></div>
              </div>
            </div>

            <div class="my-3 flex flex-wrap gap-1.5">${catBadges}</div>

            <div class="max-h-56 overflow-y-auto rounded-lg border border-[#232934]">
              <table class="w-full text-left text-xs">
                <thead class="sticky top-0 border-b border-[#232934] bg-[#14181F] text-[10px] uppercase text-gray-400">
                  <tr>
                    <th class="px-3 py-2">Tarih</th>
                    <th class="px-3 py-2">İşletme</th>
                    <th class="px-3 py-2">Kategori</th>
                    <th class="px-3 py-2">Tür</th>
                    <th class="px-3 py-2 text-right">Tutar</th>
                  </tr>
                </thead>
                <tbody class="divide-y divide-[#232934]/60">${rowsHtml}</tbody>
              </table>
            </div>
          </div>
        `;
      }).join('');

      document.getElementById('importSummaryFooter').textContent = `${pendingImports.length} dosya, toplam ${totalTxns} işlem kaydedilmeye hazır.`;
      const modal = document.getElementById('importModal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function updatePendingTxn(fIdx, tIdx, field, val) {
      if (pendingImports[fIdx]?.transactions[tIdx]) {
        pendingImports[fIdx].transactions[tIdx][field] = val;
      }
    }

    function togglePendingOneOff(fIdx, tIdx) {
      const t = pendingImports[fIdx]?.transactions[tIdx];
      if (!t) return;
      t.one = t.one ? 0 : 1;
      openImportModal();
    }

    function closeImportModal() {
      const modal = document.getElementById('importModal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
      pendingImports = [];
    }

    function commitPendingImports() {
      if (!pendingImports.length) return;
      const updatedPeriods = new Set();

      for (const imp of pendingImports) {
        const pKey = imp.periodKey;
        updatedPeriods.add(pKey);

        // Remove existing transactions for the SAME period & currency to prevent duplicates
        state.transactions = state.transactions.filter(t => !(t.p === pKey && t.c === imp.currency));
        state.transactions.push(...imp.transactions);

        if (!state.fullPeriods.includes(pKey)) {
          state.fullPeriods.push(pKey);
        }

        // Ensure period entry exists in monthlyData
        let mRec = state.monthlyData.find(m => m.p === pKey);
        if (!mRec) {
          mRec = {
            p: pKey,
            l: imp.periodLabel,
            k: imp.kesimDate,
            n: 0,
            src: 'PDF Yüklendi',
            tl_r: {}, tl_o: {}, eur_r: {}, eur_o: {}, cards_tl: {}, eur_total: 0
          };
          state.monthlyData.push(mRec);
        } else {
          mRec.k = imp.kesimDate || mRec.k;
          mRec.src = 'PDF Yüklendi';
        }
      }

      rebuildMonthlyFromTransactions(updatedPeriods, 'PDF Yüklendi');
      state.monthlyData.sort((a, b) => a.p.localeCompare(b.p));

      const lastPeriod = pendingImports[pendingImports.length - 1].periodKey;
      saveToStorage();
      closeImportModal();
      populateGlobalPeriodSelect();
      setPeriodFilter(lastPeriod);
      showToast(`${updatedPeriods.size} dönem başarıyla Dashboard'a kaydedildi.`);
    }

    /**
     * Rebuilds monthly aggregate buckets (tl_r, tl_o, eur_r, eur_o, cards_tl, eur_total)
     * for any period that has full transaction-level data.
     */
    function rebuildMonthlyFromTransactions(periodSet, srcLabel) {
      periodSet.forEach(pKey => {
        const txns = state.transactions.filter(t => t.p === pKey);
        if (!txns.length) return;

        let mRec = state.monthlyData.find(m => m.p === pKey);
        if (!mRec) {
          const [yy, mm] = pKey.split('-');
          mRec = {
            p: pKey,
            l: `${MONTH_NUM_TO_SHORT[mm] || mm} ${yy.slice(2)}`,
            k: `${MONTH_NUM_TO_SHORT[mm] || mm} ${yy}`,
            n: 0,
            src: srcLabel || 'PDF Yüklendi',
            tl_r: {}, tl_o: {}, eur_r: {}, eur_o: {}, cards_tl: {}, eur_total: 0
          };
          state.monthlyData.push(mRec);
        }

        const hasTL = txns.some(t => t.c === 'TL');
        const hasEUR = txns.some(t => t.c === 'EUR');

        if (hasTL) {
          mRec.tl_r = {};
          mRec.tl_o = {};
          mRec.cards_tl = {};
        }
        if (hasEUR) {
          mRec.eur_r = {};
          mRec.eur_o = {};
          mRec.eur_total = 0;
        }

        txns.forEach(t => {
          if (t.c === 'TL') {
            const target = t.one ? mRec.tl_o : mRec.tl_r;
            target[t.cat] = Number(((target[t.cat] || 0) + t.a).toFixed(2));
            mRec.cards_tl[t.card] = Number(((mRec.cards_tl[t.card] || 0) + t.a).toFixed(2));
          } else if (t.c === 'EUR') {
            const target = t.one ? mRec.eur_o : mRec.eur_r;
            target[t.cat] = Number(((target[t.cat] || 0) + t.a).toFixed(2));
            mRec.eur_total = Number(((mRec.eur_total || 0) + t.a).toFixed(2));
          }
        });

        mRec.n = txns.length;
        if (srcLabel) mRec.src = srcLabel;
      });
      state.monthlyData.sort((a, b) => a.p.localeCompare(b.p));
    }

    /* =========================================================================
       8. MANUAL TRANSACTION ENTRY
       ========================================================================= */
    function openManualModal() {
      const now = new Date();
      const isoDate = now.toISOString().slice(0, 10);
      document.getElementById('manDate').value = isoDate;
      document.getElementById('manPeriod').value = isoDate.slice(0, 7);
      document.getElementById('manMerchant').value = '';
      document.getElementById('manAmount').value = '';
      document.getElementById('manCurrency').value = 'TL';
      document.getElementById('manOneOff').checked = false;
      document.getElementById('manCategory').innerHTML = CATEGORIES.map(c => `<option value="${escapeHtml(c)}">${escapeHtml(c)}</option>`).join('');
      const modal = document.getElementById('manualModal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeManualModal() {
      const modal = document.getElementById('manualModal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function saveManualTransaction() {
      const dateVal = document.getElementById('manDate').value;
      const pKey = document.getElementById('manPeriod').value;
      const merchant = document.getElementById('manMerchant').value.trim();
      const amount = parseFloat(document.getElementById('manAmount').value);
      const currency = document.getElementById('manCurrency').value;
      const cat = document.getElementById('manCategory').value;
      const card = document.getElementById('manCard').value;
      const one = document.getElementById('manOneOff').checked ? 1 : 0;

      if (!pKey || !merchant || isNaN(amount) || amount === 0) {
        return showToast('Lütfen dönem, işletme ve tutar alanlarını eksiksiz doldurun.', 'error');
      }

      const [yy, mm] = pKey.split('-');
      const pLabel = `${MONTH_NUM_TO_SHORT[mm] || mm} ${yy.slice(2)}`;
      const shortDate = dateVal ? `${dateVal.slice(8, 10)}.${dateVal.slice(5, 7)}.${dateVal.slice(2, 4)}` : `01.${mm}.${yy.slice(2)}`;

      const txn = {
        id: `man_${Date.now()}`,
        p: pKey,
        pl: pLabel,
        d: shortDate,
        m: merchant,
        a: amount,
        c: currency,
        cat,
        card,
        one
      };

      state.transactions.unshift(txn);

      // Update monthlyData bucket incrementally
      let mRec = state.monthlyData.find(m => m.p === pKey);
      if (!mRec) {
        mRec = {
          p: pKey, l: pLabel, k: `${MONTH_NUM_TO_SHORT[mm] || mm} ${yy}`, n: 0, src: 'Manuel',
          tl_r: {}, tl_o: {}, eur_r: {}, eur_o: {}, cards_tl: {}, eur_total: 0
        };
        state.monthlyData.push(mRec);
        state.monthlyData.sort((a, b) => a.p.localeCompare(b.p));
      }

      if (currency === 'TL') {
        const target = one ? mRec.tl_o : mRec.tl_r;
        target[cat] = Number(((target[cat] || 0) + amount).toFixed(2));
        mRec.cards_tl[card] = Number(((mRec.cards_tl[card] || 0) + amount).toFixed(2));
      } else {
        const target = one ? mRec.eur_o : mRec.eur_r;
        target[cat] = Number(((target[cat] || 0) + amount).toFixed(2));
        mRec.eur_total = Number(((mRec.eur_total || 0) + amount).toFixed(2));
      }
      mRec.n = (mRec.n || 0) + 1;

      saveToStorage();
      closeManualModal();
      populateGlobalPeriodSelect();
      renderAll();
      showToast('Manuel işlem kaydedildi.');
    }

    /* =========================================================================
       9. ANALYTICS COMPUTATION & GLOBAL CONTROLS
       ========================================================================= */
    function sumObj(obj) {
      return Object.values(obj || {}).reduce((acc, v) => acc + (Number(v) || 0), 0);
    }

    function getFilteredPeriods() {
      if (state.periodFilter === 'all') return state.monthlyData;
      return state.monthlyData.filter(m => m.p === state.periodFilter);
    }

    function getMonthMetrics(m) {
      const rate = state.includeEur ? state.eurRate : 0;
      const tlR = sumObj(m.tl_r);
      const tlO = sumObj(m.tl_o);
      const eurR = sumObj(m.eur_r) * rate;
      const eurO = sumObj(m.eur_o) * rate;
      const eurTotalTL = (m.eur_total || 0) * rate;

      const routine = tlR + eurR;
      const oneoff = tlO + eurO;
      const total = routine + oneoff;
      return { tlR, tlO, eurR, eurO, eurTotalTL, routine, oneoff, total };
    }

    function getCategoryTotals(periods) {
      const totals = {};
      const rate = state.includeEur ? state.eurRate : 0;

      periods.forEach(m => {
        if (state.spendScope === 'all' || state.spendScope === 'routine') {
          Object.entries(m.tl_r || {}).forEach(([k, v]) => { totals[k] = (totals[k] || 0) + v; });
          if (rate > 0) Object.entries(m.eur_r || {}).forEach(([k, v]) => { totals[k] = (totals[k] || 0) + v * rate; });
        }
        if (state.spendScope === 'all' || state.spendScope === 'oneoff') {
          Object.entries(m.tl_o || {}).forEach(([k, v]) => { totals[k] = (totals[k] || 0) + v; });
          if (rate > 0) Object.entries(m.eur_o || {}).forEach(([k, v]) => { totals[k] = (totals[k] || 0) + v * rate; });
        }
      });

      return Object.entries(totals).sort((a, b) => b[1] - a[1]);
    }

    function switchTab(tab) {
      state.tab = tab;
      ['overview', 'transactions', 'cards', 'manage'].forEach(t => {
        document.getElementById('panel-' + t).classList.toggle('hidden', t !== tab);
        const btn = document.getElementById('tabBtn-' + t);
        btn.className = t === tab
          ? 'tab-btn whitespace-nowrap rounded-lg bg-[#D4AF37] px-3 py-1.5 text-xs font-semibold text-[#0B0D10] transition'
          : 'tab-btn whitespace-nowrap rounded-lg px-3 py-1.5 text-xs font-medium text-gray-400 hover:text-white transition';
      });
      renderAll();
    }

    function setPeriodFilter(val) {
      state.periodFilter = val;
      document.getElementById('globalPeriodSelect').value = val;
      renderAll();
    }

    function setSpendScope(scope) {
      state.spendScope = scope;
      ['all', 'routine', 'oneoff'].forEach(s => {
        const btn = document.getElementById('scope-' + s);
        btn.className = s === scope
          ? 'scope-btn rounded-md bg-[#232934] px-2.5 py-1 text-xs font-semibold text-white transition'
          : 'scope-btn rounded-md px-2.5 py-1 text-xs font-medium text-gray-400 hover:text-white transition';
      });
      renderAll();
    }

    function toggleIncludeEur() {
      state.includeEur = document.getElementById('includeEurCheckbox').checked;
      renderAll();
    }

    function updateEurRate(val) {
      const n = parseFloat(val);
      if (!isNaN(n) && n > 0) {
        state.eurRate = n;
        saveToStorage();
        renderAll();
      }
    }

    function updateBudgetTarget(val) {
      const n = parseFloat(val);
      if (!isNaN(n) && n >= 0) {
        state.budgetTarget = n;
        saveToStorage();
        renderAll();
      }
    }

    /* =========================================================================
       10. TAB 1: OVERVIEW RENDERING
       ========================================================================= */
    function renderOverview() {
      const periods = getFilteredPeriods();
      const count = Math.max(1, periods.length);

      let sumTotal = 0, sumRoutine = 0, sumOneOff = 0, sumEurTL = 0, sumTxns = 0;
      periods.forEach(m => {
        const met = getMonthMetrics(m);
        sumTotal += met.total;
        sumRoutine += met.routine;
        sumOneOff += met.oneoff;
        sumEurTL += met.eurTotalTL;
        sumTxns += m.n || 0;
      });

      const activeTotal = state.spendScope === 'routine' ? sumRoutine : (state.spendScope === 'oneoff' ? sumOneOff : sumTotal);
      const avgMonthly = activeTotal / count;
      const avgRoutine = sumRoutine / count;
      const routineShare = sumTotal > 0 ? (sumRoutine / sumTotal) * 100 : 0;
      const oneOffShare = sumTotal > 0 ? (sumOneOff / sumTotal) * 100 : 0;

      document.getElementById('headerSubtitle').textContent =
        `Yapı Kredi KoçAilem Worldcard • ${state.monthlyData.length} Dönem • ${state.includeEur ? 'EUR Dahil' : 'Sadece TL'}`;

      // KPI 1: Toplam Harcama
      document.getElementById('kpiTotal').textContent = fmtTL(activeTotal);
      document.getElementById('kpiTotalSub').textContent = sumEurTL > 0
        ? `EUR Payı Dahil: ${fmtTL(sumEurTL)}`
        : (state.includeEur ? 'Seçili dönemde EUR ekstresi yok' : 'EUR ekstresi hariç tutuldu');

      // KPI 2: Aylık Ortalama & Sapma
      document.getElementById('kpiAvg').textContent = fmtTL(avgMonthly);
      const target = state.budgetTarget || 30000;
      const diff = avgRoutine - target;
      const sign = diff >= 0 ? '+' : '';
      document.getElementById('kpiAvgSub').innerHTML =
        `Rutin Ort: ${fmtTLShort(avgRoutine)} • <span class="${diff > 0 ? 'text-[#FB923C]' : 'text-[#34D399]'}">${sign}${fmtTLShort(diff)} (${fmtTLShort(target)} hedef)</span>`;

      // KPI 3: Rutin vs Tek Seferlik Oranı
      document.getElementById('kpiRatio').textContent = `%${routineShare.toFixed(1).replace('.', ',')} / %${oneOffShare.toFixed(1).replace('.', ',')}`;
      document.getElementById('kpiRatioSub').textContent = `Rutin: ${fmtTLShort(sumRoutine)} • Tek Sef: ${fmtTLShort(sumOneOff)}`;

      // KPI 4: İşlem & Dönem
      document.getElementById('kpiCount').textContent = `${sumTxns.toLocaleString('tr-TR')} İşlem`;
      document.getElementById('kpiCountSub').textContent = `${periods.length} aktif dönem görüntüleniyor`;

      renderMonthlyTrendChart();
      renderCategorySection(periods);
      renderCategoryTrendLineChart();
    }

    function renderMonthlyTrendChart() {
      const ctx = document.getElementById('monthlyTrendChart').getContext('2d');
      const labels = state.monthlyData.map(m => m.l);

      const routineData = [];
      const oneOffData = [];
      const eurData = [];

      state.monthlyData.forEach(m => {
        const met = getMonthMetrics(m);
        routineData.push(state.spendScope === 'oneoff' ? 0 : met.tlR);
        oneOffData.push(state.spendScope === 'routine' ? 0 : met.tlO);
        eurData.push(state.spendScope === 'routine' ? met.eurR : (state.spendScope === 'oneoff' ? met.eurO : met.eurTotalTL));
      });

      const isHi = (m) => state.periodFilter === 'all' || state.periodFilter === m.p;

      const datasets = [
        {
          label: 'Rutin Yaşam (TL)',
          data: routineData,
          backgroundColor: state.monthlyData.map(m => isHi(m) ? '#38BDF8' : 'rgba(56, 189, 248, 0.2)'),
          borderRadius: 4,
          stack: 'spend'
        },
        {
          label: 'Tek Seferlik (TL)',
          data: oneOffData,
          backgroundColor: state.monthlyData.map(m => isHi(m) ? '#D4AF37' : 'rgba(212, 175, 55, 0.2)'),
          borderRadius: 4,
          stack: 'spend'
        },
        {
          label: 'EUR (TL Karşılığı)',
          data: eurData,
          backgroundColor: state.monthlyData.map(m => isHi(m) ? '#34D399' : 'rgba(52, 211, 153, 0.2)'),
          borderRadius: 4,
          stack: 'spend'
        }
      ];

      if (state.budgetTarget > 0) {
        datasets.push({
          type: 'line',
          label: `Baz Hedef (${fmtTLShort(state.budgetTarget)})`,
          data: labels.map(() => state.budgetTarget),
          borderColor: '#34D399',
          borderWidth: 1.5,
          borderDash: [6, 4],
          pointRadius: 0,
          fill: false,
          order: 0
        });
        if (state.spendScope === 'routine') {
          datasets.push({
            type: 'line',
            label: `Koşullu Tavan (${fmtTLShort(state.budgetTarget + 5000)})`,
            data: labels.map(() => state.budgetTarget + 5000),
            borderColor: '#D4AF37',
            borderWidth: 1.5,
            borderDash: [4, 4],
            pointRadius: 0,
            fill: false,
            order: 0
          });
        }
      }

      if (charts.monthly) charts.monthly.destroy();
      charts.monthly = new Chart(ctx, {
        type: 'bar',
        data: { labels, datasets },
        options: {
          responsive: true,
          maintainAspectRatio: false,
          onClick: (evt, els) => {
            if (els.length > 0) {
              const pKey = state.monthlyData[els[0].index].p;
              setPeriodFilter(state.periodFilter === pKey ? 'all' : pKey);
            }
          },
          plugins: {
            legend: { display: false },
            tooltip: {
              backgroundColor: '#0B0D10',
              borderColor: '#232934',
              borderWidth: 1,
              padding: 10,
              callbacks: { label: c => `${c.dataset.label}: ${fmtTL(c.parsed.y)}` }
            }
          },
          scales: {
            x: { stacked: true, grid: { display: false }, ticks: { color: '#9CA3AF', font: { size: 11 } } },
            y: {
              stacked: true,
              grid: { color: 'rgba(35, 41, 52, 0.7)' },
              ticks: { color: '#9CA3AF', font: { size: 11 }, callback: v => (v / 1000).toLocaleString('tr-TR') + 'K' }
            }
          }
        }
      });
    }

    function renderCategorySection(periods) {
      const catEntries = getCategoryTotals(periods);
      const posEntries = catEntries.filter(([, v]) => v > 0);
      const posTotal = posEntries.reduce((s, [, v]) => s + v, 0);
      const netTotal = catEntries.reduce((s, [, v]) => s + v, 0);

      document.getElementById('catTotalBadge').textContent = fmtTL(netTotal);

      const ctx = document.getElementById('categoryDonutChart').getContext('2d');
      if (charts.donut) charts.donut.destroy();
      charts.donut = new Chart(ctx, {
        type: 'doughnut',
        data: {
          labels: posEntries.map(([k]) => k),
          datasets: [{
            data: posEntries.map(([, v]) => v),
            backgroundColor: posEntries.map(([k]) => CAT_COLORS[k] || '#94A3B8'),
            borderColor: '#14181F',
            borderWidth: 2
          }]
        },
        options: {
          responsive: true,
          maintainAspectRatio: false,
          cutout: '66%',
          onClick: (evt, els) => {
            if (els.length > 0) {
              state.selectedCategory = posEntries[els[0].index][0];
              renderCategorySection(periods);
              renderCategoryTrendLineChart();
            }
          },
          plugins: {
            legend: { display: false },
            tooltip: {
              backgroundColor: '#0B0D10',
              borderColor: '#232934',
              borderWidth: 1,
              callbacks: { label: c => `${c.label}: ${fmtTL(c.parsed)}` }
            }
          }
        }
      });

      document.getElementById('categoryTableBody').innerHTML = catEntries.map(([cat, val]) => {
        const share = posTotal > 0 && val > 0 ? (val / posTotal) * 100 : 0;
        const isSel = state.selectedCategory === cat;
        const color = CAT_COLORS[cat] || '#94A3B8';
        return `
          <tr onclick="selectCategory('${escapeHtml(cat)}')" class="cursor-pointer transition hover:bg-[#1A2029] ${isSel ? 'bg-[#1A2029]' : ''}">
            <td class="py-2 pr-2">
              <div class="flex items-center gap-2">
                <span class="h-2.5 w-2.5 shrink-0 rounded-full" style="background:${color}"></span>
                <span class="truncate ${isSel ? 'font-semibold text-[#D4AF37]' : 'text-gray-200'}">${escapeHtml(cat)}</span>
              </div>
            </td>
            <td class="tabular-nums py-2 text-right font-medium ${val < 0 ? 'text-[#34D399]' : 'text-gray-100'}">${fmtTLShort(val)}</td>
            <td class="tabular-nums py-2 pl-2 text-right text-gray-400">${val > 0 ? '%' + share.toFixed(1).replace('.', ',') : '—'}</td>
          </tr>
        `;
      }).join('');
    }

    function selectCategory(cat) {
      state.selectedCategory = cat;
      renderCategorySection(getFilteredPeriods());
      renderCategoryTrendLineChart();
    }

    function renderCategoryTrendLineChart() {
      const cat = state.selectedCategory;
      const rate = state.includeEur ? state.eurRate : 0;
      const labels = state.monthlyData.map(m => m.l);
      const values = state.monthlyData.map(m => {
        let v = 0;
        if (state.spendScope === 'all' || state.spendScope === 'routine') {
          v += (m.tl_r?.[cat] || 0) + (m.eur_r?.[cat] || 0) * rate;
        }
        if (state.spendScope === 'all' || state.spendScope === 'oneoff') {
          v += (m.tl_o?.[cat] || 0) + (m.eur_o?.[cat] || 0) * rate;
        }
        return v;
      });

      const sumCat = values.reduce((a, b) => a + b, 0);
      document.getElementById('selectedCatSubtitle').textContent = cat;
      document.getElementById('selectedCatTotal').textContent = `Toplam: ${fmtTL(sumCat)}`;

      const color = CAT_COLORS[cat] || '#D4AF37';
      const ctx = document.getElementById('categoryTrendChart').getContext('2d');
      if (charts.catTrend) charts.catTrend.destroy();
      charts.catTrend = new Chart(ctx, {
        type: 'line',
        data: {
          labels,
          datasets: [{
            label: cat,
            data: values,
            borderColor: color,
            backgroundColor: color + '22',
            borderWidth: 2,
            pointRadius: 3,
            pointBackgroundColor: color,
            tension: 0.25,
            fill: true
          }]
        },
        options: {
          responsive: true,
          maintainAspectRatio: false,
          plugins: {
            legend: { display: false },
            tooltip: {
              backgroundColor: '#0B0D10',
              borderColor: '#232934',
              borderWidth: 1,
              callbacks: { label: c => `${c.dataset.label}: ${fmtTL(c.parsed.y)}` }
            }
          },
          scales: {
            x: { grid: { display: false }, ticks: { color: '#9CA3AF', font: { size: 10 } } },
            y: {
              grid: { color: 'rgba(35, 41, 52, 0.6)' },
              ticks: { color: '#9CA3AF', font: { size: 10 }, callback: v => (v / 1000).toLocaleString('tr-TR') + 'K' }
            }
          }
        }
      });
    }

    /* =========================================================================
       11. TAB 2: TRANSACTIONS & INLINE EDITING
       ========================================================================= */
    function renderTransactionsTab() {
      const catSel = document.getElementById('txnCatFilter');
      const cardSel = document.getElementById('txnCardFilter');
      const curCat = catSel.value;
      const curCard = cardSel.value;

      const cards = [...new Set(state.transactions.map(t => t.card))].sort();
      catSel.innerHTML = '<option value="all">Tüm Kategoriler</option>' + CATEGORIES.map(c => `<option value="${escapeHtml(c)}">${escapeHtml(c)}</option>`).join('');
      cardSel.innerHTML = '<option value="all">Tüm Kartlar</option>' + cards.map(c => `<option value="${escapeHtml(c)}">${escapeHtml(c)}</option>`).join('');

      if (CATEGORIES.includes(curCat)) catSel.value = curCat;
      if (cards.includes(curCard)) cardSel.value = curCard;

      renderTransactionsTable();
    }

    function getFilteredTransactions() {
      const q = (document.getElementById('txnSearch')?.value || '').toLocaleLowerCase('tr-TR').trim();
      const catF = document.getElementById('txnCatFilter')?.value || 'all';
      const cardF = document.getElementById('txnCardFilter')?.value || 'all';
      const typeF = document.getElementById('txnTypeFilter')?.value || 'all';
      const activePeriods = new Set(getFilteredPeriods().map(p => p.p));

      return state.transactions
        .filter(t => {
          if (!activePeriods.has(t.p)) return false;
          if (!state.includeEur && t.c === 'EUR') return false;
          if (state.spendScope === 'routine' && t.one === 1) return false;
          if (state.spendScope === 'oneoff' && t.one === 0) return false;
          if (typeF === 'routine' && t.one === 1) return false;
          if (typeF === 'oneoff' && t.one === 0) return false;
          if (catF !== 'all' && t.cat !== catF) return false;
          if (cardF !== 'all' && t.card !== cardF) return false;
          if (q && !(t.m.toLocaleLowerCase('tr-TR').includes(q) || t.d.toLowerCase().includes(q) || t.pl.toLocaleLowerCase('tr-TR').includes(q))) return false;
          return true;
        })
        .map(t => ({ ...t, tl: t.c === 'EUR' ? t.a * state.eurRate : t.a }))
        .sort((a, b) => {
          const dir = state.sortAsc ? 1 : -1;
          if (state.sortCol === 'tl') return (a.tl - b.tl) * dir;
          return String(a[state.sortCol] || '').localeCompare(String(b[state.sortCol] || ''), 'tr') * dir;
        });
    }

    function sortTransactions(col) {
      if (state.sortCol === col) state.sortAsc = !state.sortAsc;
      else { state.sortCol = col; state.sortAsc = col !== 'tl'; }
      renderTransactionsTable();
    }

    function renderTransactionsTable() {
      const list = getFilteredTransactions();
      const totalSum = list.reduce((s, t) => s + t.tl, 0);
      const displayList = list.slice(0, 250);

      const tbody = document.getElementById('txnTableBody');
      if (!displayList.length) {
        tbody.innerHTML = '<tr><td colspan="6" class="px-4 py-8 text-center text-gray-500">Seçili filtrelere uygun işlem bulunamadı.</td></tr>';
      } else {
        tbody.innerHTML = displayList.map(t => `
          <tr class="transition hover:bg-[#1A2029]">
            <td class="tabular-nums whitespace-nowrap px-3.5 py-2.5 text-gray-300">
              <div>${escapeHtml(t.d)}</div>
              <div class="text-[10px] text-gray-500">${escapeHtml(t.pl)}</div>
            </td>
            <td class="max-w-xs truncate px-3.5 py-2.5 font-medium text-gray-100" title="${escapeHtml(t.m)}">${escapeHtml(t.m)}</td>
            <td class="whitespace-nowrap px-3.5 py-2.5">
              <select onchange="editTxnInline('${t.id}', 'cat', this.value)" class="rounded-md border border-[#232934] bg-[#0B0D10] px-2 py-1 text-[11px] text-gray-200 focus:border-[#D4AF37] focus:outline-none">
                ${CATEGORIES.map(c => `<option value="${escapeHtml(c)}" ${t.cat === c ? 'selected' : ''}>${escapeHtml(c)}</option>`).join('')}
              </select>
            </td>
            <td class="whitespace-nowrap px-3.5 py-2.5 text-gray-400">${escapeHtml(t.card)}</td>
            <td class="whitespace-nowrap px-3.5 py-2.5">
              <button onclick="editTxnInline('${t.id}', 'one', ${t.one ? 0 : 1})" class="rounded px-2 py-0.5 text-[10px] font-medium transition ${t.one ? 'bg-[#D4AF37]/20 text-[#D4AF37] hover:bg-[#D4AF37]/30' : 'bg-[#38BDF8]/15 text-[#38BDF8] hover:bg-[#38BDF8]/25'}">
                ${t.one ? 'Tek Seferlik' : 'Rutin'}
              </button>
            </td>
            <td class="tabular-nums whitespace-nowrap px-3.5 py-2.5 text-right font-semibold ${t.tl < 0 ? 'text-[#34D399]' : 'text-gray-100'}">
              <div>${fmtTL(t.tl)}</div>
              ${t.c === 'EUR' ? `<div class="text-[10px] font-normal text-[#34D399]">${fmtEUR(t.a)}</div>` : ''}
            </td>
          </tr>
        `).join('');
      }

      document.getElementById('txnCountInfo').textContent = list.length > 250
        ? `Toplam ${list.length.toLocaleString('tr-TR')} işlemden ilk 250 tanesi gösteriliyor.`
        : `Gösterilen: ${list.length.toLocaleString('tr-TR')} işlem`;
      document.getElementById('txnSumInfo').textContent = `Seçili Toplam: ${fmtTL(totalSum)}`;
    }

    function editTxnInline(id, field, newVal) {
      const txn = state.transactions.find(t => t.id === id);
      if (!txn) return;

      const oldCat = txn.cat;
      const oldOne = txn.one;
      txn[field] = newVal;

      // Update monthlyData immediately
      if (state.fullPeriods.includes(txn.p)) {
        rebuildMonthlyFromTransactions(new Set([txn.p]));
      } else {
        // Delta update for baseline-only periods
        const mRec = state.monthlyData.find(m => m.p === txn.p);
        if (mRec) {
          const isTL = txn.c === 'TL';
          const oldBucket = isTL ? (oldOne ? mRec.tl_o : mRec.tl_r) : (oldOne ? mRec.eur_o : mRec.eur_r);
          const newBucket = isTL ? (txn.one ? mRec.tl_o : mRec.tl_r) : (txn.one ? mRec.eur_o : mRec.eur_r);
          oldBucket[oldCat] = Number(((oldBucket[oldCat] || 0) - txn.a).toFixed(2));
          newBucket[txn.cat] = Number(((newBucket[txn.cat] || 0) + txn.a).toFixed(2));
        }
      }

      saveToStorage();
      renderTransactionsTable();
      showToast('İşlem güncellendi.');
    }

    function exportTransactionsCsv() {
      const list = getFilteredTransactions();
      const header = ['Dönem', 'Tarih', 'İşletme', 'Kategori', 'Kart', 'Tür', 'Orijinal Tutar', 'Para Birimi', 'TL Karşılığı'];
      const rows = list.map(t => [
        t.pl, t.d, `"${String(t.m).replace(/"/g, '""')}"`, t.cat, t.card,
        t.one ? 'Tek Seferlik' : 'Rutin', t.a, t.c, t.tl.toFixed(2)
      ]);
      const csv = '\uFEFF' + [header.join(';'), ...rows.map(r => r.join(';'))].join('\n');
      const blob = new Blob([csv], { type: 'text/csv;charset=utf-8;' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = `finans_kokpiti_islemler_${state.periodFilter}.csv`;
      a.click();
      URL.revokeObjectURL(url);
      showToast('CSV dosyası indirildi.');
    }

    /* =========================================================================
       12. TAB 3: CARDS & MERCHANTS
       ========================================================================= */
    function renderCardsTab() {
      const periods = getFilteredPeriods();
      const cards = { 'Ana Kart': 0, 'EUR Kart (9943)': 0, 'Ek Kart (0780)': 0, 'Dijital (1454)': 0 };
      const rate = state.includeEur ? state.eurRate : 0;

      periods.forEach(m => {
        Object.entries(m.cards_tl || {}).forEach(([k, v]) => { cards[k] = (cards[k] || 0) + v; });
        if (rate > 0 && m.eur_total) cards['EUR Kart (9943)'] += m.eur_total * rate;
      });

      const entries = Object.entries(cards).filter(([, v]) => v > 0).sort((a, b) => b[1] - a[1]);
      const grand = entries.reduce((s, [, v]) => s + v, 0) || 1;
      const cardColors = { 'Ana Kart': '#D4AF37', 'EUR Kart (9943)': '#34D399', 'Ek Kart (0780)': '#38BDF8', 'Dijital (1454)': '#A78BFA' };

      const ctx = document.getElementById('cardsBarChart').getContext('2d');
      if (charts.cardsBar) charts.cardsBar.destroy();
      charts.cardsBar = new Chart(ctx, {
        type: 'bar',
        data: {
          labels: entries.map(([k]) => k),
          datasets: [{
            label: 'Net TL',
            data: entries.map(([, v]) => v),
            backgroundColor: entries.map(([k]) => cardColors[k] || '#94A3B8'),
            borderRadius: 6
          }]
        },
        options: {
          indexAxis: 'y',
          responsive: true,
          maintainAspectRatio: false,
          plugins: {
            legend: { display: false },
            tooltip: {
              backgroundColor: '#0B0D10',
              borderColor: '#232934',
              borderWidth: 1,
              callbacks: { label: c => fmtTL(c.parsed.x) }
            }
          },
          scales: {
            x: { grid: { color: 'rgba(35, 41, 52, 0.6)' }, ticks: { color: '#9CA3AF', callback: v => (v / 1000).toLocaleString('tr-TR') + 'K' } },
            y: { grid: { display: false }, ticks: { color: '#E5E7EB' } }
          }
        }
      });

      document.getElementById('cardStatsList').innerHTML = entries.map(([name, val]) => {
        const pct = (val / grand) * 100;
        return `
          <div>
            <div class="mb-1 flex items-center justify-between text-xs">
              <span class="font-medium text-gray-200">${escapeHtml(name)}</span>
              <span class="tabular-nums font-semibold text-white">${fmtTL(val)} <span class="font-normal text-gray-400">(%${pct.toFixed(1).replace('.', ',')})</span></span>
            </div>
            <div class="h-2 w-full overflow-hidden rounded-full bg-[#0B0D10]">
              <div class="h-full rounded-full" style="width:${pct.toFixed(1)}%;background:${cardColors[name] || '#64748B'}"></div>
            </div>
          </div>
        `;
      }).join('');

      // Top 20 Merchants: Live computed if fullPeriods has data, otherwise baseline
      let merchants = BASELINE_TOP_MERCHANTS;
      if (state.fullPeriods.length >= 3 || (state.periodFilter !== 'all' && state.fullPeriods.includes(state.periodFilter))) {
        const filteredTxns = getFilteredTransactions();
        const mMap = {};
        filteredTxns.forEach(t => {
          if (t.tl <= 0) return;
          const key = t.m.slice(0, 26).trim();
          if (!mMap[key]) mMap[key] = { name: key, total: 0, count: 0, cat: t.cat };
          mMap[key].total += t.tl;
          mMap[key].count += 1;
        });
        merchants = Object.values(mMap).sort((a, b) => b.total - a.total).slice(0, 20);
        document.getElementById('merchantsSourceNote').textContent = 'Yüklü işlemlerden canlı hesaplanan sıralama.';
      } else {
        document.getElementById('merchantsSourceNote').textContent = '14 aylık temel veri seti sıralaması (PDF/JSON yüklendikçe canlı güncellenir).';
      }

      const maxVal = merchants[0]?.total || 1;
      document.getElementById('topMerchantsGrid').innerHTML = merchants.map((m, i) => {
        const pct = Math.max(4, (m.total / maxVal) * 100);
        const color = CAT_COLORS[m.cat] || '#D4AF37';
        return `
          <div class="rounded-lg border border-[#232934]/80 bg-[#0B0D10]/70 p-3">
            <div class="flex items-center justify-between gap-2">
              <div class="min-w-0">
                <div class="flex items-center gap-2">
                  <span class="tabular-nums text-[11px] font-semibold text-gray-500">${String(i + 1).padStart(2, '0')}</span>
                  <span class="truncate text-xs font-semibold text-gray-100">${escapeHtml(m.name)}</span>
                </div>
                <div class="mt-1 flex items-center gap-2 text-[11px] text-gray-400">
                  <span class="inline-block h-1.5 w-1.5 rounded-full" style="background:${color}"></span>
                  <span>${escapeHtml(m.cat)}</span>
                  <span>•</span>
                  <span class="tabular-nums">${m.count} işlem</span>
                </div>
              </div>
              <div class="tabular-nums shrink-0 text-xs font-bold text-[#D4AF37]">${fmtTLShort(m.total)}</div>
            </div>
            <div class="mt-2 h-1 w-full overflow-hidden rounded-full bg-[#14181F]">
              <div class="h-full rounded-full" style="width:${pct.toFixed(1)}%;background:${color}"></div>
            </div>
          </div>
        `;
      }).join('');
    }

    /* =========================================================================
       13. TAB 4: PERIOD MANAGEMENT & BACKUP
       ========================================================================= */
    function renderManageTab() {
      document.getElementById('periodsCountBadge').textContent = `${state.monthlyData.length} Dönem`;
      document.getElementById('storageStatusText').textContent =
        `Kayıtlı: ${state.monthlyData.length} dönem, ${state.transactions.length.toLocaleString('tr-TR')} detay işlem (localStorage).`;

      const sorted = [...state.monthlyData].sort((a, b) => b.p.localeCompare(a.p));
      document.getElementById('periodsManageBody').innerHTML = sorted.map(m => {
        const tlTotal = sumObj(m.tl_r) + sumObj(m.tl_o);
        const eurTotal = m.eur_total || 0;
        const src = m.src || 'Ön Yüklü';
        const srcCls = src === 'PDF Yüklendi'
          ? 'bg-[#34D399]/15 text-[#34D399]'
          : (src === 'JSON' ? 'bg-[#38BDF8]/15 text-[#38BDF8]' : 'bg-[#232934] text-gray-300');

        return `
          <tr class="hover:bg-[#1A2029]">
            <td class="px-4 py-3 font-semibold text-white">${escapeHtml(m.l)} <span class="font-normal text-gray-500">(${m.p})</span></td>
            <td class="px-4 py-3 text-gray-400">${escapeHtml(m.k)}</td>
            <td class="tabular-nums px-4 py-3 text-right font-medium text-gray-100">${fmtTL(tlTotal)}</td>
            <td class="tabular-nums px-4 py-3 text-right font-medium ${eurTotal > 0 ? 'text-[#34D399]' : 'text-gray-500'}">${eurTotal > 0 ? fmtEUR(eurTotal) : '—'}</td>
            <td class="tabular-nums px-4 py-3 text-right text-gray-400">${m.n || 0}</td>
            <td class="px-4 py-3"><span class="rounded px-2 py-0.5 text-[10px] font-medium ${srcCls}">${escapeHtml(src)}</span></td>
            <td class="px-4 py-3 text-right">
              <button onclick="deletePeriod('${m.p}')" class="rounded border border-red-500/30 bg-red-500/10 px-2.5 py-1 text-[11px] font-medium text-red-400 hover:bg-red-500/20">Sil</button>
            </td>
          </tr>
        `;
      }).join('');
    }

    function deletePeriod(pKey) {
      state.monthlyData = state.monthlyData.filter(m => m.p !== pKey);
      state.transactions = state.transactions.filter(t => t.p !== pKey);
      state.fullPeriods = state.fullPeriods.filter(p => p !== pKey);
      if (state.periodFilter === pKey) state.periodFilter = 'all';
      saveToStorage();
      populateGlobalPeriodSelect();
      renderAll();
      showToast(`${pKey} dönemi silindi.`);
    }

    function exportFullJson() {
      const payload = {
        default_eur_rate: state.eurRate,
        budgetTarget: state.budgetTarget,
        monthlyData: state.monthlyData,
        transactions: state.transactions
      };
      const blob = new Blob([JSON.stringify(payload, null, 2)], { type: 'application/json' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = `finans_kokpiti_yedek_${new Date().toISOString().slice(0, 10)}.json`;
      a.click();
      URL.revokeObjectURL(url);
      showToast('Tam JSON yedeği indirildi.');
    }

    function resetToBaseline() {
      const btn = document.getElementById('resetBaselineBtn');
      if (!resetConfirmPending) {
        resetConfirmPending = true;
        btn.textContent = 'Emin misiniz? Tekrar Tıklayın';
        setTimeout(() => {
          resetConfirmPending = false;
          btn.textContent = 'Başlangıç Verisine Sıfırla';
        }, 4000);
        return;
      }
      localStorage.removeItem(STORAGE_KEY);
      state.monthlyData = JSON.parse(JSON.stringify(BASELINE_MONTHLY_DATA));
      state.transactions = JSON.parse(JSON.stringify(BASELINE_NOTABLE_TXNS));
      state.fullPeriods = [];
      state.eurRate = DEFAULT_EUR_RATE;
      state.budgetTarget = DEFAULT_BUDGET_TARGET;
      state.periodFilter = 'all';
      document.getElementById('eurRateInput').value = DEFAULT_EUR_RATE;
      document.getElementById('budgetTargetInput').value = DEFAULT_BUDGET_TARGET;
      resetConfirmPending = false;
      btn.textContent = 'Başlangıç Verisine Sıfırla';
      populateGlobalPeriodSelect();
      renderAll();
      showToast('14 aylık başlangıç verisine sıfırlandı.');
    }

    /* =========================================================================
       14. INIT & GLOBAL DRAG-AND-DROP LISTENERS
       ========================================================================= */
    function populateGlobalPeriodSelect() {
      const sel = document.getElementById('globalPeriodSelect');
      const cur = state.periodFilter;
      sel.innerHTML = `<option value="all">Tüm Dönemler (${state.monthlyData.length} Ay)</option>` +
        state.monthlyData.map(m => `<option value="${m.p}">${m.l} (${m.k})</option>`).join('');
      sel.value = state.monthlyData.some(m => m.p === cur) ? cur : 'all';
    }

    function renderAll() {
      if (state.tab === 'overview') renderOverview();
      else if (state.tab === 'transactions') renderTransactionsTab();
      else if (state.tab === 'cards') renderCardsTab();
      else if (state.tab === 'manage') renderManageTab();
    }

    function setupDragAndDrop() {
      const overlay = document.getElementById('globalDropOverlay');
      let dragCounter = 0;

      window.addEventListener('dragenter', (e) => {
        e.preventDefault();
        dragCounter++;
        overlay.classList.remove('hidden');
        overlay.classList.add('flex');
      });

      window.addEventListener('dragover', (e) => {
        e.preventDefault();
      });

      window.addEventListener('dragleave', (e) => {
        e.preventDefault();
        dragCounter--;
        if (dragCounter <= 0) {
          dragCounter = 0;
          overlay.classList.add('hidden');
          overlay.classList.remove('flex');
        }
      });

      window.addEventListener('drop', (e) => {
        e.preventDefault();
        dragCounter = 0;
        overlay.classList.add('hidden');
        overlay.classList.remove('flex');
        if (e.dataTransfer?.files?.length) {
          handleFiles(e.dataTransfer.files);
        }
      });
    }

    window.addEventListener('DOMContentLoaded', () => {
      loadFromStorage();
      document.getElementById('eurRateInput').value = state.eurRate;
      document.getElementById('budgetTargetInput').value = state.budgetTarget;
      populateGlobalPeriodSelect();
      setSpendScope('all');
      setupDragAndDrop();
      switchTab('overview');
    });
  </script>
</body>
</html>
