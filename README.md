<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>KaryaStruktur &amp; RAB Studio</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Chart.js -->
  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
  <!-- Font Awesome -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" />
  <!-- Google Font: Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <style>
    body {
      font-family: 'Inter', sans-serif;
    }
    .tabular-nums {
      font-variant-numeric: tabular-nums;
    }
    .nav-active-desktop {
      background: linear-gradient(90deg, rgba(16, 185, 129, 0.20) 0%, rgba(16, 185, 129, 0.04) 100%);
      color: #6ee7b7;
      border-left: 3px solid #10b981;
    }
    .tab-active-mobile {
      color: #0f766e;
      border-bottom: 3px solid #0f766e;
      font-weight: 700;
    }
    ::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    ::-webkit-scrollbar-track {
      background: #f1f5f9;
    }
    ::-webkit-scrollbar-thumb {
      background: #cbd5e1;
      border-radius: 9999px;
    }
    @media print {
      .no-print { display: none !important; }
      body { background: #fff !important; color: #000 !important; }
      .main-wrapper { margin-left: 0 !important; }
    }
  </style>
</head>
<body class="bg-slate-50 text-slate-800 min-h-screen flex antialiased">

  <!-- ========================================================= -->
  <!-- SIDEBAR DESKTOP (TEMA EMERALD/TEAL GELAP ELEGAN)          -->
  <!-- ========================================================= -->
  <aside class="hidden lg:flex lg:flex-col lg:w-64 lg:fixed lg:inset-y-0 bg-gradient-to-b from-slate-950 via-slate-900 to-teal-950 text-slate-300 border-r border-slate-800/80 z-40 no-print">
    <!-- Logo -->
    <div class="px-5 py-5 flex items-center gap-3 border-b border-white/10">
      <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-emerald-500 to-teal-600 text-white flex items-center justify-center font-extrabold text-base shadow-lg shadow-emerald-900/50">
        KS
      </div>
      <div class="leading-tight">
        <p class="font-extrabold text-white text-sm tracking-tight">KaryaStruktur</p>
        <p class="text-[11px] text-emerald-400 font-semibold">&amp; RAB Studio</p>
      </div>
    </div>

    <!-- Menu Navigasi Sidebar -->
    <nav class="flex-1 py-5 px-3 space-y-1.5 text-sm font-medium">
      <p class="px-3 text-[10px] font-bold uppercase tracking-widest text-slate-500 mb-2">Menu Utama</p>
      <button onclick="switchTab('katalog')" id="side-katalog" class="w-full flex items-center gap-3 px-3.5 py-2.5 rounded-xl text-left transition nav-active-desktop">
        <i class="fa-solid fa-compass-drafting w-4 text-center"></i>
        <span>Katalog Desain &amp; RAB</span>
      </button>
      <button onclick="switchTab('rab')" id="side-rab" class="w-full flex items-center gap-3 px-3.5 py-2.5 rounded-xl text-left hover:bg-white/5 hover:text-white transition">
        <i class="fa-solid fa-calculator w-4 text-center"></i>
        <span>Kalkulator RAB &amp; AHSP</span>
      </button>
      <button onclick="switchTab('schedule')" id="side-schedule" class="w-full flex items-center gap-3 px-3.5 py-2.5 rounded-xl text-left hover:bg-white/5 hover:text-white transition">
        <i class="fa-solid fa-chart-line w-4 text-center"></i>
        <span>Kurva S (Plan vs Actual)</span>
      </button>
      <button onclick="switchTab('pro')" id="side-pro" class="w-full flex items-center gap-3 px-3.5 py-2.5 rounded-xl text-left hover:bg-white/5 hover:text-amber-300 transition">
        <i class="fa-solid fa-crown w-4 text-center text-amber-400"></i>
        <span>Langganan PRO</span>
      </button>
    </nav>

    <!-- Bottom Card di Sidebar -->
    <div class="p-4 border-t border-white/10 space-y-3">
      <div class="rounded-2xl bg-white/5 border border-white/10 p-3.5 space-y-2">
        <div class="flex items-center justify-between">
          <span class="text-[11px] text-slate-400 font-semibold">Status Akun</span>
          <span id="sidebarProDot" class="w-2 h-2 rounded-full bg-slate-400"></span>
        </div>
        <p id="sidebarStatusLabel" class="text-xs font-bold text-white">Free Member</p>
        <button onclick="switchTab('pro')" class="w-full py-1.5 rounded-lg bg-gradient-to-r from-amber-500 to-yellow-500 hover:from-amber-400 hover:to-yellow-400 text-slate-950 text-[11px] font-extrabold transition shadow">
          <i class="fa-solid fa-crown mr-1"></i> Upgrade PRO
        </button>
      </div>
      <button onclick="openAdminModal()" class="w-full flex items-center justify-center gap-2 py-2 rounded-xl bg-white/10 hover:bg-white/15 text-white text-xs font-bold transition border border-white/10">
        <i class="fa-solid fa-shield-halved text-emerald-400"></i> Panel Admin
      </button>
    </div>
  </aside>

  <!-- ========================================================= -->
  <!-- WRAPPER KONTEN KANAN                                      -->
  <!-- ========================================================= -->
  <div class="main-wrapper flex-1 flex flex-col min-w-0 lg:ml-64">

    <!-- HEADER ATAS -->
    <header class="bg-white/95 backdrop-blur border-b border-slate-200 sticky top-0 z-30 no-print">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between gap-3">
        <!-- Mobile Logo -->
        <div class="flex items-center gap-2.5 lg:hidden">
          <div class="w-9 h-9 rounded-xl bg-gradient-to-br from-emerald-600 to-teal-800 text-white flex items-center justify-center font-extrabold text-sm shadow">
            KS
          </div>
          <div class="leading-tight">
            <h1 class="font-extrabold text-slate-900 text-sm">KaryaStruktur</h1>
            <p class="text-[10px] text-teal-700 font-semibold">&amp; RAB Studio</p>
          </div>
        </div>

        <!-- Desktop Breadcrumb / Title -->
        <div class="hidden lg:flex items-center gap-2.5">
          <span class="px-2.5 py-1 rounded-lg bg-emerald-50 text-emerald-800 border border-emerald-200 text-xs font-bold">
            <i class="fa-solid fa-circle-check mr-1 text-emerald-600"></i> Acuan AHSP 2026
          </span>
          <span id="headerPageTitle" class="text-sm font-bold text-slate-700">Katalog Desain &amp; Paket RAB</span>
        </div>

        <!-- Right Actions -->
        <div class="flex items-center gap-2 sm:gap-3 shrink-0">
          <span id="statusBadge" class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-full text-xs font-bold bg-slate-100 text-slate-700 border border-slate-200">
            <i class="fa-solid fa-user text-slate-500"></i>
            <span id="statusBadgeText">Free Member</span>
          </span>
          <button onclick="openAdminModal()" class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-xl text-xs font-bold bg-slate-900 hover:bg-slate-800 text-white transition shadow-sm">
            <i class="fa-solid fa-shield-halved text-emerald-400"></i>
            <span>Admin</span>
          </button>
        </div>
      </div>

      <!-- Mobile Tab Bar -->
      <div class="lg:hidden flex overflow-x-auto border-t border-slate-100 px-3 gap-4 text-xs bg-white">
        <button onclick="switchTab('katalog')" id="mob-katalog" class="py-3 whitespace-nowrap tab-active-mobile flex items-center gap-1.5">
          <i class="fa-solid fa-compass-drafting"></i> Katalog
        </button>
        <button onclick="switchTab('rab')" id="mob-rab" class="py-3 whitespace-nowrap text-slate-500 flex items-center gap-1.5">
          <i class="fa-solid fa-calculator"></i> RAB &amp; AHSP
        </button>
        <button onclick="switchTab('schedule')" id="mob-schedule" class="py-3 whitespace-nowrap text-slate-500 flex items-center gap-1.5">
          <i class="fa-solid fa-chart-line"></i> Kurva S
        </button>
        <button onclick="switchTab('pro')" id="mob-pro" class="py-3 whitespace-nowrap text-slate-500 flex items-center gap-1.5">
          <i class="fa-solid fa-crown text-amber-500"></i> PRO
        </button>
      </div>
    </header>

    <!-- KONTEN UTAMA -->
    <main class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-6">

      <!-- ========================================================= -->
      <!-- TAB 1: KATALOG DESAIN & RAB                               -->
      <!-- ========================================================= -->
      <section id="section-katalog" class="space-y-6">
        <!-- Hero Banner -->
        <div class="bg-gradient-to-br from-slate-950 via-teal-950 to-emerald-800 text-white rounded-3xl p-6 sm:p-8 shadow-xl relative overflow-hidden">
          <div class="absolute -right-16 -top-16 w-72 h-72 rounded-full bg-emerald-400/20 blur-3xl pointer-events-none"></div>
          <div class="absolute left-1/3 bottom-0 w-48 h-48 rounded-full bg-amber-400/10 blur-2xl pointer-events-none"></div>
          <div class="relative z-10 flex flex-col xl:flex-row xl:items-center justify-between gap-6">
            <div class="max-w-2xl space-y-3">
              <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-white/10 border border-white/20 text-emerald-200 text-xs font-semibold">
                <i class="fa-solid fa-layer-group"></i> Platform Desain, RAB &amp; Kontrol Progres Lapangan
              </span>
              <h2 class="text-2xl sm:text-3xl font-extrabold tracking-tight leading-tight">
                Katalog Desain Gambar Kerja &amp; Paket RAB Siap Bangun
              </h2>
              <p class="text-emerald-100/90 text-sm leading-relaxed">
                Pilih template bangunan, klik <strong>Buka di RAB</strong> untuk menghitung AHSP di 9 kota, mencocokkan <strong>Volume Kebutuhan vs Actual Lapangan</strong>, serta memantau <strong>Kurva S Plan vs Actual</strong>.
              </p>
            </div>
            <!-- Filter Kategori -->
            <div class="flex flex-wrap gap-2 shrink-0">
              <button onclick="filterKatalog('all')" data-filter="all" class="filter-btn px-3.5 py-2 rounded-xl text-xs font-bold bg-white text-teal-950 shadow transition">Semua</button>
              <button onclick="filterKatalog('rumah')" data-filter="rumah" class="filter-btn px-3.5 py-2 rounded-xl text-xs font-bold bg-white/10 hover:bg-white/20 text-white border border-white/20 transition">Rumah Tinggal</button>
              <button onclick="filterKatalog('kos')" data-filter="kos" class="filter-btn px-3.5 py-2 rounded-xl text-xs font-bold bg-white/10 hover:bg-white/20 text-white border border-white/20 transition">Kos &amp; Ruko</button>
              <button onclick="filterKatalog('gudang')" data-filter="gudang" class="filter-btn px-3.5 py-2 rounded-xl text-xs font-bold bg-white/10 hover:bg-white/20 text-white border border-white/20 transition">Gedung/Gudang</button>
            </div>
          </div>
        </div>

        <!-- Grid Katalog -->
        <div id="katalogGrid" class="grid grid-cols-1 md:grid-cols-2 xl:grid-cols-3 gap-6"></div>
      </section>

      <!-- ========================================================= -->
      <!-- TAB 2: KALKULATOR RAB & AHSP                              -->
      <!-- ========================================================= -->
      <section id="section-rab" class="hidden space-y-6">
        <!-- Toolbar -->
        <div class="bg-white rounded-2xl p-5 border border-slate-200 shadow-sm no-print">
          <div class="flex flex-col xl:flex-row xl:items-end justify-between gap-4">
            <div class="grid grid-cols-1 sm:grid-cols-3 gap-4 flex-1">
              <div>
                <label class="block text-[11px] font-bold text-slate-500 uppercase tracking-wide mb-1.5">Pilih Kota (IKK &amp; Upah)</label>
                <select id="citySelect" onchange="recalculateAll()" class="w-full rounded-xl border border-teal-200 bg-teal-50/70 px-3.5 py-2.5 text-sm font-bold text-slate-900 focus:outline-none focus:ring-2 focus:ring-emerald-500"></select>
              </div>
              <div>
                <label class="block text-[11px] font-bold text-slate-500 uppercase tracking-wide mb-1.5">Nama Proyek</label>
                <input id="projectName" type="text" value="Pembangunan Rumah Minimalis Tipe 45" class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-emerald-500" />
              </div>
              <div>
                <label class="block text-[11px] font-bold text-slate-500 uppercase tracking-wide mb-1.5">Indeks Kemahalan (IKK)</label>
                <div id="ikkDisplay" class="w-full rounded-xl bg-slate-100 border border-slate-200 px-3.5 py-2.5 text-sm font-extrabold text-teal-800 tabular-nums">1.12 (Bontang)</div>
              </div>
            </div>

            <div class="flex flex-wrap gap-2 shrink-0">
              <button onclick="addRabRow()" class="px-3.5 py-2.5 rounded-xl text-xs font-bold bg-teal-700 hover:bg-teal-800 text-white shadow-sm transition flex items-center gap-1.5">
                <i class="fa-solid fa-plus"></i> Tambah Item
              </button>
              <button onclick="exportCSV()" class="px-3.5 py-2.5 rounded-xl text-xs font-bold bg-emerald-600 hover:bg-emerald-700 text-white shadow-sm transition flex items-center gap-1.5">
                <i class="fa-solid fa-file-csv"></i> Export CSV
                <i class="fa-solid fa-lock pro-lock-icon text-[10px]"></i>
              </button>
              <button onclick="printPDF()" class="px-3.5 py-2.5 rounded-xl text-xs font-bold bg-slate-900 hover:bg-slate-800 text-white shadow-sm transition flex items-center gap-1.5">
                <i class="fa-solid fa-print"></i> Cetak / PDF
                <i class="fa-solid fa-lock pro-lock-icon text-[10px]"></i>
              </button>
            </div>
          </div>
        </div>

        <!-- 4 Kartu Ringkasan -->
        <div class="grid grid-cols-2 xl:grid-cols-4 gap-4">
          <div class="bg-white p-4 sm:p-5 rounded-2xl border border-slate-200 shadow-sm">
            <div class="flex items-center justify-between mb-1">
              <p class="text-xs font-semibold text-slate-500">Total Material (RAB)</p>
              <i class="fa-solid fa-cubes text-slate-300"></i>
            </div>
            <p id="totalMaterial" class="text-lg sm:text-xl font-extrabold text-slate-900 tabular-nums">Rp 0</p>
          </div>
          <div class="bg-white p-4 sm:p-5 rounded-2xl border border-slate-200 shadow-sm">
            <div class="flex items-center justify-between mb-1">
              <p class="text-xs font-semibold text-slate-500">Total Upah Tukang</p>
              <i class="fa-solid fa-people-carry-box text-slate-300"></i>
            </div>
            <p id="totalUpah" class="text-lg sm:text-xl font-extrabold text-slate-900 tabular-nums">Rp 0</p>
          </div>
          <div class="bg-white p-4 sm:p-5 rounded-2xl border border-slate-200 shadow-sm">
            <div class="flex items-center justify-between mb-1">
              <p class="text-xs font-semibold text-slate-500">Progres Actual Fisik</p>
              <i class="fa-solid fa-bars-progress text-amber-500"></i>
            </div>
            <p id="overallActualPct" class="text-lg sm:text-xl font-extrabold text-amber-600 tabular-nums">0.0%</p>
            <p id="totalHOK" class="text-[11px] font-semibold text-slate-500 mt-0.5 tabular-nums">0 HOK total</p>
          </div>
          <div class="bg-gradient-to-br from-slate-950 to-teal-900 text-white p-4 sm:p-5 rounded-2xl shadow-lg">
            <div class="flex items-center justify-between mb-1">
              <p class="text-xs font-semibold text-emerald-200">Grand Total RAB</p>
              <i class="fa-solid fa-sack-dollar text-emerald-400"></i>
            </div>
            <p id="grandTotalRab" class="text-lg sm:text-xl font-extrabold text-emerald-300 tabular-nums">Rp 0</p>
            <p id="realizedCostRab" class="text-[11px] font-medium text-emerald-100/80 mt-0.5 tabular-nums">Terpasang: Rp 0</p>
          </div>
        </div>

        <!-- Tabel RAB + Pencocokan Volume Actual -->
        <div class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden">
          <div class="px-5 py-3.5 border-b border-slate-200 flex flex-col sm:flex-row sm:items-center justify-between gap-2 bg-slate-50/80">
            <div>
              <h3 class="font-bold text-slate-900 text-sm">Rincian Item Pekerjaan (AHSP) &amp; Pencocokan Volume Lapangan</h3>
              <p class="text-xs text-slate-500">Isi kolom <strong>Vol. Actual / Terpasang</strong> sesuai progres lapangan untuk menghitung Sisa &amp; % Progres otomatis.</p>
            </div>
            <span id="rabCityBadge" class="inline-flex items-center px-3 py-1 rounded-full bg-emerald-100 text-emerald-800 text-xs font-bold self-start sm:self-auto">
              <i class="fa-solid fa-location-dot mr-1.5"></i> Bontang (IKK 1.12)
            </span>
          </div>
          <div class="overflow-x-auto">
            <table class="w-full text-sm text-left min-w-[1040px]">
              <thead class="bg-slate-100 text-slate-600 text-[10px] uppercase tracking-wider border-b border-slate-200">
                <tr>
                  <th class="px-4 py-3">Uraian Pekerjaan</th>
                  <th class="px-2 py-3 text-center w-16">Sat</th>
                  <th class="px-2 py-3 text-right w-24">Vol. Kebutuhan (RAB)</th>
                  <th class="px-2 py-3 text-right w-28 bg-amber-50/70 text-amber-900">Vol. Actual / Terpasang</th>
                  <th class="px-2 py-3 text-right w-24">Sisa / Selisih</th>
                  <th class="px-3 py-3 text-center w-28">% Progres</th>
                  <th class="px-2 py-3 text-right">Harga Bahan / Sat</th>
                  <th class="px-2 py-3 text-right">Upah / Sat</th>
                  <th class="px-4 py-3 text-right">Total RAB</th>
                  <th class="px-2 py-3 text-center w-12 no-print">Aksi</th>
                </tr>
              </thead>
              <tbody id="rabTableBody" class="divide-y divide-slate-100"></tbody>
              <tfoot class="bg-slate-950 text-white font-bold text-sm">
                <tr>
                  <td colspan="8" class="px-4 py-3.5 text-right text-slate-300">GRAND TOTAL RAB (KEBUTUHAN)</td>
                  <td id="rabFooterTotal" class="px-4 py-3.5 text-right text-emerald-300 tabular-nums">Rp 0</td>
                  <td class="no-print"></td>
                </tr>
              </tfoot>
            </table>
          </div>
        </div>

        <!-- Rekap Otomatis Pencocokan Bahan & Tenaga Kerja (Kebutuhan vs Terpakai vs Sisa) -->
        <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
          <div class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden">
            <div class="px-5 py-3.5 bg-slate-950 text-white flex items-center justify-between">
              <h4 class="font-bold text-sm flex items-center gap-2"><i class="fa-solid fa-boxes-stacked text-emerald-400"></i> Kebutuhan Material (RAB vs Actual)</h4>
              <span class="text-[11px] text-slate-400">Pencocokan Otomatis</span>
            </div>
            <div class="overflow-x-auto">
              <table class="w-full text-xs text-left">
                <thead class="bg-slate-50 text-slate-500 uppercase border-b border-slate-200">
                  <tr>
                    <th class="px-4 py-2.5">Material Utama</th>
                    <th class="px-3 py-2.5 text-right">Total Kebutuhan</th>
                    <th class="px-3 py-2.5 text-right text-amber-700">Terpakai</th>
                    <th class="px-4 py-2.5 text-right text-emerald-700">Sisa Kebutuhan</th>
                  </tr>
                </thead>
                <tbody id="materialSummaryList" class="divide-y divide-slate-100 text-sm"></tbody>
              </table>
            </div>
          </div>

          <div class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden">
            <div class="px-5 py-3.5 bg-teal-800 text-white flex items-center justify-between">
              <h4 class="font-bold text-sm flex items-center gap-2"><i class="fa-solid fa-helmet-safety text-amber-300"></i> Tenaga Kerja HOK (RAB vs Actual)</h4>
              <span class="text-[11px] text-teal-200">Hari Orang Kerja</span>
            </div>
            <div class="overflow-x-auto">
              <table class="w-full text-xs text-left">
                <thead class="bg-slate-50 text-slate-500 uppercase border-b border-slate-200">
                  <tr>
                    <th class="px-4 py-2.5">Tenaga Kerja</th>
                    <th class="px-3 py-2.5 text-right">Total Kebutuhan</th>
                    <th class="px-3 py-2.5 text-right text-amber-700">Terpakai</th>
                    <th class="px-4 py-2.5 text-right text-emerald-700">Sisa Kebutuhan</th>
                  </tr>
                </thead>
                <tbody id="laborSummaryList" class="divide-y divide-slate-100 text-sm"></tbody>
              </table>
            </div>
          </div>
        </div>
      </section>

      <!-- ========================================================= -->
      <!-- TAB 3: TIME SCHEDULE & KURVA S (PLAN VS ACTUAL)           -->
      <!-- ========================================================= -->
      <section id="section-schedule" class="hidden space-y-6">
        <!-- Toolbar Durasi & Sinkronisasi -->
        <div class="bg-white rounded-2xl p-5 border border-slate-200 shadow-sm flex flex-col lg:flex-row lg:items-end justify-between gap-4">
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 flex-1 max-w-md">
            <div>
              <label class="block text-[11px] font-bold text-slate-500 uppercase mb-1.5">Durasi Proyek</label>
              <input id="durationValue" type="number" min="1" max="60" value="6" oninput="onDurationChange()" class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm font-bold tabular-nums focus:outline-none focus:ring-2 focus:ring-emerald-500" />
            </div>
            <div>
              <label class="block text-[11px] font-bold text-slate-500 uppercase mb-1.5">Satuan Waktu</label>
              <select id="durationUnit" onchange="onDurationChange()" class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm font-semibold bg-slate-50 focus:outline-none focus:ring-2 focus:ring-emerald-500">
                <option value="bulan" selected>Bulan</option>
                <option value="tahun">Tahun</option>
              </select>
            </div>
          </div>
          <div class="flex flex-wrap items-center gap-3">
            <button onclick="syncActualFromRab()" class="px-4 py-2.5 rounded-xl bg-amber-500 hover:bg-amber-600 text-slate-950 font-extrabold text-xs shadow-sm transition flex items-center gap-2">
              <i class="fa-solid fa-rotate"></i> Sinkron dari Volume Actual RAB
            </button>
            <div class="text-left sm:text-right pl-2 border-l border-slate-200">
              <p class="text-[11px] text-slate-500 font-medium">Total Durasi</p>
              <p id="durationLabel" class="text-base font-extrabold text-teal-700">6 Bulan</p>
            </div>
          </div>
        </div>

        <!-- 3 Card Ringkasan Kurva S: Total Plan, Total Actual, Deviasi -->
        <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
          <div class="bg-white p-5 rounded-2xl border border-slate-200 shadow-sm">
            <p class="text-xs font-semibold text-slate-500 flex items-center gap-2"><span class="w-2.5 h-2.5 rounded-full bg-teal-700 inline-block"></span> Total Plan (%)</p>
            <p id="cardTotalPlan" class="text-2xl font-extrabold text-teal-800 mt-1 tabular-nums">100.0%</p>
            <p class="text-[11px] text-slate-400 mt-0.5">Target kumulatif pada periode berjalan</p>
          </div>
          <div class="bg-white p-5 rounded-2xl border border-slate-200 shadow-sm">
            <p class="text-xs font-semibold text-slate-500 flex items-center gap-2"><span class="w-2.5 h-2.5 rounded-full bg-amber-500 inline-block"></span> Total Actual (%)</p>
            <p id="cardTotalActual" class="text-2xl font-extrabold text-amber-600 mt-1 tabular-nums">0.0%</p>
            <p class="text-[11px] text-slate-400 mt-0.5">Realisasi kumulatif di lapangan</p>
          </div>
          <div id="cardDeviasiBox" class="p-5 rounded-2xl border shadow-sm bg-emerald-50 border-emerald-200">
            <p class="text-xs font-bold text-slate-700">Deviasi (Actual − Plan)</p>
            <p id="cardDeviasiValue" class="text-2xl font-extrabold text-emerald-700 mt-1 tabular-nums">0.0%</p>
            <p id="cardDeviasiLabel" class="text-[11px] font-bold text-emerald-700 mt-0.5">On Track</p>
          </div>
        </div>

        <!-- Grafik Kurva S Dual Line (Plan vs Actual) -->
        <div class="bg-white rounded-2xl p-5 sm:p-6 border border-slate-200 shadow-sm">
          <div class="flex flex-wrap items-center justify-between gap-2 mb-4">
            <div>
              <h3 class="font-bold text-slate-900 text-sm sm:text-base">Grafik Kurva S: Rencana (Plan) vs Realisasi (Actual)</h3>
              <p class="text-xs text-slate-500">Bandingkan garis Rencana (teal solid) dengan Realisasi lapangan (amber dashed).</p>
            </div>
            <div class="flex items-center gap-3 text-xs font-bold">
              <span class="flex items-center gap-1.5 text-teal-800"><span class="w-4 h-0.5 bg-teal-700 inline-block"></span> Plan (%)</span>
              <span class="flex items-center gap-1.5 text-amber-600"><span class="w-4 h-0.5 border-t-2 border-dashed border-amber-500 inline-block"></span> Actual (%)</span>
            </div>
          </div>
          <div class="h-72 sm:h-80 w-full relative">
            <canvas id="sCurveChart"></canvas>
          </div>
        </div>

        <!-- Tabel Input Kurva S Per Periode -->
        <div class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden">
          <div class="px-5 py-3.5 border-b border-slate-200 bg-slate-50/80 flex flex-wrap items-center justify-between gap-2">
            <div>
              <h3 class="font-bold text-slate-900 text-sm">Input Nilai Kurva S Actual Kumulatif (%) per Periode</h3>
              <p class="text-xs text-slate-500">Edit angka Actual (%) langsung di tiap periode atau gunakan tombol <strong>Sinkron dari Volume Actual RAB</strong>.</p>
            </div>
            <button onclick="resetActualCurve()" class="px-3 py-1.5 rounded-lg border border-slate-300 text-slate-600 hover:bg-slate-100 text-xs font-bold">Reset Actual</button>
          </div>
          <div class="overflow-x-auto">
            <table class="w-full text-sm text-left min-w-[560px]">
              <thead class="bg-slate-100 text-slate-600 text-[11px] uppercase border-b border-slate-200">
                <tr>
                  <th class="px-4 py-3">Periode</th>
                  <th class="px-4 py-3 text-right">Plan Kumulatif (%)</th>
                  <th class="px-4 py-3 text-right bg-amber-50/70 text-amber-900">Actual Kumulatif (%)</th>
                  <th class="px-4 py-3 text-right">Deviasi (%)</th>
                  <th class="px-4 py-3 text-center">Status</th>
                </tr>
              </thead>
              <tbody id="periodActualTableBody" class="divide-y divide-slate-100"></tbody>
            </table>
          </div>
        </div>

        <!-- Tabel Bobot Pekerjaan (Plan vs Realisasi Item vs Bobot Actual) -->
        <div class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden">
          <div class="px-5 py-3.5 border-b border-slate-200 bg-slate-50/80 flex flex-wrap items-center justify-between gap-2">
            <div>
              <h3 class="font-bold text-slate-900 text-sm">Tabel Bobot Pekerjaan: Plan (%) vs Realisasi Item vs Bobot Actual (%)</h3>
              <p class="text-xs text-slate-500">Terhubung langsung ke <strong>RAB &amp; AHSP</strong> kota aktif. Klik nama pekerjaan untuk membuka &amp; mengedit di RAB.</p>
            </div>
            <span id="scheduleCityBadge" class="inline-flex items-center px-3 py-1 rounded-full bg-emerald-100 text-emerald-800 text-xs font-bold">
              <i class="fa-solid fa-location-dot mr-1.5"></i> Bontang (IKK 1.12)
            </span>
          </div>
          <div class="overflow-x-auto">
            <table class="w-full text-sm text-left min-w-[740px]">
              <thead class="bg-slate-100 text-slate-600 text-[11px] uppercase border-b border-slate-200">
                <tr>
                  <th class="px-4 py-3">Tahapan / Item Pekerjaan (Klik ke RAB &amp; AHSP)</th>
                  <th class="px-3 py-3 text-right w-28">Bobot Plan (%)</th>
                  <th class="px-3 py-3 text-right w-32">% Realisasi Item</th>
                  <th class="px-3 py-3 text-right w-28">Bobot Actual (%)</th>
                  <th class="px-3 py-3 w-36">Periode</th>
                  <th class="px-4 py-3 w-44">Progress Bar</th>
                </tr>
              </thead>
              <tbody id="scheduleTableBody" class="divide-y divide-slate-100"></tbody>
              <tfoot class="bg-slate-950 text-white font-bold text-xs">
                <tr>
                  <td class="px-4 py-3 text-slate-300">TOTAL PEMBOBOTAN (LINK RAB &amp; AHSP)</td>
                  <td id="scheduleTotalPlanWeight" class="px-3 py-3 text-right text-emerald-300 tabular-nums">100.0%</td>
                  <td class="px-3 py-3 text-right text-slate-400">—</td>
                  <td id="scheduleTotalActualWeight" class="px-3 py-3 text-right text-amber-300 tabular-nums">0.0%</td>
                  <td colspan="2" id="scheduleTotalRabFooter" class="px-4 py-3 text-right text-emerald-200 tabular-nums">Grand Total: Rp 0</td>
                </tr>
              </tfoot>
            </table>
          </div>
        </div>
      </section>

      <!-- ========================================================= -->
      <!-- TAB 4: LANGGANAN PRO                                      -->
      <!-- ========================================================= -->
      <section id="section-pro" class="hidden space-y-6">
        <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
          <!-- Pembayaran DANA -->
          <div class="bg-white rounded-2xl border border-slate-200 p-6 shadow-sm space-y-5">
            <div class="flex flex-wrap items-center justify-between gap-2">
              <span class="px-3 py-1 rounded-full bg-amber-100 text-amber-800 text-xs font-extrabold border border-amber-300">
                <i class="fa-solid fa-crown mr-1 text-amber-600"></i> PAKET PRO MEMBER
              </span>
              <span id="proPriceBadge" class="text-xl font-extrabold text-teal-800 tabular-nums">Rp 20.000 / bulan</span>
            </div>

            <p class="text-sm text-slate-600 leading-relaxed">
              Buka semua fitur terkunci selama 30 hari penuh: <strong>Download Gambar Kerja</strong>, <strong>Export CSV / Excel RAB</strong>, dan <strong>Cetak / PDF Laporan</strong> tanpa batas.
            </p>

            <!-- Box DANA -->
            <div class="bg-gradient-to-br from-sky-50 to-blue-50 border border-sky-200 rounded-2xl p-4 space-y-2.5">
              <div class="flex items-center justify-between">
                <p class="text-xs font-bold text-sky-900 uppercase tracking-wide"><i class="fa-solid fa-wallet mr-1.5"></i>Transfer via DANA</p>
                <span class="text-[11px] font-bold text-sky-700 bg-white px-2 py-0.5 rounded-full border border-sky-200">Aktif 24 Jam</span>
              </div>
              <div class="flex items-center justify-between gap-2">
                <span id="danaNumberDisplay" class="text-2xl font-mono font-extrabold text-slate-900 tracking-wider">081258730004</span>
                <button onclick="copyText(document.getElementById('danaNumberDisplay').innerText, 'Nomor DANA berhasil disalin!')" class="px-3.5 py-2 rounded-xl bg-sky-600 hover:bg-sky-700 text-white text-xs font-bold shadow-sm transition shrink-0">
                  <i class="fa-regular fa-copy mr-1"></i> Salin
                </button>
              </div>
              <p class="text-xs text-slate-600">Nominal transfer: <strong id="danaNominalDisplay" class="text-slate-900">Rp 20.000</strong> / 1 bulan</p>
            </div>

            <!-- Form Konfirmasi WA -->
            <form onsubmit="submitPaymentProof(event)" class="space-y-3 pt-1">
              <h4 class="text-xs font-bold text-slate-700 uppercase">Konfirmasi Pembayaran</h4>
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                <input id="buyerName" type="text" required placeholder="Nama Lengkap" class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm focus:outline-none focus:ring-2 focus:ring-emerald-500" />
                <input id="buyerEmail" type="email" required placeholder="Email Akun" class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm focus:outline-none focus:ring-2 focus:ring-emerald-500" />
              </div>
              <button type="submit" class="w-full py-3 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-bold text-sm shadow transition flex items-center justify-center gap-2">
                <i class="fa-brands fa-whatsapp text-lg"></i> Konfirmasi via WhatsApp Admin
              </button>
            </form>
          </div>

          <!-- Redeem Voucher -->
          <div class="bg-white rounded-2xl border border-slate-200 p-6 shadow-sm flex flex-col justify-between gap-6">
            <div class="space-y-4">
              <div class="flex items-center gap-3">
                <div class="w-10 h-10 rounded-xl bg-emerald-100 text-emerald-700 flex items-center justify-center text-lg">
                  <i class="fa-solid fa-ticket"></i>
                </div>
                <div>
                  <h3 class="font-bold text-slate-900 text-base">Redeem Kode Voucher PRO</h3>
                  <p class="text-xs text-slate-500">Masukkan kode aktivasi yang diberikan admin.</p>
                </div>
              </div>

              <div class="flex flex-col sm:flex-row gap-2">
                <input id="voucherInput" type="text" placeholder="Contoh: KARYA-PRO2026" class="flex-1 rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm uppercase font-mono font-semibold focus:outline-none focus:ring-2 focus:ring-emerald-500" />
                <button onclick="redeemVoucher()" class="px-5 py-2.5 rounded-xl bg-teal-700 hover:bg-teal-800 text-white font-bold text-sm shadow-sm transition shrink-0">
                  Aktifkan
                </button>
              </div>
              <p id="voucherMessage" class="text-xs font-semibold hidden px-3 py-2 rounded-lg"></p>
            </div>

            <div class="space-y-2 border-t border-slate-100 pt-5">
              <p class="text-xs font-bold text-slate-500 uppercase">Status Langganan Saat Ini</p>
              <div id="proStatusCard" class="p-4 rounded-xl bg-slate-50 border border-slate-200 text-sm font-semibold text-slate-700 flex items-center gap-3"></div>
            </div>
          </div>
        </div>
      </section>

    </main>

    <!-- FOOTER -->
    <footer class="bg-white border-t border-slate-200 py-4 mt-8 no-print">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col sm:flex-row items-center justify-between gap-2 text-xs text-slate-500">
        <span>© 2026 <strong>KaryaStruktur &amp; RAB Studio</strong> — Seluruh hak cipta dilindungi.</span>
        <button onclick="openAdminModal()" class="text-slate-500 hover:text-teal-700 font-semibold underline">Admin Login</button>
      </div>
    </footer>
  </div>

  <!-- ========================================================= -->
  <!-- MODAL ADMIN LOGIN & PANEL ADMIN                           -->
  <!-- ========================================================= -->
  <div id="adminModal" class="fixed inset-0 bg-slate-950/65 backdrop-blur-sm z-50 hidden items-center justify-center p-4 no-print">
    <div class="bg-white rounded-2xl max-w-lg w-full shadow-2xl overflow-hidden">
      <div class="bg-slate-950 text-white px-5 py-4 flex items-center justify-between">
        <h3 class="font-bold text-sm flex items-center gap-2">
          <i class="fa-solid fa-shield-halved text-emerald-400"></i> Panel Admin KaryaStruktur
        </h3>
        <button onclick="closeAdminModal()" class="text-slate-400 hover:text-white p-1"><i class="fa-solid fa-xmark text-lg"></i></button>
      </div>

      <!-- Login Admin -->
      <div id="adminLoginView" class="p-6 space-y-4">
        <p class="text-xs text-slate-500">Masukkan kredensial admin untuk mengelola status PRO, kode voucher, nomor DANA, dan harga langganan.</p>
        <div>
          <label class="block text-xs font-bold text-slate-700 mb-1">Username</label>
          <input id="adminUsername" type="text" placeholder="Username admin" class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm focus:outline-none focus:ring-2 focus:ring-emerald-500" />
        </div>
        <div>
          <label class="block text-xs font-bold text-slate-700 mb-1">Password</label>
          <input id="adminPassword" type="password" placeholder="Password admin" onkeydown="if(event.key==='Enter') doAdminLogin()" class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm focus:outline-none focus:ring-2 focus:ring-emerald-500" />
        </div>
        <p id="adminLoginError" class="text-xs font-semibold text-rose-600 bg-rose-50 border border-rose-200 px-3 py-2 rounded-lg hidden">
          Username atau password admin salah!
        </p>
        <button onclick="doAdminLogin()" class="w-full py-2.5 rounded-xl bg-slate-950 hover:bg-slate-800 text-white font-bold text-sm shadow transition">
          Masuk Panel Admin
        </button>
      </div>

      <!-- Dashboard Admin -->
      <div id="adminPanelView" class="hidden p-6 space-y-5 max-h-[82vh] overflow-y-auto">
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 p-4 rounded-xl bg-slate-50 border border-slate-200">
          <div>
            <p class="text-xs font-bold text-slate-900">Status PRO Member (30 Hari)</p>
            <p class="text-[11px] text-slate-500">Aktifkan / nonaktifkan akses PRO pada browser ini.</p>
          </div>
          <button onclick="toggleProByAdmin()" id="adminToggleProBtn" class="px-4 py-2 rounded-xl text-xs font-bold bg-teal-700 hover:bg-teal-800 text-white transition shrink-0">
            Aktifkan PRO
          </button>
        </div>

        <div class="space-y-2.5">
          <div class="flex items-center justify-between gap-2">
            <h4 class="text-xs font-bold text-slate-800 uppercase">Daftar Kode Voucher PRO</h4>
            <button onclick="generateRandomVoucher()" class="px-3 py-1.5 rounded-lg bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold transition">
              <i class="fa-solid fa-plus mr-1"></i> Generate Kode
            </button>
          </div>
          <ul id="adminVoucherList" class="space-y-2 text-xs"></ul>
        </div>

        <div class="space-y-3 border-t border-slate-200 pt-4">
          <h4 class="text-xs font-bold text-slate-800 uppercase">Pengaturan Pembayaran</h4>
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            <div>
              <label class="block text-[11px] font-bold text-slate-600 mb-1">Nomor DANA Tujuan</label>
              <input id="adminDanaInput" type="text" class="w-full rounded-xl border border-slate-300 px-3 py-2 text-xs font-mono focus:outline-none focus:ring-2 focus:ring-emerald-500" />
            </div>
            <div>
              <label class="block text-[11px] font-bold text-slate-600 mb-1">Harga / Bulan (Rp)</label>
              <input id="adminPriceInput" type="number" min="1000" step="1000" class="w-full rounded-xl border border-slate-300 px-3 py-2 text-xs font-bold focus:outline-none focus:ring-2 focus:ring-emerald-500" />
            </div>
          </div>
          <button onclick="saveAdminSettings()" class="w-full py-2.5 rounded-xl bg-teal-700 hover:bg-teal-800 text-white text-xs font-bold shadow-sm transition">
            <i class="fa-solid fa-floppy-disk mr-1"></i> Simpan Pengaturan
          </button>
        </div>

        <button onclick="logoutAdmin()" class="w-full py-2.5 rounded-xl border border-slate-300 text-slate-600 hover:bg-slate-50 text-xs font-bold transition">
          Keluar dari Panel Admin
        </button>
      </div>
    </div>
  </div>

  <!-- TOAST -->
  <div id="toast" class="fixed bottom-5 right-5 z-50 hidden bg-slate-950 text-white px-4 py-3 rounded-xl text-xs font-semibold shadow-2xl border border-slate-700 no-print flex items-center gap-2"></div>

  <!-- ========================================================= -->
  <!-- JAVASCRIPT                                                -->
  <!-- ========================================================= -->
  <script>
    const CITIES = [
      { name: "Bontang", ikk: 1.12 },
      { name: "Balikpapan", ikk: 1.10 },
      { name: "Samarinda", ikk: 1.09 },
      { name: "Jakarta", ikk: 1.00 },
      { name: "Surabaya", ikk: 0.98 },
      { name: "Bandung", ikk: 0.96 },
      { name: "Yogyakarta", ikk: 0.90 },
      { name: "Makassar", ikk: 1.03 },
      { name: "Medan", ikk: 0.99 }
    ];

    const PAGE_TITLES = {
      katalog: "Katalog Desain & Paket RAB",
      rab: "Kalkulator RAB, AHSP & Volume Actual",
      schedule: "Time Schedule & Kurva S (Plan vs Actual)",
      pro: "Langganan PRO Member"
    };

    function getBlueprintSVG(type) {
      if (type === 'rumah') {
        return `<svg viewBox="0 0 280 120" class="w-full h-full" xmlns="http://www.w3.org/2000/svg">
          <defs><pattern id="gridR" width="14" height="14" patternUnits="userSpaceOnUse"><path d="M 14 0 L 0 0 0 14" fill="none" stroke="rgba(255,255,255,0.08)" stroke-width="0.6"/></pattern></defs>
          <rect width="280" height="120" fill="url(#gridR)"/>
          <path d="M55 95 L55 56 L115 32 L175 56 L175 95 Z" fill="rgba(16,185,129,0.16)" stroke="#6ee7b7" stroke-width="2"/>
          <path d="M44 60 L115 28 L186 60" fill="none" stroke="#a7f3d0" stroke-width="2.5" stroke-linecap="round"/>
          <rect x="78" y="64" width="22" height="31" fill="rgba(255,255,255,0.1)" stroke="#6ee7b7" stroke-width="1.5"/>
          <rect x="115" y="64" width="38" height="18" fill="rgba(255,255,255,0.15)" stroke="#6ee7b7" stroke-width="1.5"/>
          <rect x="175" y="68" width="52" height="27" fill="rgba(16,185,129,0.1)" stroke="#6ee7b7" stroke-width="1.5"/>
          <line x1="30" y1="95" x2="250" y2="95" stroke="rgba(255,255,255,0.4)" stroke-width="1.5"/>
          <line x1="55" y1="106" x2="227" y2="106" stroke="#34d399" stroke-width="1" stroke-dasharray="3 3"/>
        </svg>`;
      }
      if (type === 'kos') {
        return `<svg viewBox="0 0 280 120" class="w-full h-full" xmlns="http://www.w3.org/2000/svg">
          <defs><pattern id="gridK" width="14" height="14" patternUnits="userSpaceOnUse"><path d="M 14 0 L 0 0 0 14" fill="none" stroke="rgba(255,255,255,0.08)" stroke-width="0.6"/></pattern></defs>
          <rect width="280" height="120" fill="url(#gridK)"/>
          <rect x="52" y="28" width="176" height="67" fill="rgba(16,185,129,0.14)" stroke="#6ee7b7" stroke-width="2"/>
          <line x1="52" y1="62" x2="228" y2="62" stroke="#a7f3d0" stroke-width="2"/>
          <rect x="68" y="38" width="22" height="15" fill="rgba(255,255,255,0.15)" stroke="#6ee7b7" stroke-width="1.3"/>
          <rect x="108" y="38" width="22" height="15" fill="rgba(255,255,255,0.15)" stroke="#6ee7b7" stroke-width="1.3"/>
          <rect x="148" y="38" width="22" height="15" fill="rgba(255,255,255,0.15)" stroke="#6ee7b7" stroke-width="1.3"/>
          <rect x="188" y="38" width="22" height="15" fill="rgba(255,255,255,0.15)" stroke="#6ee7b7" stroke-width="1.3"/>
          <rect x="68" y="70" width="22" height="25" fill="rgba(255,255,255,0.12)" stroke="#6ee7b7" stroke-width="1.3"/>
          <rect x="108" y="70" width="22" height="25" fill="rgba(255,255,255,0.12)" stroke="#6ee7b7" stroke-width="1.3"/>
          <rect x="148" y="70" width="22" height="25" fill="rgba(255,255,255,0.12)" stroke="#6ee7b7" stroke-width="1.3"/>
          <rect x="188" y="70" width="22" height="25" fill="rgba(255,255,255,0.12)" stroke="#6ee7b7" stroke-width="1.3"/>
          <line x1="30" y1="95" x2="250" y2="95" stroke="rgba(255,255,255,0.4)" stroke-width="1.5"/>
        </svg>`;
      }
      return `<svg viewBox="0 0 280 120" class="w-full h-full" xmlns="http://www.w3.org/2000/svg">
        <defs><pattern id="gridG" width="14" height="14" patternUnits="userSpaceOnUse"><path d="M 14 0 L 0 0 0 14" fill="none" stroke="rgba(255,255,255,0.08)" stroke-width="0.6"/></pattern></defs>
        <rect width="280" height="120" fill="url(#gridG)"/>
        <path d="M48 95 L48 42 L140 24 L232 42 L232 95 Z" fill="rgba(16,185,129,0.14)" stroke="#6ee7b7" stroke-width="2"/>
        <line x1="48" y1="42" x2="232" y2="42" stroke="#a7f3d0" stroke-width="1.5"/>
        <line x1="94" y1="42" x2="94" y2="95" stroke="rgba(110,231,183,0.5)" stroke-width="1.2"/>
        <line x1="140" y1="24" x2="140" y2="95" stroke="rgba(110,231,183,0.5)" stroke-width="1.2"/>
        <line x1="186" y1="42" x2="186" y2="95" stroke="rgba(110,231,183,0.5)" stroke-width="1.2"/>
        <rect x="112" y="60" width="56" height="35" fill="rgba(255,255,255,0.12)" stroke="#6ee7b7" stroke-width="1.5"/>
        <line x1="112" y1="70" x2="168" y2="70" stroke="#6ee7b7" stroke-width="1"/>
        <line x1="112" y1="80" x2="168" y2="80" stroke="#6ee7b7" stroke-width="1"/>
        <line x1="30" y1="95" x2="250" y2="95" stroke="rgba(255,255,255,0.4)" stroke-width="1.5"/>
      </svg>`;
    }

    const CATALOG_ITEMS = [
      {
        id: 1, title: "Rumah Minimalis Tipe 45", cat: "rumah", catLabel: "Rumah Tinggal", area: "45 m²", price: "Rp 150.000",
        desc: "Desain 1 lantai modern dengan 2 kamar tidur, ruang tamu terbuka, dan struktur beton bertulang.",
        items: [
          { name: "Pekerjaan Tanah & Pondasi Batu Kali", unit: "m³", vol: 14, actualVol: 14, mat: 550000, lab: 210000, hok: 1.2 },
          { name: "Struktur Beton Bertulang (Sloof/Kolom/Ring)", unit: "m³", vol: 9, actualVol: 7, mat: 2450000, lab: 850000, hok: 3.5 },
          { name: "Pasangan Dinding Bata Ringan + Plester", unit: "m²", vol: 120, actualVol: 45, mat: 135000, lab: 65000, hok: 0.4 },
          { name: "Rangka Atap Baja Ringan & Genteng", unit: "m²", vol: 65, actualVol: 0, mat: 185000, lab: 70000, hok: 0.35 },
          { name: "Keramik Lantai & Finishing Cat", unit: "m²", vol: 45, actualVol: 0, mat: 195000, lab: 85000, hok: 0.5 }
        ]
      },
      {
        id: 2, title: "Rumah 2 Lantai Modern Tropis", cat: "rumah", catLabel: "Rumah Tinggal", area: "120 m²", price: "Rp 300.000",
        desc: "Hunian 2 lantai dengan bukaan cahaya alami maksimal, 3 kamar tidur, dan carport luas.",
        items: [
          { name: "Pondasi Footplate & Sloof Beton K-250", unit: "m³", vol: 18, actualVol: 18, mat: 1850000, lab: 550000, hok: 2.1 },
          { name: "Struktur Kolom, Balok & Plat Lantai 2", unit: "m³", vol: 26, actualVol: 12, mat: 2550000, lab: 880000, hok: 3.6 },
          { name: "Dinding Bata Ringan, Plester & Acian", unit: "m²", vol: 280, actualVol: 0, mat: 140000, lab: 68000, hok: 0.42 },
          { name: "Atap Baja Ringan & Plafon Gypsum", unit: "m²", vol: 95, actualVol: 0, mat: 195000, lab: 75000, hok: 0.4 },
          { name: "Granit Lantai, Kusen Aluminium & Cat", unit: "m²", vol: 120, actualVol: 0, mat: 265000, lab: 95000, hok: 0.55 }
        ]
      },
      {
        id: 3, title: "Kos-Kosan 4 Pintu (5x6 m)", cat: "kos", catLabel: "Kos & Ruko", area: "120 m²", price: "Rp 250.000",
        desc: "Unit kos siap sewa lengkap kamar mandi dalam, dapur mini, dan instalasi listrik terpisah.",
        items: [
          { name: "Pondasi Tapak & Sloof", unit: "m³", vol: 22, actualVol: 22, mat: 600000, lab: 220000, hok: 1.3 },
          { name: "Struktur Beton & Dinding Hebel", unit: "m²", vol: 260, actualVol: 100, mat: 145000, lab: 70000, hok: 0.45 },
          { name: "Instalasi Plumbing & KM Dalam (4 Unit)", unit: "titik", vol: 16, actualVol: 4, mat: 850000, lab: 350000, hok: 1.5 },
          { name: "Atap Spandek & Plafon Gypsum", unit: "m²", vol: 135, actualVol: 0, mat: 165000, lab: 65000, hok: 0.35 }
        ]
      },
      {
        id: 4, title: "Ruko 2 Lantai Komersial", cat: "kos", catLabel: "Kos & Ruko", area: "160 m²", price: "Rp 350.000",
        desc: "Bangunan komersial 2 lantai dengan fasad kaca modern, rolling door, dan area parkir depan.",
        items: [
          { name: "Pekerjaan Tanah & Pondasi Bore Pile", unit: "m³", vol: 25, actualVol: 25, mat: 1950000, lab: 620000, hok: 2.0 },
          { name: "Portal Beton Bertulang K-300", unit: "m³", vol: 34, actualVol: 14, mat: 2600000, lab: 900000, hok: 3.4 },
          { name: "Dinding Bata Ringan & Fasad Kaca", unit: "m²", vol: 210, actualVol: 0, mat: 215000, lab: 85000, hok: 0.5 },
          { name: "Rolling Door, Keramik & MEP Komersial", unit: "ls", vol: 1, actualVol: 0, mat: 48000000, lab: 14500000, hok: 24 }
        ]
      },
      {
        id: 5, title: "Gudang Baja WF 12x24 m", cat: "gudang", catLabel: "Gedung/Gudang", area: "288 m²", price: "Rp 450.000",
        desc: "Konstruksi baja WF bentang 12 meter, lantai cor wiremesh K-300, dan cladding zincalume.",
        items: [
          { name: "Pekerjaan Tanah & Pedestal Beton", unit: "m³", vol: 38, actualVol: 38, mat: 1800000, lab: 650000, hok: 2.2 },
          { name: "Fabrikasi & Erection Baja WF", unit: "kg", vol: 8500, actualVol: 3000, mat: 21500, lab: 6500, hok: 0.03 },
          { name: "Lantai Cor Beton Wiremesh K-300", unit: "m³", vol: 43, actualVol: 0, mat: 1150000, lab: 250000, hok: 0.9 },
          { name: "Atap & Dinding Cladding Zincalume", unit: "m²", vol: 360, actualVol: 0, mat: 135000, lab: 55000, hok: 0.25 }
        ]
      },
      {
        id: 6, title: "Gedung Kantor 3 Lantai", cat: "gudang", catLabel: "Gedung/Gudang", area: "450 m²", price: "Rp 600.000",
        desc: "Struktur beton K-300 3 lantai lengkap tangga darurat, ruang rapat, dan instalasi MEP gedung.",
        items: [
          { name: "Pondasi Tiang Pancang & Pile Cap", unit: "m³", vol: 48, actualVol: 48, mat: 2250000, lab: 720000, hok: 2.5 },
          { name: "Struktur Beton K-300 (3 Lantai)", unit: "m³", vol: 115, actualVol: 35, mat: 2650000, lab: 920000, hok: 3.5 },
          { name: "Dinding Partisi, Curtain Wall & Plafon", unit: "m²", vol: 520, actualVol: 0, mat: 245000, lab: 90000, hok: 0.5 },
          { name: "Instalasi MEP, Hydrant & Finishing", unit: "ls", vol: 1, actualVol: 0, mat: 125000000, lab: 38000000, hok: 65 }
        ]
      }
    ];

    let rabItems = JSON.parse(JSON.stringify(CATALOG_ITEMS[0].items));
    let actualCurveValues = [0, 8, 28, 49, null, null, null];
    let sCurveChartInstance = null;

    function getAppState() {
      let vouchers = ["KARYA-PRO2026"];
      try {
        const stored = localStorage.getItem('ks_vouchers');
        if (stored) vouchers = JSON.parse(stored);
      } catch (e) { vouchers = ["KARYA-PRO2026"]; }
      return {
        isPro: localStorage.getItem('ks_isPro') === 'true',
        dana: localStorage.getItem('ks_dana') || '081258730004',
        price: parseInt(localStorage.getItem('ks_price') || '20000', 10),
        vouchers
      };
    }

    function saveVouchers(list) { localStorage.setItem('ks_vouchers', JSON.stringify(list)); }
    function formatRp(num) { return 'Rp ' + Math.round(num).toLocaleString('id-ID'); }

    function showToast(msg) {
      const t = document.getElementById('toast');
      t.innerHTML = `<i class="fa-solid fa-circle-info text-emerald-400"></i><span>${msg}</span>`;
      t.classList.remove('hidden');
      clearTimeout(window._toastTimer);
      window._toastTimer = setTimeout(() => t.classList.add('hidden'), 2800);
    }

    function copyText(text, successMsg) {
      const el = document.createElement('textarea');
      el.value = text;
      document.body.appendChild(el);
      el.select();
      try { document.execCommand('copy'); showToast(successMsg); } catch (e) { showToast('Gagal menyalin.'); }
      document.body.removeChild(el);
    }

    function switchTab(tab) {
      ['katalog', 'rab', 'schedule', 'pro'].forEach(id => {
        document.getElementById('section-' + id).classList.toggle('hidden', id !== tab);
        const sideBtn = document.getElementById('side-' + id);
        if (sideBtn) sideBtn.classList.toggle('nav-active-desktop', id === tab);
        const mobBtn = document.getElementById('mob-' + id);
        if (mobBtn) {
          mobBtn.classList.toggle('tab-active-mobile', id === tab);
          mobBtn.classList.toggle('text-slate-500', id !== tab);
        }
      });
      document.getElementById('headerPageTitle').innerText = PAGE_TITLES[tab] || '';
      if (tab === 'rab') recalculateAll();
      if (tab === 'schedule') renderSchedule();
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    function renderKatalog(filter) {
      const grid = document.getElementById('katalogGrid');
      const filtered = filter === 'all' ? CATALOG_ITEMS : CATALOG_ITEMS.filter(i => i.cat === filter);
      grid.innerHTML = filtered.map(item => `
        <div class="bg-white rounded-2xl border border-slate-200 shadow-sm hover:shadow-lg transition-all duration-200 overflow-hidden flex flex-col group">
          <div class="h-36 bg-gradient-to-br from-slate-950 via-teal-950 to-emerald-900 relative overflow-hidden">
            ${getBlueprintSVG(item.cat)}
            <span class="absolute top-3 left-3 px-2.5 py-0.5 rounded-full bg-slate-950/60 backdrop-blur border border-white/15 text-emerald-200 text-[11px] font-semibold">${item.catLabel}</span>
            <span class="absolute top-3 right-3 px-2.5 py-0.5 rounded-full bg-white text-teal-950 text-[11px] font-extrabold shadow-sm">${item.area}</span>
          </div>
          <div class="p-5 flex-1 flex flex-col justify-between gap-4">
            <div>
              <h3 class="font-bold text-slate-900 text-base group-hover:text-teal-800 transition">${item.title}</h3>
              <p class="text-xs text-slate-500 mt-1.5 leading-relaxed">${item.desc}</p>
            </div>
            <div class="pt-3 border-t border-slate-100 space-y-3">
              <div class="flex items-center justify-between text-xs">
                <span class="text-slate-500">Paket Gambar Kerja:</span>
                <span class="font-extrabold text-teal-700 text-sm">${item.price}</span>
              </div>
              <div class="flex gap-2">
                <button onclick="loadToRab(${item.id})" class="flex-1 py-2.5 px-3 rounded-xl bg-teal-700 hover:bg-teal-800 text-white text-xs font-bold transition shadow-sm flex items-center justify-center gap-1.5">
                  <i class="fa-solid fa-calculator"></i> Buka di RAB
                </button>
                <button onclick="downloadBlueprint('${item.title}')" class="py-2.5 px-3 rounded-xl border border-slate-300 hover:bg-slate-50 text-slate-700 text-xs font-bold transition flex items-center justify-center gap-1.5">
                  <i class="fa-solid fa-download"></i>
                  <span class="hidden sm:inline">Download</span>
                  <i class="fa-solid fa-lock pro-lock-icon text-[10px] text-amber-600"></i>
                </button>
              </div>
            </div>
          </div>
        </div>
      `).join('');
      updateProUI();
    }

    function filterKatalog(filter) {
      renderKatalog(filter);
      document.querySelectorAll('.filter-btn').forEach(btn => {
        if (btn.dataset.filter === filter) {
          btn.className = 'filter-btn px-3.5 py-2 rounded-xl text-xs font-bold bg-white text-teal-950 shadow transition';
        } else {
          btn.className = 'filter-btn px-3.5 py-2 rounded-xl text-xs font-bold bg-white/10 hover:bg-white/20 text-white border border-white/20 transition';
        }
      });
    }

    function loadToRab(id) {
      const found = CATALOG_ITEMS.find(i => i.id === id);
      if (!found) return;
      rabItems = JSON.parse(JSON.stringify(found.items));
      document.getElementById('projectName').value = 'Proyek ' + found.title;
      recalculateAll();
      syncActualFromRab(true);
      switchTab('rab');
      showToast(`"${found.title}" dimuat ke Kalkulator RAB.`);
    }

    function downloadBlueprint(title) {
      if (!getAppState().isPro) {
        switchTab('pro');
        showToast('Fitur Download Gambar khusus PRO Member.');
        return;
      }
      showToast(`Mengunduh Gambar Kerja "${title}"...`);
    }

    // Hitung total bobot actual (%) dari volume terpasang di RAB
    function getRabActualPercent() {
      const ikk = parseFloat(document.getElementById('citySelect').value || '1.12');
      let totalCost = 0;
      let realizedCost = 0;
      rabItems.forEach(r => {
        const unitCost = (r.mat + r.lab) * ikk;
        const itemCost = unitCost * r.vol;
        const ratio = r.vol > 0 ? Math.min(1, Math.max(0, (r.actualVol || 0) / r.vol)) : 0;
        totalCost += itemCost;
        realizedCost += itemCost * ratio;
      });
      return totalCost > 0 ? (realizedCost / totalCost) * 100 : 0;
    }

    function recalculateAll() {
      const citySelect = document.getElementById('citySelect');
      const ikk = parseFloat(citySelect.value || '1.12');
      const cityName = citySelect.options[citySelect.selectedIndex]?.text.split(' (')[0] || 'Bontang';

      document.getElementById('ikkDisplay').innerText = `${ikk.toFixed(2)} (${cityName})`;
      document.getElementById('rabCityBadge').innerHTML = `<i class="fa-solid fa-location-dot mr-1.5"></i>${cityName} (IKK ${ikk.toFixed(2)})`;

      const tbody = document.getElementById('rabTableBody');
      let sumMat = 0, sumMatUsed = 0;
      let sumLab = 0;
      let sumHok = 0, sumHokUsed = 0;
      let realizedCost = 0;

      tbody.innerHTML = rabItems.map((row, idx) => {
        const actual = Math.max(0, row.actualVol || 0);
        const sisa = Math.max(0, row.vol - actual);
        const pct = row.vol > 0 ? Math.min(100, (actual / row.vol) * 100) : 0;

        const adjMat = row.mat * ikk;
        const adjLab = row.lab * ikk;
        const rowTotal = (adjMat + adjLab) * row.vol;

        sumMat += adjMat * row.vol;
        sumMatUsed += adjMat * Math.min(actual, row.vol);
        sumLab += adjLab * row.vol;
        sumHok += row.hok * row.vol;
        sumHokUsed += row.hok * Math.min(actual, row.vol);
        realizedCost += rowTotal * (pct / 100);

        const barColor = pct >= 100 ? 'bg-emerald-500' : pct > 0 ? 'bg-amber-500' : 'bg-slate-300';
        const pctBadge = pct >= 100 ? 'text-emerald-700' : pct > 0 ? 'text-amber-700' : 'text-slate-400';

        return `
          <tr id="rab-row-${idx}" class="hover:bg-slate-50/80 transition-colors duration-500">
            <td class="px-4 py-2.5">
              <input type="text" value="${row.name.replace(/"/g, '&quot;')}" onchange="updateRow(${idx}, 'name', this.value)" class="w-full bg-transparent border-b border-transparent focus:border-emerald-500 focus:outline-none text-sm font-medium text-slate-800" />
            </td>
            <td class="px-2 py-2.5 text-center text-slate-600 font-medium">${row.unit}</td>
            <td class="px-2 py-2.5 text-right">
              <input type="number" step="0.1" min="0" value="${row.vol}" onchange="updateRow(${idx}, 'vol', parseFloat(this.value) || 0)" class="w-20 text-right border border-slate-300 rounded-lg px-2 py-1 text-xs font-bold tabular-nums focus:outline-none focus:ring-2 focus:ring-emerald-500" />
            </td>
            <td class="px-2 py-2.5 text-right bg-amber-50/40">
              <input type="number" step="0.1" min="0" value="${actual}" onchange="updateRow(${idx}, 'actualVol', parseFloat(this.value) || 0)" class="w-20 text-right border border-amber-300 bg-white rounded-lg px-2 py-1 text-xs font-extrabold text-amber-800 tabular-nums focus:outline-none focus:ring-2 focus:ring-amber-500" />
            </td>
            <td class="px-2 py-2.5 text-right font-semibold text-slate-600 tabular-nums">${sisa.toFixed(1)}</td>
            <td class="px-3 py-2.5">
              <div class="flex flex-col gap-1">
                <span class="text-[11px] font-extrabold text-right tabular-nums ${pctBadge}">${pct.toFixed(0)}%</span>
                <div class="w-full h-1.5 bg-slate-100 rounded-full overflow-hidden">
                  <div class="h-full ${barColor} rounded-full transition-all" style="width:${pct}%"></div>
                </div>
              </div>
            </td>
            <td class="px-2 py-2.5 text-right text-slate-700 tabular-nums">${formatRp(adjMat)}</td>
            <td class="px-2 py-2.5 text-right text-slate-700 tabular-nums">${formatRp(adjLab)}</td>
            <td class="px-4 py-2.5 text-right font-bold text-slate-900 tabular-nums">${formatRp(rowTotal)}</td>
            <td class="px-2 py-2.5 text-center no-print">
              <button onclick="removeRabRow(${idx})" class="text-rose-500 hover:text-rose-700 p-1.5 rounded-lg hover:bg-rose-50 transition" title="Hapus">
                <i class="fa-solid fa-trash text-xs"></i>
              </button>
            </td>
          </tr>`;
      }).join('');

      const grandTotal = sumMat + sumLab;
      const overallPct = grandTotal > 0 ? (realizedCost / grandTotal) * 100 : 0;

      document.getElementById('totalMaterial').innerText = formatRp(sumMat);
      document.getElementById('totalUpah').innerText = formatRp(sumLab);
      document.getElementById('overallActualPct').innerText = `${overallPct.toFixed(1)}%`;
      document.getElementById('totalHOK').innerText = `${sumHok.toFixed(1)} HOK total`;
      document.getElementById('grandTotalRab').innerText = formatRp(grandTotal);
      document.getElementById('realizedCostRab').innerText = `Terpasang: ${formatRp(realizedCost)}`;
      document.getElementById('rabFooterTotal').innerText = formatRp(grandTotal);

      // Rasio pemakaian material & HOK
      const matRatio = sumMat > 0 ? Math.min(1, sumMatUsed / sumMat) : 0;
      const semenTot = Math.ceil((sumMat / 1200000) * 12);
      const pasirTot = Math.ceil((sumMat / 1200000) * 1.4);
      const besiTot = Math.ceil((sumMat / 1200000) * 85);

      const semenUsed = Math.round(semenTot * matRatio);
      const pasirUsed = (pasirTot * matRatio).toFixed(1);
      const besiUsed = Math.round(besiTot * matRatio);

      document.getElementById('materialSummaryList').innerHTML = `
        <tr>
          <td class="px-4 py-3 text-slate-700 font-medium">Semen Portland (50 kg)</td>
          <td class="px-3 py-3 text-right font-bold tabular-nums">${semenTot.toLocaleString('id-ID')} zak</td>
          <td class="px-3 py-3 text-right font-bold text-amber-700 tabular-nums">${semenUsed.toLocaleString('id-ID')} zak</td>
          <td class="px-4 py-3 text-right font-bold text-emerald-700 tabular-nums">${Math.max(0, semenTot - semenUsed).toLocaleString('id-ID')} zak</td>
        </tr>
        <tr>
          <td class="px-4 py-3 text-slate-700 font-medium">Pasir Pasang / Cor</td>
          <td class="px-3 py-3 text-right font-bold tabular-nums">${pasirTot.toLocaleString('id-ID')} m³</td>
          <td class="px-3 py-3 text-right font-bold text-amber-700 tabular-nums">${pasirUsed} m³</td>
          <td class="px-4 py-3 text-right font-bold text-emerald-700 tabular-nums">${Math.max(0, pasirTot - parseFloat(pasirUsed)).toFixed(1)} m³</td>
        </tr>
        <tr>
          <td class="px-4 py-3 text-slate-700 font-medium">Besi Tulangan / Baja</td>
          <td class="px-3 py-3 text-right font-bold tabular-nums">${besiTot.toLocaleString('id-ID')} kg</td>
          <td class="px-3 py-3 text-right font-bold text-amber-700 tabular-nums">${besiUsed.toLocaleString('id-ID')} kg</td>
          <td class="px-4 py-3 text-right font-bold text-emerald-700 tabular-nums">${Math.max(0, besiTot - besiUsed).toLocaleString('id-ID')} kg</td>
        </tr>
      `;

      const hokPekerjaTot = sumHok * 0.55, hokPekerjaUsed = sumHokUsed * 0.55;
      const hokTukangTot = sumHok * 0.35, hokTukangUsed = sumHokUsed * 0.35;
      const hokMandorTot = sumHok * 0.10, hokMandorUsed = sumHokUsed * 0.10;

      document.getElementById('laborSummaryList').innerHTML = `
        <tr>
          <td class="px-4 py-3 text-slate-700 font-medium">Pekerja / Kenek</td>
          <td class="px-3 py-3 text-right font-bold tabular-nums">${hokPekerjaTot.toFixed(1)} HOK</td>
          <td class="px-3 py-3 text-right font-bold text-amber-700 tabular-nums">${hokPekerjaUsed.toFixed(1)} HOK</td>
          <td class="px-4 py-3 text-right font-bold text-emerald-700 tabular-nums">${Math.max(0, hokPekerjaTot - hokPekerjaUsed).toFixed(1)} HOK</td>
        </tr>
        <tr>
          <td class="px-4 py-3 text-slate-700 font-medium">Tukang (Batu/Kayu/Besi)</td>
          <td class="px-3 py-3 text-right font-bold tabular-nums">${hokTukangTot.toFixed(1)} HOK</td>
          <td class="px-3 py-3 text-right font-bold text-amber-700 tabular-nums">${hokTukangUsed.toFixed(1)} HOK</td>
          <td class="px-4 py-3 text-right font-bold text-emerald-700 tabular-nums">${Math.max(0, hokTukangTot - hokTukangUsed).toFixed(1)} HOK</td>
        </tr>
        <tr>
          <td class="px-4 py-3 text-slate-700 font-medium">Mandor / Pengawas</td>
          <td class="px-3 py-3 text-right font-bold tabular-nums">${hokMandorTot.toFixed(1)} HOK</td>
          <td class="px-3 py-3 text-right font-bold text-amber-700 tabular-nums">${hokMandorUsed.toFixed(1)} HOK</td>
          <td class="px-4 py-3 text-right font-bold text-emerald-700 tabular-nums">${Math.max(0, hokMandorTot - hokMandorUsed).toFixed(1)} HOK</td>
        </tr>
      `;

      // Pastikan Tabel Bobot Pekerjaan & Kurva S selalu sinkron dengan perubahan RAB & AHSP
      if (!document.getElementById('section-schedule').classList.contains('hidden')) {
        renderSchedule();
      }
    }

    function jumpToRabRow(idx) {
      switchTab('rab');
      setTimeout(() => {
        const row = document.getElementById(`rab-row-${idx}`);
        if (row) {
          row.scrollIntoView({ behavior: 'smooth', block: 'center' });
          row.classList.add('bg-amber-100', 'ring-2', 'ring-inset', 'ring-amber-400');
          setTimeout(() => {
            row.classList.remove('bg-amber-100', 'ring-2', 'ring-inset', 'ring-amber-400');
          }, 2000);
        }
      }, 180);
    }

    function updateRow(idx, field, val) {
      // Tabel Bobot Pekerjaan (Link langsung ke RAB & AHSP dengan IKK Kota Aktif)
      const citySelect = document.getElementById('citySelect');
      const ikk = parseFloat(citySelect.value || '1.12');
      const cityName = citySelect.options[citySelect.selectedIndex]?.text.split(' (')[0] || 'Bontang';
      document.getElementById('scheduleCityBadge').innerHTML = `<i class="fa-solid fa-location-dot mr-1.5"></i>${cityName} (IKK ${ikk.toFixed(2)})`;

      const totalCost = rabItems.reduce((a, r) => a + (r.mat + r.lab) * ikk * r.vol, 0) || 1;
      let sumWeightPlan = 0;
      let sumWeightActual = 0;

      document.getElementById('scheduleTableBody').innerHTML = rabItems.map((r, i) => {
        const unitAhsp = (r.mat + r.lab) * ikk;
        const itemTotal = unitAhsp * r.vol;
        const weightPlan = (itemTotal / totalCost) * 100;
        const itemPct = r.vol > 0 ? Math.min(100, Math.max(0, ((r.actualVol || 0) / r.vol) * 100)) : 0;
        const weightActual = weightPlan * (itemPct / 100);
        sumWeightPlan += weightPlan;
        sumWeightActual += weightActual;

        const start = Math.max(1, Math.floor((i / rabItems.length) * totalPeriods) + 1);
        const end = Math.min(totalPeriods, Math.max(start, start + Math.floor(totalPeriods / 4)));
        return `
          <tr onclick="jumpToRabRow(${i})" class="hover:bg-emerald-50/60 cursor-pointer transition group" title="Klik untuk membuka item ini di tab RAB & AHSP">
            <td class="px-4 py-3">
              <div class="flex items-center gap-1.5 font-semibold text-slate-800 group-hover:text-teal-800">
                <span>${r.name}</span>
                <i class="fa-solid fa-arrow-up-right-from-square text-[10px] text-teal-600 opacity-70 group-hover:opacity-100"></i>
              </div>
              <p class="text-[11px] text-slate-500 mt-0.5 tabular-nums">
                Vol: ${r.vol} ${r.unit} • AHSP: ${formatRp(unitAhsp)}/${r.unit} • Subtotal: <strong class="text-slate-700">${formatRp(itemTotal)}</strong>
              </p>
            </td>
            <td class="px-3 py-3 text-right font-bold text-teal-800 tabular-nums">${weightPlan.toFixed(1)}%</td>
            <td class="px-3 py-3 text-right font-bold tabular-nums ${itemPct >= 100 ? 'text-emerald-700' : 'text-amber-700'}">${itemPct.toFixed(0)}%</td>
            <td class="px-3 py-3 text-right font-extrabold text-amber-600 tabular-nums">${weightActual.toFixed(1)}%</td>
            <td class="px-3 py-3 text-slate-600 text-xs font-semibold">${unitText} ${start} – ${end}</td>
            <td class="px-4 py-3">
              <div class="w-full h-2.5 bg-slate-100 rounded-full overflow-hidden">
                <div class="h-full bg-gradient-to-r from-amber-500 to-emerald-500 rounded-full" style="width:${itemPct}%;"></div>
              </div>
            </td>
          </tr>`;
      }).join('');

      document.getElementById('scheduleTotalPlanWeight').innerText = `${sumWeightPlan.toFixed(1)}%`;
      document.getElementById('scheduleTotalActualWeight').innerText = `${sumWeightActual.toFixed(1)}%`;
      document.getElementById('scheduleTotalRabFooter').innerText = `Grand Total: ${formatRp(totalCost)}`;
    }
    function addRabRow() {
      rabItems.push({ name: "Pekerjaan Tambahan Baru", unit: "m²", vol: 10, actualVol: 0, mat: 150000, lab: 60000, hok: 0.4 });
      recalculateAll();
      showToast('Item pekerjaan ditambahkan.');
    }
    function removeRabRow(idx) {
      if (rabItems.length <= 1) { showToast('Minimal 1 item pekerjaan.'); return; }
      rabItems.splice(idx, 1);
      recalculateAll();
    }

    function exportCSV() {
      if (!getAppState().isPro) { switchTab('pro'); showToast('Fitur Export CSV khusus PRO Member.'); return; }
      const ikk = parseFloat(document.getElementById('citySelect').value || '1');
      let csv = 'Uraian,Satuan,Vol Kebutuhan,Vol Actual,Sisa,Progres %,Harga Bahan,Upah,Total RAB\n';
      rabItems.forEach(r => {
        const act = Math.max(0, r.actualVol || 0);
        const sisa = Math.max(0, r.vol - act);
        const pct = r.vol > 0 ? Math.min(100, (act / r.vol) * 100).toFixed(1) : '0.0';
        csv += `"${r.name}",${r.unit},${r.vol},${act},${sisa.toFixed(1)},${pct}%,${Math.round(r.mat * ikk)},${Math.round(r.lab * ikk)},${Math.round((r.mat + r.lab) * ikk * r.vol)}\n`;
      });
      const blob = new Blob([csv], { type: 'text/csv;charset=utf-8;' });
      const link = document.createElement('a');
      link.href = URL.createObjectURL(blob);
      link.download = 'RAB_KaryaStruktur_Actual.csv';
      link.click();
      showToast('File CSV berhasil diunduh!');
    }

    function printPDF() {
      if (!getAppState().isPro) { switchTab('pro'); showToast('Fitur Cetak / PDF khusus PRO Member.'); return; }
      window.print();
    }

    // ====== KURVA S PLAN VS ACTUAL ======
    function getPlanCurveArray(totalPeriods) {
      return Array.from({ length: totalPeriods + 1 }, (_, i) => {
        const x = i / totalPeriods;
        return Math.round((3 * x * x - 2 * x * x * x) * 100);
      });
    }

    function onDurationChange() {
      const val = Math.max(1, parseInt(document.getElementById('durationValue').value || '6', 10));
      const totalPeriods = Math.max(2, val);
      const newArr = Array(totalPeriods + 1).fill(null);
      newArr[0] = 0;
      for (let i = 1; i <= totalPeriods; i++) {
        if (i < actualCurveValues.length && actualCurveValues[i] !== null) {
          newArr[i] = actualCurveValues[i];
        }
      }
      actualCurveValues = newArr;
      renderSchedule();
    }

    function syncActualFromRab(silent = false) {
      const val = Math.max(1, parseInt(document.getElementById('durationValue').value || '6', 10));
      const totalPeriods = Math.max(2, val);
      const currentActualPct = Math.round(getRabActualPercent() * 10) / 10;

      // Isi bertahap hingga setengah durasi proyek sesuai realisasi saat ini
      const targetIdx = Math.max(1, Math.min(totalPeriods, Math.ceil(totalPeriods / 2)));
      const newArr = Array(totalPeriods + 1).fill(null);
      newArr[0] = 0;
      for (let i = 1; i <= targetIdx; i++) {
        newArr[i] = Math.round((currentActualPct * (i / targetIdx)) * 10) / 10;
      }
      actualCurveValues = newArr;
      renderSchedule();
      if (!silent) showToast(`Kurva S Actual disinkronkan (${currentActualPct.toFixed(1)}%).`);
    }

    function resetActualCurve() {
      const val = Math.max(1, parseInt(document.getElementById('durationValue').value || '6', 10));
      const totalPeriods = Math.max(2, val);
      actualCurveValues = Array(totalPeriods + 1).fill(null);
      actualCurveValues[0] = 0;
      renderSchedule();
      showToast('Nilai Kurva S Actual direset.');
    }

    function updatePeriodActual(idx, rawVal) {
      if (rawVal === '' || rawVal === null) {
        actualCurveValues[idx] = null;
      } else {
        actualCurveValues[idx] = Math.max(0, Math.min(100, parseFloat(rawVal) || 0));
      }
      renderSchedule();
    }

    function renderSchedule() {
      const val = Math.max(1, parseInt(document.getElementById('durationValue').value || '6', 10));
      const unit = document.getElementById('durationUnit').value;
      const unitText = unit === 'bulan' ? 'Bulan' : 'Tahun';
      const unitShort = unit === 'bulan' ? 'Bln' : 'Thn';
      document.getElementById('durationLabel').innerText = `${val} ${unitText}`;

      const totalPeriods = Math.max(2, val);
      if (actualCurveValues.length !== totalPeriods + 1) {
        const tmp = Array(totalPeriods + 1).fill(null);
        tmp[0] = 0;
        for (let i = 1; i <= totalPeriods; i++) {
          if (i < actualCurveValues.length) tmp[i] = actualCurveValues[i];
        }
        actualCurveValues = tmp;
      }

      const labels = Array.from({ length: totalPeriods + 1 }, (_, i) => i === 0 ? 'Mulai' : `${unitShort} ${i}`);
      const planData = getPlanCurveArray(totalPeriods);

      // Cari periode terakhir yang memiliki nilai Actual
      let lastActualIdx = 0;
      for (let i = 0; i < actualCurveValues.length; i++) {
        if (actualCurveValues[i] !== null && actualCurveValues[i] !== undefined) lastActualIdx = i;
      }
      const currentPlan = planData[lastActualIdx] ?? 0;
      const currentActual = actualCurveValues[lastActualIdx] ?? 0;
      const deviasi = currentActual - currentPlan;

      document.getElementById('cardTotalPlan').innerText = `${currentPlan.toFixed(1)}%`;
      document.getElementById('cardTotalActual').innerText = `${currentActual.toFixed(1)}%`;

      const devBox = document.getElementById('cardDeviasiBox');
      const devVal = document.getElementById('cardDeviasiValue');
      const devLbl = document.getElementById('cardDeviasiLabel');
      const sign = deviasi > 0 ? '+' : '';
      devVal.innerText = `${sign}${deviasi.toFixed(1)}%`;
      if (deviasi >= 0) {
        devBox.className = 'p-5 rounded-2xl border shadow-sm bg-emerald-50 border-emerald-200';
        devVal.className = 'text-2xl font-extrabold text-emerald-700 mt-1 tabular-nums';
        devLbl.className = 'text-[11px] font-bold text-emerald-700 mt-0.5';
        devLbl.innerText = deviasi > 0 ? 'Ahead of Schedule (Lebih Cepat)' : 'On Track (Sesuai Jadwal)';
      } else {
        devBox.className = 'p-5 rounded-2xl border shadow-sm bg-rose-50 border-rose-200';
        devVal.className = 'text-2xl font-extrabold text-rose-700 mt-1 tabular-nums';
        devLbl.className = 'text-[11px] font-bold text-rose-700 mt-0.5';
        devLbl.innerText = 'Delayed (Terlambat dari Rencana)';
      }

      // Chart.js Dual Line
      const ctx = document.getElementById('sCurveChart').getContext('2d');
      if (sCurveChartInstance) sCurveChartInstance.destroy();
      sCurveChartInstance = new Chart(ctx, {
        type: 'line',
        data: {
          labels,
          datasets: [
            {
              label: 'Rencana / Plan (%)',
              data: planData,
              borderColor: '#0f766e',
              backgroundColor: 'rgba(15, 118, 110, 0.10)',
              pointBackgroundColor: '#0f766e',
              pointBorderColor: '#ffffff',
              pointRadius: 4,
              fill: true,
              tension: 0.35,
              borderWidth: 3
            },
            {
              label: 'Realisasi / Actual (%)',
              data: actualCurveValues,
              borderColor: '#f59e0b',
              backgroundColor: 'rgba(245, 158, 11, 0.10)',
              borderDash: [6, 5],
              pointBackgroundColor: '#f59e0b',
              pointBorderColor: '#0f172a',
              pointRadius: 5,
              fill: false,
              tension: 0.3,
              borderWidth: 3,
              spanGaps: false
            }
          ]
        },
        options: {
          responsive: true,
          maintainAspectRatio: false,
          interaction: { mode: 'index', intersect: false },
          scales: { y: { min: 0, max: 100, ticks: { callback: v => v + '%' } } }
        }
      });

      // Tabel Input Actual per Periode
      document.getElementById('periodActualTableBody').innerHTML = labels.map((lbl, i) => {
        const pVal = planData[i];
        const aVal = actualCurveValues[i];
        const hasA = aVal !== null && aVal !== undefined;
        const dev = hasA ? (aVal - pVal) : null;
        const devText = dev === null ? '—' : `${dev > 0 ? '+' : ''}${dev.toFixed(1)}%`;
        const statusBadge = dev === null
          ? `<span class="px-2 py-0.5 rounded-full bg-slate-100 text-slate-500 text-[11px] font-semibold">Belum diisi</span>`
          : dev >= 0
            ? `<span class="px-2 py-0.5 rounded-full bg-emerald-100 text-emerald-800 text-[11px] font-bold">On Track</span>`
            : `<span class="px-2 py-0.5 rounded-full bg-rose-100 text-rose-800 text-[11px] font-bold">Delayed</span>`;

        return `
          <tr class="hover:bg-slate-50">
            <td class="px-4 py-2.5 font-bold text-slate-800">${lbl}</td>
            <td class="px-4 py-2.5 text-right font-semibold text-teal-800 tabular-nums">${pVal.toFixed(1)}%</td>
            <td class="px-4 py-2.5 text-right bg-amber-50/40">
              <input type="number" step="0.1" min="0" max="100" value="${hasA ? aVal : ''}" placeholder="—"
                onchange="updatePeriodActual(${i}, this.value)"
                class="w-24 text-right border border-amber-300 bg-white rounded-lg px-2 py-1 text-xs font-extrabold text-amber-800 tabular-nums focus:outline-none focus:ring-2 focus:ring-amber-500" />
            </td>
            <td class="px-4 py-2.5 text-right font-bold tabular-nums ${dev === null ? 'text-slate-400' : dev >= 0 ? 'text-emerald-700' : 'text-rose-700'}">${devText}</td>
            <td class="px-4 py-2.5 text-center">${statusBadge}</td>
          </tr>`;
      }).join('');

      // Tabel Bobot Pekerjaan (Plan vs Realisasi Item vs Bobot Actual)
      const totalCost = rabItems.reduce((a, r) => a + (r.mat + r.lab) * r.vol, 0) || 1;
      document.getElementById('scheduleTableBody').innerHTML = rabItems.map((r, i) => {
        const weightPlan = (((r.mat + r.lab) * r.vol) / totalCost) * 100;
        const itemPct = r.vol > 0 ? Math.min(100, Math.max(0, ((r.actualVol || 0) / r.vol) * 100)) : 0;
        const weightActual = weightPlan * (itemPct / 100);
        const start = Math.max(1, Math.floor((i / rabItems.length) * totalPeriods) + 1);
        const end = Math.min(totalPeriods, Math.max(start, start + Math.floor(totalPeriods / 4)));
        return `
          <tr class="hover:bg-slate-50">
            <td class="px-4 py-3 font-medium text-slate-800">${r.name}</td>
            <td class="px-3 py-3 text-right font-bold text-teal-800 tabular-nums">${weightPlan.toFixed(1)}%</td>
            <td class="px-3 py-3 text-right font-bold tabular-nums ${itemPct >= 100 ? 'text-emerald-700' : 'text-amber-700'}">${itemPct.toFixed(0)}%</td>
            <td class="px-3 py-3 text-right font-extrabold text-amber-600 tabular-nums">${weightActual.toFixed(1)}%</td>
            <td class="px-3 py-3 text-slate-600 text-xs font-semibold">${unitText} ${start} – ${end}</td>
            <td class="px-4 py-3">
              <div class="w-full h-2.5 bg-slate-100 rounded-full overflow-hidden">
                <div class="h-full bg-gradient-to-r from-amber-500 to-emerald-500 rounded-full" style="width:${itemPct}%;"></div>
              </div>
            </td>
          </tr>`;
      }).join('');
    }

    // ====== PRO & PEMBAYARAN DANA ======
    function updateProUI() {
      const state = getAppState();
      const badge = document.getElementById('statusBadge');
      const card = document.getElementById('proStatusCard');
      const sideLabel = document.getElementById('sidebarStatusLabel');
      const sideDot = document.getElementById('sidebarProDot');

      document.getElementById('danaNumberDisplay').innerText = state.dana;
      document.getElementById('danaNominalDisplay').innerText = formatRp(state.price);
      document.getElementById('proPriceBadge').innerText = `${formatRp(state.price)} / bulan`;

      if (state.isPro) {
        badge.className = 'inline-flex items-center gap-1.5 px-3 py-1.5 rounded-full text-xs font-bold bg-amber-100 text-amber-800 border border-amber-300';
        badge.innerHTML = '<i class="fa-solid fa-crown text-amber-600"></i><span id="statusBadgeText">PRO Member</span>';
        sideLabel.innerText = 'PRO Member Aktif';
        sideDot.className = 'w-2 h-2 rounded-full bg-amber-400';
        card.className = 'p-4 rounded-xl bg-emerald-50 border border-emerald-200 text-sm font-semibold text-emerald-900 flex items-center gap-3';
        card.innerHTML = `<i class="fa-solid fa-circle-check text-emerald-600 text-xl"></i><div><p class="font-bold">PRO Member Aktif</p><p class="text-xs font-normal text-emerald-700">Seluruh fitur download gambar, export CSV, dan cetak PDF sudah terbuka.</p></div>`;
        document.querySelectorAll('.pro-lock-icon').forEach(el => el.classList.add('hidden'));
      } else {
        badge.className = 'inline-flex items-center gap-1.5 px-3 py-1.5 rounded-full text-xs font-bold bg-slate-100 text-slate-700 border border-slate-200';
        badge.innerHTML = '<i class="fa-solid fa-user text-slate-500"></i><span id="statusBadgeText">Free Member</span>';
        sideLabel.innerText = 'Free Member';
        sideDot.className = 'w-2 h-2 rounded-full bg-slate-400';
        card.className = 'p-4 rounded-xl bg-slate-50 border border-slate-200 text-sm font-semibold text-slate-700 flex items-center gap-3';
        card.innerHTML = `<i class="fa-solid fa-lock text-slate-400 text-lg"></i><div><p class="font-bold text-slate-800">Free Member</p><p class="text-xs font-normal text-slate-500">Fitur download gambar, export CSV, dan cetak PDF masih terkunci.</p></div>`;
        document.querySelectorAll('.pro-lock-icon').forEach(el => el.classList.remove('hidden'));
      }
    }

    function submitPaymentProof(e) {
      e.preventDefault();
      const name = document.getElementById('buyerName').value.trim();
      const email = document.getElementById('buyerEmail').value.trim();
      const state = getAppState();
      const waTarget = state.dana.replace(/^0/, '62').replace(/\D/g, '');
      const msg = `Halo Admin KaryaStruktur & RAB Studio, saya sudah transfer ${formatRp(state.price)} ke DANA ${state.dana} untuk aktivasi PRO Member (1 Bulan).%0ANama: ${encodeURIComponent(name)}%0AEmail: ${encodeURIComponent(email)}`;
      window.open(`https://wa.me/${waTarget}?text=${msg}`, '_blank');
    }

    function redeemVoucher() {
      const code = document.getElementById('voucherInput').value.trim().toUpperCase();
      const msg = document.getElementById('voucherMessage');
      const state = getAppState();
      if (!code) {
        msg.className = 'text-xs font-semibold text-amber-700 bg-amber-50 border border-amber-200 px-3 py-2 rounded-lg';
        msg.innerText = 'Masukkan kode voucher terlebih dahulu.';
        msg.classList.remove('hidden');
        return;
      }
      if (state.vouchers.includes(code)) {
        localStorage.setItem('ks_isPro', 'true');
        document.getElementById('voucherInput').value = '';
        updateProUI();
        msg.className = 'text-xs font-semibold text-emerald-700 bg-emerald-50 border border-emerald-200 px-3 py-2 rounded-lg';
        msg.innerText = 'Kode valid! Status PRO Member berhasil diaktifkan.';
        msg.classList.remove('hidden');
        showToast('Selamat! PRO Member aktif.');
      } else {
        msg.className = 'text-xs font-semibold text-rose-700 bg-rose-50 border border-rose-200 px-3 py-2 rounded-lg';
        msg.innerText = 'Kode voucher tidak ditemukan atau salah.';
        msg.classList.remove('hidden');
      }
    }

    // ====== PANEL ADMIN ======
    function openAdminModal() {
      document.getElementById('adminModal').classList.remove('hidden');
      document.getElementById('adminModal').classList.add('flex');
    }
    function closeAdminModal() {
      document.getElementById('adminModal').classList.add('hidden');
      document.getElementById('adminModal').classList.remove('flex');
    }
    function doAdminLogin() {
      const u = document.getElementById('adminUsername').value.trim();
      const p = document.getElementById('adminPassword').value.trim();
      if (u === 'admin211197' && p === '21111997') {
        document.getElementById('adminLoginError').classList.add('hidden');
        document.getElementById('adminLoginView').classList.add('hidden');
        document.getElementById('adminPanelView').classList.remove('hidden');
        renderAdminPanel();
        showToast('Berhasil login sebagai Admin.');
      } else {
        document.getElementById('adminLoginError').classList.remove('hidden');
      }
    }
    function logoutAdmin() {
      document.getElementById('adminPanelView').classList.add('hidden');
      document.getElementById('adminLoginView').classList.remove('hidden');
      document.getElementById('adminPassword').value = '';
    }
    function renderAdminPanel() {
      const state = getAppState();
      document.getElementById('adminDanaInput').value = state.dana;
      document.getElementById('adminPriceInput').value = state.price;
      const toggleBtn = document.getElementById('adminToggleProBtn');
      toggleBtn.innerText = state.isPro ? 'Nonaktifkan PRO' : 'Aktifkan PRO';
      toggleBtn.className = state.isPro
        ? 'px-4 py-2 rounded-xl text-xs font-bold bg-rose-600 hover:bg-rose-700 text-white transition shrink-0'
        : 'px-4 py-2 rounded-xl text-xs font-bold bg-teal-700 hover:bg-teal-800 text-white transition shrink-0';

      document.getElementById('adminVoucherList').innerHTML = state.vouchers.length
        ? state.vouchers.map((v, i) => `
          <li class="flex items-center justify-between bg-slate-50 border border-slate-200 px-3.5 py-2 rounded-xl">
            <span class="font-mono font-bold text-slate-900">${v}</span>
            <div class="flex items-center gap-2">
              <button onclick="copyText('${v}', 'Kode ${v} disalin!')" class="px-2.5 py-1 rounded-lg bg-white border border-slate-200 text-teal-700 hover:bg-teal-50 font-semibold">Salin</button>
              <button onclick="deleteVoucher(${i})" class="px-2.5 py-1 rounded-lg bg-rose-50 text-rose-600 hover:bg-rose-100 font-semibold">Hapus</button>
            </div>
          </li>`).join('')
        : `<li class="text-center text-slate-400 py-3 bg-slate-50 rounded-xl border border-slate-200">Belum ada kode voucher.</li>`;
    }
    function toggleProByAdmin() {
      const current = getAppState().isPro;
      localStorage.setItem('ks_isPro', current ? 'false' : 'true');
      updateProUI();
      renderAdminPanel();
      showToast(current ? 'Status PRO dinonaktifkan.' : 'Status PRO diaktifkan!');
    }
    function generateRandomVoucher() {
      const code = 'KS-' + Math.random().toString(36).substring(2, 8).toUpperCase();
      const list = getAppState().vouchers;
      list.unshift(code);
      saveVouchers(list);
      renderAdminPanel();
      showToast('Kode baru dibuat: ' + code);
    }
    function deleteVoucher(idx) {
      const list = getAppState().vouchers;
      list.splice(idx, 1);
      saveVouchers(list);
      renderAdminPanel();
    }
    function saveAdminSettings() {
      const dana = document.getElementById('adminDanaInput').value.trim();
      const price = parseInt(document.getElementById('adminPriceInput').value || '20000', 10);
      if (!dana || isNaN(price) || price < 1000) { showToast('Nomor DANA dan harga harus valid.'); return; }
      localStorage.setItem('ks_dana', dana);
      localStorage.setItem('ks_price', String(price));
      updateProUI();
      showToast('Pengaturan pembayaran disimpan.');
    }

    window.addEventListener('DOMContentLoaded', () => {
      const citySelect = document.getElementById('citySelect');
      citySelect.innerHTML = CITIES.map(c => `<option value="${c.ikk}">${c.name} (IKK ${c.ikk.toFixed(2)})</option>`).join('');
      renderKatalog('all');
      updateProUI();
      recalculateAll();
    });
  </script>
</body>
</html>
