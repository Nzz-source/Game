<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Aether Duel: Huyền Thoại Thẻ Bài</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@700;800;900&family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <style>
    body {
      font-family: 'Inter', sans-serif;
      background: radial-gradient(circle at top, #181e38 0%, #090d1a 60%, #05070e 100%);
      color: #f1f5f9;
      min-height: 100vh;
      overflow-x: hidden;
      user-select: none;
    }
    .font-epic {
      font-family: 'Cinzel', serif;
    }

    /* Card Aesthetics & Hover Depth */
    .duel-card {
      transition: transform 0.22s cubic-bezier(0.22, 1, 0.36, 1), box-shadow 0.22s ease, border-color 0.22s ease;
      transform-style: preserve-3d;
    }
    .duel-card:hover {
      transform: translateY(-8px) scale(1.04);
      z-index: 30;
    }

    /* Card Draw Animation */
    @keyframes cardDrawIn {
      0% {
        opacity: 0;
        transform: translateX(65px) translateY(-25px) rotate(14deg) scale(0.75);
      }
      65% {
        opacity: 1;
        transform: translateX(-4px) translateY(2px) rotate(-2deg) scale(1.03);
      }
      100% {
        opacity: 1;
        transform: translateX(0) translateY(0) rotate(0deg) scale(1);
      }
    }
    .card-draw-anim {
      animation: cardDrawIn 0.45s cubic-bezier(0.22, 1, 0.36, 1) forwards;
    }

    /* Card Frame Themes */
    .frame-monster-normal {
      background: linear-gradient(160deg, #b8864b 0%, #8a5a2b 55%, #5c3818 100%);
      border-color: #f6c478;
    }
    .frame-monster-tribute {
      background: linear-gradient(160deg, #9b5128 0%, #6e2c14 55%, #421708 100%);
      border-color: #fb923c;
    }
    .frame-monster-ice {
      background: linear-gradient(160deg, #0ea5e9 0%, #0369a1 55%, #0c4a6e 100%);
      border-color: #7dd3fc;
    }
    .frame-spell {
      background: linear-gradient(160deg, #138a72 0%, #0a5c4b 55%, #05382e 100%);
      border-color: #34d399;
    }
    .frame-trap {
      background: linear-gradient(160deg, #9d2463 0%, #6d1442 55%, #400926 100%);
      border-color: #f472b6;
    }
    .frame-facedown {
      background: radial-gradient(circle at center, #3b2667 0%, #1c1238 65%, #0f0921 100%);
      border-color: #818cf8;
    }

    /* Field Zones */
    .board-zone {
      background: rgba(15, 23, 42, 0.65);
      border: 1.5px dashed rgba(148, 163, 184, 0.25);
      transition: all 0.2s ease;
    }
    .board-zone.targetable {
      border: 2px solid #f43f5e;
      box-shadow: 0 0 18px rgba(244, 63, 94, 0.55);
      cursor: pointer;
      animation: pulseTarget 1.1s infinite;
    }
    .board-zone.attacker-selected {
      border: 2px solid #facc15;
      box-shadow: 0 0 20px rgba(250, 204, 21, 0.7);
    }

    @keyframes pulseTarget {
      0%, 100% { transform: scale(1); }
      50% { transform: scale(1.03); }
    }

    /* Clutch Mode Glow (LP <= 2000) */
    .clutch-active {
      box-shadow: 0 0 25px rgba(239, 68, 68, 0.55), inset 0 0 15px rgba(239, 68, 68, 0.35);
      border-color: #ef4444 !important;
      animation: clutchPulse 1.5s infinite;
    }
    @keyframes clutchPulse {
      0%, 100% { box-shadow: 0 0 18px rgba(239, 68, 68, 0.45); }
      50% { box-shadow: 0 0 32px rgba(239, 68, 68, 0.85); }
    }

    /* Critical Danger Screen Vignette (LP < 500) */
    .critical-danger-vignette {
      box-shadow: inset 0 0 75px rgba(220, 38, 38, 0.75);
      animation: criticalHeartbeat 0.85s infinite;
    }
    @keyframes criticalHeartbeat {
      0%, 100% { box-shadow: inset 0 0 45px rgba(220, 38, 38, 0.5); }
      30% { box-shadow: inset 0 0 95px rgba(239, 68, 68, 0.9); }
    }

    /* Trap Counter Flash & Screen Shake */
    @keyframes screenShake {
      0%, 100% { transform: translate(0, 0); }
      20% { transform: translate(-7px, 4px); }
      40% { transform: translate(7px, -4px); }
      60% { transform: translate(-5px, -3px); }
      80% { transform: translate(5px, 3px); }
    }
    .shake-effect {
      animation: screenShake 0.42s ease-in-out;
    }

    /* Dice Roll Animation */
    @keyframes diceTumble {
      0% { transform: rotate(0deg) scale(0.6); }
      35% { transform: rotate(190deg) scale(1.18); }
      70% { transform: rotate(320deg) scale(0.95); }
      100% { transform: rotate(360deg) scale(1); }
    }
    .dice-roll-anim {
      animation: diceTumble 0.55s cubic-bezier(0.22, 1, 0.36, 1);
    }

    /* Floating Damage & Action Banner */
    @keyframes floatUpFade {
      0% { opacity: 1; transform: translateY(0) scale(0.8); }
      30% { opacity: 1; transform: translateY(-18px) scale(1.15); }
      100% { opacity: 0; transform: translateY(-55px) scale(0.95); }
    }
    .floating-dmg {
      animation: floatUpFade 1.2s ease-out forwards;
      pointer-events: none;
    }

    @keyframes bannerPop {
      0% { opacity: 0; transform: scale(0.65); }
      18% { opacity: 1; transform: scale(1.06); }
      82% { opacity: 1; transform: scale(1); }
      100% { opacity: 0; transform: scale(0.95); }
    }
    .action-banner-anim {
      animation: bannerPop 1.6s cubic-bezier(0.22, 1, 0.36, 1) forwards;
    }

    @keyframes victoryZoom {
      0% { opacity: 0; transform: scale(0.4) rotate(-4deg); }
      55% { opacity: 1; transform: scale(1.12) rotate(1deg); }
      100% { opacity: 1; transform: scale(1) rotate(0deg); }
    }
    .victory-title-anim {
      animation: victoryZoom 0.7s cubic-bezier(0.22, 1, 0.36, 1) forwards;
    }

    /* Premium Badge Glow */
    .badge-domixi {
      background: linear-gradient(90deg, #f59e0b, #ef4444, #ec4899, #f59e0b);
      background-size: 200% auto;
      animation: shineGradient 2.4s linear infinite;
    }
    @keyframes shineGradient {
      to { background-position: 200% center; }
    }

    /* Custom Scrollbar */
    ::-webkit-scrollbar { width: 6px; height: 6px; }
    ::-webkit-scrollbar-track { background: rgba(15, 23, 42, 0.5); }
    ::-webkit-scrollbar-thumb { background: rgba(245, 158, 11, 0.45); border-radius: 9999px; }

    /* Xoay ngang bằng CSS khi máy không cho khóa hướng (ví dụ iPhone) */
    html.force-land { overflow: hidden; }
    html.force-land body { position: fixed; top: 0; left: 100vw; width: 100vh; width: 100dvh; height: 100vw; min-height: 0 !important; overflow: auto; transform: rotate(90deg); transform-origin: top left; }
    html.land header { position: static; }
    html.land body.in-duel header { display: none; }
    html.land #screen-duel:not(.hidden) { display: grid; grid-template-columns: 170px minmax(0, 1fr); align-content: start; max-width: none; padding: 4px; gap: 4px; }
    html.land #screen-duel > :nth-child(2) { grid-column: 1; grid-row: 1; flex-direction: column; justify-content: flex-start; padding: 4px; }
    html.land #screen-duel > :nth-child(3) { display: none; }
    html.land #screen-duel > :nth-child(4) { grid-column: 2; grid-row: 1; padding: 4px; gap: 3px; }
    html.land #screen-duel > :nth-child(5) { grid-column: 1 / -1; padding: 3px; display: flex; gap: 4px; margin: 0; }
    html.land #screen-duel > :nth-child(5) > :first-child { width: 170px; flex: none; flex-direction: column; justify-content: center; margin: 0; }
    html.land #my-hand { flex: 1; min-width: 0; min-height: 0; margin: 0; justify-content: flex-start; }
    html.land #opp-st-zones > *, html.land #my-st-zones > * { height: 30px !important; min-height: 0 !important; overflow: hidden; }
    html.land #opp-monster-zones > *, html.land #my-monster-zones > * { height: 54px !important; min-height: 0 !important; overflow: hidden; }
    html.land #my-hand > * { height: 92px !important; min-height: 0 !important; overflow: hidden; }
    html.land #screen-duel > :nth-child(2) { gap: 3px; }
    html.land #screen-duel > :nth-child(2) > :last-child { flex-wrap: wrap; justify-content: center; gap: 3px; }
    html.land #screen-duel > :nth-child(5) > :first-child { gap: 3px; }
    html.land #opp-panel, html.land #my-panel { padding-top: 0; padding-bottom: 0; }
    html.land [id^="modal-"]:not([id$="-box"]) { overflow: auto; }
    html.land [id^="modal-"]:not([id$="-box"]) > * { max-height: 100%; overflow: auto; margin: auto; }
  </style>
</head>
<body class="flex flex-col min-h-screen">

  <!-- Critical LP < 500 Overlay -->
  <div id="critical-vignette" class="hidden fixed inset-0 pointer-events-none z-40 critical-danger-vignette"></div>

  <!-- Top Navigation Header -->
  <button id="btn-landscape" type="button" onclick="toggleLandscape()" class="fixed z-[60] right-1 bottom-1 px-2.5 py-1.5 rounded-full bg-amber-500 text-slate-950 text-xs font-black shadow-lg lg:hidden">📱 Ngang</button>
  <header class="w-full bg-slate-950/90 border-b border-amber-500/25 backdrop-blur-md sticky top-0 z-40">
    <div class="max-w-7xl mx-auto px-3 sm:px-5 py-2.5 flex flex-wrap items-center justify-between gap-2">
      <div class="flex items-center gap-2.5 cursor-pointer" onclick="showScreen('menu')">
        <div class="w-9 h-9 rounded-xl bg-gradient-to-br from-amber-400 via-orange-500 to-rose-600 flex items-center justify-center shadow-lg shadow-amber-500/20">
          <svg class="w-5 h-5 text-slate-950" fill="currentColor" viewBox="0 0 24 24"><path d="M12 2L14.8 8.8L22 9.5L16.5 14.2L18.2 21.3L12 17.5L5.8 21.3L7.5 14.2L2 9.5L9.2 8.8L12 2Z"/></svg>
        </div>
        <div>
          <h1 class="font-epic text-base sm:text-lg font-black tracking-wider bg-gradient-to-r from-amber-200 via-amber-400 to-orange-400 bg-clip-text text-transparent">
            AETHER DUEL
          </h1>
          <p class="text-[10px] text-slate-400 hidden sm:block">Đấu Trường Thẻ Bài Chiến Thuật • Bộ 40 Lá</p>
        </div>
      </div>

      <!-- Player Profile, Level/XP, Gold & Ruby Pill -->
      <div id="header-player-pill" class="hidden flex items-center gap-2 bg-slate-900/95 border border-slate-700/80 px-2.5 py-1.5 rounded-xl flex-wrap">
        <div class="flex items-center gap-1.5 pr-2 border-r border-slate-700">
          <button type="button" onclick="document.getElementById('avatar-file').click()" title="Đổi avatar (512×512)" class="relative"><span id="header-player-avatar" class="text-2xl block w-10 h-10 leading-10 text-center">🐉</span><span class="absolute -bottom-1 -right-1 text-[10px]">📷</span></button>
          <input id="avatar-file" type="file" accept="image/*" class="hidden" onchange="uploadAvatar(this)">
          <div class="flex flex-col">
            <div class="flex items-center gap-1.5">
              <span id="header-player-name" class="text-xs font-bold text-amber-300 max-w-[95px] truncate">Bài Thủ</span>
              <span id="header-player-badge"></span>
              <span id="header-player-lv" class="px-1.5 py-0.5 rounded bg-indigo-950 border border-indigo-400/50 text-[10px] font-black text-indigo-300">Lv.0</span>
            </div>
            <div class="flex items-center gap-1.5 mt-0.5">
              <div class="w-16 sm:w-20 h-1.5 bg-slate-800 rounded-full overflow-hidden">
                <div id="header-xp-bar" class="h-full bg-gradient-to-r from-indigo-400 to-cyan-300 transition-all duration-500" style="width: 0%"></div>
              </div>
              <span id="header-xp-text" class="text-[9px] font-bold text-slate-400">0/100 XP</span>
            </div>
          </div>
        </div>
        <!-- Gold & Ruby -->
        <div class="flex items-center gap-2 text-xs font-extrabold">
          <span class="flex items-center gap-1 bg-amber-950/70 border border-amber-500/40 px-2 py-0.5 rounded-lg text-amber-300" title="Vàng">
            🪙 <span id="header-gold">0</span>
          </span>
          <span class="flex items-center gap-1 bg-rose-950/70 border border-rose-500/40 px-2 py-0.5 rounded-lg text-rose-300" title="Ruby">
            💎 <span id="header-ruby">0</span>
          </span>
        </div>
        <button onclick="openShop()" class="px-2 py-1 rounded-lg bg-gradient-to-r from-amber-500 to-orange-500 hover:from-amber-400 hover:to-orange-400 text-slate-950 font-extrabold text-[11px] shadow">
          🏪 Shop
        </button>
        <button onclick="openDeckBuilder()" class="px-2 py-1 rounded-lg bg-indigo-600 hover:bg-indigo-500 text-white font-bold text-[11px] shadow">
          🃏 Bộ Bài (<span id="header-deck-count">40</span>)
        </button>
        <button onclick="logoutAccount()" class="text-[11px] text-slate-400 hover:text-rose-300 px-1.5 py-0.5 rounded bg-slate-800" title="Đăng xuất">
          Thoát
        </button>
      </div>

      <div class="flex items-center gap-1.5">
        <button onclick="toggleSound()" id="btn-sound" class="px-2.5 py-1.5 rounded-lg bg-slate-800/90 hover:bg-slate-700 text-xs font-medium border border-slate-700 transition">
          🔊 Âm Thanh
        </button>
        <button onclick="openModal('modal-rules')" class="px-2.5 py-1.5 rounded-lg bg-slate-800/90 hover:bg-slate-700 text-xs font-medium border border-slate-700 transition">
          📜 Luật Chơi
        </button>
        <button onclick="showScreen('menu')" class="px-2.5 py-1.5 rounded-lg bg-amber-500/20 hover:bg-amber-500/30 text-amber-300 text-xs font-semibold border border-amber-500/40 transition">
          🏠 Sảnh Chính
        </button>
      </div>
    </div>
  </header>

  <!-- ==================== SCREEN 0: ACCOUNT LOGIN & REGISTER ==================== -->
  <main id="screen-login" class="flex-1 flex items-center justify-center p-4">
    <div class="max-w-md w-full bg-slate-900/95 border-2 border-amber-500/40 rounded-3xl p-6 sm:p-7 shadow-2xl space-y-5">
      <div class="text-center space-y-1.5">
        <div class="w-14 h-14 mx-auto rounded-2xl bg-gradient-to-br from-amber-400 to-orange-600 flex items-center justify-center text-3xl shadow-lg">
          ⚔️
        </div>
        <h2 class="font-epic text-2xl font-black text-amber-300">TÀI KHOẢN BÀI THỦ</h2>
        <p class="text-xs text-slate-400">Đăng nhập bằng Tên Hiển Thị & Mật Khẩu để lưu Cấp độ (Lv), XP, Vàng, Ruby, Bộ bài 40 lá và Huy Hiệu!</p>
      </div>

      <!-- Auth Mode Switcher -->
      <div class="grid grid-cols-2 gap-2 bg-slate-950 p-1 rounded-2xl border border-slate-800">
        <button type="button" id="tab-login" onclick="switchAuthTab('login')" class="py-2 rounded-xl text-xs font-extrabold bg-amber-500 text-slate-950 transition">
          🔑 Đăng Nhập
        </button>
        <button type="button" id="tab-register" onclick="switchAuthTab('register')" class="py-2 rounded-xl text-xs font-extrabold text-slate-400 hover:text-white transition">
          📝 Đăng Ký Mới
        </button>
      </div>

      <!-- Error / Status Box -->
      <div id="auth-error-box" class="hidden p-3 rounded-xl bg-rose-950/90 border border-rose-500/60 text-rose-200 text-xs font-semibold"></div>

      <!-- LOGIN FORM -->
      <form id="form-login" onsubmit="handleLoginSubmit(event)" class="space-y-3.5">
        <div>
          <label class="block text-xs font-bold text-slate-300 mb-1">Tên Hiển Thị Trong Game</label>
          <input id="login-name" type="text" maxlength="20" required placeholder="Nhập tên nhân vật của bạn..."
            class="w-full px-4 py-2.5 rounded-xl bg-slate-950 border border-slate-700 focus:border-amber-400 focus:outline-none text-sm font-semibold text-white" />
        </div>

        <div>
          <label class="block text-xs font-bold text-slate-300 mb-1">Mật Khẩu</label>
          <input id="login-password" type="password" required placeholder="••••••••"
            class="w-full px-4 py-2.5 rounded-xl bg-slate-950 border border-slate-700 focus:border-amber-400 focus:outline-none text-sm font-semibold text-white" />
        </div>

        <button id="btn-login-submit" type="submit" class="w-full py-3 rounded-2xl bg-gradient-to-r from-amber-500 to-orange-600 hover:from-amber-400 hover:to-orange-500 text-slate-950 font-black text-sm shadow-lg transition">
          🚀 Đăng Nhập Vào Đấu Trường
        </button>
      </form>

      <!-- REGISTER FORM -->
      <form id="form-register" onsubmit="handleRegisterSubmit(event)" class="hidden space-y-3.5">
        <div>
          <label class="block text-xs font-bold text-slate-300 mb-1">Tên Hiển Thị Trong Game</label>
          <input id="reg-name" type="text" maxlength="20" required placeholder="Ví dụ: Yugi Việt Nam, Kaiba..."
            class="w-full px-4 py-2.5 rounded-xl bg-slate-950 border border-slate-700 focus:border-emerald-400 focus:outline-none text-sm font-semibold text-white" />
        </div>

        <div>
          <label class="block text-xs font-bold text-slate-300 mb-1">Mật Khẩu (Tối thiểu 6 ký tự)</label>
          <input id="reg-password" type="password" minlength="6" required placeholder="Tạo mật khẩu bảo vệ tài khoản..."
            class="w-full px-4 py-2.5 rounded-xl bg-slate-950 border border-slate-700 focus:border-emerald-400 focus:outline-none text-sm font-semibold text-white" />
        </div>

        <div>
          <label class="block text-xs font-bold text-slate-300 mb-1">Chọn Biểu Tượng Đại Diện</label>
          <div class="grid grid-cols-4 gap-2" id="avatar-selector">
            <button type="button" onclick="selectAvatar('🐉', this)" class="avatar-opt py-2.5 rounded-xl bg-amber-500/25 border-2 border-amber-400 text-xl flex flex-col items-center">
              <span>🐉</span><span class="text-[10px] text-amber-200 mt-0.5">Rồng</span>
            </button>
            <button type="button" onclick="selectAvatar('🧙‍♂️', this)" class="avatar-opt py-2.5 rounded-xl bg-slate-950 border border-slate-800 text-xl flex flex-col items-center">
              <span>🧙‍♂️</span><span class="text-[10px] text-slate-400 mt-0.5">Phù Thủy</span>
            </button>
            <button type="button" onclick="selectAvatar('⚔️', this)" class="avatar-opt py-2.5 rounded-xl bg-slate-950 border border-slate-800 text-xl flex flex-col items-center">
              <span>⚔️</span><span class="text-[10px] text-slate-400 mt-0.5">Chiến Binh</span>
            </button>
            <button type="button" onclick="selectAvatar('🦁', this)" class="avatar-opt py-2.5 rounded-xl bg-slate-950 border border-slate-800 text-xl flex flex-col items-center">
              <span>🦁</span><span class="text-[10px] text-slate-400 mt-0.5">Thần Thú</span>
            </button>
          </div>
        </div>

        <button id="btn-reg-submit" type="submit" class="w-full py-3 rounded-2xl bg-gradient-to-r from-emerald-500 to-teal-600 hover:from-emerald-400 hover:to-teal-500 text-slate-950 font-black text-sm shadow-lg transition">
          ✨ Tạo Tài Khoản (Khởi Đầu Lv.0)
        </button>
      </form>
    </div>
  </main>

  <!-- ==================== SCREEN 1: MAIN MENU ==================== -->
  <main id="screen-menu" class="hidden flex-1 max-w-6xl w-full mx-auto px-4 py-7 flex flex-col justify-center">
    <div class="text-center mb-7 space-y-2">
      <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-amber-500/10 border border-amber-500/30 text-amber-300 text-xs font-semibold">
        <span>⚡ 40 Giây Mỗi Lượt</span> • <span>🃏 Bộ Bài 40 Lá</span> • <span>🏆 Thắng +200 Vàng, +1 Ruby, +200 XP</span>
      </div>
      <h2 class="font-epic text-3xl sm:text-5xl font-black text-white drop-shadow-[0_4px_24px_rgba(245,158,11,0.35)]">
        ĐẤU TRƯỜNG HUYỀN THOẠI
      </h2>
      <p class="text-slate-300 max-w-2xl mx-auto text-xs sm:text-sm">
        Xây dựng bộ bài 40 lá độc bản với 44 thẻ bài chiến thuật (Hệ Băng, Vị Vua Bất Tử, Tung Xúc Xắc, Thôi Miên...) và chinh phục đấu trường Online!
      </p>
    </div>

    <!-- Primary Modes Grid -->
    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-5 gap-3.5 mb-7">
      <!-- Mode 1: Online PvP -->
      <div onclick="openOnlineLobby()" class="group cursor-pointer rounded-2xl bg-gradient-to-b from-emerald-950/90 to-slate-950 border-2 border-emerald-500/60 hover:border-emerald-300 p-4 shadow-xl transition-all hover:-translate-y-1 flex flex-col justify-between">
        <div>
          <div class="flex items-center justify-between mb-2">
            <span class="px-2 py-0.5 rounded-md bg-emerald-500/20 text-emerald-300 text-[10px] font-extrabold uppercase">Trực Tuyến</span>
            <span class="text-xl">🌐</span>
          </div>
          <h3 class="font-epic text-base font-bold text-white mb-1 group-hover:text-emerald-300">Đấu Online PvP</h3>
          <p class="text-slate-300 text-xs leading-relaxed">
            Tạo phòng riêng hoặc vào phòng đối thủ thực tế theo thời gian thực.
          </p>
        </div>
        <div class="mt-3 pt-2.5 border-t border-slate-800 flex items-center justify-between text-[11px] text-emerald-400 font-bold">
          <span>Vào Sảnh Phòng</span>
          <span>→</span>
        </div>
      </div>

      <!-- Mode 2: Standard AI Duel -->
      <div onclick="pickDifficulty('standard')" class="group cursor-pointer rounded-2xl bg-gradient-to-b from-slate-900 to-slate-950 border border-amber-500/35 hover:border-amber-400 p-4 shadow-xl transition-all hover:-translate-y-1 flex flex-col justify-between">
        <div>
          <div class="flex items-center justify-between mb-2">
            <span class="px-2 py-0.5 rounded-md bg-amber-500/20 text-amber-300 text-[10px] font-bold uppercase">1v1 AI</span>
            <span class="text-xl">⚔️</span>
          </div>
          <h3 class="font-epic text-base font-bold text-white mb-1 group-hover:text-amber-300">Đấu Chuẩn (AI)</h3>
          <p class="text-slate-400 text-xs leading-relaxed">
            10.000 LP, bộ 40 lá tự chọn, 40 giây mỗi lượt, Bẫy Phản Kích.
          </p>
        </div>
        <div class="mt-3 pt-2.5 border-t border-slate-800 flex items-center justify-between text-[11px] text-amber-400 font-semibold">
          <span>Đấu Ngay</span>
          <span>→</span>
        </div>
      </div>

      <!-- Mode 3: Deck Builder (40 Cards) -->
      <div onclick="openDeckBuilder()" class="group cursor-pointer rounded-2xl bg-gradient-to-b from-indigo-950/90 to-slate-950 border-2 border-indigo-500/60 hover:border-indigo-300 p-4 shadow-xl transition-all hover:-translate-y-1 flex flex-col justify-between">
        <div>
          <div class="flex items-center justify-between mb-2">
            <span class="px-2 py-0.5 rounded-md bg-indigo-500/25 text-indigo-300 text-[10px] font-extrabold uppercase">Bộ 40 Lá</span>
            <span class="text-xl">🃏</span>
          </div>
          <h3 class="font-epic text-base font-bold text-white mb-1 group-hover:text-indigo-300">Xây Dựng Bộ Bài</h3>
          <p class="text-slate-300 text-xs leading-relaxed">
            Tùy chỉnh đúng 40 lá bài từ kho 44 thẻ chiến thuật để mang vào trận đấu.
          </p>
        </div>
        <div class="mt-3 pt-2.5 border-t border-slate-800 flex items-center justify-between text-[11px] text-indigo-300 font-bold">
          <span>Chỉnh Bộ Bài</span>
          <span>→</span>
        </div>
      </div>

      <!-- Mode 4: Badge Shop -->
      <div onclick="openShop()" class="group cursor-pointer rounded-2xl bg-gradient-to-b from-amber-950/80 to-slate-950 border-2 border-amber-400/60 hover:border-amber-300 p-4 shadow-xl transition-all hover:-translate-y-1 flex flex-col justify-between">
        <div>
          <div class="flex items-center justify-between mb-2">
            <span class="px-2 py-0.5 rounded-md bg-amber-500/25 text-amber-300 text-[10px] font-extrabold uppercase">Cửa Hàng</span>
            <span class="text-xl">🏪</span>
          </div>
          <h3 class="font-epic text-base font-bold text-white mb-1 group-hover:text-amber-300">Shop Huy Hiệu</h3>
          <p class="text-slate-300 text-xs leading-relaxed">
            Dùng Vàng tích lũy để mua và đeo các danh hiệu độc quyền trước đối thủ.
          </p>
        </div>
        <div class="mt-3 pt-2.5 border-t border-slate-800 flex items-center justify-between text-[11px] text-amber-300 font-bold">
          <span>Mở Cửa Hàng</span>
          <span>→</span>
        </div>
      </div>

      <!-- Mode 5: Rule Shift -->
      <div onclick="pickRule()" class="group cursor-pointer rounded-2xl bg-gradient-to-b from-slate-900 to-slate-950 border border-purple-500/35 hover:border-purple-400 p-4 shadow-xl transition-all hover:-translate-y-1 flex flex-col justify-between">
        <div>
          <div class="flex items-center justify-between mb-2">
            <span class="px-2 py-0.5 rounded-md bg-purple-500/20 text-purple-300 text-[10px] font-bold uppercase">Biến Tấu</span>
            <span class="text-xl">🎲</span>
          </div>
          <h3 class="font-epic text-base font-bold text-white mb-1 group-hover:text-purple-300">Luật Biến Dị</h3>
          <p class="text-slate-400 text-xs leading-relaxed">
            Chọn 1 trong 5 chế độ làm thay đổi cục diện toàn ván.
          </p>
        </div>
        <div class="mt-3 pt-2.5 border-t border-slate-800 flex items-center justify-between text-[11px] text-purple-400 font-semibold">
          <span>Thử Vận May</span>
          <span>→</span>
        </div>
      </div>
    </div>

    <!-- Secondary Minigames & Gallery Bar -->
    <div class="bg-slate-900/80 border border-slate-800 rounded-2xl p-4 flex flex-wrap items-center justify-between gap-4">
      <div class="flex items-center gap-3">
        <span class="text-2xl">🧩</span>
        <div>
          <h4 class="font-bold text-sm text-white">Chế Độ Ngoài Lề & Kho Thẻ Bài</h4>
          <p class="text-xs text-slate-400">Thử vận may hoặc xem toàn bộ lá bài.</p>
        </div>
      </div>
      <div class="flex flex-wrap gap-2.5">
        <button onclick="openProfile()" class="px-3.5 py-2 rounded-xl bg-sky-500/20 border border-sky-500/40 text-sky-200 text-xs font-bold">👤 Hồ Sơ</button>
        <button onclick="openCheckin()" class="px-3.5 py-2 rounded-xl bg-emerald-500/20 border border-emerald-500/40 text-emerald-200 text-xs font-bold">📅 Điểm Danh</button>
        <button onclick="openCasino()" class="px-3.5 py-2 rounded-xl bg-amber-500/20 border border-amber-500/40 text-amber-200 text-xs font-bold">
          🎰 Sòng Bài May Rủi
        </button>
        <button onclick="openGallery()" class="px-3.5 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 border border-slate-600 text-slate-200 text-xs font-bold transition">
          📚 Thư Viện (44 Lá)
        </button>
      </div>
    </div>
  </main>

  <!-- ==================== SCREEN 1.5: DECK BUILDER (40 CARDS) ==================== -->
  <section id="screen-deckbuilder" class="hidden flex-1 max-w-7xl w-full mx-auto px-4 py-6">
    <div class="flex flex-wrap items-center justify-between gap-3 mb-5 bg-slate-900/90 border border-indigo-500/40 p-4 rounded-2xl">
      <div>
        <h2 class="font-epic text-xl sm:text-2xl font-bold text-indigo-300">🃏 Xây Dựng Bộ Bài Chiến Thuật (Đúng 40 Lá)</h2>
        <p class="text-xs text-slate-400">Nhấn vào thẻ bên trái để thêm vào bộ bài (tối đa 3 bản sao/loại). Nhấn vào thẻ trong bộ bài để bớt ra.</p>
      </div>
      <div class="flex flex-wrap items-center gap-2">
        <div id="deck-counter-pill" class="px-3.5 py-2 rounded-xl bg-emerald-950 border border-emerald-500 text-emerald-300 font-black text-sm">
          Đã Chọn: <span id="deck-current-count">40</span> / 40 Lá
        </div>
        <button onclick="autoFillDeck40()" class="px-3 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 border border-slate-600 text-xs font-bold text-amber-300">
          ✨ Tự Điền Đủ 40 Lá
        </button>
        <button onclick="clearDeckSelection()" class="px-3 py-2 rounded-xl bg-slate-800 hover:bg-rose-950 border border-slate-600 text-xs font-bold text-rose-300">
          🗑️ Xóa Trắng
        </button>
        <button onclick="saveCustomDeck()" class="px-4 py-2 rounded-xl bg-gradient-to-r from-emerald-500 to-teal-500 hover:from-emerald-400 hover:to-teal-400 text-slate-950 font-black text-xs shadow-lg">
          💾 Lưu Bộ Bài
        </button>
        <button onclick="showScreen('menu')" class="px-3.5 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-xs font-bold">
          ← Quay Lại
        </button>
      </div>
    </div>

    <div class="grid grid-cols-1 lg:grid-cols-12 gap-5">
      <!-- Left: Card Pool -->
      <div class="lg:col-span-7 bg-slate-900/80 border border-slate-800 rounded-2xl p-4 space-y-3">
        <div class="flex flex-wrap items-center justify-between gap-2">
          <h3 class="font-bold text-sm text-amber-300">Kho Thẻ Bài (44 Lá)</h3>
          <div class="flex flex-wrap gap-1.5">
            <button onclick="filterDeckPool('all')" class="px-2.5 py-1 rounded-lg bg-amber-500 text-slate-950 text-[11px] font-bold">Tất Cả</button>
            <button onclick="filterDeckPool('new')" class="px-2.5 py-1 rounded-lg bg-sky-900/80 border border-sky-400/50 text-sky-200 text-[11px] font-bold">✨ 12 Thẻ Mới</button>
            <button onclick="filterDeckPool('monster')" class="px-2.5 py-1 rounded-lg bg-slate-800 text-slate-200 text-[11px] font-bold">Quái Thú</button>
            <button onclick="filterDeckPool('spell')" class="px-2.5 py-1 rounded-lg bg-slate-800 text-slate-200 text-[11px] font-bold">Phép</button>
            <button onclick="filterDeckPool('trap')" class="px-2.5 py-1 rounded-lg bg-slate-800 text-slate-200 text-[11px] font-bold">Bẫy</button>
          </div>
        </div>
        <div id="deck-pool-grid" class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 gap-2.5 max-h-[65vh] overflow-y-auto pr-1"></div>
      </div>

      <!-- Right: Current 40-Card Deck -->
      <div class="lg:col-span-5 bg-slate-900/80 border border-indigo-500/30 rounded-2xl p-4 flex flex-col">
        <div class="flex items-center justify-between mb-3 pb-2 border-b border-slate-800">
          <h3 class="font-bold text-sm text-indigo-300">Bộ Bài Hiện Tại Của Bạn</h3>
          <span id="deck-stats-summary" class="text-[11px] text-slate-400">Quái: 0 • Phép: 0 • Bẫy: 0</span>
        </div>
        <div id="deck-selected-list" class="grid grid-cols-2 sm:grid-cols-3 gap-2 max-h-[65vh] overflow-y-auto pr-1"></div>
      </div>
    </div>
  </section>

  <!-- ==================== SCREEN 2: ONLINE PVP LOBBY ==================== -->
  <section id="screen-online" class="hidden flex-1 max-w-5xl w-full mx-auto px-4 py-7 space-y-6">
    <div class="flex flex-wrap items-center justify-between gap-3">
      <div>
        <h2 class="font-epic text-2xl sm:text-3xl font-black text-emerald-300">🌐 SẢNH ĐẤU ONLINE PVP</h2>
        <p class="text-xs text-slate-400">Tạo phòng đấu mới hoặc tham gia phòng đang chờ (Sử dụng bộ bài 40 lá của bạn).</p>
      </div>
      <button onclick="showScreen('menu')" class="px-4 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-xs font-bold border border-slate-700">
        ← Về Sảnh Chính
      </button>
    </div>

    <div class="grid grid-cols-1 md:grid-cols-2 gap-5">
      <!-- Create Room Card -->
      <div class="bg-slate-900/90 border-2 border-emerald-500/40 rounded-2xl p-5 space-y-4 shadow-xl">
        <div class="flex items-center gap-2.5">
          <span class="text-2xl">🏰</span>
          <div>
            <h3 class="font-epic text-lg font-bold text-white">Tạo Phòng Đấu Mới</h3>
            <p class="text-xs text-slate-400">Tạo mã phòng riêng và mời bạn bè vào so tài</p>
          </div>
        </div>

        <div class="space-y-3">
          <div>
            <label class="block text-xs font-bold text-slate-300 mb-1">Thể Thức Thi Đấu</label>
            <select id="create-room-mode" class="w-full px-3.5 py-2.5 rounded-xl bg-slate-950 border border-slate-700 text-xs font-bold text-amber-300">
              <option value="standard">⚔️ Đấu Chuẩn (10.000 LP • Bộ 40 Lá • 40s/Lượt)</option>
              <option value="ruleshift:toll">🩸 Triệu hồi mất 500 LP</option><option value="ruleshift:swap3">🔄 Đổi bài, rút 3</option><option value="ruleshift:reverse">🙃 Đảo ATK/DEF</option><option value="ruleshift:random">🎴 Bộ bài ngẫu nhiên</option><option value="ruleshift:chaos">🎲 Hỗn mang mỗi lượt</option>
            </select>
          </div>
          <button onclick="createOnlineRoom()" class="w-full py-3 rounded-xl bg-gradient-to-r from-emerald-500 to-teal-600 hover:from-emerald-400 hover:to-teal-500 text-slate-950 font-extrabold text-sm shadow-lg transition">
            ➕ Tạo Phòng & Lấy Mã
          </button>
        </div>

        <!-- Active Waiting Room Box -->
        <div id="waiting-room-box" class="hidden p-4 rounded-xl bg-emerald-950/50 border border-emerald-400/50 space-y-3 text-center">
          <div class="text-xs text-emerald-200 font-semibold">Đang chờ đối thủ tham gia phòng...</div>
          <div class="flex items-center justify-center gap-2">
            <span id="created-room-code" class="font-mono text-2xl font-black tracking-widest text-amber-300 bg-slate-950 px-4 py-1.5 rounded-xl border border-amber-400/50">AE-0000</span>
            <button onclick="copyRoomCode()" class="px-3 py-2 rounded-xl bg-amber-500 hover:bg-amber-400 text-slate-950 font-bold text-xs">
              📋 Sao Chép
            </button>
          </div>
          <div class="flex items-center justify-center gap-2 text-[11px] text-slate-300">
            <span class="w-2 h-2 rounded-full bg-emerald-400 animate-ping"></span>
            <span>Trận đấu sẽ tự động bắt đầu ngay khi có người vào!</span>
          </div>
          <button onclick="cancelCreatedRoom()" class="px-4 py-1.5 rounded-lg bg-rose-600/80 hover:bg-rose-500 text-white text-xs font-bold">
            Hủy Phòng
          </button>
        </div>
      </div>

      <!-- Join by Code & Open Rooms List -->
      <div class="bg-slate-900/90 border border-slate-700 rounded-2xl p-5 space-y-4 shadow-xl flex flex-col">
        <div class="flex items-center gap-2.5">
          <span class="text-2xl">🔑</span>
          <div>
            <h3 class="font-epic text-lg font-bold text-white">Vào Phòng Bằng Mã</h3>
            <p class="text-xs text-slate-400">Nhập mã phòng từ người tạo hoặc chọn phòng bên dưới</p>
          </div>
        </div>

        <div class="flex gap-2">
          <input id="join-room-input" type="text" maxlength="10" placeholder="Nhập mã (VD: AE-1234)..."
            class="flex-1 px-3.5 py-2.5 rounded-xl bg-slate-950 border border-slate-700 focus:border-amber-400 focus:outline-none text-sm font-mono uppercase text-white" />
          <button onclick="joinRoomByCode()" class="px-5 py-2.5 rounded-xl bg-amber-500 hover:bg-amber-400 text-slate-950 font-extrabold text-xs">
            Vào Ngay
          </button>
        </div>

        <div class="flex-1 flex flex-col">
          <div class="flex items-center justify-between mb-2">
            <span class="text-xs font-bold text-slate-300">Phòng Đang Mở Trực Tuyến</span>
            <span class="text-[11px] text-emerald-400">● Cập nhật tự động</span>
          </div>
          <div id="open-rooms-list" class="space-y-2 max-h-56 overflow-y-auto pr-1">
            <div class="text-xs text-slate-500 text-center py-6">Đang tải danh sách phòng...</div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- ==================== SCREEN 3: DUEL ARENA ==================== -->
  <section id="screen-duel" class="hidden flex-1 flex flex-col justify-between max-w-7xl w-full mx-auto px-2 sm:px-4 py-2 gap-1.5 relative">
    <!-- Center Action Banner Overlay -->
    <div id="center-banner-container" class="pointer-events-none fixed inset-0 z-40 flex items-center justify-center p-4"></div>

    <!-- Top Status Bar: Opponent Info + Turn Timer + Active Rule -->
    <div class="flex flex-wrap items-center justify-between gap-2 bg-slate-900/90 border border-slate-800 rounded-2xl px-3 py-2 shadow-lg">
      <!-- Opponent Stats -->
      <div id="opp-panel" class="flex items-center gap-2.5 px-2.5 py-1 rounded-xl border border-slate-700/70 bg-slate-950/70 transition-all">
        <div id="opp-avatar" class="w-8 h-8 rounded-full bg-rose-950 border border-rose-500/50 flex items-center justify-center text-sm">🤖</div>
        <div>
          <div class="flex items-center gap-1.5 flex-wrap">
            <span id="opp-name" class="text-xs font-bold text-rose-300">Đối Thủ</span>
            <span id="opp-badge-slot"></span>
          </div>
          <div class="flex items-center gap-2 text-xs">
            <span class="font-extrabold text-white">LP: <span id="opp-lp" class="text-rose-400">10000</span></span>
            <span class="text-slate-400 text-[11px]">Bài: <b id="opp-deck-count" class="text-slate-200">36</b></span>
          </div>
        </div>
      </div>

      <!-- Center: Turn Timer (40s) + Turn Indicator + Active Rule -->
      <div class="flex flex-col items-center text-center">
        <div class="flex items-center gap-2">
          <span id="turn-indicator" class="px-3 py-0.5 rounded-full bg-amber-500/20 border border-amber-500/40 text-amber-300 text-xs font-extrabold tracking-wide">
            LƯỢT 1 • BẠN
          </span>
          <div id="timer-pill" class="px-3 py-0.5 rounded-full bg-emerald-950 border border-emerald-400 text-emerald-300 text-xs font-black flex items-center gap-1 shadow">
            <span>⏱️</span>
            <span id="turn-timer-text">40s</span>
          </div>
        </div>
        <div id="active-rule-banner" class="text-[11px] text-purple-300 font-medium mt-0.5">
          Thể thức: Đấu Chuẩn (Bộ 40 Lá)
        </div>
      </div>

      <!-- Field Spell & Surrender -->
      <div class="flex items-center gap-2">
        <div id="field-spell-slot" onclick="inspectFieldSpell()" class="cursor-pointer px-2.5 py-1 rounded-xl bg-emerald-950/60 border border-emerald-500/30 text-[11px] text-emerald-300 flex items-center gap-1.5">
          <span>🌍 Sân:</span>
          <b id="field-spell-name" class="text-white">Trống</b>
        </div>
        <button id="btn-quit-match" onclick="confirmQuitMatch()" class="px-2.5 py-1.5 rounded-xl bg-slate-800 text-slate-200 text-xs font-bold border border-slate-700">✖ Kết thúc trận</button>
        <button onclick="confirmSurrender()" class="px-2.5 py-1.5 rounded-xl bg-slate-800 hover:bg-rose-950 text-slate-400 hover:text-rose-300 text-xs border border-slate-700 transition" title="Đầu hàng">
          🏳️
        </button>
      </div>
    </div>

    <!-- Opponent Hand (Face-down cards) -->
    <div id="opp-hand" class="flex justify-center items-center gap-1.5 h-10 sm:h-12"></div>

    <!-- PLAYMAT AREA -->
    <div class="flex-1 flex flex-col justify-center gap-1.5 bg-slate-950/65 border border-slate-800/90 rounded-2xl p-2 sm:p-3 shadow-inner relative">
      <!-- Opponent Spell/Trap Row (4 zones) -->
      <div class="grid grid-cols-5 gap-2 max-w-2xl mx-auto w-full" id="opp-st-zones"></div>

      <!-- Opponent Monster Row (4 zones) -->
      <div class="grid grid-cols-5 gap-2 max-w-2xl mx-auto w-full" id="opp-monster-zones"></div>

      <!-- Center Divider & Phase Controls -->
      <div class="my-0.5 flex flex-wrap items-center justify-between gap-2 px-2 py-1.5 rounded-xl bg-slate-900/95 border border-slate-800">
        <div id="action-hint" class="text-xs text-amber-200 font-medium flex-1 min-w-[180px]">
          Chọn một lá bài trên tay để Triệu hồi hoặc Úp bài.
        </div>
        <div class="flex items-center gap-2">
          <button id="btn-phase-battle" onclick="enterBattlePhase()" class="px-3.5 py-1.5 rounded-xl bg-gradient-to-r from-rose-600 to-orange-600 hover:from-rose-500 hover:to-orange-500 text-white text-xs font-extrabold shadow-md transition">
            ⚔️ Vào Pha Chiến Đấu
          </button>
          <button id="btn-end-turn" onclick="endPlayerTurn()" class="px-3.5 py-1.5 rounded-xl bg-gradient-to-r from-amber-500 to-yellow-500 hover:from-amber-400 hover:to-yellow-400 text-slate-950 text-xs font-extrabold shadow-md transition">
            ⏭️ Kết Lượt
          </button>
        </div>
      </div>

      <!-- Player Monster Row (4 zones) -->
      <div class="grid grid-cols-5 gap-2 max-w-2xl mx-auto w-full" id="my-monster-zones"></div>

      <!-- Player Spell/Trap Row (4 zones) -->
      <div class="grid grid-cols-5 gap-2 max-w-2xl mx-auto w-full" id="my-st-zones"></div>
    </div>

    <!-- Bottom Status Bar & Player Hand -->
    <div class="bg-slate-900/95 border border-slate-800 rounded-2xl p-2 sm:p-2.5 shadow-xl space-y-1.5">
      <div class="flex flex-wrap items-center justify-between gap-2 px-1">
        <!-- Player LP & Clutch Status -->
        <div id="my-panel" class="flex items-center gap-2.5 px-2.5 py-1 rounded-xl border border-amber-500/40 bg-slate-950/80 transition-all">
          <div id="my-duel-avatar" class="w-8 h-8 rounded-full bg-amber-950 border border-amber-400 flex items-center justify-center text-sm font-bold text-amber-300">🐉</div>
          <div>
            <div class="flex items-center gap-1.5 flex-wrap">
              <span id="my-duel-name" class="text-xs font-bold text-amber-300">BẠN</span>
              <span id="my-duel-badge"></span>
            </div>
            <div class="flex items-center gap-2 text-xs">
              <span class="font-extrabold text-white">LP: <span id="my-lp" class="text-emerald-400">10000</span></span>
              <span class="text-slate-400 text-[11px]">Bộ bài: <b id="my-deck-count" class="text-slate-200">36</b></span>
            </div>
          </div>
        </div>

        <!-- Normal Summon Status & Graveyard -->
        <div class="flex items-center gap-2 text-xs">
          <span id="summon-status-pill" class="px-2.5 py-1 rounded-lg bg-emerald-950/70 border border-emerald-500/40 text-emerald-300 font-bold text-[11px]">
            ✨ Triệu hồi thường: Sẵn sàng
          </span>
          <button onclick="openGraveyardModal()" class="px-2.5 py-1 rounded-lg bg-slate-800 hover:bg-slate-700 border border-slate-700 text-slate-300 text-[11px]">
            🪦 Mộ (<span id="my-grave-count">0</span>)
          </button>
        </div>
      </div>

      <!-- Player Hand Cards -->
      <div id="my-hand" class="flex items-center justify-start sm:justify-center gap-2 overflow-x-auto py-1 px-1 min-h-[124px]"></div>
    </div>
  </section>

  <!-- ==================== SCREEN 4: CARD GALLERY (44 CARDS) ==================== -->
  <section id="screen-gallery" class="hidden flex-1 max-w-7xl w-full mx-auto px-4 py-6">
    <div class="flex flex-wrap items-center justify-between gap-3 mb-6">
      <div>
        <h2 class="font-epic text-2xl font-bold text-amber-300">Thư Viện 44 Thẻ Bài Aether Duel</h2>
        <p class="text-xs text-slate-400">Khám phá toàn bộ quái thú (bao gồm Hệ Băng, Vị Vua Bất Tử, Kẻ Cuồng Chiến...), phép thuật và cạm bẫy.</p>
      </div>
      <div class="flex flex-wrap gap-2">
        <button onclick="filterGallery('all')" class="px-3 py-1.5 rounded-lg bg-amber-500 text-slate-950 text-xs font-bold">Tất Cả (44)</button>
        <button onclick="filterGallery('new')" class="px-3 py-1.5 rounded-lg bg-sky-900 border border-sky-400 text-sky-200 text-xs font-bold">✨ 12 Thẻ Mới</button>
        <button onclick="filterGallery('monster')" class="px-3 py-1.5 rounded-lg bg-slate-800 text-slate-200 text-xs font-bold">Quái Vật</button>
        <button onclick="filterGallery('spell')" class="px-3 py-1.5 rounded-lg bg-slate-800 text-slate-200 text-xs font-bold">Bài Phép</button>
        <button onclick="filterGallery('trap')" class="px-3 py-1.5 rounded-lg bg-slate-800 text-slate-200 text-xs font-bold">Bài Bẫy</button>
        <button onclick="showScreen('menu')" class="px-3 py-1.5 rounded-lg bg-rose-500/20 text-rose-300 border border-rose-500/40 text-xs font-bold">Đóng</button>
      </div>
    </div>
    <div id="gallery-grid" class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 lg:grid-cols-6 gap-3.5"></div>
  </section>

  <!-- ==================== SCREEN 5: MINIGAME - BLIND STAT CLASH ==================== -->

  <!-- ==================== MODAL: BADGE SHOP ==================== -->
  <div id="modal-shop" class="hidden fixed inset-0 z-50 bg-black/80 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="bg-slate-900 border-2 border-amber-400/70 rounded-3xl max-w-2xl w-full p-6 shadow-2xl space-y-5 max-h-[90vh] overflow-y-auto">
      <div class="flex items-center justify-between border-b border-slate-800 pb-3">
        <div>
          <h3 class="font-epic text-xl sm:text-2xl font-black text-amber-300">🏪 CỬA HÀNG HUY HIỆU DANH GIÁ</h3>
          <p class="text-xs text-slate-400">Huy hiệu trang bị sẽ hiển thị cạnh tên bạn trong Sảnh Online và Bàn Đấu!</p>
        </div>
        <button onclick="closeModal('modal-shop')" class="px-3 py-1.5 rounded-xl bg-slate-800 hover:bg-slate-700 text-xs font-bold">✕ Đóng</button>
      </div>

      <!-- Player Balance Banner -->
      <div class="flex flex-wrap items-center justify-between gap-3 bg-slate-950 p-3.5 rounded-2xl border border-slate-800">
        <div class="flex items-center gap-3 text-sm font-black">
          <span class="text-amber-300">🪙 Vàng: <span id="shop-gold-display">0</span></span>
          <span class="text-rose-300">💎 Ruby: <span id="shop-ruby-display">0</span></span>
        </div>
        <div class="text-[11px] text-slate-400">
          Thắng trận: <b class="text-emerald-400">+200 Vàng, +1 Ruby, +200 XP</b> • Thua: <b class="text-amber-300">+100 Vàng, +100 XP</b>
        </div>
      </div>

      <!-- Shop Items Grid -->
      <div id="shop-items-grid" class="grid grid-cols-1 sm:grid-cols-2 gap-3.5"></div>
    </div>
  </div>

  <!-- ==================== MODAL: CARD ACTION POPUP ==================== -->
  <div id="modal-action" class="hidden fixed inset-0 z-50 bg-black/75 backdrop-blur-sm flex items-center justify-center p-4">
    <div id="modal-action-box" class="bg-slate-900 border-2 border-amber-400/70 rounded-2xl max-w-sm w-full p-5 shadow-2xl space-y-4">
      <div id="action-card-preview"></div>
      <div id="action-buttons" class="flex flex-col gap-2"></div>
      <button onclick="closeActionModal()" class="w-full py-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-slate-300 font-bold text-xs">Đóng</button>
    </div>
  </div>

  <!-- ==================== MODAL: DICE ROLL VISUAL OVERLAY ==================== -->
  <div id="modal-dice" class="hidden fixed inset-0 z-50 bg-black/70 backdrop-blur-sm flex items-center justify-center p-4 pointer-events-none">
    <div class="bg-slate-900/95 border-2 border-amber-400 rounded-3xl p-7 shadow-2xl flex flex-col items-center gap-4 max-w-xs w-full text-center">
      <div class="text-xs font-extrabold uppercase tracking-widest text-amber-300">🎲 TUNG XÚC XẮC ĐỊNH MỆNH</div>
      <div id="dice-cube-face" class="w-24 h-24 rounded-2xl bg-gradient-to-br from-white to-slate-200 border-4 border-amber-500 shadow-xl flex items-center justify-center text-5xl font-black text-slate-900 dice-roll-anim">
        6
      </div>
      <div id="dice-result-text" class="text-sm font-extrabold text-emerald-300">SỐ CHẴN! +200 ATK</div>
    </div>
  </div>

  <!-- ==================== MODAL: CARD EXCHANGE PICKER ==================== -->
  <div id="modal-exchange" class="hidden fixed inset-0 z-50 bg-black/80 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="bg-slate-900 border-2 border-emerald-400 rounded-2xl max-w-lg w-full p-5 shadow-2xl space-y-4">
      <div>
        <h3 class="font-epic text-lg font-extrabold text-emerald-300">🔄 Hoán Đổi Thẻ Bài</h3>
        <p class="text-xs text-slate-300">Chọn 1 lá bài trên tay của bạn để trao đổi lấy 1 lá trên tay đối thủ:</p>
      </div>
      <div id="exchange-hand-list" class="grid grid-cols-2 sm:grid-cols-3 gap-2.5 max-h-72 overflow-y-auto p-1"></div>
      <button onclick="closeExchangeModal()" class="w-full py-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-slate-300 font-bold text-xs">Hủy Bỏ</button>
    </div>
  </div>

  <!-- ==================== MODAL: CHAIN RESPONSE ==================== -->
  <div id="modal-chain" class="hidden fixed inset-0 z-50 bg-black/80 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="bg-slate-900 border-2 border-pink-500 rounded-2xl max-w-md w-full p-5 shadow-2xl space-y-4">
      <div class="flex items-center gap-2 text-pink-400 font-epic font-bold text-lg">
        <span>⚡ CỬA SỔ PHẢN KÍCH (CHAIN)!</span>
      </div>
      <p id="chain-prompt-text" class="text-xs text-slate-200 leading-relaxed"></p>
      <div id="chain-card-options" class="space-y-2"></div>
      <button onclick="declineChain()" class="w-full py-2.5 rounded-xl bg-slate-800 hover:bg-slate-700 text-slate-300 font-bold text-xs">
        Bỏ Qua (Không Kích Hoạt)
      </button>
    </div>
  </div>

  <!-- ==================== MODAL: GAME RULES ==================== -->
  <div id="modal-rules" class="hidden fixed inset-0 z-50 bg-black/80 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="bg-slate-900 border border-amber-500/40 rounded-2xl max-w-2xl w-full max-h-[85vh] overflow-y-auto p-6 space-y-4 shadow-2xl">
      <div class="flex items-center justify-between border-b border-slate-800 pb-3">
        <h3 class="font-epic text-xl font-bold text-amber-300">📜 Luật Chơi & Cơ Chế Aether Duel</h3>
        <button onclick="closeModal('modal-rules')" class="text-slate-400 hover:text-white font-bold">✕</button>
      </div>
      <div class="space-y-3 text-xs text-slate-300 leading-relaxed">
        <div class="bg-slate-950/80 p-3.5 rounded-xl border border-slate-800">
          <h4 class="font-bold text-amber-300 mb-1">1. Bộ Bài 40 Lá & Nhịp Độ 40 Giây</h4>
          <p>Mỗi bài thủ sử dụng đúng <strong>40 lá bài</strong> (tối đa 3 bản sao mỗi loại) tự chọn trong mục <strong>Xây Dựng Bộ Bài</strong>. Mỗi bên khởi đầu với <strong>10.000 LP</strong> và 4 lá trên tay. Mỗi lượt có <strong>40 giây</strong> hành động và được <strong>Triệu hồi Thường 1 lần</strong> (quái Cấp 5–6 cần hiến tế 1 quái vật; Cấp 7–8 cần 2 quái vật).</p>
        </div>
        <div class="bg-slate-950/80 p-3.5 rounded-xl border border-slate-800">
          <h4 class="font-bold text-sky-300 mb-1">2. Hiệu Ứng Đặc Biệt Mới (Hệ Băng, Vua Bất Tử, Xúc Xắc)</h4>
          <p><strong>Đóng Băng:</strong> <em>Chiến Binh Mùa Đông</em> khóa 1 lượt tấn công của đối thủ. <strong>Ngủ Say:</strong> <em>Rồng Băng 1000 Tuổi</em> cần chờ 1 lượt thức tỉnh sau khi triệu hồi. <strong>Thế Mạng:</strong> <em>Đầy Tớ Nhà Vua</em> tự động hy sinh thay khi <em>Vị Vua Bất Tử</em> bị tấn công. Ngoài ra còn có <em>Tung Xúc Xắc</em>, <em>Thôi Miên</em> và <em>Cán Cân Quyền Lực</em>.</p>
        </div>
        <div class="bg-slate-950/80 p-3.5 rounded-xl border border-slate-800">
          <h4 class="font-bold text-pink-300 mb-1">3. Phản Kích Chuỗi (Chain)</h4>
          <p>Khi đối thủ tấn công, triệu hồi quái mạnh hoặc dùng Phép, bạn có thể lật <strong>Bài Bẫy</strong> hoặc <strong>Phép Nhanh</strong> đã úp để phản đòn tức thì.</p>
        </div>
      </div>
      <button onclick="closeModal('modal-rules')" class="w-full py-2.5 rounded-xl bg-amber-500 text-slate-950 font-extrabold text-xs">Đã Hiểu, Sẵn Sàng!</button>
    </div>
  </div>

  <!-- ==================== MODAL: PUZZLE SELECTOR ==================== -->
  

  <!-- ==================== MODAL: VICTORY / DEFEAT / LEVEL UP ==================== -->
  <div id="modal-endgame" class="hidden fixed inset-0 z-50 bg-black/85 backdrop-blur-md flex items-center justify-center p-4">
    <div class="bg-slate-900 border-2 border-amber-400 rounded-3xl max-w-md w-full p-7 text-center space-y-4 shadow-2xl">
      <div id="endgame-icon" class="text-6xl">🏆</div>
      <h2 id="endgame-title" class="font-epic text-3xl sm:text-4xl font-black text-amber-300 victory-title-anim">VICTORY!</h2>
      <p id="endgame-desc" class="text-sm text-slate-300"></p>
      <div id="endgame-rewards" class="p-3.5 rounded-2xl bg-slate-950 border border-amber-500/40 text-xs font-bold text-amber-200 space-y-1"></div>
      <div class="flex gap-3 pt-1">
        <button onclick="closeEndgameAndMenu()" class="flex-1 py-3 rounded-xl bg-slate-800 hover:bg-slate-700 font-bold text-xs">Về Sảnh Chính</button>
        <button id="btn-play-again" onclick="restartCurrentMode()" class="flex-1 py-3 rounded-xl bg-gradient-to-r from-amber-500 to-orange-500 text-slate-950 font-extrabold text-xs">Chơi Lại</button>
      </div>
    </div>
  </div>

  <!-- ==================== MODAL: GRAVEYARD / CONFIRM ==================== -->
  <div id="modal-info" class="hidden fixed inset-0 z-50 bg-black/80 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="bg-slate-900 border border-slate-700 rounded-2xl max-w-md w-full p-5 space-y-4 shadow-2xl">
      <h3 id="info-modal-title" class="font-epic text-lg font-bold text-amber-300">Thông Báo</h3>
      <div id="info-modal-body" class="text-xs text-slate-300 max-h-60 overflow-y-auto space-y-2"></div>
      <div id="info-modal-actions" class="flex gap-2 justify-end">
        <button onclick="closeModal('modal-info')" class="px-4 py-2 rounded-xl bg-amber-500 text-slate-950 font-bold text-xs">Đóng</button>
      </div>
    </div>
  </div>

  <div id="modal-profile" class="hidden fixed inset-0 z-50 bg-black/85 flex items-center justify-center p-4">
    <div class="bg-slate-900 border-2 border-sky-400/70 rounded-2xl max-w-sm w-full max-h-full overflow-y-auto p-5 space-y-3 text-center">
      <h3 class="font-epic text-xl font-black text-sky-300">👤 HỒ SƠ CÁ NHÂN</h3>
      <button type="button" onclick="document.getElementById('avatar-file').click()" title="Đổi avatar" class="w-24 h-24 rounded-full bg-slate-950 border-2 border-sky-400 text-5xl overflow-hidden mx-auto block"><span id="profile-avatar" class="block w-full h-full" style="line-height:5.75rem"></span></button>
      <p id="profile-name" class="font-black text-lg"></p>
      <div class="grid grid-cols-3 gap-2 text-xs">
        <div class="bg-slate-950 rounded-xl p-2">Trận online<b id="profile-matches" class="block text-lg text-amber-300"></b></div>
        <div class="bg-slate-950 rounded-xl p-2">Thắng<b id="profile-wins" class="block text-lg text-emerald-300"></b></div>
        <div class="bg-slate-950 rounded-xl p-2">Tỉ lệ thắng<b id="profile-rate" class="block text-lg text-sky-300"></b></div>
      </div>
      <div class="text-xs text-left space-y-2">
        <p class="font-bold">🏅 Huy hiệu đang đeo</p>
        <div id="profile-badge" class="border-2 border-dashed border-slate-600 rounded-xl p-3 text-center"></div>
        <div id="profile-badge-list" class="flex flex-wrap gap-2"></div>
        <p class="text-slate-400">🔒 Huy hiệu nhiệm vụ: sẽ có trong bản cập nhật sau.</p>
      </div>
      <button onclick="closeModal('modal-profile')" class="w-full py-2 rounded-xl bg-slate-800 text-xs font-bold">Đóng</button>
    </div>
  </div>

  <div id="modal-checkin" class="hidden fixed inset-0 z-50 bg-black/85 flex items-center justify-center p-4">
    <div class="bg-slate-900 border-2 border-emerald-400/70 rounded-2xl max-w-sm w-full max-h-full overflow-y-auto p-5 space-y-3 text-center">
      <h3 class="font-epic text-xl font-black text-emerald-300">📅 ĐIỂM DANH 7 NGÀY</h3>
      <div id="checkin-days" class="grid grid-cols-4 gap-2"></div>
      <button id="btn-checkin" onclick="claimCheckin()" class="w-full py-2.5 rounded-xl bg-emerald-500 text-slate-950 font-black text-sm disabled:opacity-50"></button>
      <p class="text-[11px] text-slate-400">Mỗi ngày nhận 1 lần, làm mới lúc 0:00. Hết ngày 7 quay lại ngày 1. Nghỉ một ngày không mất tiến độ.</p>
      <button onclick="closeModal('modal-checkin')" class="w-full py-2 rounded-xl bg-slate-800 text-xs font-bold">Đóng</button>
    </div>
  </div>

  <div id="modal-casino" class="hidden fixed inset-0 z-50 bg-black/85 flex items-center justify-center p-4">
    <div class="bg-slate-900 border-2 border-amber-400/70 rounded-2xl max-w-sm w-full p-5 space-y-3 text-center">
      <h3 class="font-epic text-xl font-black text-amber-300">🎰 SÒNG BÀI MAY RỦI</h3>
      <p id="casino-balance" class="text-sm font-bold"></p>
      <div class="flex gap-2 text-sm">
        <select id="casino-cur" class="bg-slate-950 border border-slate-700 rounded-lg p-2"><option value="gold">🪙 Vàng</option><option value="ruby">💎 Ruby</option></select>
        <input id="casino-bet" type="number" min="1" value="50" class="flex-1 min-w-0 bg-slate-950 border border-slate-700 rounded-lg p-2" aria-label="Mức cược">
      </div>
      <div id="casino-reels" class="text-5xl py-3 bg-slate-950 rounded-xl">🐉 ⚔️ 💎</div>
      <button onclick="playCasino('slot')" class="w-full py-2.5 rounded-xl bg-amber-500 text-slate-950 font-black text-sm">Quay Slot</button>
      <div class="grid grid-cols-2 gap-2">
        <button onclick="playCasino('up')" class="py-2.5 rounded-xl bg-sky-600 font-bold text-sm">🂡 Cược Mặt Ngửa</button>
        <button onclick="playCasino('down')" class="py-2.5 rounded-xl bg-purple-700 font-bold text-sm">🂠 Cược Mặt Úp</button>
      </div>
      <p id="casino-msg" class="text-sm text-amber-200 min-h-[20px]"></p>
      <p class="text-[11px] text-slate-400">Slot: ba 7️⃣ ×20, ba hình giống ×8, một đôi hoàn cược. Úp/Ngửa: tỉ lệ 50/50, thắng ×2. Chỉ dùng tiền trong game.</p>
      <button onclick="closeModal('modal-casino')" class="w-full py-2 rounded-xl bg-slate-800 text-xs font-bold">Đóng</button>
    </div>
  </div>

  <script type="module">
    import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
    import { getAuth, onAuthStateChanged, createUserWithEmailAndPassword, signInWithEmailAndPassword, signOut } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
    import { getFirestore, doc, getDoc, setDoc, updateDoc, deleteDoc, onSnapshot, collection, query, where } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

    // ==================== FIREBASE & ONLINE STATE ====================
    const appId = typeof __app_id !== 'undefined' ? __app_id : 'aether-duel-default';
    let db = null;
    let auth = null;
    let firebaseReady = false;
    let currentAccountKey = null;

    // Default 40-card starter deck IDs
    const DEFAULT_DECK_40 = [
      'm_winter_warrior', 'm_winter_warrior',
      'm_ice_dragon_1000', 'm_ice_dragon_1000',
      'm_berserker', 'm_berserker',
      'm_decoy_scarecrow', 'm_decoy_scarecrow',
      'm_artisan', 'm_artisan',
      'm_immortal_king', 'm_immortal_king',
      'm_royal_servant', 'm_royal_servant', 'm_royal_servant',
      'm_spark_fox', 'm_spark_fox',
      'm_iron_guardian', 'm_iron_guardian',
      'm_shadow_blade', 'm_shadow_blade',
      'm_twin_blade', 'm_twin_blade',
      'm_mech_striker', 'm_mech_striker',
      'm_paladin_light',
      'm_inferno_dragon',
      's_freezing_winter', 's_freezing_winter',
      's_card_exchange', 's_card_exchange',
      's_dice_roll', 's_dice_roll',
      's_hypnosis', 's_hypnosis',
      's_aether_burst',
      's_pot_greed',
      't_scale_power', 't_scale_power',
      't_mirror_force'
    ];

    let playerProfile = {
      name: '',
      avatar: '🐉',
      gold: 0,
      ruby: 0,
      level: 0,
      xp: 0,
      ownedBadges: [],
      equippedBadge: null,
      customDeck: [...DEFAULT_DECK_40]
    };

    const SHOP_BADGES = [
      { id: 'tan_thu', label: '[Tân Thủ]', price: 1000, desc: 'Danh hiệu khởi đầu dành cho bài thủ mới gia nhập đấu trường.', style: 'bg-emerald-900/90 border-emerald-400 text-emerald-200' },
      { id: 'lethoso', label: '[Tộc Lethoso]', price: 3000, desc: 'Biểu tượng vinh dự của gia tộc chiến thuật Lethoso huyền bí.', style: 'bg-indigo-900/90 border-indigo-400 text-indigo-200' },
      { id: 'cao_thu', label: '[Cao thủ]', price: 20000, desc: 'Chứng nhận bản lĩnh của bậc thầy điều khiển cạm bẫy và chuỗi phản kích.', style: 'bg-amber-900/90 border-amber-400 text-amber-200 shadow-md shadow-amber-500/20' },
      { id: 'anh_domixi', label: '[Anh domixi]', price: 100000, desc: 'Huy hiệu tối thượng phát sáng rực rỡ dành cho huyền thoại giàu có nhất!', style: 'badge-domixi border-yellow-200 text-slate-950 font-black shadow-lg shadow-amber-500/40' }
    ];

    // XP Formula: Lv 0->1 = 100 XP, each subsequent level = prev * 1.2
    function getXpRequiredForLevel(lv) {
      return Math.round(100 * Math.pow(1.2, lv));
    }

    function normalizeAccountKey(displayName) {
      return displayName
        .trim()
        .toLowerCase()
        .normalize('NFD')
        .replace(/[\u0300-\u036f]/g, '')
        .replace(/[^a-z0-9]/g, '_');
    }

    async function hashPassword(rawPassword) {
      const encoder = new TextEncoder();
      const data = encoder.encode(rawPassword + '_aether_salt_2025');
      const hashBuffer = await crypto.subtle.digest('SHA-256', data);
      return Array.from(new Uint8Array(hashBuffer)).map(b => b.toString(16).padStart(2, '0')).join('');
    }

    async function ensureBackgroundAuth() {
      return !!auth?.currentUser;
    }

    // Tên đăng nhập -> email nội bộ để dùng Firebase Authentication
    async function nameToEmail(name) {
      const bytes = new TextEncoder().encode(name.trim().normalize('NFC').toLowerCase());
      const hash = await crypto.subtle.digest('SHA-256', bytes);
      const hex = [...new Uint8Array(hash)].map(x => x.toString(16).padStart(2, '0')).join('');
      return `u${hex.slice(0, 40)}@ather-duel.firebaseapp.com`;
    }

    // Máy chủ chưa cài đặt xong hoặc mất mạng -> chuyển sang lưu trên máy
    function useLocalMode(err) {
      const codes = ['permission-denied', 'not-found', 'unavailable', 'failed-precondition', 'auth/operation-not-allowed', 'auth/configuration-not-found', 'auth/network-request-failed', 'auth/unauthorized-domain'];
      if (!db || !(codes.includes(err.code) || /offline|permission/i.test(err.message))) return false;
      db = null;
      return true;
    }

    const escapeHtml = v => String(v ?? '').replace(/[&<>"']/g, c => `&#${c.charCodeAt(0)};`);

    try {
      const app = initializeApp({
        apiKey: "AIzaSyCBbrn8ILz4-m1gozo8QatHE7267aa1aME",
        authDomain: "ather-duel.firebaseapp.com",
        projectId: "ather-duel",
        storageBucket: "ather-duel.firebasestorage.app",
        messagingSenderId: "896210704078",
        appId: "1:896210704078:web:e198b12cbec1d01434229f"
      });
      db = getFirestore(app);
      auth = getAuth(app);
      firebaseReady = true;
    } catch (e) {
      console.warn("Firebase init error:", e);
    }



    let currentRoomId = null;
    let roomUnsubscribe = null;
    let lobbyUnsubscribe = null;
    let myRole = 'host';
    let lastSyncedSeq = -1;
    let criticalMusicTimer = null;

    // ==================== AUDIO SYNTHESIZER (WEB AUDIO API) ====================
    let soundEnabled = true;
    const AudioCtx = window.AudioContext || window.webkitAudioContext;
    let actx = null;

    function playSfx(type) {
      if (!soundEnabled) return;
      try {
        if (!actx) actx = new AudioCtx();
        if (actx.state === 'suspended') actx.resume();
        const now = actx.currentTime;

        if (type === 'draw') {
          // Crisp paper whoosh + crystalline chime
          const bufferSize = actx.sampleRate * 0.16;
          const noiseBuffer = actx.createBuffer(1, bufferSize, actx.sampleRate);
          const output = noiseBuffer.getChannelData(0);
          for (let i = 0; i < bufferSize; i++) output[i] = (Math.random() * 2 - 1) * Math.sin((i / bufferSize) * Math.PI);
          const whiteNoise = actx.createBufferSource();
          whiteNoise.buffer = noiseBuffer;

          const filter = actx.createBiquadFilter();
          filter.type = 'bandpass';
          filter.frequency.setValueAtTime(900, now);
          filter.frequency.exponentialRampToValueAtTime(3400, now + 0.15);

          const noiseGain = actx.createGain();
          noiseGain.gain.setValueAtTime(0.18, now);
          noiseGain.gain.exponentialRampToValueAtTime(0.001, now + 0.16);

          whiteNoise.connect(filter);
          filter.connect(noiseGain);
          noiseGain.connect(actx.destination);
          whiteNoise.start(now);

          const osc = actx.createOscillator();
          const gain = actx.createGain();
          osc.type = 'triangle';
          osc.frequency.setValueAtTime(587.33, now + 0.04);
          osc.frequency.exponentialRampToValueAtTime(1174.66, now + 0.18);
          gain.gain.setValueAtTime(0.08, now + 0.04);
          gain.gain.exponentialRampToValueAtTime(0.001, now + 0.2);
          osc.connect(gain);
          gain.connect(actx.destination);
          osc.start(now + 0.04);
          osc.stop(now + 0.2);
          return;
        }

        if (type === 'trap') {
          // Dramatic counter-trap brass slam & rising tension
          const freqs = [146.83, 220, 293.66, 440, 587.33];
          freqs.forEach((f, i) => {
            const osc = actx.createOscillator();
            const g = actx.createGain();
            osc.type = i < 2 ? 'sawtooth' : 'square';
            osc.frequency.setValueAtTime(f, now + i * 0.045);
            osc.frequency.exponentialRampToValueAtTime(f * 1.15, now + 0.45);
            g.gain.setValueAtTime(0.07, now + i * 0.045);
            g.gain.exponentialRampToValueAtTime(0.001, now + 0.48);
            osc.connect(g);
            g.connect(actx.destination);
            osc.start(now + i * 0.045);
            osc.stop(now + 0.48);
          });
          return;
        }

        if (type === 'victory_fanfare') {
          // Triumphant celebratory fanfare
          const notes = [
            { f: 523.25, t: 0.0, d: 0.16 },
            { f: 659.25, t: 0.15, d: 0.16 },
            { f: 783.99, t: 0.30, d: 0.16 },
            { f: 1046.50, t: 0.46, d: 0.55 },
            { f: 783.99, t: 0.46, d: 0.55 },
            { f: 659.25, t: 0.46, d: 0.55 }
          ];
          notes.forEach(n => {
            const osc = actx.createOscillator();
            const g = actx.createGain();
            osc.type = 'triangle';
            osc.frequency.setValueAtTime(n.f, now + n.t);
            g.gain.setValueAtTime(0.11, now + n.t);
            g.gain.exponentialRampToValueAtTime(0.001, now + n.t + n.d);
            osc.connect(g);
            g.connect(actx.destination);
            osc.start(now + n.t);
            osc.stop(now + n.t + n.d);
          });
          return;
        }

        if (type === 'heartbeat') {
          [0, 0.18].forEach((offset, idx) => {
            const osc = actx.createOscillator();
            const g = actx.createGain();
            osc.type = 'sine';
            osc.frequency.setValueAtTime(idx === 0 ? 75 : 58, now + offset);
            osc.frequency.exponentialRampToValueAtTime(32, now + offset + 0.14);
            g.gain.setValueAtTime(0.16, now + offset);
            g.gain.exponentialRampToValueAtTime(0.001, now + offset + 0.15);
            osc.connect(g);
            g.connect(actx.destination);
            osc.start(now + offset);
            osc.stop(now + offset + 0.16);
          });
          return;
        }

        const osc = actx.createOscillator();
        const gain = actx.createGain();
        osc.connect(gain);
        gain.connect(actx.destination);

        if (type === 'summon') {
          osc.type = 'sawtooth';
          osc.frequency.setValueAtTime(160, now);
          osc.frequency.exponentialRampToValueAtTime(520, now + 0.25);
          gain.gain.setValueAtTime(0.09, now);
          gain.gain.exponentialRampToValueAtTime(0.001, now + 0.28);
          osc.start(now); osc.stop(now + 0.28);
        } else if (type === 'attack') {
          osc.type = 'square';
          osc.frequency.setValueAtTime(280, now);
          osc.frequency.exponentialRampToValueAtTime(75, now + 0.22);
          gain.gain.setValueAtTime(0.12, now);
          gain.gain.exponentialRampToValueAtTime(0.001, now + 0.24);
          osc.start(now); osc.stop(now + 0.24);
        } else if (type === 'spell') {
          osc.type = 'sine';
          osc.frequency.setValueAtTime(520, now);
          osc.frequency.exponentialRampToValueAtTime(980, now + 0.3);
          gain.gain.setValueAtTime(0.09, now);
          gain.gain.exponentialRampToValueAtTime(0.001, now + 0.32);
          osc.start(now); osc.stop(now + 0.32);
        } else if (type === 'damage') {
          osc.type = 'sawtooth';
          osc.frequency.setValueAtTime(130, now);
          osc.frequency.linearRampToValueAtTime(55, now + 0.3);
          gain.gain.setValueAtTime(0.14, now);
          gain.gain.exponentialRampToValueAtTime(0.001, now + 0.32);
          osc.start(now); osc.stop(now + 0.32);
        } else if (type === 'tick') {
          osc.type = 'sine';
          osc.frequency.setValueAtTime(920, now);
          gain.gain.setValueAtTime(0.05, now);
          gain.gain.exponentialRampToValueAtTime(0.001, now + 0.08);
          osc.start(now); osc.stop(now + 0.09);
        } else if (type === 'coin' || type === 'buff') {
          osc.type = 'sine';
          osc.frequency.setValueAtTime(880, now);
          osc.frequency.setValueAtTime(1318, now + 0.08);
          gain.gain.setValueAtTime(0.09, now);
          gain.gain.exponentialRampToValueAtTime(0.001, now + 0.25);
          osc.start(now); osc.stop(now + 0.26);
        }
      } catch (e) {}
    }

    function updateCriticalAlertState(myLp) {
      const vignette = document.getElementById('critical-vignette');
      if (myLp > 0 && myLp < 500) {
        vignette.classList.remove('hidden');
        if (!criticalMusicTimer) {
          playSfx('heartbeat');
          criticalMusicTimer = setInterval(() => {
            if (gameState && !gameState.over && gameState.me.lp < 500 && gameState.me.lp > 0) {
              playSfx('heartbeat');
            } else {
              stopCriticalAlert();
            }
          }, 850);
        }
      } else {
        stopCriticalAlert();
      }
    }

    function stopCriticalAlert() {
      const vignette = document.getElementById('critical-vignette');
      if (vignette) vignette.classList.add('hidden');
      if (criticalMusicTimer) {
        clearInterval(criticalMusicTimer);
        criticalMusicTimer = null;
      }
    }

    window.toggleSound = function() {
      soundEnabled = !soundEnabled;
      document.getElementById('btn-sound').textContent = soundEnabled ? '🔊 Âm Thanh' : '🔇 Tắt Tiếng';
      if (!soundEnabled) stopCriticalAlert();
    };

    // ==================== AUTH & PROFILE STORAGE ====================
    let selectedAvatar = '🐉';

    window.selectAvatar = function(emoji, btnEl) {
      selectedAvatar = emoji;
      document.querySelectorAll('.avatar-opt').forEach(b => {
        b.className = 'avatar-opt py-2.5 rounded-xl bg-slate-950 border border-slate-800 text-xl flex flex-col items-center';
      });
      btnEl.className = 'avatar-opt py-2.5 rounded-xl bg-amber-500/25 border-2 border-amber-400 text-xl flex flex-col items-center';
    };

    window.switchAuthTab = function(tab) {
      const loginForm = document.getElementById('form-login');
      const regForm = document.getElementById('form-register');
      const tabLogin = document.getElementById('tab-login');
      const tabReg = document.getElementById('tab-register');
      const errBox = document.getElementById('auth-error-box');
      errBox.classList.add('hidden');

      if (tab === 'login') {
        loginForm.classList.remove('hidden');
        regForm.classList.add('hidden');
        tabLogin.className = 'py-2 rounded-xl text-xs font-extrabold bg-amber-500 text-slate-950 transition';
        tabReg.className = 'py-2 rounded-xl text-xs font-extrabold text-slate-400 hover:text-white transition';
      } else {
        loginForm.classList.add('hidden');
        regForm.classList.remove('hidden');
        tabReg.className = 'py-2 rounded-xl text-xs font-extrabold bg-emerald-500 text-slate-950 transition';
        tabLogin.className = 'py-2 rounded-xl text-xs font-extrabold text-slate-400 hover:text-white transition';
      }
    };

    function showAuthError(msg) {
      const box = document.getElementById('auth-error-box');
      box.textContent = msg;
      box.classList.remove('hidden');
    }

    async function saveProfileToCloud() {
      if (!currentAccountKey) return;
      if (!db) {
        const all = localAccounts();
        all[currentAccountKey] = { ...all[currentAccountKey], ...playerProfile };
        storeAccounts(all);
        return;
      }
      const ok = await ensureBackgroundAuth();
      if (!ok) return;
      try {
        await setDoc(doc(db, 'saves', auth.currentUser.uid), {
          name: playerProfile.name,
          avatar: playerProfile.avatar,
          gold: playerProfile.gold,
          ruby: playerProfile.ruby,
          level: playerProfile.level,
          xp: playerProfile.xp,
          ownedBadges: playerProfile.ownedBadges,
          equippedBadge: playerProfile.equippedBadge,
          customDeck: playerProfile.customDeck,
          onlineMatches: playerProfile.onlineMatches || 0,
          onlineWins: playerProfile.onlineWins || 0,
          checkinDay: playerProfile.checkinDay || 0,
          checkinDate: playerProfile.checkinDate || '',
          updatedAt: Date.now()
        }, { merge: true });
      } catch (e) {
        console.error("Save profile error:", e);
      }
    }

    window.handleRegisterSubmit = async function(e) {
      e.preventDefault();
      const name = document.getElementById('reg-name').value.trim();
      const password = document.getElementById('reg-password').value;
      const btn = document.getElementById('btn-reg-submit');

      if (name.length < 2) {
        showAuthError('Tên hiển thị phải có ít nhất 2 ký tự.');
        return;
      }

      const accKey = normalizeAccountKey(name);
      if (!accKey) {
        showAuthError('Tên hiển thị không hợp lệ, vui lòng dùng chữ cái hoặc số.');
        return;
      }

      btn.disabled = true;
      btn.textContent = 'Đang tạo tài khoản...';

      try {
        const passHash = await hashPassword(password);
        const newProfile = {
          name,
          passwordHash: passHash,
          avatar: selectedAvatar,
          gold: 0,
          ruby: 0,
          level: 0,
          xp: 0,
          ownedBadges: [],
          equippedBadge: null,
          customDeck: [...DEFAULT_DECK_40],
          onlineMatches: 0,
          onlineWins: 0,
          checkinDay: 0,
          checkinDate: '',
          createdAt: Date.now()
        };

        if (db) {
          if (/[<>]/.test(name) || name.length > 30) { showAuthError('Tên tối đa 30 ký tự, không chứa < >.'); return; }
          // Chuyển tiến trình đã lưu trên máy (bản trước) lên tài khoản mới
          const old = localAccounts()[accKey];
          if (old && old.passwordHash === passHash) Object.assign(newProfile, old);
          delete newProfile.passwordHash;
          const cred = await createUserWithEmailAndPassword(auth, await nameToEmail(name), password);
          await setDoc(doc(db, 'saves', cred.user.uid), newProfile);
        } else {
          const all = localAccounts();
          if (all[accKey]) { showAuthError('Tên này đã có trên máy, hãy đăng nhập.'); return; }
          all[accKey] = newProfile;
          storeAccounts(all);
        }

        currentAccountKey = accKey;
        playerProfile = { ...newProfile };
        applyProfileUI();
        saveSession();
        playSfx('coin');
        showScreen('menu');
      } catch (err) {
        console.error(err);
        if (useLocalMode(err)) return window.handleRegisterSubmit(e);
        showAuthError(err.code === 'auth/email-already-in-use' ? 'Tên này đã được đăng ký! Hãy đăng nhập hoặc chọn tên khác.' : `Không thể đăng ký (${escapeHtml(err.code || err.message)}).`);
      } finally {
        btn.disabled = false;
        btn.textContent = '✨ Tạo Tài Khoản (Khởi Đầu Lv.0)';
      }
    };

    window.handleLoginSubmit = async function(e) {
      e.preventDefault();
      const name = document.getElementById('login-name').value.trim();
      const password = document.getElementById('login-password').value;
      const btn = document.getElementById('btn-login-submit');

      const accKey = normalizeAccountKey(name);
      if (!accKey) {
        showAuthError('Vui lòng nhập Tên Hiển Thị hợp lệ.');
        return;
      }

      btn.disabled = true;
      btn.textContent = 'Đang đăng nhập...';

      try {
        const passHash = await hashPassword(password);
        let data;
        if (!db) {
          data = localAccounts()[accKey];
          if (!data) { showAuthError('Tài khoản không tồn tại! Hãy chuyển sang tab "Đăng Ký Mới".'); return; }
        } else {
        const cred = await signInWithEmailAndPassword(auth, await nameToEmail(name), password);
        const snap = await getDoc(doc(db, 'saves', cred.user.uid));
        const old = localAccounts()[accKey];
        data = snap.exists() ? snap.data() : (old && old.passwordHash === passHash ? old : {});
        }
        if (!db && data.passwordHash !== passHash) {
          showAuthError('Mật khẩu không chính xác!');
          return;
        }

        currentAccountKey = accKey;
        playerProfile = profileFrom(data, name);
        applyProfileUI();
        saveSession();
        playSfx('coin');
        showScreen('menu');
      } catch (err) {
        console.error(err);
        if (useLocalMode(err)) return window.handleLoginSubmit(e);
        showAuthError(err.code === 'auth/invalid-credential'
          ? 'Sai tên hoặc mật khẩu. Nếu chưa có tài khoản online, hãy chọn "Đăng Ký Mới".'
          : `Lỗi khi đăng nhập (${escapeHtml(err.code || err.message)}).`);
      } finally {
        btn.disabled = false;
        btn.textContent = '🚀 Đăng Nhập Vào Đấu Trường';
      }
    };

    function profileFrom(data, name) {
      return {
        name: data.name || name,
        avatar: data.avatar || '🐉',
        gold: data.gold || 0,
        ruby: data.ruby || 0,
        level: data.level || 0,
        xp: data.xp || 0,
        ownedBadges: data.ownedBadges || [],
        equippedBadge: data.equippedBadge || null,
        onlineMatches: data.onlineMatches || 0,
        onlineWins: data.onlineWins || 0,
        checkinDay: data.checkinDay || 0,
        checkinDate: data.checkinDate || '',
        customDeck: (Array.isArray(data.customDeck) && data.customDeck.length === 40) ? data.customDeck : [...DEFAULT_DECK_40]
      };
    }

    // Nhớ phiên đăng nhập (không lưu mật khẩu)
    function saveSession() {
      try { localStorage.setItem('aether_session', JSON.stringify({ key: currentAccountKey, cloud: !!db })); } catch (e) {}
    }

    async function restoreSession() {
      try {
        const session = JSON.parse(localStorage.getItem('aether_session'));
        if (!session) return;
        let data;
        if (session.cloud && db) {
          const user = await new Promise(res => { const stop = onAuthStateChanged(auth, u => { setTimeout(() => stop(), 0); res(u); }); });
          if (!user) return;
          const snap = await getDoc(doc(db, 'saves', user.uid));
          if (!snap.exists()) return;
          data = snap.data();
        } else if (!session.cloud) {
          data = localAccounts()[session.key];
          if (!data) return;
          db = null;
        } else return;
        if (currentAccountKey) return;
        currentAccountKey = session.key;
        playerProfile = profileFrom(data, session.key);
        applyProfileUI();
        showScreen('menu');
      } catch (e) {
        console.warn('Không khôi phục được phiên đăng nhập:', e);
      }
    }

    window.logoutAccount = function() {
      try { localStorage.removeItem('aether_session'); } catch (e) {}
      currentAccountKey = null;
      if (auth) signOut(auth);
      stopCriticalAlert();
      document.getElementById('header-player-pill').classList.add('hidden');
      showScreen('login');
    };

    // ==================== CHẾ ĐỘ NGANG CHO ĐIỆN THOẠI ====================
    let wantLand = false;
    function applyLand() {
      const portrait = window.innerHeight > window.innerWidth;
      const short = !portrait && window.innerHeight <= 500;
      document.documentElement.classList.toggle('force-land', wantLand && portrait);
      document.documentElement.classList.toggle('land', (wantLand && portrait) || short);
      document.getElementById('btn-landscape').textContent = wantLand ? '📱 Dọc' : '📱 Ngang';
    }
    window.toggleLandscape = async function() {
      wantLand = !wantLand;
      try {
        if (wantLand) {
          await document.documentElement.requestFullscreen();
          await screen.orientation.lock('landscape');
        } else {
          screen.orientation?.unlock?.();
          if (document.fullscreenElement) await document.exitFullscreen();
        }
      } catch (e) { /* không khóa được thì xoay bằng CSS */ }
      applyLand();
    };
    window.addEventListener('resize', applyLand);
    new MutationObserver(() => document.body.classList.toggle('in-duel', !document.getElementById('screen-duel').classList.contains('hidden')))
      .observe(document.getElementById('screen-duel'), { attributes: true, attributeFilter: ['class'] });
    applyLand();

    function localAccounts() {
      try { return JSON.parse(localStorage.getItem('aether_accounts')) || {}; } catch (e) { return {}; }
    }
    function storeAccounts(all) {
      try { localStorage.setItem('aether_accounts', JSON.stringify(all)); } catch (e) { console.warn('Không lưu được:', e); }
    }

    function setAvatar(el, v) {
      if (/^data:image\/jpeg;base64,[A-Za-z0-9+\/=]+$/.test(v)) {
        const img = new Image();
        img.src = v;
        img.className = 'w-full h-full rounded-full object-cover';
        el.replaceChildren(img);
      } else el.textContent = v;
    }

    // Cắt vuông ở giữa và đưa về đúng 512×512
    window.uploadAvatar = function(input) {
      const file = input.files[0];
      input.value = '';
      if (!file) return;
      const url = URL.createObjectURL(file);
      const img = new Image();
      img.onload = async () => {
        const c = document.createElement('canvas');
        c.width = c.height = 512;
        const side = Math.min(img.width, img.height);
        c.getContext('2d').drawImage(img, (img.width - side) / 2, (img.height - side) / 2, side, side, 0, 0, 512, 512);
        URL.revokeObjectURL(url);
        playerProfile.avatar = c.toDataURL('image/jpeg', 0.85);
        applyProfileUI();
        renderProfile();
        await saveProfileToCloud();
      };
      img.onerror = () => showInfoModal('Ảnh Lỗi', 'Không đọc được tệp ảnh này.');
      img.src = url;
    };

    let casinoBusy = false;
    function casinoBalance() {
      document.getElementById('casino-balance').textContent = `Bạn có: 🪙 ${playerProfile.gold} • 💎 ${playerProfile.ruby}`;
    }
    window.openCasino = function() { casinoBalance(); openModal('modal-casino'); };
    window.playCasino = async function(game) {
      if (casinoBusy || !currentAccountKey) return;
      const cur = document.getElementById('casino-cur').value;
      const bet = Number(document.getElementById('casino-bet').value);
      const msg = document.getElementById('casino-msg');
      if (!Number.isInteger(bet) || bet < 1 || bet > playerProfile[cur]) {
        msg.textContent = 'Mức cược không hợp lệ hoặc không đủ số dư. Thắng trận để kiếm thêm!';
        return;
      }
      casinoBusy = true;
      // Định đoạt kết quả và lưu ngay, hiệu ứng chạy sau
      const pick = a => a[Math.floor(Math.random() * a.length)];
      const symbols = ['🐉', '⚔️', '💎', '👑', '7️⃣'];
      let shown, mult;
      if (game === 'slot') {
        const r = [pick(symbols), pick(symbols), pick(symbols)];
        const kinds = new Set(r).size;
        mult = kinds === 1 ? (r[0] === '7️⃣' ? 20 : 8) : (kinds === 2 ? 1 : 0);
        shown = r.join(' ');
      } else {
        const up = Math.random() < 0.5;
        mult = (game === 'up') === up ? 2 : 0;
        shown = up ? '🂡 NGỬA' : '🂠 ÚP';
      }
      playerProfile[cur] += bet * mult - bet;
      const saving = saveProfileToCloud();
      const reels = document.getElementById('casino-reels');
      msg.textContent = 'Đang quay...';
      for (let i = 0; i < 8; i++) {
        reels.textContent = [pick(symbols), pick(symbols), pick(symbols)].join(' ');
        await new Promise(res => setTimeout(res, 80));
      }
      reels.textContent = shown;
      const icon = cur === 'gold' ? '🪙' : '💎';
      msg.textContent = mult > 1 ? `Thắng! Lời ${bet * (mult - 1)} ${icon}` : (mult === 1 ? 'Hoàn cược.' : `Thua ${bet} ${icon}`);
      playSfx(mult > 1 ? 'coin' : 'damage');
      applyProfileUI();
      casinoBalance();
      await saving;
      casinoBusy = false;
    };

    let countedRoom = null;

    // ==================== HỒ SƠ CÁ NHÂN ====================
    function renderProfile() {
      const p = playerProfile, matches = p.onlineMatches || 0, wins = p.onlineWins || 0;
      setAvatar(document.getElementById('profile-avatar'), p.avatar);
      document.getElementById('profile-name').textContent = `${p.name} • Lv.${p.level}`;
      document.getElementById('profile-matches').textContent = matches;
      document.getElementById('profile-wins').textContent = wins;
      document.getElementById('profile-rate').textContent = matches ? `${Math.round(wins / matches * 100)}%` : '—';
      document.getElementById('profile-badge').innerHTML = getBadgeHtml(p.equippedBadge) || '<span class="text-slate-500">Ô trống</span>';
      document.getElementById('profile-badge-list').innerHTML = SHOP_BADGES.filter(b => p.ownedBadges.includes(b.id)).map(b =>
        `<button onclick="pickProfileBadge('${b.id}')" class="rounded ${p.equippedBadge === b.id ? 'ring-2 ring-white' : ''}">${getBadgeHtml(b.id)}</button>`
      ).join('') || '<span class="text-slate-500">Bạn chưa có huy hiệu. Mua trong Shop.</span>';
    }
    window.openProfile = function() { renderProfile(); openModal('modal-profile'); };
    // Bấm huy hiệu đang đeo để gỡ
    window.pickProfileBadge = async function(id) {
      const saving = playerProfile.equippedBadge === id ? unequipBadge() : equipBadge(id);
      renderProfile();
      await saving;
    };

    // ==================== ĐIỂM DANH ====================
    const checkinReward = day => 100 + 200 * (day - 1);
    function todayKey() {
      const d = new Date();
      return `${d.getFullYear()}-${String(d.getMonth() + 1).padStart(2, '0')}-${String(d.getDate()).padStart(2, '0')}`;
    }
    function renderCheckin() {
      const claimed = playerProfile.checkinDay || 0;
      const can = todayKey() > (playerProfile.checkinDate || '');
      const next = (claimed % 7) + 1;
      const done = can && claimed >= 7 ? 0 : claimed;
      document.getElementById('checkin-days').innerHTML = [1, 2, 3, 4, 5, 6, 7].map(d =>
        `<div class="rounded-xl border p-2 text-[11px] ${d <= done ? 'bg-emerald-900 border-emerald-400' : (can && d === next ? 'border-amber-300 bg-amber-500/20' : 'border-slate-700 bg-slate-950')}">Ngày ${d}<b class="block text-amber-300">${d <= done ? '✓' : ''} ${checkinReward(d)}🪙</b></div>`
      ).join('');
      const btn = document.getElementById('btn-checkin');
      btn.disabled = !can;
      btn.textContent = can ? `Nhận ${checkinReward(next)} Vàng` : 'Đã điểm danh hôm nay';
    }
    window.openCheckin = function() { renderCheckin(); openModal('modal-checkin'); };
    window.claimCheckin = async function() {
      const today = todayKey();
      if (!currentAccountKey || !(today > (playerProfile.checkinDate || ''))) return renderCheckin();
      const day = ((playerProfile.checkinDay || 0) % 7) + 1;
      playerProfile.checkinDay = day;
      playerProfile.checkinDate = today;
      playerProfile.gold += checkinReward(day);
      playSfx('coin');
      applyProfileUI();
      renderCheckin();
      await saveProfileToCloud();
    };

    function getBadgeHtml(badgeId) {
      if (!badgeId) return '';
      const b = SHOP_BADGES.find(item => item.id === badgeId);
      if (!b) return '';
      return `<span class="px-1.5 py-0.5 rounded border text-[10px] font-extrabold ${b.style}">${b.label}</span>`;
    }

    function applyProfileUI() {
      document.getElementById('header-player-pill').classList.remove('hidden');
      setAvatar(document.getElementById('header-player-avatar'), playerProfile.avatar);
      document.getElementById('header-player-name').textContent = playerProfile.name;
      document.getElementById('header-player-badge').innerHTML = getBadgeHtml(playerProfile.equippedBadge);

      const reqXp = getXpRequiredForLevel(playerProfile.level);
      const pct = Math.min(100, Math.round((playerProfile.xp / reqXp) * 100));
      document.getElementById('header-player-lv').textContent = `Lv.${playerProfile.level}`;
      document.getElementById('header-xp-bar').style.width = `${pct}%`;
      document.getElementById('header-xp-text').textContent = `${playerProfile.xp}/${reqXp} XP`;

      document.getElementById('header-gold').textContent = playerProfile.gold.toLocaleString('vi-VN');
      document.getElementById('header-ruby').textContent = playerProfile.ruby.toLocaleString('vi-VN');
      document.getElementById('header-deck-count').textContent = playerProfile.customDeck.length;

      setAvatar(document.getElementById('my-duel-avatar'), playerProfile.avatar);
      document.getElementById('my-duel-name').textContent = playerProfile.name;
      document.getElementById('my-duel-badge').innerHTML = getBadgeHtml(playerProfile.equippedBadge);
    }

    async function grantMatchRewards(didWin) {
      if (!currentAccountKey) return null;
      const goldEarned = didWin ? 200 : 100;
      const rubyEarned = didWin ? 1 : 0;
      const xpEarned = didWin ? 200 : 100;

      playerProfile.gold += goldEarned;
      playerProfile.ruby += rubyEarned;
      playerProfile.xp += xpEarned;

      let levelsGained = 0;
      while (playerProfile.xp >= getXpRequiredForLevel(playerProfile.level)) {
        playerProfile.xp -= getXpRequiredForLevel(playerProfile.level);
        playerProfile.level += 1;
        levelsGained += 1;
      }

      applyProfileUI();
      await saveProfileToCloud();
      return { goldEarned, rubyEarned, xpEarned, levelsGained };
    }

    // ==================== BADGE SHOP LOGIC ====================
    window.openShop = function() {
      renderShopItems();
      openModal('modal-shop');
    };

    function renderShopItems() {
      document.getElementById('shop-gold-display').textContent = playerProfile.gold.toLocaleString('vi-VN');
      document.getElementById('shop-ruby-display').textContent = playerProfile.ruby.toLocaleString('vi-VN');

      const grid = document.getElementById('shop-items-grid');
      grid.innerHTML = '';

      SHOP_BADGES.forEach(badge => {
        const owned = playerProfile.ownedBadges.includes(badge.id);
        const equipped = playerProfile.equippedBadge === badge.id;

        const card = document.createElement('div');
        card.className = 'p-4 rounded-2xl bg-slate-950 border border-slate-800 flex flex-col justify-between gap-3';
        card.innerHTML = `
          <div class="space-y-2">
            <div class="flex items-center justify-between">
              <span class="px-2.5 py-1 rounded-lg border text-xs font-extrabold ${badge.style}">${badge.label}</span>
              <span class="text-xs font-black text-amber-300">🪙 ${badge.price.toLocaleString('vi-VN')}</span>
            </div>
            <p class="text-xs text-slate-400 leading-relaxed">${badge.desc}</p>
          </div>
          <div>
            ${equipped
              ? `<button onclick="unequipBadge()" class="w-full py-2 rounded-xl bg-emerald-500/20 border border-emerald-400 text-emerald-300 font-bold text-xs">✅ Đang Trang Bị (Gỡ)</button>`
              : owned
                ? `<button onclick="equipBadge('${badge.id}')" class="w-full py-2 rounded-xl bg-indigo-600 hover:bg-indigo-500 text-white font-bold text-xs">🎖️ Trang Bị Huy Hiệu</button>`
                : `<button onclick="buyBadge('${badge.id}')" class="w-full py-2 rounded-xl ${playerProfile.gold >= badge.price ? 'bg-gradient-to-r from-amber-500 to-orange-500 hover:from-amber-400 hover:to-orange-400 text-slate-950' : 'bg-slate-800 text-slate-500 cursor-not-allowed'} font-extrabold text-xs">
                    ${playerProfile.gold >= badge.price ? `Mua Ngay (${badge.price.toLocaleString('vi-VN')} Vàng)` : `Không Đủ Vàng`}
                  </button>`
            }
          </div>
        `;
        grid.appendChild(card);
      });
    }

    window.buyBadge = async function(badgeId) {
      const badge = SHOP_BADGES.find(b => b.id === badgeId);
      if (!badge || playerProfile.ownedBadges.includes(badgeId)) return;
      if (playerProfile.gold < badge.price) return;

      playerProfile.gold -= badge.price;
      playerProfile.ownedBadges.push(badgeId);
      playerProfile.equippedBadge = badgeId;
      playSfx('coin');
      applyProfileUI();
      renderShopItems();
      await saveProfileToCloud();
    };

    window.equipBadge = async function(badgeId) {
      if (!playerProfile.ownedBadges.includes(badgeId)) return;
      playerProfile.equippedBadge = badgeId;
      playSfx('buff');
      applyProfileUI();
      renderShopItems();
      await saveProfileToCloud();
    };

    window.unequipBadge = async function() {
      playerProfile.equippedBadge = null;
      applyProfileUI();
      renderShopItems();
      await saveProfileToCloud();
    };

    // ==================== CARD DATABASE (44 CARDS INCLUDING ALL 12 NEW PDF CARDS) ====================
    const CARD_DB = [
      // === 7 NEW MONSTERS FROM USER PDF ===
      {
        id: 'm_winter_warrior', isNew: true, name: 'Chiến Binh Mùa Đông', type: 'monster', element: 'Băng', tribe: 'Chiến Binh', level: 6, atk: 2300, def: 2400,
        desc: 'Cần hiến tế 1 quái thú để triệu hồi. Khi triệu hồi: Đóng băng 1 lượt tấn công của đối thủ.',
        art: `<svg viewBox="0 0 100 70" class="w-full h-full"><rect width="100" height="70" fill="#082f49"/><path d="M50 8 L66 36 L50 62 L34 36 Z" fill="#38bdf8"/><path d="M25 22 L75 48 M75 22 L25 48" stroke="#bae6fd" stroke-width="3"/><circle cx="50" cy="35" r="9" fill="#e0f2fe"/></svg>`
      },
      {
        id: 'm_ice_dragon_1000', isNew: true, name: 'Rồng Băng 1000 Tuổi', type: 'monster', element: 'Băng', tribe: 'Rồng', level: 6, atk: 2500, def: 2300,
        desc: 'Cần hiến tế 1 quái thú để triệu hồi. Khi triệu hồi: Cần chờ 1 lượt thức tỉnh mới có thể tấn công đối thủ.',
        art: `<svg viewBox="0 0 100 70" class="w-full h-full"><rect width="100" height="70" fill="#0c4a6e"/><path d="M18 52 Q42 12 82 18 Q64 40 76 58 Q48 44 18 52 Z" fill="#7dd3fc"/><circle cx="66" cy="24" r="3" fill="#0f172a"/><path d="M15 20 L35 28 L22 38 Z" fill="#e0f2fe"/></svg>`
      },
      {
        id: 'm_berserker', isNew: true, name: 'Kẻ Cuồng Chiến', type: 'monster', element: 'Hỏa', tribe: 'Quái Vật', level: 4, atk: 1500, def: 0,
        desc: 'Khi triệu hồi: Với mỗi quái thú đang có trên sân, hắn tăng tương ứng +300 ATK và +200 DEF.',
        art: `<svg viewBox="0 0 100 70" class="w-full h-full"><rect width="100" height="70" fill="#450a0a"/><path d="M30 58 L42 16 L50 28 L58 16 L70 58 Z" fill="#ef4444"/><path d="M22 30 L78 30" stroke="#fca5a5" stroke-width="4"/><circle cx="50" cy="36" r="8" fill="#fef08a"/></svg>`
      },
      {
        id: 'm_decoy_scarecrow', isNew: true, name: 'Bù Nhìn Thế Thân', type: 'monster', element: 'Quang', tribe: 'Không xác định', level: 1, atk: 0, def: 0,
        desc: 'Khi bị tiêu diệt trong chiến đấu sẽ không trừ LP của bản thân.',
        art: `<svg viewBox="0 0 100 70" class="w-full h-full"><rect width="100" height="70" fill="#27272a"/><line x1="50" y1="14" x2="50" y2="62" stroke="#d97706" stroke-width="5"/><line x1="26" y1="30" x2="74" y2="30" stroke="#d97706" stroke-width="4"/><circle cx="50" cy="18" r="9" fill="#fef3c7"/></svg>`
      },
      {
        id: 'm_artisan', isNew: true, name: 'Thợ Chế Tạo', type: 'monster', element: 'Thường', tribe: 'Con Người', level: 4, atk: 1450, def: 750,
        desc: 'Khi giao chiến với quái thú tộc Máy Móc tăng +500 ATK, còn quái thú khác thì không tăng.',
        art: `<svg viewBox="0 0 100 70" class="w-full h-full"><rect width="100" height="70" fill="#1e293b"/><rect x="34" y="24" width="32" height="32" rx="4" fill="#f59e0b"/><path d="M24 22 L46 22 L46 32 L24 32 Z" fill="#cbd5e1"/><circle cx="66" cy="24" r="9" fill="#94a3b8"/></svg>`
      },
      {
        id: 'm_immortal_king', isNew: true, name: 'Vị Vua Bất Tử', type: 'monster', element: 'Ám', tribe: 'Con Người', level: 4, atk: 1550, def: 500,
        desc: 'Triệu hồi thêm Đầy Tớ Nhà Vua từ bộ bài mỗi 2 lượt. Mỗi Đầy Tớ tăng +200 ATK cho Vua và tự động thế mạng khi Vua bị tấn công.',
        art: `<svg viewBox="0 0 100 70" class="w-full h-full"><rect width="100" height="70" fill="#1e1b4b"/><path d="M30 24 L38 10 L50 20 L62 10 L70 24 Z" fill="#facc15"/><rect x="34" y="26" width="32" height="34" rx="6" fill="#6d28d9"/><circle cx="50" cy="40" r="7" fill="#fde047"/></svg>`
      },
      {
        id: 'm_royal_servant', isNew: true, name: 'Đầy Tớ Nhà Vua', type: 'monster', element: 'Ám', tribe: 'Con Người', level: 2, atk: 700, def: 250,
        desc: 'Trung thành và sẵn sàng thế mạng khi lá Vị Vua Bất Tử trên sân bị tấn công.',
        art: `<svg viewBox="0 0 100 70" class="w-full h-full"><rect width="100" height="70" fill="#18181b"/><circle cx="50" cy="24" r="9" fill="#a855f7"/><path d="M34 58 L40 34 L60 34 L66 58 Z" fill="#581c87"/><path d="M58 26 L72 46" stroke="#e9d5ff" stroke-width="3"/></svg>`
      },

      // === EXISTING MONSTERS ===
      {
        id: 'm_spark_fox', name: 'Cáo Lửa Tinh Nghịch', type: 'monster', element: 'Hỏa', tribe: 'Thú', level: 3, atk: 1300, def: 900,
        desc: 'Khi triệu hồi thành công: Gây 400 sát thương trực tiếp lên LP đối thủ.',
        art: `<svg viewBox="0 0 100 70" class="w-full h-full"><rect width="100" height="70" fill="#2a1205"/><circle cx="50" cy="38" r="20" fill="#f97316"/><polygon points="34,24 40,8 48,22" fill="#fb923c"/><polygon points="66,24 60,8 52,22" fill="#fb923c"/><circle cx="44" cy="36" r="2.5" fill="#fff"/><circle cx="56" cy="36" r="2.5" fill="#fff"/></svg>`
      },
      {
        id: 'm_iron_guardian', name: 'Hộ Vệ Thép Cổ Đại', type: 'monster', element: 'Thổ', tribe: 'Máy Móc', level: 4, atk: 1000, def: 2200,
        desc: 'Bức tường phòng ngự kiên cố. Khi ở thế Thủ, không thể bị phá hủy bởi bài Phép.',
        art: `<svg viewBox="0 0 100 70" class="w-full h-full"><rect width="100" height="70" fill="#1c1917"/><path d="M30 12 H70 L76 42 L50 62 L24 42 Z" fill="#78716c" stroke="#d6d3d1" stroke-width="2"/><rect x="40" y="24" width="20" height="8" fill="#38bdf8"/></svg>`
      },
      {
        id: 'm_aether_mage', name: 'Phù Thủy Tinh Linh', type: 'monster', element: 'Quang', tribe: 'Phù Thủy', level: 4, atk: 1600, def: 1200,
        desc: 'Khi triệu hồi: Rút 1 lá bài nếu bạn có ít bài trên tay hơn đối thủ.',
        art: `<svg viewBox="0 0 100 70" class="w-full h-full"><rect width="100" height="70" fill="#17153b"/><polygon points="50,6 28,30 72,30" fill="#818cf8"/><circle cx="50" cy="44" r="14" fill="#c7d2fe"/><circle cx="76" cy="24" r="6" fill="#fde047"/></svg>`
      },
      {
        id: 'm_shadow_blade', name: 'Sát Thủ Bóng Đêm', type: 'monster', element: 'Ám', tribe: 'Chiến Binh', level: 4, atk: 1850, def: 700,
        desc: 'Tốc độ chớp nhoáng. Nhận +300 ATK khi tấn công quái vật có ATK cao hơn.',
        art: `<svg viewBox="0 0 100 70" class="w-full h-full"><rect width="100" height="70" fill="#090d16"/><path d="M20 55 L52 14 L80 55 Z" fill="#4c1d95"/><path d="M55 15 L85 45" stroke="#f43f5e" stroke-width="4" stroke-linecap="round"/></svg>`
      },
      {
        id: 'm_wind_falcon', name: 'Chim Ưng Bão Tố', type: 'monster', element: 'Phong', tribe: 'Điểu Thú', level: 3, atk: 1450, def: 1000,
        desc: 'Khi triệu hồi: Đẩy 1 bài Phép/Bẫy úp của đối thủ về lại trên tay họ.',
        art: `<svg viewBox="0 0 100 70" class="w-full h-full"><rect width="100" height="70" fill="#062825"/><path d="M12 32 Q50 8 88 32 Q50 26 12 32 Z" fill="#2dd4bf"/><circle cx="50" cy="36" r="9" fill="#99f6e4"/></svg>`
      },
      {
        id: 'm_twin_blade', name: 'Tiên Kiếm Song Đao', type: 'monster', element: 'Phong', tribe: 'Tiên Tộc', level: 4, atk: 1500, def: 1100,
        desc: 'Có thể tấn công 2 lần trong mỗi Pha Chiến Đấu lên quái vật đối thủ.',
        art: `<svg viewBox="0 0 100 70" class="w-full h-full"><rect width="100" height="70" fill="#0f292e"/><path d="M28 56 L72 14 M72 56 L28 14" stroke="#38bdf8" stroke-width="4" stroke-linecap="round"/><circle cx="50" cy="35" r="10" fill="#bae6fd"/></svg>`
      },
      {
        id: 'm_mech_striker', name: 'Chiến Giáp Xung Kích', type: 'monster', element: 'Thổ', tribe: 'Máy Móc', level: 4, atk: 1700, def: 1300,
        desc: 'Nếu sân bạn không có quái vật nào, triệu hồi lá này không tính vào lượt Triệu hồi Thường.',
        art: `<svg viewBox="0 0 100 70" class="w-full h-full"><rect width="100" height="70" fill="#1e293b"/><rect x="32" y="14" width="36" height="42" rx="6" fill="#64748b"/><rect x="38" y="22" width="24" height="8" fill="#facc15"/></svg>`
      },
      {
        id: 'm_necro_priest', name: 'Tế Tư Hắc Ám', type: 'monster', element: 'Ám', tribe: 'Phù Thủy', level: 3, atk: 1100, def: 1500,
        desc: 'Khi triệu hồi: Hồi 600 LP cho bản thân và gây 300 sát thương cho đối thủ.',
        art: `<svg viewBox="0 0 100 70" class="w-full h-full"><rect width="100" height="70" fill="#1a0b2e"/><circle cx="50" cy="34" r="16" fill="#7e22ce"/><path d="M50 12 V56 M34 34 H66" stroke="#e9d5ff" stroke-width="3"/></svg>`
      },
      {
        id: 'm_crystal_fairy', name: 'Tinh Linh Pha Lê', type: 'monster', element: 'Quang', tribe: 'Tiên Tộc', level: 2, atk: 800, def: 1600,
        desc: 'Khi bị phá hủy: Bạn được rút ngay 1 lá bài mới từ bộ bài.',
        art: `<svg viewBox="0 0 100 70" class="w-full h-full"><rect width="100" height="70" fill="#172554"/><polygon points="50,10 68,35 50,60 32,35" fill="#60a5fa"/><polygon points="50,18 60,35 50,52 40,35" fill="#dbeafe"/></svg>`
      },
      {
        id: 'm_demon_hound', name: 'Chó Săn Địa Ngục', type: 'monster', element: 'Hỏa', tribe: 'Ác Quỷ', level: 4, atk: 1900, def: 400,
        desc: 'Sức tấn công áp đảo ở Cấp 4, nhưng phòng ngự cực kỳ mong manh.',
        art: `<svg viewBox="0 0 100 70" class="w-full h-full"><rect width="100" height="70" fill="#2c0b0e"/><path d="M26 52 L38 18 L50 32 L62 18 L74 52 Z" fill="#dc2626"/><circle cx="43" cy="36" r="3" fill="#fef08a"/><circle cx="57" cy="36" r="3" fill="#fef08a"/></svg>`
      },
      {
        id: 'm_valkyrie_knight', name: 'Nữ Thần Chiến Trận', type: 'monster', element: 'Quang', tribe: 'Chiến Binh', level: 5, atk: 2250, def: 1800,
        desc: 'Cần hiến tế 1 quái vật. Khi triệu hồi: Tăng +400 ATK cho toàn bộ quái vật của bạn.',
        art: `<svg viewBox="0 0 100 70" class="w-full h-full"><rect width="100" height="70" fill="#2e2405"/><path d="M18 35 Q35 12 50 35 Q65 12 82 35" stroke="#fde047" stroke-width="4" fill="none"/><circle cx="50" cy="36" r="12" fill="#fef08a"/></svg>`
      },
      {
        id: 'm_inferno_dragon', name: 'Hỏa Long Vương', type: 'monster', element: 'Hỏa', tribe: 'Rồng', level: 6, atk: 2500, def: 2000,
        desc: 'Cần hiến tế 1 quái vật. Khi triệu hồi: Thiêu rụi 1 quái vật đối thủ có ATK ≤ 2000.',
        art: `<svg viewBox="0 0 100 70" class="w-full h-full"><rect width="100" height="70" fill="#3b0707"/><path d="M20 55 Q45 10 80 20 Q60 40 75 58 Q45 45 20 55 Z" fill="#ef4444"/><circle cx="62" cy="24" r="3" fill="#fef08a"/></svg>`
      },
      {
        id: 'm_abyss_leviathan', name: 'Thủy Quái Vực Thẳm', type: 'monster', element: 'Thủy', tribe: 'Rồng', level: 6, atk: 2400, def: 2100,
        desc: 'Cần hiến tế 1 quái vật. Khi triệu hồi: Giảm 500 ATK của toàn bộ quái vật đối thủ.',
        art: `<svg viewBox="0 0 100 70" class="w-full h-full"><rect width="100" height="70" fill="#082f49"/><path d="M15 45 Q35 15 55 45 T90 35" stroke="#38bdf8" stroke-width="6" fill="none"/><circle cx="72" cy="30" r="4" fill="#f43f5e"/></svg>`
      },
      {
        id: 'm_paladin_light', name: 'Thánh Kỵ Sĩ Ánh Sáng', type: 'monster', element: 'Quang', tribe: 'Chiến Binh', level: 6, atk: 2450, def: 2200,
        desc: 'Cần hiến tế 1 quái vật. Miễn nhiễm hoàn toàn với các lá Bài Bẫy của đối thủ.',
        art: `<svg viewBox="0 0 100 70" class="w-full h-full"><rect width="100" height="70" fill="#1e1b4b"/><path d="M50 8 L68 26 L58 60 H42 L32 26 Z" fill="#fbbf24"/><circle cx="50" cy="28" r="8" fill="#fff"/></svg>`
      },
      {
        id: 'm_cyber_overlord', name: 'Chúa Tể Cơ Giới', type: 'monster', element: 'Thổ', tribe: 'Máy Móc', level: 7, atk: 2800, def: 2500,
        desc: 'Cần hiến tế 2 quái vật. Gây sát thương xuyên giáp khi tấn công quái vật phòng thủ.',
        art: `<svg viewBox="0 0 100 70" class="w-full h-full"><rect width="100" height="70" fill="#0f172a"/><rect x="26" y="12" width="48" height="46" rx="6" fill="#334155" stroke="#38bdf8" stroke-width="2"/><circle cx="40" cy="30" r="4" fill="#ef4444"/><circle cx="60" cy="30" r="4" fill="#ef4444"/><rect x="36" y="42" width="28" height="6" fill="#38bdf8"/></svg>`
      },
      {
        id: 'm_celestial_archon', name: 'Thần Sứ Thiên Giới', type: 'monster', element: 'Quang', tribe: 'Thiên Thần', level: 8, atk: 3000, def: 2600,
        desc: 'Cần hiến tế 2 quái vật. Khi triệu hồi: Hồi 1.000 LP và tiêu diệt 1 bài bất kỳ trên sân địch.',
        art: `<svg viewBox="0 0 100 70" class="w-full h-full"><rect width="100" height="70" fill="#1e1b4b"/><circle cx="50" cy="35" r="22" fill="#f59e0b" opacity="0.35"/><path d="M50 8 L60 32 L85 35 L60 42 L50 64 L40 42 L15 35 L40 32 Z" fill="#fde047"/></svg>`
      },
      {
        id: 'm_chaos_emperor', name: 'Ma Đế Hỗn Mang', type: 'monster', element: 'Ám', tribe: 'Ác Quỷ', level: 8, atk: 3100, def: 2400,
        desc: 'Cần hiến tế 2 quái vật. Khi triệu hồi: Phá hủy toàn bộ Bài Phép/Bẫy úp của đối thủ.',
        art: `<svg viewBox="0 0 100 70" class="w-full h-full"><rect width="100" height="70" fill="#18041c"/><polygon points="50,6 76,58 24,58" fill="#9333ea"/><circle cx="50" cy="38" r="10" fill="#f43f5e"/></svg>`
      },

      // === 4 NEW SPELLS FROM USER PDF ===
      {
        id: 's_freezing_winter', isNew: true, name: 'Mùa Đông Giá Lạnh', type: 'spell', subType: 'Phép Thường',
        desc: 'Giảm -200 ATK và -100 DEF vĩnh viễn của tất cả quái thú trên sân, ngoại trừ quái thú Hệ Băng.',
        art: `<svg viewBox="0 0 100 70" class="w-full h-full"><rect width="100" height="70" fill="#082f49"/><path d="M50 10 V60 M25 35 H75 M32 18 L68 52 M68 18 L32 52" stroke="#7dd3fc" stroke-width="3.5" stroke-linecap="round"/></svg>`
      },
      {
        id: 's_card_exchange', isNew: true, name: 'Hoán Đổi Thẻ Bài', type: 'spell', subType: 'Phép Thường',
        desc: 'Chọn một lá bài trên tay của bản thân, đối thủ cũng chọn 1 lá tương tự để hoán đổi với nhau.',
        art: `<svg viewBox="0 0 100 70" class="w-full h-full"><rect width="100" height="70" fill="#064e3b"/><path d="M25 25 H72 L60 15 M75 45 H28 L40 55" stroke="#34d399" stroke-width="4" fill="none" stroke-linecap="round"/></svg>`
      },
      {
        id: 's_dice_roll', isNew: true, name: 'Tung Xúc Xắc', type: 'spell', subType: 'Phép Nhanh',
        desc: '1 viên xúc xắc hiện lên và tung: nếu số chẵn tăng +200 ATK, nếu số lẻ giảm -100 ATK cho 1 quái thú ngẫu nhiên sân mình.',
        art: `<svg viewBox="0 0 100 70" class="w-full h-full"><rect width="100" height="70" fill="#312e81"/><rect x="30" y="15" width="40" height="40" rx="8" fill="#f8fafc" stroke="#f59e0b" stroke-width="3"/><circle cx="42" cy="27" r="3.5" fill="#0f172a"/><circle cx="58" cy="27" r="3.5" fill="#0f172a"/><circle cx="50" cy="35" r="3.5" fill="#ef4444"/><circle cx="42" cy="43" r="3.5" fill="#0f172a"/><circle cx="58" cy="43" r="3.5" fill="#0f172a"/></svg>`
      },
      {
        id: 's_hypnosis', isNew: true, name: 'Thôi Miên', type: 'spell', subType: 'Phép Nhanh',
        desc: 'Thôi miên 1 quái thú từ 5 sao trở xuống bên địch về phe của bản thân mình.',
        art: `<svg viewBox="0 0 100 70" class="w-full h-full"><rect width="100" height="70" fill="#3b0764"/><circle cx="50" cy="35" r="22" fill="none" stroke="#e879f9" stroke-width="3"/><circle cx="50" cy="35" r="13" fill="none" stroke="#c084fc" stroke-width="3"/><circle cx="50" cy="35" r="5" fill="#f0abfc"/></svg>`
      },

      // === EXISTING SPELLS ===
      {
        id: 's_aether_burst', name: 'Bùng Nổ Nguyên Khí', type: 'spell', subType: 'Phép Thường',
        desc: 'Tăng +600 ATK cho 1 quái vật của bạn trong lượt này.',
        art: `<svg viewBox="0 0 100 70" class="w-full h-full"><rect width="100" height="70" fill="#064e3b"/><circle cx="50" cy="35" r="18" fill="#10b981"/><path d="M50 8 V62 M22 35 H78" stroke="#a7f3d0" stroke-width="4"/></svg>`
      },
      {
        id: 's_lightning_strike', name: 'Thiên Lôi Giáng Thế', type: 'spell', subType: 'Phép Thường',
        desc: 'Phá hủy ngay 1 quái thú dưới 6 sao của đối thủ (ưu tiên ATK cao nhất).',
        art: `<svg viewBox="0 0 100 70" class="w-full h-full"><rect width="100" height="70" fill="#0f172a"/><polygon points="56,6 32,36 48,36 40,64 68,30 52,30" fill="#facc15"/></svg>`
      },
      {
        id: 's_pot_greed', name: 'Chiếc Bình Tham Vọng', type: 'spell', subType: 'Phép Thường',
        desc: 'Rút ngay 2 lá bài từ bộ bài của bạn.',
        art: `<svg viewBox="0 0 100 70" class="w-full h-full"><rect width="100" height="70" fill="#022c22"/><ellipse cx="50" cy="40" rx="18" ry="20" fill="#059669"/><rect x="40" y="14" width="20" height="8" rx="3" fill="#34d399"/></svg>`
      },
      {
        id: 's_healing_spring', name: 'Suối Nguồn Sinh Mệnh', type: 'spell', subType: 'Phép Thường',
        desc: 'Hồi phục ngay 1.200 Điểm Sinh Mệnh (LP) cho bản thân.',
        art: `<svg viewBox="0 0 100 70" class="w-full h-full"><rect width="100" height="70" fill="#064e3b"/><path d="M50 14 C65 32 68 48 50 58 C32 48 35 32 50 14 Z" fill="#34d399"/></svg>`
      },
      {
        id: 's_dark_hole', name: 'Lỗ Đen Hủy Diệt', type: 'spell', subType: 'Phép Thường',
        desc: 'Quét sạch toàn bộ quái vật trên sân của cả hai người chơi!',
        art: `<svg viewBox="0 0 100 70" class="w-full h-full"><rect width="100" height="70" fill="#09090b"/><circle cx="50" cy="35" r="20" fill="#000" stroke="#a855f7" stroke-width="4"/></svg>`
      },
      {
        id: 's_dark_revival', name: 'Hồi Sinh Hắc Ám', type: 'spell', subType: 'Phép Thường',
        desc: 'Triệu hồi đặc biệt quái vật mạnh nhất từ Mộ Bài của bạn lên sân!',
        art: `<svg viewBox="0 0 100 70" class="w-full h-full"><rect width="100" height="70" fill="#1e1b4b"/><path d="M35 55 L50 15 L65 55 Z" fill="#38bdf8"/><circle cx="50" cy="22" r="6" fill="#fef08a"/></svg>`
      },
      {
        id: 's_quick_shield', name: 'Giáp Hộ Mệnh Nhanh', type: 'spell', subType: 'Phép Nhanh',
        desc: 'Tăng +700 DEF (hoặc +500 ATK) cho quái vật của bạn. Có thể kích hoạt khi bị tấn công!',
        art: `<svg viewBox="0 0 100 70" class="w-full h-full"><rect width="100" height="70" fill="#0f2942"/><path d="M50 10 L74 22 V42 C74 54 50 62 50 62 C50 62 26 54 26 42 V22 Z" fill="#38bdf8"/></svg>`
      },
      {
        id: 's_twin_cyclone', name: 'Lốc Xoáy Song Sinh', type: 'spell', subType: 'Phép Nhanh',
        desc: 'Phá hủy 1 bài Phép/Bẫy úp hoặc Bài Sân Đấu trên sân đối thủ.',
        art: `<svg viewBox="0 0 100 70" class="w-full h-full"><rect width="100" height="70" fill="#042f2e"/><path d="M25 20 Q50 10 75 20 Q40 35 70 45 Q35 55 55 62" stroke="#2dd4bf" stroke-width="4" fill="none"/></svg>`
      },
      {
        id: 's_field_lava', name: 'Đấu Trường Dung Nham', type: 'spell', subType: 'Bài Sân Đấu',
        desc: 'Sân Đấu: Quái vật Hệ Hỏa tăng +400 ATK. Cuối mỗi lượt, mỗi bên chịu 300 sát thương lửa.',
        art: `<svg viewBox="0 0 100 70" class="w-full h-full"><rect width="100" height="70" fill="#450a0a"/><polygon points="20,62 50,18 80,62" fill="#ea580c"/><circle cx="50" cy="18" r="8" fill="#facc15"/></svg>`
      },
      {
        id: 's_field_sanctuary', name: 'Đền Thờ Cổ Đại', type: 'spell', subType: 'Bài Sân Đấu',
        desc: 'Sân Đấu: Mỗi lần có quái vật bị phá hủy, chủ sở hữu của nó được rút 1 lá bài.',
        art: `<svg viewBox="0 0 100 70" class="w-full h-full"><rect width="100" height="70" fill="#1e1b4b"/><polygon points="50,10 80,26 20,26" fill="#c7d2fe"/><rect x="28" y="26" width="8" height="30" fill="#818cf8"/><rect x="64" y="26" width="8" height="30" fill="#818cf8"/></svg>`
      },

      // === 1 NEW TRAP FROM USER PDF ===
      {
        id: 't_scale_power', isNew: true, name: 'Cán Cân Quyền Lực', type: 'trap', subType: 'Bẫy Thường',
        desc: 'Khi đối thủ có trên 2 quái thú (từ 3 trở lên) mà sân của mình chỉ có 1 quái thú, lập tức tăng +350 ATK vĩnh viễn cho quái thú ấy!',
        art: `<svg viewBox="0 0 100 70" class="w-full h-full"><rect width="100" height="70" fill="#4a044e"/><line x1="50" y1="14" x2="50" y2="58" stroke="#facc15" stroke-width="4"/><line x1="22" y1="26" x2="78" y2="26" stroke="#f472b6" stroke-width="3"/><polygon points="22,26 14,42 30,42" fill="#fbcfe8"/><polygon points="78,26 70,42 86,42" fill="#fbcfe8"/></svg>`
      },

      // === EXISTING TRAPS ===
      {
        id: 't_mirror_force', name: 'Gương Phản Chiếu', type: 'trap', subType: 'Bẫy Thường',
        desc: 'Khi đối thủ tuyên bố tấn công: Phá hủy toàn bộ quái vật đang ở thế Tấn Công của đối thủ!',
        art: `<svg viewBox="0 0 100 70" class="w-full h-full"><rect width="100" height="70" fill="#500724"/><ellipse cx="50" cy="35" rx="22" ry="26" fill="#f472b6" stroke="#fbcfe8" stroke-width="3"/></svg>`
      },
      {
        id: 't_trap_hole', name: 'Cạm Bẫy Hố Đen', type: 'trap', subType: 'Bẫy Thường',
        desc: 'Khi đối thủ triệu hồi quái vật có ATK ≥ 1500: Phá hủy ngay lập tức quái vật đó!',
        art: `<svg viewBox="0 0 100 70" class="w-full h-full"><rect width="100" height="70" fill="#1f091d"/><ellipse cx="50" cy="44" rx="28" ry="14" fill="#000" stroke="#ec4899" stroke-width="3"/></svg>`
      },
      {
        id: 't_aether_barrier', name: 'Khiên Năng Lượng', type: 'trap', subType: 'Bẫy Phản Đòn',
        desc: 'Khi bị tấn công: Vô hiệu hóa đòn đánh đó và hồi 800 LP cho bản thân.',
        art: `<svg viewBox="0 0 100 70" class="w-full h-full"><rect width="100" height="70" fill="#3b0764"/><circle cx="50" cy="35" r="22" fill="none" stroke="#e879f9" stroke-width="5"/></svg>`
      },
      {
        id: 't_royal_decree', name: 'Lệnh Cấm Tuyệt Đối', type: 'trap', subType: 'Bẫy Phản Đòn',
        desc: 'Khi đối thủ kích hoạt Bài Phép: Vô hiệu hóa và phá hủy lá Phép đó!',
        art: `<svg viewBox="0 0 100 70" class="w-full h-full"><rect width="100" height="70" fill="#4c0519"/><rect x="30" y="14" width="40" height="42" rx="4" fill="#be123c" stroke="#fda4af" stroke-width="2"/><line x1="36" y1="22" x2="64" y2="48" stroke="#fff" stroke-width="4"/></svg>`
      }
    ];

    const RULE_SHIFTS = [
      { id: 'toll', name: 'Máu Triệu Hồi', desc: 'Mỗi lần triệu hồi quái thú, chủ sở hữu mất 500 LP.' },
      { id: 'swap3', name: 'Đổi Bài Liên Hoàn', desc: 'Mỗi lượt rút 3 lá; cứ 2 lượt hai bên đổi bài trên tay cho nhau.' },
      { id: 'reverse', name: 'Đảo Ngược', desc: 'ATK và DEF của mọi quái thú đổi chỗ cho nhau.' },
      { id: 'random', name: 'Bộ Bài Ngẫu Nhiên', desc: 'Cả hai dùng bộ bài 40 lá trộn ngẫu nhiên.' },
      { id: 'chaos', name: 'Hỗn Mang', desc: 'Mỗi lượt đổi sang 1 chế độ khác trong 4 chế độ trên.' }
    ];
    const isRule = (id, state = gameState) => state?.ruleShift?.id === id;

    function rollChaos(state) {
      const pool = RULE_SHIFTS.slice(0, 4).filter(r => r.id !== state.ruleShift.id);
      const r = pool[Math.floor(Math.random() * pool.length)];
      state.ruleShift = { ...r, chaos: true, name: `Hỗn Mang: ${r.name}`, desc: r.id === 'random' ? 'Bài trên tay người đến lượt được thay ngẫu nhiên.' : r.desc };
    }

    function randomDeckIds() {
      const pool = CARD_DB.flatMap(c => [c.id, c.id, c.id]);
      return Array.from({ length: 40 }, () => pool.splice(Math.floor(Math.random() * pool.length), 1)[0]);
    }

    // Bộ bài của AI theo cấp độ
    function fillDeck(groups) {
      const count = {}, ids = [];
      for (const [id, n] of groups) {
        for (let i = 0; i < n && ids.length < 40 && (count[id] || 0) < 3; i++) { ids.push(id); count[id] = (count[id] || 0) + 1; }
      }
      for (const id of DEFAULT_DECK_40) if (ids.length < 40) ids.push(id);
      return ids;
    }
    const three = list => list.split(' ').map(id => [id, 3]);
    const HARD_DECKS = [
      // Tấn công nhanh
      'm_demon_hound m_shadow_blade m_mech_striker m_twin_blade m_spark_fox m_aether_mage s_aether_burst s_lightning_strike s_pot_greed s_quick_shield t_mirror_force t_aether_barrier m_inferno_dragon s_field_lava',
      // Khống chế
      's_lightning_strike s_dark_hole s_hypnosis t_mirror_force t_trap_hole t_royal_decree t_aether_barrier m_iron_guardian m_crystal_fairy m_necro_priest s_pot_greed m_inferno_dragon m_abyss_leviathan m_paladin_light',
      // Quái lớn
      'm_crystal_fairy m_iron_guardian m_mech_striker m_valkyrie_knight m_inferno_dragon m_paladin_light m_cyber_overlord m_chaos_emperor s_dark_revival s_lightning_strike s_pot_greed s_healing_spring t_mirror_force m_spark_fox'
    ];

    // Siêu Khó: đọc bộ bài người chơi để chọn bài khắc chế
    function counterDeck(playerIds) {
      const cards = playerIds.map(cloneCard);
      const num = f => cards.filter(f).length;
      const counters = [
        [num(c => c.type === 'trap'), 'm_wind_falcon m_chaos_emperor s_twin_cyclone'],
        [num(c => c.type === 'spell'), 't_royal_decree'],
        [num(c => c.type === 'monster' && c.atk >= 1500), 't_trap_hole t_mirror_force'],
        [num(c => c.type === 'monster' && c.level <= 5), 's_hypnosis s_dark_hole']
      ].sort((a, b) => b[0] - a[0]);
      return fillDeck([
        ...three('m_demon_hound m_shadow_blade s_lightning_strike s_pot_greed t_mirror_force'),
        ['m_mech_striker', 2], ['m_iron_guardian', 2], ['m_inferno_dragon', 2], ['m_paladin_light', 2], ['m_valkyrie_knight', 2],
        ...counters.slice(0, 3).flatMap(([, ids]) => three(ids)),
        ...three('t_aether_barrier m_spark_fox m_abyss_leviathan m_aether_mage')
      ]);
    }

    function aiDeck(level, playerIds) {
      if (level === 'expert') {
        const deck = build40CardDeck(counterDeck(playerIds));
        return deck;
      }
      if (level === 'hard') return build40CardDeck(fillDeck(three(HARD_DECKS[Math.floor(Math.random() * HARD_DECKS.length)])));
      return build40CardDeck(DEFAULT_DECK_40);
    }

    function openPicker(title, items) {
      showInfoModal(title, '', items.map(([label, js]) => `<button onclick="${js}" class="w-full px-3.5 py-3 rounded-xl bg-slate-800 border border-slate-600 text-white text-sm font-bold text-left">${label}</button>`).join('') +
        `<button onclick="closeModal('modal-info')" class="w-full px-3.5 py-2 rounded-xl text-slate-400 text-xs">Hủy</button>`);
    }
    window.pickRule = function() {
      openPicker('Chọn Chế Độ Biến Dị', RULE_SHIFTS.map(r => [`${r.name}<br><span class="text-xs font-normal text-slate-400">${r.desc}</span>`, `pickDifficulty('ruleshift:${r.id}')`]));
    };
    window.pickDifficulty = function(mode) {
      openPicker('Chọn Độ Khó AI', [['🙂 Bình Thường • bộ bài mặc định', 'normal'], ['😤 Khó • AI tự chọn bộ bài mỗi trận', 'hard'], ['👹 Siêu Khó • AI biết và khắc chế bài của bạn', 'expert']]
        .map(([label, v]) => [label, `closeModal('modal-info'); setAiLevel('${v}'); startDuel('${mode}')`]));
    };

    // ==================== DECK BUILDER (40 CARDS) ====================
    let editingDeck = [...DEFAULT_DECK_40];
    let currentDeckPoolFilter = 'all';

    window.openDeckBuilder = function() {
      editingDeck = [...playerProfile.customDeck];
      showScreen('deckbuilder');
      renderDeckBuilder();
    };

    window.filterDeckPool = function(filter) {
      currentDeckPoolFilter = filter;
      renderDeckBuilder();
    };

    function renderDeckBuilder() {
      const poolGrid = document.getElementById('deck-pool-grid');
      const selList = document.getElementById('deck-selected-list');
      const countEl = document.getElementById('deck-current-count');
      const counterPill = document.getElementById('deck-counter-pill');
      const summaryEl = document.getElementById('deck-stats-summary');

      countEl.textContent = editingDeck.length;
      if (editingDeck.length === 40) {
        counterPill.className = 'px-3.5 py-2 rounded-xl bg-emerald-950 border border-emerald-500 text-emerald-300 font-black text-sm';
      } else {
        counterPill.className = 'px-3.5 py-2 rounded-xl bg-rose-950 border border-rose-500 text-rose-300 font-black text-sm animate-pulse';
      }

      // Count card frequencies
      const counts = {};
      let monCount = 0, spellCount = 0, trapCount = 0;
      editingDeck.forEach(id => {
        counts[id] = (counts[id] || 0) + 1;
        const c = CARD_DB.find(x => x.id === id);
        if (c) {
          if (c.type === 'monster') monCount++;
          else if (c.type === 'spell') spellCount++;
          else trapCount++;
        }
      });
      summaryEl.textContent = `Quái: ${monCount} • Phép: ${spellCount} • Bẫy: ${trapCount}`;

      // Render Pool
      poolGrid.innerHTML = '';
      const filtered = CARD_DB.filter(c => {
        if (currentDeckPoolFilter === 'all') return true;
        if (currentDeckPoolFilter === 'new') return c.isNew;
        return c.type === currentDeckPoolFilter;
      });

      filtered.forEach(c => {
        const inDeckCount = counts[c.id] || 0;
        const el = document.createElement('div');
        el.className = `cursor-pointer rounded-xl p-2 border-2 ${getCardFrameClass(c)} flex flex-col justify-between gap-1 hover:scale-[1.02] transition relative`;
        el.onclick = () => addCardToEditingDeck(c.id);
        el.innerHTML = `
          <div class="flex items-center justify-between gap-1">
            <span class="font-bold text-[10px] text-white truncate">${c.name}</span>
            <span class="px-1.5 py-0.5 rounded bg-black/70 text-[10px] font-black ${inDeckCount >= 3 ? 'text-rose-400' : 'text-amber-300'}">${inDeckCount}/3</span>
          </div>
          ${c.isNew ? `<span class="text-[8px] font-black text-sky-200 bg-sky-900/90 px-1 rounded w-fit">✨ MỚI</span>` : ''}
          <div class="h-11 rounded overflow-hidden border border-black/40">${c.art}</div>
          <p class="text-[9px] text-slate-100 line-clamp-2 leading-tight">${c.desc}</p>
          <div class="flex items-center justify-between text-[9px] font-extrabold bg-black/45 px-1.5 py-0.5 rounded">
            ${c.type === 'monster' ? `<span class="text-amber-200">⭐${c.level} ${c.element}</span><span class="text-white">${c.atk}/${c.def}</span>` : `<span class="text-emerald-200">${c.subType}</span>`}
          </div>
        `;
        poolGrid.appendChild(el);
      });

      // Render Selected Deck
      selList.innerHTML = '';
      const sortedIds = [...editingDeck].sort();
      sortedIds.forEach((id, idx) => {
        const c = CARD_DB.find(x => x.id === id);
        if (!c) return;
        const item = document.createElement('div');
        item.className = `cursor-pointer p-2 rounded-xl border ${getCardFrameClass(c)} flex flex-col justify-between gap-1 hover:opacity-85 transition`;
        item.title = 'Nhấn để bỏ lá bài này khỏi bộ bài';
        item.onclick = () => removeCardFromEditingDeck(id);
        item.innerHTML = `
          <div class="flex items-center justify-between gap-1">
            <span class="text-[10px] font-bold text-white truncate">${c.name}</span>
            <span class="text-[10px] font-black text-rose-200 bg-black/50 px-1 rounded">✕</span>
          </div>
          <div class="text-[9px] text-slate-200 font-semibold">
            ${c.type === 'monster' ? `⭐${c.level} • ${c.atk}/${c.def}` : c.subType}
          </div>
        `;
        selList.appendChild(item);
      });
    }

    function addCardToEditingDeck(cardId) {
      if (editingDeck.length >= 40) {
        showInfoModal('Bộ Bài Đã Đủ 40 Lá', 'Bạn đã chọn đủ 40 lá bài. Hãy nhấn vào một lá bên phải để bớt ra nếu muốn thay đổi.');
        return;
      }
      const currentCopies = editingDeck.filter(id => id === cardId).length;
      if (currentCopies >= 3) {
        showInfoModal('Giới Hạn Bản Sao', 'Mỗi loại thẻ bài chỉ được phép tối đa 3 bản sao trong bộ bài 40 lá.');
        return;
      }
      editingDeck.push(cardId);
      playSfx('draw');
      renderDeckBuilder();
    }

    function removeCardFromEditingDeck(cardId) {
      const idx = editingDeck.indexOf(cardId);
      if (idx !== -1) {
        editingDeck.splice(idx, 1);
        renderDeckBuilder();
      }
    }

    window.clearDeckSelection = function() {
      editingDeck = [];
      renderDeckBuilder();
    };

    window.autoFillDeck40 = function() {
      const pool = [...CARD_DB].sort(() => Math.random() - 0.5);
      for (const c of pool) {
        while (editingDeck.length < 40 && editingDeck.filter(id => id === c.id).length < 3) {
          editingDeck.push(c.id);
        }
        if (editingDeck.length >= 40) break;
      }
      playSfx('buff');
      renderDeckBuilder();
    };

    window.saveCustomDeck = async function() {
      if (editingDeck.length !== 40) {
        showInfoModal('Chưa Đủ 40 Lá Bài', `Bộ bài hiện tại của bạn đang có <b>${editingDeck.length}/40</b> lá. Mỗi trận đấu yêu cầu đúng 40 lá bài!`);
        return;
      }
      playerProfile.customDeck = [...editingDeck];
      applyProfileUI();
      playSfx('coin');
      await saveProfileToCloud();
      showInfoModal('Đã Lưu Bộ Bài 40 Lá', 'Bộ bài 40 lá mới của bạn đã được lưu thành công và sẽ áp dụng cho mọi trận đấu!');
    };

    // ==================== GAME ENGINE STATE ====================
    let gameState = null;
    let currentMode = 'standard';
    let currentPuzzleIdx = 0;
    let pendingChainCallback = null;
    let turnTimerInterval = null;
    let turnSecondsLeft = 40;

    function cloneCard(cardId) {
      const base = CARD_DB.find(c => c.id === cardId) || CARD_DB[0];
      return JSON.parse(JSON.stringify(base));
    }

    function build40CardDeck(deckIds) {
      const ids = (Array.isArray(deckIds) && deckIds.length === 40) ? deckIds : DEFAULT_DECK_40;
      const deck = ids.map(id => cloneCard(id));
      for (let i = deck.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [deck[i], deck[j]] = [deck[j], deck[i]];
      }
      return deck;
    }

    function createInitialState(mode, onlineOpts = null) {
      const ruleShift = mode.startsWith('ruleshift')
        ? { ...(RULE_SHIFTS.find(r => r.id === mode.split(':')[1]) || RULE_SHIFTS[4]) }
        : null;
      const startLP = 10000;
      const random = ruleShift?.id === 'random';

      const myDeck = build40CardDeck(random ? randomDeckIds() : playerProfile.customDeck);
      const oppDeck = random ? build40CardDeck(randomDeckIds())
        : onlineOpts ? build40CardDeck(onlineOpts.oppDeck)
        : aiDeck(getAiLevel(), playerProfile.customDeck);

      const state = {
        mode,
        isOnline: !!onlineOpts,
        turn: 1,
        activeSide: 'me',
        phase: 'MAIN',
        ruleShift,
        fieldSpell: null,
        selectedAttackerIdx: null,
        over: false,
        me: {
          name: playerProfile.name,
          avatar: playerProfile.avatar,
          badge: playerProfile.equippedBadge,
          lp: startLP,
          normalSummoned: false,
          frozenTurns: 0,
          deck: myDeck,
          hand: [],
          monsters: [null, null, null, null, null],
          st: [null, null, null, null, null],
          grave: []
        },
        opp: {
          name: onlineOpts ? onlineOpts.oppName : `AI ${AI_NAMES[getAiLevel()]}`,
          avatar: onlineOpts ? onlineOpts.oppAvatar : '🤖',
          badge: onlineOpts ? (onlineOpts.oppBadge || null) : null,
          lp: startLP,
          normalSummoned: false,
          frozenTurns: 0,
          deck: oppDeck,
          hand: [],
          monsters: [null, null, null, null, null],
          st: [null, null, null, null, null],
          grave: []
        }
      };

      for (let i = 0; i < 4; i++) {
        drawCard(state, 'me', false, false);
        drawCard(state, 'opp', false, false);
      }
      if (ruleShift?.id === 'chaos') rollChaos(state);
      return state;
    }

    // ==================== TURN TIMER (40 SECONDS) ====================
    function startTurnTimer() {
      stopTurnTimer();
      turnSecondsLeft = 40;
      updateTimerDisplay();

      turnTimerInterval = setInterval(() => {
        if (!gameState || gameState.over) {
          stopTurnTimer();
          return;
        }
        turnSecondsLeft--;
        updateTimerDisplay();

        if (turnSecondsLeft <= 10 && turnSecondsLeft > 0 && isMyTurn()) {
          playSfx('tick');
        }

        if (turnSecondsLeft <= 0) {
          stopTurnTimer();
          if (isMyTurn()) {
            showBanner('⏰ HẾT 40 GIÂY! TỰ ĐỘNG KẾT LƯỢT', 'red');
            endPlayerTurn();
          }
        }
      }, 1000);
    }

    function stopTurnTimer() {
      if (turnTimerInterval) {
        clearInterval(turnTimerInterval);
        turnTimerInterval = null;
      }
    }

    function updateTimerDisplay() {
      const pill = document.getElementById('timer-pill');
      const txt = document.getElementById('turn-timer-text');
      if (!pill || !txt) return;
      txt.textContent = `${Math.max(0, turnSecondsLeft)}s`;

      if (turnSecondsLeft > 15) {
        pill.className = 'px-3 py-0.5 rounded-full bg-emerald-950 border border-emerald-400 text-emerald-300 text-xs font-black flex items-center gap-1 shadow';
      } else if (turnSecondsLeft > 10) {
        pill.className = 'px-3 py-0.5 rounded-full bg-amber-950 border border-amber-400 text-amber-300 text-xs font-black flex items-center gap-1 shadow';
      } else {
        pill.className = 'px-3 py-0.5 rounded-full bg-rose-950 border border-rose-500 text-rose-300 text-xs font-black flex items-center gap-1 shadow animate-pulse';
      }
    }

    function isMyTurn() {
      return gameState && gameState.activeSide === 'me' && !gameState.over;
    }

    // ==================== VISUAL BANNERS & FLOATING DAMAGE ====================
    function showBanner(text, colorType = 'gold') {
      const container = document.getElementById('center-banner-container');
      const colors = {
        gold: 'from-amber-500/95 to-orange-600/95 border-amber-200 text-slate-950',
        red: 'from-rose-600/95 to-red-700/95 border-rose-200 text-white',
        cyan: 'from-cyan-500/95 to-blue-600/95 border-cyan-200 text-slate-950',
        purple: 'from-purple-600/95 to-pink-600/95 border-pink-200 text-white'
      };
      const el = document.createElement('div');
      el.className = `action-banner-anim px-6 py-3 rounded-2xl bg-gradient-to-r ${colors[colorType] || colors.gold} border-2 font-epic font-black text-base sm:text-xl tracking-wider shadow-2xl text-center`;
      el.textContent = text;
      container.innerHTML = '';
      container.appendChild(el);
      setTimeout(() => { if (el.parentNode) el.remove(); }, 1650);
    }

    function showFloatingDamage(side, amount, isHeal = false) {
      const targetEl = document.getElementById(side === 'me' ? 'my-panel' : 'opp-panel');
      if (!targetEl) return;
      const rect = targetEl.getBoundingClientRect();
      const badge = document.createElement('div');
      badge.className = `floating-dmg fixed z-50 font-black text-xl sm:text-2xl drop-shadow-[0_2px_8px_rgba(0,0,0,0.9)] ${isHeal ? 'text-emerald-400' : 'text-rose-500'}`;
      badge.style.left = `${rect.left + rect.width / 2 - 30}px`;
      badge.style.top = `${rect.top}px`;
      badge.textContent = `${isHeal ? '+' : '-'}${amount}`;
      document.body.appendChild(badge);
      setTimeout(() => badge.remove(), 1250);
    }

    function triggerTrapDramaticEffect() {
      const duelScreen = document.getElementById('screen-duel');
      if (duelScreen) {
        duelScreen.classList.remove('shake-effect');
        void duelScreen.offsetWidth;
        duelScreen.classList.add('shake-effect');
      }
      playSfx('trap');
    }

    // ==================== CORE MECHANICS ====================
    function drawCard(state, side, withSound = true, animateDraw = true) {
      const p = state[side];
      if (!p.deck.length && p.grave.length && (state.ruleShift?.id === 'swap3' || state.ruleShift?.chaos)) {
        p.deck = p.grave.splice(0).map(c => cloneCard(c.id)).sort(() => Math.random() - 0.5);
      }
      if (p.deck.length === 0) {
        endGame(side === 'me' ? 'opp' : 'me', `${side === 'me' ? 'Bạn' : p.name} đã cạn kiệt bộ bài 40 lá!`);
        return null;
      }
      if (p.hand.length >= 8) {
        p.grave.push(p.deck.pop());
        return null;
      }
      const card = p.deck.pop();
      if (animateDraw && side === 'me') card._justDrawn = true;
      p.hand.push(card);
      if (withSound && side === 'me') playSfx('draw');
      return card;
    }

    function getEffectiveAtk(monster, side) {
      if (!monster) return 0;
      let atk = (isRule('reverse') ? monster.def : monster.atk) + (monster.tempAtk || 0);
      if (!gameState) return Math.max(0, atk);
      if (gameState.fieldSpell && gameState.fieldSpell.id === 's_field_lava' && monster.element === 'Hỏa') atk += 400;

      // Vị Vua Bất Tử: +200 ATK for each Đầy Tớ Nhà Vua on the owner's field
      if (monster.id === 'm_immortal_king') {
        const servants = gameState[side].monsters.filter(m => m && m.id === 'm_royal_servant').length;
        atk += servants * 200;
      }
      return Math.max(0, atk);
    }

    function getEffectiveDef(monster) {
      if (!monster) return 0;
      let def = (isRule('reverse') ? monster.atk : monster.def) + (monster.tempDef || 0);
      if (!gameState) return Math.max(0, def);
      return Math.max(0, def);
    }

    function dealDamage(side, amount) {
      if (amount <= 0 || gameState.over) return;
      gameState[side].lp = Math.max(0, gameState[side].lp - amount);
      playSfx('damage');
      showFloatingDamage(side, amount, false);
      if (side === 'me') updateCriticalAlertState(gameState.me.lp);
      if (gameState[side].lp <= 0) {
        endGame(side === 'me' ? 'opp' : 'me', `${side === 'me' ? 'Điểm Sinh Mệnh của bạn' : gameState.opp.name} đã giảm về 0!`);
      }
    }

    function healLP(side, amount) {
      if (amount <= 0 || gameState.over) return;
      gameState[side].lp += amount;
      playSfx('buff');
      showFloatingDamage(side, amount, true);
      if (side === 'me') updateCriticalAlertState(gameState.me.lp);
    }

    function spellProof(m) { return m.id === 'm_iron_guardian' && m.pos === 'DEF'; }
    function canBolt(m) { return !!m && m.level < 6 && !spellProof(m); }

    function destroyMonster(side, zoneIdx) {
      const m = gameState[side].monsters[zoneIdx];
      if (!m) return;
      gameState[side].grave.push(m);
      gameState[side].monsters[zoneIdx] = null;

      if (m.id === 'm_crystal_fairy') {
        drawCard(gameState, side, true);
      }
      if (gameState.fieldSpell && gameState.fieldSpell.id === 's_field_sanctuary') {
        drawCard(gameState, side, true);
      }
    }

    // ==================== ONLINE PVP SYNC ====================
    window.openOnlineLobby = async function() {
      if (!firebaseReady || !db) {
        showInfoModal('Chưa Kết Nối Máy Chủ', 'Chế độ Online PvP cần kết nối Firebase.');
        return;
      }
      await ensureBackgroundAuth();
      showScreen('online');
      subscribeOpenRooms();
    };

    function generateRoomCode() {
      const chars = 'ABCDEFGHJKLMNPQRSTUVWXYZ23456789';
      let code = 'AE-';
      for (let i = 0; i < 4; i++) code += chars[Math.floor(Math.random() * chars.length)];
      return code;
    }

    function serializePerspectiveForOpponent(state) {
      const clone = JSON.parse(JSON.stringify(state));
      return {
        mode: clone.mode,
        turn: clone.turn,
        activeSide: clone.activeSide === 'me' ? 'opp' : 'me',
        phase: clone.phase,
        ruleShift: clone.ruleShift,
        fieldSpell: clone.fieldSpell,
        over: clone.over,
        winner: clone.winner === 'me' ? 'opp' : 'me',
        me: clone.opp,
        opp: clone.me
      };
    }

    function deserializeOpponentUpdate(remoteState) {
      return {
        mode: remoteState.mode,
        isOnline: true,
        turn: remoteState.turn,
        activeSide: remoteState.activeSide === 'me' ? 'opp' : 'me',
        phase: remoteState.phase,
        ruleShift: remoteState.ruleShift,
        fieldSpell: remoteState.fieldSpell,
        selectedAttackerIdx: null,
        over: remoteState.over,
        winner: remoteState.winner === 'me' ? 'opp' : 'me',
        me: remoteState.opp,
        opp: remoteState.me
      };
    }

    async function syncOnlineState(bannerText = null, bannerColor = 'gold') {
      if (!gameState || !gameState.isOnline || !currentRoomId || !db) return;
      lastSyncedSeq++;
      const roomRef = doc(db, 'gameRooms', currentRoomId);
      const payload = myRole === 'host'
        ? JSON.parse(JSON.stringify(gameState))
        : serializePerspectiveForOpponent(gameState);

      try {
        await updateDoc(roomRef, {
          ...(gameState.over ? { status: 'finished' } : {}),
          stateData: JSON.stringify(payload, (k, v) => k === 'avatar' || k === '_justDrawn' ? undefined : v),
          seq: lastSyncedSeq,
          lastBanner: bannerText ? { text: bannerText, color: bannerColor, seq: lastSyncedSeq } : null,
          updatedAt: Date.now()
        });
      } catch (e) {
        console.error("Sync error:", e);
      }
    }

    window.createOnlineRoom = async function() {
      if (!db) return;
      const ok = await ensureBackgroundAuth();
      if (!ok) return;
      const mode = document.getElementById('create-room-mode').value;
      const code = generateRoomCode();
      gameState = null;
      stopTurnTimer();
      currentRoomId = code;
      myRole = 'host';
      lastSyncedSeq = 0;

      const roomRef = doc(db, 'gameRooms', code);
      await setDoc(roomRef, {
        code,
        status: 'waiting',
        mode,
        hostUid: auth.currentUser.uid,
        guestUid: null,
        hostId: currentAccountKey,
        hostName: playerProfile.name,
        hostAvatar: playerProfile.avatar,
        hostBadge: playerProfile.equippedBadge || null,
        guestId: null,
        guestName: null,
        guestAvatar: null,
        guestBadge: null,
        stateData: null,
        seq: 0,
        createdAt: Date.now()
      });

      document.getElementById('created-room-code').textContent = code;
      document.getElementById('waiting-room-box').classList.remove('hidden');
      listenToRoom(code);
    };

    window.copyRoomCode = function() {
      const code = document.getElementById('created-room-code').textContent;
      const tmp = document.createElement('textarea');
      tmp.value = code;
      document.body.appendChild(tmp);
      tmp.select();
      document.execCommand('copy');
      document.body.removeChild(tmp);
      showInfoModal('Đã Sao Chép Mã Phòng', `Mã phòng <b class="text-amber-300 font-mono">${code}</b> đã được chép vào bộ nhớ tạm!`);
    };

    window.cancelCreatedRoom = async function() {
      if (roomUnsubscribe) { roomUnsubscribe(); roomUnsubscribe = null; }
      if (currentRoomId && db) {
        try { await deleteDoc(doc(db, 'gameRooms', currentRoomId)); } catch (e) {}
      }
      currentRoomId = null;
      document.getElementById('waiting-room-box').classList.add('hidden');
    };

    function subscribeOpenRooms() {
      if (!db) return;
      if (lobbyUnsubscribe) lobbyUnsubscribe();
      const roomsCol = collection(db, 'gameRooms');
      lobbyUnsubscribe = onSnapshot(query(roomsCol, where('status', '==', 'waiting')), (snap) => {
        const listEl = document.getElementById('open-rooms-list');
        if (!listEl) return;
        const waitingRooms = [];
        snap.forEach(d => {
          const data = d.data();
          if (data.status === 'waiting' && data.hostUid !== auth.currentUser?.uid) {
            waitingRooms.push(data);
          }
        });

        if (waitingRooms.length === 0) {
          listEl.innerHTML = `<div class="text-xs text-slate-500 text-center py-6 bg-slate-950/60 rounded-xl border border-slate-800">Chưa có phòng nào đang mở. Hãy nhấn "Tạo Phòng & Lấy Mã"!</div>`;
          return;
        }

        listEl.innerHTML = '';
        waitingRooms.forEach(raw => {
          const r = { ...raw };
          ['code', 'mode', 'hostName', 'hostAvatar', 'hostBadge'].forEach(k => { if (typeof r[k] === 'string' && !r[k].startsWith('data:')) r[k] = escapeHtml(r[k]); });
          const item = document.createElement('div');
          item.className = 'flex items-center justify-between p-3 rounded-xl bg-slate-950 border border-slate-800 hover:border-emerald-400 transition';
          item.innerHTML = `
            <div class="flex items-center gap-2.5">
              <span class="text-xl">${String(r.hostAvatar || '').startsWith('data:') ? '🖼️' : (r.hostAvatar || '🐉')}</span>
              <div>
                <div class="text-xs font-bold text-white flex items-center gap-1.5 flex-wrap">
                  <span>${r.hostName}</span>
                  ${getBadgeHtml(r.hostBadge)}
                  <span class="font-mono text-amber-300">[${r.code}]</span>
                </div>
                <div class="text-[10px] text-slate-400">${String(r.mode).startsWith('ruleshift') ? '🎲 Luật Biến Dị' : '⚔️ Đấu Chuẩn (40 Lá)'}</div>
              </div>
            </div>
            <button onclick="joinOnlineRoom('${r.code}')" class="px-3.5 py-1.5 rounded-lg bg-emerald-500 hover:bg-emerald-400 text-slate-950 font-extrabold text-xs">
              Tham Gia
            </button>
          `;
          listEl.appendChild(item);
        });
      }, (err) => console.error("Lobby snapshot error:", err));
    }

    window.joinRoomByCode = function() {
      const code = document.getElementById('join-room-input').value.trim().toUpperCase();
      if (!code) return;
      joinOnlineRoom(code);
    };

    window.joinOnlineRoom = async function(code) {
      if (!db) return;
      if (playerProfile.customDeck.length !== 40) {
        showInfoModal('Bộ Bài Chưa Đủ 40 Lá', 'Vui lòng hoàn thiện bộ bài 40 lá trước khi vào phòng.');
        return;
      }
      const ok = await ensureBackgroundAuth();
      if (!ok) return;
      const roomRef = doc(db, 'gameRooms', code);
      const snap = await getDoc(roomRef);
      if (!snap.exists()) {
        showInfoModal('Không Tìm Thấy Phòng', `Mã phòng <b>${code}</b> không tồn tại hoặc đã đóng.`);
        return;
      }
      const data = snap.data();
      if (data.status !== 'waiting') {
        showInfoModal('Phòng Đã Đầy', 'Phòng này đã bắt đầu trận đấu.');
        return;
      }

      gameState = null;
      stopTurnTimer();
      currentRoomId = code;
      myRole = 'guest';
      lastSyncedSeq = 0;

      await updateDoc(roomRef, {
        status: 'playing',
        guestUid: auth.currentUser.uid,
        guestId: currentAccountKey,
        guestDeck: playerProfile.customDeck,
        guestName: playerProfile.name,
        guestAvatar: playerProfile.avatar,
        guestBadge: playerProfile.equippedBadge || null
      });

      listenToRoom(code);
    };

    function listenToRoom(code) {
      if (roomUnsubscribe) roomUnsubscribe();
      const roomRef = doc(db, 'gameRooms', code);

      roomUnsubscribe = onSnapshot(roomRef, async (snap) => {
        if (!snap.exists()) return;
        const data = snap.data();

        if (myRole === 'host' && data.status === 'playing' && !data.stateData) {
          document.getElementById('waiting-room-box').classList.add('hidden');
          if (lobbyUnsubscribe) { lobbyUnsubscribe(); lobbyUnsubscribe = null; }
          currentMode = data.mode || 'standard';
          gameState = createInitialState(currentMode, {
            oppName: data.guestName || 'Đối Thủ',
            oppAvatar: data.guestAvatar || '⚔️',
            oppBadge: data.guestBadge || null,
            oppDeck: data.guestDeck
          });
          showScreen('duel');
          updateUI();
          startTurnTimer();
          showBanner('⚔️ TRẬN ĐẤU ONLINE BẮT ĐẦU!', 'gold');
          await syncOnlineState();
          return;
        }

        if (data.stateData && data.seq > lastSyncedSeq) {
          lastSyncedSeq = data.seq;
          const parsed = JSON.parse(data.stateData);
          const incomingState = myRole === 'host' ? parsed : deserializeOpponentUpdate(parsed);

          const oldState = gameState?.isOnline ? gameState : null;
          incomingState.isOnline = true; // dữ liệu do khách gửi không kèm cờ này
          incomingState.selectedAttackerIdx = null;
          incomingState.me.avatar = playerProfile.avatar;
          incomingState.opp.avatar = (myRole === 'host' ? data.guestAvatar : data.hostAvatar) || '⚔️';
          if (!oldState) {
            if (lobbyUnsubscribe) { lobbyUnsubscribe(); lobbyUnsubscribe = null; }
            currentMode = incomingState.mode || 'standard';
            gameState = incomingState;
            showScreen('duel');
            showBanner('⚔️ ĐÃ VÀO TRẬN ĐẤU ONLINE!', 'gold');
          } else {
            gameState = incomingState;
          }

          if (data.lastBanner && data.lastBanner.seq === data.seq) {
            showBanner(data.lastBanner.text, data.lastBanner.color);
          }

          updateUI();
          updateCriticalAlertState(gameState.me.lp);
          if (isMyTurn() && !gameState.over) {
            // chỉ đặt lại đồng hồ khi sang lượt mới
            if (!turnTimerInterval || oldState?.turn !== gameState.turn) startTurnTimer();
          } else {
            stopTurnTimer();
          }

          if (gameState.over) {
            const didIWin = gameState.winner === 'me';
            roomUnsubscribe?.(); roomUnsubscribe = null;
            triggerEndgameModal(didIWin, 'Trận đấu Online PvP đã kết thúc!');
          }
        }
      }, (err) => console.error("Room snapshot error:", err));
    }

    // ==================== GAME FLOW (AI & PUZZLES) ====================
    window.startDuel = function(mode) {
      queueMicrotask(() => { if (gameState && !gameState.isOnline) gameState.aiLevel = getAiLevel(); });
      setHint('Chọn một lá bài trên tay để Triệu hồi hoặc Úp bài.');
      roomUnsubscribe?.(); roomUnsubscribe = null;
      if (playerProfile.customDeck.length !== 40) {
        showInfoModal('Bộ Bài Chưa Đủ 40 Lá', 'Vui lòng hoàn thiện đủ 40 lá bài trong mục Xây Dựng Bộ Bài trước khi đấu!');
        return;
      }
      currentMode = mode;
      gameState = createInitialState(mode);
      showScreen('duel');
      updateUI();
      startTurnTimer();
      playSfx('summon');
      showBanner('⚔️ BẮT ĐẦU TRẬN ĐẤU!', 'gold');
    };

    window.restartCurrentMode = function() {
      closeModal('modal-endgame');
      if (gameState && gameState.isOnline) openOnlineLobby();
      else startDuel(currentMode);
    };

    window.closeEndgameAndMenu = function() {
      closeModal('modal-endgame');
      stopTurnTimer();
      stopCriticalAlert();
      if (roomUnsubscribe) { roomUnsubscribe(); roomUnsubscribe = null; }
      currentRoomId = null;
      gameState = null;
      showScreen('menu');
    };

    // ==================== PLAYER CARD INTERACTIONS ====================
    window.onHandCardClick = function(idx) {
      if (!isMyTurn() || gameState.phase !== 'MAIN') {
        setHint('Chỉ có thể dùng bài trên tay trong Pha Chính của lượt bạn!');
        return;
      }
      const card = gameState.me.hand[idx];
      if (!card) return;

      const preview = document.getElementById('action-card-preview');
      const btns = document.getElementById('action-buttons');
      preview.innerHTML = renderCardLarge(card);
      btns.innerHTML = '';

      if (card.type === 'monster') {
        const reqTributes = card.level >= 7 ? 2 : (card.level >= 5 ? 1 : 0);
        const currentMons = gameState.me.monsters.filter(Boolean).length;
        const canFreeMech = (card.id === 'm_mech_striker' && currentMons === 0);

        if (!gameState.me.normalSummoned || canFreeMech) {
          if (currentMons >= reqTributes) {
            const btnAtk = document.createElement('button');
            btnAtk.className = 'w-full py-2.5 rounded-xl bg-gradient-to-r from-amber-500 to-orange-500 text-slate-950 font-extrabold text-xs shadow';
            btnAtk.textContent = reqTributes > 0
              ? `⚔️ Hiến Tế ${reqTributes} Quái & Triệu Hồi Tấn Công`
              : `⚔️ Triệu Hồi Thế Tấn Công`;
            btnAtk.onclick = () => useHandCard(idx, 'SUMMON_ATK');
            btns.appendChild(btnAtk);

            const btnDef = document.createElement('button');
            btnDef.className = 'w-full py-2.5 rounded-xl bg-sky-600 hover:bg-sky-500 text-white font-bold text-xs';
            btnDef.textContent = reqTributes > 0
              ? `🛡️ Hiến Tế ${reqTributes} Quái & Triệu Hồi Phòng Thủ`
              : `🛡️ Triệu Hồi Thế Phòng Thủ`;
            btnDef.onclick = () => useHandCard(idx, 'SUMMON_DEF');
            btns.appendChild(btnDef);
          } else {
            btns.innerHTML = `<div class="text-xs text-rose-400 text-center py-2">Cần ít nhất ${reqTributes} quái vật trên sân để hiến tế!</div>`;
          }
        } else {
          btns.innerHTML = `<div class="text-xs text-amber-300 text-center py-2">Bạn đã dùng lượt Triệu hồi Thường trong lượt này.</div>`;
        }
      } else if (card.type === 'spell') {
        const btnAct = document.createElement('button');
        btnAct.className = 'w-full py-2.5 rounded-xl bg-gradient-to-r from-emerald-500 to-teal-500 text-slate-950 font-extrabold text-xs shadow';
        btnAct.textContent = `✨ Kích Hoạt Bài Phép`;
        btnAct.onclick = () => useHandCard(idx, 'ACTIVATE');
        btns.appendChild(btnAct);

        if (card.subType === 'Phép Nhanh') {
          const btnSet = document.createElement('button');
          btnSet.className = 'w-full py-2 rounded-xl bg-purple-700 hover:bg-purple-600 text-white font-bold text-xs';
          btnSet.textContent = `🔮 Úp Xuống Sân (Phản Kích Lượt Địch)`;
          btnSet.onclick = () => useHandCard(idx, 'SET');
          btns.appendChild(btnSet);
        }
      } else if (card.type === 'trap') {
        const btnSet = document.createElement('button');
        btnSet.className = 'w-full py-2.5 rounded-xl bg-gradient-to-r from-pink-600 to-purple-600 text-white font-extrabold text-xs shadow';
        btnSet.textContent = `🔮 Úp Bài Bẫy Xuống Sân`;
        btnSet.onclick = () => useHandCard(idx, 'SET');
        btns.appendChild(btnSet);
      }

      openModal('modal-action');
    };

    window.closeActionModal = function() {
      closeModal('modal-action');
    };

    window.useHandCard = function(handIdx, mode) {
      if (!isMyTurn() || gameState.phase !== 'MAIN') return;
      const card = gameState.me.hand[handIdx];
      if (!card) return;
      closeActionModal();

      if (card.id === 's_lightning_strike' && mode === 'ACTIVATE' && !gameState.opp.monsters.some(canBolt)) {
        setHint('Không có quái thú dưới 6 sao nào của đối thủ để Thiên Lôi phá hủy!');
        return;
      }

      // Special interactive picker for Hoán Đổi Thẻ Bài
      if (card.id === 's_card_exchange' && mode === 'ACTIVATE') {
        if (gameState.me.hand.length <= 1 || gameState.opp.hand.length === 0) {
          setHint('Cần có ít nhất 1 lá bài khác trên tay bạn và đối thủ để hoán đổi!');
          return;
        }
        openCardExchangePicker(handIdx);
        return;
      }

      if (card.type === 'monster') {
        const reqTributes = card.level >= 7 ? 2 : (card.level >= 5 ? 1 : 0);
        const currentMons = gameState.me.monsters.filter(Boolean).length;
        const canFreeMech = (card.id === 'm_mech_striker' && currentMons === 0);

        if (gameState.me.normalSummoned && !canFreeMech) return;
        if (currentMons < reqTributes) return;

        for (let t = 0; t < reqTributes; t++) {
          let lowestIdx = -1;
          let lowestAtk = 999999;
          gameState.me.monsters.forEach((m, i) => {
            if (m && m.atk < lowestAtk) { lowestAtk = m.atk; lowestIdx = i; }
          });
          if (lowestIdx !== -1) destroyMonster('me', lowestIdx);
        }

        const emptyZone = gameState.me.monsters.findIndex(z => z === null);
        if (emptyZone === -1) { setHint('Sân quái vật đã đầy (tối đa 5 ô)!'); return; }

        gameState.me.hand.splice(handIdx, 1);
        if (!canFreeMech) gameState.me.normalSummoned = true;

        const summoned = {
          ...card,
          pos: mode === 'SUMMON_ATK' ? 'ATK' : 'DEF',
          canAttack: true,
          attacksLeft: card.id === 'm_twin_blade' ? 2 : 1,
          tempAtk: 0,
          tempDef: 0,
          summonTurn: gameState.turn,
          wakeTurn: card.id === 'm_ice_dragon_1000' ? gameState.turn + 1 : gameState.turn
        };
        gameState.me.monsters[emptyZone] = summoned;
        playSfx('summon');

        if (isRule('toll')) dealDamage('me', 500);

        showBanner(`⚡ TRIỆU HỒI ${summoned.name.toUpperCase()}!`, 'gold');

        checkChainWindow('onSummon', { monster: summoned, zoneIdx: emptyZone, owner: 'me' }, (negated) => {
          if (!negated && gameState.me.monsters[emptyZone]) {
            triggerOnSummonEffect(summoned, 'me');
          }
          updateUI();
          if (gameState.isOnline) syncOnlineState();
        });
      } else if (card.type === 'spell' && mode === 'ACTIVATE') {
        if (card.subType === 'Bài Sân Đấu') {
          gameState.me.hand.splice(handIdx, 1);
          if (gameState.fieldSpell) gameState.me.grave.push(gameState.fieldSpell);
          gameState.fieldSpell = card;
          playSfx('spell');
          showBanner(`🌍 KÍCH HOẠT SÂN: ${card.name.toUpperCase()}!`, 'cyan');
          updateUI();
          if (gameState.isOnline) syncOnlineState();
          return;
        }

        gameState.me.hand.splice(handIdx, 1);
        gameState.me.grave.push(card);
        playSfx('spell');

        checkChainWindow('onSpell', { card, owner: 'me' }, (negated) => {
          if (!negated) {
            resolveSpellEffect(card, 'me');
          }
          updateUI();
          if (gameState.isOnline) syncOnlineState();
        });
      } else if (mode === 'SET') {
        const emptyST = gameState.me.st.findIndex(z => z === null);
        if (emptyST === -1) { setHint('Hàng Phép/Bẫy đã đầy (tối đa 5 ô)!'); return; }
        gameState.me.hand.splice(handIdx, 1);
        gameState.me.st[emptyST] = { ...card, setTurn: gameState.turn };
        playSfx('draw');
        setHint(`Đã úp ${card.name} xuống sân.`);
        updateUI();
        if (gameState.isOnline) syncOnlineState();
      }
    };

    function triggerDiceRollVisual(roll, isEven, targetName) {
      const modal = document.getElementById('modal-dice');
      const cube = document.getElementById('dice-cube-face');
      const resText = document.getElementById('dice-result-text');
      if (!modal || !cube || !resText) return;

      const diceFaces = ['⚀', '⚁', '⚂', '⚃', '⚄', '⚅'];
      cube.textContent = diceFaces[roll - 1] || roll;
      cube.classList.remove('dice-roll-anim');
      void cube.offsetWidth;
      cube.classList.add('dice-roll-anim');

      resText.className = isEven ? 'text-sm font-extrabold text-amber-300' : 'text-sm font-extrabold text-rose-400';
      resText.textContent = targetName
        ? `Số ${roll} (${isEven ? 'CHẴN' : 'LẺ'}): ${targetName} ${isEven ? '+200 ATK' : '-100 ATK'}!`
        : `Số ${roll} (${isEven ? 'CHẴN' : 'LẺ'})!`;

      modal.classList.remove('hidden');
      playSfx(isEven ? 'buff' : 'damage');
      setTimeout(() => {
        modal.classList.add('hidden');
      }, 1600);
    }

    function openCardExchangePicker(spellHandIdx) {
      const modal = document.getElementById('modal-exchange');
      const list = document.getElementById('exchange-hand-list');
      list.innerHTML = '';

      gameState.me.hand.forEach((c, idx) => {
        if (idx === spellHandIdx) return;
        const btn = document.createElement('button');
        btn.className = 'p-2.5 rounded-xl bg-slate-950 hover:bg-emerald-950/70 border border-slate-700 hover:border-emerald-400 text-left transition flex flex-col gap-1';
        btn.innerHTML = `
          <div class="font-bold text-xs text-amber-300 truncate">${c.name}</div>
          <div class="h-12 rounded overflow-hidden border border-slate-800">${c.art}</div>
          <div class="text-[10px] text-slate-400">${c.type === 'monster' ? `ATK ${shown(c).atk} / DEF ${shown(c).def}` : c.subType}</div>
        `;
        btn.onclick = () => {
          closeExchangeModal();
          executeCardExchange(spellHandIdx, idx);
        };
        list.appendChild(btn);
      });

      modal.classList.remove('hidden');
    }

    window.closeExchangeModal = function() {
      document.getElementById('modal-exchange').classList.add('hidden');
    };

    function executeCardExchange(spellHandIdx, chosenCardIdx) {
      const spellCard = gameState.me.hand[spellHandIdx];
      const chosenCard = gameState.me.hand[chosenCardIdx];
      if (!spellCard || !chosenCard) return;

      const indices = [spellHandIdx, chosenCardIdx].sort((a, b) => b - a);
      indices.forEach(i => gameState.me.hand.splice(i, 1));
      gameState.me.grave.push(spellCard);
      playSfx('spell');

      checkChainWindow('onSpell', { card: spellCard, owner: 'me' }, (negated) => {
        if (!negated && gameState.opp.hand.length > 0) {
          const oppIdx = Math.floor(Math.random() * gameState.opp.hand.length);
          const oppCard = gameState.opp.hand.splice(oppIdx, 1)[0];
          gameState.me.hand.push(oppCard);
          gameState.opp.hand.push(chosenCard);
          showBanner(`🔄 ĐÃ ĐỔI [${chosenCard.name}] LẤY [${oppCard.name}]!`, 'cyan');
        }
        updateUI();
        if (gameState.isOnline) syncOnlineState();
      });
    }

    function triggerOnSummonEffect(monster, owner) {
      const enemy = owner === 'me' ? 'opp' : 'me';

      if (monster.id === 'm_winter_warrior') {
        gameState[enemy].frozenTurns = 1;
        showBanner('❄️ ĐÓNG BĂNG 1 LƯỢT TẤN CÔNG CỦA ĐỐI THỦ!', 'cyan');
      } else if (monster.id === 'm_ice_dragon_1000') {
        setHint('❄️ Rồng Băng 1000 Tuổi vừa thức giấc, cần chờ 1 lượt mới có thể tấn công!');
      } else if (monster.id === 'm_berserker') {
        const totalMonsOnField = gameState.me.monsters.filter(Boolean).length + gameState.opp.monsters.filter(Boolean).length;
        monster.tempAtk = (monster.tempAtk || 0) + totalMonsOnField * 300;
        monster.tempDef = (monster.tempDef || 0) + totalMonsOnField * 200;
        playSfx('buff');
        showBanner(`🔥 KẺ CUỒNG CHIẾN +${totalMonsOnField * 300} ATK / +${totalMonsOnField * 200} DEF!`, 'gold');
      } else if (monster.id === 'm_spark_fox') {
        dealDamage(enemy, 400);
      } else if (monster.id === 'm_aether_mage') {
        if (gameState[owner].hand.length < gameState[enemy].hand.length) {
          drawCard(gameState, owner, true);
        }
      } else if (monster.id === 'm_wind_falcon') {
        const stIdx = gameState[enemy].st.findIndex(z => z !== null);
        if (stIdx !== -1) {
          const bounced = gameState[enemy].st[stIdx];
          gameState[enemy].st[stIdx] = null;
          gameState[enemy].hand.push(bounced);
        }
      } else if (monster.id === 'm_necro_priest') {
        healLP(owner, 600);
        dealDamage(enemy, 300);
      } else if (monster.id === 'm_valkyrie_knight') {
        gameState[owner].monsters.forEach(m => { if (m) m.tempAtk = (m.tempAtk || 0) + 400; });
        playSfx('buff');
      } else if (monster.id === 'm_inferno_dragon') {
        const targetIdx = gameState[enemy].monsters.findIndex(m => m && getEffectiveAtk(m, enemy) <= 2000);
        if (targetIdx !== -1) destroyMonster(enemy, targetIdx);
      } else if (monster.id === 'm_abyss_leviathan') {
        gameState[enemy].monsters.forEach(m => { if (m) m.tempAtk = (m.tempAtk || 0) - 500; });
      } else if (monster.id === 'm_celestial_archon') {
        healLP(owner, 1000);
        const mIdx = gameState[enemy].monsters.findIndex(Boolean);
        if (mIdx !== -1) destroyMonster(enemy, mIdx);
      } else if (monster.id === 'm_chaos_emperor') {
        gameState[enemy].st.forEach((c, i) => {
          if (c) { gameState[enemy].grave.push(c); gameState[enemy].st[i] = null; }
        });
      }
    }

    function resolveSpellEffect(card, owner) {
      const enemy = owner === 'me' ? 'opp' : 'me';
      if (card.id === 's_freezing_winter') {
        // Mùa đông giá lạnh: -200 ATK and -100 DEF to all monsters except Hệ Băng
        ['me', 'opp'].forEach(side => {
          gameState[side].monsters.forEach(m => {
            if (m && m.element !== 'Băng') {
              m.tempAtk = (m.tempAtk || 0) - 200;
              m.tempDef = (m.tempDef || 0) - 100;
            }
          });
        });
        showBanner('❄️ MÙA ĐÔNG GIÁ LẠNH: -200 ATK / -100 DEF TOÀN SÂN (TRỪ HỆ BĂNG)!', 'cyan');
      } else if (card.id === 's_card_exchange') {
        if (gameState[owner].hand.length > 0 && gameState[enemy].hand.length > 0) {
          const i1 = Math.floor(Math.random() * gameState[owner].hand.length);
          const i2 = Math.floor(Math.random() * gameState[enemy].hand.length);
          const c1 = gameState[owner].hand.splice(i1, 1)[0];
          const c2 = gameState[enemy].hand.splice(i2, 1)[0];
          gameState[owner].hand.push(c2);
          gameState[enemy].hand.push(c1);
          showBanner('🔄 HOÁN ĐỔI THẺ BÀI THÀNH CÔNG!', 'cyan');
        }
      } else if (card.id === 's_dice_roll') {
        const roll = Math.floor(Math.random() * 6) + 1;
        const isEven = roll % 2 === 0;
        const myMons = gameState[owner].monsters.filter(Boolean);
        let targetName = '';
        if (myMons.length > 0) {
          const chosenMon = myMons[Math.floor(Math.random() * myMons.length)];
          targetName = chosenMon.name;
          if (isEven) chosenMon.tempAtk = (chosenMon.tempAtk || 0) + 200;
          else chosenMon.tempAtk = (chosenMon.tempAtk || 0) - 100;
        }
        triggerDiceRollVisual(roll, isEven, targetName);
        showBanner(`🎲 XÚC XẮC RA SỐ ${roll} (${isEven ? 'CHẴN +200 ATK' : 'LẺ -100 ATK'})!`, isEven ? 'gold' : 'red');
      } else if (card.id === 's_hypnosis') {
        // Thôi miên: Steal 1 enemy monster of level <= 5
        const targetIdx = gameState[enemy].monsters.findIndex(m => m && m.level <= 5);
        const freeSlot = gameState[owner].monsters.findIndex(z => z === null);
        if (targetIdx !== -1 && freeSlot !== -1) {
          const stolen = gameState[enemy].monsters[targetIdx];
          gameState[enemy].monsters[targetIdx] = null;
          stolen.canAttack = true;
          stolen.attacksLeft = stolen.id === 'm_twin_blade' ? 2 : 1;
          gameState[owner].monsters[freeSlot] = stolen;
          playSfx('buff');
          showBanner(`🌀 THÔI MIÊN THÀNH CÔNG [${stolen.name}]!`, 'purple');
        } else {
          setHint('Không có quái thú ≤ 5 sao bên địch hoặc sân bạn đã đầy!');
        }
      } else if (card.id === 's_aether_burst') {
        const mon = gameState[owner].monsters.find(Boolean);
        if (mon) { mon.tempAtk = (mon.tempAtk || 0) + 600; playSfx('buff'); }
      } else if (card.id === 's_lightning_strike') {
        let bestIdx = -1, bestAtk = -1;
        gameState[enemy].monsters.forEach((m, i) => {
          if (m && canBolt(m) && getEffectiveAtk(m, enemy) > bestAtk) { bestAtk = getEffectiveAtk(m, enemy); bestIdx = i; }
        });
        if (bestIdx !== -1) destroyMonster(enemy, bestIdx);
      } else if (card.id === 's_pot_greed') {
        drawCard(gameState, owner, true);
        drawCard(gameState, owner, true);
      } else if (card.id === 's_healing_spring') {
        healLP(owner, 1200);
      } else if (card.id === 's_dark_hole') {
        for (let i = 0; i < 5; i++) {
          if (gameState.me.monsters[i] && !spellProof(gameState.me.monsters[i])) destroyMonster('me', i);
          if (gameState.opp.monsters[i] && !spellProof(gameState.opp.monsters[i])) destroyMonster('opp', i);
        }
      } else if (card.id === 's_dark_revival') {
        const emptyZone = gameState[owner].monsters.findIndex(z => z === null);
        if (emptyZone !== -1) {
          let bestGraveIdx = -1, bestAtk = -1;
          gameState[owner].grave.forEach((c, i) => {
            if (c.type === 'monster' && c.atk > bestAtk) { bestAtk = c.atk; bestGraveIdx = i; }
          });
          if (bestGraveIdx !== -1) {
            const revived = gameState[owner].grave.splice(bestGraveIdx, 1)[0];
            gameState[owner].monsters[emptyZone] = {
              ...revived, pos: 'ATK', canAttack: true, attacksLeft: revived.id === 'm_twin_blade' ? 2 : 1, tempAtk: 0, tempDef: 0
            };
            playSfx('summon');
            if (isRule('toll')) dealDamage(owner, 500);
          }
        }
      } else if (card.id === 's_quick_shield') {
        const mon = gameState[owner].monsters.find(Boolean);
        if (mon) { mon.tempDef = (mon.tempDef || 0) + 700; mon.tempAtk = (mon.tempAtk || 0) + 500; playSfx('buff'); }
      } else if (card.id === 's_twin_cyclone') {
        const stIdx = gameState[enemy].st.findIndex(Boolean);
        if (stIdx !== -1) {
          gameState[enemy].grave.push(gameState[enemy].st[stIdx]);
          gameState[enemy].st[stIdx] = null;
        } else if (gameState.fieldSpell) {
          gameState.fieldSpell = null;
        }
      }
    }

    // ==================== CHAIN RESPONSE SYSTEM ====================
    function checkChainWindow(triggerType, context, onComplete) {
      const responder = context.owner === 'me' ? 'opp' : 'me';

      if (triggerType === 'onAttack' && context.attacker && context.attacker.id === 'm_paladin_light') {
        onComplete(false);
        return;
      }

      const validCards = [];
      gameState[responder].st.forEach((c, idx) => {
        if (!c || c.setTurn >= gameState.turn) return;
        if (triggerType === 'onAttack') {
          if (c.id === 't_mirror_force' || c.id === 't_aether_barrier' || c.id === 's_quick_shield') validCards.push({ card: c, idx });
          // Cán Cân Quyền Lực: Opponent has >2 monsters (>=3) and responder has only 1 monster
          if (c.id === 't_scale_power') {
            const enemyMons = gameState[context.owner].monsters.filter(Boolean).length;
            const myMons = gameState[responder].monsters.filter(Boolean).length;
            if (enemyMons > 2 && myMons === 1) validCards.push({ card: c, idx });
          }
        } else if (triggerType === 'onSummon') {
          if (c.id === 't_trap_hole' && getEffectiveAtk(context.monster, context.owner) >= 1500) validCards.push({ card: c, idx });
          if (c.id === 't_scale_power') {
            const enemyMons = gameState[context.owner].monsters.filter(Boolean).length;
            const myMons = gameState[responder].monsters.filter(Boolean).length;
            if (enemyMons > 2 && myMons === 1) validCards.push({ card: c, idx });
          }
        } else if (triggerType === 'onSpell') {
          if (c.id === 't_royal_decree') validCards.push({ card: c, idx });
        }
      });

      if (validCards.length === 0) {
        onComplete(false);
        return;
      }

      if (responder === 'opp') {
        // Online: bẫy của đối thủ tự lật, tránh trận đấu bị treo
        const chosen = validCards[0];
        triggerTrapCard('opp', chosen.idx, triggerType, context, onComplete);
      } else if (responder === 'me') {
        const promptEl = document.getElementById('chain-prompt-text');
        const optionsEl = document.getElementById('chain-card-options');
        optionsEl.innerHTML = '';

        promptEl.textContent = triggerType === 'onAttack'
          ? `Đối thủ đang tấn công bằng ${context.attacker.name}! Lật bài úp để phản kích?`
          : triggerType === 'onSummon'
            ? `Đối thủ vừa triệu hồi ${context.monster.name}! Kích hoạt bẫy phản công?`
            : `Đối thủ vừa kích hoạt ${context.card.name}! Phản đòn ngay?`;

        validCards.forEach(item => {
          const btn = document.createElement('button');
          btn.className = 'w-full text-left p-3 rounded-xl bg-pink-950/70 hover:bg-pink-900 border border-pink-400 transition';
          btn.innerHTML = `<div class="font-bold text-xs text-pink-200">⚡ Lật: ${item.card.name}</div><div class="text-[11px] text-slate-300 mt-0.5">${item.card.desc}</div>`;
          btn.onclick = () => {
            closeModal('modal-chain');
            triggerTrapCard('me', item.idx, triggerType, context, onComplete);
          };
          optionsEl.appendChild(btn);
        });

        pendingChainCallback = onComplete;
        openModal('modal-chain');
      } else {
        onComplete(false);
      }
    }

    window.declineChain = function() {
      closeModal('modal-chain');
      if (pendingChainCallback) {
        const cb = pendingChainCallback;
        pendingChainCallback = null;
        cb(false);
      }
    };

    function triggerTrapCard(responder, stIdx, triggerType, context, onComplete) {
      const card = gameState[responder].st[stIdx];
      gameState[responder].st[stIdx] = null;
      gameState[responder].grave.push(card);
      triggerTrapDramaticEffect();
      showBanner(`⚡ PHẢN KÍCH: ${card.name.toUpperCase()}!`, 'purple');

      let negated = false;
      if (card.id === 't_mirror_force') {
        const attackerSide = context.owner;
        gameState[attackerSide].monsters.forEach((m, i) => {
          if (m && m.pos === 'ATK') destroyMonster(attackerSide, i);
        });
        negated = true;
      } else if (card.id === 't_aether_barrier') {
        healLP(responder, 800);
        negated = true;
      } else if (card.id === 't_trap_hole') {
        destroyMonster(context.owner, context.zoneIdx);
        negated = true;
      } else if (card.id === 't_royal_decree') {
        negated = true;
      } else if (card.id === 't_scale_power') {
        const loneMon = gameState[responder].monsters.find(Boolean);
        if (loneMon) {
          loneMon.tempAtk = (loneMon.tempAtk || 0) + 350;
          playSfx('buff');
          showBanner(`⚖️ CÁN CÂN QUYỀN LỰC: ${loneMon.name} +350 ATK!`, 'gold');
        }
        negated = false;
      } else if (card.id === 's_quick_shield') {
        resolveSpellEffect(card, responder);
      }

      updateUI();
      setTimeout(() => onComplete(negated), 450);
    }

    // ==================== BATTLE PHASE & COMBAT ====================
    window.enterBattlePhase = function() {
      if (!isMyTurn() || gameState.phase !== 'MAIN') return;
      if (gameState.turn === 1) {
        setHint('Lượt 1 không thể tấn công! Hãy nhấn Kết Lượt.');
        return;
      }
      if (gameState.me.frozenTurns > 0) {
        setHint('❄️ Quái thú của bạn đang bị Đóng Băng tấn công trong lượt này!');
        return;
      }
      gameState.phase = 'BATTLE';
      setHint('Pha Chiến Đấu: Chọn quái vật ở thế Tấn Công của bạn!');
      updateUI();
      if (gameState.isOnline) syncOnlineState();
    };

    window.onMyMonsterClick = function(idx) {
      const m = gameState.me.monsters[idx];
      if (!m) return;

      if (gameState.phase === 'BATTLE' && isMyTurn()) {
        if (m.pos !== 'ATK') {
          setHint('Quái vật ở thế Phòng Thủ không thể tấn công!');
          return;
        }
        if (m.wakeTurn && gameState.turn < m.wakeTurn) {
          setHint(`❄️ ${m.name} mới triệu hồi, cần chờ thêm 1 lượt để thức tỉnh mới có thể tấn công!`);
          return;
        }
        if (!m.canAttack || m.attacksLeft <= 0) {
          setHint('Quái vật này đã tấn công xong trong lượt này!');
          return;
        }
        gameState.selectedAttackerIdx = idx;
        const oppHasMonsters = gameState.opp.monsters.some(Boolean);
        setHint(oppHasMonsters
          ? `Đã chọn ${m.name}. Nhấn vào quái vật đối thủ để tấn công!`
          : `Sân địch trống! Nhấn vào bất kỳ ô trống nào của địch để TẤN CÔNG TRỰC TIẾP!`);
        updateUI();
      } else if (gameState.phase === 'MAIN' && isMyTurn()) {
        m.pos = m.pos === 'ATK' ? 'DEF' : 'ATK';
        setHint(`Đã chuyển ${m.name} sang thế ${m.pos === 'ATK' ? 'Tấn Công' : 'Phòng Thủ'}.`);
        updateUI();
        if (gameState.isOnline) syncOnlineState();
      }
    };

    window.onOppMonsterZoneClick = function(targetIdx) {
      if (!isMyTurn() || gameState.phase !== 'BATTLE' || gameState.selectedAttackerIdx === null) return;
      const attackerIdx = gameState.selectedAttackerIdx;
      const attacker = gameState.me.monsters[attackerIdx];
      if (!attacker) return;

      const oppHasMonsters = gameState.opp.monsters.some(Boolean);
      const defender = gameState.opp.monsters[targetIdx];

      if (oppHasMonsters && !defender) {
        setHint('Đối thủ đang có quái vật bảo vệ, hãy chọn một quái vật của đối thủ!');
        return;
      }

      gameState.selectedAttackerIdx = null;
      executeAttack('me', attackerIdx, 'opp', defender ? targetIdx : null);
    };

    function executeAttack(attSide, attIdx, defSide, defIdx) {
      const attacker = gameState[attSide].monsters[attIdx];
      if (!attacker) return;

      attacker.attacksLeft = (attacker.attacksLeft || 1) - 1;
      if (attacker.attacksLeft <= 0) attacker.canAttack = false;
      playSfx('attack');

      checkChainWindow('onAttack', { attacker, owner: attSide }, (negated) => {
        if (negated || !gameState[attSide].monsters[attIdx]) {
          updateUI();
          if (gameState.isOnline) syncOnlineState();
          return;
        }

        let atkVal = getEffectiveAtk(attacker, attSide);
        let defender = defIdx !== null ? gameState[defSide].monsters[defIdx] : null;

        // Vị Vua Bất Tử: Đầy Tớ Nhà Vua intercepts attack on the King!
        if (defender && defender.id === 'm_immortal_king') {
          const servantIdx = gameState[defSide].monsters.findIndex((m, idx) => idx !== defIdx && m && m.id === 'm_royal_servant');
          if (servantIdx !== -1) {
            showBanner('🛡️ ĐẦY TỚ NHÀ VUA THẾ MẠNG CHO VỊ VUA BẤT TỬ!', 'purple');
            defIdx = servantIdx;
            defender = gameState[defSide].monsters[servantIdx];
          }
        }

        // Thợ Chế Tạo: +500 ATK when fighting Máy Móc
        if (attacker.id === 'm_artisan' && defender && defender.tribe === 'Máy Móc') {
          atkVal += 500;
          showBanner('🔧 THỢ CHẾ TẠO KHẮC CHẾ MÁY MÓC (+500 ATK)!', 'gold');
        }

        if (!defender) {
          dealDamage(defSide, atkVal);
        } else {
          let defOppAtk = getEffectiveAtk(defender, defSide);
          if (defender.id === 'm_artisan' && attacker.tribe === 'Máy Móc') {
            defOppAtk += 500;
          }

          if (attacker.id === 'm_shadow_blade' && defOppAtk > atkVal) atkVal += 300;

          if (defender.pos === 'ATK') {
            if (atkVal > defOppAtk) {
              const diff = atkVal - defOppAtk;
              destroyMonster(defSide, defIdx);
              // Bù Nhìn Thế Thân: No LP damage when destroyed
              if (defender.id === 'm_decoy_scarecrow') {
                showBanner('🌾 BÙ NHÌN THẾ THÂN ĐỠ ĐÒN (0 SÁT THƯƠNG LP)!', 'cyan');
              } else {
                dealDamage(defSide, diff);
              }
            } else if (atkVal < defOppAtk) {
              const diff = defOppAtk - atkVal;
              destroyMonster(attSide, attIdx);
              if (attacker.id !== 'm_decoy_scarecrow') dealDamage(attSide, diff);
            } else {
              destroyMonster(attSide, attIdx);
              destroyMonster(defSide, defIdx);
            }
          } else {
            const defVal = getEffectiveDef(defender);
            if (atkVal > defVal) {
              destroyMonster(defSide, defIdx);
              if (attacker.id === 'm_cyber_overlord' && defender.id !== 'm_decoy_scarecrow') {
                dealDamage(defSide, atkVal - defVal);
              }
            } else if (atkVal < defVal) {
              dealDamage(attSide, defVal - atkVal);
            }
          }
        }

        updateUI();
        if (gameState.isOnline) syncOnlineState();
      });
    }

    // ==================== TURN MANAGEMENT & AI ====================
    // Chỉ số hiển thị trong trận (đảo lại khi luật Đảo Ngược đang bật)
    function shown(c) {
      const flip = isRule('reverse') && !document.getElementById('screen-duel').classList.contains('hidden');
      return flip ? { atk: c.def, def: c.atk } : c;
    }

    function processStartOfTurnEffects(side) {
      const p = gameState[side];
      p.normalSummoned = false;
      p.monsters.forEach(m => {
        if (m) {
          m.canAttack = true;
          m.attacksLeft = m.id === 'm_twin_blade' ? 2 : 1;
          m.tempAtk = 0;
          m.tempDef = 0;
        }
      });

      // Vị Vua Bất Tử: Summon Đầy Tớ Nhà Vua from deck every 2 turns
      p.monsters.forEach(m => {
        if (m && m.id === 'm_immortal_king') {
          const turnsAlive = gameState.turn - (m.summonTurn || 1);
          if (turnsAlive > 0 && turnsAlive % 2 === 0) {
            const emptySlot = p.monsters.findIndex(z => z === null);
            const servantDeckIdx = p.deck.findIndex(c => c.id === 'm_royal_servant');
            if (emptySlot !== -1 && servantDeckIdx !== -1) {
              const servantCard = p.deck.splice(servantDeckIdx, 1)[0];
              p.monsters[emptySlot] = {
                ...servantCard,
                pos: 'DEF',
                canAttack: true,
                attacksLeft: 1,
                tempAtk: 0,
                tempDef: 0,
                summonTurn: gameState.turn
              };
              showBanner('👑 VỊ VUA BẤT TỬ TRIỆU HỒI ĐẦY TỚ NHÀ VUA!', 'purple');
              if (isRule('toll')) dealDamage(side, 500);
            }
          }
        }
      });

      if (gameState.ruleShift?.chaos) {
        rollChaos(gameState);
        showBanner(`🎲 ${gameState.ruleShift.name}`, 'purple');
        if (isRule('random')) {
          const hand = gameState[side].hand;
          gameState[side].hand = randomDeckIds().slice(0, hand.length).map(cloneCard);
        }
      }
      if (isRule('swap3') && (gameState.ruleShift.chaos || gameState.turn % 2 === 1)) {
        [gameState.me.hand, gameState.opp.hand] = [gameState.opp.hand, gameState.me.hand];
        showBanner('🔄 HAI BÊN ĐỔI BÀI TRÊN TAY!', 'cyan');
      }
      drawCard(gameState, side, true);
      if (isRule('swap3')) { drawCard(gameState, side, false); drawCard(gameState, side, false); }

      if (gameState.fieldSpell && gameState.fieldSpell.id === 's_field_lava') {
        dealDamage(side, 300);
      }
    }

    window.endPlayerTurn = function() {
      if (!isMyTurn()) return;

      if (currentMode === 'puzzle') {
        endGame('opp', 'Bạn đã hết lượt! Trong Giải Thế Cờ, bạn phải chiến thắng ngay trong 1 lượt.');
        return;
      }

      stopTurnTimer();
      gameState.selectedAttackerIdx = null;
      gameState.me.frozenTurns = 0;
      gameState.turn++;
      gameState.activeSide = 'opp';
      gameState.phase = 'MAIN';

      processStartOfTurnEffects('opp');
      updateUI();
      if (gameState.over) return;

      if (gameState.isOnline) {
        setHint(`Đang chờ lượt của ${gameState.opp.name}...`);
        syncOnlineState(`LƯỢT CỦA ${gameState.opp.name.toUpperCase()}`, 'cyan');
      } else {
        setHint('Đối thủ AI đang suy nghĩ...');
        aiLater(runAITurn, 950);
      }
    };

    // ==================== AI 3 CẤP ĐỘ ====================
    const AI_NAMES = { normal: 'Bình Thường', hard: 'Khó', expert: 'Siêu Khó' };
    function getAiLevel() {
      try { const v = localStorage.getItem('aether_ai_level'); return AI_NAMES[v] ? v : 'normal'; } catch (e) { return 'normal'; }
    }
    window.setAiLevel = function(v) { try { localStorage.setItem('aether_ai_level', v); } catch (e) {} };

    // Đợi người chơi trả lời cửa sổ bẫy rồi AI mới đi tiếp
    function aiNext(fn, ms = 800) {
      aiLater(() => {
        if (!document.getElementById('modal-chain').classList.contains('hidden')) aiNext(fn, 300);
        else fn();
      }, ms);
    }

    const tributeCost = c => c.level >= 7 ? 2 : (c.level >= 5 ? 1 : 0);
    const monsOf = side => gameState[side].monsters.filter(Boolean);
    const atkSum = side => monsOf(side).filter(m => !spellProof(m)).reduce((t, m) => t + getEffectiveAtk(m, side), 0);
    const strongestFoe = () => Math.max(0, ...monsOf('me').map(m => getEffectiveAtk(m, 'me')));

    function wantsSpell(c, level) {
      const ai = gameState.opp, me = gameState.me;
      const free = ai.monsters.includes(null);
      if (c.id === 's_lightning_strike') return me.monsters.some(m => canBolt(m) && (level !== 'expert' || m.atk >= 1400 || monsOf('opp').length));
      if (c.id === 's_hypnosis') return free && me.monsters.some(m => m && m.level <= 5);
      if (c.id === 's_dark_revival') return free && ai.grave.some(g => g.type === 'monster' && g.atk >= (level === 'normal' ? 0 : 1500));
      if (level === 'normal') return c.subType !== 'Phép Nhanh' || c.id === 's_dice_roll' && monsOf('opp').length > 0;
      if (c.id === 's_pot_greed') return ai.hand.length <= 6 && ai.deck.length > 3;
      if (c.id === 's_healing_spring') return ai.lp <= 8800;
      if (c.id === 's_dark_hole') return atkSum('me') - atkSum('opp') >= 1000;
      if (c.id === 's_freezing_winter') {
        const weak = side => monsOf(side).filter(m => m.element !== 'Băng').length;
        return weak('me') > weak('opp');
      }
      if (c.id === 's_dice_roll') return monsOf('opp').length > 0;
      if (c.id === 's_twin_cyclone') return me.st.some(Boolean);
      if (c.id === 's_field_lava') {
        const fire = side => monsOf(side).filter(m => m.element === 'Hỏa').length;
        return gameState.fieldSpell?.id !== c.id && fire('opp') > fire('me');
      }
      return false; // bài tăng sức mạnh để dành cho Pha Chiến Đấu
    }

    function runAITurn() {
      if (!gameState || gameState.over || gameState.activeSide !== 'opp') return;
      const level = gameState.aiLevel || 'normal';
      let spellsLeft = { normal: 1, hard: 2, expert: 9 }[level];
      const order = ['s_pot_greed', 's_twin_cyclone', 's_dark_hole', 's_lightning_strike', 's_hypnosis', 's_dark_revival'];

      const spellStep = () => {
        if (gameState.over) return;
        const rank = c => order.includes(c.id) ? order.indexOf(c.id) : 99;
        const options = gameState.opp.hand.filter(c => c.type === 'spell' && wantsSpell(c, level));
        if (level !== 'normal') options.sort((a, b) => rank(a) - rank(b));
        if (!options.length || spellsLeft-- <= 0) return summonStep();
        aiCast(options[0], () => aiNext(spellStep));
      };
      const summonStep = () => {
        if (gameState.over) return;
        aiSummon(level, () => { aiSetTraps(level); updateUI(); aiNext(battleStep, 950); });
      };
      const battleStep = () => {
        if (gameState.over) return;
        if (gameState.opp.frozenTurns > 0) { gameState.opp.frozenTurns = 0; return finishAITurn(); }
        gameState.phase = 'BATTLE';
        if (level === 'expert') {
          monsOf('opp').forEach(m => {
            if (m.pos === 'DEF' && m.summonTurn < gameState.turn && (!monsOf('me').length || getEffectiveAtk(m, 'opp') > strongestFoe())) m.pos = 'ATK';
          });
        }
        updateUI();
        aiAttackStep(level);
      };
      spellStep();
    }

    function aiCast(card, done) {
      const hand = gameState.opp.hand;
      hand.splice(hand.indexOf(card), 1);
      if (card.subType !== 'Bài Sân Đấu') gameState.opp.grave.push(card);
      showBanner(`🤖 ĐỐI THỦ DÙNG ${card.name.toUpperCase()}!`, 'purple');
      checkChainWindow('onSpell', { card, owner: 'opp' }, negated => {
        if (!negated) {
          if (card.subType === 'Bài Sân Đấu') gameState.fieldSpell = card;
          else resolveSpellEffect(card, 'opp');
          playSfx('spell');
        }
        updateUI();
        done();
      });
    }

    function aiBoost(card, monster, amount, done) {
      const ai = gameState.opp;
      ai.hand.splice(ai.hand.indexOf(card), 1);
      ai.grave.push(card);
      showBanner(`🤖 ĐỐI THỦ DÙNG ${card.name.toUpperCase()}!`, 'purple');
      checkChainWindow('onSpell', { card, owner: 'opp' }, negated => {
        if (!negated) { monster.tempAtk = (monster.tempAtk || 0) + amount; playSfx('buff'); }
        updateUI();
        done();
      });
    }

    function aiSummon(level, done) {
      const ai = gameState.opp;
      if (ai.normalSummoned) return done();
      const weakest = () => ai.monsters.map((m, i) => m && { i, v: getEffectiveAtk(m, 'opp') }).filter(Boolean).sort((a, b) => a.v - b.v);
      const list = ai.hand.filter(c => {
        if (c.type !== 'monster') return false;
        const cost = tributeCost(c), mine = weakest();
        if (mine.length < cost || (!cost && !ai.monsters.includes(null))) return false;
        // Cấp cao không hiến tế quái mạnh để đổi lấy quái yếu hơn
        return level === 'normal' || !cost || (isRule('reverse') ? c.def : c.atk) > mine[cost - 1].v + 200;
      });
      const bonus = c => level === 'expert' && ['m_inferno_dragon', 'm_chaos_emperor', 'm_celestial_archon', 'm_spark_fox', 'm_valkyrie_knight'].includes(c.id) ? 500 : 0;
      const power = c => (isRule('reverse') ? c.def : c.atk) + bonus(c);
      list.sort((a, b) => power(b) - power(a) || tributeCost(a) - tributeCost(b));
      const card = list[0];
      if (!card) return done();
      weakest().slice(0, tributeCost(card)).forEach(t => destroyMonster('opp', t.i));
      const zoneIdx = ai.monsters.indexOf(null);
      if (zoneIdx === -1) return done();
      ai.hand.splice(ai.hand.indexOf(card), 1);
      ai.normalSummoned = true;
      const defend = level !== 'normal' && (isRule('reverse') ? strongestFoe() >= card.def && card.atk > card.def : strongestFoe() >= card.atk && card.def > card.atk);
      const mon = {
        ...card, pos: defend ? 'DEF' : 'ATK', canAttack: true, attacksLeft: card.id === 'm_twin_blade' ? 2 : 1,
        tempAtk: 0, tempDef: 0, summonTurn: gameState.turn,
        wakeTurn: card.id === 'm_ice_dragon_1000' ? gameState.turn + 1 : gameState.turn
      };
      ai.monsters[zoneIdx] = mon;
      if (isRule('toll')) dealDamage('opp', 500);
      if (gameState.over) return;
      playSfx('summon');
      showBanner(`🤖 ĐỐI THỦ TRIỆU HỒI ${mon.name.toUpperCase()}!`, 'red');
      updateUI();
      checkChainWindow('onSummon', { monster: mon, zoneIdx, owner: 'opp' }, negated => {
        if (!negated && ai.monsters[zoneIdx] === mon) triggerOnSummonEffect(mon, 'opp');
        updateUI();
        aiNext(done, 500);
      });
    }

    function aiSetTraps(level) {
      const ai = gameState.opp;
      const prio = ['t_mirror_force', 't_aether_barrier', 't_trap_hole', 't_royal_decree', 's_quick_shield', 't_scale_power'];
      const traps = ai.hand.filter(c => c.type === 'trap' || c.id === 's_quick_shield');
      if (level !== 'normal') traps.sort((a, b) => prio.indexOf(a.id) - prio.indexOf(b.id));
      for (const t of traps.slice(0, { normal: 1, hard: 2, expert: 5 }[level])) {
        const slot = ai.st.indexOf(null);
        if (slot === -1) break;
        ai.hand.splice(ai.hand.indexOf(t), 1);
        ai.st[slot] = { ...t, setTurn: gameState.turn };
      }
    }

    // Chọn cặp (quái tấn công, mục tiêu) tốt nhất; boost = ATK được cộng thêm
    function aiBestAttack(level, boost = 0) {
      let best = null;
      const foes = gameState.me.monsters;
      gameState.opp.monsters.forEach((a, i) => {
        if (!a || a.pos !== 'ATK' || !a.canAttack || a.attacksLeft <= 0 || (a.wakeTurn && gameState.turn < a.wakeTurn)) return;
        const atk = getEffectiveAtk(a, 'opp') + boost;
        const consider = (j, score) => { if (!best || score > best.score) best = { i, j, score, a }; };
        if (!foes.some(Boolean)) return consider(null, (atk >= gameState.me.lp ? 1e6 : 0) + atk);
        foes.forEach((m, j) => {
          if (!m) return;
          const isAtk = m.pos === 'ATK';
          const val = isAtk ? getEffectiveAtk(m, 'me') : getEffectiveDef(m);
          const power = atk + (a.id === 'm_shadow_blade' && isAtk && val > atk ? 300 : 0);
          if (level === 'normal') { if (power >= val) consider(j, -val); return; }
          // Khó trở lên: hạ con nguy hiểm nhất mà vẫn thắng được, dùng quái vừa đủ mạnh
          const trade = level === 'expert' && isAtk && power === val && m.atk >= 2000;
          if (power <= val && !trade) return;
          const damage = isAtk && m.id !== 'm_decoy_scarecrow' ? power - val : 0;
          consider(j, (level === 'expert' && damage >= gameState.me.lp ? 1e6 : 0) + m.atk * 2 + damage - power * 0.1);
        });
      });
      return best;
    }

    function aiAttackStep(level) {
      if (!gameState || gameState.over) return;
      let pick = aiBestAttack(level);
      if (level === 'expert') {
        // Dùng bài tăng ATK nếu nhờ đó hạ được con mạnh hơn hoặc kết liễu
        const card = gameState.opp.hand.find(c => c.id === 's_aether_burst' || c.id === 's_quick_shield');
        const amount = card?.id === 's_aether_burst' ? 600 : 500;
        const boosted = card && aiBestAttack(level, amount);
        if (boosted && (!pick || boosted.score > pick.score + 1000)) {
          return aiBoost(card, boosted.a, amount, () => aiNext(() => aiAttackStep(level)));
        }
      }
      if (!pick) return finishAITurn();
      executeAttack('opp', pick.i, 'me', pick.j);
      aiNext(() => aiAttackStep(level), 900);
    }

    function finishAITurn() {
      if (!gameState || gameState.over) return;
      if (gameState.aiLevel === 'expert') {
        monsOf('opp').forEach(m => { if (m.pos === 'ATK' && getEffectiveDef(m) > getEffectiveAtk(m, 'opp') && strongestFoe() > getEffectiveAtk(m, 'opp')) m.pos = 'DEF'; });
      }
      gameState.turn++;
      gameState.activeSide = 'me';
      gameState.phase = 'MAIN';

      processStartOfTurnEffects('me');
      updateUI();
      if (!gameState.over) {
        startTurnTimer();
        showBanner(`⚡ LƯỢT ${gameState.turn} CỦA BẠN!`, 'gold');
        setHint('Lượt của bạn! Triệu hồi quái vật hoặc kích hoạt Phép/Bẫy.');
      }
    }

    // ==================== ENDGAME & REWARDS ====================
    async function endGame(winnerSide, reason) {
      if (gameState.over) return;
      gameState.over = true;
      gameState.winner = winnerSide;
      stopTurnTimer();
      stopCriticalAlert();
      updateUI();

      if (gameState.isOnline) {
        await syncOnlineState();
      }

      const didWin = winnerSide === 'me';
      triggerEndgameModal(didWin, reason);
    }

    async function triggerEndgameModal(didWin, reason) {
      const modal = document.getElementById('modal-endgame');
      if (!modal.classList.contains('hidden')) return;

      if (gameState?.isOnline && countedRoom !== currentRoomId) {
        countedRoom = currentRoomId;
        playerProfile.onlineMatches = (playerProfile.onlineMatches || 0) + 1;
        if (didWin) playerProfile.onlineWins = (playerProfile.onlineWins || 0) + 1;
      }
      const rewards = await grantMatchRewards(didWin);

      document.getElementById('endgame-icon').textContent = didWin ? '🏆' : '💀';
      const titleEl = document.getElementById('endgame-title');
      titleEl.textContent = didWin ? 'VICTORY!' : 'THẤT BẠI!';
      titleEl.className = didWin
        ? 'font-epic text-3xl sm:text-4xl font-black text-amber-300 victory-title-anim'
        : 'font-epic text-3xl sm:text-4xl font-black text-rose-400';

      document.getElementById('endgame-desc').textContent = reason;

      const rewardBox = document.getElementById('endgame-rewards');
      if (rewards) {
        rewardBox.innerHTML = `
          <div>🎁 Phần Thưởng Trận Đấu (${didWin ? 'Thắng' : 'Thua'}):</div>
          <div class="text-sm text-amber-300">
            +${rewards.goldEarned} 🪙 Vàng &nbsp;•&nbsp; +${rewards.rubyEarned} 💎 Ruby &nbsp;•&nbsp; +${rewards.xpEarned} ✨ XP
          </div>
          ${rewards.levelsGained > 0 ? `<div class="text-emerald-300 font-black animate-bounce">🎉 CHÚC MỪNG THĂNG CẤP: LÊN LV.${playerProfile.level}!</div>` : ''}
        `;
      } else {
        rewardBox.innerHTML = '';
      }

      playSfx(didWin ? 'victory_fanfare' : 'damage');
      modal.classList.remove('hidden');
    }

    window.surrenderNow = function() {
      closeModal('modal-info');
      if (gameState) endGame('opp', 'Bạn đã chủ động đầu hàng.');
    };

    window.confirmQuitMatch = function() {
      showInfoModal('Kết Thúc Trận', 'Rời trận đấu với máy? Trận này không tính thắng thua và không có thưởng.',
        `<button onclick="closeModal('modal-info')" class="px-3.5 py-2 rounded-xl bg-slate-800 text-xs font-bold">Đấu Tiếp</button>
         <button onclick="quitMatch()" class="px-3.5 py-2 rounded-xl bg-rose-600 text-white text-xs font-bold">Kết Thúc</button>`);
    };
    window.quitMatch = function() {
      if (gameState) gameState.over = true;
      stopTurnTimer();
      stopCriticalAlert();
      document.querySelectorAll('[id^=modal-]:not([id$=-box])').forEach(m => m.classList.add('hidden'));
      showScreen('menu');
    };

    // Bộ hẹn giờ của AI chỉ chạy nếu vẫn đúng trận đó
    function aiLater(fn, ms) {
      const match = gameState;
      setTimeout(() => { if (gameState === match && !match.over) fn(); }, ms);
    }

    window.confirmSurrender = function() {
      showInfoModal(
        'Xác Nhận Đầu Hàng',
        'Bạn có chắc chắn muốn đầu hàng trận đấu này không?',
        `<button onclick="closeModal('modal-info')" class="px-3.5 py-2 rounded-xl bg-slate-800 text-xs font-bold">Tiếp Tục Đấu</button>
         <button onclick="surrenderNow()" class="px-3.5 py-2 rounded-xl bg-rose-600 text-white text-xs font-bold">Đầu Hàng</button>`
      );
    };

    // ==================== RENDERING UI ====================
    function getCardFrameClass(card) {
      if (card.type === 'monster') {
        if (card.element === 'Băng') return 'frame-monster-ice';
        return card.level >= 5 ? 'frame-monster-tribute' : 'frame-monster-normal';
      }
      if (card.type === 'spell') return 'frame-spell';
      return 'frame-trap';
    }

    function renderCardLarge(card) {
      return `
        <div class="rounded-2xl p-3.5 border-2 ${getCardFrameClass(card)} shadow-xl text-white space-y-2">
          <div class="flex items-center justify-between">
            <span class="font-epic font-bold text-sm">${card.name}</span>
            <span class="px-2 py-0.5 rounded bg-black/50 text-[11px] font-bold">
              ${card.type === 'monster' ? `⭐${card.level} • ${card.element}` : card.subType}
            </span>
          </div>
          ${card.type === 'monster' ? `<div class="text-[10px] text-amber-200 font-semibold">Hệ ${card.element} - Chủng tộc: ${card.tribe}</div>` : ''}
          <div class="h-24 rounded-xl overflow-hidden border border-black/40 bg-slate-950">${card.art}</div>
          <p class="text-xs bg-black/45 p-2.5 rounded-xl leading-relaxed text-slate-100">${card.desc}</p>
          ${card.type === 'monster' ? `
            <div class="flex justify-between font-extrabold text-xs bg-black/55 px-3 py-1.5 rounded-xl">
              <span class="text-amber-300">ATK / ${shown(card).atk}</span>
              <span class="text-sky-300">DEF / ${shown(card).def}</span>
            </div>` : ''}
        </div>
      `;
    }

    function renderHandCard(card, idx) {
      const animClass = card._justDrawn ? 'card-draw-anim' : '';
      if (card._justDrawn) delete card._justDrawn;

      return `
        <div onclick="onHandCardClick(${idx})" class="duel-card ${animClass} cursor-pointer w-28 sm:w-32 shrink-0 rounded-xl p-1.5 border-2 ${getCardFrameClass(card)} shadow-lg flex flex-col justify-between gap-1">
          <div class="flex items-center justify-between gap-1">
            <span class="font-bold text-[10px] text-white truncate">${card.name}</span>
            <span class="text-[9px] font-black bg-black/50 px-1 rounded text-amber-200 shrink-0">
              ${card.type === 'monster' ? `⭐${card.level}` : (card.subType === 'Phép Nhanh' ? '⚡' : '✦')}
            </span>
          </div>
          <div class="h-12 rounded-lg overflow-hidden border border-black/40 bg-slate-950">${card.art}</div>
          <p class="text-[8.5px] leading-tight text-slate-100 line-clamp-2 bg-black/35 p-1 rounded">${card.desc}</p>
          <div class="flex items-center justify-between text-[9px] font-extrabold bg-black/50 px-1.5 py-0.5 rounded">
            ${card.type === 'monster'
              ? `<span class="text-amber-300">A:${shown(card).atk}</span><span class="text-sky-300">D:${shown(card).def}</span>`
              : `<span class="text-emerald-200 truncate">${card.subType}</span>`
            }
          </div>
        </div>
      `;
    }

    function renderMonsterZoneCard(m, side, idx) {
      if (!m) {
        const canDirect = side === 'opp' && isMyTurn() && gameState.phase === 'BATTLE' && gameState.selectedAttackerIdx !== null && !gameState.opp.monsters.some(Boolean);
        return `
          <div ${side === 'opp' ? `onclick="onOppMonsterZoneClick(${idx})"` : ''} class="board-zone ${canDirect ? 'targetable' : ''} h-20 sm:h-24 rounded-xl flex items-center justify-center text-[10px] text-slate-600 font-semibold">
            ${canDirect ? '⚔️ ĐÁNH TRỰC TIẾP' : 'QUÁI VẬT'}
          </div>
        `;
      }

      const effAtk = getEffectiveAtk(m, side);
      const effDef = getEffectiveDef(m);
      const isSelected = side === 'me' && gameState.selectedAttackerIdx === idx;
      const isTargetable = side === 'opp' && isMyTurn() && gameState.phase === 'BATTLE' && gameState.selectedAttackerIdx !== null;
      const isSleeping = m.wakeTurn && gameState.turn < m.wakeTurn;

      return `
        <div onclick="${side === 'me' ? `onMyMonsterClick(${idx})` : `onOppMonsterZoneClick(${idx})`}"
          class="board-zone ${isSelected ? 'attacker-selected' : ''} ${isTargetable ? 'targetable' : ''} cursor-pointer h-20 sm:h-24 rounded-xl p-1.5 border-2 ${getCardFrameClass(m)} flex flex-col justify-between relative overflow-hidden">
          <div class="flex items-center justify-between gap-1">
            <span class="font-bold text-[10px] text-white truncate">${m.name}</span>
            <span class="px-1 rounded text-[8px] font-black ${m.pos === 'ATK' ? 'bg-rose-600 text-white' : 'bg-sky-600 text-white'}">
              ${isSleeping ? '💤' : m.pos}
            </span>
          </div>
          <div class="h-8 sm:h-10 rounded overflow-hidden border border-black/30 ${m.pos === 'DEF' ? 'rotate-90 scale-75' : ''}">${m.art}</div>
          <div class="flex justify-between text-[9px] font-black bg-black/60 px-1.5 py-0.5 rounded">
            <span class="text-amber-300">A:${effAtk}</span>
            <span class="text-sky-300">D:${effDef}</span>
          </div>
        </div>
      `;
    }

    function renderSTZoneCard(card, side, idx) {
      if (!card) {
        return `<div class="board-zone h-10 sm:h-12 rounded-xl flex items-center justify-center text-[9px] text-slate-600 font-semibold">PHÉP / BẪY</div>`;
      }
      return `
        <div onclick="${side === 'me' ? `inspectMySetCard(${idx})` : ''}" class="cursor-pointer h-10 sm:h-12 rounded-xl border-2 frame-facedown flex items-center justify-center px-1.5 shadow">
          <span class="text-[9px] font-bold text-indigo-200 truncate">
            ${side === 'me' ? `🔮 ${card.name}` : '🔮 Bài Úp'}
          </span>
        </div>
      `;
    }

    function updateUI() {
      if (!gameState) return;
      document.getElementById('btn-quit-match').classList.toggle('hidden', !!gameState.isOnline);

      document.getElementById('my-lp').textContent = gameState.me.lp;
      document.getElementById('opp-lp').textContent = gameState.opp.lp;
      document.getElementById('my-deck-count').textContent = gameState.me.deck.length;
      document.getElementById('opp-deck-count').textContent = gameState.opp.deck.length;
      document.getElementById('my-grave-count').textContent = gameState.me.grave.length;

      document.getElementById('opp-name').textContent = gameState.opp.name;
      setAvatar(document.getElementById('opp-avatar'), gameState.opp.avatar || '🤖');
      const oppBadgeSlot = document.getElementById('opp-badge-slot');
      if (oppBadgeSlot) oppBadgeSlot.innerHTML = getBadgeHtml(gameState.opp.badge);

      document.getElementById('my-duel-name').textContent = gameState.me.name;
      setAvatar(document.getElementById('my-duel-avatar'), gameState.me.avatar);
      const myDuelBadge = document.getElementById('my-duel-badge');
      if (myDuelBadge) myDuelBadge.innerHTML = getBadgeHtml(gameState.me.badge);


      const turnEl = document.getElementById('turn-indicator');
      turnEl.textContent = `LƯỢT ${gameState.turn} • ${isMyTurn() ? (gameState.phase === 'MAIN' ? 'BẠN (PHA CHÍNH)' : 'BẠN (CHIẾN ĐẤU)') : gameState.opp.name.toUpperCase()}`;

      const ruleEl = document.getElementById('active-rule-banner');
      ruleEl.textContent = gameState.ruleShift
        ? `🎲 Luật Biến Dị: ${gameState.ruleShift.name} — ${gameState.ruleShift.desc}`
        : (gameState.isOnline ? `🌐 Phòng Online: ${currentRoomId} • Bộ 40 Lá` : 'Thể thức: Đấu Chuẩn (Bộ 40 Lá)');

      document.getElementById('field-spell-name').textContent = gameState.fieldSpell ? gameState.fieldSpell.name : 'Trống';

      const sumPill = document.getElementById('summon-status-pill');
      sumPill.textContent = gameState.me.normalSummoned ? '⏳ Triệu hồi thường: Đã dùng' : '✨ Triệu hồi thường: Sẵn sàng';
      sumPill.className = gameState.me.normalSummoned
        ? 'px-2.5 py-1 rounded-lg bg-slate-800 border border-slate-700 text-slate-400 font-bold text-[11px]'
        : 'px-2.5 py-1 rounded-lg bg-emerald-950/70 border border-emerald-500/40 text-emerald-300 font-bold text-[11px]';

      document.getElementById('btn-phase-battle').disabled = !isMyTurn() || gameState.phase !== 'MAIN';
      document.getElementById('btn-phase-battle').classList.toggle('opacity-40', !isMyTurn() || gameState.phase !== 'MAIN');
      document.getElementById('btn-end-turn').disabled = !isMyTurn();
      document.getElementById('btn-end-turn').classList.toggle('opacity-40', !isMyTurn());

      const oppHandEl = document.getElementById('opp-hand');
      oppHandEl.innerHTML = gameState.opp.hand.map(() =>
        `<div class="w-8 sm:w-9 h-10 sm:h-12 rounded-lg border frame-facedown shadow flex items-center justify-center text-[10px] text-indigo-300">✦</div>`
      ).join('');

      document.getElementById('opp-st-zones').innerHTML = gameState.opp.st.map((c, i) => renderSTZoneCard(c, 'opp', i)).join('');
      document.getElementById('opp-monster-zones').innerHTML = gameState.opp.monsters.map((m, i) => renderMonsterZoneCard(m, 'opp', i)).join('');
      document.getElementById('my-monster-zones').innerHTML = gameState.me.monsters.map((m, i) => renderMonsterZoneCard(m, 'me', i)).join('');
      document.getElementById('my-st-zones').innerHTML = gameState.me.st.map((c, i) => renderSTZoneCard(c, 'me', i)).join('');

      document.getElementById('my-hand').innerHTML = gameState.me.hand.map((c, i) => renderHandCard(c, i)).join('');
    }

    function setHint(text) {
      const el = document.getElementById('action-hint');
      if (el) el.textContent = text;
    }

    // ==================== GALLERY & INSPECTORS ====================
    window.openGallery = function() {
      showScreen('gallery');
      filterGallery('all');
    };

    window.filterGallery = function(type) {
      const grid = document.getElementById('gallery-grid');
      const cards = CARD_DB.filter(c => {
        if (type === 'all') return true;
        if (type === 'new') return c.isNew;
        return c.type === type;
      });
      grid.innerHTML = cards.map(c => renderCardLarge(c)).join('');
    };

    window.inspectMySetCard = function(idx) {
      const c = gameState.me.st[idx];
      if (!c) return;
      showInfoModal(`Bài Úp: ${c.name}`, `<p>${c.desc}</p><p class="text-amber-300 mt-2">Sẽ tự động mở cửa sổ kích hoạt khi đối thủ hành động phù hợp!</p>`);
    };

    window.inspectFieldSpell = function() {
      if (!gameState.fieldSpell) return;
      showInfoModal(`Bài Sân Đấu: ${gameState.fieldSpell.name}`, `<p>${gameState.fieldSpell.desc}</p>`);
    };

    window.openGraveyardModal = function() {
      const list = gameState.me.grave.length
        ? gameState.me.grave.map(c => `<div class="p-2 rounded-lg bg-slate-950 border border-slate-800 flex justify-between"><b>${c.name}</b><span class="text-slate-400">${c.type === 'monster' ? `ATK ${c.atk}` : c.subType}</span></div>`).join('')
        : '<p class="text-slate-400">Mộ bài hiện đang trống.</p>';
      showInfoModal(`Mộ Bài Của Bạn (${gameState.me.grave.length})`, list);
    };

    // ==================== MINIGAME: BLIND STAT CLASH ====================

    // ==================== NAVIGATION & MODALS ====================
    window.showScreen = function(name) {
      if (name !== 'duel') {
        stopTurnTimer();
        stopCriticalAlert();
      }
      ['login', 'menu', 'deckbuilder', 'online', 'duel', 'gallery'].forEach(s => {
        document.getElementById(`screen-${s}`).classList.toggle('hidden', s !== name);
      });
    };

    window.openModal = function(id) {
      document.getElementById(id).classList.remove('hidden');
    };

    window.closeModal = function(id) {
      document.getElementById(id).classList.add('hidden');
    };

    function showInfoModal(title, bodyHtml, actionsHtml = null) {
      document.getElementById('info-modal-title').textContent = title;
      document.getElementById('info-modal-body').innerHTML = bodyHtml;
      document.getElementById('info-modal-actions').innerHTML = actionsHtml ||
        `<button onclick="closeModal('modal-info')" class="px-4 py-2 rounded-xl bg-amber-500 text-slate-950 font-bold text-xs">Đóng</button>`;
      openModal('modal-info');
    }

    restoreSession();
  </script>
</body>
</html>
 
 
