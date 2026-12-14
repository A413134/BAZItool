<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>八字神數全息排盤計算器</title>
  <!-- 載入 Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- 載入 Inter 與思源宋體／黑體 -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&family=Noto+Sans+TC:wght@400;500;700&family=Noto+Serif+TC:wght@600;700;900&display=swap" rel="stylesheet" />
  <style>
    /* 基礎版面與字體保底設定（防止外部字體載入延遲造成版面抖動） */
    body {
      font-family: 'Inter', 'Noto Sans TC', -apple-system, BlinkMacSystemFont, 'PingFang TC', 'Microsoft JhengHei', sans-serif;
      background-color: #f7f4ee;
      color: #1e293b;
      margin: 0;
    }
    .font-serif-tc {
      font-family: 'Noto Serif TC', Georgia, 'Songti TC', serif;
    }
    /* 五行專屬徽章配色 */
    .el-water { background-color: #e0f2fe; color: #0369a1; border-color: #7dd3fc; }
    .el-wood  { background-color: #dcfce7; color: #15803d; border-color: #86efac; }
    .el-fire  { background-color: #fee2e2; color: #b91c1c; border-color: #fca5a5; }
    .el-earth { background-color: #fef3c7; color: #b45309; border-color: #fcd34d; }
    .el-metal { background-color: #f1f5f9; color: #334155; border-color: #cbd5e1; }
    .el-taiji { background-color: #f3e8ff; color: #6b21a8; border-color: #d8b4fe; }

    /* 自訂捲軸 */
    ::-webkit-scrollbar { width: 6px; height: 6px; }
    ::-webkit-scrollbar-track { background: #f1ede4; }
    ::-webkit-scrollbar-thumb { background: #cbd5e1; border-radius: 9999px; }
    ::-webkit-scrollbar-thumb:hover { background: #94a3b8; }
  </style>
</head>
<body class="min-h-screen flex flex-col">

  <!-- 頂部導覽列 -->
  <header class="bg-stone-900 text-amber-50 border-b-2 border-red-800 shadow-md sticky top-0 z-30">
    <div class="max-w-7xl mx-auto px-4 py-3 flex flex-wrap items-center justify-between gap-3">
      <div class="flex items-center gap-3">
        <div class="w-10 h-10 rounded-xl bg-red-800 border border-amber-400/50 flex items-center justify-center font-serif-tc font-black text-xl text-amber-200 shadow-inner">
          神
        </div>
        <div>
          <h1 class="font-serif-tc text-lg sm:text-xl font-bold tracking-wider text-amber-100">
            八字神數全息排盤系統
          </h1>
          <p class="text-xs text-stone-400">生辰先後天排盤 ・ 一百六十九卦自動對照 ・ 大運流年五大維度精斷</p>
        </div>
      </div>

      <div class="flex flex-wrap items-center gap-2">
        <button id="btnLoadSample" type="button" class="px-3 py-2 rounded-lg bg-amber-600/20 hover:bg-amber-600/35 text-amber-200 border border-amber-500/40 text-xs font-medium transition cursor-pointer">
          載入範例（1990/01/01 午時乾造）
        </button>
        <button id="btnNowTime" type="button" class="px-3 py-2 rounded-lg bg-stone-800 hover:bg-stone-700 text-stone-200 border border-stone-600 text-xs font-medium transition cursor-pointer">
          當下時空起卦
        </button>
      </div>
    </div>
  </header>

  <!-- 提示訊息條（取代 alert） -->
  <div id="toastBanner" class="hidden max-w-7xl mx-auto w-full px-4 pt-3">
    <div id="toastContent" class="p-3 rounded-xl border text-sm font-medium flex items-center justify-between"></div>
  </div>

  <!-- 主內容區 -->
  <main class="flex-1 max-w-7xl mx-auto w-full px-4 py-6 space-y-6">

    <!-- 壹、生辰與流年輸入控制台 -->
    <section class="bg-white rounded-2xl shadow-sm border border-stone-200/90 p-5">
      <div class="flex flex-wrap items-center justify-between gap-2 border-b border-stone-100 pb-3 mb-4">
        <h2 class="font-serif-tc text-base sm:text-lg font-bold text-red-900 flex items-center gap-2">
          <span class="inline-block w-1.5 h-5 bg-red-800 rounded-full"></span>
          生辰八字與流年設定
        </h2>
        <span class="text-xs text-stone-500">自動換算公農曆與十二地支數（支援 23:00 夜子時換日）</span>
      </div>

      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-6 gap-4">
        <!-- 性別 -->
        <div>
          <label class="block text-xs font-bold text-stone-600 mb-1.5">命造性別</label>
          <div class="grid grid-cols-2 gap-1.5 bg-stone-100 p-1 rounded-xl">
            <button type="button" id="genderMale" data-gender="male" class="gender-btn py-2 rounded-lg text-xs font-bold bg-red-800 text-white shadow-sm transition cursor-pointer">
              乾造（男）
            </button>
            <button type="button" id="genderFemale" data-gender="female" class="gender-btn py-2 rounded-lg text-xs font-bold text-stone-600 hover:text-stone-900 transition cursor-pointer">
              坤造（女）
            </button>
          </div>
        </div>

        <!-- 曆法選擇 -->
        <div>
          <label class="block text-xs font-bold text-stone-600 mb-1.5">輸入曆法</label>
          <div class="grid grid-cols-2 gap-1.5 bg-stone-100 p-1 rounded-xl">
            <button type="button" id="calSolar" data-cal="solar" class="cal-btn py-2 rounded-lg text-xs font-bold bg-stone-800 text-white shadow-sm transition cursor-pointer">
              公曆（國曆）
            </button>
            <button type="button" id="calLunar" data-cal="lunar" class="cal-btn py-2 rounded-lg text-xs font-bold text-stone-600 hover:text-stone-900 transition cursor-pointer">
              農曆（陰曆）
            </button>
          </div>
        </div>

        <!-- 公曆輸入區塊 -->
        <div id="solarDateGroup" class="lg:col-span-2 grid grid-cols-2 gap-2">
          <div>
            <label for="solarDateInput" class="block text-xs font-bold text-stone-600 mb-1.5">公曆出生日期</label>
            <input type="date" id="solarDateInput" value="1990-01-01" class="w-full px-3 py-2 rounded-xl border border-stone-300 text-sm focus:outline-none focus:border-red-800 bg-stone-50" />
          </div>
          <div>
            <label for="solarTimeInput" class="block text-xs font-bold text-stone-600 mb-1.5">出生時間（時:分）</label>
            <input type="time" id="solarTimeInput" value="12:00" class="w-full px-3 py-2 rounded-xl border border-stone-300 text-sm focus:outline-none focus:border-red-800 bg-stone-50" />
          </div>
        </div>

        <!-- 農曆直接輸入區塊（預設隱藏） -->
        <div id="lunarDateGroup" class="hidden lg:col-span-2 grid grid-cols-4 gap-1.5">
          <div>
            <label for="lunarYearInput" class="block text-xs font-bold text-stone-600 mb-1.5">農曆年</label>
            <input type="number" id="lunarYearInput" value="1989" min="1900" max="2100" class="w-full px-2 py-2 rounded-xl border border-stone-300 text-sm bg-stone-50" />
          </div>
          <div>
            <label for="lunarMonthInput" class="block text-xs font-bold text-stone-600 mb-1.5">農曆月</label>
            <select id="lunarMonthInput" class="w-full px-2 py-2 rounded-xl border border-stone-300 text-sm bg-stone-50"></select>
          </div>
          <div>
            <label for="lunarDayInput" class="block text-xs font-bold text-stone-600 mb-1.5">農曆日</label>
            <select id="lunarDayInput" class="w-full px-2 py-2 rounded-xl border border-stone-300 text-sm bg-stone-50"></select>
          </div>
          <div>
            <label for="lunarHourBranchInput" class="block text-xs font-bold text-stone-600 mb-1.5">時辰</label>
            <select id="lunarHourBranchInput" class="w-full px-2 py-2 rounded-xl border border-stone-300 text-sm bg-stone-50"></select>
          </div>
        </div>

        <!-- 推算流年與執行按鈕 -->
        <div>
          <label for="targetYearInput" class="block text-xs font-bold text-stone-600 mb-1.5">推算流年年份</label>
          <select id="targetYearInput" class="w-full px-3 py-2 rounded-xl border border-stone-300 text-sm focus:outline-none focus:border-red-800 bg-stone-50"></select>
        </div>

        <div class="flex items-end">
          <button id="btnCalculate" type="button" class="w-full py-2.5 px-4 rounded-xl bg-red-800 hover:bg-red-900 active:scale-[0.99] text-white font-bold text-sm shadow-sm transition cursor-pointer">
            立即排盤推演
          </button>
        </div>
      </div>

      <!-- 曆法換算摘要條 -->
      <div id="calendarSummaryBar" class="mt-4 pt-3 border-t border-stone-100 flex flex-wrap items-center justify-between gap-2 text-xs text-stone-600"></div>
    </section>

    <!-- 導覽頁籤 -->
    <nav class="flex flex-wrap gap-2 bg-white p-2 rounded-2xl border border-stone-200 shadow-sm">
      <button type="button" data-tab="overview" class="tab-btn px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold bg-red-800 text-white transition cursor-pointer">
        一、先後天命盤與暗藏密碼
      </button>
      <button type="button" data-tab="fivepillars" class="tab-btn px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold text-stone-600 hover:bg-stone-100 transition cursor-pointer">
        二、出生・大運・流年五大精斷
      </button>
      <button type="button" data-tab="luckcycles" class="tab-btn px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold text-stone-600 hover:bg-stone-100 transition cursor-pointer">
        三、四大運程與十二流月
      </button>
      <button type="button" data-tab="hexagrams" class="tab-btn px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold text-stone-600 hover:bg-stone-100 transition cursor-pointer">
        四、自動對照《169卦》原典
      </button>
      <button type="button" data-tab="remedies" class="tab-btn px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold text-stone-600 hover:bg-stone-100 transition cursor-pointer">
        五、趨吉避凶・陽宅忌物與跨體系
      </button>
    </nav>

    <!-- 頁籤一：先後天命盤與三角拓撲結構 -->
    <div id="panel-overview" class="tab-panel space-y-6">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">

        <!-- 左側 7 欄：先天數與後天數四柱卡片 -->
        <div class="lg:col-span-7 bg-white rounded-2xl shadow-sm border border-stone-200 p-5 space-y-5">
          <div class="flex flex-wrap items-center justify-between gap-2 border-b border-stone-100 pb-3">
            <h3 class="font-serif-tc text-base sm:text-lg font-bold text-stone-900">四柱先天數與後天對沖盤（±6律）</h3>
            <div id="chartBadges" class="flex flex-wrap gap-1.5"></div>
          </div>

          <!-- 先天四柱 -->
          <div>
            <div class="flex flex-wrap items-center justify-between gap-1 mb-2">
              <span class="text-xs font-bold tracking-wider text-red-800">【先天命盤】表象・青年期（39歲前以月柱為當令數）</span>
              <span id="innateFormulaText" class="font-serif-tc font-bold text-sm text-red-900"></span>
            </div>
            <div id="innatePillarsGrid" class="grid grid-cols-2 sm:grid-cols-4 gap-2 sm:gap-3"></div>
            <div id="innateRelationsBar" class="mt-2 grid grid-cols-3 gap-2 text-center text-xs"></div>
          </div>

          <!-- 後天四柱 -->
          <div class="pt-3 border-t border-stone-100">
            <div class="flex flex-wrap items-center justify-between gap-1 mb-2">
              <span class="text-xs font-bold tracking-wider text-sky-800">【後天命盤】本質・中晚年結局（加減 6 對沖轉換）</span>
              <span id="acquiredFormulaText" class="font-serif-tc font-bold text-sm text-sky-900"></span>
            </div>
            <div id="acquiredPillarsGrid" class="grid grid-cols-2 sm:grid-cols-4 gap-2 sm:gap-3"></div>
            <div id="acquiredRelationsBar" class="mt-2 grid grid-cols-3 gap-2 text-center text-xs"></div>
          </div>

          <!-- 實數、虛數與五行能量分布 -->
          <div class="pt-3 border-t border-stone-100 grid grid-cols-1 sm:grid-cols-2 gap-4">
            <div class="bg-stone-50 rounded-xl p-3.5 border border-stone-200/70">
              <div class="text-xs font-bold text-stone-700 mb-1.5">實數、虛數（缺行）與元神檢測</div>
              <div id="realVirtualSummary" class="text-xs text-stone-600 leading-relaxed"></div>
            </div>
            <div class="bg-stone-50 rounded-xl p-3.5 border border-stone-200/70">
              <div class="text-xs font-bold text-stone-700 mb-1.5">生加克減「暗藏五行」與極性暗變</div>
              <div id="hiddenElementsSummary" class="text-xs text-stone-600 leading-relaxed"></div>
            </div>
          </div>

          <!-- 底層核心密碼深度解讀 -->
          <div id="deepStructureInsights" class="bg-amber-50/70 rounded-xl p-4 border border-amber-200/80 space-y-2 text-xs text-stone-700 leading-relaxed"></div>

          <!-- 原典資料驗證與體質／風險自檢 -->
          <div id="verificationAuditBox" class="bg-emerald-50/60 rounded-xl p-4 border border-emerald-200/90 space-y-2 text-xs text-stone-700 leading-relaxed"></div>
        </div>

        <!-- 右側 5 欄：八字神數幾何疊層圖與模 9 向量 -->
        <div class="lg:col-span-5 bg-white rounded-2xl shadow-sm border border-stone-200 p-5 flex flex-col justify-between space-y-4">
          <div>
            <h3 class="font-serif-tc text-base sm:text-lg font-bold text-stone-900 border-b border-stone-100 pb-3 mb-3">
              八字神數拓撲圖與數理向量
            </h3>
            <p class="text-xs text-stone-500 mb-3">
              依「生加克減」數理層層推演至頂點，並同步顯示八字神數模 9 向量結構。
            </p>
            <!-- SVG 三角疊層圖 -->
            <div id="triangleSvgContainer" class="w-full bg-amber-50/40 rounded-xl border border-amber-200/60 p-3 flex items-center justify-center"></div>
          </div>

          <div id="triangleAnalysisBox" class="bg-stone-50 rounded-xl p-3.5 border border-stone-200/80 text-xs text-stone-700 space-y-1.5 leading-relaxed"></div>
        </div>

      </div>
    </div>

    <!-- 頁籤二：出生解大運流年的事業、健康、財運、姻緣、子女五大分析 -->
    <div id="panel-fivepillars" class="tab-panel hidden space-y-5">
      <div class="bg-amber-50 border border-amber-200 rounded-2xl p-4 flex flex-wrap items-center justify-between gap-3">
        <div>
          <h3 class="font-serif-tc font-bold text-amber-950 text-base">全息綜合命理精斷（融合先天本命 × 當前大運 × 選定流年）</h3>
          <p id="fivePillarsHeaderDesc" class="text-xs text-amber-800 mt-0.5"></p>
        </div>
        <span class="px-3 py-1 rounded-full bg-amber-900 text-amber-50 text-xs font-bold">五大維度深度剖析</span>
      </div>

      <div id="fivePillarsContainer" class="grid grid-cols-1 md:grid-cols-2 gap-5"></div>
    </div>

    <!-- 頁籤三：四大運程（每數管20年）與流年十二流月 -->
    <div id="panel-luckcycles" class="tab-panel hidden space-y-6">
      <!-- 大運時間軸 -->
      <section class="bg-white rounded-2xl shadow-sm border border-stone-200 p-5">
        <div class="flex flex-wrap items-center justify-between gap-2 border-b border-stone-100 pb-3 mb-4">
          <div>
            <h3 class="font-serif-tc text-base sm:text-lg font-bold text-stone-900">四柱大運軌跡（每柱管 20 年・39 歲交接當令數）</h3>
            <p class="text-xs text-stone-500 mt-0.5">39 歲前以月柱為本人當令數（日元），39 歲後轉以日柱為本人當令數；35 歲為力往上使轉往下使之分界。</p>
          </div>
          <span id="currentAgeBadge" class="px-3 py-1 rounded-full bg-red-800 text-white text-xs font-bold"></span>
        </div>
        <div id="majorLuckGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4"></div>
      </section>

      <!-- 流年總斷與十二流月詳表 -->
      <section class="bg-white rounded-2xl shadow-sm border border-stone-200 p-5 space-y-4">
        <div class="flex flex-wrap items-center justify-between gap-2 border-b border-stone-100 pb-3">
          <div>
            <h3 id="annualLuckTitle" class="font-serif-tc text-base sm:text-lg font-bold text-red-900"></h3>
            <p id="annualLuckSubtitle" class="text-xs text-stone-500 mt-0.5"></p>
          </div>
          <div id="quickYearButtons" class="flex flex-wrap gap-1.5"></div>
        </div>

        <div id="annualLuckSummaryCard" class="bg-stone-50 rounded-xl p-4 border border-stone-200 text-sm text-stone-700 leading-relaxed space-y-2"></div>

        <div class="overflow-x-auto">
          <table class="w-full text-left border-collapse text-xs sm:text-sm">
            <thead>
              <tr class="bg-stone-800 text-amber-50">
                <th class="p-2.5 rounded-tl-lg whitespace-nowrap">農曆流月</th>
                <th class="p-2.5 whitespace-nowrap">流月數／五行</th>
                <th class="p-2.5 whitespace-nowrap">與太歲及本命作用</th>
                <th class="p-2.5 rounded-tr-lg">事業財運・感情人際・健康提醒</th>
              </tr>
            </thead>
            <tbody id="monthlyLuckTableBody" class="divide-y divide-stone-200"></tbody>
          </table>
        </div>
      </section>
    </div>

    <!-- 頁籤四：自動對照《一百六十九卦》與全卦檢索器 -->
    <div id="panel-hexagrams" class="tab-panel hidden space-y-6">
      <!-- 30 秒看懂卦辭白話指南 -->
      <section class="bg-amber-50/80 rounded-2xl border border-amber-200 p-4 space-y-2">
        <div class="flex flex-wrap items-center justify-between gap-2">
          <h3 class="font-serif-tc text-sm sm:text-base font-bold text-amber-950">📖 看懂《169卦》詩訣：30 秒白話名詞指南</h3>
          <span class="px-2.5 py-0.5 rounded-full bg-amber-800 text-white text-[10px] font-bold">零基礎也能秒懂</span>
        </div>
        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-2 text-xs text-stone-700 leading-relaxed">
          <div class="bg-white/90 rounded-xl p-2.5 border border-amber-200/70">
            <strong class="text-emerald-800">• 靜卦（表裡皆順）：</strong>表面和私底下都順暢、互相幫忙，屬於安穩好運之象。
          </div>
          <div class="bg-white/90 rounded-xl p-2.5 border border-amber-200/70">
            <strong class="text-amber-800">• 動卦（一順一克）：</strong>「明生暗克」是先甜後苦要防細節；「明克暗生」是先苦後甘、越磨合越好。
          </div>
          <div class="bg-white/90 rounded-xl p-2.5 border border-amber-200/70">
            <strong class="text-red-800">• 變卦／六沖／八絕：</strong>代表衝突、突發變動或壓力大，行事切忌硬碰硬，宜用「通關方位／顏色」緩衝。
          </div>
          <div class="bg-white/90 rounded-xl p-2.5 border border-amber-200/70">
            <strong class="text-sky-800">• 外應生合：</strong>指當時遇到的環境、年份、貴人或方向正好生旺此卦，能讓壞事轉好、好事加倍。
          </div>
        </div>
      </section>

      <!-- 自動對照本命與流年卦象 -->
      <section class="bg-white rounded-2xl shadow-sm border border-stone-200 p-5 space-y-4">
        <div class="border-b border-stone-100 pb-3">
          <h3 class="font-serif-tc text-base sm:text-lg font-bold text-red-900">本命與流年自動對照《一百六十九卦》原典與白話解析</h3>
          <p class="text-xs text-stone-500 mt-0.5">自動提取您命盤中的「先天三卦、後天三卦、首尾卦」及「流年交感卦」，同步呈現原典詩訣、白話易明解說與生活趨吉建議。</p>
        </div>
        <div id="matchedHexagramsGrid" class="grid grid-cols-1 md:grid-cols-2 gap-4"></div>
      </section>

      <!-- 169 卦自由檢索器 -->
      <section class="bg-white rounded-2xl shadow-sm border border-stone-200 p-5 space-y-4">
        <div class="flex flex-wrap items-center justify-between gap-3 border-b border-stone-100 pb-3">
          <div>
            <h3 class="font-serif-tc text-base sm:text-lg font-bold text-stone-900">《一百六十九卦》全譜任意檢索（0-0 至 12-12）</h3>
            <p class="text-xs text-stone-500 mt-0.5">任選上卦與下卦數，即時查閱卦序、原典校核詩訣、白話易明解說與生活實戰建議。</p>
          </div>
          <div class="flex items-center gap-2">
            <select id="hexUpperSelect" class="px-3 py-1.5 rounded-xl border border-stone-300 text-xs sm:text-sm bg-stone-50 font-bold"></select>
            <span class="text-stone-400 font-bold">—</span>
            <select id="hexLowerSelect" class="px-3 py-1.5 rounded-xl border border-stone-300 text-xs sm:text-sm bg-stone-50 font-bold"></select>
          </div>
        </div>
        <!-- 常用原典校核卦快速點選 -->
        <div class="space-y-1.5">
          <div class="text-[11px] font-bold text-stone-500">快速點選已校核原典卦例：</div>
          <div id="verbatimQuickPicks" class="flex flex-wrap gap-1.5"></div>
        </div>
        <div id="customHexagramResult" class="bg-amber-50/50 rounded-xl border border-amber-200/80 p-4"></div>
      </section>
    </div>

    <!-- 頁籤五：趨吉避凶、陽宅忌物與跨體系交叉驗證 -->
    <div id="panel-remedies" class="tab-panel hidden space-y-6">
      <section class="bg-white rounded-2xl shadow-sm border border-stone-200 p-5 space-y-4">
        <div class="border-b border-stone-100 pb-3">
          <h3 class="font-serif-tc text-base sm:text-lg font-bold text-red-900">專屬「五克五解」趨吉避凶、幸運色譜與方位借力</h3>
          <p class="text-xs text-stone-500 mt-0.5">依《答疑一百一》化解六法與《人與忌色調理》，自動計算本命補元神、通關色系、忌穿顏色、有利方位與速配屬相。</p>
        </div>
        <div id="remedyCardsGrid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4"></div>
      </section>

      <section class="bg-white rounded-2xl shadow-sm border border-stone-200 p-5 space-y-4">
        <div class="border-b border-stone-100 pb-3">
          <h3 class="font-serif-tc text-base sm:text-lg font-bold text-stone-900">本命實數對應《陽宅環境忌物與死地方位表》</h3>
          <p class="text-xs text-stone-500 mt-0.5">依《住宅環境判斷預測絕活》自動列出您命盤實數對應的居家方位忌擺物體、忌放錯位置與禁去死地。</p>
        </div>
        <div id="fengshuiTabooContainer" class="overflow-x-auto"></div>
      </section>

      <section class="bg-white rounded-2xl shadow-sm border border-stone-200 p-5 space-y-4">
        <div class="border-b border-stone-100 pb-3">
          <h3 class="font-serif-tc text-base sm:text-lg font-bold text-sky-900">跨體系交叉驗證：西方生命靈數 × 八星數字能量</h3>
          <p class="text-xs text-stone-500 mt-0.5">同步將西元出生年月日換算為畢達哥拉斯生命靈數（主命數、生日數、九宮格連線）與八星磁場結構，與八字神數相互印證。</p>
        </div>
        <div id="crossSystemGrid" class="grid grid-cols-1 md:grid-cols-2 gap-4"></div>
      </section>
    </div>

  </main>

  <footer class="bg-stone-900 text-stone-400 text-xs py-4 px-4 mt-8 border-t border-stone-800">
    <div class="max-w-7xl mx-auto flex flex-wrap items-center justify-between gap-2">
      <span>八字神數全息排盤系統（生辰先後天排盤・一百六十九卦・大運流年精斷）</span>
      <span>註：傳統數術推演僅供人生規劃與起居養生參考，健康問題請以正規醫療為準。</span>
    </div>
  </footer>

  <script>
    /**
     * ============================================================================
     * 壹、核心基礎資料庫：十三基數（0-12）、天干地支、生肖、農曆月日與類象
     * ============================================================================
     */
    const BASE_NUMBERS = {
      0: {
        num: 0, branch: '零', zodiac: '太極', gua: '太極圓心', dir: '中宮/外圍', posType: '中宮',
        element: '太極', elClass: 'el-taiji', polarity: '半陰半陽', isYang: false, mag: '始發力', color: '無色/原色',
        role: '萬物生靈之始', vehicle: '大氣氧氣層', body: '胚胎、細胞、胎盤、人身三圓',
        personality: '蓄勢待發、無中生有、包容萬象', career: '開創性事業、環保氣體、新興領域',
        health: '細胞新陳代謝與氣血循環', wealth: '從零起步、空手套白狼或蓄勢積累'
      },
      1: {
        num: 1, branch: '子', zodiac: '鼠', gua: '坎一位', dir: '正北', posType: '四正',
        element: '水', elClass: 'el-water', polarity: '陽中陽', isYang: true, mag: '斥性（只發不收）', color: '青色',
        role: '中男、老二、小孩、科學家', vehicle: '小轎車', body: '腳趾、心經、腦神經、精神、精子',
        personality: '聰明機智、愛靜深沉、內心剛烈直接、重自我空間', career: '科學研究、文化教育、水產化學、資訊流通、公職正職',
        health: '腦神經、心經血液、精神壓力、腳趾關節', wealth: '智慧文曲財、流動正財，忌受土重克制'
      },
      2: {
        num: 2, branch: '丑', zodiac: '牛', gua: '小艮二位', dir: '北東', posType: '八斜',
        element: '水', elClass: 'el-water', polarity: '陽中陰', isYang: true, mag: '正異性（先發後收）', color: '藍色',
        role: '流男、少男、採購流動員', vehicle: '自行車', body: '腳面、腎經、動脈血液',
        personality: '靈活善變、愛跑動交際、感情豐富、先熱後冷', career: '貿易物流、採購奔走、餐飲水產、技術服務',
        health: '腎經泌尿、腰部、動脈血稠、腳面筋骨', wealth: '流動之財、奔波生財，忌與8土相沖'
      },
      3: {
        num: 3, branch: '寅', zodiac: '虎', gua: '大艮三位', dir: '東北', posType: '八斜',
        element: '土', elClass: 'el-earth', polarity: '陽中陽', isYang: true, mag: '斥性（只發不收）', color: '白色',
        role: '少男、老三、保衛員、強人', vehicle: '三輪車', body: '腳腕、脾經、皮膚、骨骼',
        personality: '剛強好勝、不服輸、敢闖敢拼、性急直爽', career: '軍警保衛、建築山林、礦產石材、獨立開拓',
        health: '脾胃消化、皮膚過敏、骨骼腳腕外傷', wealth: '開拓之財、大起大落，防衝動破耗'
      },
      4: {
        num: 4, branch: '卯', zodiac: '兔', gua: '震四位', dir: '正東', posType: '四正',
        element: '木', elClass: 'el-wood', polarity: '陽中陰', isYang: true, mag: '正異性（先發後收）', color: '紫色',
        role: '長男、男子、開拓者', vehicle: '帶斗車', body: '小腿、四肢、膽經、皮毛',
        personality: '正直仁慈、有上進心、敢於擔當、做事光明磊落', career: '行政正職、教育文化、林木園藝、管理領導',
        health: '肝膽疏泄、四肢小腿筋骨、皮膚毛髮', wealth: '正道穩健之財，得水生木則財源綿長'
      },
      5: {
        num: 5, branch: '辰', zodiac: '龍', gua: '小巽五位', dir: '東南', posType: '八斜',
        element: '木', elClass: 'el-wood', polarity: '陰中陽', isYang: false, mag: '負異性（先收後發）', color: '綠色',
        role: '長女、未婚女子、孕婦', vehicle: '木車', body: '大腿、坐骨神經、肝經',
        personality: '聰明多才、善於言辭、有審美感、情感細膩多變', career: '文藝設計、公關傳媒、園林花木、顧問策劃',
        health: '肝膽、坐骨神經、大腿筋絡、風寒過敏', wealth: '才華生財、波動較大，宜柔不宜剛'
      },
      6: {
        num: 6, branch: '巳', zodiac: '蛇', gua: '大巽六位', dir: '南東', posType: '八斜',
        element: '火', elClass: 'el-fire', polarity: '多變數（見陰變陽）', isYang: false, mag: '共斥雙具（可變）', color: '少紅色',
        role: '流女、未婚女子、文藝人士', vehicle: '汽車', body: '小腹、小腸經、大腸、血熱',
        personality: '腦筋反應極快、應變力強、能說善辯、內心深沉有主見', career: '文藝傳播、餐飲能源、技術專業、企業副職或經商',
        health: '小腸消化、小腹、血熱血壓、心律波動', wealth: '花錢大方爽快、財來財去快，需借土金留財'
      },
      7: {
        num: 7, branch: '午', zodiac: '馬', gua: '離七位', dir: '正南', posType: '四正',
        element: '火', elClass: 'el-fire', polarity: '陰中陽', isYang: false, mag: '負異性（先收後發）', color: '老紅色',
        role: '中女、未婚女子、服務人員', vehicle: '火車', body: '胸部、心臟、心包經、血管',
        personality: '走得正做得正、重名譽講信義、熱情上進、急躁時爆發力強', career: '核心管理、電力電子、文化名氣業、正職掌權',
        health: '心臟血管、血壓血熱、前胸睡眠上火', wealth: '名氣生財、進財快開銷亦大，火生土庫則後運豐厚'
      },
      8: {
        num: 8, branch: '未', zodiac: '羊', gua: '小坤八位', dir: '南西', posType: '八斜',
        element: '土', elClass: 'el-earth', polarity: '陰中陰', isYang: false, mag: '共性（只收不發）', color: '少黃色',
        role: '少婦、姑嬸姨妗、農民土工', vehicle: '土車', body: '胸部、胃經、氣管、乳房淋巴',
        personality: '心地善良、愛靜重情、包容耐力足、遇事習慣先觀望', career: '房地產建築、倉儲實業、農業礦產、企業管理',
        health: '脾胃消化、胃熱脹氣、氣管胸悶', wealth: '天然財庫（囤），得火相生則有財有根、中晚年聚富'
      },
      9: {
        num: 9, branch: '申', zodiac: '猴', gua: '大坤九位', dir: '西南', posType: '八斜',
        element: '土', elClass: 'el-earth', polarity: '陰中陽', isYang: false, mag: '負異性（先收後發）', color: '老黃色',
        role: '老母、祖母、老婆', vehicle: '土車', body: '咽喉、大腸經',
        personality: '有主見分寸、敢說敢講、責任感強、略帶完美主義', career: '金融保險、工程基建、教育培訓、商業營運',
        health: '咽喉食道、大腸經、頸肩甲狀腺', wealth: '高崗保險櫃之庫，忌與3、8同土內耗'
      },
      10: {
        num: 10, branch: '酉', zodiac: '雞', gua: '兌十位', dir: '正西', posType: '四正',
        element: '金', elClass: 'el-metal', polarity: '陰中陰', isYang: false, mag: '共性（只收不發）', color: '少黑色',
        role: '少女、婦女、能言善辯者', vehicle: '車身（拖掛）', body: '口、舌、牙齒、肺經、食道',
        personality: '口才出眾、心思細膩、重實際效益、外表溫和內有原則', career: '金融財務、演說法律、金屬珠寶、正職或專業顧問',
        health: '肺經呼吸、口腔牙齒、咽喉食道', wealth: '直接代表財富外財，土生金則財源滾滾'
      },
      11: {
        num: 11, branch: '戌', zodiac: '狗', gua: '小乾十一位', dir: '西北', posType: '八斜',
        element: '金', elClass: 'el-metal', polarity: '陽中陽', isYang: true, mag: '斥性（只發不收）', color: '老黑色',
        role: '老男、行政領導、公檢法', vehicle: '車頭', body: '五官、頭神經、頭蓋骨、三焦經',
        personality: '剛毅果斷、有領袖威嚴、講義氣重原則、不怒自威', career: '行政領導、公檢法司、五金機械、大型企業高管',
        health: '頭神經、五官眼鼻耳、頸肩骨骼', wealth: '掌權得財、重資產與大項目之財'
      },
      12: {
        num: 12, branch: '亥', zodiac: '豬', gua: '大乾十二位', dir: '北西', posType: '八斜',
        element: '水', elClass: 'el-water', polarity: '陽中陰', isYang: true, mag: '正異性（先發後收）', color: '棕色/花色',
        role: '老父、祖父、黨政領導', vehicle: '火車車頭', body: '大腦、小腦、腦血管、膀胱經',
        personality: '聰明大度、格局宏觀、悟性極高、情緒起伏較深', career: '黨政高層、氣象水利、跨國貿易、科技與策劃',
        health: '大腦神經、腦血管、眼睛視力、膀胱泌尿', wealth: '大水宏觀之財，得金相生則源遠流長'
      }
    };

    const HEAVENLY_STEMS = ['甲', '乙', '丙', '丁', '戊', '己', '庚', '辛', '壬', '癸'];
    const EARTHLY_BRANCHES = ['子', '丑', '寅', '卯', '辰', '巳', '午', '未', '申', '酉', '戌', '亥'];
    const ZODIACS = ['鼠', '牛', '虎', '兔', '龍', '蛇', '馬', '羊', '猴', '雞', '狗', '豬'];
    const LUNAR_MONTH_NAMES = ['正月', '二月', '三月', '四月', '五月', '六月', '七月', '八月', '九月', '十月', '十一月（冬月）', '十二月（臘月）'];
    const LUNAR_DAY_NAMES = [
      '初一','初二','初三','初四','初五','初六','初七','初八','初九','初十',
      '十一','十二','十三','十四','十五','十六','十七','十八','十九','二十',
      '廿一','廿二','廿三','廿四','廿五','廿六','廿七','廿八','廿九','三十'
    ];

    /**
     * ============================================================================
     * 貳、原典《一百六十九卦》收錄庫（蘇方行原書＋張光輝講義校核・附白話易明解說）
     * ============================================================================
     */
    const VERBATIM_HEXAGRAMS = {
      '0-0': {
        title: '零零卦（第一卦）',
        source: '蘇方行《一百六十九卦》原書第3頁校核',
        poem: '萬事起源零為先，胎育事物千千萬。生氣勃勃新世界，萬事起因零在前。如果零字遭破壞，多病發生零有關。要防空氣不污染，身體健康壽延年。',
        plainExplain: '「零」代表一切的起點、純淨的空氣與生命最原始的種子。這首詩在說：任何事情都是從零開始慢慢孕育出來的，只要保持環境乾淨、心態歸零重新出發，就有無限的生機；但如果忽略了基礎環境（就像空氣受污染一樣），小毛病就會接連冒出來。',
        actionTips: '適合開展全新計畫或重整生活節奏；日常特別注意居家通風、空氣品質與作息基礎，別急於求成。',
        summary: '代表宇宙初成、胚胎、蛋殼、十三種氣體與細胞新陳代謝之始。遇生合外應則氧氣充足、生機勃勃；遇克制則易中氣不足或發育受阻。'
      },
      '0-1': {
        title: '零子卦（第二卦）',
        source: '蘇方行《一百六十九卦》原書第3頁校核',
        poem: '萬事誕生第一天，興旺克傷死轉還。不論干啥動機好，強大結果在後邊。辦啥要是動機錯，失敗惡化是必然。如果改邪能歸正，死裡逃生大發展。',
        plainExplain: '這首詩講的是「起心動念決定結局」。事情剛起步就像新生兒第一天降生，充滿潛力：只要出發點正派、順應規律去做，後面自然會越做越強；但如果一開始存心投機取巧，最後必定失敗。好在只要及時發現錯誤、轉回正道，就能絕處逢生。',
        actionTips: '凡事看長遠、守正道，起步階段切忌貪快走捷徑；若察覺方向有偏差，越早修正越能迎來大反轉。',
        summary: '萬事發生第一步，水為生命之源。初生階段具有無限生命力，順自然規律發展則終成大器，違自然則敗。'
      },
      '0-7': {
        title: '零午卦（第八卦）',
        source: '蘇方行《一百六十九卦》原書校核',
        poem: '零七之卦兩功能，對人貢獻力無窮。它的危害也不小，能好能壞都有功。',
        plainExplain: '「0」是氧氣、「7」是熱能與電力，兩者結合就像一把雙面刃：用得好能發光發熱、創造巨大價值；但如果控制不好（過熱、缺氧或脾氣失控），傷害也會很大。關鍵全看你怎麼駕馭這股能量。',
        actionTips: '事業上善用創意與熱情，但要設好風險防火牆；生活上注意居家用電、防火安全與情緒降溫。',
        summary: '零為大自然氧氣，七為溫度與內火。火對人類貢獻大亦伴隨缺氧中毒之險；遇有利生合外應可由不利轉向有利。'
      },
      '0-8': {
        title: '零未卦（第九卦）',
        source: '蘇方行《一百六十九卦》原書第7頁校核',
        poem: '零八二字犯克星，多少命死在卦中。誰人占了這一卦，能有九死得一生。占卦之人要小心，多遇災難與險坑。',
        plainExplain: '「8」是土坑、封閉空間，「0」是空氣，合起來就像坑洞壓住空氣、讓人透不過氣。白話就是提醒你：這階段容易遇到悶局、陷阱或讓人喘不過氣的壓力，但詩裡也留了活口——「九死得一生」，只要提高警覺、不踩險坑，終能逢凶化吉。',
        actionTips: '投資與簽約務必嚴查隱形條款（防掉坑）；避免去陰暗低窪或通風不良場所，多接觸開闊環境與貴人。',
        summary: '土氣壓迫氧氣層，主環境悶塞或突發阻滯，多遇災難與險坑，須借生合外應化解，謹慎防險。'
      },
      '0-9': {
        title: '零申卦（第十卦）',
        source: '蘇方行《一百六十九卦》原書第7頁校核',
        poem: '零九二字不相合，二字性質相制約。惡化能使人得病，缺氧貧血氣不和。有利高處好景象，風涼高空築樓閣。人占此卦憂中喜，環境轉變幸福多。',
        plainExplain: '「9」是高崗丘陵，「0」是氣流，兩者互相牽制。如果卡在壞環境裡，人會覺得氣不順、頭暈沒精神；但詩訣後半句非常正面——只要你願意「換個環境」或站上更高的視野（高空築樓閣），憂愁就會轉成喜事，幸福感大增！',
        actionTips: '遇到瓶頸時別死守原地，換個賽道、調整居住通風或向上拓展圈層，運勢就會由陰轉晴。',
        summary: '丘陵高地與氣場相制，若環境轉向開闊通風（有利生合外應），則憂中見喜、高空築樓閣、幸福增多。'
      },
      '0-10': {
        title: '零酉卦（第十一卦）',
        source: '蘇方行《一百六十九卦》原書第7頁校核',
        poem: '零酉之卦主吉祥，占卦之人大吉昌。一生人多財源富，有官有位人剛強。國占此卦多工廠，家占此卦多存糧。商占此卦本錢多，軍占此卦武器強。',
        plainExplain: '這是一首標準的大吉富裕詩！「10」直接代表金錢、資源與口才，加上「0」的開創力，意思是本錢雄厚、資源充沛、既能累積存款又有地位。不過詩中也點出「嘴硬人剛強」，代表實力雖強，說話有時太直接。',
        actionTips: '非常利於存錢、創業與建立實業基礎；與人相處若能把「嘴硬」改為「溫和堅定」，人緣與財氣更上一層樓。',
        summary: '生合富裕大吉卦，代表物資充實、財源廣進、有官有位，人嘴硬剛強且能自食其力。'
      },
      '1-1': {
        title: '子子卦（第十五卦）',
        source: '蘇方行《一百六十九卦》原書第9頁校核',
        poem: '二陽同居兩相合，萬物生命不離我。各自為政性為靜，不動也要受剝削。',
        plainExplain: '兩個「1」（靜水）碰在一起，表面上互相尊重、誰也不干擾誰，但缺點是「太過被動、各自顧自己」。詩中提醒「不動也要受剝削」——意思是如果你因為怕麻煩而一直原地不動，資源反而會慢慢被別人消耗掉。',
        actionTips: '別只停在腦中規劃，該主動爭取機會或與人合作時就要動起來，善用西方金位貴人幫忙推一把。',
        summary: '兩水比和互不生克，為人看重自我、不支持別人、愛靜不愛動、克生才動；遇生合外應則受保護而壯大。'
      },
      '1-2': {
        title: '子丑卦（第十六卦）',
        source: '蘇方行《一百六十九卦》原書第9頁校核',
        poem: '靜水動水兩相連，兄弟同氣共患難。雞狗之年運氣好，西方貴人助向前。',
        plainExplain: '「1」是靜水、「2」是活水，就像親兄弟平時各忙各的、話不多，但真正遇到大事時一定會彼此力挺。這首詩直接點出了最旺你的時間與方向：遇到雞年（10）、狗年（11）運氣特別好，往正西或西北方發展最容易遇到幫你的貴人。',
        actionTips: '多維繫平輩摯友與兄弟情誼；逢羊、猴、虎年（土克水）注意身體與壓力，優先往西方找合作資源。',
        summary: '靜脈與動脈之水比和，平時各忙各的、有事互相支持。雞狗年運佳，兔龍年忙，羊猴虎年防病傷，西方為貴人方。'
      },
      '2-1': {
        title: '丑子卦（第二十八卦）',
        source: '八字神數數理推演詩訣',
        poem: '動水匯入靜水淵，先動後靜蓄財源。若得金生根基穩，順水行舟福壽全。',
        plainExplain: '流動的水最後匯聚進平靜的深潭，白話意思就是「先奔波打拼，後面就能安定下來存住錢」。只要找到能支持你的專業或金主（金生水），後面做事就會像順水推舟一樣輕鬆穩健。',
        actionTips: '前期不怕多跑動、多累積經驗，中後期把重心轉向資產沉澱與長期佈局，忌急躁亂換賽道。',
        summary: '動水歸靜，主前期奔波歷練、後期沉澱聚財；得正西、西北金氣生扶則事業穩健長久。'
      },
      '2-8': {
        title: '丑未卦（第三十五卦）',
        source: '蘇方行《一百六十九卦》原書第19頁校核',
        poem: '陽上陰下犯六沖，水被土克不容情。克沖破爛都存在，長年分離傷感情。明看土能克制水，水大土質也受沖。',
        plainExplain: '「2」（動水）遇上「8」（土），剛好正面相沖（六沖），代表雙方個性都很硬、互不相讓，容易為了小事冷戰、聚少離多，搞得兩敗俱傷（不只土壓水，水大也會把土沖垮）。在身體上則是脾胃與腰腎容易互相牽連不舒服。',
        actionTips: '感情與合作中要學會「先退半步」，遇到爭執時先暫時分開冷靜（小別勝新婚）；多留意腸胃、腰部與頭暈保養。',
        summary: '水土六沖相克，易見頭暈、視力下降、脾胃與腎經不適；感情上易有口舌分離，須防西南方排水與藥物安全。'
      },
      '2-9': {
        title: '丑申卦（第三十六卦）',
        source: '蘇方行《一百六十九卦》原書第19頁校核',
        poem: '水上土下一奇觀，三級排水高灌田。人占此卦英雄膽，事占此卦女掌權。婚姻占了這一卦，兩人感情不團圓。',
        plainExplain: '水在高處、土在下方，就像把水抽上高地灌溉農田，做起事來非常有魄力、有英雄膽識。但在家庭與感情裡，主「女方強勢當家、男方容易受委屈」，如果不懂得互相尊重體諒，感情容易出現裂痕。',
        actionTips: '事業上敢闖是優勢，但回家千萬別把「強硬作風」帶進婚姻；多往正西金位調和土水矛盾，留意血壓與頭部疲勞。',
        summary: '土克動水，具膽識魄力，家政多由女性掌權；發病在牛年、猴年、二月、九月，正西為生地、西南為死地。'
      },
      '3-2': {
        title: '寅丑卦（第四十二卦）',
        source: '蘇方行《一百六十九卦》原書第22頁校核',
        poem: '相互克制心不合，誰逢此卦煩事多。多災多難都能過，唯有本人受折磨。頂頂閣閣何時了，西金少女能平波。',
        plainExplain: '高山（3）遇大水（2），彼此看不順眼、各有各的堅持，搞得自己內心煩惱很多、吃力不討好。好消息是「難關都能挺過去」，而且詩裡直接給了解藥：「西金少女能平波」——找正西方的人事物，或請溫和善溝通的女性貴人（兌金10）從中協調，風波就能平息！',
        actionTips: '遇僵局別獨自硬扛，引入第三方居中調和（特別是正西方或屬雞的貴人），事半功倍。',
        summary: '高山克水，初期曲折繁雜、內心操勞多，往正西（兌金少女位）通關方可平息風波。'
      },
      '3-3': {
        title: '寅寅卦（第四十三卦）',
        source: '蘇方行《一百六十九卦》原書第22頁校核',
        poem: '山山相逢重重山，坎坷不平在眼前。獨占一山身為王，不測風雲在後面。年輕不為晚年想，人再後悔也枉然。',
        plainExplain: '兩座高山並排，代表你非常有主見與領袖氣魄（「獨占一山身為王」），不怕辛苦、重義氣。但人生路就像翻山越嶺，早年考驗多，而且詩訣苦口婆心勸你：風光時一定要居安思危、提早存好養老本與人脈，別等到老了才後悔。',
        actionTips: '發揮開拓專長，但在高峰期務必做好財務儲備與風險控管，多聽夥伴意見避免孤軍奮戰。',
        summary: '雙山並立，有工作能力與領袖氣魄，但早年坎坷多，須提前為中晚年鋪路。'
      },
      '3-10': {
        title: '寅酉卦（第五十卦）',
        source: '蘇方行《一百六十九卦》原書第25頁校核',
        poem: '大山名川陰陽合，人逢此卦喜事多。西漢韓信占此卦，保住劉邦定山河。周朝文王占此卦，定國長久八百年。',
        plainExplain: '高山（3）生出地下寶藏（10），又是一陽配一陰的絕佳組合！白話來說就是「要資源有資源、要貴人有貴人」，就像韓信遇劉邦一樣能遇到伯樂、一展長才。不管是問婚姻、問升遷還是問賺錢，都是喜事連連的上等好卦。',
        actionTips: '把握好運大膽推進合作與感情，這是五大「好夫妻密碼」之一，誠信相待即可長久富貴。',
        summary: '土生金且陰陽相合，兼具地面與地下財富潛力，問婚姻為上等良緣，問官求名得貴人相助。'
      },
      '3-11': {
        title: '寅戌卦（第五十一卦）',
        source: '蘇方行《一百六十九卦》原書第25頁校核',
        poem: '二陽相生山生天，千軍虎將在裡面。人創大業必有志，不怕苦難過三關。',
        plainExplain: '高山托起青天（土生金），氣勢非常宏大！代表你有遠大的抱負與極強的執行團隊潛力，雖然創業或打拼路上免不了要「過三關」（經歷幾次硬仗考驗），但只要咬牙堅持，就能一路從勝利走向更大的勝利。',
        actionTips: '適合做長線大事業或團隊領導；遇到初期考驗別輕言放棄，越過關卡後成就非凡。',
        summary: '高山生乾天，氣勢磅礴，創業者必具大志向，克服三關後從勝利走向勝利。'
      },
      '4-4': {
        title: '卯卯卦（第五十七卦）',
        source: '蘇方行《一百六十九卦》原書第28頁校核',
        poem: '此卦說來都是雷，二木成林有權威。作為兄弟很團結，雖說任性治家人。二木本身都為陽，要問婚姻不相當。招財招兵都有利，開山煉金有傷亡。',
        plainExplain: '兩棵大樹長成一片森林，代表同儕兄弟非常團結、很有影響力，適合帶團隊、招兵買馬。但缺點是兩個都是陽剛性子，對家人容易有點任性霸道，在感情上缺乏溫柔緩衝；而且「木怕金」，往正西方或做金屬硬碰硬的事容易受傷吃虧。',
        actionTips: '求財與發展優先往正北方（水生木），少往正西方硬闖；對家人伴侶多點溫柔耐心。',
        summary: '二木成林具權威與兄弟團結之象，往北方求財大吉，避開正西金位衝突。'
      },
      '4-5': {
        title: '卯辰卦（第五十八卦）',
        source: '蘇方行《一百六十九卦》原書第28頁校核',
        poem: '四五陰陽本相合，陰陽正配平等婚。上為陽來下為陰，女強男隨過終生。兩者團結如一人，代代相傳出不盡。',
        plainExplain: '長男（4）配長女（5），是最標準的陰陽互補良緣！男方坦率大度、不計較小節，女方精明有條理、會當家理財，兩個人一個唱紅臉、一個管大局，攜手同心就能過上一輩子的好日子。',
        actionTips: '感情與合作中尊重精明細心的一方主導細節，雙方團結一致就能累積長遠家業。',
        summary: '長男配長女，陰陽正配平等良緣，女方精明能幹當家，代代興旺。'
      },
      '4-6': {
        title: '卯巳卦（第五十九卦）',
        source: '蘇方行《一百六十九卦》原書第28頁校核',
        poem: '正男扶助外火明，明裡相隨暗有情。內火莫令屋中燥，清熱除煩百事寧。',
        plainExplain: '正直的陽木（4）去生旺亮眼的外火（6），在感情上代表男方特別寵讓女方，表面上是男方遷就、私底下女方心裡也很在乎對方。生活上唯一要注意的是「內熱上火」，居家東方與南方別堆太多發熱雜物。',
        actionTips: '感情相處溫馨和睦，但事業升遷別太佛系要主動爭取；飲食清淡降火，保持居家通風。',
        summary: '正派男支持多才女，夫妻明裡男對女好、暗裡女對男好；病理注意內熱上火，遇生合外應必成。'
      },
      '4-7': {
        title: '卯午卦（第六十卦）',
        source: '蘇方行《一百六十九卦》原書第29頁校核',
        poem: '木火通明陰陽合，男追女愛喜氣多。事業名聲漸顯露，順風順水唱凱歌。',
        plainExplain: '乾燥的好木頭點燃明亮的火（木火通明），既有熱情又有智慧！在感情上代表男方主動追求、女方也欣然點頭，是五大「好夫妻密碼」之一；在事業上代表你的才華與名聲開始被大眾看見，順風順水。',
        actionTips: '非常適合告白、談戀愛、發表作品或拓展個人品牌，抓住這股順勢全力展現自己。',
        summary: '陽木生陰火，主男性主動追求且雙方情投意合，為五大好夫妻密碼之一，事業名望雙收。'
      },
      '4-8': {
        title: '卯未卦（第六十一卦）',
        source: '蘇方行《一百六十九卦》原書第29頁校核',
        poem: '大樹根深吸地膏，木土相克兩見傷。若問姻緣防離別，正南離火解災殃。',
        plainExplain: '就像一棵大樹把平地的養分全吸乾了（木克土），造成彼此消耗、兩敗俱傷。問感情容易因現實壓力或誰也不讓誰而疏離；問身體則是肝氣犯胃、容易胃脹消化差。化解秘訣就在最後一句：「正南離火解災殃」——用熱情溝通、暖色系或火氣（木生火→火生土）來當潤滑劑！',
        actionTips: '臥室西南角切忌擺放大型盆栽或木質雜物；感情遇到僵持別冷戰，主動找第三方或暖心互動破冰。',
        summary: '陽木克陰土，主壓制夫妻宮與脾胃消化，亦易有現實拉鋸與分離之象；須借火氣通關化解，西南角忌栽花木。'
      },
      '4-9': {
        title: '卯申卦（第六十二卦）',
        source: '蘇方行《一百六十九卦》原書第30頁校核',
        poem: '陰陽相克陰受傷，外出婦女不回鄉。要問何時能團圓，年月正南出太陽。',
        plainExplain: '表面看起來一陰一陽好像很配，其實個性誰也管不住誰，吵起來反而讓女方（或承壓方）受委屈、想逃離現場。想化解矛盾重歸於好，要等「太陽出來」——也就是火氣旺的時候（農曆四、五、六、七月）或靠溫暖誠懇的溝通來融冰。',
        actionTips: '少用指責口氣溝通，給彼此冷靜空間；日常留意咽喉、食道保養與行車前視障物。',
        summary: '木土相克兩傷，婚姻與合作易有波折，須借正南火氣（4、5、6、7年月）通關化解。'
      },
      '4-10': {
        title: '卯酉卦（第六十三卦）',
        source: '蘇方行《一百六十九卦》原書第30頁校核',
        poem: '各自為正動槍刀，內部混戰互不饒。誰占此卦都不好，三思謹慎稱英豪。',
        plainExplain: '正東（4木）和正西（10金）都是「四正」強勢方位，誰都覺得自己有理，撞在一起就像拿刀砍樹、正面硬碰硬！這時候衝動只會兩敗俱傷，唯有先停下來冷靜三思、避免爭強好勝，才是真正的聰明人。',
        actionTips: '切忌與同事或伴侶爭一時口舌之快；開車經過東西向十字路口務必減速慢行；可用水氣（正北、藍色）通關緩和。',
        summary: '正東克正西六沖動卦，主內部競爭激烈、交通安全須防東西相撞，逢生合外應方可轉吉。'
      },
      '4-11': {
        title: '卯戌卦（第六十四卦）',
        source: '蘇方行《一百六十九卦》原書第30-31頁校核',
        poem: '二陽相克有一傷，槍刀武器手中藏。辦事嚴密把身藏，不防定要受傷害。',
        plainExplain: '下面的強金（11）往上克大木（4），屬於「下面有人暗中較勁」的格局。你很有上進心、想賺錢做事，但身邊容易有小人眼紅或暗藏合約風險，詩訣提醒你「凡事留一手、保護好自己」，才不會吃悶虧。',
        actionTips: '合約與財務往來務必白紙黑字、嚴密把關；外出防碰撞外傷，做事低調少露鋒芒。',
        summary: '下金克上木，有上進心但須防小人暗算與外傷，凡事周密謹慎可保平安。'
      },
      '4-12': {
        title: '卯亥卦（第六十五卦）',
        source: '蘇方行《一百六十九卦》原書第31頁校核',
        poem: '二陽同居不相當，一個年青一壽長。兩人一時關係好，長久裂變一人傷。內部相爭兩樣事，爭的錢財和女郎。',
        plainExplain: '雖然水能生木、一開始氣氛很好，但因為兩個都是強勢陽數，時間久了容易為了「利益分配（錢財）」或「感情立場」翻臉拆夥。做生意眼光遠大有機會，但合夥規矩一定要先講清楚。',
        actionTips: '合夥做生意「先小人後君子」，帳目分明才能走長遠；職場雖眼前略卡，但很快有晉升轉機。',
        summary: '水生木看似順遂，但二陽同居暗藏裂變，事業想得大有發展，情感與合夥須重長遠穩定。'
      },
      '5-0': {
        title: '辰零卦（第六十六卦）',
        source: '蘇方行《一百六十九卦》原書第31頁校核',
        poem: '草木得氧萬象新，久病逢春復精神。當官清廉商賈旺，生合外應大功成。',
        plainExplain: '花草樹木呼吸到新鮮氧氣，萬物復甦、一片欣欣向榮！這代表過去的不順或身體疲勞正在慢慢好轉，新計畫也迎來好開端。不管上班或做生意，只要腳踏實地、順勢推進，都能財源漸旺。',
        actionTips: '非常適合啟動新項目、休養生息或拓展客源，保持正派清廉的口碑最能招財。',
        summary: '陰木配氧氣屬生合吉卦，代表新生事物誕生與久病復原，從政清正、經商財源豐富。'
      },
      '5-2': {
        title: '辰丑卦（第六十八卦）',
        source: '蘇方行《一百六十九卦》原書第33頁校核',
        poem: '風流人士遍人間，上至天仙下至凡。前身生合主辛苦，橫創財富享受難。',
        plainExplain: '「5」是才華花草、「2」是活水，組合出極具魅力與才華的「風流才子」氣質！不過詩訣提醒：你很會憑創意和奔波賺錢，但前期過程較辛苦，容易忙著打江山卻忘了好好享受生活；而且處事切忌太硬太剛，「以柔克剛」才能把幸福留住。',
        actionTips: '發揮文藝、溝通與創意長才；與夥伴統一意見別各行其是，賺錢之餘也要懂得放鬆享福。',
        summary: '水生陰木，先有曲折後創財富，屬好卦但不能剛、柔者方有大發展，亦為風流才子好夫妻組。'
      },
      '5-3': {
        title: '辰寅卦（第六十九卦）',
        source: '蘇方行《一百六十九卦》原書第33頁校核',
        poem: '三五陰陽犯山風，陰盛陽衰傷少男。下被上克有天災，女占此數犯重婚，男占此數主命短。',
        plainExplain: '大風刮過高山（5木克3土），屬於「八絕」硬碰硬的強壓結構。白話來說，代表容易遇到突發的外部風波，感情上女方強勢、男方壓力極大；做生意或外出要注意安全，不能只顧賺錢不顧風險。',
        actionTips: '避開大風天與高處危險作業；感情中多給彼此退讓空間，多用暖色（火通關：木生火、火生土）化解對立。',
        summary: '陰木克陽土八絕卦，須防大風與高處作業安全，感情上女強男弱，借火通關轉吉。'
      },
      '5-4': {
        title: '辰卯卦（第七十卦）',
        source: '蘇方行《一百六十九卦》原書第33-34頁校核',
        poem: '陰陽同居世道和，頂天立地抗風波。陰上陽下天地復，女人當家男人聽。',
        plainExplain: '兩棵樹攜手並肩扛風雨，是非常和諧的「女主內外主導、男全力配合」的平等好關係！雙方都是有能力的人才，在一起既能抗住人生風波，又能把家業和事業越做越旺，問婚姻主白頭到老。',
        actionTips: '夫妻或搭檔互信分工、不必計較誰主導；調養身體或拓展事業優先往北方（水生木）走，少往西方。',
        summary: '陰木在陽木上，夫婦正配白頭到老，雙方皆為棟樑之才，事業五穀豐登。'
      },
      '5-5': {
        title: '辰辰卦（第七十一卦）',
        source: '蘇方行原書第34頁＋張光輝講義第056頁校核',
        poem: '二陰同聚犯重風，二個長女一天生。聰明過人是人才，能成戰場女英雄。一生風波有種種，要問經商事如何？很賠很發不穩定。',
        plainExplain: '兩股風疊加在一起成了龍捲風！意思是你的頭腦極聰明、有才華又有魄力，絕對是塊好料；但缺點是人生起伏像坐雲霄飛車，做生意容易「大賺也容易大賠」，感情也偏向一起吃苦打拼的患難模式。',
        actionTips: '做生意或投資務必嚴設停損點、忌一把梭哈；心浮氣躁時先慢下來，把風浪變成長線複利。',
        summary: '雙風重疊，才華橫溢、性格剛強，一生風波起伏較大，經商宜穩健風控。'
      },
      '6-2': {
        title: '巳丑卦（第八十一卦）',
        source: '蘇方行《一百六十九卦》原書第40頁校核',
        poem: '強火動水兩力狂，流男風女離爹娘。兩人作事都盲目，形成殘殺一命亡。',
        plainExplain: '烈火（6）遇急水（2），水火不容又都衝動盲目，屬於典型的「桃花劫／情緒衝動卦」。白話警示：感情裡千萬別被一時的激情沖昏頭，若彼此只顧宣洩情緒、不理後果，很容易由愛生恨、惹出大麻煩。',
        actionTips: '面對爛桃花或衝動感情務必保持理智煞車；生活上留意飲食安全與情緒舒壓，用綠色（木通關）平緩水火衝突。',
        summary: '水火八絕標準風流凶卦，主感情盲目衝動、易生糾葛與藥物安全隱患，遇生合外應方可轉吉。'
      },
      '6-3': {
        title: '巳寅卦（第八十二卦）',
        source: '蘇方行《一百六十九卦》原書第40頁校核',
        poem: '上有火來下有山，生而反克不團圓。各自為政互不服，將帥不合都作難。有時能成人上人，也能要飯把棍掂。',
        plainExplain: '雖然火能生土，但烈火烤在光禿禿的大山上（6與3犯八絕），反而把土烤焦了，叫「看似相生、實則反克」！你口才好、本事高，能風光一時成為人上人，但也容易因為錢來得快花得更快、或團隊上下不合而陷入大起大落。',
        actionTips: '賺到錢一定要立刻存下一部分鎖死，切忌闊氣揮霍；與領導或伴侶別互相較勁，先求人和再求財。',
        summary: '火旺土焦、生而反克（八絕），主才幹出眾但收支不穩、夫妻或上下級易各自為政，須防揮霍。'
      },
      '6-6': {
        title: '巳巳卦（第八十五卦）',
        source: '張光輝《講義》第057頁校核',
        poem: '二六多變事不同，火無原神孤零丁。遇事目前要忍耐，單等柴來借東風。多智多謀是天生，火旺說明名聲好，四五之年運亨通。誰占此卦基礎好，豬年六臘防生病。',
        plainExplain: '兩個「6」代表聰明靈活、反應極快、天生足智多謀且名聲不錯；但因為少了木頭當柴火（缺元神），好比滿腔熱血卻還缺一把東風。這首詩給了你最實在的建議：「現在先沉住氣累積」，等遇到兔年（4）、龍年（5）柴火一到，運勢就會大爆發！',
        actionTips: '別因為一時疑心重或想太多而內耗；逢豬年（12）及農曆六月、臘月多留意休息與血壓腸胃保養。',
        summary: '雙火多變，足智多謀、名聲響亮，缺木元神須耐得住前期積累，逢兔龍年（4、5）運勢亨通，豬年六臘防生病。'
      },
      '6-7': {
        title: '巳午卦（第八十六卦）',
        source: '蘇方行原書體例校核',
        poem: '外火內火兩相映，名揚四海有聲威。雖然光彩照人眼，全憑木土作根基。',
        plainExplain: '外火（6）遇內火（7），雙火相映照，就像舞台上的聚光燈——你待人熱情、反應機靈、非常愛面子也容易贏得好名聲。但火氣太旺的缺點是「花錢爽快留不住、脾氣來得急」，必須要有「木（貴人與專業底氣）」和「土（理財財庫）」撐住，才不會只是表面風光。',
        actionTips: '發揮社交魅力與口碑優勢，同時建立強制儲蓄習慣；心急上火時先深呼吸，別在情緒高點做決定。',
        summary: '少紅外火與老紅內火比和，主為人熱情有聲望、社交應變力強；因兩火同聚易燥、花錢大方，須借土庫聚財、木星生扶。'
      },
      '6-8': {
        title: '巳未卦（第八十七卦）',
        source: '蘇方行《一百六十九卦》原書第43頁校核',
        poem: '上火下土二陰陽，上明下暗不相當。名高一時為僥幸，下剩陰土主創傷。看著相生不相生，力偏一頭不平衡。何人占了這一卦，名高一時忙個空。',
        plainExplain: '火在上面燃燒、土在下面承接，就像放煙火一樣——上面看起來很燦爛（名氣響亮、人前風光），但下面其實承受著不小的消耗（出力不討好、白忙一場）。在身體上，火往上沖容易引起胃火上升、頭痛或牙齦腫痛。',
        actionTips: '工作上別只圖虛名或替人做嫁衣，要談清楚實質回報；少吃辛辣熬夜，留意胃火、牙痛與偏頭痛。',
        summary: '火在上土在下，屬生下卦（放花象），易胃火上升、頭疼牙疼；當官名高實效低、經商有一時好運，遇外應生合方有大動力。'
      },
      '6-9': {
        title: '巳申卦（第八十八卦）',
        source: '蘇方行《一百六十九卦》原書第43頁校核',
        poem: '日在當頭亮堂堂，土厚大地新景象。唯有豐年萬家富，國強民富好時光。雖說景好人擔心，內有矛盾不穩定。',
        plainExplain: '就像太陽正照在厚實的大地上，代表大環境政策好、辦事有長輩和貴人一路開綠燈，事業和收入都能迎來豐收！唯一要小心的是詩尾提醒：表面一片大好時，別忽略內部潛藏的小矛盾（後天12-3暗克），提早溝通就能長久穩當。',
        actionTips: '順著大勢與政策紅利全力衝刺，但與合夥人或家人的帳目、分工要在順境時先談妥。',
        summary: '太陽照耀大地，辦事得天時與長輩政策貴人相助，事業蒸蒸日上，惟須防內部矛盾波動。'
      },
      '7-7': {
        title: '午午卦（第九十九卦）',
        source: '蘇方行原書第49頁＋張光輝講義第056頁校核',
        poem: '二馬同聚主性高，東方東南稱英豪。西南東北主定居，唯去北方苦寒熬。二火代表名聲好，都是千年一同胞。酒精汽油你莫管，火旺要防火來燒。火旺性情必然急，過事放鬆莫心焦。男人占數犯重婚，女人占數犯孤單。',
        plainExplain: '兩個烈火「7」聚在一起，你天生靈性高、通情達理、名聲好，去東方和東南方打拼最能出頭，西南或東北適合安家定居；但千萬別去正北方（水克火），去了容易吃苦受委屈。詩訣給了三個超接地氣的提醒：① 遠離酒精、汽油等易燃物與高危用電；② 脾氣一定會偏急，遇事要刻意提醒自己放鬆別心焦；③ 感情上容易因太獨立或太急躁而晚婚、分合多，放軟身段才能長久。',
        actionTips: '拓展事業往東／東南、置業定居看西南／東北、避正北；戒急戒躁、規律睡眠降心火，感情多傾聽少硬碰。',
        summary: '雙內火相聚，明智通情達理、靈性高、名聲好，利往東方東南發展；去北方受水克寒苦，火旺性急須放鬆莫心焦。'
      },
      '7-8': {
        title: '午未卦（第一百卦）',
        source: '蘇方行《一百六十九卦》原書第49頁校核',
        poem: '上火下土緊相生，誰占此卦誰興隆。有如久旱逢甘雨，插香亦能遇近知。洞房花燭夜時好，苦讀金榜題名時。雖有運氣好轉折，還需個人再努力。',
        plainExplain: '這是一首超級振奮人心的大吉好詩！上面的暖火緊緊生旺下面的沃土，就像「久旱逢甘雨、他鄉遇故知、洞房花燭夜、金榜題名時」人生四大喜事齊聚！不管你之前受了什麼委屈或遇到瓶頸，貴人與好運轉折就要來了。但最後一句非常中肯：「好運來了，自己還是要繼續努力，才能把果實穩穩接住！」',
        actionTips: '把握這個黃金順勢期，積極推進考試、升遷、經商合作或談婚論嫁，切忌因為運氣好就鬆懈。',
        summary: '火生陰土大吉生合卦，如久旱逢甘雨，貴人來臨、有冤得伸、經商得貴助、事業興隆、家庭和諧，仍需個人持續努力。'
      },
      '7-11': {
        title: '午戌卦（第一百零三卦）',
        source: '蘇方行原書體例校核',
        poem: '內火克金犯絕星，破財急躁防三焦。正南之賬不好收，黃土通關轉平順。',
        plainExplain: '烈火（7）直接去克剛硬的金屬（11），屬於八絕相克。翻成白話就是：容易因為脾氣急躁而與上級或男方硬碰硬，而且花錢開支大、借出去的錢（特別是正南方往來的帳款）很難收回。想化解很簡單：用「黃土（8、9）」當緩衝，也就是多點耐心穩重，或找穩健的中間人協調。',
        actionTips: '嚴控非必要支出、絕不輕易借錢給南方對象；留意頸椎、頭神經與血壓上火，穿搭可多用大地黃色系通關。',
        summary: '離火克乾金八絕動卦，性格易急躁、開支破財偏大（多應在6、7月或11月），正南之賬不好收，用黃土（8、9）通關轉順。'
      },
      '7-12': {
        title: '午亥卦（第一百零四卦）',
        source: '蘇方行《一百六十九卦》原書第52頁校核',
        poem: '陰陽裂變反無窮，驚心動魄此卦中。官遇此卦心害怕，民遇此卦主膽驚。交通遇著這一卦，車傷人亡一場空。',
        plainExplain: '天上的大雨（12）狠狠澆在電火（7）上，水火劇烈碰撞（八絕）。這代表人生或這段時期經歷的波折比常人大、起伏驚心動魄，特別要注意「交通出行」與「用電、酒水、藥物安全」，千萬不要心存僥倖。',
        actionTips: '出行駕車放慢速度、絕不酒駕或疲勞駕駛；居家檢查漏水漏電，遇到突發衝突以退為進，多用綠色（木）通關。',
        summary: '水火八絕裂變卦，一生經歷不平凡、幾起幾落，出行與水火用電、藥物安全須加倍謹慎。'
      },
      '8-0': {
        title: '未零卦（第一百零五卦）',
        source: '蘇方行《一百六十九卦》原書第52頁校核',
        poem: '陰壓陽生力不容，事臨此卦變化中。目下只有多忍耐，時期已到大事成。為人作事別小看，大小事物不離零。',
        plainExplain: '土層下面正暗暗孕育著強大的新生力量！現在你可能會覺得被壓著、暫時施展不開，但其實事情正在悄悄往好的方向轉變。詩訣告訴你最關鍵的心法：「眼前只需要多忍耐、把小事做紮實，時間一到，大事自然水到渠成！」',
        actionTips: '低調蓄勢期，不要因為眼前進展慢就急躁放棄，把基本功練好就是為成功鋪路。',
        summary: '陰土蓄養陽氣，眼前宜低調忍耐積蓄實力，時機一到必能成就大事。'
      },
      '8-1': {
        title: '未子卦（第一百零六卦）',
        source: '蘇方行《一百六十九卦》原書第52頁校核',
        poem: '土壓靜水暗相煎，外實內虛心不寬。幼年多驚常覺累，金氣通關始得安。',
        plainExplain: '平地土（8）蓋在靜水（1）上（陰克陽犯八絕），好比心裡老是壓著一塊石頭，表面上看起來沒事，私底下壓力很大、常常覺得出力不討好，容易胡思亂想或缺乏安全感；在家庭中則是女方說話較具主導權。',
        actionTips: '別把所有壓力悶在心裡，定期做健檢留意心腦供血與睡眠；多往正西、西北（金通關）散心或找貴人傾訴。',
        summary: '土克靜水八絕卦，常感壓力、出力不落好，男占易怕老婆，女占注意婦科安胎；借金氣通關可解。'
      },
      '8-7': {
        title: '未午卦（第一百一十二卦）',
        source: '八字神數數理推演詩訣',
        poem: '下火溫土暖坤宮，厚德載物庫藏豐。中晚交運得貴助，家業興旺福澤隆。',
        plainExplain: '下面的暖火（7）源源不絕地溫暖上面的土地財庫（8），這叫「有根有底、越老越值錢」！前面默默累積的人品與實力，到了中晚年（特別是交入日柱大運後）都會轉化成實實在在的貴人幫助與豐厚家底。',
        actionTips: '屬於大器晚成、厚積薄發的福氣格局；保持厚道人品，中年後大膽承擔核心責任與資產配置。',
        summary: '離火在下方溫煦坤土，屬於「向內得生、有財有根」之大吉結構，主中晚年貴人扶持、資源匯聚、家業興旺。'
      },
      '8-8': {
        title: '未未卦（第一百一十三卦）',
        source: '張光輝《講義》第056頁校核',
        poem: '二八重疊犯純陰，事臨此卦不由人。有坑有井有河在，還有水閘如森林。當官人占這一卦，坎坷不平犯重婚。生辰占了這一卦，經常夢見死的人。小孩若逢兩個八，切記莫把坑井臨。',
        plainExplain: '兩個純陰土「8」疊在一起，就像地勢低窪潮濕的地方，包容力雖強，但個性容易猶豫觀望、想太多、覺得很多事身不由己，甚至晚上容易做怪夢、睡不安穩。詩訣也特別叮囑：居家與外出要遠離水坑、深井、潮濕陰暗的地方。',
        actionTips: '多曬太陽、多和陽光開朗的朋友來往，打破「凡事觀望」的被動慣性；居家保持乾燥明亮、溫暖舒適。',
        summary: '雙土純陰，包容力強但行事易猶豫觀望、多夢怕冷，居家與出行避開低窪水坑與陰暗潮濕處。'
      },
      '8-10': {
        title: '未酉卦（第一百一十五卦）',
        source: '蘇方行《一百六十九卦》原書第58頁校核',
        poem: '不圖高官不圖名，單求平安一家庭。自己勞累不怕苦，不講吃穿兒女重。初年酸辣苦甜有，八十生命有大功。',
        plainExplain: '土裡生金，是非常實在的「隱形富豪／顧家好命」詩！你不愛出風頭、平時吃穿樸實低調，外表看不出很有錢，其實家底厚實、肚子裡很有才華。雖然早年嘗過酸甜苦辣、自己也比較操勞，但越到後面越富足，家庭平安、子孫賢孝。',
        actionTips: '保持低調務實的作風最聚財，適合做實業、專業技術或穩健理財，把重心放在家庭與長期累積。',
        summary: '陰土生陰金大吉生合卦，外表樸實低調、內藏才華與厚實家底，經商致富、子孫賢孝。'
      },
      '8-11': {
        title: '未戌卦（第一百一十六卦）',
        source: '蘇方行《一百六十九卦》原書第58頁校核',
        poem: '陰土生金招外財，相生有情貴人來。若問婚姻與合夥，誠心共濟福門開。',
        plainExplain: '平地土（8）生出陽剛之金（11），這既是「開庫招外財、貴人來敲門」的好卦，也是五大「好夫妻密碼」之一！代表你在事業合夥與正緣感情上很有吸引力。不過原書也提醒：此卦帶暗桃花魅力且討債較難，遇到對的人要專一、借錢要謹慎。',
        actionTips: '非常利於自由戀愛開花結果與跨界合作生財；惟切忌感情分心、避免輕易借錢給別人。',
        summary: '坤土生乾金，招外財與事業晉升之象，亦為五大好夫妻組合之一，主感情吸引與合作雙贏；原書亦提醒防不當情緣與借款難追。'
      },
      '8-12': {
        title: '未亥卦（第一百一十七卦）',
        source: '蘇方行《一百六十九卦》原書第58-59頁校核',
        poem: '上土下水兩犯克，陰陽殘殺在其中。中毒喝藥水淹死，翻車凶害在卦中。千萬重視家庭事，一旦發生眾人驚。',
        plainExplain: '土壓在水上，彼此激烈對抗。白話提醒兩大重點：① 家庭內部容易有深層矛盾（外表平靜、內裡暗潮洶湧），一定要重視溝通、千萬別冷處理到不可收拾；② 出行開車避開積水坑洞，留意腎臟泌尿保養與用藥飲食安全。',
        actionTips: '家裡有心結要及早溫和化解；雨天行車與涉水活動務必小心，多用金屬色／正西方通關化解土水相克。',
        summary: '土水相克，須防涉水行車安全、泌尿腎經保養、用藥安全及家庭內部溝通矛盾。'
      },
      '9-0': {
        title: '申零卦（第一百一十八卦）',
        source: '蘇方行《一百六十九卦》原書第59頁校核',
        poem: '黃土在上氣污染，風卷土沙在空間。卦景代表事裂變，分卦轉折急轉彎。人逢此景要忍耐，風過塵息露青天。',
        plainExplain: '就像沙塵暴刮過天空，代表你正處在「舊局淘汰、新局誕生」的急轉彎時刻！這段時間難免覺得混亂、看不清方向、有點喘不過氣，但詩的最後一句給你滿滿的定心丸：「只要沉著忍耐，等風沙停了，藍天就會露出來！」',
        actionTips: '轉型過渡期忌衝動跳船，先看清局勢、穩住現金流與心態，風波過後就是新機會。',
        summary: '新舊交替、歷史轉折之卦，面對環境變動須沉著忍耐，風波過後自見青天。'
      },
      '9-1': {
        title: '申子卦（第一百一十九卦）',
        source: '張光輝《講義》第055頁校核',
        poem: '九一之卦犯八絕，食道血管肌萎縮。女占此數克丈夫，男子占卦怕老婆。陽宅一定傷老二，上有壓力苦難說。生意經常會賠本，心臟受壓難供血。',
        plainExplain: '厚重的丘陵土（9）壓住靜水（1），屬於八絕強壓結構。白話來說就是「上面壓力很大、有苦說不出」：工作或做生意容易承擔過重壓力甚至墊資賠本；在感情裡男方常處於讓步受壓的一方；身體上要特別保護心血管供血與食道脾胃。',
        actionTips: '做生意忌高風險墊資，凡事量力而為；定期檢查心血管與腸胃，善用正西／西北金氣（土生金、金生水）卸掉重壓。',
        summary: '陰土克陽水八絕卦，主工作與精神壓力較大、經商易耗損，須留意心血管供血與食道脾胃保養。'
      },
      '9-3': {
        title: '申寅卦（第一百二十一卦）',
        source: '蘇方行《一百六十九卦》原書第61頁校核',
        poem: '九三陰陽犯六沖，性剛好勝不服窮。一生命運多坎坷，人生事業路不平。身上經常受外傷，能為國家立戰功。遇到殘事有忍性。',
        plainExplain: '兩個大土正面六沖，代表你骨子裡非常要強、有膽識、絕不甘心認輸！但因為性子太剛、愛硬扛，一生波折比別人多，而且跟別人合夥容易因為用人不當出後遺症；好在你的抗壓與忍耐力極強，能打硬仗立大功。',
        actionTips: '適合獨立專業或單純股權結構，忌多人複雜合夥；夫妻多保留各自空間，運動與外出防跌打外傷。',
        summary: '雙土六沖，有智慧膽識但一生起伏較大，合夥宜謹慎，防外傷與環境變遷。'
      },
      '9-4': {
        title: '申卯卦（第一百二十二卦）',
        source: '蘇方行《一百六十九卦》原書第61頁校核',
        poem: '下木克土志抗上，升職早當家業忙。惟防夫妻生口角，火土通關保吉祥。',
        plainExplain: '大樹根扎進土丘（4木克9土），屬於「下克上」結構。在職場上，代表你不盲從權威、很有上進心，反而容易提早獨當一面、獲得上位機會；但在家庭裡，容易與長輩或伴侶意見不合起衝突。',
        actionTips: '職場上保持專業魄力，但對長輩與伴侶多一份柔軟體貼；身體上留意血壓、心肌與食道保養。',
        summary: '陽木克陰土，性格抗上但利於早當家與職位上升，惟家庭與夫妻易生矛盾，須借火氣通關。'
      },
      '10-7': {
        title: '酉午卦（第一百三十八卦）',
        source: '蘇方行《一百六十九卦》原書第71頁校核',
        poem: '陰火克金辦事凶，中電爆炸在卦中。一方強勝一方弱，強小弱大內反攻。就怕三數犯重疊，萬貫家業響一聲。',
        plainExplain: '內火（7）從下方燒熔陰金（10），代表性格容易急躁發火、一言不合就得罪人；做生意時特別要防「用人不當、財務被內部人掏空」；生活上則要格外留意用電安全、牙齒咽喉與行車防撞。',
        actionTips: '管帳用人要建立審核制度，切忌全權放任；遇事把火氣壓下來，用大地黃色（土通關）穩住氣場。',
        summary: '火克金之象，性格易急躁、防用人或財務破耗與用電交通風險，須以黃土（8、9）通關化解。'
      },
      '10-8': {
        title: '酉未卦（第一百三十九卦）',
        source: '蘇方行《一百六十九卦》原書第71頁校核',
        poem: '陰土生金主旺財，事業旺盛女方來。錢財豐富事業大，有謀有智創出來。',
        plainExplain: '「沙裡淘金、土裡生金」的超級旺財好卦！代表你靠智慧與謀略能把事業越做越大，而且特別容易得到女性貴人、合作夥伴或靠山的提攜；上班步步高升、經商年年興旺、求人辦事也容易見到關鍵人物，家庭亦團結和睦。',
        actionTips: '大膽發揮你的商業謀略，多與務實能幹的夥伴合作，這是非常穩健的聚財發達格局。',
        summary: '沙裡淘金、土裡生金大吉卦，當官步步高升、經商年年興旺、求人能見、家庭團結。'
      },
      '10-10': {
        title: '酉酉卦（第一百四十一卦）',
        source: '張光輝《講義》第055頁校核',
        poem: '二陰同居是一家，金銀財寶不離家。占卦一生不缺財，更喜平時愛說話。職業最好是金融，家中應有車兩部。若要開車選路線，東北西南最安全。',
        plainExplain: '兩個代表錢財與口才的「10」聚在一起，天生就是「靠嘴吃飯、一生不缺錢花」的格局！你很會聊天、表達能力強、人緣好，非常適合金融、財務、顧問、銷售或演說類工作；連開車最平安的方向詩裡都幫你寫好了——東北和西南方最順！',
        actionTips: '多靠專業溝通與理財頭腦變現；因為異性與朋友緣都很旺，感情上保持清晰界線最幸福。',
        summary: '雙金並立，口才極佳、一生不缺財源，適合金融財務與專業演說領域，出行東北西南最安全。'
      },
      '10-12': {
        title: '酉亥卦（第一百四十三卦）',
        source: '蘇方行《一百六十九卦》原書第74頁校核',
        poem: '水得金生有根源，為人作事有靠山。誰占此卦誰興旺，當官愛民父母官。長江黃河數千載，它的根源昆侖山。',
        plainExplain: '就像長江黃河源於崑崙山一樣，源頭活水不斷！「10」金生「12」水，代表你做事有厚實的靠山與長輩資源，人品端正、懂得照顧身邊人，因此越做越興旺、福澤綿長。',
        actionTips: '善用長輩與平台靠山，踏實建立長遠口碑，這是一條可以走得很遠的康莊大道。',
        summary: '陰金生陽水，源遠流長、辦事有靠山，仕途與事業皆得貴人提攜興旺。'
      },
      '11-0': {
        title: '戌零卦（第一百四十四卦）',
        source: '蘇方行《一百六十九卦》原書第74頁校核',
        poem: '陽金生零為起點，好比建國第一天。雖說眼下物質少，大膽前進有靠山。不久天地要改變，國富民強在眼前。',
        plainExplain: '這是一首充滿希望的「創業起點詩」！雖然你現在手上的資源看起來還不多，但不要怕，就像建國第一天一樣朝氣蓬勃——你背後有靠山、前景極好，只要大膽跨出第一步、踏實去幹，很快就會迎來翻天覆地的好轉機！',
        actionTips: '別等萬事俱備才動手，現在就是最好的起跑點；善待並重用身邊一起打拼的夥伴。',
        summary: '朝氣蓬勃、蒸蒸日上之起點卦，勇於開拓必能建立厚實基業。'
      },
      '11-1': {
        title: '戌子卦（第一百四十五卦）',
        source: '蘇方行《一百六十九卦》原書第74頁校核',
        poem: '金生麗水風調順，光明磊落得民心。父慈子孝家業旺，財源廣進福滿門。',
        plainExplain: '陽金（11）生陽水（1），風調雨順、光明磊落！代表你做人實在、不耍陰招，因此上下都很信任你——上面有領導挺你，下面有團隊和客戶支持你，家庭關係也溫暖和樂，是事業財富雙豐收的好象。',
        actionTips: '繼續堅持公開透明、言出必行的風格，非常適合帶團隊或經營長期信任型業務。',
        summary: '陽金生陽水生合吉卦，辦事光明磊落、風調雨順，得上級與群眾雙重支持。'
      },
      '11-5': {
        title: '戌辰卦（第一百四十九卦）',
        source: '蘇方行原書體例校核',
        poem: '陽金克木犯六沖，五官頭頸防勞損。外出辦事多風波，以柔克剛轉從容。',
        plainExplain: '硬金屬（11）撞上柔軟花木（5），正面六沖。白話來說，外出辦事容易碰到臨時風波或強硬對手，千萬不要跟對方硬碰硬；身體上因為金木相戰，容易出現頭頸緊繃、眼鼻上火或下肢坐骨勞損。',
        actionTips: '遇到衝突先放軟姿態、用溝通與水氣（藍色、北方）化解；久坐上班族多伸展肩頸與腰腿。',
        summary: '陽金克陰木六沖動卦，主外出多風波、頭頸眼鼻及坐骨下肢易勞損，行事忌硬碰硬。'
      },
      '11-11': {
        title: '戌戌卦（第一百五十五卦）',
        source: '張光輝《講義》第057頁校核（原講義印作150卦，依169序為155卦）',
        poem: '二金相連主性剛，人占此卦主財旺。過剛易折是古訓，剛中添柔最吉祥。說話壓眾是人頭，家存萬貫不要喜，防備晚年受淒涼。如果不改剛強性，破財多災巳午方。',
        plainExplain: '兩個陽金「11」並排，氣場超級強大！你天生有領袖威嚴、說話有份量、賺錢能力強（有車有房有存款）。但詩訣說得非常透徹：「過剛易折」——如果因為有本事就太強硬、不肯低頭，不但容易傷到身邊最親近的人，到了蛇馬年或正南方（火克金）還會破財吃虧。學會「剛中帶柔」，就能富貴又圓滿！',
        actionTips: '有威嚴是天賦，對家人伴侶多展現溫柔與肯定；逢蛇馬年（6、7）或往南方投資要特別保守。',
        summary: '雙乾金並立，威嚴剛毅、財旺有車房，處事若能剛中帶柔則一生吉祥安穩，忌正南火位衝突。'
      },
      '11-12': {
        title: '戌亥卦（第一百五十六卦）',
        source: '蘇方行《一百六十九卦》原書校核',
        poem: '水被金生上生下，二陽共同創天下。走東闖西都有利，南北不合受驚嚇。',
        plainExplain: '金生天水，兩股陽剛力量聯手打天下！代表你身邊有好領導與貴人幫襯，而且能力不侷限在單一領域，很有機會從本業跨足發展出多元副業或事業版圖。往東邊、西邊跑業務都順風順水，只有正南、正北要多留心。',
        actionTips: '大膽跨界整合資源，發展方位首選東西線；西北方注意防火源，雨雪天行車減速。',
        summary: '金生天水大吉生合卦，有天醫貴人與好領導相助，能跨足多業，有官有財有勢；走東闖西大吉。'
      },
      '12-0': {
        title: '亥零卦（第一百五十七卦）',
        source: '蘇方行《一百六十九卦》原書校核',
        poem: '天水生零上生下，各種事情兩分化。有水有氣好天機，千萬事情從頭起。',
        plainExplain: '天水（12）滋養萬物起點（0），代表你頭腦特別清醒、思考透徹，正好站在一個「舊事翻篇、新事萌芽」的好時機上。但因為處於分化點，切忌胡亂折騰，順著趨勢穩穩起頭就能抓住天機。',
        actionTips: '適合冷靜復盤與制定新計畫，順勢而為、不逆勢硬闖，自然開創新局。',
        summary: '天水配氧氣為靜卦比合，主頭腦清醒有思考力，為事業萌芽創造極佳條件。'
      },
      '12-1': {
        title: '亥子卦（第一百五十八卦）',
        source: '八字神數數理推演詩訣（依169序校準為158卦）',
        poem: '天水匯聚潤澤深，智慮通達性情真。靜水流深藏大智，順時而動建奇功。',
        plainExplain: '天上的雲雨（12）與地下的靜水（1）同氣匯聚，形容你就是典型的「靜水流深」——表面上沉靜不張揚，其實腦筋靈活、悟性極高、看事情一眼就能看透本質。只要抓準時機出手，往往能一鳴驚人。',
        actionTips: '多發揮策劃、分析與宏觀思考優勢；遇到正西、西北貴人（金生水）順勢借力，避開東南火位硬沖。',
        summary: '天水與靜水比和同氣，主悟性高、腦筋靈活、內心深沉有定力；得正西、西北金氣生扶則事業暢達。'
      },
      '12-12': {
        title: '亥亥卦（第一百六十九卦）',
        source: '張光輝《講義》第058頁校核',
        poem: '天水相連人聰明，誰占此數頭腦清。每逢大事天不好，不是雨雪即霧風。虎羊猴年防災凶，雞狗之歲百福生。能吃小虧不吃大，吃了大虧復仇凶。蛇馬之年易性躁，事業成大敗也大，若去南東犯六沖。',
        plainExplain: '這是 169 卦的壓軸大卦！雙天水代表頭腦超群、格局宏大，有「要麼不做、要做就做大」的氣魄（成大敗也大），平時很能包容小虧，但誰要是踩到底線讓你吃大虧，反擊力道也極強。詩裡連你的流年日曆都寫好了：雞年（10）、狗年（11）百福齊來；虎、羊、猴年（土克水）保守防災；蛇、馬年放平心態防急躁，且少往南東方（6）硬沖。',
        actionTips: '做大事業務必配好風險控管；逢雞狗年全力衝刺，蛇馬年穩住脾氣、虎羊猴年守成最穩。',
        summary: '一百六十九卦終極大卦，雙水智慧超群，雞狗金年百福並生，忌往南東火位沖克。'
      }
    };

    /**
     * ============================================================================
     * 參、附錄資料庫：陽宅忌物死地、八星磁場與生命靈數
     * ============================================================================
     */
    const FENGSHUI_TABOO_DB = {
      1: { dir: '正北（坎一位）', badObj: '土堆、沙石、水泥製品、假山、黃白色重物（土克水）', wrongPlace: '西南（8、9）、東北（3）', deadDir: '西南（8、9）、東北（3）' },
      2: { dir: '北東（小艮二位）', badObj: '土堆、大石頭、水泥製品、黃色雜物（土克水）', wrongPlace: '西南（8、9）、東北（3）', deadDir: '西南（8、9）、東北（3）' },
      3: { dir: '東北（大艮三位）', badObj: '高大樹木、密集盆栽、大魚缸或流水（木克土、土水戰）', wrongPlace: '正東（4）、東南（5）', deadDir: '正東（4）、東南（5）' },
      4: { dir: '正東（震四位）', badObj: '大型金屬鐵器、刀劍銳器、白色重金屬（金克木）', wrongPlace: '正西（10）、西北（11）', deadDir: '正西（10）、西北（11）' },
      5: { dir: '東南（小巽五位）', badObj: '大型金屬器物、狗窩或銳利五金（金克木）', wrongPlace: '正西（10）、西北（11）', deadDir: '正西（10）、西北（11）' },
      6: { dir: '南東（大巽六位）', badObj: '存水、打水井、水壇、排水溝眼直出（水克火，防視力血壓小腸）', wrongPlace: '正北（1）、北東（2）、北西（12）', deadDir: '正北（1）、北東（2）、北西（12）' },
      7: { dir: '正南（離七位）', badObj: '打水井、魚缸、大型飲水機、下水道、栓牛餵豬（防心血失眠焦躁）', wrongPlace: '正北（1）、北東（2）、北西（12）', deadDir: '正北（1）、北東（2）、北西（12）' },
      8: { dir: '南西（小坤八位）', badObj: '栽樹、種花草、木質雜物過多、埋石灰沼氣池、過多紅色電器鍋灶（防木克土傷胃胸與夫妻宮）', wrongPlace: '正東（4）、東南（5）', deadDir: '正東（4）、東南（5）' },
      9: { dir: '西南（大坤九位）', badObj: '高大樹木花草、密集木具（木克土，防咽喉食道與夫妻失和）', wrongPlace: '正東（4）、東南（5）', deadDir: '正東（4）、東南（5）' },
      10: { dir: '正西（兌十位）', badObj: '大火爐、高熱電器、大面積正紅裝飾（火克金，防肺部牙齒與破財）', wrongPlace: '正南（7）、南東（6）', deadDir: '正南（7）、南東（6）' },
      11: { dir: '西北（小乾十一位）', badObj: '高熱火源、大型發熱電器、紅色物品（火克金，防頭神經三焦與破財）', wrongPlace: '正南（7）、南東（6）', deadDir: '正南（7）、南東（6）' },
      12: { dir: '北西（大乾十二位）', badObj: '沙子、石灰、土丘、墳頭、坑井水池、虎貓像畫或黃白色之物（防頭腦神經與事業受阻）', wrongPlace: '水忌往南東（5、6）或西南（8、9）流', deadDir: '東北（2、3）、西南（8、9）' }
    };

    const EIGHT_STARS_MAP = {
      '13':'天醫（第一吉・正偏財與正緣）','31':'天醫（第一吉・正偏財與正緣）','68':'天醫（第一吉・財庫與美滿婚姻）','86':'天醫（第一吉・財庫與美滿婚姻）',
      '49':'天醫（中吉・智慧生財）','94':'天醫（中吉・智慧生財）','27':'天醫（小吉・才華得財）','72':'天醫（小吉・才華得財）',
      '19':'延年（第一吉・領袖專業掌權）','91':'延年（第一吉・領袖專業掌權）','78':'延年（第一吉・穩健守財長壽）','87':'延年（第一吉・穩健守財長壽）',
      '34':'延年（中吉・實幹擔當）','43':'延年（中吉・實幹擔當）','26':'延年（小吉・精明理財）','62':'延年（小吉・精明理財）',
      '14':'生氣（第一吉・貴人樂觀人緣）','41':'生氣（第一吉・貴人樂觀人緣）','67':'生氣（第一吉・熱情貴人相助）','76':'生氣（第一吉・熱情貴人相助）',
      '39':'生氣（中吉・開拓貴人）','93':'生氣（中吉・開拓貴人）','28':'生氣（小吉・隨和人緣）','82':'生氣（小吉・隨和人緣）',
      '11':'伏位（蓄勢守成・思慮周密）','22':'伏位（蓄勢守成・慢熱穩健）','33':'伏位（蓄勢守成・剛毅耐力）','44':'伏位（蓄勢守成・循序漸進）',
      '66':'伏位（蓄勢守成・謹慎多思）','77':'伏位（蓄勢守成・內斂蓄力）','88':'伏位（蓄勢守成・厚重包容）','99':'伏位（蓄勢守成・完美主義）',
      '16':'六煞（偏桃花・情緒細膩敏感）','61':'六煞（偏桃花・情緒細膩敏感）','47':'六煞（人際糾葛・心思敏銳）','74':'六煞（人際糾葛・心思敏銳）',
      '38':'六煞（感情波折・腸胃憂思）','83':'六煞（感情波折・腸胃憂思）','29':'六煞（異性緣雜・情緒起伏）','92':'六煞（異性緣雜・情緒起伏）',
      '17':'禍害（口直心快・防口舌咽喉）','71':'禍害（口直心快・防口舌咽喉）','89':'禍害（鐵齒固執・能言善辯）','98':'禍害（鐵齒固執・能言善辯）',
      '46':'禍害（是非爭執・呼吸氣管）','64':'禍害（是非爭執・呼吸氣管）','23':'禍害（小人暗算・脾氣直衝）','32':'禍害（小人暗算・脾氣直衝）',
      '18':'五鬼（才華橫溢・變動心血熬夜）','81':'五鬼（才華橫溢・變動心血熬夜）','79':'五鬼（思維跳躍・防突發波折）','97':'五鬼（思維跳躍・防突發波折）',
      '36':'五鬼（點子多變・防血壓心火）','63':'五鬼（點子多變・防血壓心火）','24':'五鬼（夜間靈感・作息宜規律）','42':'五鬼（夜間靈感・作息宜規律）',
      '12':'絕命（大起大落・投資宜守穩）','21':'絕命（大起大落・投資宜守穩）','69':'絕命（直爽衝動・防官非破耗）','96':'絕命（直爽衝動・防官非破耗）',
      '48':'絕命（孤軍奮戰・防肝膽脾胃）','84':'絕命（孤軍奮戰・防肝膽脾胃）','37':'絕命（剛烈好勝・防意外開支）','73':'絕命（剛烈好勝・防意外開支）'
    };

    const LIFE_PATH_DESC = {
      1: '【1號開創者】獨立自主、領導力與行動力強，適合開拓新局；課題在於學會傾聽與團隊協作。',
      2: '【2號協調者】細膩體貼、善於溝通配合與幕僚整合，重感情；課題在於建立自信、不過度依賴他人評價。',
      3: '【3號表達者】創意豐富、樂觀善言、具藝術與社交魅力；課題在於聚焦目標、避免三分鐘熱度。',
      4: '【4號務實者】腳踏實地、重視秩序規則與安全感，執行力穩健；課題在於保持彈性、避免過度保守焦慮。',
      5: '【5號自由者】聰明機變、適應力極強、喜歡探索與挑戰；課題在於培養耐性與長線承諾。',
      6: '【6號奉獻者】重情義、責任感強、富同理心與美感；課題在於劃清界線、別把別人的責任全扛在肩上。',
      7: '【7號探究者】思辨深刻、追求真理與專業權威、直覺敏銳；課題在於打開心扉、避免過度孤僻或疑心。',
      8: '【8號掌權者（含大師數44潛質）】天生具備商業敏銳度、管理統籌與結果導向，抗壓與實踐力強；課題在於放下過度掌控感與輸贏焦慮，以柔克剛。',
      9: '【9號大愛者】格局宏觀、具理想性與包容力、能洞察人心；課題在於落實細節、避免理想化而忽略現實步調。'
    };

    // 潘福星《答疑一百一》p.1 & 張光輝《講義》p.14：缺五行體質、性格與飲食特徵
    const MISSING_EL_TRAITS = {
      '木': '缺木（原典特徵：愛吃酸味、辦事偶爾不夠堅定或易缺毅力、須留意肝膽與筋骨保養；日常可適量補充酸味蔬果、多接觸綠意與東方生氣）。',
      '火': '缺火（原典特徵：愛吃苦味以苦補火、體溫偏低或怕冷、須留意心血管循環；宜規律運動曬太陽、穿搭增暖色）。',
      '土': '缺土（原典特徵：愛吃甜食、人好動坐不住、須留意脾胃消化；日常宜飲食定時、培養沉澱耐性）。',
      '金': '缺金（原典特徵：宜適量吃辛辣溫散食物、須留意肺經呼吸與牙齒骨骼；決策上可刻意訓練果斷力與邊界感）。',
      '水': '缺水（原典特徵：愛吃鹹味、須留意腎經泌尿與睡眠休息；日常宜多喝溫水、避免熬夜耗陰）。'
    };

    // 潘福星《答疑一百一》p.32：木克土、火克金為傳統數術「手術開刀標誌」
    const SURGERY_CLASH_SET = new Set([
      '4-3','3-4','5-3','3-5','4-8','8-4','5-8','8-5','4-9','9-4','5-9','9-5',
      '6-10','10-6','7-10','10-7','6-11','11-6','7-11','11-7'
    ]);

    /**
     * ============================================================================
     * 肆、核心數理運算引擎（五行生克、公農曆轉換、169卦動態生成器）
     * ============================================================================
     */
    const SHENG_MAP = { '木': '火', '火': '土', '土': '金', '金': '水', '水': '木' };
    const KE_MAP    = { '木': '土', '土': '水', '水': '火', '火': '金', '金': '木' };

    const BA_JUE_SET = new Set([
      '1-8','8-1','1-9','9-1','2-6','6-2','3-5','5-3','3-6','6-3',
      '4-9','9-4','4-10','10-4','5-9','9-5','7-11','11-7','7-12','12-7'
    ]);
    const LIU_CHONG_SET = new Set([
      '1-7','7-1','2-8','8-2','3-9','9-3','4-10','10-4','5-11','11-5','6-12','12-6'
    ]);
    const SOIL_CLASH_SET = new Set(['3-8','8-3','8-9','9-8','3-9','9-3']);
    const GOOD_MARRIAGE_SET = new Set(['3-10','10-3','11-8','8-11','4-7','7-4','2-5','5-2','12-10','10-12']);
    const ROMANCE_FLOW_SET = new Set(['2-6','6-2','2-5','5-2','8-11','11-8','8-12','12-8']);

    /**
     * 拆解大於 12 的日數（依原典規則：10->10, 14->1-10-4, 20->2-10, 28->2-10-8）
     */
    function expandNumber(n) {
      if (n <= 12) return [n];
      if (n === 20) return [2, 10];
      if (n === 30) return [3, 10];
      if (n > 12 && n < 20) return [1, 10, n - 10];
      if (n > 20 && n < 30) return [2, 10, n - 20];
      return [n % 12 || 12];
    }

    /**
     * 計算單一數字或拆數陣列的後天對沖數（±6律）
     */
    function getAcquiredNum(n) {
      if (n === 0) return 0;
      if (n <= 12) {
        return n <= 6 ? n + 6 : n - 6;
      }
      return expandNumber(n).map(x => getAcquiredNum(x));
    }

    /**
     * 取得兩數之間的數理作用關係（a 對 b）
     */
    function analyzePairRelation(a, b) {
      const infoA = BASE_NUMBERS[a] || BASE_NUMBERS[0];
      const infoB = BASE_NUMBERS[b] || BASE_NUMBERS[0];
      const key = `${a}-${b}`;

      if (a === 0 || b === 0) {
        return {
          type: 'taiji', label: '太極交感', short: '太極', badgeClass: 'bg-purple-100 text-purple-800 border-purple-300',
          isPositive: true, isClash: false, isJue: false,
          detail: `${a}與${b}交會於太極氣場，順生合外應則吉。`
        };
      }

      const isChong = LIU_CHONG_SET.has(key);
      const isJue = BA_JUE_SET.has(key);
      const isSoilClash = SOIL_CLASH_SET.has(key);

      if (infoA.element === infoB.element) {
        if (isSoilClash) {
          return {
            type: 'soil-clash', label: '同土互制', short: '互制', badgeClass: 'bg-amber-100 text-amber-800 border-amber-300',
            isPositive: false, isClash: true, isJue: false,
            detail: `${a}與${b}雖同屬土，但八字神數中3、8、9相互制約、內耗拉扯。`
          };
        }
        return {
          type: 'same', label: '同氣比和', short: '比和=', badgeClass: 'bg-emerald-100 text-emerald-800 border-emerald-300',
          isPositive: true, isClash: false, isJue: false,
          detail: `${a}${infoA.element}與${b}${infoB.element}同類比和，互相幫扶、氣場穩定。`
        };
      }

      if (SHENG_MAP[infoA.element] === infoB.element) {
        return {
          type: 'sheng-down', label: `${a}生${b}（順生）`, short: '生>', badgeClass: 'bg-green-100 text-green-800 border-green-300',
          isPositive: true, isClash: false, isJue: false,
          detail: `${a}${infoA.element}生扶${b}${infoB.element}，有情相生、能量流通順暢。`
        };
      }

      if (SHENG_MAP[infoB.element] === infoA.element) {
        return {
          type: 'sheng-up', label: `${b}生${a}（受生）`, short: '<生', badgeClass: 'bg-teal-100 text-teal-800 border-teal-300',
          isPositive: true, isClash: false, isJue: false,
          detail: `${b}${infoB.element}回生${a}${infoA.element}，得助力與滋養。`
        };
      }

      if (KE_MAP[infoA.element] === infoB.element) {
        const tag = isChong ? '六沖相克' : (isJue ? '八絕相克' : `${a}克${b}`);
        return {
          type: 'ke-down', label: tag, short: '克>', badgeClass: 'bg-red-100 text-red-800 border-red-300',
          isPositive: false, isClash: isChong, isJue: isJue,
          detail: `${a}${infoA.element}克制${b}${infoB.element}${isChong ? '（兼犯六沖，逢沖必動）' : ''}${isJue ? '（兼犯八絕，須防突變）' : ''}。`
        };
      }

      if (KE_MAP[infoB.element] === infoA.element) {
        const tag = isChong ? '六沖反克' : (isJue ? '八絕反克' : `${b}克${a}`);
        return {
          type: 'ke-up', label: tag, short: '<克', badgeClass: 'bg-rose-100 text-rose-800 border-rose-300',
          isPositive: false, isClash: isChong, isJue: isJue,
          detail: `${b}${infoB.element}向上克制${a}${infoA.element}${isChong ? '（兼犯六沖）' : ''}${isJue ? '（兼犯八絕）' : ''}。`
        };
      }

      return {
        type: 'neutral', label: '平', short: '平', badgeClass: 'bg-stone-100 text-stone-700',
        isPositive: true, isClash: false, isJue: false, detail: ''
      };
    }

    /**
     * 取得任意 (u, l) 在《一百六十九卦》中的完整資訊（含原典校核詩訣＋白話易明解說＋趨吉建議）
     */
    function getHexagramData(u, l) {
      const index = u * 13 + l + 1;
      const infoU = BASE_NUMBERS[u] || BASE_NUMBERS[0];
      const infoL = BASE_NUMBERS[l] || BASE_NUMBERS[0];
      const key = `${u}-${l}`;

      const innateRel = analyzePairRelation(u, l);
      const acqU = getAcquiredNum(u);
      const acqL = getAcquiredNum(l);
      const acqRel = analyzePairRelation(acqU, acqL);

      let guaNature = '動卦';
      let guaNaturePlain = '一順一克，吉凶看後續發展';
      let guaNatureClass = 'bg-amber-100 text-amber-800 border-amber-300';
      if (innateRel.isPositive && acqRel.isPositive) {
        guaNature = '靜卦（表裡皆順）';
        guaNaturePlain = '表面和私底下都和諧順暢，屬於安穩好卦';
        guaNatureClass = 'bg-emerald-100 text-emerald-800 border-emerald-300';
      } else if (!innateRel.isPositive && !acqRel.isPositive) {
        guaNature = '變卦（表裡皆克）';
        guaNaturePlain = '表面和暗裡都有衝突壓力，宜避硬碰硬、借通關化解';
        guaNatureClass = 'bg-red-100 text-red-800 border-red-300';
      } else if (innateRel.isPositive) {
        guaNature = '動卦（明生暗克）';
        guaNaturePlain = '一開始看起來順利，但後面或私底下藏著隱憂，切忌大意';
      } else {
        guaNature = '動卦（明克暗生）';
        guaNaturePlain = '一開始磨合多、有點卡關，但越往後走越順、打不散';
      }

      if (VERBATIM_HEXAGRAMS[key]) {
        const v = VERBATIM_HEXAGRAMS[key];
        return {
          index,
          key,
          title: v.title,
          source: v.source || '原典校核收錄',
          poem: v.poem,
          plainExplain: v.plainExplain,
          actionTips: v.actionTips,
          summary: v.summary,
          guaNature,
          guaNaturePlain,
          guaNatureClass,
          isVerbatim: true,
          innateRel,
          acqRel,
          acqPair: `${acqU}-${acqL}`
        };
      }

      // 動態合成其餘卦象之白話易明解說、詩訣與實戰建議
      const title = `${infoU.branch}${infoL.branch}卦（第${index}卦）`;
      const roleU = infoU.role.split('、')[0];
      const roleL = infoL.role.split('、')[0];
      let poem = '';
      let plainExplain = '';
      let actionTips = '';
      let summary = '';

      // 找出通關五行（當相克時）
      let bridgeNote = '';
      if (!innateRel.isPositive) {
        const bridgeEl = SHENG_MAP[infoU.element] === Object.keys(SHENG_MAP).find(k => SHENG_MAP[k] === infoL.element)
          ? SHENG_MAP[infoU.element]
          : (SHENG_MAP[infoL.element] === Object.keys(SHENG_MAP).find(k => SHENG_MAP[k] === infoU.element) ? SHENG_MAP[infoL.element] : '五行調和');
        const bridgeDirs = Object.values(BASE_NUMBERS).filter(x => x.num > 0 && x.element === bridgeEl).map(x => `${x.dir}(${x.num}・${x.color})`).join('或');
        if (bridgeDirs) {
          bridgeNote = `化解這股衝突的最佳橋樑是【${bridgeEl}行】，可多借重${bridgeDirs}來緩衝轉順。`;
        }
      }

      if (innateRel.isPositive) {
        poem = `${infoU.element}${infoL.element}相資氣自通，${infoU.dir}連${infoL.dir}貴人逢。順時蓄勢勤耕耘，遇合外應百事興。`;
        plainExplain = `這組卦代表「${u}（${infoU.element}・象徵${roleU}與${infoU.dir}方）」和「${l}（${infoL.element}・象徵${roleL}與${infoL.dir}方）」彼此氣場相合（${innateRel.label}），就像合作夥伴站在同一陣線。` +
          (acqRel.isPositive
            ? `更難得的是，連背後的後天數（${acqU}-${acqL}）也呈現「${acqRel.label}」，代表這份好運不是曇花一現，而是表裡一致、能長久穩健發展。`
            : `不過要留意的是，背後的後天數（${acqU}-${acqL}）暗藏「${acqRel.label}」，白話來說就是「開局順、細節藏暗礁」，越是順利的時候越要把帳目、承諾與溝通落實清楚。`);
        actionTips = `事業財運宜趁勢推進，善用${infoU.dir}與${infoL.dir}方位資源；` +
          (acqRel.isPositive ? `人際與感情互動自然順暢，保持誠信即可長久收成。` : `簽約與感情切忌只看表面和氣，提前談好規則就能避開後期反覆。`);
        summary = `上卦${u}（${infoU.element}・${roleU}）與下卦${l}（${infoL.element}・${roleL}）為「${innateRel.label}」，後天對沖 ${acqU}-${acqL}（${acqRel.label}）。`;
      } else {
        poem = `${infoU.element}${infoL.element}交鋒動靜生，${innateRel.label}須防變。若得通關生合助，轉危為安見晴天。`;
        plainExplain = `這組卦代表「${u}（${infoU.element}・象徵${roleU}）」與「${l}（${infoL.element}・象徵${roleL}）」之間出現明顯的拉扯與制約（${innateRel.label}）。` +
          (acqRel.isPositive
            ? `雖然一開始難免有摩擦、溝通卡關或壓力偏大，但好在背後的後天數（${acqU}-${acqL}）轉成了「${acqRel.label}」，屬於「先苦後甘、吵不散」的格局，撐過磨合期反而越走越穩！`
            : `由於先天與後天（${acqU}-${acqL}・${acqRel.label}）都有碰撞，這階段最忌諱「硬碰硬」或意氣用事。${bridgeNote}`);
        actionTips = `處事採取「以柔克剛、先緩後進」，避開在${infoU.dir}與${infoL.dir}之間做衝動決策；日常保養留意${infoU.body.split('、')[0]}與${infoL.body.split('、')[0]}。${bridgeNote}`;
        summary = `上卦${u}（${infoU.element}・${roleU}）與下卦${l}（${infoL.element}・${roleL}）為「${innateRel.label}」，後天對沖 ${acqU}-${acqL}（${acqRel.label}）。`;
      }

      return {
        index,
        key,
        title,
        source: '依《169卦》五行生克與先後天規則推演',
        poem,
        plainExplain,
        actionTips,
        summary,
        guaNature,
        guaNaturePlain,
        guaNatureClass,
        isVerbatim: false,
        innateRel,
        acqRel,
        acqPair: `${acqU}-${acqL}`
      };
    }

    /**
     * 公曆轉農曆核心函式（採用跨瀏覽器標準 en-u-ca-chinese 日曆引擎，支援 23:00 夜子時換日與容錯）
     */
    function solarToLunar(dateStr, timeStr) {
      const [y, m, d] = dateStr.split('-').map(Number);
      const [hh, mm] = (timeStr || '12:00').split(':').map(Number);

      // 時辰地支（23:00-00:59 子時=1 ... 11:00-12:59 午時=7 ... 21:00-22:59 亥時=12）
      const hourBranchIdx = Math.floor(((hh + 1) % 24) / 2) + 1;

      try {
        const dt = hh >= 23 ? new Date(y, m - 1, d + 1, 12, 0, 0) : new Date(y, m - 1, d, 12, 0, 0);
        const fmt = new Intl.DateTimeFormat('en-u-ca-chinese', {
          year: 'numeric',
          month: 'numeric',
          day: 'numeric'
        });
        const parts = fmt.formatToParts(dt);
        let relatedYear = y;
        let lunarMonth = m;
        let lunarDay = d;
        let isLeap = false;

        for (const p of parts) {
          if (p.type === 'relatedYear') {
            relatedYear = parseInt(p.value, 10) || y;
          } else if (p.type === 'month') {
            if (p.value.includes('bis') || p.value.includes('閏')) isLeap = true;
            const numMatch = p.value.match(/\d+/);
            if (numMatch) {
              lunarMonth = parseInt(numMatch[0], 10);
            } else {
              const mapM = { '正': 1, '一': 1, '二': 2, '三': 3, '四': 4, '五': 5, '六': 6, '七': 7, '八': 8, '九': 9, '十': 10, '十一': 11, '冬': 11, '十二': 12, '臘': 12 };
              const clean = p.value.replace(/[閏月]/g, '');
              if (mapM[clean]) lunarMonth = mapM[clean];
            }
          } else if (p.type === 'day') {
            const numMatch = p.value.match(/\d+/);
            if (numMatch) {
              lunarDay = parseInt(numMatch[0], 10);
            } else {
              const idx = LUNAR_DAY_NAMES.indexOf(p.value);
              if (idx !== -1) lunarDay = idx + 1;
            }
          }
        }

        // 邊界防護
        lunarMonth = Math.min(12, Math.max(1, lunarMonth));
        lunarDay = Math.min(30, Math.max(1, lunarDay));

        const yearBranchIdx = ((relatedYear - 4) % 12 + 12) % 12 + 1;
        const stemIdx = ((relatedYear - 4) % 10 + 10) % 10;
        const ganZhiYear = `${HEAVENLY_STEMS[stemIdx]}${EARTHLY_BRANCHES[yearBranchIdx - 1]}`;

        return {
          solarStr: `${y}年${m}月${d}日 ${String(hh).padStart(2, '0')}:${String(mm).padStart(2, '0')}`,
          lunarYear: relatedYear,
          ganZhiYear,
          zodiac: ZODIACS[yearBranchIdx - 1],
          yearNum: yearBranchIdx,
          monthNum: lunarMonth,
          dayNum: lunarDay,
          hourNum: hourBranchIdx,
          isLeap,
          lunarText: `農曆 ${relatedYear}（${ganZhiYear}${ZODIACS[yearBranchIdx - 1]}）年 ${isLeap ? '閏' : ''}${LUNAR_MONTH_NAMES[lunarMonth - 1]} ${LUNAR_DAY_NAMES[lunarDay - 1]} ${EARTHLY_BRANCHES[hourBranchIdx - 1]}時`
        };
      } catch (err) {
        const yearBranchIdx = ((y - 4) % 12 + 12) % 12 + 1;
        const stemIdx = ((y - 4) % 10 + 10) % 10;
        const ganZhiYear = `${HEAVENLY_STEMS[stemIdx]}${EARTHLY_BRANCHES[yearBranchIdx - 1]}`;
        const safeM = Math.min(12, Math.max(1, m));
        const safeD = Math.min(30, Math.max(1, d));
        return {
          solarStr: `${y}年${m}月${d}日 ${String(hh).padStart(2, '0')}:${String(mm).padStart(2, '0')}`,
          lunarYear: y,
          ganZhiYear,
          zodiac: ZODIACS[yearBranchIdx - 1],
          yearNum: yearBranchIdx,
          monthNum: safeM,
          dayNum: safeD,
          hourNum: hourBranchIdx,
          isLeap: false,
          lunarText: `農曆 ${y}（${ganZhiYear}${ZODIACS[yearBranchIdx - 1]}）年 ${LUNAR_MONTH_NAMES[safeM - 1]} ${LUNAR_DAY_NAMES[safeD - 1]} ${EARTHLY_BRANCHES[hourBranchIdx - 1]}時`
        };
      }
    }

    /**
     * 計算八字神數疊層圖（生加克減層層推演至頂點）與模 9 向量
     */
    function buildTriangleLayers(nums) {
      const base = nums.map(n => {
        if (n <= 12) return n;
        const exp = expandNumber(n);
        return exp[exp.length - 1];
      });

      function combineTwo(a, b) {
        const rel = analyzePairRelation(a, b);
        let res = 0;
        let op = '';
        if (rel.type === 'sheng-down' || rel.type === 'sheng-up' || rel.type === 'same') {
          res = a + b;
          if (res > 12) res = res - 12;
          op = `${a}+${b}=${res}`;
        } else {
          res = Math.abs(a - b) || 12;
          op = `|${a}-${b}|=${res}`;
        }
        return { val: res, op, relLabel: rel.label };
      }

      const l2_1 = combineTwo(base[0], base[1]);
      const l2_2 = combineTwo(base[1], base[2]);
      const l2_3 = combineTwo(base[2], base[3]);

      const l3_1 = combineTwo(l2_1.val, l2_2.val);
      const l3_2 = combineTwo(l2_2.val, l2_3.val);

      const apex = combineTwo(l3_1.val, l3_2.val);

      // 八字神數模 9 三角向量（左底角 L=年, 頂點 V=月, 右底角 R=日）
      const L = base[0], V = base[1], R = base[2];
      const mod9 = x => ((x % 9) === 0 ? 9 : (x % 9));
      const B = mod9(L + R);
      const EL = mod9(L + V);
      const ER = mod9(R + V);
      const C = mod9(L + R + V);

      return {
        layer1: base,
        layer2: [l2_1, l2_2, l2_3],
        layer3: [l3_1, l3_2],
        apex,
        mod9Vector: { L, V, R, B, EL, ER, C }
      };
    }

    /**
     * ============================================================================
     * 伍、UI 互動與全息排盤渲染控制器
     * ============================================================================
     */
    const currentState = {
      gender: 'male',
      calType: 'solar',
      targetYear: 2026
    };

    function showToast(msg, isError = false) {
      const banner = document.getElementById('toastBanner');
      const content = document.getElementById('toastContent');
      if (!banner || !content) return;
      banner.classList.remove('hidden');
      content.className = isError
        ? 'p-3 rounded-xl border bg-red-50 border-red-300 text-red-900 text-xs sm:text-sm font-medium flex items-center justify-between'
        : 'p-3 rounded-xl border bg-amber-50 border-amber-300 text-amber-950 text-xs sm:text-sm font-medium flex items-center justify-between';
      content.innerHTML = `<span>${msg}</span><button type="button" id="btnCloseToast" class="ml-3 text-xs underline opacity-75 hover:opacity-100 cursor-pointer">關閉</button>`;
      const closeBtn = document.getElementById('btnCloseToast');
      if (closeBtn) {
        closeBtn.addEventListener('click', () => banner.classList.add('hidden'));
      }
    }

    function initSelectors() {
      const mSel = document.getElementById('lunarMonthInput');
      LUNAR_MONTH_NAMES.forEach((name, idx) => {
        const opt = document.createElement('option');
        opt.value = idx + 1;
        opt.textContent = name;
        if (idx + 1 === 12) opt.selected = true;
        mSel.appendChild(opt);
      });

      const dSel = document.getElementById('lunarDayInput');
      LUNAR_DAY_NAMES.forEach((name, idx) => {
        const opt = document.createElement('option');
        opt.value = idx + 1;
        opt.textContent = name;
        if (idx + 1 === 5) opt.selected = true;
        dSel.appendChild(opt);
      });

      const hSel = document.getElementById('lunarHourBranchInput');
      EARTHLY_BRANCHES.forEach((b, idx) => {
        const opt = document.createElement('option');
        opt.value = idx + 1;
        opt.textContent = `${b}時 (${idx + 1})`;
        if (idx + 1 === 7) opt.selected = true;
        hSel.appendChild(opt);
      });

      const ySel = document.getElementById('targetYearInput');
      for (let yr = 2020; yr <= 2038; yr++) {
        const bIdx = ((yr - 4) % 12 + 12) % 12 + 1;
        const sIdx = ((yr - 4) % 10 + 10) % 10;
        const opt = document.createElement('option');
        opt.value = yr;
        opt.textContent = `${yr} ${HEAVENLY_STEMS[sIdx]}${EARTHLY_BRANCHES[bIdx - 1]}${ZODIACS[bIdx - 1]}年（太歲 ${bIdx}）`;
        if (yr === 2026) opt.selected = true;
        ySel.appendChild(opt);
      }

      const uSel = document.getElementById('hexUpperSelect');
      const lSel = document.getElementById('hexLowerSelect');
      for (let i = 0; i <= 12; i++) {
        const info = BASE_NUMBERS[i];
        const opt1 = new Option(`${i}（${info.branch}・${info.element}）`, i);
        const opt2 = new Option(`${i}（${info.branch}・${info.element}）`, i);
        if (i === 7) opt1.selected = true;
        if (i === 8) opt2.selected = true;
        uSel.appendChild(opt1);
        lSel.appendChild(opt2);
      }
      uSel.addEventListener('change', renderCustomHexagram);
      lSel.addEventListener('change', renderCustomHexagram);

      // 初始化常用原典校核卦快速點選鈕
      const quickPickBox = document.getElementById('verbatimQuickPicks');
      if (quickPickBox) {
        const featuredKeys = ['0-0','0-1','1-2','2-8','3-10','4-7','4-8','5-5','6-6','6-7','6-8','7-7','7-8','7-11','8-7','8-8','8-11','9-1','10-8','10-10','11-11','12-1','12-12'];
        quickPickBox.innerHTML = featuredKeys
          .filter(k => VERBATIM_HEXAGRAMS[k])
          .map(k => {
            const [u, l] = k.split('-');
            const shortName = VERBATIM_HEXAGRAMS[k].title.split('（')[0];
            return `<button type="button" data-hex-u="${u}" data-hex-l="${l}" class="hex-quick-btn px-2 py-1 rounded-lg border border-amber-300 bg-amber-50 hover:bg-red-800 hover:text-white hover:border-red-800 text-amber-950 text-[11px] font-bold transition cursor-pointer">${k} ${shortName}</button>`;
          }).join('');
        quickPickBox.querySelectorAll('.hex-quick-btn').forEach(btn => {
          btn.addEventListener('click', () => {
            uSel.value = btn.dataset.hexU;
            lSel.value = btn.dataset.hexL;
            renderCustomHexagram();
          });
        });
      }
    }

    function renderPillarCard(title, subTitle, rawNum, isAcquired, isRuling) {
      let displayNum = rawNum;
      let primaryNum = rawNum;
      let splitBadge = '';

      if (Array.isArray(rawNum)) {
        displayNum = rawNum.join('-');
        primaryNum = rawNum[rawNum.length - 1];
      } else if (rawNum > 12) {
        const exp = expandNumber(rawNum);
        displayNum = rawNum;
        primaryNum = exp[exp.length - 1];
        splitBadge = `<div class="text-[10px] font-bold text-amber-800 bg-amber-100/80 rounded px-1.5 py-0.5 inline-block mb-1">拆數 ${exp.join('-')}</div>`;
      }

      const baseInfo = BASE_NUMBERS[primaryNum] || BASE_NUMBERS[0];

      return `
        <div class="rounded-xl border ${isRuling ? 'border-red-500 ring-2 ring-red-500/20 bg-red-50/30' : 'border-stone-200 bg-stone-50/70'} p-3 text-center relative transition">
          ${isRuling ? `<span class="absolute -top-2.5 left-1/2 -translate-x-1/2 px-2 py-0.5 rounded-full bg-red-800 text-white text-[10px] font-bold whitespace-nowrap shadow-sm">本人當令數</span>` : ''}
          <div class="text-[11px] font-bold text-stone-500 mt-1">${title}</div>
          <div class="text-[10px] text-stone-400 mb-1">${subTitle}</div>
          <div class="font-serif-tc text-2xl sm:text-3xl font-black ${isAcquired ? 'text-sky-900' : 'text-red-900'} my-1">
            ${displayNum}
          </div>
          ${splitBadge}
          <div>
            <span class="inline-flex items-center gap-1 px-2 py-0.5 rounded-md border text-[11px] font-bold ${baseInfo.elClass}">
              ${baseInfo.branch}・${baseInfo.element}
            </span>
          </div>
          <div class="text-[10px] text-stone-500 mt-1.5">${baseInfo.polarity.split('（')[0]}・${baseInfo.posType}</div>
        </div>
      `;
    }

    function renderRelationsRow(nums) {
      const leftEdge = n => Array.isArray(n) ? n[0] : expandNumber(n)[0];
      const rightEdge = n => {
        if (Array.isArray(n)) return n[n.length - 1];
        const exp = expandNumber(n);
        return exp[exp.length - 1];
      };
      const r1 = analyzePairRelation(rightEdge(nums[0]), leftEdge(nums[1]));
      const r2 = analyzePairRelation(rightEdge(nums[1]), leftEdge(nums[2]));
      const r3 = analyzePairRelation(rightEdge(nums[2]), leftEdge(nums[3]));
      return [r1, r2, r3].map(r => `
        <div class="px-2 py-1 rounded-lg border text-[11px] font-bold ${r.badgeClass}">
          ${r.label}
        </div>
      `).join('');
    }

    function renderTriangleVisual(triData) {
      const { layer1, layer2, layer3, apex, mod9Vector } = triData;
      const svg = `
        <svg viewBox="0 0 320 225" class="w-full max-w-[340px] h-auto select-none">
          <polygon points="160,22 28,192 292,192" fill="none" stroke="#b45309" stroke-width="1.8" stroke-dasharray="4 3" opacity="0.55"/>
          <line x1="72" y1="134" x2="248" y2="134" stroke="#d97706" stroke-width="1" opacity="0.35"/>
          <line x1="116" y1="80" x2="204" y2="80" stroke="#d97706" stroke-width="1" opacity="0.35"/>

          <circle cx="160" cy="30" r="18" fill="#991b1b" />
          <text x="160" y="35" text-anchor="middle" fill="#ffffff" font-size="14" font-weight="bold">${apex.val}</text>
          <text x="160" y="11" text-anchor="middle" fill="#7c2d12" font-size="9" font-weight="bold">最終頂點 (${apex.op})</text>

          <circle cx="116" cy="82" r="15" fill="#b45309" />
          <text x="116" y="87" text-anchor="middle" fill="#ffffff" font-size="12" font-weight="bold">${layer3[0].val}</text>
          <circle cx="204" cy="82" r="15" fill="#b45309" />
          <text x="204" y="87" text-anchor="middle" fill="#ffffff" font-size="12" font-weight="bold">${layer3[1].val}</text>

          <circle cx="76" cy="134" r="15" fill="#1e293b" />
          <text x="76" y="139" text-anchor="middle" fill="#fef3c7" font-size="12" font-weight="bold">${layer2[0].val}</text>
          <circle cx="160" cy="134" r="15" fill="#1e293b" />
          <text x="160" y="139" text-anchor="middle" fill="#fef3c7" font-size="12" font-weight="bold">${layer2[1].val}</text>
          <circle cx="244" cy="134" r="15" fill="#1e293b" />
          <text x="244" y="139" text-anchor="middle" fill="#fef3c7" font-size="12" font-weight="bold">${layer2[2].val}</text>

          ${layer1.map((val, idx) => {
            const cx = 44 + idx * 77;
            const labels = ['年柱', '月柱', '日柱', '時柱'];
            return `
              <circle cx="${cx}" cy="188" r="17" fill="#ffffff" stroke="#991b1b" stroke-width="2" />
              <text x="${cx}" y="193" text-anchor="middle" fill="#991b1b" font-size="13" font-weight="bold">${val}</text>
              <text x="${cx}" y="218" text-anchor="middle" fill="#57534e" font-size="10" font-weight="bold">${labels[idx]}</text>
            `;
          }).join('')}
        </svg>
      `;
      document.getElementById('triangleSvgContainer').innerHTML = svg;

      const apexInfo = BASE_NUMBERS[apex.val] || BASE_NUMBERS[0];
      const l3Rel = analyzePairRelation(layer3[0].val, layer3[1].val);
      let apexBridgeHint = '';
      if (!l3Rel.isPositive && SHENG_MAP[BASE_NUMBERS[layer3[0].val].element] === apexInfo.element && SHENG_MAP[apexInfo.element] === BASE_NUMBERS[layer3[1].val].element) {
        apexBridgeHint = `（第三層 ${layer3[0].val}與${layer3[1].val} 相克，化出頂點 ${apex.val}【${apexInfo.element}】恰好成為通關救星！）`;
      } else if (!l3Rel.isPositive && SHENG_MAP[BASE_NUMBERS[layer3[1].val].element] === apexInfo.element && SHENG_MAP[apexInfo.element] === BASE_NUMBERS[layer3[0].val].element) {
        apexBridgeHint = `（第三層 ${layer3[0].val}與${layer3[1].val} 相克，化出頂點 ${apex.val}【${apexInfo.element}】恰好成為通關救星！）`;
      }

      document.getElementById('triangleAnalysisBox').innerHTML = `
        <div class="font-bold text-amber-950 text-xs sm:text-sm border-b border-stone-200 pb-1.5 mb-1.5">
          🔍 這是什麼？「生加克減」四層金字塔與頂點【${apex.val}】白話解讀
        </div>
        <div><strong>• 圖表原理：</strong>底層為顯性出生四柱，依「相生／比和相加、相克相減（過12減12）」層層向上淬鍊，算出命盤暗藏基因與一生最終總歸宿。</div>
        <div class="bg-white rounded-lg p-2.5 border border-stone-200/90 space-y-1 text-[11px] text-stone-600">
          <div><strong>① 第二層（宮位暗藏數）：</strong>年月[${layer2[0].op}] ・ 月日[${layer2[1].op}] ・ 日時[${layer2[2].op}]</div>
          <div><strong>② 第三層（前後運匯流）：</strong>前半[${layer3[0].op}] ・ 後半[${layer3[1].op}]</div>
          <div><strong>③ 第四層（最終頂點數）：</strong>頂點[${apex.op}] → 匯聚於 <strong class="text-red-800">${apex.val}（${apexInfo.branch}${apexInfo.zodiac}・${apexInfo.element}）</strong>${apexBridgeHint}</div>
        </div>
        <div class="bg-amber-50/80 rounded-lg p-2.5 border border-amber-200/80 space-y-1">
          <div class="font-bold text-red-900">🎯 頂點「${apex.val}」代表什麼？</div>
          <div><strong>• 卦位與角色：</strong>${apexInfo.gua}（${apexInfo.dir}・${apexInfo.posType}），象徵「${apexInfo.role}」，核心特質為<strong>${apexInfo.personality}</strong>。</div>
          <div><strong>• 最終事業與財運歸宿：</strong>一生能量最終趨向<strong>${apexInfo.career}</strong>；理財特質為${apexInfo.wealth}。</div>
          <div><strong>• 對應健康保養：</strong>多留意<strong>${apexInfo.health}</strong>。</div>
        </div>
        <div class="text-[11px] text-stone-500 pt-1"><strong>• 八字神數模 9 向量：</strong>左底角(年)=${mod9Vector.L}、頂點(月)=${mod9Vector.V}、右底角(日)=${mod9Vector.R} → 底邊 B=${mod9Vector.B}、左腰 E<sub>L</sub>=${mod9Vector.EL}、右腰 E<sub>R</sub>=${mod9Vector.ER}、核心和數 C=${mod9Vector.C}。</div>
      `;
    }

    /**
     * 核心主運算與渲染函式
     */
    function runCalculation() {
      try {
        let birthData;
        if (currentState.calType === 'solar') {
          const dVal = document.getElementById('solarDateInput').value;
          const tVal = document.getElementById('solarTimeInput').value || '12:00';
          if (!dVal) {
            showToast('請先選擇公曆出生日期！', true);
            return;
          }
          birthData = solarToLunar(dVal, tVal);
        } else {
          const ly = parseInt(document.getElementById('lunarYearInput').value, 10) || 1989;
          const lm = parseInt(document.getElementById('lunarMonthInput').value, 10) || 12;
          const ld = parseInt(document.getElementById('lunarDayInput').value, 10) || 5;
          const lh = parseInt(document.getElementById('lunarHourBranchInput').value, 10) || 7;
          const yearBranchIdx = ((ly - 4) % 12 + 12) % 12 + 1;
          const stemIdx = ((ly - 4) % 10 + 10) % 10;
          const ganZhiYear = `${HEAVENLY_STEMS[stemIdx]}${EARTHLY_BRANCHES[yearBranchIdx - 1]}`;
          birthData = {
            solarStr: '（直接以農曆起盤）',
            lunarYear: ly,
            ganZhiYear,
            zodiac: ZODIACS[yearBranchIdx - 1],
            yearNum: yearBranchIdx,
            monthNum: lm,
            dayNum: ld,
            hourNum: lh,
            isLeap: false,
            lunarText: `農曆 ${ly}（${ganZhiYear}${ZODIACS[yearBranchIdx - 1]}）年 ${LUNAR_MONTH_NAMES[lm - 1]} ${LUNAR_DAY_NAMES[ld - 1]} ${EARTHLY_BRANCHES[lh - 1]}時`
          };
        }

        const targetYear = parseInt(document.getElementById('targetYearInput').value, 10) || 2026;
        currentState.targetYear = targetYear;
        const nominalAge = targetYear - birthData.lunarYear + 1;
        const isPost39 = nominalAge >= 40;

        // 先天四柱數
        const innateRaw = [birthData.yearNum, birthData.monthNum, birthData.dayNum, birthData.hourNum];
        const dayExpanded = expandNumber(birthData.dayNum);
        const innateClean = [
          birthData.yearNum,
          birthData.monthNum,
          dayExpanded[dayExpanded.length - 1],
          birthData.hourNum
        ];
        const innateExpanded = innateRaw.flatMap(n => expandNumber(n));

        // 後天四柱數
        const acquiredRaw = innateRaw.map(n => getAcquiredNum(n));
        const acqDayExpanded = dayExpanded.map(x => getAcquiredNum(x));
        const acquiredClean = [
          getAcquiredNum(birthData.yearNum),
          getAcquiredNum(birthData.monthNum),
          acqDayExpanded[acqDayExpanded.length - 1],
          getAcquiredNum(birthData.hourNum)
        ];
        const acquiredExpanded = innateExpanded.map(n => getAcquiredNum(n));

        // 當令數（日元）：39歲前看月柱，39歲後看日柱
        const rulingInnate = isPost39 ? innateClean[2] : innateClean[1];
        const rulingAcquired = isPost39 ? acquiredClean[2] : acquiredClean[1];
        const rulingInfo = BASE_NUMBERS[rulingInnate];

        // 流年太歲計算
        const taiseiInnate = ((targetYear - 4) % 12 + 12) % 12 + 1;
        const taiseiAcquired = getAcquiredNum(taiseiInnate);
        const taiseiStem = HEAVENLY_STEMS[((targetYear - 4) % 10 + 10) % 10];
        const taiseiBranch = EARTHLY_BRANCHES[taiseiInnate - 1];
        const taiseiZodiac = ZODIACS[taiseiInnate - 1];
        const taiseiInfo = BASE_NUMBERS[taiseiInnate];

        // 更新曆法摘要條
        document.getElementById('calendarSummaryBar').innerHTML = `
          <div><strong class="text-stone-800">排盤基準：</strong>${birthData.lunarText} <span class="text-stone-400 ml-1">${birthData.solarStr}</span></div>
          <div><strong class="text-red-800">當前推演：</strong>${targetYear} ${taiseiStem}${taiseiBranch}${taiseiZodiac}年（虛歲 ${nominalAge} 歲・以<span class="underline font-bold">${isPost39 ? '日柱 ' + rulingInnate : '月柱 ' + rulingInnate}</span>為本人當令數）</div>
        `;

        // 陰陽比例與卦體定性（含 6 多變數調整）
        let yangCount = 0, yinCount = 0;
        innateClean.forEach((n, idx) => {
          if (n === 6) {
            const neighbor = idx < 3 ? innateClean[idx + 1] : innateClean[idx - 1];
            const neighborIsYang = BASE_NUMBERS[neighbor].isYang;
            if (neighborIsYang) yinCount++; else yangCount++;
          } else if (BASE_NUMBERS[n].isYang) {
            yangCount++;
          } else {
            yinCount++;
          }
        });
        const rawYang = innateClean.filter(n => BASE_NUMBERS[n].isYang).length;
        const rawYin = 4 - rawYang;

        const r1 = analyzePairRelation(innateClean[0], innateClean[1]);
        const r2 = analyzePairRelation(innateClean[1], dayExpanded[0]);
        const r3 = analyzePairRelation(dayExpanded[dayExpanded.length - 1], innateClean[3]);
        const ar1 = analyzePairRelation(acquiredClean[0], acquiredClean[1]);
        const ar2 = analyzePairRelation(acquiredClean[1], acqDayExpanded[0]);
        const ar3 = analyzePairRelation(acqDayExpanded[acqDayExpanded.length - 1], acquiredClean[3]);

        const innateAllPos = r1.isPositive && r2.isPositive && r3.isPositive;
        const acqAllPos = ar1.isPositive && ar2.isPositive && ar3.isPositive;
        let chartNature = '動卦（生克並見）';
        if (innateAllPos && acqAllPos) chartNature = '純靜卦（全盤無明克）';
        else if (!innateAllPos && !acqAllPos) chartNature = '變卦（表裡皆有克）';

        document.getElementById('chartBadges').innerHTML = `
          <span class="px-2.5 py-0.5 rounded-full text-xs font-bold bg-red-100 text-red-900 border border-red-200">${chartNature}</span>
          <span class="px-2.5 py-0.5 rounded-full text-xs font-bold bg-stone-100 text-stone-800 border border-stone-300">先天 ${rawYang}陽${rawYin}陰${innateClean.includes(6) ? `（6變極後 ${yangCount}陽${yinCount}陰）` : ''}</span>
        `;

        // 渲染先天四柱與後天四柱
        document.getElementById('innateFormulaText').textContent = `先天公式：${innateRaw.join(' — ')}`;
        document.getElementById('acquiredFormulaText').textContent = `後天公式：${acquiredRaw.map(x => Array.isArray(x) ? x.join('-') : x).join(' — ')}`;

        const pillarTitles = [
          { t: '年柱（0–20歲）', s: '父母・長輩・領導' },
          { t: '月柱（21–40歲）', s: '本人・39歲前當令' },
          { t: '日柱（41–60歲）', s: '夫妻宮・39歲後當令' },
          { t: '時柱（61–80歲）', s: '子女・晚輩・小人' }
        ];

        document.getElementById('innatePillarsGrid').innerHTML = innateRaw.map((num, idx) =>
          renderPillarCard(pillarTitles[idx].t, pillarTitles[idx].s, num, false, (isPost39 && idx === 2) || (!isPost39 && idx === 1))
        ).join('');
        document.getElementById('innateRelationsBar').innerHTML = renderRelationsRow(innateRaw);

        document.getElementById('acquiredPillarsGrid').innerHTML = acquiredRaw.map((num, idx) =>
          renderPillarCard('後天' + pillarTitles[idx].t.slice(0, 2), '對沖本質數', num, true, (isPost39 && idx === 2) || (!isPost39 && idx === 1))
        ).join('');
        document.getElementById('acquiredRelationsBar').innerHTML = renderRelationsRow(acquiredRaw);

        // 實數與虛數（缺行）檢測
        const realSet = new Set([...innateExpanded, ...acquiredExpanded]);
        const realArr = Array.from(realSet).filter(n => n > 0).sort((a, b) => a - b);
        const virtualArr = [];
        for (let i = 1; i <= 12; i++) {
          if (!realSet.has(i)) virtualArr.push(i);
        }
        const presentElements = new Set(realArr.map(n => BASE_NUMBERS[n].element));
        const missingElements = ['木', '火', '土', '金', '水'].filter(el => !presentElements.has(el));

        const yuanShenEl = Object.keys(SHENG_MAP).find(k => SHENG_MAP[k] === rulingInfo.element);
        const hasYuanShenInnate = innateClean.some(n => BASE_NUMBERS[n].element === yuanShenEl);
        const hasYuanShenAll = presentElements.has(yuanShenEl);

        document.getElementById('realVirtualSummary').innerHTML = `
          <div><strong>本命實數：</strong>${realArr.join('、')}</div>
          <div><strong>本命虛數：</strong>${virtualArr.length ? virtualArr.join('、') : '無（十二數全備）'}</div>
          <div class="mt-1 text-red-800 font-medium"><strong>先天後天缺行：</strong>${missingElements.length ? `缺【${missingElements.join('、')}】` : '五行俱全'}</div>
          <div class="mt-0.5 text-stone-700"><strong>元神（生${rulingInfo.element}之${yuanShenEl}）：</strong>${hasYuanShenInnate ? '先天自帶元神，助力厚實' : (hasYuanShenAll ? '先天無明元神、暗藏於後天，需靠後天修煉補益' : '命局無元神，凡事需付出加倍努力方成大器')}</div>
        `;

        // 生加克減暗藏五行
        const hiddenPairs = [];
        const hiddenClashAlerts = [];
        for (let i = 0; i < 3; i++) {
          const a = innateClean[i], b = innateClean[i + 1];
          const rel = analyzePairRelation(a, b);
          let hNum, hOp, rawSum = a + b;
          if (rel.isPositive) {
            hNum = rawSum > 12 ? (rawSum - 12) : rawSum;
            hOp = rawSum > 12 ? `${a}+${b}=${rawSum}→${hNum}` : `${a}+${b}=${hNum}`;
          } else {
            hNum = Math.abs(a - b) || 12;
            hOp = `|${a}-${b}|=${hNum}`;
          }
          const hInfo = BASE_NUMBERS[hNum];
          hiddenPairs.push(`${a}-${b} 暗藏 <strong>${hNum}（${hInfo.element}）</strong> [${hOp}]`);

          const relWithA = analyzePairRelation(hNum, a);
          const relWithB = analyzePairRelation(hNum, b);
          if (!relWithA.isPositive || !relWithB.isPositive) {
            hiddenClashAlerts.push(`相鄰 ${a}-${b} 表面${rel.label}，實則暗藏 <strong>${hNum}（${hInfo.element}）</strong> 與局中產生「${!relWithB.isPositive ? relWithB.label : relWithA.label}」，主表面和順背後暗藏自我施壓與內部拉扯`);
          }
        }
        document.getElementById('hiddenElementsSummary').innerHTML = hiddenPairs.join('<br/>');

        // 底層結構深度解讀
        const elCounts = { '木': 0, '火': 0, '土': 0, '金': 0, '水': 0 };
        innateClean.forEach(n => { elCounts[BASE_NUMBERS[n].element]++; });
        const dominantElEntry = Object.entries(elCounts).find(([, cnt]) => cnt >= 3);

        const deepInsights = [];
        if (rawYin === 4 && acquiredClean.every(n => BASE_NUMBERS[n].isYang)) {
          deepInsights.push(`• <strong>純陰先天配純陽後天（表裡極性反差）：</strong>先天四數全陰（共性與負異性），外在沉穩內斂、有話藏心裡；後天四數全陽（斥性與正異性），骨子裡主見極硬、關鍵時刻爆發力強。加上多變數 6 遇陰變陽，實屬「外柔內剛、不鳴則已」之格。`);
        } else if (rawYang === 4) {
          deepInsights.push(`• <strong>純陽四陽剛烈之局：</strong>先天四陽斥性強，為人直爽敢闖、行動力快，但處事易過剛或多次變動環境，宜剛中添柔。`);
        }
        if (dominantElEntry) {
          deepInsights.push(`• <strong>【${dominantElEntry[0]}】氣三聚（「三生一／三比和」過旺預警）：</strong>先天四柱出現三個${dominantElEntry[0]}（${dominantElEntry[1]}柱），依原典「生之過旺反為克，物極必反」，逢${dominantElEntry[0]}旺流年易觸發過燥焦慮與身體代謝失衡，亟需借流年與方位通關洩秀。`);
        }
        if (hiddenClashAlerts.length) {
          deepInsights.push(`• <strong>生加克減「暗藏數組」透視：</strong>${hiddenClashAlerts.join('；')}。`);
        }
        if (!deepInsights.length) {
          deepInsights.push(`• <strong>陰陽均衡互動結構：</strong>本命先天陰陽並濟、五行流通有度，遇流年引動時善用生合外應即可穩健推進。`);
        }
        document.getElementById('deepStructureInsights').innerHTML = `
          <div class="font-bold text-amber-950 text-xs sm:text-sm">【大師進階結構透視】</div>
          ${deepInsights.map(line => `<div>${line}</div>`).join('')}
        `;

        // 原典資料校驗與體質／風險自檢（依據潘福星《答疑一百一》＆江遠明《50秘招》）
        const auditItems = [];
        // 1. 排盤演算法校驗
        auditItems.push(`✅ <strong>排盤與作用律校驗通過：</strong>先天 ${innateRaw.join('-')}（${birthData.dayNum > 12 ? `日辰大於12依原典拆數為 ${dayExpanded.join('-')}，左接月柱、右接時柱` : '四柱皆 ≤12 直接對接'}），後天 ±6 對沖為 ${acquiredRaw.map(x => Array.isArray(x) ? x.join('-') : x).join('-')}；嚴格遵循「隔不作用、首尾作用、39歲前月柱當令、39歲後日柱當令」。`);

        // 2. 缺五行體質與飲食特徵（答疑 p.1）
        if (missingElements.length) {
          auditItems.push(`🌿 <strong>缺五行體質與飲食特徵校核：</strong>${missingElements.map(el => MISSING_EL_TRAITS[el]).join(' ')}`);
        } else {
          auditItems.push(`🌿 <strong>五行完整度校核：</strong>先後天五行齊全無明顯缺行，體質底盤較為均衡。`);
        }

        // 3. 手術開刀標誌檢核（答疑 p.32：木克土、火克金）
        const surgeryPairs = [];
        for (let i = 0; i < 3; i++) {
          const kIn = `${innateClean[i]}-${innateClean[i + 1]}`;
          const kAcq = `${acquiredClean[i]}-${acquiredClean[i + 1]}`;
          if (SURGERY_CLASH_SET.has(kIn)) surgeryPairs.push(`先天 ${kIn}`);
          if (SURGERY_CLASH_SET.has(kAcq)) surgeryPairs.push(`後天 ${kAcq}`);
        }
        auditItems.push(surgeryPairs.length
          ? `🩺 <strong>手術開刀標誌檢核（木克土／火克金）：</strong>偵測到 ${surgeryPairs.join('、')}，傳統數術列為手術或外傷保養提醒訊號，逢對應流年宜定期體檢與謹慎防護。`
          : `🩺 <strong>手術開刀標誌檢核：</strong>先天與後天橫向均未見「木克土」或「火克金」開刀標誌，整體平安底質良好（僅須留意大於13之和數拆解暗藏，如 7+8=15 拆 1-10-5 後天見 4-11 時多注意筋骨與腸胃保養）。`);

        // 4. 防小人檢核（江遠明 50 秘招 p.11：下克上、外克內）
        const villainAlerts = [];
        if (r2.type === 'ke-up') villainAlerts.push(`月日 ${innateClean[1]}-${innateClean[2]} 呈下克上（防 ${BASE_NUMBERS[innateClean[2]].dir} 方／${BASE_NUMBERS[innateClean[2]].zodiac} 年月小人）`);
        if (r3.type === 'ke-up') villainAlerts.push(`日時 ${innateClean[2]}-${innateClean[3]} 呈下克上（防 ${BASE_NUMBERS[innateClean[3]].dir} 方／${BASE_NUMBERS[innateClean[3]].zodiac} 年月下屬或晚輩搗鬼）`);
        auditItems.push(villainAlerts.length
          ? `🛡️ <strong>防小人檢核（下克上／外克內）：</strong>${villainAlerts.join('；')}。`
          : `🛡️ <strong>防小人檢核：</strong>本命月日、日時未見「下克上」小人暗算結構，平時人際關係相對單純，僅在流年相克時多留心合約細節即可。`);

        const auditBox = document.getElementById('verificationAuditBox');
        if (auditBox) {
          auditBox.innerHTML = `
            <div class="font-bold text-emerald-950 text-xs sm:text-sm">【原典資料校驗與體質／風險自檢報告】</div>
            ${auditItems.map(line => `<div>${line}</div>`).join('')}
          `;
        }

        // 渲染三角疊層圖
        const triData = buildTriangleLayers(innateRaw);
        renderTriangleVisual(triData);

        // 渲染五大維度深度分析
        renderFivePillarsAnalysis({
          birthData,
          gender: currentState.gender,
          innateClean,
          acquiredClean,
          realSet,
          missingElements,
          rawYang,
          rawYin,
          isPost39,
          rulingInnate,
          rulingAcquired,
          rulingInfo,
          targetYear,
          nominalAge,
          taiseiInnate,
          taiseiAcquired,
          taiseiStem,
          taiseiBranch,
          taiseiZodiac,
          taiseiInfo,
          r1, r2, r3, ar1, ar2, ar3
        });

        // 渲染大運與流年流月
        renderLuckCyclesAndAnnual({
          birthData,
          innateClean,
          acquiredClean,
          realSet,
          isPost39,
          rulingInnate,
          rulingAcquired,
          targetYear,
          nominalAge,
          taiseiInnate,
          taiseiAcquired,
          taiseiStem,
          taiseiBranch,
          taiseiZodiac
        });

        // 渲染自動對照 169 卦
        renderMatchedHexagrams(innateClean, acquiredClean, taiseiInnate, rulingInnate);

        // 渲染第五頁籤：趨吉避凶、陽宅忌物與跨體系驗證
        renderRemediesAndCrossSystem({
          birthData,
          innateClean,
          acquiredClean,
          realArr,
          missingElements,
          rulingInnate,
          rulingInfo,
          targetYear,
          taiseiInnate,
          taiseiInfo
        });

      } catch (err) {
        console.error(err);
        showToast('排盤計算發生異常：' + (err && err.message ? err.message : '請確認輸入格式是否正確。'), true);
      }
    }

    function renderRemediesAndCrossSystem(ctx) {
      const { birthData, innateClean, realArr, missingElements, rulingInfo } = ctx;

      const yuanShenEl = Object.keys(SHENG_MAP).find(k => SHENG_MAP[k] === rulingInfo.element);
      const xieXiuEl = SHENG_MAP[rulingInfo.element];
      const wealthEl = KE_MAP[rulingInfo.element];

      const elColorMap = {
        '木': '綠色、紫色（4為紫、5為綠，補元神與決斷毅力）',
        '火': '紅色、少紅色（6為少紅、7為老紅，增溫助勢）',
        '土': '黃色、白色（原典3陽土為白、8為少黃、9為老黃，穩固聚庫）',
        '金': '黑色、銀灰金屬色（原典10陰金為少黑、11陽金為老黑，通關生水）',
        '水': '青色、藍色、棕色（1為青、2為藍、12為棕，潤燥生智）'
      };
      const badEl = Object.keys(KE_MAP).find(k => KE_MAP[k] === rulingInfo.element);
      const dirByEl = el => Object.values(BASE_NUMBERS).filter(x => x.num > 0 && x.element === el).map(x => `${x.dir}(${x.num})`).join('、');

      const remedyCards = [
        {
          title: '一、幸運色譜與穿衣忌色',
          badge: '忌色相調理法',
          content: `
            <div><strong>• 核心補益色：</strong>優先選用【${elColorMap[yuanShenEl]}】${missingElements.includes('金') ? `，以及【${elColorMap['金']}】打通土金水循環` : ''}。</div>
            <div class="mt-1.5"><strong>• 避忌顏色：</strong>減少大面積穿戴克制當令數之【${badEl}行色系（${elColorMap[badEl].split('（')[0]}）】${innateClean.filter(n => BASE_NUMBERS[n].element === rulingInfo.element).length >= 3 ? `；因本命${rulingInfo.element}氣已極旺，亦忌大面積${elColorMap[rulingInfo.element].split('（')[0]}過燥` : ''}。</div>
          `
        },
        {
          title: '二、貴人、求財與避忌方位',
          badge: '地時方位借力',
          content: `
            <div><strong>• 貴人與發展首選：</strong>【${dirByEl(yuanShenEl)}】（生扶當令補元神），拓展合作與求職最易遇貴人提攜。</div>
            <div class="mt-1.5"><strong>• 求財與通關方位：</strong>【${dirByEl(xieXiuEl)}】或【${dirByEl(wealthEl)}】（求財宜見好就收、速戰速決）。</div>
            <div class="mt-1.5 text-red-800"><strong>• 禁去死地方位：</strong>避開【${dirByEl(badEl)}】方位做激進投資或重大決策。</div>
          `
        },
        {
          title: '三、日常開運數碼與合作屬相',
          badge: '人時磁場共振',
          content: `
            <div><strong>• 手機與常用尾號：</strong>宜選用生扶當令與通關之數組（如 ${Object.values(BASE_NUMBERS).filter(x => x.num > 0 && (x.element === yuanShenEl || x.element === xieXiuEl)).map(x => x.num).join('、')}），避開首尾相沖或八絕尾號。</div>
            <div class="mt-1.5"><strong>• 黃金合夥與貴人屬相：</strong>優先借重屬【${Object.values(BASE_NUMBERS).filter(x => x.num > 0 && (x.element === yuanShenEl || x.element === xieXiuEl)).map(x => `${x.zodiac}(${x.num})`).join('、')}】的夥伴，避開與年柱 ${innateClean[0]} 犯六沖（${BASE_NUMBERS[getAcquiredNum(innateClean[0])].zodiac}）或八絕者深度綁定。</div>
          `
        }
      ];

      document.getElementById('remedyCardsGrid').innerHTML = remedyCards.map(c => `
        <div class="rounded-xl border border-stone-200 bg-stone-50/70 p-4 space-y-2">
          <div class="flex items-center justify-between">
            <h4 class="font-serif-tc font-bold text-stone-900 text-sm">${c.title}</h4>
            <span class="px-2 py-0.5 rounded bg-red-800 text-white text-[10px] font-bold">${c.badge}</span>
          </div>
          <div class="text-xs text-stone-700 leading-relaxed">${c.content}</div>
        </div>
      `).join('');

      const tabooRows = realArr.map(n => {
        const t = FENGSHUI_TABOO_DB[n];
        const info = BASE_NUMBERS[n];
        const isInnate = innateClean.includes(n);
        return `
          <tr class="hover:bg-amber-50/40">
            <td class="p-2.5 font-bold whitespace-nowrap">
              <span class="px-2 py-0.5 rounded border text-xs ${info.elClass}">${n}・${t.dir}</span>
              <div class="text-[10px] text-stone-500 mt-0.5">${isInnate ? '先天實數（影響顯著）' : '後天對沖實數'}</div>
            </td>
            <td class="p-2.5 text-stone-700">${t.badObj}</td>
            <td class="p-2.5 text-stone-700">${info.element}行物象忌放【${t.wrongPlace}】</td>
            <td class="p-2.5 font-bold text-red-800 whitespace-nowrap">${t.deadDir}</td>
          </tr>
        `;
      }).join('');

      document.getElementById('fengshuiTabooContainer').innerHTML = `
        <table class="w-full text-left border-collapse text-xs sm:text-sm">
          <thead>
            <tr class="bg-stone-800 text-amber-50">
              <th class="p-2.5 rounded-tl-lg whitespace-nowrap">命盤實數與宮位</th>
              <th class="p-2.5">該方位絕對不可擺放之「對立忌物」</th>
              <th class="p-2.5">本數代表物體忌放錯之方位</th>
              <th class="p-2.5 rounded-tr-lg whitespace-nowrap">禁去死地方位</th>
            </tr>
          </thead>
          <tbody class="divide-y divide-stone-200">${tabooRows}</tbody>
        </table>
      `;

      let solarDigits = '';
      if (currentState.calType === 'solar') {
        solarDigits = document.getElementById('solarDateInput').value.replace(/-/g, '');
      } else {
        solarDigits = `${String(birthData.lunarYear).padStart(4, '0')}${String(birthData.monthNum).padStart(2, '0')}${String(birthData.dayNum).padStart(2, '0')}`;
      }

      const digitsArr = solarDigits.split('').map(Number).filter(n => !isNaN(n));
      const rawSum = digitsArr.reduce((acc, v) => acc + v, 0);
      const reduceNum = num => {
        let cur = num;
        while (cur > 9) {
          cur = String(cur).split('').reduce((a, b) => a + Number(b), 0);
        }
        return cur;
      };
      const lifePath = reduceNum(rawSum);
      const dayDigits = solarDigits.slice(6, 8).split('').map(Number).filter(n => !isNaN(n));
      const birthdayNum = reduceNum(dayDigits.reduce((a, b) => a + b, 0));

      const gridCounts = {};
      for (let i = 1; i <= 9; i++) gridCounts[i] = 0;
      digitsArr.forEach(d => { if (d >= 1 && d <= 9) gridCounts[d]++; });
      String(rawSum).split('').map(Number).forEach(d => { if (d >= 1 && d <= 9) gridCounts[d]++; });
      gridCounts[lifePath]++;
      const missingLP = Object.entries(gridCounts).filter(([, c]) => c === 0).map(([k]) => k);
      const strongLP = Object.entries(gridCounts).filter(([, c]) => c >= 2).map(([k, c]) => `${k}(${c}圈)`);

      const seq = solarDigits.startsWith('1') ? solarDigits.slice(1) : solarDigits;
      const starPairs = [];
      for (let i = 0; i < seq.length - 1; i++) {
        const pair = seq.slice(i, i + 2);
        if (EIGHT_STARS_MAP[pair]) {
          starPairs.push(`<code class="px-1 py-0.5 rounded bg-amber-100 text-amber-900 font-bold">${pair}</code>：${EIGHT_STARS_MAP[pair]}`);
        } else if (pair.includes('0')) {
          starPairs.push(`<code class="px-1 py-0.5 rounded bg-amber-100 text-amber-900 font-bold">${pair}</code>：伏位（含0隱性蓄力、能量延續）`);
        }
      }

      document.getElementById('crossSystemGrid').innerHTML = `
        <div class="rounded-xl border border-sky-200 bg-sky-50/40 p-4 space-y-2 text-xs sm:text-sm text-stone-700 leading-relaxed">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <h4 class="font-serif-tc font-bold text-sky-950">畢達哥拉斯西方生命靈數（基準：${solarDigits}）</h4>
            <span class="px-2.5 py-0.5 rounded-full bg-sky-800 text-white text-xs font-bold">主命數 ${lifePath}（總和 ${rawSum}）</span>
          </div>
          <p>${LIFE_PATH_DESC[lifePath] || ''}</p>
          <div><strong>• 外顯生日數：</strong>${birthdayNum} 號特質。</div>
          <div><strong>• 九宮格能量集中數：</strong>${strongLP.length ? strongLP.join('、') : '分布平均'}。</div>
          <div><strong>• 九宮格空缺課題數：</strong>${missingLP.length ? missingLP.join('、') + '（後天宜刻意練習對應之柔軟表達與彈性）' : '全數具備'}。</div>
        </div>

        <div class="rounded-xl border border-amber-200 bg-amber-50/40 p-4 space-y-2 text-xs sm:text-sm text-stone-700 leading-relaxed">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <h4 class="font-serif-tc font-bold text-amber-950">八星數字能量磁場（生辰碼 ${solarDigits}）</h4>
            <span class="px-2.5 py-0.5 rounded-full bg-amber-800 text-white text-xs font-bold">八星交叉印證</span>
          </div>
          <ul class="list-disc pl-4 space-y-1 text-xs">
            ${starPairs.map(sp => `<li>${sp}</li>`).join('')}
          </ul>
          <p class="text-xs text-stone-500 pt-1">註：八星能量顯示之性格內斂蓄勢（伏位）與口直心快防是非（禍害），可與八字神數先後天結構互相參照。</p>
        </div>
      `;
    }

    function renderFivePillarsAnalysis(ctx) {
      const {
        gender, innateClean, acquiredClean, realSet, missingElements,
        rawYang, rawYin, isPost39, rulingInnate, rulingAcquired, rulingInfo,
        targetYear, nominalAge, taiseiInnate, taiseiAcquired, taiseiStem, taiseiBranch, taiseiInfo,
        r1, r2, r3
      } = ctx;

      const isMale = gender === 'male';
      const taiseiIsReal = realSet.has(taiseiInnate);
      const taiseiVsRulingInnate = analyzePairRelation(taiseiInnate, rulingInnate);
      const taiseiVsRulingAcq = analyzePairRelation(taiseiAcquired, rulingAcquired);
      const taiseiVsYear = analyzePairRelation(taiseiInnate, innateClean[0]);

      const shengRulingEl = Object.keys(SHENG_MAP).find(k => SHENG_MAP[k] === rulingInfo.element);
      const goodDirs = Object.values(BASE_NUMBERS)
        .filter(x => x.num > 0 && x.element === shengRulingEl)
        .map(x => `${x.dir}(${x.num})`)
        .join('、');

      document.getElementById('fivePillarsHeaderDesc').textContent =
        `${isMale ? '乾造（男）' : '坤造（女）'}・先天 ${innateClean.join('-')}・後天 ${acquiredClean.join('-')}・${targetYear} ${taiseiStem}${taiseiBranch}年（虛歲 ${nominalAge} 歲，當令數 ${rulingInnate}）`;

      const posNumbers = innateClean.filter(n => [1, 4, 7, 10].includes(n));
      const hasWaterInnate = innateClean.some(n => BASE_NUMBERS[n].element === '水');
      const hasWaterAcquired = acquiredClean.some(n => BASE_NUMBERS[n].element === '水');
      const careerBirth = `先天占 ${posNumbers.length} 個四正數（${posNumbers.length ? posNumbers.join('、') : '全八斜'}），` +
        (posNumbers.includes(innateClean[1])
          ? `月柱占四正之 ${innateClean[1]}，主為人正派有原則、具備核心管理或正職決策權；`
          : `月柱占八斜之 ${innateClean[1]}，適合企業管理、專業技術深耕或獨立經商創業；`) +
        (hasWaterInnate
          ? `先天見明文曲水，早年悟性與學業運佳；`
          : (hasWaterAcquired ? `先天不見明水、文曲星暗藏於後天（${acquiredClean.filter(n => BASE_NUMBERS[n].element === '水').join('、')}），早年求學須靠加倍苦功，越進入實戰專業領域越能發揮才華。` : `全盤缺水，宜走實務技術路線。`)) +
        (r1.type === 'sheng-down' || r1.type === 'same' ? `年月「${r1.label}」，職場易得長輩與上司器重提拔。` : `年月「${r1.label}」，職場起步須憑個人實力突破，不依賴祖蔭。`);

      const careerMajor = isPost39
        ? `【當前大運（41–60歲・日柱 ${innateClean[2]} 運）】當令數已交棒給日柱 ${innateClean[2]}（${BASE_NUMBERS[innateClean[2]].element}），${r2.type === 'sheng-down' || r3.type === 'sheng-up' ? '獲相鄰宮位生扶，步入掌實權、建立個人品牌與團隊威望的黃金期。' : '為獨立承擔重責、整合資源的關鍵二十年。'}`
        : `【當前大運（21–40歲・月柱 ${innateClean[1]} 運）】現處月柱 ${innateClean[1]} 當令階段，${r2.type === 'sheng-down' ? '月柱向外生日柱，屬於高強度輸出、打基礎累積口碑的耕耘期，40歲後交入日柱大運將迎來明顯躍升。' : '處於能力鍛鍊與平台打磨階段，宜深耕核心專業。'}`;

      const careerAnnual = `【${targetYear} ${taiseiStem}${taiseiBranch}年（太歲 ${taiseiInnate}・${taiseiIsReal ? '實數歸位' : '虛數作用'}）】太歲與當令數 ${rulingInnate} 形成「${taiseiVsRulingInnate.label}」，後天「${taiseiVsRulingAcq.label}」。` +
        (taiseiVsRulingInnate.isPositive
          ? `今年事業能見度與貴人助力走高，利於主動爭取專案或展現專業；`
          : `今年工作壓力與外部變動較大，遇制度或上級調整宜以柔克剛、忌正面硬碰；`) +
        `事業貴人與拓展首選【${goodDirs}】方位。`;

      const hasEarthTreasury = innateClean.includes(8) || innateClean.includes(9);
      const wealthElement = KE_MAP[rulingInfo.element];
      const wealthBirth = (hasEarthTreasury
        ? `命盤自帶土庫（${innateClean.filter(n => n === 8 || n === 9).join('、')}），屬於「有財庫、能蓄財」之底質；`
        : `先天無土庫，屬於「流動生財、靠技術與周轉獲利」之結構；`) +
        `以當令數 ${rulingInnate}（${rulingInfo.element}）論，財星五行為【${wealthElement}】` +
        (missingElements.includes(wealthElement) ? `（本盤先天缺${wealthElement}，財星暗藏於流年與後天，屬於先耕耘後收割、中晚年開庫之格）。` : `（局中自帶財星氣場，具備敏銳商業嗅覺）。`) +
        (innateClean.includes(6) || innateClean.includes(7) ? `局中火氣較旺，花錢爽快大方、財來財去速度較快，宜透過定存或不動產鎖住盈餘。` : `理財態度較為務實審慎。`);

      const wealthMajor = isPost39
        ? `【當前大運（日柱 ${innateClean[2]} 運）】40歲後轉入日柱當令，${innateClean[2] === 8 || innateClean[2] === 9 ? '正好坐穩財庫大運，前期累積的人脈與專業全面變現，資產穩健攀升。' : '求財重心轉向穩健收成與資源整合。'}`
        : `【當前大運（月柱 ${innateClean[1]} 運）】40歲前重在能力變現與原始積累，資金周轉與開銷較大，忌盲目高槓桿擴張或替人作保。`;

      const wealthAnnual = `【${targetYear} 流年財運】流年太歲 ${taiseiInnate}（${taiseiInfo.element}）` +
        (taiseiVsRulingInnate.type === 'sheng-up' || taiseiVsRulingInnate.type === 'same'
          ? `生助或比和當令數，正財與專案收入穩中有升；惟若後天逢沖克，進財雖快開支亦多，務必做好現金流規劃。`
          : (taiseiVsRulingInnate.type === 'ke-down'
            ? `為當令數向外克財（日主克財），有主動求財與開拓新財源之機，但過程較費心力。`
            : `對當令數產生洩耗或克制，今年理財宜守不宜攻，嚴防衝動投資或借貸糾紛。`));

      const clashNotes = [];
      if (!r1.isPositive) clashNotes.push(`年月「${r1.label}」主上三元（頭腦、五官、頸肩）`);
      if (!r2.isPositive) clashNotes.push(`月日「${r2.label}」主中三元（心肺、肝膽、脾胃）`);
      if (!r3.isPositive) clashNotes.push(`日時「${r3.label}」主下三元（腰腎、泌尿、下肢）`);
      const vertClashes = [];
      for (let i = 0; i < 4; i++) {
        const vr = analyzePairRelation(innateClean[i], acquiredClean[i]);
        if (!vr.isPositive) vertClashes.push(`${innateClean[i]}-${acquiredClean[i]}（${vr.label}）`);
      }

      const healthBirth = `本命實數臟腑對應：${innateClean.map(n => `${n}(${BASE_NUMBERS[n].body.split('、')[0]})`).join('、')}。` +
        (clashNotes.length ? `橫向相克留意：${clashNotes.join('；')}。` : `先天橫向全盤無明克，底盤抗災與壽元基礎厚實；`) +
        (vertClashes.length ? `縱向先後天暗藏對沖：${vertClashes.join('、')}，逢相應流年須防波動。` : ``) +
        (missingElements.length ? `五行缺【${missingElements.join('、')}】，對應須多保養${missingElements.includes('木') ? '肝膽疏泄與筋骨' : ''}${missingElements.includes('金') ? '肺經呼吸與骨骼' : ''}${missingElements.includes('水') ? '腎經與精神睡眠' : ''}${missingElements.includes('火') ? '心血管與循環' : ''}${missingElements.includes('土') ? '脾胃消化' : ''}。` : ``);

      const healthMajor = isPost39
        ? `【當前大運保養重點】中壯年行日柱 ${innateClean[2]} 運，重心落於中下三元（${BASE_NUMBERS[innateClean[2]].body}），宜保持規律作息與適度運動。`
        : `【當前大運保養重點】青壯年行月柱 ${innateClean[1]} 運，重心落於中三元（${BASE_NUMBERS[innateClean[1]].body}），切忌長期熬夜透支。`;

      const healthAnnual = `【${targetYear} 流年健康提醒】太歲 ${taiseiInnate}（${taiseiInfo.element}）引動${taiseiInfo.body}，` +
        (taiseiVsRulingInnate.isPositive && taiseiVsRulingAcq.isPositive
          ? `全年氣場平和，維持正常作息即可。`
          : `流年帶有沖克張力，日常須特別留意${rulingInfo.health}及${taiseiInfo.health}之保養，出行注意交通安全。`);

      const romancePatterns = [];
      for (let i = 0; i < 3; i++) {
        const k = `${innateClean[i]}-${innateClean[i + 1]}`;
        if (GOOD_MARRIAGE_SET.has(k)) romancePatterns.push(`${k}（好夫妻正緣密碼）`);
        if (ROMANCE_FLOW_SET.has(k)) romancePatterns.push(`${k}（異性魅力與桃花密碼）`);
        if (BA_JUE_SET.has(k) || LIU_CHONG_SET.has(k)) romancePatterns.push(`${k}（感情磨合沖絕）`);
      }

      const yinYangMarriageNote = isMale
        ? (rawYin >= 3 ? `男命先天占 ${rawYin} 陰（陰多內斂），性格深沉慢熱、有話易悶在心裡，早年談婚易成成敗敗、宜晚婚；但夫妻宮相生代表婚後重責任、疼惜伴侶。` : `男命陽氣較足，感情表達較直接主動，宜多傾聽伴侶感受。`)
        : (rawYang >= 3 ? `女命先天占 ${rawYang} 陽（陽剛能幹），獨立自主、事業心強，宜配性格溫和包容之伴侶，晚婚更為穩固。` : `女命陰柔氣質佳，重情顧家，具旺夫相助之底質。`);

      const marriageBirth = `${yinYangMarriageNote}` +
        (romancePatterns.length ? `局中顯現關鍵情感數組：${romancePatterns.join('、')}。` : `夫妻宮（月日 ${innateClean[1]}-${innateClean[2]}）呈現「${r2.label}」，無先天硬性克絕基因，感情重在日常坦誠溝通。`);

      const marriageMajor = isPost39
        ? `【當前大運（日柱夫妻宮 ${innateClean[2]} 當令）】40歲後正行夫妻宮本位大運，感情與家庭氣場趨於穩定落實，利於成家立業與長期經營。`
        : `【當前大運（月柱 ${innateClean[1]} 當令）】40歲前尚在自我打拼與磨合期，感情節奏較受事業變動影響。`;

      const upcomingGoodYears = [];
      for (let y = targetYear; y <= targetYear + 6; y++) {
        const tNum = ((y - 4) % 12 + 12) % 12 + 1;
        const tAcq = getAcquiredNum(tNum);
        const ageAtY = y - ctx.birthData.lunarYear + 1;
        const rAtY = ageAtY >= 40 ? innateClean[2] : innateClean[1];
        const rAcqAtY = ageAtY >= 40 ? acquiredClean[2] : acquiredClean[1];
        const rel1 = analyzePairRelation(tNum, rAtY);
        const rel2 = analyzePairRelation(tAcq, rAcqAtY);
        if (rel1.isPositive && rel2.isPositive && (tNum === innateClean[2] || BASE_NUMBERS[tNum].isYang !== BASE_NUMBERS[rAtY].isYang)) {
          upcomingGoodYears.push(`${y}${ZODIACS[tNum - 1]}年(${tNum})`);
        }
      }

      const yearNum = innateClean[0];
      const compatibleZodiacs = Object.values(BASE_NUMBERS)
        .filter(x => x.num > 0 && x.num !== yearNum && !LIU_CHONG_SET.has(`${yearNum}-${x.num}`) && !BA_JUE_SET.has(`${yearNum}-${x.num}`))
        .filter(x => SHENG_MAP[x.element] === rulingInfo.element || SHENG_MAP[rulingInfo.element] === x.element || x.element === rulingInfo.element)
        .map(x => `${x.zodiac}(${x.num})`)
        .join('、');

      const marriageAnnual = `【${targetYear} 流年姻緣】太歲 ${taiseiInnate} 與當令數 ${rulingInnate} 為「${taiseiVsRulingInnate.label}」` +
        (taiseiVsRulingInnate.isPositive && taiseiVsRulingAcq.isPositive
          ? `（先後天皆順），今年異性緣與社交互動活躍，利於認識合拍對象或推進感情定案；`
          : `（先後天帶沖克阻力），今年感情易因現實忙碌或溝通誤會拉鋸，宜放慢腳步磨合；`) +
        `未來幾年重點正緣窗口：【${upcomingGoodYears.slice(0, 3).join('、') || '逢土金相生之年'}】。速配屬相參考：【${compatibleZodiacs}】。`;

      const childElement = SHENG_MAP[rulingInfo.element];
      const childBirth = `依六親十神定位，以當令數 ${rulingInnate}（${rulingInfo.element}）所生之【${childElement}】為子女星，同時以時柱 ${innateClean[3]}（${BASE_NUMBERS[innateClean[3]].element}・後天 ${acquiredClean[3]}）為子孫宮。` +
        `日柱與時柱呈現「${r3.label}」` +
        (r3.isPositive
          ? `，主中晚年與子女緣分深厚、親子溝通順暢，晚輩貼心且能得子女之福。`
          : `，主親子觀念較有代溝，教育宜多用鼓勵溝通、少用高壓管教。`) +
        `另年柱 ${innateClean[0]} 代表父母長輩，與月柱「${r1.label}」${r1.isPositive ? '，主與原生家庭及長輩關係和睦得助。' : '，主早年獨立離家發展更為有利。'}`;

      const childMajor = `【大運六親重心】61歲後行時柱 ${innateClean[3]} 子孫宮大運，${r3.isPositive ? '晚年精力充沛、含飴弄孫、家運安穩。' : '晚年宜保持個人興趣與財務獨立，各自安好最吉。'}`;

      const childAnnual = `【${targetYear} 流年家庭與防小人】流年太歲 ${taiseiInnate} 與年柱 ${innateClean[0]} 呈現「${taiseiVsYear.label}」` +
        (taiseiVsYear.isClash || taiseiVsYear.isJue
          ? `（太歲沖克年柱），今年須多關心家中長輩健康，並防範外部小人是非；`
          : `，家中長輩與家庭整體氣場平穩；`) +
        `日常拓展人脈宜多親近【${goodDirs}】方之貴人。`;

      const pillarsData = [
        { title: '一、事業官運與學業文途', icon: '🏛️', accent: 'border-red-800', birth: careerBirth, major: careerMajor, annual: careerAnnual },
        { title: '二、財運財庫與投資理財', icon: '💰', accent: 'border-amber-600', birth: wealthBirth, major: wealthMajor, annual: wealthAnnual },
        { title: '三、健康病理與三元調理', icon: '🌿', accent: 'border-emerald-700', birth: healthBirth, major: healthMajor, annual: healthAnnual },
        { title: '四、姻緣桃花與合婚配對', icon: '💞', accent: 'border-rose-600', birth: marriageBirth, major: marriageMajor, annual: marriageAnnual },
        { title: '五、子女六親與家庭助力', icon: '🏡', accent: 'border-sky-700', birth: childBirth, major: childMajor, annual: childAnnual }
      ];

      document.getElementById('fivePillarsContainer').innerHTML = pillarsData.map((item, idx) => `
        <article class="bg-white rounded-2xl shadow-sm border border-stone-200 border-t-4 ${item.accent} p-5 space-y-3 ${idx === 4 ? 'md:col-span-2' : ''}">
          <h4 class="font-serif-tc text-base sm:text-lg font-bold text-stone-900 flex items-center gap-2">
            <span>${item.icon}</span>
            <span>${item.title}</span>
          </h4>
          <div class="space-y-2.5 text-xs sm:text-sm text-stone-700 leading-relaxed">
            <div class="bg-stone-50 rounded-xl p-3 border border-stone-200/70">
              <span class="inline-block px-2 py-0.5 rounded bg-stone-800 text-amber-100 text-[11px] font-bold mb-1">先天本命底質</span>
              <p>${item.birth}</p>
            </div>
            <div class="bg-amber-50/50 rounded-xl p-3 border border-amber-200/60">
              <span class="inline-block px-2 py-0.5 rounded bg-amber-800 text-white text-[11px] font-bold mb-1">大運階段走勢</span>
              <p>${item.major}</p>
            </div>
            <div class="bg-red-50/40 rounded-xl p-3 border border-red-200/60">
              <span class="inline-block px-2 py-0.5 rounded bg-red-800 text-white text-[11px] font-bold mb-1">${targetYear} 流年應驗</span>
              <p>${item.annual}</p>
            </div>
          </div>
        </article>
      `).join('');
    }

    function renderLuckCyclesAndAnnual(ctx) {
      const {
        birthData, innateClean, acquiredClean, realSet,
        isPost39, rulingInnate, rulingAcquired,
        targetYear, nominalAge, taiseiInnate, taiseiAcquired, taiseiStem, taiseiBranch, taiseiZodiac
      } = ctx;

      document.getElementById('currentAgeBadge').textContent = `${targetYear}年・虛歲 ${nominalAge} 歲（${isPost39 ? '日柱當令期' : '月柱當令期'}）`;

      const y0 = birthData.lunarYear;
      const cycles = [
        {
          step: '第一大運（0–20歲・青年期）',
          years: `${y0} — ${y0 + 19} 年`,
          inNum: innateClean[0], acqNum: acquiredClean[0],
          isCurrent: nominalAge <= 20,
          desc: '以年柱為運，主原生家庭庇護、早年學業基礎與性格養成。'
        },
        {
          step: '第二大運（21–40歲・中青年期）',
          years: `${y0 + 20} — ${y0 + 39} 年`,
          inNum: innateClean[1], acqNum: acquiredClean[1],
          isCurrent: nominalAge >= 21 && nominalAge <= 40,
          desc: '39歲前以月柱為本人當令數；35歲為力往上使轉往下使之關鍵轉折點。'
        },
        {
          step: '第三大運（41–60歲・中壯年期）',
          years: `${y0 + 40} — ${y0 + 59} 年`,
          inNum: innateClean[2], acqNum: acquiredClean[2],
          isCurrent: nominalAge >= 41 && nominalAge <= 60,
          desc: '39歲後正式交棒給日柱夫妻宮為當令數，進入人生事業定型與財庫收成期。'
        },
        {
          step: '第四大運（61–80歲・晚年期）',
          years: `${y0 + 60} — ${y0 + 79} 年`,
          inNum: innateClean[3], acqNum: acquiredClean[3],
          isCurrent: nominalAge >= 61,
          desc: '以時柱子孫宮為運，主晚年威望、身心休養與子女晚輩緣分。'
        }
      ];

      document.getElementById('majorLuckGrid').innerHTML = cycles.map(c => {
        const info = BASE_NUMBERS[c.inNum];
        const acqInfo = BASE_NUMBERS[c.acqNum];
        return `
          <div class="rounded-xl border ${c.isCurrent ? 'border-red-700 bg-red-50/40 ring-2 ring-red-700/20' : 'border-stone-200 bg-stone-50/60'} p-4 flex flex-col justify-between space-y-2.5">
            <div>
              <div class="flex items-center justify-between gap-1">
                <span class="text-xs font-bold text-stone-800">${c.step}</span>
                ${c.isCurrent ? '<span class="px-2 py-0.5 rounded-full bg-red-800 text-white text-[10px] font-bold">當前大運</span>' : ''}
              </div>
              <div class="text-[11px] text-stone-500 mt-0.5">${c.years}</div>
              <div class="mt-2 flex items-baseline gap-2">
                <span class="font-serif-tc text-2xl font-black text-red-900">${c.inNum}</span>
                <span class="px-2 py-0.5 rounded text-[11px] font-bold border ${info.elClass}">${info.branch}・${info.element}</span>
                <span class="text-xs text-stone-500">後天 ${c.acqNum}(${acqInfo.element})</span>
              </div>
            </div>
            <p class="text-xs text-stone-600 leading-relaxed pt-2 border-t border-stone-200/70">${c.desc}</p>
          </div>
        `;
      }).join('');

      const taiseiInfo = BASE_NUMBERS[taiseiInnate];
      const isReal = realSet.has(taiseiInnate);
      document.getElementById('annualLuckTitle').textContent =
        `${targetYear} ${taiseiStem}${taiseiBranch}${taiseiZodiac}年（太歲 ${taiseiInnate}・${taiseiInfo.element}／後天 ${taiseiAcquired}）流年與十二流月詳解`;
      document.getElementById('annualLuckSubtitle').textContent =
        `流年屬性：${isReal ? '【實數歸位】本命盤原局自帶數字到位，吉凶應驗顯著' : '【虛數作用】本命盤外之流動太歲，直接與當令數 ' + rulingInnate + ' 發生生克'}`;

      const quickYears = [2025, 2026, 2027, 2028, 2029, 2030, 2031];
      const quickContainer = document.getElementById('quickYearButtons');
      quickContainer.innerHTML = quickYears.map(yr => `
        <button type="button" data-quick-year="${yr}"
          class="quick-year-btn px-2.5 py-1 rounded-lg text-xs font-bold border transition cursor-pointer ${yr === targetYear ? 'bg-red-800 text-white border-red-800' : 'bg-stone-100 text-stone-700 border-stone-300 hover:bg-stone-200'}">
          ${yr}
        </button>
      `).join('');
      quickContainer.querySelectorAll('.quick-year-btn').forEach(btn => {
        btn.addEventListener('click', () => {
          document.getElementById('targetYearInput').value = btn.dataset.quickYear;
          runCalculation();
        });
      });

      const relInnate = analyzePairRelation(taiseiInnate, rulingInnate);
      const relAcq = analyzePairRelation(taiseiAcquired, rulingAcquired);
      const relFirstLast = analyzePairRelation(taiseiInnate, innateClean[0]);

      document.getElementById('annualLuckSummaryCard').innerHTML = `
        <div class="grid grid-cols-1 md:grid-cols-3 gap-3 text-xs sm:text-sm">
          <div class="bg-white p-3 rounded-lg border border-stone-200">
            <div class="font-bold text-stone-800 mb-1">1. 太歲與當令數（${rulingInnate}）作用</div>
            <div>先天：<strong>${relInnate.label}</strong>；後天：<strong>${relAcq.label}</strong>。${relInnate.isPositive && relAcq.isPositive ? '屬「先後天皆順」之吉利流年。' : (relInnate.isPositive ? '屬「先天順、後天帶克」，外顯有機會但須防細節與現金流波動。' : '屬「太歲克衝當令」，凡事以穩健防守、借貴人通關為上。')}</div>
          </div>
          <div class="bg-white p-3 rounded-lg border border-stone-200">
            <div class="font-bold text-stone-800 mb-1">2. 首尾作用與太歲年柱關係</div>
            <div>流年 ${taiseiInnate} 與年柱 ${innateClean[0]} 形成<strong>「${relFirstLast.label}」</strong>。${relFirstLast.isClash || relFirstLast.isJue ? '逢沖克年柱主當年有變動、遠行或須留意長輩與合同風險。' : '首尾和順，外部環境與長輩助力平穩。'}</div>
          </div>
          <div class="bg-white p-3 rounded-lg border border-stone-200">
            <div class="font-bold text-stone-800 mb-1">3. 流年趨吉配色與方位</div>
            <div>今年利往<strong>${taiseiInfo.dir}</strong>以外之相生方位拓展；日常穿搭可搭配能調和太歲${taiseiInfo.element}與本命之色系，保持作息規律。</div>
          </div>
        </div>
      `;

      const rowsHtml = LUNAR_MONTH_NAMES.map((mName, idx) => {
        const mNum = idx + 1;
        const mInfo = BASE_NUMBERS[mNum];
        const vsTaisei = analyzePairRelation(mNum, taiseiInnate);
        const vsRuling = analyzePairRelation(mNum, rulingInnate);
        const vsYear = analyzePairRelation(mNum, innateClean[0]);

        let advice = '';
        if (vsRuling.isPositive && vsTaisei.isPositive) {
          advice = `流月${mInfo.element}生助太歲與當令數，貴人運與執行力同步走強，利於推進核心業務、洽談合作與感情升溫。`;
        } else if (vsRuling.isClash || vsTaisei.isClash) {
          advice = `逢「${vsRuling.isClash ? vsRuling.label : vsTaisei.label}」（逢沖必動），計劃易有臨時變數或差旅調整，忌與人爭執及衝動大額投資，注意作息與交通。`;
        } else if (vsRuling.isJue || vsYear.isJue) {
          advice = `暗引八絕數組，工作與人際易生隱性壓力或合同細節疏漏，重要決策宜延後或請貴人居中協調，保養${mInfo.body.split('、')[0]}。`;
        } else if (!vsRuling.isPositive) {
          advice = `流月對當令數產生「${vsRuling.label}」，業務推進較費心力、開銷偏多，宜穩守本業、收斂戰線，注意${mInfo.health}。`;
        } else {
          advice = `整體氣場平穩中有推進動能，適合按部就班落實既定目標，日常保持飲食清淡與情緒平和。`;
        }

        return `
          <tr class="hover:bg-amber-50/40 transition">
            <td class="p-2.5 font-bold text-stone-800 whitespace-nowrap">${mName}</td>
            <td class="p-2.5 whitespace-nowrap">
              <span class="px-2 py-0.5 rounded border text-xs font-bold ${mInfo.elClass}">${mNum}・${mInfo.branch}${mInfo.element}</span>
            </td>
            <td class="p-2.5 whitespace-nowrap">
              <span class="inline-block px-2 py-0.5 rounded border text-[11px] font-bold ${vsRuling.badgeClass} mr-1">對當令:${vsRuling.label}</span>
              <span class="inline-block px-2 py-0.5 rounded border text-[11px] font-bold ${vsTaisei.badgeClass}">對太歲:${vsTaisei.label}</span>
            </td>
            <td class="p-2.5 text-stone-700 leading-relaxed">${advice}</td>
          </tr>
        `;
      }).join('');

      document.getElementById('monthlyLuckTableBody').innerHTML = rowsHtml;
    }

    function renderMatchedHexagrams(innateClean, acquiredClean, taiseiInnate, rulingInnate) {
      const slots = [
        { tag: '先天年月卦（青年・事業根基）', u: innateClean[0], l: innateClean[1] },
        { tag: '先天月日卦（中年・核心夫妻宮）', u: innateClean[1], l: innateClean[2] },
        { tag: '先天日時卦（晚年・子女與歸宿）', u: innateClean[2], l: innateClean[3] },
        { tag: '先天首尾卦（年時總應）', u: innateClean[0], l: innateClean[3] },
        { tag: '後天年月卦（本質與結局）', u: acquiredClean[0], l: acquiredClean[1] },
        { tag: '後天月日卦（婚後與中晚實況）', u: acquiredClean[1], l: acquiredClean[2] },
        { tag: '後天日時卦（晚運最終落點）', u: acquiredClean[2], l: acquiredClean[3] },
        { tag: `流年交感卦（太歲 ${taiseiInnate} × 當令 ${rulingInnate}）`, u: taiseiInnate, l: rulingInnate }
      ];

      document.getElementById('matchedHexagramsGrid').innerHTML = slots.map(slot => {
        const hex = getHexagramData(slot.u, slot.l);
        return `
          <div class="rounded-xl border border-stone-200 bg-stone-50/70 p-4 space-y-3 flex flex-col justify-between">
            <div class="space-y-2.5">
              <div class="flex flex-wrap items-center justify-between gap-1">
                <span class="text-[11px] font-bold text-red-800">${slot.tag}</span>
                <div class="flex flex-wrap items-center gap-1">
                  <span class="px-2 py-0.5 rounded-full text-[10px] font-bold ${hex.isVerbatim ? 'bg-emerald-800 text-white' : 'bg-stone-200 text-stone-700'}">${hex.isVerbatim ? '✓ 原典校核' : '數理推演'}</span>
                  <span class="px-2 py-0.5 rounded-full border text-[10px] font-bold ${hex.guaNatureClass}">${hex.guaNature}</span>
                </div>
              </div>

              <div class="flex flex-wrap items-baseline justify-between gap-2">
                <h4 class="font-serif-tc text-base font-bold text-stone-900">${slot.u} — ${slot.l} ${hex.title}</h4>
                <span class="text-[11px] text-stone-500">後天對沖 ${hex.acqPair}（${hex.acqRel.label}）</span>
              </div>

              <blockquote class="p-2.5 rounded-lg bg-white border-l-4 border-red-800 font-serif-tc text-xs sm:text-sm text-stone-900 leading-relaxed">
                <div class="text-[10px] font-sans font-bold text-stone-400 mb-1">【斷曰詩訣】${hex.source}</div>
                「${hex.poem}」
              </blockquote>

              <div class="p-3 rounded-lg bg-amber-50/90 border border-amber-200/80 text-xs text-stone-800 leading-relaxed">
                <div class="font-bold text-amber-950 mb-1">💡 白話易明解說（${hex.guaNaturePlain}）</div>
                <p>${hex.plainExplain}</p>
              </div>
            </div>

            <div class="p-2.5 rounded-lg bg-emerald-50/70 border border-emerald-200/80 text-xs text-emerald-950 leading-relaxed">
              <strong>🎯 生活應用與建議：</strong>${hex.actionTips}
            </div>
          </div>
        `;
      }).join('');

      renderCustomHexagram();
    }

    function renderCustomHexagram() {
      const u = parseInt(document.getElementById('hexUpperSelect').value, 10) || 0;
      const l = parseInt(document.getElementById('hexLowerSelect').value, 10) || 0;
      const hex = getHexagramData(u, l);
      document.getElementById('customHexagramResult').innerHTML = `
        <div class="space-y-3">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <div class="flex flex-wrap items-center gap-2">
              <span class="font-serif-tc text-lg font-bold text-red-950">${u} — ${l} ${hex.title}</span>
              <span class="px-2 py-0.5 rounded-full border text-xs font-bold ${hex.guaNatureClass}">${hex.guaNature}</span>
              <span class="px-2 py-0.5 rounded-full text-[10px] font-bold ${hex.isVerbatim ? 'bg-emerald-800 text-white' : 'bg-stone-700 text-white'}">${hex.isVerbatim ? '✓ 原典校核詩訣' : '數理推演合成'}</span>
            </div>
            <span class="text-xs text-stone-600">先天關係：<strong>${hex.innateRel.label}</strong> ｜ 後天對沖：<strong>${hex.acqPair}（${hex.acqRel.label}）</strong></span>
          </div>

          <div class="p-3 rounded-lg bg-white border-l-4 border-red-800 font-serif-tc text-sm text-stone-900 leading-relaxed">
            <div class="text-[11px] font-sans font-bold text-stone-400 mb-1">【斷曰詩訣】${hex.source}</div>
            「${hex.poem}」
          </div>

          <div class="p-3.5 rounded-lg bg-amber-100/60 border border-amber-300/80 text-xs sm:text-sm text-stone-800 leading-relaxed">
            <div class="font-bold text-amber-950 mb-1">💡 白話易明解說（${hex.guaNaturePlain}）</div>
            <p>${hex.plainExplain}</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-3 text-xs sm:text-sm">
            <div class="p-3 rounded-lg bg-emerald-50 border border-emerald-200 text-emerald-950 leading-relaxed">
              <strong>🎯 生活應用與避坑建議：</strong>${hex.actionTips}
            </div>
            <div class="p-3 rounded-lg bg-white border border-stone-200 text-stone-600 leading-relaxed">
              <strong>📜 原典數理精要：</strong>${hex.summary}
            </div>
          </div>
        </div>
      `;
    }

    function updateGenderUI(gender) {
      currentState.gender = gender;
      document.querySelectorAll('.gender-btn').forEach(b => {
        b.className = b.dataset.gender === gender
          ? 'gender-btn py-2 rounded-lg text-xs font-bold bg-red-800 text-white shadow-sm transition cursor-pointer'
          : 'gender-btn py-2 rounded-lg text-xs font-bold text-stone-600 hover:text-stone-900 transition cursor-pointer';
      });
    }

    function updateCalTypeUI(cal) {
      currentState.calType = cal;
      document.querySelectorAll('.cal-btn').forEach(b => {
        b.className = b.dataset.cal === cal
          ? 'cal-btn py-2 rounded-lg text-xs font-bold bg-stone-800 text-white shadow-sm transition cursor-pointer'
          : 'cal-btn py-2 rounded-lg text-xs font-bold text-stone-600 hover:text-stone-900 transition cursor-pointer';
      });
      if (cal === 'solar') {
        document.getElementById('solarDateGroup').classList.remove('hidden');
        document.getElementById('lunarDateGroup').classList.add('hidden');
      } else {
        document.getElementById('solarDateGroup').classList.add('hidden');
        document.getElementById('lunarDateGroup').classList.remove('hidden');
      }
    }

    function bootApp() {
      initSelectors();

      document.querySelectorAll('.gender-btn').forEach(btn => {
        btn.addEventListener('click', () => {
          updateGenderUI(btn.dataset.gender);
          runCalculation();
        });
      });

      document.querySelectorAll('.cal-btn').forEach(btn => {
        btn.addEventListener('click', () => {
          updateCalTypeUI(btn.dataset.cal);
          runCalculation();
        });
      });

      document.querySelectorAll('.tab-btn').forEach(btn => {
        btn.addEventListener('click', () => {
          const targetTab = btn.dataset.tab;
          document.querySelectorAll('.tab-btn').forEach(b => {
            b.className = b.dataset.tab === targetTab
              ? 'tab-btn px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold bg-red-800 text-white transition cursor-pointer'
              : 'tab-btn px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold text-stone-600 hover:bg-stone-100 transition cursor-pointer';
          });
          document.querySelectorAll('.tab-panel').forEach(p => {
            if (p.id === `panel-${targetTab}`) p.classList.remove('hidden');
            else p.classList.add('hidden');
          });
        });
      });

      document.getElementById('btnLoadSample').addEventListener('click', () => {
        updateGenderUI('male');
        updateCalTypeUI('solar');
        document.getElementById('solarDateInput').value = '1990-01-01';
        document.getElementById('solarTimeInput').value = '12:00';
        document.getElementById('targetYearInput').value = '2026';
        runCalculation();
        showToast('已載入範例：公曆 1990年1月1日 12:00 乾造（農曆己巳年十二月初五午時，先天 6-12-5-7 / 後天 12-6-11-1）。');
      });

      document.getElementById('btnNowTime').addEventListener('click', () => {
        const now = new Date();
        const yyyy = now.getFullYear();
        const mm = String(now.getMonth() + 1).padStart(2, '0');
        const dd = String(now.getDate()).padStart(2, '0');
        const hh = String(now.getHours()).padStart(2, '0');
        const min = String(now.getMinutes()).padStart(2, '0');
        updateCalTypeUI('solar');
        document.getElementById('solarDateInput').value = `${yyyy}-${mm}-${dd}`;
        document.getElementById('solarTimeInput').value = `${hh}:${min}`;
        if (yyyy >= 2020 && yyyy <= 2038) {
          document.getElementById('targetYearInput').value = String(yyyy);
        }
        runCalculation();
        showToast(`已切換為當下時空起盤：${yyyy}-${mm}-${dd} ${hh}:${min}`);
      });

      document.getElementById('btnCalculate').addEventListener('click', runCalculation);
      document.getElementById('targetYearInput').addEventListener('change', runCalculation);

      runCalculation();
    }

    window.addEventListener('error', (e) => {
      showToast('系統偵測到執行錯誤：' + (e.message || '未知錯誤'), true);
    });

    if (document.readyState === 'loading') {
      document.addEventListener('DOMContentLoaded', bootApp);
    } else {
      bootApp();
    }
  </script>
</body>
</html>
