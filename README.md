# BERRY-SALE
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>BERRY INTEGRATED MARKETING COMPANY | Company Profile 2026</title>
  <!-- Google Fonts: Montserrat & Noto Sans TC -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;500;600;700;800&family=Noto+Sans+TC:wght@300;400;500;700;900&display=swap" rel="stylesheet" />
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            navy: {
              950: '#060A14',
              900: '#0A1120',
              800: '#111A2E',
              700: '#17233C',
              600: '#1F2F4F',
            },
            berry: {
              DEFAULT: '#D82E6B',
              soft: '#F472B6',
              dark: '#B01E54',
            }
          },
          fontFamily: {
            display: ['Montserrat', 'Noto Sans TC', 'sans-serif'],
            sans: ['Noto Sans TC', 'Montserrat', 'sans-serif'],
          }
        }
      }
    };
  </script>
  <style>
    :root {
      --bg-navy: #0A1120;
      --surface-card: #111A2E;
      --border-subtle: rgba(255, 255, 255, 0.08);
      --berry: #D82E6B;
      --berry-soft: #F472B6;
      --berry-tint: rgba(216, 46, 107, 0.14);
    }

    * {
      box-sizing: border-box;
      -webkit-font-smoothing: antialiased;
      -moz-osx-font-smoothing: grayscale;
    }

    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      height: 100%;
      background-color: #050912;
      color: #FFFFFF;
      font-family: 'Noto Sans TC', 'Montserrat', sans-serif;
      overflow: hidden;
    }

    /* Presentation Stage */
    #presentation-viewport {
      width: 100vw;
      height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      position: relative;
      overflow: hidden;
      background: radial-gradient(circle at 50% 45%, #0F1A30 0%, #050912 100%);
    }

    #slide-scaler {
      width: 1280px;
      height: 720px;
      position: relative;
      transform-origin: center center;
      box-shadow: 0 32px 96px rgba(0, 0, 0, 0.78), 0 0 0 1px rgba(255, 255, 255, 0.08);
      border-radius: 12px;
      overflow: hidden;
      background-color: var(--bg-navy);
    }

    /* Slide Base */
    .slide {
      position: absolute;
      inset: 0;
      width: 1280px;
      height: 720px;
      background-color: var(--bg-navy);
      padding: 42px 56px 46px 56px;
      display: flex;
      flex-direction: column;
      opacity: 0;
      visibility: hidden;
      transform: translateX(24px) scale(0.992);
      transition: opacity 0.42s cubic-bezier(0.22, 1, 0.36, 1),
                  transform 0.42s cubic-bezier(0.22, 1, 0.36, 1),
                  visibility 0.42s;
      overflow: hidden;
    }

    .slide.active {
      opacity: 1;
      visibility: visible;
      transform: translateX(0) scale(1);
      z-index: 10;
    }

    .slide.prev {
      transform: translateX(-24px) scale(0.992);
    }

    /* Staggered Reveal */
    .slide .reveal {
      opacity: 0;
      transform: translateY(12px);
      transition: opacity 0.48s cubic-bezier(0.22, 1, 0.36, 1),
                  transform 0.48s cubic-bezier(0.22, 1, 0.36, 1);
    }
    .slide.active .reveal {
      opacity: 1;
      transform: translateY(0);
    }
    .slide.active .d1 { transition-delay: 0.06s; }
    .slide.active .d2 { transition-delay: 0.13s; }
    .slide.active .d3 { transition-delay: 0.20s; }
    .slide.active .d4 { transition-delay: 0.27s; }
    .slide.active .d5 { transition-delay: 0.34s; }

    /* Subtle Geometric Grid Background */
    .bg-grid-subtle {
      background-image:
        linear-gradient(to right, rgba(255, 255, 255, 0.035) 1px, transparent 1px),
        linear-gradient(to bottom, rgba(255, 255, 255, 0.035) 1px, transparent 1px);
      background-size: 40px 40px;
    }

    /* Ambient Glows */
    .glow-berry {
      position: absolute;
      border-radius: 9999px;
      background: radial-gradient(circle, rgba(216, 46, 107, 0.22) 0%, rgba(216, 46, 107, 0.05) 48%, transparent 72%);
      pointer-events: none;
      filter: blur(16px);
    }
    .glow-blue {
      position: absolute;
      border-radius: 9999px;
      background: radial-gradient(circle, rgba(59, 130, 246, 0.14) 0%, transparent 70%);
      pointer-events: none;
      filter: blur(20px);
    }

    /* Elevated Surface Cards */
    .deck-card {
      background: linear-gradient(160deg, rgba(20, 31, 54, 0.86) 0%, rgba(17, 26, 46, 0.96) 100%);
      border: 1px solid var(--border-subtle);
      border-radius: 14px;
      transition: border-color 0.25s ease, box-shadow 0.25s ease;
    }
    .deck-card:hover {
      border-color: rgba(216, 46, 107, 0.45);
      box-shadow: 0 12px 32px rgba(0, 0, 0, 0.28);
    }
    .deck-card-featured {
      background: linear-gradient(160deg, rgba(216, 46, 107, 0.16) 0%, rgba(17, 26, 46, 0.98) 58%);
      border: 1px solid rgba(216, 46, 107, 0.62);
      box-shadow: 0 0 32px rgba(216, 46, 107, 0.16);
    }

    /* Inline Edit Mode */
    body.edit-mode [data-edit-id] {
      outline: 1px dashed rgba(244, 114, 182, 0.72);
      outline-offset: 2px;
      border-radius: 4px;
      cursor: text;
    }
    body.edit-mode [data-edit-id]:focus {
      outline: 2px solid #D82E6B;
      background-color: rgba(216, 46, 107, 0.14);
    }

    /* Floating Bottom Navigation HUD */
    #hud-bar {
      position: fixed;
      bottom: 18px;
      left: 50%;
      transform: translateX(-50%);
      z-index: 60;
      background: rgba(10, 17, 32, 0.84);
      backdrop-filter: blur(14px);
      -webkit-backdrop-filter: blur(14px);
      border: 1px solid rgba(255, 255, 255, 0.12);
      border-radius: 9999px;
      padding: 6px 14px;
      display: flex;
      align-items: center;
      gap: 6px;
      box-shadow: 0 14px 38px rgba(0, 0, 0, 0.52);
      opacity: 0.52;
      transition: opacity 0.25s ease;
    }
    #hud-bar:hover, body.edit-mode #hud-bar {
      opacity: 1;
    }

    .hud-btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 6px;
      height: 32px;
      padding: 0 10px;
      border-radius: 9999px;
      color: #CBD5E1;
      font-size: 12px;
      font-weight: 500;
      background: transparent;
      border: 1px solid transparent;
      cursor: pointer;
      transition: background-color 0.2s ease, color 0.2s ease, border-color 0.2s ease;
      white-space: nowrap;
    }
    .hud-btn:hover {
      background-color: rgba(255, 255, 255, 0.1);
      color: #FFFFFF;
    }
    .hud-btn.active-toggle {
      background-color: rgba(216, 46, 107, 0.25);
      color: #FFFFFF;
      border-color: rgba(216, 46, 107, 0.65);
    }
    #btn-reset {
      display: none;
      color: #F472B6;
      border-color: rgba(244, 114, 182, 0.35);
    }
    body.edit-mode #btn-reset {
      display: inline-flex;
    }

    /* Bottom Progress Track */
    #progress-track {
      position: fixed;
      bottom: 0;
      left: 0;
      width: 100%;
      height: 4px;
      background: rgba(255, 255, 255, 0.08);
      z-index: 70;
      cursor: pointer;
    }
    #progress-fill {
      height: 100%;
      width: 8.33%;
      background: linear-gradient(90deg, #D82E6B 0%, #F472B6 100%);
      box-shadow: 0 0 12px rgba(216, 46, 107, 0.75);
      transition: width 0.35s cubic-bezier(0.22, 1, 0.36, 1);
    }

    /* Slide Overview Grid Modal */
    #grid-modal {
      position: fixed;
      inset: 0;
      z-index: 100;
      background: rgba(6, 10, 20, 0.94);
      backdrop-filter: blur(18px);
      display: none;
      flex-direction: column;
      padding: 32px 48px;
      overflow-y: auto;
    }
    #grid-modal.open {
      display: flex;
    }

    /* Toast */
    #toast {
      position: fixed;
      top: 22px;
      left: 50%;
      transform: translateX(-50%) translateY(-16px);
      z-index: 120;
      background: rgba(17, 26, 46, 0.96);
      border: 1px solid rgba(216, 46, 107, 0.6);
      color: #FFFFFF;
      padding: 10px 20px;
      border-radius: 9999px;
      font-size: 13px;
      font-weight: 500;
      box-shadow: 0 12px 32px rgba(0, 0, 0, 0.55);
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.25s ease, transform 0.25s ease;
    }
    #toast.show {
      opacity: 1;
      transform: translateX(-50%) translateY(0);
    }

    /* Print / PDF Export */
    @media print {
      @page {
        size: 1280px 720px;
        margin: 0;
      }
      html, body {
        width: 1280px !important;
        height: auto !important;
        overflow: visible !important;
        background: #0A1120 !important;
        -webkit-print-color-adjust: exact !important;
        print-color-adjust: exact !important;
      }
      #hud-bar, #progress-track, #grid-modal, #toast {
        display: none !important;
      }
      #presentation-viewport {
        display: block !important;
        width: 1280px !important;
        height: auto !important;
        overflow: visible !important;
        background: #0A1120 !important;
      }
      #slide-scaler {
        width: 1280px !important;
        height: auto !important;
        transform: none !important;
        box-shadow: none !important;
        border-radius: 0 !important;
        overflow: visible !important;
      }
      .slide {
        position: relative !important;
        opacity: 1 !important;
        visibility: visible !important;
        transform: none !important;
        page-break-after: always !important;
        break-after: page !important;
        width: 1280px !important;
        height: 720px !important;
        -webkit-print-color-adjust: exact !important;
        print-color-adjust: exact !important;
      }
      .slide .reveal {
        opacity: 1 !important;
        transform: none !important;
      }
    }
  </style>
</head>
<body>
  <!-- Toast Notification -->
  <div id="toast" role="status" aria-live="polite"></div>

  <!-- Main Viewport -->
  <div id="presentation-viewport">
    <div id="slide-scaler">

      <!-- ===================================================================
           SLIDE 01 — COVER (封面頁)
           =================================================================== -->
      <section class="slide active bg-grid-subtle justify-between" data-title="01 | 封面頁 — BERRY 整合行銷">
        <div class="glow-berry" style="width: 580px; height: 580px; top: -180px; right: -120px;"></div>
        <div class="glow-blue" style="width: 520px; height: 520px; bottom: -210px; left: -120px;"></div>

        <!-- Top Metadata -->
        <div class="flex items-center justify-between relative z-10 reveal">
          <div class="flex items-center gap-2.5">
            <span class="w-2.5 h-2.5 rounded-full bg-berry shadow-[0_0_12px_#D82E6B]"></span>
            <span class="font-display text-xs font-semibold tracking-[0.26em] text-slate-300 uppercase" data-edit-id="s1-top-l">BERRY 整合行銷 ・ TAIPEI</span>
          </div>
          <span class="font-display text-[11px] font-semibold tracking-[0.24em] text-slate-300 uppercase px-3.5 py-1.5 rounded-full border border-white/10 bg-navy-800/70" data-edit-id="s1-top-r">COMPANY PROFILE &amp; CAPABILITIES 2026</span>
        </div>

        <!-- Center Hero -->
        <div class="flex flex-col items-center text-center relative z-10 my-auto">
          <!-- Exact Replicated BERRY SVG Logo -->
          <div class="reveal d1 mb-6">
            <svg width="470" height="136" viewBox="0 0 470 136" fill="none" xmlns="http://www.w3.org/2000/svg" aria-label="BERRY INTEGRATED MARKETING COMPANY">
              <text x="230" y="78" text-anchor="middle" fill="#FFFFFF" font-family="Montserrat, sans-serif" font-weight="600" font-size="84" letter-spacing="14">BERRY</text>
              <!-- Signature Berry Pink Dot at upper-right shoulder of Y -->
              <circle cx="395" cy="18" r="11.5" fill="#D82E6B" />
              <circle cx="395" cy="18" r="18" fill="#D82E6B" fill-opacity="0.16" />
              <text x="235" y="116" text-anchor="middle" fill="#E2E8F0" font-family="Montserrat, sans-serif" font-weight="400" font-size="13.5" letter-spacing="6.4">INTEGRATED MARKETING COMPANY</text>
            </svg>
          </div>

          <div class="w-16 h-[2px] bg-gradient-to-r from-transparent via-berry to-transparent mb-6 reveal d2"></div>

          <!-- Main Slogan -->
          <h1 class="font-display text-[34px] font-bold tracking-wide text-white leading-tight mb-2 reveal d2" data-edit-id="s1-slogan-en">
            Sharp Strategy. <span class="text-berry">Bold Resonance.</span>
          </h1>
          <p class="text-[22px] font-bold tracking-[0.22em] text-slate-100 mb-3 reveal d3" data-edit-id="s1-slogan-zh">
            以策略定錨，用創意點睛
          </p>
          <p class="text-sm text-slate-400 tracking-wide mb-8 reveal d3" data-edit-id="s1-subcopy">
            讓每一次品牌溝通，都精準落在受眾心坎上。
          </p>

          <!-- 4 Service Pill Tags -->
          <div class="flex flex-wrap items-center justify-center gap-3 reveal d4">
            <span class="px-4 py-2 rounded-full bg-navy-800/85 border border-white/10 text-xs font-medium text-slate-200 flex items-center gap-2">
              <span class="w-1.5 h-1.5 rounded-full bg-berry"></span>
              <span data-edit-id="s1-pill-1">品牌重塑與視覺</span>
            </span>
            <span class="px-4 py-2 rounded-full bg-navy-800/85 border border-white/10 text-xs font-medium text-slate-200 flex items-center gap-2">
              <span class="w-1.5 h-1.5 rounded-full bg-berry"></span>
              <span data-edit-id="s1-pill-2">社群與短影音</span>
            </span>
            <span class="px-4 py-2 rounded-full bg-navy-800/85 border border-white/10 text-xs font-medium text-slate-200 flex items-center gap-2">
              <span class="w-1.5 h-1.5 rounded-full bg-berry"></span>
              <span data-edit-id="s1-pill-3">網紅口碑佈局</span>
            </span>
            <span class="px-4 py-2 rounded-full bg-navy-800/85 border border-white/10 text-xs font-medium text-slate-200 flex items-center gap-2">
              <span class="w-1.5 h-1.5 rounded-full bg-berry"></span>
              <span data-edit-id="s1-pill-4">成效增長與 CRM</span>
            </span>
          </div>
        </div>

        <!-- Bottom Metadata -->
        <div class="flex items-center justify-between pt-4 border-t border-white/10 relative z-10 text-xs font-display tracking-[0.2em] text-slate-400 reveal d5">
          <span class="text-white font-semibold" data-edit-id="s1-bot-l">COMPANY PROFILE &amp; CAPABILITIES 2026</span>
          <span data-edit-id="s1-bot-r">hello@berry-imc.com</span>
        </div>
      </section>

      <!-- ===================================================================
           SLIDE 02 — ABOUT & PHILOSOPHY (品牌理念｜Why BERRY)
           =================================================================== -->
      <section class="slide justify-between" data-title="02 | 品牌理念 — Why BERRY">
        <div class="glow-berry" style="width: 420px; height: 420px; top: -180px; right: -80px;"></div>

        <!-- Header -->
        <div class="flex items-start justify-between relative z-10 reveal">
          <div>
            <div class="flex items-center gap-2.5 mb-2">
              <span class="font-display text-xs font-bold tracking-[0.24em] text-berry uppercase">01 / ABOUT BERRY</span>
              <span class="h-[1px] w-10 bg-berry/50"></span>
            </div>
            <h2 class="text-[30px] font-bold text-white tracking-wide" data-edit-id="s2-h2">我們不只製造曝光，更打造「讓人停下來的理由」</h2>
          </div>
          <div class="flex items-center font-display font-bold text-lg tracking-[0.2em] text-white select-none">
            BERRY<span class="w-2 h-2 rounded-full bg-berry ml-0.5 -mt-3"></span>
          </div>
        </div>

        <!-- Split Layout -->
        <div class="grid grid-cols-12 gap-7 my-auto relative z-10 items-stretch">
          <!-- Left: Berry Dot Manifesto (5 cols) -->
          <div class="col-span-5 deck-card p-7 flex flex-col justify-between reveal d1">
            <div>
              <div class="inline-flex items-center gap-2.5 px-3 py-1 rounded-full bg-berry/15 border border-berry/40 mb-5">
                <span class="w-2.5 h-2.5 rounded-full bg-berry"></span>
                <span class="font-display text-[11px] font-bold tracking-widest text-berry-soft uppercase">THE BERRY DOT PHILOSOPHY</span>
              </div>
              <h3 class="text-xl font-bold text-white leading-snug mb-4" data-edit-id="s2-manifesto-title">在資訊過載的戰場，精準的「落點」比音量更重要。</h3>
              <p class="text-[13.5px] leading-7 text-slate-300" data-edit-id="s2-manifesto-body">
                在資訊過載的注意力戰場裡，品牌需要的不是更大的音量，而是一個夠精準、夠有記憶點的「落點」。BERRY 結合品牌美學、原生內容力與數據增長思維，陪客戶把聲量轉化為長期生意。
              </p>
            </div>
            <div class="pt-5 mt-5 border-t border-white/10 flex items-center justify-between text-xs">
              <span class="text-slate-400">核心角色定位</span>
              <span class="font-semibold text-white" data-edit-id="s2-role">品牌策略夥伴 × 內容與增長引擎</span>
            </div>
          </div>

          <!-- Right: 2x2 Core Advantages (7 cols) -->
          <div class="col-span-7 grid grid-cols-2 gap-4">
            <div class="deck-card p-6 flex flex-col justify-between reveal d1">
              <span class="font-display text-3xl font-extrabold text-berry">01</span>
              <div class="mt-4">
                <h4 class="text-lg font-bold text-white mb-1.5" data-edit-id="s2-c1-t">品牌敘事力</h4>
                <p class="text-xs leading-relaxed text-slate-300" data-edit-id="s2-c1-d">從定位與主張出發，建立難以複製的風格辨識度。</p>
              </div>
            </div>
            <div class="deck-card p-6 flex flex-col justify-between reveal d2">
              <span class="font-display text-3xl font-extrabold text-berry">02</span>
              <div class="mt-4">
                <h4 class="text-lg font-bold text-white mb-1.5" data-edit-id="s2-c2-t">全漏斗增長</h4>
                <p class="text-xs leading-relaxed text-slate-300" data-edit-id="s2-c2-d">打通破圈、種草、轉換到回購，拒絕無效流量。</p>
              </div>
            </div>
            <div class="deck-card p-6 flex flex-col justify-between reveal d3">
              <span class="font-display text-3xl font-extrabold text-berry">03</span>
              <div class="mt-4">
                <h4 class="text-lg font-bold text-white mb-1.5" data-edit-id="s2-c3-t">短影音原生力</h4>
                <p class="text-xs leading-relaxed text-slate-300" data-edit-id="s2-c3-d">掌握滑動時代黃金 2 秒，打造高互動、高完播視覺內容。</p>
              </div>
            </div>
            <div class="deck-card p-6 flex flex-col justify-between reveal d4">
              <span class="font-display text-3xl font-extrabold text-berry">04</span>
              <div class="mt-4">
                <h4 class="text-lg font-bold text-white mb-1.5" data-edit-id="s2-c4-t">敏捷數據迭代</h4>
                <p class="text-xs leading-relaxed text-slate-300" data-edit-id="s2-c4-d">週期性 A/B 測試與轉換歸因，讓每分預算看得見複利。</p>
              </div>
            </div>
          </div>
        </div>

        <!-- Footer -->
        <div class="flex items-center justify-between pt-3 border-t border-white/10 text-[11px] font-display tracking-widest text-slate-400 relative z-10">
          <span>BERRY INTEGRATED MARKETING COMPANY</span>
          <span class="text-white font-semibold">02 / 12</span>
        </div>
      </section>

      <!-- ===================================================================
           SLIDE 03 — CORE SERVICES OVERVIEW (四大核心服務總覽)
           =================================================================== -->
      <section class="slide justify-between" data-title="03 | 四大核心服務總覽">
        <div class="glow-blue" style="width: 480px; height: 480px; bottom: -210px; left: 32%;"></div>

        <!-- Header -->
        <div class="flex items-start justify-between relative z-10 reveal">
          <div>
            <div class="flex items-center gap-2.5 mb-2">
              <span class="font-display text-xs font-bold tracking-[0.24em] text-berry uppercase">02 / OUR SERVICES</span>
              <span class="h-[1px] w-10 bg-berry/50"></span>
            </div>
            <h2 class="text-[30px] font-bold text-white tracking-wide" data-edit-id="s3-h2">四大整合引擎，打通品牌成長全路徑</h2>
          </div>
          <div class="flex items-center font-display font-bold text-lg tracking-[0.2em] text-white select-none">
            BERRY<span class="w-2 h-2 rounded-full bg-berry ml-0.5 -mt-3"></span>
          </div>
        </div>

        <!-- 4 Sleek Vertical Cards -->
        <div class="grid grid-cols-4 gap-5 my-auto relative z-10">
          <!-- Service 01 -->
          <div class="deck-card p-6 flex flex-col justify-between h-[430px] reveal d1">
            <div>
              <div class="flex items-center justify-between mb-5">
                <div class="w-11 h-11 rounded-xl bg-berry/15 border border-berry/45 flex items-center justify-center text-berry">
                  <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M7 21a4 4 0 01-4-4V5a2 2 0 012-2h4a2 2 0 012 2v12a4 4 0 01-4 4zm0 0h12a2 2 0 002-2v-4a2 2 0 00-2-2h-2.343M11 7.343l1.657-1.657a2 2 0 012.828 0l2.829 2.829a2 2 0 010 2.828l-8.486 8.485M7 17h.01"/></svg>
                </div>
                <span class="font-display text-xs font-bold text-berry tracking-widest">01</span>
              </div>
              <div class="font-display text-[11px] font-semibold tracking-wider text-slate-400 uppercase mb-1">Brand Strategy</div>
              <h3 class="text-lg font-bold text-white mb-4" data-edit-id="s3-c1-t">品牌策略與視覺識別</h3>
              <p class="text-xs leading-6 text-slate-300" data-edit-id="s3-c1-d">品牌定位重塑、VI 視覺規範、主視覺 KV、電商與包裝美學升級。</p>
            </div>
            <div class="pt-4 border-t border-white/10 text-[11px] text-berry-soft font-medium">建立一眼認出的品牌溢價</div>
          </div>

          <!-- Service 02 -->
          <div class="deck-card p-6 flex flex-col justify-between h-[430px] reveal d2">
            <div>
              <div class="flex items-center justify-between mb-5">
                <div class="w-11 h-11 rounded-xl bg-berry/15 border border-berry/45 flex items-center justify-center text-berry">
                  <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M15 10l4.553-2.276A1 1 0 0121 8.618v6.764a1 1 0 01-1.447.894L15 14M5 18h8a2 2 0 002-2V8a2 2 0 00-2-2H5a2 2 0 00-2 2v8a2 2 0 002 2z"/></svg>
                </div>
                <span class="font-display text-xs font-bold text-berry tracking-widest">02</span>
              </div>
              <div class="font-display text-[11px] font-semibold tracking-wider text-slate-400 uppercase mb-1">Social &amp; Video</div>
              <h3 class="text-lg font-bold text-white mb-4" data-edit-id="s3-c2-t">社群經營與短影音工場</h3>
              <p class="text-xs leading-6 text-slate-300" data-edit-id="s3-c2-d">IG / Threads / TikTok 全案代操、爆款短影音腳本製作、品牌人格養成。</p>
            </div>
            <div class="pt-4 border-t border-white/10 text-[11px] text-berry-soft font-medium">把滑動流量變成日常對話</div>
          </div>

          <!-- Service 03 -->
          <div class="deck-card p-6 flex flex-col justify-between h-[430px] reveal d3">
            <div>
              <div class="flex items-center justify-between mb-5">
                <div class="w-11 h-11 rounded-xl bg-berry/15 border border-berry/45 flex items-center justify-center text-berry">
                  <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M17 20h5v-2a3 3 0 00-5.356-1.857M17 20H7m10 0v-2c0-.656-.126-1.283-.356-1.857M7 20H2v-2a3 3 0 015.356-1.857M7 20v-2c0-.656.126-1.283.356-1.857m0 0a5.002 5.002 0 019.288 0M15 7a3 3 0 11-6 0 3 3 0 016 0z"/></svg>
                </div>
                <span class="font-display text-xs font-bold text-berry tracking-widest">03</span>
              </div>
              <div class="font-display text-[11px] font-semibold tracking-wider text-slate-400 uppercase mb-1">Creator &amp; Buzz</div>
              <h3 class="text-lg font-bold text-white mb-4" data-edit-id="s3-c3-t">影響力行銷與口碑矩陣</h3>
              <p class="text-xs leading-6 text-slate-300" data-edit-id="s3-c3-d">分層 KOL / KOC 媒合、團購變現、論壇與搜尋口碑佈局、聯名企劃。</p>
            </div>
            <div class="pt-4 border-t border-white/10 text-[11px] text-berry-soft font-medium">讓市場替品牌說出好口碑</div>
          </div>

          <!-- Service 04 -->
          <div class="deck-card p-6 flex flex-col justify-between h-[430px] reveal d4">
            <div>
              <div class="flex items-center justify-between mb-5">
                <div class="w-11 h-11 rounded-xl bg-berry/15 border border-berry/45 flex items-center justify-center text-berry">
                  <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M13 7h8m0 0v8m0-8l-8 8-4-4-6 6"/></svg>
                </div>
                <span class="font-display text-xs font-bold text-berry tracking-widest">04</span>
              </div>
              <div class="font-display text-[11px] font-semibold tracking-wider text-slate-400 uppercase mb-1">Growth &amp; CRM</div>
              <h3 class="text-lg font-bold text-white mb-4" data-edit-id="s3-c4-t">成效廣告與會員增長</h3>
              <p class="text-xs leading-6 text-slate-300" data-edit-id="s3-c4-d">全渠道精準投放、高轉換到達頁優化、GA4 / CAPI 數據追蹤、LINE 私域回購。</p>
            </div>
            <div class="pt-4 border-t border-white/10 text-[11px] text-berry-soft font-medium">從獲客到回購全鏈路複利</div>
          </div>
        </div>

        <!-- Footer -->
        <div class="flex items-center justify-between pt-3 border-t border-white/10 text-[11px] font-display tracking-widest text-slate-400 relative z-10">
          <span>BERRY INTEGRATED MARKETING COMPANY</span>
          <span class="text-white font-semibold">03 / 12</span>
        </div>
      </section>

      <!-- ===================================================================
           SLIDE 04 — PROPRIETARY FRAMEWORK (The B.E.R.R.Y. Model)
           =================================================================== -->
      <section class="slide justify-between" data-title="04 | B.E.R.R.Y. 五階品牌增長模型">
        <div class="glow-berry" style="width: 520px; height: 520px; top: 50%; left: 50%; transform: translate(-50%, -50%); opacity: 0.7;"></div>

        <!-- Header -->
        <div class="flex items-start justify-between relative z-10 reveal">
          <div>
            <div class="flex items-center gap-2.5 mb-2">
              <span class="font-display text-xs font-bold tracking-[0.24em] text-berry uppercase">03 / METHODOLOGY</span>
              <span class="h-[1px] w-10 bg-berry/50"></span>
            </div>
            <h2 class="text-[30px] font-bold text-white tracking-wide" data-edit-id="s4-h2">B.E.R.R.Y. 五階品牌增長模型</h2>
            <p class="text-sm text-slate-300 mt-1" data-edit-id="s4-sub">將感性的創意轉化為可複製、可量化的商業成果</p>
          </div>
          <div class="flex items-center font-display font-bold text-lg tracking-[0.2em] text-white select-none">
            BERRY<span class="w-2 h-2 rounded-full bg-berry ml-0.5 -mt-3"></span>
          </div>
        </div>

        <!-- 5 Connected Horizontal Step Cards -->
        <div class="my-auto relative z-10">
          <div class="grid grid-cols-5 gap-4 relative">
            <!-- Connector Line -->
            <div class="absolute top-[52px] left-10 right-10 h-[2px] bg-gradient-to-r from-berry via-berry-soft/60 to-berry z-0"></div>

            <!-- B -->
            <div class="deck-card p-5 flex flex-col justify-between h-[370px] relative z-10 reveal d1">
              <div>
                <div class="w-16 h-16 rounded-2xl bg-navy-900 border border-berry/60 flex items-center justify-center font-display text-4xl font-extrabold text-berry shadow-[0_0_22px_rgba(216,46,107,0.3)] mb-5">B</div>
                <div class="font-display text-[11px] font-bold tracking-wider text-berry-soft uppercase mb-1">Brand Insight</div>
                <h3 class="text-lg font-bold text-white mb-3" data-edit-id="s4-b-t">品牌洞察</h3>
                <p class="text-xs leading-6 text-slate-300" data-edit-id="s4-b-d">競品拆解、受眾痛點與市場機會點盤點。</p>
              </div>
              <div class="text-[11px] font-display text-slate-500">STEP 01</div>
            </div>

            <!-- E -->
            <div class="deck-card p-5 flex flex-col justify-between h-[370px] relative z-10 reveal d2">
              <div>
                <div class="w-16 h-16 rounded-2xl bg-navy-900 border border-berry/60 flex items-center justify-center font-display text-4xl font-extrabold text-berry shadow-[0_0_22px_rgba(216,46,107,0.3)] mb-5">E</div>
                <div class="font-display text-[11px] font-bold tracking-wider text-berry-soft uppercase mb-1">Edge Creative</div>
                <h3 class="text-lg font-bold text-white mb-3" data-edit-id="s4-e-t">創意定調</h3>
                <p class="text-xs leading-6 text-slate-300" data-edit-id="s4-e-d">提煉核心記憶點，建構高辨識視覺與敘事。</p>
              </div>
              <div class="text-[11px] font-display text-slate-500">STEP 02</div>
            </div>

            <!-- R1 -->
            <div class="deck-card p-5 flex flex-col justify-between h-[370px] relative z-10 reveal d3">
              <div>
                <div class="w-16 h-16 rounded-2xl bg-navy-900 border border-berry/60 flex items-center justify-center font-display text-4xl font-extrabold text-berry shadow-[0_0_22px_rgba(216,46,107,0.3)] mb-5">R</div>
                <div class="font-display text-[11px] font-bold tracking-wider text-berry-soft uppercase mb-1">Reach &amp; Buzz</div>
                <h3 class="text-lg font-bold text-white mb-3" data-edit-id="s4-r1-t">聲量破圈</h3>
                <p class="text-xs leading-6 text-slate-300" data-edit-id="s4-r1-d">短影音 × 創作者 × 社群話題立體擴散。</p>
              </div>
              <div class="text-[11px] font-display text-slate-500">STEP 03</div>
            </div>

            <!-- R2 -->
            <div class="deck-card p-5 flex flex-col justify-between h-[370px] relative z-10 reveal d4">
              <div>
                <div class="w-16 h-16 rounded-2xl bg-navy-900 border border-berry/60 flex items-center justify-center font-display text-4xl font-extrabold text-berry shadow-[0_0_22px_rgba(216,46,107,0.3)] mb-5">R</div>
                <div class="font-display text-[11px] font-bold tracking-wider text-berry-soft uppercase mb-1">ROI Conversion</div>
                <h3 class="text-lg font-bold text-white mb-3" data-edit-id="s4-r2-t">精準轉換</h3>
                <p class="text-xs leading-6 text-slate-300" data-edit-id="s4-r2-d">全渠道廣告放量、到達頁優化與漏斗調校。</p>
              </div>
              <div class="text-[11px] font-display text-slate-500">STEP 04</div>
            </div>

            <!-- Y -->
            <div class="deck-card deck-card-featured p-5 flex flex-col justify-between h-[370px] relative z-10 reveal d5">
              <div>
                <div class="w-16 h-16 rounded-2xl bg-berry flex items-center justify-center font-display text-4xl font-extrabold text-white shadow-[0_0_24px_rgba(216,46,107,0.6)] mb-5">Y</div>
                <div class="font-display text-[11px] font-bold tracking-wider text-berry-soft uppercase mb-1">Yield Retention</div>
                <h3 class="text-lg font-bold text-white mb-3" data-edit-id="s4-y-t">留存複利</h3>
                <p class="text-xs leading-6 text-slate-200" data-edit-id="s4-y-d">會員分眾標籤、LINE 自動再行銷提升 LTV。</p>
              </div>
              <div class="text-[11px] font-display text-berry-soft font-semibold">STEP 05</div>
            </div>
          </div>
        </div>

        <!-- Footer -->
        <div class="flex items-center justify-between pt-3 border-t border-white/10 text-[11px] font-display tracking-widest text-slate-400 relative z-10">
          <span>BERRY INTEGRATED MARKETING COMPANY</span>
          <span class="text-white font-semibold">04 / 12</span>
        </div>
      </section>

      <!-- ===================================================================
           SLIDE 05 — SERVICE 01 DEEP DIVE (品牌策略與視覺識別)
           =================================================================== -->
      <section class="slide justify-between" data-title="05 | SERVICE 01 — 品牌策略與視覺識別">
        <div class="glow-blue" style="width: 400px; height: 400px; top: -120px; left: -80px;"></div>

        <!-- Header -->
        <div class="flex items-start justify-between relative z-10 reveal">
          <div>
            <div class="flex items-center gap-2.5 mb-2">
              <span class="font-display text-xs font-bold tracking-[0.24em] text-berry uppercase">SERVICE 01 / BRAND &amp; IDENTITY</span>
              <span class="h-[1px] w-10 bg-berry/50"></span>
            </div>
            <h2 class="text-[30px] font-bold text-white tracking-wide" data-edit-id="s5-h2">先長出讓人記住的樣子，再談規模化放大</h2>
          </div>
          <div class="flex items-center font-display font-bold text-lg tracking-[0.2em] text-white select-none">
            BERRY<span class="w-2 h-2 rounded-full bg-berry ml-0.5 -mt-3"></span>
          </div>
        </div>

        <!-- Split Layout -->
        <div class="grid grid-cols-12 gap-7 my-auto relative z-10 items-center">
          <!-- Left: 3 Structured Service Blocks (6 cols) -->
          <div class="col-span-6 flex flex-col gap-4 reveal d1">
            <div class="deck-card p-5">
              <div class="flex items-center gap-3 mb-2">
                <span class="w-2 h-5 rounded-full bg-berry"></span>
                <h3 class="text-base font-bold text-white" data-edit-id="s5-b1-t">品牌定位與敘事架構</h3>
              </div>
              <p class="text-xs leading-6 text-slate-300" data-edit-id="s5-b1-d">梳理品牌核心價值主張（UVP）、目標受眾人物誌、差異化溝通語氣（Tone of Voice）與標語系統。</p>
            </div>
            <div class="deck-card p-5">
              <div class="flex items-center gap-3 mb-2">
                <span class="w-2 h-5 rounded-full bg-berry"></span>
                <h3 class="text-base font-bold text-white" data-edit-id="s5-b2-t">視覺識別與設計系統</h3>
              </div>
              <p class="text-xs leading-6 text-slate-300" data-edit-id="s5-b2-d">Logo 設計與重塑、色彩與字體規範、VI 品牌識別手冊，確保線上線下所有接觸點高度一致。</p>
            </div>
            <div class="deck-card p-5">
              <div class="flex items-center gap-3 mb-2">
                <span class="w-2 h-5 rounded-full bg-berry"></span>
                <h3 class="text-base font-bold text-white" data-edit-id="s5-b3-t">電商與行銷視覺升級</h3>
              </div>
              <p class="text-xs leading-6 text-slate-300" data-edit-id="s5-b3-d">季度主視覺 KV、產品商業攝影指導、包裝美學升級、高質感官網與電商商品頁設計。</p>
            </div>
          </div>

          <!-- Right: Stylized Brand Guideline Preview Mockup (6 cols) -->
          <div class="col-span-6 deck-card p-6 bg-navy-800/90 border-white/15 reveal d2">
            <div class="flex items-center justify-between pb-3 mb-4 border-b border-white/10">
              <span class="font-display text-[11px] font-bold tracking-[0.2em] text-berry-soft uppercase">BRAND GUIDELINE SYSTEM PREVIEW</span>
              <div class="flex gap-1.5">
                <span class="w-2.5 h-2.5 rounded-full bg-white/20"></span>
                <span class="w-2.5 h-2.5 rounded-full bg-white/20"></span>
                <span class="w-2.5 h-2.5 rounded-full bg-berry"></span>
              </div>
            </div>

            <!-- Swatches Row -->
            <div class="mb-4">
              <div class="text-[10px] font-display tracking-widest text-slate-400 uppercase mb-2">01 / COLOR SYSTEM</div>
              <div class="grid grid-cols-4 gap-2.5">
                <div class="p-2.5 rounded-lg bg-[#0A1120] border border-white/15">
                  <div class="h-8 rounded bg-[#0A1120] border border-white/10 mb-1.5"></div>
                  <div class="font-display text-[10px] text-white font-semibold">#0A1120</div>
                </div>
                <div class="p-2.5 rounded-lg bg-[#111A2E] border border-white/10">
                  <div class="h-8 rounded bg-[#D82E6B] mb-1.5"></div>
                  <div class="font-display text-[10px] text-white font-semibold">#D82E6B</div>
                </div>
                <div class="p-2.5 rounded-lg bg-[#111A2E] border border-white/10">
                  <div class="h-8 rounded bg-[#F472B6] mb-1.5"></div>
                  <div class="font-display text-[10px] text-white font-semibold">#F472B6</div>
                </div>
                <div class="p-2.5 rounded-lg bg-[#111A2E] border border-white/10">
                  <div class="h-8 rounded bg-[#F8FAFC] mb-1.5"></div>
                  <div class="font-display text-[10px] text-white font-semibold">#F8FAFC</div>
                </div>
              </div>
            </div>

            <!-- Typography & Tone Grid -->
            <div class="grid grid-cols-2 gap-3">
              <div class="p-3.5 rounded-xl bg-navy-900/90 border border-white/10">
                <div class="text-[10px] font-display tracking-widest text-slate-400 uppercase mb-1.5">02 / TYPOGRAPHY</div>
                <div class="font-display text-2xl font-bold text-white leading-none mb-1">Aa 永字</div>
                <div class="text-[11px] text-slate-400">Montserrat × Noto Sans TC</div>
              </div>
              <div class="p-3.5 rounded-xl bg-navy-900/90 border border-white/10">
                <div class="text-[10px] font-display tracking-widest text-slate-400 uppercase mb-1.5">03 / TONE OF VOICE</div>
                <div class="flex flex-wrap gap-1.5 mt-1">
                  <span class="px-2 py-0.5 rounded bg-berry/20 text-berry-soft text-[10px] font-medium">俐落精準</span>
                  <span class="px-2 py-0.5 rounded bg-white/10 text-slate-200 text-[10px] font-medium">觀點鮮明</span>
                  <span class="px-2 py-0.5 rounded bg-white/10 text-slate-200 text-[10px] font-medium">美感優先</span>
                </div>
              </div>
            </div>

            <!-- Packaging / KV Strip -->
            <div class="mt-3 p-3.5 rounded-xl bg-gradient-to-r from-berry/20 to-navy-900 border border-berry/35 flex items-center justify-between">
              <div>
                <div class="text-[10px] font-display tracking-widest text-berry-soft uppercase">04 / KV &amp; PACKAGING ALIGNMENT</div>
                <div class="text-xs text-white font-medium mt-0.5">主視覺 × 禮盒包裝 × 官網首頁 視覺一致化落地</div>
              </div>
              <span class="font-display text-xs font-bold text-berry">100%</span>
            </div>
          </div>
        </div>

        <!-- Footer -->
        <div class="flex items-center justify-between pt-3 border-t border-white/10 text-[11px] font-display tracking-widest text-slate-400 relative z-10">
          <span>BERRY INTEGRATED MARKETING COMPANY</span>
          <span class="text-white font-semibold">05 / 12</span>
        </div>
      </section>

      <!-- ===================================================================
           SLIDE 06 — SERVICE 02 DEEP DIVE (社群經營與短影音工場)
           =================================================================== -->
      <section class="slide justify-between" data-title="06 | SERVICE 02 — 社群經營與短影音工場">
        <div class="glow-berry" style="width: 420px; height: 420px; bottom: -180px; right: -80px;"></div>

        <!-- Header -->
        <div class="flex items-start justify-between relative z-10 reveal">
          <div>
            <div class="flex items-center gap-2.5 mb-2">
              <span class="font-display text-xs font-bold tracking-[0.24em] text-berry uppercase">SERVICE 02 / SOCIAL &amp; SHORT-FORM</span>
              <span class="h-[1px] w-10 bg-berry/50"></span>
            </div>
            <h2 class="text-[30px] font-bold text-white tracking-wide" data-edit-id="s6-h2">搶佔滑動時代的黃金 2 秒，讓品牌成為日常話題</h2>
          </div>
          <div class="flex items-center font-display font-bold text-lg tracking-[0.2em] text-white select-none">
            BERRY<span class="w-2 h-2 rounded-full bg-berry ml-0.5 -mt-3"></span>
          </div>
        </div>

        <!-- Split Layout -->
        <div class="grid grid-cols-12 gap-7 my-auto relative z-10">
          <!-- Left: Platform Role Matrix (6 cols) -->
          <div class="col-span-6 flex flex-col gap-3.5 reveal d1">
            <div class="font-display text-xs font-bold tracking-[0.18em] text-slate-400 uppercase mb-0.5">PLATFORM ROLE MATRIX | 社群平台角色分工</div>

            <div class="deck-card p-4 flex items-center gap-4">
              <div class="w-11 h-11 rounded-xl bg-berry/15 border border-berry/40 flex items-center justify-center font-display text-xs font-extrabold text-berry shrink-0">IG</div>
              <div>
                <h4 class="text-sm font-bold text-white" data-edit-id="s6-p1-t">Instagram</h4>
                <p class="text-xs text-slate-300 mt-0.5" data-edit-id="s6-p1-d">視覺美學與品牌感定調，透過 Reels 與限時動態深化粉絲黏著。</p>
              </div>
            </div>

            <div class="deck-card p-4 flex items-center gap-4">
              <div class="w-11 h-11 rounded-xl bg-white/10 border border-white/15 flex items-center justify-center font-display text-xs font-extrabold text-white shrink-0">@</div>
              <div>
                <h4 class="text-sm font-bold text-white" data-edit-id="s6-p2-t">Threads</h4>
                <p class="text-xs text-slate-300 mt-0.5" data-edit-id="s6-p2-d">活人感對話、時事接梗與觀點輸出，撬動高自然互動與破圈。</p>
              </div>
            </div>

            <div class="deck-card p-4 flex items-center gap-4">
              <div class="w-11 h-11 rounded-xl bg-berry/15 border border-berry/40 flex items-center justify-center font-display text-xs font-extrabold text-berry shrink-0">TT</div>
              <div>
                <h4 class="text-sm font-bold text-white" data-edit-id="s6-p3-t">TikTok / YouTube Shorts</h4>
                <p class="text-xs text-slate-300 mt-0.5" data-edit-id="s6-p3-d">爆款短影音與演算法流量紅利，快速觸達陌生潛在客群。</p>
              </div>
            </div>

            <div class="deck-card p-4 flex items-center gap-4">
              <div class="w-11 h-11 rounded-xl bg-white/10 border border-white/15 flex items-center justify-center font-display text-xs font-extrabold text-white shrink-0">OA</div>
              <div>
                <h4 class="text-sm font-bold text-white" data-edit-id="s6-p4-t">LINE 官方帳號</h4>
                <p class="text-xs text-slate-300 mt-0.5" data-edit-id="s6-p4-d">熟客互動、分眾標籤與高開信率推播，直接承接導購轉換。</p>
              </div>
            </div>
          </div>

          <!-- Right: Short-Form Production Pipeline (6 cols) -->
          <div class="col-span-6 flex flex-col justify-between reveal d2">
            <div class="font-display text-xs font-bold tracking-[0.18em] text-berry uppercase mb-3">PRODUCTION PIPELINE | 短影音工場標準製程</div>
            <div class="deck-card p-6 flex-1 flex flex-col justify-between relative">
              <div class="absolute left-[43px] top-12 bottom-12 w-[2px] bg-gradient-to-b from-berry via-berry/50 to-white/15"></div>

              <div class="flex items-start gap-4 relative z-10">
                <div class="w-9 h-9 rounded-full bg-berry text-white font-display text-xs font-bold flex items-center justify-center shrink-0 shadow-[0_0_14px_rgba(216,46,107,0.5)]">01</div>
                <div>
                  <h4 class="text-base font-bold text-white" data-edit-id="s6-s1-t">爆款鉤子腳本</h4>
                  <p class="text-xs text-slate-300 mt-0.5" data-edit-id="s6-s1-d">鎖定前 2 秒視覺與反差提問，設計高停看率的痛點情境腳本。</p>
                </div>
              </div>

              <div class="flex items-start gap-4 relative z-10">
                <div class="w-9 h-9 rounded-full bg-navy-700 border border-berry/60 text-white font-display text-xs font-bold flex items-center justify-center shrink-0">02</div>
                <div>
                  <h4 class="text-base font-bold text-white" data-edit-id="s6-s2-t">實景 / 棚拍製作</h4>
                  <p class="text-xs text-slate-300 mt-0.5" data-edit-id="s6-s2-d">兼具原生真實感與品牌質感，高效率批次拍攝月度素材庫。</p>
                </div>
              </div>

              <div class="flex items-start gap-4 relative z-10">
                <div class="w-9 h-9 rounded-full bg-navy-700 border border-berry/60 text-white font-display text-xs font-bold flex items-center justify-center shrink-0">03</div>
                <div>
                  <h4 class="text-base font-bold text-white" data-edit-id="s6-s3-t">節奏剪輯與動態字卡</h4>
                  <p class="text-xs text-slate-300 mt-0.5" data-edit-id="s6-s3-d">精準卡點、視覺重點字幕與無聲瀏覽優化，大幅拉升完播率。</p>
                </div>
              </div>

              <div class="flex items-start gap-4 relative z-10">
                <div class="w-9 h-9 rounded-full bg-navy-700 border border-white/30 text-berry-soft font-display text-xs font-bold flex items-center justify-center shrink-0">04</div>
                <div>
                  <h4 class="text-base font-bold text-white" data-edit-id="s6-s4-t">完播率與互動複盤</h4>
                  <p class="text-xs text-slate-300 mt-0.5" data-edit-id="s6-s4-d">逐秒檢視流失曲線與分享率，將爆款公式快速複製至下波企劃。</p>
                </div>
              </div>
            </div>
          </div>
        </div>

        <!-- Footer -->
        <div class="flex items-center justify-between pt-3 border-t border-white/10 text-[11px] font-display tracking-widest text-slate-400 relative z-10">
          <span>BERRY INTEGRATED MARKETING COMPANY</span>
          <span class="text-white font-semibold">06 / 12</span>
        </div>
      </section>

      <!-- ===================================================================
           SLIDE 07 — SERVICE 03 DEEP DIVE (影響力行銷與口碑矩陣)
           =================================================================== -->
      <section class="slide justify-between" data-title="07 | SERVICE 03 — 影響力行銷與口碑矩陣">
        <div class="glow-blue" style="width: 440px; height: 440px; top: -150px; right: 10%;"></div>

        <!-- Header -->
        <div class="flex items-start justify-between relative z-10 reveal">
          <div>
            <div class="flex items-center gap-2.5 mb-2">
              <span class="font-display text-xs font-bold tracking-[0.24em] text-berry uppercase">SERVICE 03 / INFLUENCER &amp; WORD-OF-MOUTH</span>
              <span class="h-[1px] w-10 bg-berry/50"></span>
            </div>
            <h2 class="text-[30px] font-bold text-white tracking-wide" data-edit-id="s7-h2">把「品牌自賣自誇」，變成「市場真實推薦」</h2>
          </div>
          <div class="flex items-center font-display font-bold text-lg tracking-[0.2em] text-white select-none">
            BERRY<span class="w-2 h-2 rounded-full bg-berry ml-0.5 -mt-3"></span>
          </div>
        </div>

        <!-- 3-Tier Pyramid Diagram -->
        <div class="flex flex-col items-center gap-3.5 my-auto relative z-10">
          <!-- Top Tier -->
          <div class="w-[62%] deck-card deck-card-featured p-5 flex items-center justify-between reveal d1">
            <div class="flex items-center gap-4">
              <span class="px-3 py-1 rounded-lg bg-berry text-white font-display text-xs font-bold tracking-wider">TOP TIER</span>
              <div>
                <h3 class="text-base font-bold text-white" data-edit-id="s7-t1-t">指標性 KOL / 聯名破圈</h3>
                <p class="text-xs text-slate-200 mt-0.5" data-edit-id="s7-t1-d">快速拉升品牌信任背書與話題高度，建立市場定錨印象。</p>
              </div>
            </div>
            <span class="font-display text-xs font-bold text-berry-soft uppercase">AWARENESS</span>
          </div>

          <!-- Mid Tier -->
          <div class="w-[80%] deck-card p-5 flex items-center justify-between reveal d2">
            <div class="flex items-center gap-4">
              <span class="px-3 py-1 rounded-lg bg-berry/20 border border-berry/50 text-berry-soft font-display text-xs font-bold tracking-wider">MID TIER</span>
              <div>
                <h3 class="text-base font-bold text-white" data-edit-id="s7-t2-t">垂直領域創作者 / 團購導購</h3>
                <p class="text-xs text-slate-300 mt-0.5" data-edit-id="s7-t2-d">深度開箱評測與實測對比，精準收割高意圖買單族群。</p>
              </div>
            </div>
            <span class="font-display text-xs font-bold text-slate-400 uppercase">CONVERSION</span>
          </div>

          <!-- Base Tier -->
          <div class="w-full deck-card p-5 flex items-center justify-between reveal d3">
            <div class="flex items-center gap-4">
              <span class="px-3 py-1 rounded-lg bg-white/10 border border-white/15 text-white font-display text-xs font-bold tracking-wider">BASE TIER</span>
              <div>
                <h3 class="text-base font-bold text-white" data-edit-id="s7-t3-t">百人 KOC 素人種草矩陣</h3>
                <p class="text-xs text-slate-300 mt-0.5" data-edit-id="s7-t3-d">鋪設 Dcard、Threads、IG 與搜尋口碑，打造「到處都看得到」的安心感，徹底消除購買疑慮。</p>
              </div>
            </div>
            <span class="font-display text-xs font-bold text-slate-400 uppercase">TRUST &amp; SEO</span>
          </div>

          <!-- Bottom Highlight Bar -->
          <div class="w-full mt-2 px-6 py-4 rounded-xl bg-gradient-to-r from-berry/25 via-berry/12 to-navy-800 border border-berry/55 flex items-center justify-between reveal d4">
            <div class="flex items-center gap-3">
              <span class="w-2.5 h-2.5 rounded-full bg-berry shadow-[0_0_10px_#D82E6B]"></span>
              <span class="text-sm font-bold text-white" data-edit-id="s7-bar">＋ 創作者素材白名單授權投放 (Partnership Ads)：將自然爆款貼文直接轉化為高 ROAS 廣告引擎</span>
            </div>
          </div>
        </div>

        <!-- Footer -->
        <div class="flex items-center justify-between pt-3 border-t border-white/10 text-[11px] font-display tracking-widest text-slate-400 relative z-10">
          <span>BERRY INTEGRATED MARKETING COMPANY</span>
          <span class="text-white font-semibold">07 / 12</span>
        </div>
      </section>

      <!-- ===================================================================
           SLIDE 08 — SERVICE 04 DEEP DIVE (成效廣告與電商增長引擎)
           =================================================================== -->
      <section class="slide justify-between" data-title="08 | SERVICE 04 — 成效廣告與電商增長引擎">
        <div class="glow-berry" style="width: 420px; height: 420px; top: -160px; left: -100px;"></div>

        <!-- Header -->
        <div class="flex items-start justify-between relative z-10 reveal">
          <div>
            <div class="flex items-center gap-2.5 mb-2">
              <span class="font-display text-xs font-bold tracking-[0.24em] text-berry uppercase">SERVICE 04 / PERFORMANCE &amp; CRM</span>
              <span class="h-[1px] w-10 bg-berry/50"></span>
            </div>
            <h2 class="text-[30px] font-bold text-white tracking-wide" data-edit-id="s8-h2">數據驅動每一分預算，從獲客到回購全鏈路優化</h2>
          </div>
          <div class="flex items-center font-display font-bold text-lg tracking-[0.2em] text-white select-none">
            BERRY<span class="w-2 h-2 rounded-full bg-berry ml-0.5 -mt-3"></span>
          </div>
        </div>

        <!-- Split Layout -->
        <div class="grid grid-cols-12 gap-7 my-auto relative z-10">
          <!-- Left: Paid Media Mix (6 cols) -->
          <div class="col-span-6 flex flex-col gap-3.5 reveal d1">
            <div class="font-display text-xs font-bold tracking-[0.18em] text-slate-400 uppercase mb-0.5">PAID MEDIA MIX | 全渠道成效投放</div>

            <div class="deck-card p-4 flex items-center justify-between">
              <div>
                <h4 class="text-sm font-bold text-white" data-edit-id="s8-m1-t">Meta 廣告與目錄再行銷</h4>
                <p class="text-xs text-slate-300 mt-0.5" data-edit-id="s8-m1-d">ASC 智能購物、動態商品目錄 (DPA) 與分層再行銷收割。</p>
              </div>
              <span class="font-display text-xs font-bold text-berry">META</span>
            </div>

            <div class="deck-card p-4 flex items-center justify-between">
              <div>
                <h4 class="text-sm font-bold text-white" data-edit-id="s8-m2-t">Google 搜尋 / PMax / YouTube</h4>
                <p class="text-xs text-slate-300 mt-0.5" data-edit-id="s8-m2-d">精準攔截高意圖搜尋需求，搭配最高成效廣告放大全網轉換。</p>
              </div>
              <span class="font-display text-xs font-bold text-berry">GOOGLE</span>
            </div>

            <div class="deck-card p-4 flex items-center justify-between">
              <div>
                <h4 class="text-sm font-bold text-white" data-edit-id="s8-m3-t">TikTok 資訊流與原生互動</h4>
                <p class="text-xs text-slate-300 mt-0.5" data-edit-id="s8-m3-d">Spark Ads 原生短影音加推，以低 CPM 獲取大量年輕潛在客群。</p>
              </div>
              <span class="font-display text-xs font-bold text-berry">TIKTOK</span>
            </div>

            <div class="deck-card p-4 flex items-center justify-between">
              <div>
                <h4 class="text-sm font-bold text-white" data-edit-id="s8-m4-t">LINE LAP 精準受眾觸及</h4>
                <p class="text-xs text-slate-300 mt-0.5" data-edit-id="s8-m4-d">跨 LINE 生態版位曝光與好友增粉，無縫串聯私域會員經營。</p>
              </div>
              <span class="font-display text-xs font-bold text-berry">LINE</span>
            </div>
          </div>

          <!-- Right: 4-Stage Visual Funnel (6 cols) -->
          <div class="col-span-6 flex flex-col justify-between reveal d2">
            <div class="font-display text-xs font-bold tracking-[0.18em] text-berry uppercase mb-3">CONVERSION &amp; RETENTION | 全鏈路漏斗優化</div>
            <div class="deck-card p-6 flex-1 flex flex-col justify-center gap-3 items-center">
              <div class="w-full p-3.5 rounded-xl bg-navy-700/80 border border-white/10 text-center">
                <div class="font-display text-[10px] text-berry-soft font-bold tracking-widest">STAGE 01</div>
                <div class="text-sm font-bold text-white" data-edit-id="s8-f1">精準流量獲取與素材 A/B 測試</div>
              </div>
              <div class="w-[88%] p-3.5 rounded-xl bg-navy-700/90 border border-white/10 text-center">
                <div class="font-display text-[10px] text-berry-soft font-bold tracking-widest">STAGE 02</div>
                <div class="text-sm font-bold text-white" data-edit-id="s8-f2">高轉換 Landing Page 健檢與優化</div>
              </div>
              <div class="w-[76%] p-3.5 rounded-xl bg-berry/15 border border-berry/45 text-center">
                <div class="font-display text-[10px] text-berry-soft font-bold tracking-widest">STAGE 03</div>
                <div class="text-sm font-bold text-white" data-edit-id="s8-f3">GA4 / CAPI 全鏈路轉換歸因</div>
              </div>
              <div class="w-[64%] p-3.5 rounded-xl bg-berry text-center shadow-[0_0_24px_rgba(216,46,107,0.4)]">
                <div class="font-display text-[10px] text-white/80 font-bold tracking-widest">STAGE 04</div>
                <div class="text-sm font-bold text-white" data-edit-id="s8-f4">LINE OA / EDM 自動化回購腳本</div>
              </div>
            </div>
          </div>
        </div>

        <!-- Footer -->
        <div class="flex items-center justify-between pt-3 border-t border-white/10 text-[11px] font-display tracking-widest text-slate-400 relative z-10">
          <span>BERRY INTEGRATED MARKETING COMPANY</span>
          <span class="text-white font-semibold">08 / 12</span>
        </div>
      </section>

      <!-- ===================================================================
           SLIDE 09 — SHOWCASE CASES (精選案例實績)
           =================================================================== -->
      <section class="slide justify-between" data-title="09 | 精選案例實績（範例模板）">
        <div class="glow-berry" style="width: 440px; height: 440px; bottom: -180px; right: -80px;"></div>

        <!-- Header -->
        <div class="flex items-start justify-between relative z-10 reveal">
          <div>
            <div class="flex items-center gap-3 mb-2">
              <span class="font-display text-xs font-bold tracking-[0.24em] text-berry uppercase">04 / SELECTED CASES</span>
              <span class="px-2.5 py-0.5 rounded-full bg-white/10 border border-white/15 text-[10.5px] text-slate-300">案例結構示範・點擊編輯即可替換為真實客戶數據</span>
            </div>
            <h2 class="text-[30px] font-bold text-white tracking-wide" data-edit-id="s9-h2">用實戰策略，為不同產業創造真實增長</h2>
          </div>
          <div class="flex items-center font-display font-bold text-lg tracking-[0.2em] text-white select-none">
            BERRY<span class="w-2 h-2 rounded-full bg-berry ml-0.5 -mt-3"></span>
          </div>
        </div>

        <!-- 3 Rich Case Study Cards -->
        <div class="grid grid-cols-3 gap-5 my-auto relative z-10">
          <!-- Case 01 -->
          <div class="deck-card p-6 flex flex-col justify-between h-[425px] reveal d1">
            <div>
              <div class="flex items-center justify-between mb-3">
                <span class="font-display text-xs font-bold text-berry tracking-widest">CASE 01</span>
                <span class="px-2.5 py-0.5 rounded bg-berry/15 text-berry-soft text-[11px] font-medium" data-edit-id="s9-c1-cat">美妝保養 DTC</span>
              </div>
              <h3 class="text-lg font-bold text-white mb-3 leading-snug" data-edit-id="s9-c1-title">LUNA BOTANICALS<br/>新品破圈專案</h3>
              <p class="text-xs leading-6 text-slate-300" data-edit-id="s9-c1-desc">百位 KOC 真實評測鋪底 ＋ Reels 痛點對比短影音 ＋ 網紅白名單廣告加推，快速打通新品信任與轉換。</p>
            </div>
            <div class="grid grid-cols-2 gap-3 pt-4 border-t border-white/10">
              <div class="p-3 rounded-xl bg-navy-900/90 border border-white/10">
                <div class="font-display text-2xl font-extrabold text-berry" data-edit-id="s9-c1-k1">4.8x</div>
                <div class="text-[10.5px] text-slate-400 mt-0.5" data-edit-id="s9-c1-l1">上線 45 天平均 ROAS</div>
              </div>
              <div class="p-3 rounded-xl bg-navy-900/90 border border-white/10">
                <div class="font-display text-2xl font-extrabold text-white" data-edit-id="s9-c1-k2">+240%</div>
                <div class="text-[10.5px] text-slate-400 mt-0.5" data-edit-id="s9-c1-l2">品牌關鍵字搜尋成長</div>
              </div>
            </div>
          </div>

          <!-- Case 02 -->
          <div class="deck-card deck-card-featured p-6 flex flex-col justify-between h-[425px] reveal d2">
            <div>
              <div class="flex items-center justify-between mb-3">
                <span class="font-display text-xs font-bold text-berry-soft tracking-widest">CASE 02</span>
                <span class="px-2.5 py-0.5 rounded bg-berry text-white text-[11px] font-medium" data-edit-id="s9-c2-cat">精品生活電商</span>
              </div>
              <h3 class="text-lg font-bold text-white mb-3 leading-snug" data-edit-id="s9-c2-title">KŌHĪ LAB<br/>社群轉型與會員回購</h3>
              <p class="text-xs leading-6 text-slate-200" data-edit-id="s9-c2-desc">重塑品牌視覺與 Threads 職人內容 ＋ LINE OA 風味測驗分眾推播，成功將一次性買家轉化為忠實熟客。</p>
            </div>
            <div class="grid grid-cols-2 gap-3 pt-4 border-t border-berry/35">
              <div class="p-3 rounded-xl bg-navy-900/90 border border-berry/30">
                <div class="font-display text-2xl font-extrabold text-berry" data-edit-id="s9-c2-k1">+310%</div>
                <div class="text-[10.5px] text-slate-300 mt-0.5" data-edit-id="s9-c2-l1">社群自然觸及提升</div>
              </div>
              <div class="p-3 rounded-xl bg-navy-900/90 border border-berry/30">
                <div class="font-display text-2xl font-extrabold text-white" data-edit-id="s9-c2-k2">32%</div>
                <div class="text-[10.5px] text-slate-300 mt-0.5" data-edit-id="s9-c2-l2">90 天回購率（原 14%）</div>
              </div>
            </div>
          </div>

          <!-- Case 03 -->
          <div class="deck-card p-6 flex flex-col justify-between h-[425px] reveal d3">
            <div>
              <div class="flex items-center justify-between mb-3">
                <span class="font-display text-xs font-bold text-berry tracking-widest">CASE 03</span>
                <span class="px-2.5 py-0.5 rounded bg-white/10 text-slate-200 text-[11px] font-medium" data-edit-id="s9-c3-cat">機能服飾品牌</span>
              </div>
              <h3 class="text-lg font-bold text-white mb-3 leading-snug" data-edit-id="s9-c3-title">VELO FIT<br/>跨界聯名與快閃體驗</h3>
              <p class="text-xs leading-6 text-slate-300" data-edit-id="s9-c3-desc">攜手健身創作者舉辦城市跑團 ＋ 沉浸式試穿快閃 ＋ UGC 打卡導流官網，實現線下人潮與線上業績雙爆發。</p>
            </div>
            <div class="grid grid-cols-2 gap-3 pt-4 border-t border-white/10">
              <div class="p-3 rounded-xl bg-navy-900/90 border border-white/10">
                <div class="font-display text-2xl font-extrabold text-berry" data-edit-id="s9-c3-k1">2,800+</div>
                <div class="text-[10.5px] text-slate-400 mt-0.5" data-edit-id="s9-c3-l1">單週精準受眾到場</div>
              </div>
              <div class="p-3 rounded-xl bg-navy-900/90 border border-white/10">
                <div class="font-display text-2xl font-extrabold text-white" data-edit-id="s9-c3-k2">18.5%</div>
                <div class="text-[10.5px] text-slate-400 mt-0.5" data-edit-id="s9-c3-l2">線下導流線上轉換率</div>
              </div>
            </div>
          </div>
        </div>

        <!-- Footer -->
        <div class="flex items-center justify-between pt-3 border-t border-white/10 text-[11px] font-display tracking-widest text-slate-400 relative z-10">
          <span>BERRY INTEGRATED MARKETING COMPANY</span>
          <span class="text-white font-semibold">09 / 12</span>
        </div>
      </section>

      <!-- ===================================================================
           SLIDE 10 — ENGAGEMENT MODELS (彈性合作方案)
           =================================================================== -->
      <section class="slide justify-between" data-title="10 | 彈性合作方案">
        <div class="glow-blue" style="width: 460px; height: 460px; top: -160px; right: -80px;"></div>

        <!-- Header -->
        <div class="flex items-start justify-between relative z-10 reveal">
          <div>
            <div class="flex items-center gap-2.5 mb-2">
              <span class="font-display text-xs font-bold tracking-[0.24em] text-berry uppercase">05 / PARTNERSHIP MODELS</span>
              <span class="h-[1px] w-10 bg-berry/50"></span>
            </div>
            <h2 class="text-[30px] font-bold text-white tracking-wide" data-edit-id="s10-h2">依品牌成長階段，選擇最適合的協作模式</h2>
          </div>
          <div class="flex items-center font-display font-bold text-lg tracking-[0.2em] text-white select-none">
            BERRY<span class="w-2 h-2 rounded-full bg-berry ml-0.5 -mt-3"></span>
          </div>
        </div>

        <!-- 3 Side-by-Side Plan Cards -->
        <div class="grid grid-cols-3 gap-6 my-auto relative z-10">
          <!-- Plan A -->
          <div class="deck-card p-7 flex flex-col justify-between h-[420px] reveal d1">
            <div>
              <div class="flex items-center justify-between mb-3">
                <span class="font-display text-xs font-bold text-slate-400 tracking-widest">PLAN A</span>
                <span class="px-2.5 py-0.5 rounded-full bg-white/10 text-[11px] text-slate-300" data-edit-id="s10-a-dur">1–3 個月</span>
              </div>
              <h3 class="text-xl font-bold text-white mb-1" data-edit-id="s10-a-t">專案衝刺型</h3>
              <div class="font-display text-xs text-berry-soft mb-5">Campaign Sprint</div>
              <p class="text-xs text-slate-400 mb-4" data-edit-id="s10-a-for">適合：新品上市、大促檔期、品牌視覺重塑。</p>
              <ul class="space-y-2.5 text-xs text-slate-200">
                <li class="flex items-start gap-2"><span class="text-berry">●</span><span data-edit-id="s10-a-1">單點主題企劃與創意定調</span></li>
                <li class="flex items-start gap-2"><span class="text-berry">●</span><span data-edit-id="s10-a-2">主視覺 KV 與爆款短影音製作</span></li>
                <li class="flex items-start gap-2"><span class="text-berry">●</span><span data-edit-id="s10-a-3">波段網紅口碑與廣告衝刺投放</span></li>
              </ul>
            </div>
            <div class="pt-4 border-t border-white/10 text-[11px] text-slate-400">快速引爆單一檔期市場聲量</div>
          </div>

          <!-- Plan B (Highlighted) -->
          <div class="deck-card deck-card-featured p-7 flex flex-col justify-between h-[420px] relative reveal d2">
            <span class="absolute -top-3 right-6 px-3.5 py-1 rounded-full bg-berry text-white text-[11px] font-bold tracking-wider shadow-[0_0_16px_rgba(216,46,107,0.6)]">最受歡迎</span>
            <div>
              <div class="flex items-center justify-between mb-3">
                <span class="font-display text-xs font-bold text-berry-soft tracking-widest">PLAN B</span>
                <span class="px-2.5 py-0.5 rounded-full bg-berry/25 text-[11px] text-white font-medium" data-edit-id="s10-b-dur">6–12 個月</span>
              </div>
              <h3 class="text-xl font-bold text-white mb-1" data-edit-id="s10-b-t">年度整合陪跑型</h3>
              <div class="font-display text-xs text-berry-soft mb-5">Integrated Retainer</div>
              <p class="text-xs text-slate-200 mb-4" data-edit-id="s10-b-for">適合：追求穩定複利成長與長期品牌累積。</p>
              <ul class="space-y-2.5 text-xs text-white">
                <li class="flex items-start gap-2"><span class="text-berry">●</span><span data-edit-id="s10-b-1">全年度社群代操與月度短影音產出</span></li>
                <li class="flex items-start gap-2"><span class="text-berry">●</span><span data-edit-id="s10-b-2">跨平台成效廣告與 LINE 私域優化</span></li>
                <li class="flex items-start gap-2"><span class="text-berry">●</span><span data-edit-id="s10-b-3">季度口碑矩陣佈局與專屬專案小組</span></li>
              </ul>
            </div>
            <div class="pt-4 border-t border-berry/40 text-[11px] text-berry-soft font-semibold">全方位外掛您的專屬品牌增長團隊</div>
          </div>

          <!-- Plan C -->
          <div class="deck-card p-7 flex flex-col justify-between h-[420px] reveal d3">
            <div>
              <div class="flex items-center justify-between mb-3">
                <span class="font-display text-xs font-bold text-slate-400 tracking-widest">PLAN C</span>
                <span class="px-2.5 py-0.5 rounded-full bg-white/10 text-[11px] text-slate-300" data-edit-id="s10-c-dur">彈性專案</span>
              </div>
              <h3 class="text-xl font-bold text-white mb-1" data-edit-id="s10-c-t">增長策略顧問型</h3>
              <div class="font-display text-xs text-berry-soft mb-5">Growth Advisory</div>
              <p class="text-xs text-slate-400 mb-4" data-edit-id="s10-c-for">適合：已有內部團隊、欲突破成長瓶頸之企業。</p>
              <ul class="space-y-2.5 text-xs text-slate-200">
                <li class="flex items-start gap-2"><span class="text-berry">●</span><span data-edit-id="s10-c-1">品牌定位健檢與轉換漏斗深度診斷</span></li>
                <li class="flex items-start gap-2"><span class="text-berry">●</span><span data-edit-id="s10-c-2">廣告帳戶結構優化與內部內容工作坊</span></li>
                <li class="flex items-start gap-2"><span class="text-berry">●</span><span data-edit-id="s10-c-3">月度高階策略複盤與下一季行動藍圖</span></li>
              </ul>
            </div>
            <div class="pt-4 border-t border-white/10 text-[11px] text-slate-400">賦能內部團隊，縮短試錯成本</div>
          </div>
        </div>

        <!-- Footer -->
        <div class="flex items-center justify-between pt-3 border-t border-white/10 text-[11px] font-display tracking-widest text-slate-400 relative z-10">
          <span>BERRY INTEGRATED MARKETING COMPANY</span>
          <span class="text-white font-semibold">10 / 12</span>
        </div>
      </section>

      <!-- ===================================================================
           SLIDE 11 — WORKFLOW (四步驟啟動合作)
           =================================================================== -->
      <section class="slide justify-between" data-title="11 | 四步驟啟動合作">
        <div class="glow-berry" style="width: 420px; height: 420px; top: -160px; right: -80px;"></div>

        <!-- Header -->
        <div class="flex items-start justify-between relative z-10 reveal">
          <div>
            <div class="flex items-center gap-2.5 mb-2">
              <span class="font-display text-xs font-bold tracking-[0.24em] text-berry uppercase">06 / HOW WE WORK</span>
              <span class="h-[1px] w-10 bg-berry/50"></span>
            </div>
            <h2 class="text-[30px] font-bold text-white tracking-wide" data-edit-id="s11-h2">透明高效的協作節奏，讓好想法快速落地</h2>
          </div>
          <div class="flex items-center font-display font-bold text-lg tracking-[0.2em] text-white select-none">
            BERRY<span class="w-2 h-2 rounded-full bg-berry ml-0.5 -mt-3"></span>
          </div>
        </div>

        <!-- 4 Connected Milestone Cards -->
        <div class="my-auto relative z-10 flex flex-col gap-7">
          <div class="grid grid-cols-4 gap-5 relative">
            <div class="absolute top-8 left-12 right-12 h-[2px] bg-gradient-to-r from-berry via-berry-soft/60 to-white/20 z-0"></div>

            <div class="deck-card p-6 relative z-10 reveal d1">
              <div class="w-12 h-12 rounded-full bg-berry text-white font-display font-extrabold text-sm flex items-center justify-center mb-4 shadow-[0_0_16px_rgba(216,46,107,0.5)]">01</div>
              <div class="font-display text-[11px] font-bold text-berry-soft tracking-widest mb-1">STEP 01</div>
              <h3 class="text-lg font-bold text-white mb-2.5" data-edit-id="s11-s1-t">品牌初診</h3>
              <p class="text-xs leading-6 text-slate-300" data-edit-id="s11-s1-d">深度訪談釐清商業目標、受眾輪廓與現階段成長瓶頸。</p>
            </div>

            <div class="deck-card p-6 relative z-10 reveal d2">
              <div class="w-12 h-12 rounded-full bg-navy-700 border-2 border-berry text-white font-display font-extrabold text-sm flex items-center justify-center mb-4">02</div>
              <div class="font-display text-[11px] font-bold text-berry-soft tracking-widest mb-1">STEP 02</div>
              <h3 class="text-lg font-bold text-white mb-2.5" data-edit-id="s11-s2-t">客製提案</h3>
              <p class="text-xs leading-6 text-slate-300" data-edit-id="s11-s2-d">5 個工作天內提出專屬策略藍圖、創意方向與 KPI 預估。</p>
            </div>

            <div class="deck-card p-6 relative z-10 reveal d3">
              <div class="w-12 h-12 rounded-full bg-navy-700 border-2 border-berry text-white font-display font-extrabold text-sm flex items-center justify-center mb-4">03</div>
              <div class="font-display text-[11px] font-bold text-berry-soft tracking-widest mb-1">STEP 03</div>
              <h3 class="text-lg font-bold text-white mb-2.5" data-edit-id="s11-s3-t">製作啟動</h3>
              <p class="text-xs leading-6 text-slate-300" data-edit-id="s11-s3-d">視覺定調、內容拍攝、創作者媒合與數據追蹤建置同步推進。</p>
            </div>

            <div class="deck-card p-6 relative z-10 reveal d4">
              <div class="w-12 h-12 rounded-full bg-navy-700 border-2 border-white/40 text-berry-soft font-display font-extrabold text-sm flex items-center justify-center mb-4">04</div>
              <div class="font-display text-[11px] font-bold text-berry-soft tracking-widest mb-1">STEP 04</div>
              <h3 class="text-lg font-bold text-white mb-2.5" data-edit-id="s11-s4-t">迭代複盤</h3>
              <p class="text-xs leading-6 text-slate-300" data-edit-id="s11-s4-d">每週成效快報、素材 A/B 測試優化，與月度增長策略會議。</p>
            </div>
          </div>

          <!-- Bottom Callout Bar -->
          <div class="rounded-2xl bg-gradient-to-r from-berry/25 via-berry/12 to-navy-800 border border-berry/50 p-5 flex items-center justify-between reveal d5">
            <div class="flex items-center gap-4">
              <span class="px-4 py-1.5 rounded-xl bg-berry text-white font-display text-sm font-extrabold tracking-wider shadow-[0_0_18px_rgba(216,46,107,0.45)]">5 DAYS</span>
              <span class="text-sm font-semibold text-white" data-edit-id="s11-bar">最快 5 個工作天內完成初版策略提案 ｜ 專案經理單一窗口高效對接</span>
            </div>
            <span class="font-display text-xs tracking-widest text-berry-soft uppercase hidden sm:inline">AGILE WORKFLOW</span>
          </div>
        </div>

        <!-- Footer -->
        <div class="flex items-center justify-between pt-3 border-t border-white/10 text-[11px] font-display tracking-widest text-slate-400 relative z-10">
          <span>BERRY INTEGRATED MARKETING COMPANY</span>
          <span class="text-white font-semibold">11 / 12</span>
        </div>
      </section>

      <!-- ===================================================================
           SLIDE 12 — CLOSING & CONTACT (結尾聯繫頁)
           =================================================================== -->
      <section class="slide bg-grid-subtle justify-between" data-title="12 | 結尾聯繫頁 — Ready to Make Your Mark?">
        <div class="glow-berry" style="width: 640px; height: 640px; top: 50%; left: 50%; transform: translate(-50%, -50%);"></div>

        <!-- Top Metadata -->
        <div class="flex items-center justify-between relative z-10 reveal">
          <span class="font-display text-xs font-bold tracking-[0.26em] text-berry uppercase">GET IN TOUCH</span>
          <span class="font-display text-xs tracking-widest text-slate-400">12 / 12</span>
        </div>

        <!-- Center Closing Statement & Full Logo -->
        <div class="flex flex-col items-center text-center relative z-10 my-auto">
          <h2 class="text-[38px] font-extrabold text-white tracking-wide mb-2 reveal d1" data-edit-id="s12-h2">讓下一個被市場記住的品牌，是你的。</h2>
          <p class="font-display text-xl font-semibold text-berry tracking-widest mb-10 reveal d2" data-edit-id="s12-sub">Ready to Make Your Mark?</p>

          <!-- Full SVG BERRY Logo -->
          <div class="reveal d3">
            <svg width="370" height="108" viewBox="0 0 470 136" fill="none" xmlns="http://www.w3.org/2000/svg" aria-label="BERRY INTEGRATED MARKETING COMPANY">
              <text x="230" y="78" text-anchor="middle" fill="#FFFFFF" font-family="Montserrat, sans-serif" font-weight="600" font-size="84" letter-spacing="14">BERRY</text>
              <circle cx="395" cy="18" r="11.5" fill="#D82E6B" />
              <circle cx="395" cy="18" r="18" fill="#D82E6B" fill-opacity="0.16" />
              <text x="235" y="116" text-anchor="middle" fill="#CBD5E1" font-family="Montserrat, sans-serif" font-weight="400" font-size="13.5" letter-spacing="6.4">INTEGRATED MARKETING COMPANY</text>
            </svg>
          </div>
        </div>

        <!-- Contact Info Footer Block -->
        <div class="grid grid-cols-3 gap-6 pt-5 border-t border-white/15 relative z-10 items-end reveal d4">
          <div>
            <div class="font-display text-[10px] font-bold tracking-[0.22em] text-berry uppercase mb-1">EMAIL</div>
            <div class="text-sm font-medium text-white" data-edit-id="s12-email">hello@berry-imc.com</div>
          </div>
          <div class="text-center">
            <div class="font-display text-[10px] font-bold tracking-[0.22em] text-berry uppercase mb-1">WEBSITE &amp; LOCATION</div>
            <div class="text-sm font-medium text-white" data-edit-id="s12-web">www.berry-imc.com ・ Taipei, Taiwan</div>
          </div>
          <div class="text-right">
            <div class="font-display text-[11px] text-slate-400" data-edit-id="s12-copy">© 2026 BERRY INTEGRATED MARKETING COMPANY.<br/>All Rights Reserved.</div>
          </div>
        </div>
      </section>

    </div>
  </div>

  <!-- Floating Bottom Navigation HUD -->
  <div id="hud-bar" aria-label="簡報控制列">
    <button class="hud-btn" id="btn-prev" title="上一頁 (←)">
      <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7"/></svg>
    </button>
    <button class="hud-btn font-display font-bold text-white" id="hud-counter" title="點擊開啟全頁總覽">01 / 12</button>
    <button class="hud-btn" id="btn-next" title="下一頁 (→ / Space)">
      <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7"/></svg>
    </button>

    <div class="w-[1px] h-4 bg-white/15 mx-1"></div>

    <button class="hud-btn" id="btn-grid" title="全頁總覽 (G)">
      <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M4 6a2 2 0 012-2h2a2 2 0 012 2v2a2 2 0 01-2 2H6a2 2 0 01-2-2V6zM14 6a2 2 0 012-2h2a2 2 0 012 2v2a2 2 0 01-2 2h-2a2 2 0 01-2-2V6zM4 16a2 2 0 012-2h2a2 2 0 012 2v2a2 2 0 01-2 2H6a2 2 0 01-2-2v-2zM14 16a2 2 0 012-2h2a2 2 0 012 2v2a2 2 0 01-2 2h-2a2 2 0 01-2-2v-2z"/></svg>
      <span class="hidden sm:inline">全頁總覽</span>
    </button>

    <button class="hud-btn" id="btn-edit" title="編輯文案 (E)">
      <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M11 5H6a2 2 0 00-2 2v11a2 2 0 002 2h11a2 2 0 002-2v-5m-1.414-9.414a2 2 0 112.828 2.828L11.828 15H9v-2.828l8.586-8.586z"/></svg>
      <span class="hidden sm:inline">編輯文案</span>
    </button>

    <button class="hud-btn" id="btn-reset" title="重設所有已修改文案">
      <span>重設預設內容</span>
    </button>

    <button class="hud-btn" id="btn-print" title="匯出 PDF">
      <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M17 17h2a2 2 0 002-2v-4a2 2 0 00-2-2H5a2 2 0 00-2 2v4a2 2 0 002 2h2m2 4h6a2 2 0 002-2v-4a2 2 0 00-2-2H9a2 2 0 00-2 2v4a2 2 0 002 2zm8-12V5a2 2 0 00-2-2H9a2 2 0 00-2 2v4h10z"/></svg>
      <span class="hidden sm:inline">匯出 PDF</span>
    </button>

    <button class="hud-btn" id="btn-fullscreen" title="全螢幕 (F)">
      <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M4 8V4m0 0h4M4 4l5 5m11-1V4m0 0h-4m4 0l-5 5M4 16v4m0 0h4m-4 0l5-5m11 5l-5-5m5 5v-4m0 4h-4"/></svg>
    </button>
  </div>

  <!-- Bottom Progress Bar -->
  <div id="progress-track" title="點擊跳轉頁面">
    <div id="progress-fill"></div>
  </div>

  <!-- Overview Grid Modal -->
  <div id="grid-modal" aria-modal="true" role="dialog">
    <div class="flex items-center justify-between mb-6 pb-4 border-b border-white/10">
      <div class="flex items-center gap-3">
        <span class="font-display font-bold text-xl tracking-[0.2em] text-white">BERRY<span class="inline-block w-2 h-2 rounded-full bg-berry ml-0.5 align-top"></span></span>
        <span class="text-sm text-slate-400">全頁總覽（點擊卡片快速跳轉）</span>
      </div>
      <button id="btn-close-grid" class="px-4 py-1.5 rounded-full bg-white/10 hover:bg-berry text-white text-xs font-medium transition cursor-pointer">關閉 (Esc)</button>
    </div>
    <div id="grid-container" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-4"></div>
  </div>

  <script>
    (function () {
      const STORAGE_KEY = 'berry_imc_deck_edits_v2';
      const slides = Array.from(document.querySelectorAll('.slide'));
      const editableEls = Array.from(document.querySelectorAll('[data-edit-id]'));
      const defaultContent = {};
      const totalSlides = slides.length;
      let currentIndex = 0;
      let isEditMode = false;

      const scaler = document.getElementById('slide-scaler');
      const hudCounter = document.getElementById('hud-counter');
      const progressFill = document.getElementById('progress-fill');
      const progressTrack = document.getElementById('progress-track');
      const gridModal = document.getElementById('grid-modal');
      const gridContainer = document.getElementById('grid-container');
      const btnEdit = document.getElementById('btn-edit');
      const btnReset = document.getElementById('btn-reset');
      const toast = document.getElementById('toast');
      let toastTimer = null;

      function showToast(msg) {
        toast.textContent = msg;
        toast.classList.add('show');
        clearTimeout(toastTimer);
        toastTimer = setTimeout(() => toast.classList.remove('show'), 2600);
      }

      /* Snapshot defaults & restore saved edits from localStorage */
      function initEditableStorage() {
        let saved = {};
        try {
          saved = JSON.parse(localStorage.getItem(STORAGE_KEY) || '{}');
        } catch (e) {
          saved = {};
        }

        editableEls.forEach(el => {
          const id = el.getAttribute('data-edit-id');
          defaultContent[id] = el.innerHTML;
          if (saved[id] !== undefined) {
            el.innerHTML = saved[id];
          }
          el.addEventListener('input', () => {
            try {
              const current = JSON.parse(localStorage.getItem(STORAGE_KEY) || '{}');
              current[id] = el.innerHTML;
              localStorage.setItem(STORAGE_KEY, JSON.stringify(current));
            } catch (e) {}
          });
        });
      }

      function resetEdits() {
        try {
          localStorage.removeItem(STORAGE_KEY);
        } catch (e) {}
        editableEls.forEach(el => {
          const id = el.getAttribute('data-edit-id');
          if (defaultContent[id] !== undefined) {
            el.innerHTML = defaultContent[id];
          }
        });
        showToast('已恢復為預設簡報文案');
      }

      function scaleCanvas() {
        const vw = window.innerWidth;
        const vh = window.innerHeight;
        const padding = vw < 640 ? 12 : 32;
        const scale = Math.min((vw - padding) / 1280, (vh - padding) / 720);
        scaler.style.transform = `scale(${Math.max(scale, 0.2)})`;
      }

      function formatNum(n) {
        return String(n).padStart(2, '0');
      }

      function goToSlide(index) {
        if (index < 0) index = 0;
        if (index >= totalSlides) index = totalSlides - 1;
        currentIndex = index;

        slides.forEach((slide, i) => {
          slide.classList.remove('active', 'prev');
          if (i === currentIndex) slide.classList.add('active');
          else if (i < currentIndex) slide.classList.add('prev');
        });

        hudCounter.textContent = `${formatNum(currentIndex + 1)} / ${formatNum(totalSlides)}`;
        progressFill.style.width = `${((currentIndex + 1) / totalSlides) * 100}%`;
        updateGridActive();
      }

      function nextSlide() {
        if (currentIndex < totalSlides - 1) goToSlide(currentIndex + 1);
      }

      function prevSlide() {
        if (currentIndex > 0) goToSlide(currentIndex - 1);
      }

      function buildGrid() {
        gridContainer.innerHTML = '';
        slides.forEach((slide, idx) => {
          const title = slide.getAttribute('data-title') || `Slide ${idx + 1}`;
          const card = document.createElement('button');
          card.className = 'text-left p-4 rounded-xl bg-navy-800/90 border border-white/10 hover:border-berry transition flex flex-col justify-between h-28 cursor-pointer';
          card.innerHTML = `
            <div class="flex items-center justify-between w-full">
              <span class="font-display text-xs font-bold text-berry">${formatNum(idx + 1)}</span>
              <span class="w-2 h-2 rounded-full ${idx === currentIndex ? 'bg-berry' : 'bg-white/15'}"></span>
            </div>
            <div class="text-sm font-semibold text-white line-clamp-2">${title}</div>
          `;
          card.addEventListener('click', () => {
            goToSlide(idx);
            toggleGrid(false);
          });
          gridContainer.appendChild(card);
        });
      }

      function updateGridActive() {
        Array.from(gridContainer.children).forEach((card, idx) => {
          if (idx === currentIndex) card.classList.add('border-berry', 'bg-berry/10');
          else card.classList.remove('border-berry', 'bg-berry/10');
        });
      }

      function toggleGrid(forceState) {
        const shouldOpen = typeof forceState === 'boolean' ? forceState : !gridModal.classList.contains('open');
        gridModal.classList.toggle('open', shouldOpen);
        if (shouldOpen) updateGridActive();
      }

      function toggleEditMode() {
        isEditMode = !isEditMode;
        document.body.classList.toggle('edit-mode', isEditMode);
        btnEdit.classList.toggle('active-toggle', isEditMode);
        editableEls.forEach(el => el.setAttribute('contenteditable', isEditMode ? 'true' : 'false'));
        showToast(isEditMode ? '已開啟編輯模式：點擊文案直接修改（自動儲存）' : '已關閉編輯模式');
      }

      function toggleFullscreen() {
        try {
          if (!document.fullscreenElement) document.documentElement.requestFullscreen();
          else document.exitFullscreen();
        } catch (err) {
          showToast('目前瀏覽器不支援全螢幕切換');
        }
      }

      /* Listeners */
      document.getElementById('btn-prev').addEventListener('click', prevSlide);
      document.getElementById('btn-next').addEventListener('click', nextSlide);
      hudCounter.addEventListener('click', () => toggleGrid());
      document.getElementById('btn-grid').addEventListener('click', () => toggleGrid());
      document.getElementById('btn-close-grid').addEventListener('click', () => toggleGrid(false));
      btnEdit.addEventListener('click', toggleEditMode);
      btnReset.addEventListener('click', resetEdits);
      document.getElementById('btn-print').addEventListener('click', () => window.print());
      document.getElementById('btn-fullscreen').addEventListener('click', toggleFullscreen);

      progressTrack.addEventListener('click', (e) => {
        const rect = progressTrack.getBoundingClientRect();
        const ratio = (e.clientX - rect.left) / rect.width;
        goToSlide(Math.min(totalSlides - 1, Math.max(0, Math.floor(ratio * totalSlides))));
      });

      document.addEventListener('keydown', (e) => {
        if (isEditMode && document.activeElement && document.activeElement.getAttribute('contenteditable') === 'true') {
          if (e.key === 'Escape') document.activeElement.blur();
          return;
        }
        if (e.key === 'ArrowRight' || e.key === 'ArrowDown' || e.key === ' ') {
          e.preventDefault();
          nextSlide();
        } else if (e.key === 'ArrowLeft' || e.key === 'ArrowUp') {
          e.preventDefault();
          prevSlide();
        } else if (e.key === 'g' || e.key === 'G') {
          e.preventDefault();
          toggleGrid();
        } else if (e.key === 'e' || e.key === 'E') {
          e.preventDefault();
          toggleEditMode();
        } else if (e.key === 'f' || e.key === 'F') {
          e.preventDefault();
          toggleFullscreen();
        } else if (e.key === 'Escape') {
          toggleGrid(false);
        }
      });

      /* Touch Swipe */
      let touchStartX = 0;
      document.addEventListener('touchstart', (e) => {
        touchStartX = e.changedTouches[0].screenX;
      }, { passive: true });
      document.addEventListener('touchend', (e) => {
        if (isEditMode) return;
        const dx = e.changedTouches[0].screenX - touchStartX;
        if (Math.abs(dx) > 50) {
          if (dx < 0) nextSlide();
          else prevSlide();
        }
      }, { passive: true });

      window.addEventListener('resize', scaleCanvas);
      window.addEventListener('load', () => {
        initEditableStorage();
        scaleCanvas();
        buildGrid();
        goToSlide(0);
      });
    })();
  </script>
</body>
</html>
