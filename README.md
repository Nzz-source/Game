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
.el-card.el-hoa { background: linear-gradient(160deg, #dc2626, #450a0a) !important; border-color: #f87171 !important; }
.el-card.el-thuy { background: linear-gradient(160deg, #2563eb, #0b1b4d) !important; border-color: #60a5fa !important; }
.el-card.el-tho { background: linear-gradient(160deg, #92602c, #3b2410) !important; border-color: #d6a15f !important; }
.el-card.el-phong { background: linear-gradient(160deg, #15803d, #052e16) !important; border-color: #4ade80 !important; }
.el-card.el-quang { background: linear-gradient(160deg, #b8960b, #5c4a05) !important; border-color: #fde047 !important; }
.el-card.el-am { background: linear-gradient(160deg, #1c1826, #030305) !important; border-color: #6b5b8a !important; }
.el-card.el-bang { background: linear-gradient(160deg, #0891b2, #0c3b4a) !important; border-color: #a5f3fc !important; }
.el-card.el-thuong { background: linear-gradient(160deg, #6b7280, #27272a) !important; border-color: #d1d5db !important; }
.zone-locked { border: 2px solid #ef4444 !important; background: #450a0a !important; }
.zone-locked::after { content: ' 🔒'; }
body.inked :is(#my-hand, #my-monster-zones, #opp-monster-zones, #my-st-zones) > * > * { visibility: hidden; }
body.inked :is(#my-hand, #my-monster-zones, #my-st-zones) > * { background: #05050a !important; border-color: #4c1d95 !important; }
body.inked #modal-action-box > :first-child { filter: blur(12px); }
/* Lá bài bay nhẹ ở nền sảnh */
#float-cards { position: fixed; inset: 0; z-index: -1; overflow: hidden; pointer-events: none; }
#float-cards > div { position: absolute; width: 96px; height: 136px; padding: 6px; border-radius: 10px; border-width: 2px; border-style: solid; opacity: .5;
box-shadow: 0 10px 30px rgba(0,0,0,.6); animation: float-card var(--time) ease-in-out var(--delay) infinite alternate; }
#float-cards span { display: block; height: 70px; overflow: hidden; border-radius: 6px; }
#float-cards b { display: block; margin-top: 6px; font-size: 9px; line-height: 1.25; color: #fff; text-align: center; }
@keyframes float-card { from { transform: translateY(-14px) rotate(var(--tilt)); } to { transform: translateY(18px) rotate(calc(var(--tilt) * -0.5)); } }
body.in-duel #float-cards { display: none; }
@media (max-width: 900px) { #float-cards > div { width: 66px; height: 94px; opacity: .22; } #float-cards span { height: 46px; } #float-cards b { font-size: 7px; } }
@media (prefers-reduced-motion: reduce) { #float-cards > div { animation: none; transform: rotate(var(--tilt)); } }
/* Sân đấu theo chủ đề */
#arena-fx { position: fixed; inset: 0; z-index: -1; overflow: hidden; pointer-events: none; display: none; }
body.in-duel #arena-fx { display: block; }
#arena-fx span { position: absolute; top: -8%; animation: arena-drift linear infinite; opacity: .85; }
#arena-fx.rise span { animation-direction: reverse; }
#arena-fx b { position: absolute; left: 0; right: 0; top: 40%; text-align: center; font-size: clamp(22px, 6vw, 64px); color: #fff3b0; opacity: .5; text-shadow: 0 0 18px #f59e0b; top: auto; bottom: 6px; }
@keyframes arena-drift { from { transform: translateY(0) rotate(0); } to { transform: translateY(120vh) rotate(220deg); } }
body.in-duel[data-arena] { background: var(--arena-bg) !important; }
/* chỉ tô 3 khung: thanh trên (2), sàn đấu (4), khu bài của bạn (5) */
body.in-duel[data-arena] #screen-duel > :is(:nth-child(2), :nth-child(4), :nth-child(5)) { background: var(--arena-panel) !important; border: 2px solid var(--arena-line) !important; box-shadow: 0 0 22px var(--arena-glow), inset 0 0 40px rgba(255,255,255,.07); }
body.in-duel[data-arena] #screen-duel > :nth-child(4) { background: var(--arena-pattern), var(--arena-panel) !important; }
body.in-duel[data-arena] :is(#my-monster-zones, #opp-monster-zones, #my-st-zones, #opp-st-zones) > * { border-color: var(--arena-line) !important; background-color: rgba(0,0,0,.28); color: #fff !important; }
body.in-duel[data-arena] :is(#my-monster-zones, #opp-monster-zones, #my-st-zones, #opp-st-zones) > * * { text-shadow: 0 1px 3px #000; }
body.in-duel[data-arena] :is(#my-monster-zones, #opp-monster-zones, #my-st-zones, #opp-st-zones) > * > span:only-child { color: #fff !important; opacity: .85; }
body.in-duel[data-arena="tet2027"] #screen-duel > :nth-child(3)::after { content: '🎆 HAPPY NEW YEAR 2027'; align-self: center; margin-left: 14px; padding: 4px 12px; border-radius: 999px; background: #7c0d18; border: 2px solid #ffd75e; color: #ffe89a; font-weight: 900; font-size: 13px; }
body.in-duel[data-arena] #screen-duel > :nth-child(2) > :nth-child(2) { background: rgba(10,10,20,.7); border-radius: 14px; padding: 4px 10px; }
body.in-duel[data-arena] header { background: rgba(10,10,20,.82) !important; }
@media (prefers-reduced-motion: reduce) { #arena-fx span { display: none; } }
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
<button onclick="toggleMusic()" id="btn-music" class="px-2.5 py-1.5 rounded-lg bg-slate-800/90 hover:bg-slate-700 text-xs font-medium border border-slate-700 transition">🎵 Nhạc</button>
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
<h2 class="font-epic text-3xl sm:text-5xl font-black text-white drop-shadow-[0_4px_24px_rgba(245,158,11,0.35)]">
ĐẤU TRƯỜNG HUYỀN THOẠI
</h2>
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
<span class="px-2 py-0.5 rounded-md bg-indigo-500/25 text-indigo-300 text-[10px] font-extrabold uppercase">Kho <span class="pool-count">165</span> Lá</span>
<span class="text-xl">🃏</span>
</div>
<h3 class="font-epic text-base font-bold text-white mb-1 group-hover:text-indigo-300">Xây Dựng Bộ Bài</h3>
<p class="text-slate-300 text-xs leading-relaxed">
Tùy chỉnh đúng 40 lá bài từ kho <span class="pool-count">165</span> thẻ chiến thuật để mang vào trận đấu.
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
<button id="btn-friends" onclick="openFriends()" class="px-3.5 py-2 rounded-xl bg-indigo-500/20 border border-indigo-400/40 text-indigo-200 text-xs font-bold">👥 Bạn Bè</button>
<button onclick="openProfile()" class="px-3.5 py-2 rounded-xl bg-sky-500/20 border border-sky-500/40 text-sky-200 text-xs font-bold">👤 Hồ Sơ</button>
<button onclick="openCheckin()" class="px-3.5 py-2 rounded-xl bg-emerald-500/20 border border-emerald-500/40 text-emerald-200 text-xs font-bold">📅 Điểm Danh</button>
<button onclick="openCasino()" class="px-3.5 py-2 rounded-xl bg-amber-500/20 border border-amber-500/40 text-amber-200 text-xs font-bold">
🎰 Sòng Bài May Rủi
</button>
<button onclick="openGallery()" class="px-3.5 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 border border-slate-600 text-slate-200 text-xs font-bold transition">
📚 Thư Viện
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
<h3 class="font-bold text-sm text-amber-300">Kho Thẻ Bài</h3>
<div class="flex flex-wrap gap-1.5">
<button onclick="filterDeckPool('all')" class="px-2.5 py-1 rounded-lg bg-amber-500 text-slate-950 text-[11px] font-bold">Tất Cả</button>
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
<h2 class="font-epic text-2xl font-bold text-amber-300">Thư Viện <span class="all-count">170</span> Thẻ Bài Aether Duel</h2>
<p class="text-xs text-slate-400">Khám phá toàn bộ quái thú (bao gồm Hệ Băng, Vị Vua Bất Tử, Kẻ Cuồng Chiến...), phép thuật và cạm bẫy.</p>
</div>
<div class="flex flex-wrap gap-2">
<button onclick="filterGallery('all')" class="px-3 py-1.5 rounded-lg bg-amber-500 text-slate-950 text-xs font-bold">Tất Cả (<span class="all-count">170</span>)</button>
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
<div style="max-height:60vh;max-height:60dvh;overflow-y:auto" class="space-y-4"><div id="shop-items-grid" class="grid grid-cols-1 sm:grid-cols-2 gap-3.5"></div><div id="shop-arenas"></div></div>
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
<button type="button" id="profile-id" onclick="copyMyId()" class="px-3 py-1 rounded-lg bg-slate-950 border border-sky-500/50 text-sky-300 text-xs font-bold"></button>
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
arena: playerProfile.arena || '',
ownedArenas: playerProfile.ownedArenas || [],
extraDeck: sanitizeExtra(playerProfile.extraDeck),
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
extraDeck: data.extraDeck,
arena: data.arena || '',
ownedArenas: data.ownedArenas || [],
onlineMatches: data.onlineMatches || 0,
onlineWins: data.onlineWins || 0,
checkinDay: data.checkinDay || 0,
checkinDate: data.checkinDate || '',
customDeck: (Array.isArray(data.customDeck) && data.customDeck.length === 40) ? sanitizeDeck(data.customDeck) : sanitizeDeck(DEFAULT_DECK_40)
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
const pool = CARD_DB.filter(c => !c.extra).flatMap(c => Array(maxCopies(c.id)).fill(c.id));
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
// Dựng bộ bài AI từ toàn bộ kho lá: theo một hệ chủ đạo, mỗi trận một khác
const THEMES = ['Hỏa', 'Thủy', 'Thổ', 'Phong', 'Quang', 'Ám', 'Băng'];
const themeOf = c => c.type === 'monster' ? c.element : (`${c.name} ${c.desc}`.match(/Hỏa|Thủy|Thổ|Phong|Quang|Ám|Băng/) || [null])[0];
function aiBuild(theme, smart, seeds = []) {
const deck = [], count = {};
const add = (id, n) => {
for (; n > 0 && deck.length < 40 && (count[id] || 0) < maxCopies(id) && CARD_DB.some(c => c.id === id); n--) { deck.push(id); count[id] = (count[id] || 0) + 1; }
};
seeds.forEach(id => add(id, 2));
// Siêu Khó chuộng lá mạnh và có kỹ năng, Khó chọn thoáng hơn
const score = c => (themeOf(c) === theme ? 1500 : 0) + Math.random() * (smart ? 900 : 2500) +
(smart && c.type === 'monster' ? c.atk + c.def / 3 + (SKILLS[c.name] ? 400 : 0) : 0);
const fill = (test, total) => {
const have = () => deck.map(id => CARD_DB.find(c => c.id === id)).filter(test).length;
CARD_DB.filter(c => !c.extra && test(c) && (c.type === 'monster' || !themeOf(c) || themeOf(c) === theme))
.map(c => [score(c), c]).sort((x, y) => y[0] - x[0])
.forEach(([, c]) => { const room = total - have(); if (room > 0) add(c.id, Math.min(room, 2)); });
};
fill(c => c.type === 'monster' && c.level <= 5, 22);
fill(c => c.type === 'monster' && c.level === 6, 3);
fill(c => c.type === 'monster' && c.level >= 7, 1);
fill(c => c.type === 'spell', 8);
fill(c => c.type === 'trap', 6);
return fillDeck(deck.map(id => [id, 1]).reduce((l, [id]) => { const e = l.find(x => x[0] === id); if (e) e[1]++; else l.push([id, 1]); return l; }, []));
}
function aiDeck(level, playerIds) {
const theme = THEMES[Math.floor(Math.random() * THEMES.length)];
if (level === 'expert') {
const cards = playerIds.map(cloneCard), num = f => cards.filter(f).length;
const seeds = ['s_lightning_strike', 's_pot_greed', 't_mirror_force'];
const counters = [
[num(c => c.type === 'trap'), ['m_wind_falcon', 'm_chaos_emperor', 's_twin_cyclone']],
[num(c => c.type === 'spell'), ['n_t1', 'n_t8']],
[num(c => c.type === 'monster' && c.atk >= 1500), ['t_trap_hole', 'n_t5']],
[num(c => c.type === 'monster' && c.level <= 5), ['s_hypnosis', 't_aether_barrier']]
].sort((x, y) => y[0] - x[0]);
return build40CardDeck(aiBuild(theme, true, [...seeds, ...counters.slice(0, 2).flatMap(x => x[1])]));
}
if (level === 'hard') {
// 7 bộ theo hệ + 3 bộ dựng sẵn
const pick = Math.floor(Math.random() * (THEMES.length + HARD_DECKS.length));
return build40CardDeck(pick < THEMES.length ? aiBuild(THEMES[pick], false) : fillDeck(three(HARD_DECKS[pick - THEMES.length])));
}
return build40CardDeck(DEFAULT_DECK_40);
}
// Mỗi lựa chọn là một thanh ngang, xếp từ trên xuống và cuộn được trong khung
function openPicker(title, items) {
showInfoModal(title, '', '<div class="w-full flex flex-col gap-2 text-left" style="max-height:60vh;max-height:60dvh;overflow-y:auto">' +
items.map(([label, js]) => `<button onclick="${js}" style="flex:none" class="w-full px-3.5 py-2 rounded-xl bg-slate-800 border border-slate-600 text-white text-sm font-bold text-left">${label}</button>`).join('') +
`<button onclick="closeModal('modal-info')" style="flex:none" class="w-full px-3.5 py-2 rounded-xl text-slate-400 text-xs text-center">Hủy</button></div>`);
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
editingExtra = sanitizeExtra(playerProfile.extraDeck);
showScreen('deckbuilder');
renderDeckBuilder();
renderExtraDeck();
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
if (c.extra) return false;
if (currentDeckPoolFilter === 'all') return true;
if (currentDeckPoolFilter === 'new') return c.isNew;
return c.type === currentDeckPoolFilter;
});
filtered.forEach(c => {
const inDeckCount = counts[c.id] || 0;
const el = document.createElement('div');
el.className = `cursor-pointer rounded-xl p-2 border-2 ${getCardFrameClass(c)} flex flex-col justify-between gap-1 hover:scale-[1.02] transition relative`;
el.onclick = () => showCardInfo(c, [['➕ Thêm vào bộ bài', () => addCardToEditingDeck(c.id)]]);
el.innerHTML = `
<div class="flex items-center justify-between gap-1">
<span class="font-bold text-[10px] text-white truncate">${c.name}</span>
<span class="px-1.5 py-0.5 rounded bg-black/70 text-[10px] font-black ${inDeckCount >= maxCopies(c.id) ? 'text-rose-400' : 'text-amber-300'}">${inDeckCount}/${maxCopies(c.id)}</span>
</div>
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
item.onclick = () => showCardInfo(CARD_DB.find(x => x.id === id), [['➖ Bỏ khỏi bộ bài', () => removeCardFromEditingDeck(id)]]);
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
if (currentCopies >= maxCopies(cardId)) {
showInfoModal('Giới Hạn Bản Sao', 'Mỗi loại thẻ bài chỉ được phép số bản sao giới hạn (lá hạn chế: 1, lá thường: 3).');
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
playerProfile.extraDeck = [...editingExtra];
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
// ==================== BỘ BÀI CẬP NHẬT ====================
CARD_DB.push(...[{"name": "Phượng Hoàng Lửa Thiêng", "type": "monster", "element": "Hỏa", "tribe": "Thần Thú", "level": 5, "atk": 1600, "desc": "Khi triệu hồi giảm 100 ATK của quái vật đối phương", "id": "n_m0", "def": 750, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#450a0a\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">🔥</text></svg>"}, {"name": "Thủy Thần Hamafa", "type": "monster", "element": "Thủy", "tribe": "Thần Thú", "level": 5, "atk": 1650, "desc": "Tấn công lên các quái thú hệ Hỏa tăng +200 ATK (Hiệu ứng chưa hoạt động)", "id": "n_m1", "def": 800, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#082f49\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">🌊</text></svg>"}, {"name": "Hổ Táng", "type": "monster", "element": "Thổ", "tribe": "Thần Thú", "level": 5, "atk": 1700, "desc": "Khi bị tấn công tự trừ một nửa ATK để tiếp tục tồn tại trên sân (Hiệu ứng chưa hoạt động)", "id": "n_m2", "def": 600, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#422006\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">⛰️</text></svg>"}, {"name": "Lò Phản Ứng Nóng chảy", "type": "monster", "element": "Hỏa", "tribe": "Máy Móc", "level": 2, "atk": 400, "desc": "Khi có 1 quái vật máy móc bị tiêu diệt trên cả địch lẫn ta nó sẽ tăng +300 DEF (Hiệu ứng chưa hoạt động)", "id": "n_m3", "def": 1700, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#450a0a\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">🔥</text></svg>"}, {"name": "Thiên Thần Sa Ngã", "type": "monster", "element": "Ám", "tribe": "Con Người", "level": 4, "atk": 1400, "desc": "Khi tồn tại 2 lượt trên sân sẽ tự động tự chết và sẽ lôi 1 quái thú ngẫu nhiên của đối thủ xuống mộ (Hiệu ứng chưa hoạt động)", "id": "n_m4", "def": 1500, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#2e1065\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">🌑</text></svg>"}, {"name": "Chiến Binh Damat", "type": "monster", "element": "Quang", "tribe": "Con Người", "level": 3, "atk": 1200, "desc": "Cứ mỗi lượt sẽ tăng +100 ATK +100 DEF không có giới hạn tăng", "id": "n_m5", "def": 1200, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#4a3b05\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">✨</text></svg>"}, {"name": "Kẻ Đánh Cắp Ánh Sáng", "type": "monster", "element": "Ám", "tribe": "Ác Quỷ", "level": 3, "atk": 1000, "desc": "Cướp 1 lá bài ngẫu nhiên của đối thủ,Khi bị tiêu diệt sẽ lôi 1 lá của bản thân tùy chọn xuống cùng và tăng cho quái thú của bản thân +100 ATK", "id": "n_m6", "def": 500, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#2e1065\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">🌑</text></svg>"}, {"name": "Hỏa Diệm Vương", "type": "monster", "element": "Hỏa", "tribe": "Ác Quỷ", "level": 7, "atk": 2900, "desc": "Hiến tế 2 quái thú hệ Hỏa để triệu hồi,Khi triệu hồi khiến cho quái thú xung quanh giảm 50% DEF,Khiến đối thủ mất 1000 LP khi hiến tế thêm 1 quái thú hệ Hỏa trên tay hoặc trên Sân", "id": "n_m7", "def": 1600, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#450a0a\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">🔥</text></svg>"}, {"name": "Kẻ Tự Sát", "type": "monster", "element": "Hỏa", "tribe": "Con Người", "level": 3, "atk": 1100, "desc": "Khi tấn công quái thú dưới 6 sao sẽ tự hủy khiến đối thủ chết theo, Còn khi tấn công quái thú trên 6 sao sẽ khiến quái thú đó giảm -1000 ATK (Hiệu ứng chưa hoạt động)", "id": "n_m8", "def": 1500, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#450a0a\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">🔥</text></svg>"}, {"name": "Phù Thủy Già Cuỗi", "type": "monster", "element": "Quang", "tribe": "Con Người", "level": 6, "atk": 2400, "desc": "Hiến tế 2 là bài Phép trên tay để triệu hồi,Không bị ảnh hưởng bởi bài phép,bài bẫy.Mỗi lượt gây -300 LP lên đối thủ mà không cần đánh", "id": "n_m9", "def": 2200, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#4a3b05\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">✨</text></svg>"}, {"name": "Cỗ Máy Tik Tack", "type": "monster", "element": "Ám", "tribe": "Máy Móc", "level": 5, "atk": 1850, "desc": "Trong lượt kế tiếp đối thủ không thể úp bài phép hay bài bẫy.Khi bị chọn là mục tiêu tấn công sẽ khiến đối thủ bị hiệu ứng nhiễu và tự kết thúc lượt tấn công (Hiệu ứng chưa hoạt động)", "id": "n_m10", "def": 2000, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#2e1065\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">🌑</text></svg>"}, {"name": "Vĩ Nhân Cuối Cùng", "type": "monster", "element": "Ám", "tribe": "Con Người", "level": 3, "atk": 1300, "desc": "Khi triệu hồi anh ta sẽ vô hiệu tất cả hiệu ứng của quái thú của địch bất kể là gì trừ khi bị tiêu diệt (Hiệu ứng chưa hoạt động)", "id": "n_m11", "def": 1500, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#2e1065\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">🌑</text></svg>"}, {"name": "Cá Mập Săn Mồi", "type": "monster", "element": "Thủy", "tribe": "Thần Thú", "level": 5, "atk": 1650, "desc": "Khi tấn công các quái thú ở thế phòng thủ vẫn trừ trực tiếp vào điểm LP của đối thủ (Hiệu ứng chưa hoạt động)", "id": "n_m12", "def": 1400, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#082f49\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">🌊</text></svg>"}, {"name": "Tàu Ngầm Hạt Nhân", "type": "monster", "element": "Thủy", "tribe": "Máy Móc", "level": 4, "atk": 1350, "desc": "Không bị chọn là mục tiêu tấn công khi ở thế phòng thủ,trừ khi chỉ có 1 mình trên sân.Có thể hiến tế 1 quái thú Hệ Thủy để làm vật bắn tăng +600 ATK +500 DEF trong 1 lượt (Hiệu ứng chưa hoạt động)", "id": "n_m13", "def": 1750, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#082f49\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">🌊</text></svg>"}, {"name": "Sứa Điện Vực Sâu", "type": "monster", "element": "Thủy", "tribe": "Quái Vật", "level": 3, "atk": 1200, "desc": "Khi bị tiêu diệt: Trả 1 quái thú đối thủ về tay; đối thủ không được triệu hồi quái thú cùng tên ở lượt sau.", "id": "n_m14", "def": 1200, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#082f49\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">🌊</text></svg>"}, {"name": "Giao Long Sương Mù", "type": "monster", "element": "Thủy", "tribe": "Rồng", "level": 5, "atk": 1750, "desc": "Đẩy 2 quái thú về thế phòng thủ trong 2 lượt (Hiệu ứng chưa hoạt động)", "id": "n_m15", "def": 1400, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#082f49\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">🌊</text></svg>"}, {"name": "Mực đen", "type": "monster", "element": "Thủy", "tribe": "Quái Thú", "level": 6, "atk": 2000, "desc": "Hiến tế 1 quái thú để triệu hồi, Khi triệu dùng chiêu phun mực hồi chiêu khoảng 2 lượt: Khiến trong mắt đối thủ tất cả lá bài đều úp và không thể xác định quái thú (Hiệu ứng chưa hoạt động)", "id": "n_m16", "def": 2000, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#082f49\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">🌊</text></svg>"}, {"name": "Nữ Hoàng Đại Dương", "type": "monster", "element": "Thủy", "tribe": "Con người", "level": 6, "atk": 2100, "desc": "Hiến tế 1 quái thú để triệu hồi,Khi triệu dùng chiêu sóng thần hồi chiêu khoảng 2 lượt: Khiến 1 quái thú đối phương về tay đối (Hiệu ứng chưa hoạt động)", "id": "n_m17", "def": 2300, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#082f49\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">🌊</text></svg>"}, {"name": "Hộ Vệ Đảo San Hô", "type": "monster", "element": "Thủy", "tribe": "Con người", "level": 4, "atk": 1500, "desc": "Khi xung quanh có quái thú hệ thủy khả năng phòng thủ tăng +200 DEF", "id": "n_m18", "def": 2000, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#082f49\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">🌊</text></svg>"}, {"name": "Kiến Trúc Sư Đá Ngầm", "type": "monster", "element": "Thổ", "tribe": "Con người", "level": 3, "atk": 1100, "desc": "Khi triệu hồi: Đặt 1 Ấn Đá lên 1 quái thú ngẫu nhiên (mỗi Ấn chặn 1 lần bị tiêu diệt). (Hiệu ứng chưa hoạt động)", "id": "n_m19", "def": 700, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#422006\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">⛰️</text></svg>"}, {"name": "Rùa Pháo Đài", "type": "monster", "element": "Thổ", "tribe": "Thần Thú", "level": 5, "atk": 700, "desc": "Có thể tấn công khi đang ở thế Phòng Thủ (dùng chỉ số DEF thay cho ATK). (Hiệu ứng chưa hoạt động)", "id": "n_m20", "def": 1650, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#422006\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">⛰️</text></svg>"}, {"name": "Thần Núi", "type": "monster", "element": "Thổ", "tribe": "Thần", "level": 4, "atk": 1300, "desc": "Khi đối thủ tấn công quái thú phe địch,quái thú này sẽ gánh chịu thay cho (Hiệu ứng chưa hoạt động)", "id": "n_m21", "def": 1700, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#422006\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">⛰️</text></svg>"}, {"name": "Golem Đất", "type": "monster", "element": "Thổ", "tribe": "Quái vật", "level": 4, "atk": 1450, "desc": "Có kĩ năng ném đất thời gian hồi chiêu 3 lượt: Khi ném khiến đối phương giảm -200 ATK, -200 DEF (Hiệu ứng chưa hoạt động)", "id": "n_m22", "def": 1600, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#422006\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">⛰️</text></svg>"}, {"name": "Earth 001", "type": "monster", "element": "Thổ", "tribe": "Không Xác định", "level": 7, "atk": 3000, "desc": "Hiến tế 2 quái thú hệ Thổ để triệu hồi,buff thủ cho quái thủ phe mình lên +1000 DEF, giảm thủ quái thú địch xuống 0, Khi tấn công sẽ dựa vào hệ số thủ của quái thú đối phương để tấn công và trừ thẳng vào điểm gốc.", "id": "n_m23", "def": 3000, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#422006\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">⛰️</text></svg>"}, {"name": "Đống Cát Bụi", "type": "monster", "element": "Thổ", "tribe": "Không Xác Định", "level": 3, "atk": 400, "desc": "Khi bị tiêu diệt triệu hồi quái thú \"Cát\"", "id": "n_m24", "def": 0, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#422006\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">⛰️</text></svg>"}, {"name": "Cát", "type": "monster", "element": "Thổ", "tribe": "Không Xác Định", "level": 1, "atk": 0, "desc": "Không có", "id": "n_m25", "def": 0, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#422006\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">⛰️</text></svg>"}, {"name": "Bọ Cạp Hầm Mỏ", "type": "monster", "element": "Thổ", "tribe": "Quái Vật", "level": 3, "atk": 1300, "desc": "Khi triệu hồi: Hủy 1 bài Úp của đối thủ. Nếu hủy đúng Bẫy, cộng +800 DEF cho 1 quái thú Thổ.", "id": "n_m26", "def": 1200, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#422006\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">⛰️</text></svg>"}, {"name": "Cỗ Máy Nghiền Nát", "type": "monster", "element": "Thổ", "tribe": "Máy Móc", "level": 5, "atk": 1700, "desc": "Miễn nhiễm mọi hiệu ứng trừ từ bài Phép Thường. Khi đánh quái thú yếu hơn DEF của nó, tiêu diệt ngay. (Hiệu ứng chưa hoạt động)", "id": "n_m27", "def": 1800, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#422006\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">⛰️</text></svg>"}, {"name": "Ác Quỷ Hang Sâu", "type": "monster", "element": "Thổ", "tribe": "Ác Quỷ", "level": 4, "atk": 1300, "desc": "Khóa 1 ô quái thú của đối thủ khiến ô đó không thể triệu hồi quái vật cho đến khi lá này rời sân (Hiệu ứng chưa hoạt động)", "id": "n_m28", "def": 1500, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#422006\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">⛰️</text></svg>"}, {"name": "Địa Long Bọc Thép", "type": "monster", "element": "Thổ", "tribe": "Rồng", "level": 5, "atk": 1500, "desc": "Với mỗi quái thú hệ Thổ dưới mộ quái thú tăng +200 ATK", "id": "n_m29", "def": 1400, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#422006\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">⛰️</text></svg>"}, {"name": "Chế Tác Viên Thạch Anh", "type": "monster", "element": "Thổ", "tribe": "Máy Móc", "level": 4, "atk": 1400, "desc": "Biến 1 quái thú Thổ ở Mộ thành bài Trang Bị gắn vào quái thú trên sân tăng +300 ATK (Hiệu ứng chưa hoạt động)", "id": "n_m30", "def": 1700, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#422006\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">⛰️</text></svg>"}, {"name": "Sát Thủ Gió Lốc", "type": "monster", "element": "Phong", "tribe": "Chiến Binh", "level": 4, "atk": 1550, "desc": "Sau khi tấn công: Tự đẩy bản thân về tay để triệu hồi Đặc Biệt 1 quái thú Phong Cấp 4 sao trở xuống từ tay. (Hiệu ứng chưa hoạt động)", "id": "n_m31", "def": 1100, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#052e16\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">🌪️</text></svg>"}, {"name": "Ưng Thần Chớp Nhoáng", "type": "monster", "element": "Phong", "tribe": "Thần thú", "level": 4, "atk": 1450, "desc": "Liên Kích 2 lần. Nếu tấn công trực tiếp, sát thương bị giảm một nửa nhưng được rút 1 lá.", "id": "n_m32", "def": 1200, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#052e16\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">🌪️</text></svg>"}, {"name": "Pháp Sư Giông Tố", "type": "monster", "element": "Phong", "tribe": "Phù Thủy", "level": 6, "atk": 2250, "desc": "Hiến tế 1 quái thú để triệu hồi.Khi triệu hồi sẽ có kỹ năng Gió lốc hồi chiêu trong 2 lượt: Khi sử dụng đẩy 1 lá bài quái thú, bài phép tùy chọn về tay đối thủ (Hiệu ứng chưa hoạt động)", "id": "n_m33", "def": 1500, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#052e16\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">🌪️</text></svg>"}, {"name": "Phi Cơ Không Kích", "type": "monster", "element": "Phong", "tribe": "Máy Móc", "level": 3, "atk": 1100, "desc": "Khi trên sân có thể tự hủy để tiêu diệt một lá bài phép úp của đối phương,nếu đó là bài bẫy (Hiệu ứng chưa hoạt động)", "id": "n_m34", "def": 1200, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#052e16\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">🌪️</text></svg>"}, {"name": "Dực Long Siêu Thanh", "type": "monster", "element": "Phong", "tribe": "Rồng", "level": 5, "atk": 1650, "desc": "Khi bị tấn công quái thú sẽ không chết mà sẽ hấp thụ đòn đánh đó tăng +200 ATK,lượt thứ hai sẽ mất khả năng này (Hiệu ứng chưa hoạt động)", "id": "n_m35", "def": 1300, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#052e16\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">🌪️</text></svg>"}, {"name": "Thiên Thần Bão Tố", "type": "monster", "element": "Phong", "tribe": "Tiên Tộc", "level": 6, "atk": 2400, "desc": "Hiến tế 1 quái thú để triệu hồi.Khi triêu hồi sẽ có kỹ năng Hiến tế 1 lá Phong trên sân để tất cả quái thú Phong còn lại được tấn công thêm 1 lần. (Hiệu ứng chưa hoạt động)", "id": "n_m36", "def": 2000, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#052e16\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">🌪️</text></svg>"}, {"name": "Sói Tuyết", "type": "monster", "element": "Phong", "tribe": "Thần Thú", "level": 4, "atk": 1500, "desc": "Khi trên sau 2 lượt sân triệu hồi thêm một lá \"Sói Tuyết\" trên sân,khi cả hai sẽ tăng +200 ATK (Hiệu ứng chưa hoạt động)", "id": "n_m37", "def": 1100, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#052e16\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">🌪️</text></svg>"}, {"name": "Cơn Lốc Cuồng Nộ", "type": "monster", "element": "Phong", "tribe": "Không Xác Định", "level": 7, "atk": 2900, "desc": "Hiến tế 2 quái thú để triệu hồi.Khi triệu hồi: Số lần tấn công của lá này bằng số quái thú Phong bạn có trên sân (tối đa 3). (Hiệu ứng chưa hoạt động)", "id": "n_m38", "def": 2200, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#052e16\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">🌪️</text></svg>"}, {"name": "Kỵ Sĩ Chân Không", "type": "monster", "element": "Phong", "tribe": "Chiến Binh", "level": 5, "atk": 1600, "desc": "Bắt đối thủ bỏ 1 lá ngẫu nhiên trên tay.", "id": "n_m39", "def": 1500, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#052e16\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">🌪️</text></svg>"}, {"name": "Tu Sĩ Quang Minh", "type": "monster", "element": "Quang", "tribe": "Con Người", "level": 4, "atk": 1450, "desc": "Bất cứ khi nào bạn hồi LP: Gây sát thương lên đối thủ bằng 50% lượng LP vừa hồi. (Hiệu ứng chưa hoạt động)", "id": "n_m40", "def": 1300, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#4a3b05\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">✨</text></svg>"}, {"name": "Bạch Kim Tinh", "type": "monster", "element": "Quang", "tribe": "Máy Móc", "level": 5, "atk": 1700, "desc": "Khi LP bạn ≥ 5.000: Lá này sẽ không bị ảnh hưởng bởi bài phép,bẫy (Hiệu ứng chưa hoạt động)", "id": "n_m41", "def": 1200, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#4a3b05\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">✨</text></svg>"}, {"name": "Kỵ Sĩ Nava", "type": "monster", "element": "Quang", "tribe": "Chiên Binh", "level": 5, "atk": 1550, "desc": "Khi chết sẽ không mất điểm gốc, mà cộng thêm vào +1000 điểm gốc", "id": "n_m42", "def": 1500, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#4a3b05\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">✨</text></svg>"}, {"name": "Chiêu Quang Giả", "type": "monster", "element": "Quang", "tribe": "Phù Thủy", "level": 4, "atk": 1300, "desc": "Khi triệu hồi: Nếu LP bạn cao hơn đối thủ, rút 2 lá rồi đặt 1 lá từ tay xuống mộ.", "id": "n_m43", "def": 1300, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#4a3b05\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">✨</text></svg>"}, {"name": "Kỳ Lân Thánh Khiết", "type": "monster", "element": "Quang", "tribe": "Thần Thú", "level": 5, "atk": 1800, "desc": "Khi triệu hồi kỹ năng giảm -1000 LP ,khiến thời gian trôi qua 3 lượt.", "id": "n_m44", "def": 1500, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#4a3b05\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">✨</text></svg>"}, {"name": "Chiến Giáp Ultra Ultimate", "type": "monster", "element": "Quang", "tribe": "Máy Móc", "level": 6, "atk": 2100, "desc": "Hiến tế 1 quái thú để triệu hồi, Kỹ năng \"Tâm quang sinh lực\" Thời gian hồi chiêu 2 lượt: Khi kích hoạt dùng 1000 LP để tăng 1000 ATK trong 1 lượt (Hiệu ứng chưa hoạt động)", "id": "n_m45", "def": 1500, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#4a3b05\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">✨</text></svg>"}, {"name": "Bù Nhìn Quang Ảnh", "type": "monster", "element": "Quang", "tribe": "Không Xác Định", "level": 2, "atk": 700, "desc": "Khi bị tiêu diệt: Chuyển đổi toàn bộ sát thương dư thừa thành lượng LP hồi phục cho bạn. (Hiệu ứng chưa hoạt động)", "id": "n_m46", "def": 700, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#4a3b05\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">✨</text></svg>"}, {"name": "Nữ Thần Tự Do", "type": "monster", "element": "Quang", "tribe": "Tiên Tộc", "level": 5, "atk": 1750, "desc": "Hồi phục 2000 LP khi điểm gốc thấp hơn <5000 LP", "id": "n_m47", "def": 1600, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#4a3b05\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">✨</text></svg>"}, {"name": "Linh Thú Nhật Thực", "type": "monster", "element": "Quang", "tribe": "Thần Thú", "level": 4, "atk": 1300, "desc": "Mỗi lượt hồi phục +500 LP khi ở trên sân", "id": "n_m48", "def": 1400, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#4a3b05\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">✨</text></svg>"}, {"name": "Kẻ Đánh Cắp Mộ", "type": "monster", "element": "Ám", "tribe": "Con Người", "level": 3, "atk": 1200, "desc": "Khi triệu hồi: Đẩy 1 quái thú từ Mộ đối thủ sang Mộ của bạn.", "id": "n_m49", "def": 600, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#2e1065\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">🌑</text></svg>"}, {"name": "Kẻ Chiêu Hồn", "type": "monster", "element": "Ám", "tribe": "Phù Thủy", "level": 4, "atk": 1400, "desc": "Mỗi 2 lượt triệu hồi 1 lá \"Bầy Xương Khô\" (Hiệu ứng chưa hoạt động)", "id": "n_m50", "def": 500, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#2e1065\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">🌑</text></svg>"}, {"name": "Bầy Xương Khô", "type": "monster", "element": "Ám", "tribe": "Quái Thú", "level": 2, "atk": 300, "desc": "Không có", "id": "n_m51", "def": 200, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#2e1065\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">🌑</text></svg>"}, {"name": "Ký Sinh Trùng", "type": "monster", "element": "Ám", "tribe": "Sinh Vật", "level": 3, "atk": 400, "desc": "Khi được trao đổi qua tay đối thú,quái thú sẽ tự triệu hồi đặc biệt trên sân, quái thú không thể hiến tế,Mỗi lượt trên sân -500 LP (Hiệu ứng chưa hoạt động)", "id": "n_m52", "def": 300, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#2e1065\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">🌑</text></svg>"}, {"name": "Đao Phủ Màn Sương", "type": "monster", "element": "Ám", "tribe": "Con Người", "level": 5, "atk": 1700, "desc": "Mỗi khi 1 quái thú được hồi sinh từ Mộ: Phá hủy 1 lá bài bất kỳ trên sân đối thủ. (Hiệu ứng chưa hoạt động)", "id": "n_m53", "def": 1500, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#2e1065\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">🌑</text></svg>"}, {"name": "Cỗ Máy Tái Chế Hồn", "type": "monster", "element": "Ám", "tribe": "Máy Móc", "level": 5, "atk": 1600, "desc": "Hiến tế 1 quái thú trên sân xuống mộ, Để rút 1 lá Hệ Ám 6 sao lên tay (Hiệu ứng chưa hoạt động)", "id": "n_m54", "def": 600, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#2e1065\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">🌑</text></svg>"}, {"name": "Ma Đoạt Mạng", "type": "monster", "element": "Ám", "tribe": "Ma", "level": 4, "atk": 1400, "desc": "Khi bị tiêu diệt sẽ đoạt 1 phần sức sống của quái thú tấn công -500 ATK -600 DEF (Hiệu ứng chưa hoạt động)", "id": "n_m55", "def": 800, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#2e1065\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">🌑</text></svg>"}, {"name": "Hắc Long Mộ Địa", "type": "monster", "element": "Ám", "tribe": "Ác Quỷ", "level": 6, "atk": 2200, "desc": "Hiến tế 1 quái thú để triệu hồi, Với mỗi quái thú hệ Ám dưới mộ cả hai bên thì sẽ tăng +100 ATK", "id": "n_m56", "def": 2000, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#2e1065\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">🌑</text></svg>"}, {"name": "Sứ Giả Đêm Đen", "type": "monster", "element": "Ám", "tribe": "Ác Quỷ", "level": 3, "atk": 1300, "desc": "Khi ở trên sân mỗi quái thú Hệ Ám đều tăng lên +300 ATK", "id": "n_m57", "def": 400, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#2e1065\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">🌑</text></svg>"}, {"name": "Bóng Ma Lây Nhiễm", "type": "monster", "element": "Ám", "tribe": "Ma", "level": 4, "atk": 1500, "desc": "Khi bị tiêu diệt trong chiến đấu: Biến quái thú đã giết nó thành Hệ Ám và vô hiệu hóa hiệu ứng của nó vĩnh viễn. (Hiệu ứng chưa hoạt động)", "id": "n_m58", "def": 600, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#2e1065\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">🌑</text></svg>"}, {"name": "Đại Pháp Sư Tà Thuật", "type": "monster", "element": "Ám", "tribe": "Phù Thủy", "level": 6, "atk": 2400, "desc": "Hiến tế 1 quái thú để triệu hồi,Với mỗi quái thú hệ Ám bên đối thủ thì sẽ rút thêm 1 lá hồi chiêu 2 lượt cho chiêu này (Hiệu ứng chưa hoạt động)", "id": "n_m59", "def": 1500, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#2e1065\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">🌑</text></svg>"}, {"name": "Thợ Rèn Tinh Thể", "type": "monster", "element": "Băng", "tribe": "Con Người", "level": 3, "atk": 1100, "desc": "Khi triệu hồi: Gắn 1 Ấn Băng lên 1 quái thú đối thủ (quái thú có Ấn Băng bị giảm 400 ATK và không thể làm vật hiến tế). (Hiệu ứng chưa hoạt động)", "id": "n_m60", "def": 1200, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#083344\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">❄️</text></svg>"}, {"name": "Sói Băng Hoang Dã", "type": "monster", "element": "Băng", "tribe": "Thần Thú", "level": 4, "atk": 1500, "desc": "Khi tấn công quái thú có Ấn Băng: Gây sát thương gấp đôi (Hiệu ứng chưa hoạt động)", "id": "n_m61", "def": 1300, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#083344\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">❄️</text></svg>"}, {"name": "Kỵ Sĩ Tuyết Phủ", "type": "monster", "element": "Băng", "tribe": "Chiến Binh", "level": 5, "atk": 1700, "desc": "Mọi quái thú đánh lá này sẽ bị gắn 1 Ấn Băng và đóng băng 1 lượt. (Hiệu ứng chưa hoạt động)", "id": "n_m62", "def": 1400, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#083344\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">❄️</text></svg>"}, {"name": "Pháp Sư Băng Tuyết", "type": "monster", "element": "Băng", "tribe": "Phù Thủy", "level": 5, "atk": 1650, "desc": "Phá hủy toàn bộ Ấn Băng trên sân đối thủ: Cứ mỗi Ấn bị phá, gây 500 sát thương trực tiếp. (Hiệu ứng chưa hoạt động)", "id": "n_m63", "def": 1450, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#083344\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">❄️</text></svg>"}, {"name": "Yeti", "type": "monster", "element": "Băng", "tribe": "Quái Vật", "level": 6, "atk": 2400, "desc": "Hiến Tế 1 quái thú để triệu hồi. Kỹ năng đặc biệt Phủ Kỳ Băng Thời gian hồi chiêu 3 lượt: khi kích hoạt tất cả quái thú phe địch bị dính Ấn Băng (Hiệu ứng chưa hoạt động)", "id": "n_m64", "def": 2000, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#083344\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">❄️</text></svg>"}, {"name": "Nữ Hoàng Băng Giá", "type": "monster", "element": "Băng", "tribe": "Chiến Binh", "level": 7, "atk": 2900, "desc": "Hiến tế hai quái thú hệ băng để triệu hồi. Khi trên sân 3 trên 5 ô của đối thủ sẽ bị khóa và nếu có quái vật trên đó thì tiêu diệt luôn trừ khi quái thú bị tiêu diệt nếu không hiệu ứng vĩnh viễn (Hiệu ứng chưa hoạt động)", "id": "n_m65", "def": 2100, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#083344\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">❄️</text></svg>"}, {"name": "Kẻ Giả Danh", "type": "monster", "element": "Thường", "tribe": "Con Người", "level": 3, "atk": 0, "desc": "Khi triệu hồi: Sao chép Hệ, Tộc, ATK, DEF và hiệu ứng của 1 quái thú từ 5 sao trở xuống trên sân đối thủ đến khi bị tiêu diệt (Hiệu ứng chưa hoạt động)", "id": "n_m66", "def": 0, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#1f2937\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">⭐</text></svg>"}, {"name": "Lính Đánh Thuê", "type": "monster", "element": "Thường", "tribe": "Chiến Binh", "level": 4, "atk": 1300, "desc": "Khi triệu hồi sẽ mang hệ của quái thú bênh cạch (kích hoạt mọi điều kiện sân đấu/hiến tế). (Hiệu ứng chưa hoạt động)", "id": "n_m67", "def": 300, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#1f2937\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">⭐</text></svg>"}, {"name": "Khối Rubik Của Dah", "type": "monster", "element": "Thường", "tribe": "Không Xác Định", "level": 5, "atk": 1500, "desc": "Khi triệu hồi mỗi lượt sẽ có 60% giải được nếu được thì sẽ được rút thêm 1 lá,sau 2 lượt sẽ tiếp tục giải,nếu giải không được sẽ Nổ và có thể triệu hồi 1 quái thú 5 sao trở xuống để thay thế (Hiệu ứng chưa hoạt động)", "id": "n_m68", "def": 1400, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#1f2937\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">⭐</text></svg>"}, {"name": "Hợp Thể Alpha", "type": "monster", "element": "Thường", "tribe": "Không Xác Định", "level": 5, "atk": 1800, "desc": "Nếu trên sẽ có 3 quái thú hệ khác nhau lá này có thể triệu hồi mà không tính vào lượt triệu hồi thường (Hiệu ứng chưa hoạt động)", "id": "n_m69", "def": 1500, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#1f2937\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">⭐</text></svg>"}, {"name": "Sói Tuyết Hai Đầu", "type": "monster", "element": "Phong", "tribe": "Thần Thú", "level": 6, "atk": 2400, "desc": "Khi tấn công quái thú sẽ lan qua quái thú lân cận khiến nó giảm -200 ATK tối đa 1 (Ra sân bằng Dung Hợp; hiệu ứng chưa hoạt động)", "fuse": ["Sói Tuyết", "Sói Tuyết"], "id": "n_m70", "def": 1800, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#052e16\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">🌪️</text></svg>", "extra": true}, {"name": "Kỵ Sĩ Tinh Vân Nava", "type": "monster", "element": "Quang", "tribe": "Chiến Binh", "level": 6, "atk": 2700, "desc": "Kỹ năng đặc biệt \"Gia Tốc Vạn Niên\" thời gian hồi 3 lượt: Lướt qua 3 lượt bài vẫn rút nhưng không có gì xảy ra,quái thú này sẽ không bị tiêu diệt bởi bài bẫy (Ra sân bằng Dung Hợp; hiệu ứng chưa hoạt động)", "fuse": ["Kỵ Sĩ Nava", "Kỳ Lân Thánh Khiết"], "id": "n_m71", "def": 2600, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#4a3b05\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">✨</text></svg>", "extra": true}, {"name": "Sứ Giả Đoạt Mệnh", "type": "monster", "element": "Ám", "tribe": "Chiến Binh", "level": 6, "atk": 2550, "desc": "Mọi quái thú Ám của bạn không thể bị tiêu diệt bởi hiệu ứng trong lượt này. Mỗi khi 1 quái thú rời sân (hoặc bị đưa vào Mộ), bạn có thể phá hủy 1 bài ngửa của đối thủ hoặc buộc họ bỏ 1 lá trên tay (1 lần/lượt). (Ra sân bằng Dung Hợp; hiệu ứng chưa hoạt động)", "fuse": ["Đao Phủ Màn Sương", "Sứ Giả Đêm Đen"], "id": "n_m72", "def": 2000, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#2e1065\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">🌑</text></svg>", "extra": true}, {"name": "Albert Einstein", "type": "monster", "element": "Thổ", "tribe": "Con Người", "level": 6, "atk": 2200, "desc": "Mỗi 2 lượt có thể triệu hồi quái thú hệ Máy Móc bất kì 5 sao trở xuống lên sân,Kỹ năng đặc biệt \"Thuyết Tương Đối\" 1 lần dùng: Kéo giãn -30% LP của đối phương (Ra sân bằng Dung Hợp; hiệu ứng chưa hoạt động)", "fuse": ["Thợ Rèn Tinh Thể", "Kiến Trúc Sư Đá Ngầm"], "id": "n_m73", "def": 2700, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#422006\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">⛰️</text></svg>", "extra": true}, {"name": "Tam Linh Luân Hồi Thú", "type": "monster", "element": "Quang", "tribe": "Thần Thú", "level": 7, "atk": 3100, "desc": "Kỹ Năng \"Đặc Biệt Vũ Điệu Của Lửa\" hồi chiêu trong 3 lượt: Gây trực tiếp -2000 LP vào điểm gốc đối thủ (Ra sân bằng Dung Hợp; hiệu ứng chưa hoạt động)", "fuse": ["Phượng Hoàng Lửa Thiêng", "Thủy Thần Hamafa", "Hổ Táng"], "id": "n_m74", "def": 2600, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#4a3b05\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">✨</text></svg>", "extra": true}, {"id": "n_s0", "name": "Tìm Chốn Bình Minh", "type": "spell", "subType": "Phép Thường", "desc": "Hồi phục cho bản thân và đối thủ 1000 LP", "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#134e4a\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">📜</text></svg>"}, {"id": "n_s1", "name": "Gắn Tay Lửa Đỏ", "type": "spell", "subType": "Phép Trang Bị", "desc": "Chọn 1 quái thú Hệ Hỏa để gắn vào tăng +400 ATK vĩnh viễn", "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#134e4a\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">📜</text></svg>"}, {"id": "n_s2", "name": "Thanh Gươm Băng Giá", "type": "spell", "subType": "Phép Trang Bị", "desc": "Chọn 1 quái thú Hệ Băng để gắn vào tăng +400 ATK vĩnh viễn", "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#134e4a\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">📜</text></svg>"}, {"id": "n_s3", "name": "Đồng Hồ Cát Vô Cực", "type": "spell", "subType": "Phép Thường", "desc": "Cả hai người chơi xào lại toàn bộ bài trên tay và Mộ vào bộ bài, sau đó rút 5 lá mới.", "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#134e4a\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">📜</text></svg>"}, {"id": "n_s4", "name": "Thời Đại Robot", "type": "spell", "subType": "Phép Thường", "desc": "Tăng 30% ATK của quái thú thuộc máy móc", "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#134e4a\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">📜</text></svg>"}, {"id": "n_s5", "name": "Lốc Xoáy Cuốn Phẳng", "type": "spell", "subType": "Phép Thường", "desc": "Trả về tay toàn bộ quái thú có ATK 1.900 trở xuống trên sân (trừ Hệ Thủy).", "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#134e4a\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">📜</text></svg>"}, {"id": "n_s6", "name": "Áp Suất Vực Sâu", "type": "spell", "subType": "Phép Thường", "desc": "Ép các quái thú khác hệ Thủy, giảm 20% ATK và DEF", "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#134e4a\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">📜</text></svg>"}, {"id": "n_s7", "name": "Còi Xương Gọi Rồng", "type": "spell", "subType": "Phép Thường", "desc": "Gọi 1 quái thú Rồng 5 sao trở xuống từ bộ bài lên sân", "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#134e4a\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">📜</text></svg>"}, {"id": "n_s8", "name": "Bản Đồ Thủy Triều", "type": "spell", "subType": "Phép Nhanh", "desc": "Ngay lập tức rút 1 lá hệ Thủy 6 sao trở lên lên tay", "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#134e4a\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">📜</text></svg>"}, {"id": "n_s9", "name": "Hiến Tế Lửa Thiêng", "type": "spell", "subType": "Phép Nhanh", "desc": "Hiến tế 1 quái thú Hỏa của bạn gây sát thương bằng nửa ATK gốc của nó lên đối thủ và rút 1 lá.", "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#134e4a\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">📜</text></svg>"}, {"id": "n_s10", "name": "Phước Lành Tinh Tú", "type": "spell", "subType": "Phép Thường", "desc": "Tăng ATK cho 1 quái thú Quang bằng 1/4 lượng LP bạn đang cao hơn đối thủ (tối đa +1000).", "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#134e4a\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">📜</text></svg>"}, {"id": "n_s11", "name": "Song Kiếm Cuồng Phong", "type": "spell", "subType": "Phép Thường", "desc": "Chọn quái thú tùy chọn hệ Phong,để thêm 1 lần tấn công nữa,không có tác dụng nên trong hiệu ứng quái thú đã có 2 lần tấn công", "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#134e4a\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">📜</text></svg>"}, {"id": "n_s12", "name": "Dung Hợp", "type": "spell", "subType": "Phép Thường", "desc": "Dung Hợp Hai quái thú đã được quy định là dung hợp được", "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#134e4a\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">📜</text></svg>"}, {"id": "n_s13", "name": "Sa Mạc Khô Cằn", "type": "spell", "subType": "Bài Sân Đấu", "desc": "Sấn Đấu: Tăng +400 DEF cho quái vật hệ Thổ và giảm -400 DEF của quái thú đối thủ", "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#134e4a\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">📜</text></svg>"}, {"id": "n_s14", "name": "Vùng biển lặng", "type": "spell", "subType": "Bài Sân Đấu", "desc": "Sân Đấu: Tăng +400 ATK cho quái vật hệ Thủy khiến các tất cả quái thú 4 sao trở xuống bị đẩy về tay hết.", "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#134e4a\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">📜</text></svg>"}]);
CARD_DB.filter(c => c.id.startsWith('n_')).forEach(c => c.isNew = true);
CARD_DB.push(...[{"id": "n_s20", "name": "Giao Kèo Quỷ Dữ", "type": "spell", "subType": "Phép Thường", "desc": "Chọn 1 quái thú từ bộ bài đưa lên tay, nhưng bạn mất 1.000 LP ở cuối lượt sau.", "isNew": true, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#134e4a\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">📜</text></svg>"}, {"id": "n_s21", "name": "Sắc Lệnh Triều Thần", "type": "spell", "subType": "Phép Thường", "desc": "Nếu bạn có Vị Vua Bất Tử, gọi 2 Đầy Tớ Nhà Vua từ bộ bài/Mộ ra sân", "isNew": true, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#134e4a\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">📜</text></svg>"}, {"id": "n_s22", "name": "Hồi Ức Bóng Đêm", "type": "spell", "subType": "Phép Nhanh", "desc": "Triệu hồi 1 quái thú hệ Ám từ Mộ 5 sao trở xuống", "isNew": true, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#134e4a\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">📜</text></svg>"}, {"id": "n_s23", "name": "Tro Tàn Tái Sinh", "type": "spell", "subType": "Phép Thường", "desc": "Đưa 1 quái thú Hỏa từ Mộ vào lại bộ bài; nếu là Rồng hoặc Thần Thú, triệu hồi Đặc Biệt 1 lá Hỏa Cấp ≤ 4 từ tay.", "isNew": true, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#134e4a\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">📜</text></svg>"}, {"id": "n_s24", "name": "Gió Đổi Chiều", "type": "spell", "subType": "Phép thường", "desc": "Đổi 1 quái thú Phong trên sân với 1 quái thú Phong trên tay", "isNew": true, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#134e4a\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">📜</text></svg>"}, {"id": "n_s25", "name": "Không Thể Tấn Công", "type": "spell", "subType": "Phép Thường", "desc": "Chuyển quái thú tự chọn về thế phòng thủ trong 2 lượt", "isNew": true, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#134e4a\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">📜</text></svg>"}, {"id": "n_s26", "name": "Không Thể Phòng Thủ", "type": "spell", "subType": "Phép Thường", "desc": "Chuyển quái thú tự chọn về thế tấn công trong 2 lượt", "isNew": true, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#134e4a\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">📜</text></svg>"}, {"id": "n_s27", "name": "Đào Thải Quang Học", "type": "spell", "subType": "Phép Thường", "desc": "Khống Chế 1 quái thú khiến lượt đó quái thú đó không thể tấn công", "isNew": true, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#134e4a\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">📜</text></svg>"}, {"id": "n_s28", "name": "Sóng Hấp Dẫn", "type": "spell", "subType": "Phép Thường", "desc": "Mọi quái thú Cấp 5 trở lên không thể tấn công trong 2 lượt tới.", "isNew": true, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#134e4a\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">📜</text></svg>"}, {"id": "n_s29", "name": "Băng Giá Vĩnh Cửu", "type": "spell", "subType": "Phép Nhanh", "desc": "Đóng băng quái vật đối thủ trong 1 lượt", "isNew": true, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#134e4a\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">📜</text></svg>"}, {"id": "n_s30", "name": "Kỷ Định Giá Thường Niên", "type": "spell", "subType": "Phép Thường", "desc": "Khi trên sân có hai quái thú hệ thường hi sinh 2 quái thú đó để, tiêu diệt tất cả quái thú của đối thủ", "isNew": true, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#134e4a\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">📜</text></svg>"}]);
CARD_DB.filter(c => ["Giao Long Sương Mù", "Nữ Hoàng Đại Dương", "Thiên Thần Sa Ngã", "Kẻ Chiêu Hồn", "Sói Tuyết", "Tu Sĩ Quang Minh", "Cỗ Máy Tái Chế Hồn", "Đại Pháp Sư Tà Thuật", "Khối Rubik Của Dah", "Kẻ Giả Danh", "Lính Đánh Thuê", "Golem Đất"].includes(c.name)).forEach(c => c.desc = c.desc.replace(' (Hiệu ứng chưa hoạt động)', ''));
CARD_DB.push(...[{"id": "n_t0", "name": "Mưa Băng Phản Kích", "type": "trap", "desc": "Khi đối thủ tấn công quái thú Băng: Gắn Ấn Băng lên toàn bộ quái thú đối thủ đang ở thế Tấn Công.", "isNew": true, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#500724\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">🪤</text></svg>"}, {"id": "n_t1", "name": "Án Tử Hư Không", "type": "trap", "desc": "Trả 1.000 LP khi đối thủ kích hoạt Phép/Bẫy: Vô hiệu hóa, phá hủy chúng", "isNew": true, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#500724\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">🪤</text></svg>"}, {"id": "n_t2", "name": "Hồi Quang Phản Chiếu", "type": "trap", "desc": "Khi bạn sắp bị thua (LP về 0): Giữ LP ở mức 100,và rút thêm 2 lá", "isNew": true, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#500724\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">🪤</text></svg>"}, {"id": "n_t3", "name": "Bước Chân Vô Hình", "type": "trap", "desc": "Kích Hoạt trong lượt tấn công của đối phương khiến ta có thể sử dụng quái thú tấn công 1 lần quái thú đối phương", "isNew": true, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#500724\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">🪤</text></svg>"}, {"id": "n_t4", "name": "Mồi Lửa Bùng Nổ", "type": "trap", "desc": "Khi quái thú hệ lửa bị tiêu diệt, đối thủ sẽ bị dính hiệu ứng thiêu đốt trong 3 lượt,quái thú từ 5 sao trở xuống trừ 200 LP mỗi lượt, 6 sao trở lên trừ 500 LP mỗi lượt", "isNew": true, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#500724\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">🪤</text></svg>"}, {"id": "n_t5", "name": "Cơn sóng vỗ bờ", "type": "trap", "desc": "Kích Hoạt khi bị tấn công,đẩy quái thú tấn công về tay đối thủ,Nếu quái thú 6 sao trở lên gây thêm -400 LP", "isNew": true, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#500724\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">🪤</text></svg>"}, {"id": "n_t6", "name": "Tường Thành Kiên Cố", "type": "trap", "desc": "Khi bị tấn công thẳng vào điểm gốc nó sẽ hấp thụ 90% sát thương", "isNew": true, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#500724\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">🪤</text></svg>"}, {"id": "n_t7", "name": "Cạm Bẫy Khe Nứt", "type": "trap", "desc": "Khi đối thủ kích hoạt Bẫy: Phá hủy 1 bài Sân Đấu của đối thủ (hoặc khóa 1 ô quái thú trong 2 lượt).", "isNew": true, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#500724\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">🪤</text></svg>"}, {"id": "n_t8", "name": "Dương Đông Kích Tây", "type": "trap", "desc": "Khi đối thủ sắp tiêu diệt quái thú kia chuyển mục tiêu sang quái thú bên cạnh ATK cao hơn để gánh sát thương", "isNew": true, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#500724\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">🪤</text></svg>"}, {"id": "n_t9", "name": "Bẫy Chân Không", "type": "trap", "desc": "Khi đối thủ dùng Phép Thường: Vô hiệu hóa và cướp lá Phép đó về lại tay mình", "isNew": true, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#500724\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">🪤</text></svg>"}, {"id": "n_t10", "name": "Phán Quyết Ánh Sáng", "type": "trap", "desc": "Khi đối thủ tấn công quái thú Quang: Vô hiệu hóa đòn đánh và tiêu diệt quái thú tấn công nếu LP bạn ≥ đối thủ.", "isNew": true, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#500724\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">🪤</text></svg>"}, {"id": "n_t11", "name": "Nhẫn Tái Sinh", "type": "trap", "desc": "Khi một quái thú bị tiêu diệt sẽ quay lại sân ngay lập tức với 50% ATK và DEF,khi là quái thú Hệ Ám quay lại với 100% ATK và DEF", "isNew": true, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#500724\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">🪤</text></svg>"}, {"id": "n_t12", "name": "Vô Diện", "type": "trap", "desc": "Khi đối thủ triệu hồi quái thú Không xác định hoặc Thường: Tiêu diệt ngay lập tức", "isNew": true, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#500724\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">🪤</text></svg>"}, {"id": "n_t13", "name": "Cái Giá Lạnh Không Đo Được", "type": "trap", "desc": "Khi quái thú bị Hệ Băng bị tiêu diệt, Quái thú vừa tấn công sẽ bị đóng băng 3 lượt", "isNew": true, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#500724\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">🪤</text></svg>"}]);
// ==================== BẪY MỚI ====================
const other = p => p === 'me' ? 'opp' : 'me';
const attackerZone = c => gameState[c.owner].monsters.indexOf(c.attacker);
const targetOf = (c, p) => c.defIdx === null ? null : gameState[p].monsters[c.defIdx];
const decoyFor = (c, p) => {
const t = targetOf(c, p);
return t ? gameState[p].monsters.findIndex((m, i) => m && Math.abs(i - c.defIdx) === 1 && m.atk > t.atk) : -1;
};
// Bẫy lật theo lựa chọn: on = thời điểm, run trả về true nếu chặn hành động
const TRAPS = {
'Mưa Băng Phản Kích': { on: 'onAttack', can: (c, p) => targetOf(c, p)?.element === 'Băng',
run: c => { gameState[c.owner].monsters.forEach(m => { if (m && m.pos === 'ATK' && !m.iceMark) { m.iceMark = true; m.atk = Math.max(0, m.atk - 400); } }); } },
'Án Tử Hư Không': { on: 'onSpell', can: (c, p) => gameState[p].lp > 1000, run: (c, p) => { dealDamage(p, 1000); return true; } },
'Bước Chân Vô Hình': { on: 'onAttack', can: (c, p) => gameState[p].monsters.some(m => m && m.pos === 'ATK'),
run: (c, p) => {
const mine = gameState[p].monsters.filter(m => m && m.pos === 'ATK').sort((a, b) => b.atk - a.atk)[0];
const i = gameState[c.owner].monsters.findIndex(m => m && getEffectiveAtk(mine, p) > (m.pos === 'ATK' ? getEffectiveAtk(m, c.owner) : getEffectiveDef(m)));
if (i < 0) return;
const m = gameState[c.owner].monsters[i], diff = m.pos === 'ATK' ? getEffectiveAtk(mine, p) - getEffectiveAtk(m, c.owner) : 0;
destroyMonster(c.owner, i); dealDamage(c.owner, diff);
} },
'Cơn sóng vỗ bờ': { on: 'onAttack', can: c => attackerZone(c) >= 0,
run: c => {
const m = c.attacker;
gameState[c.owner].monsters[attackerZone(c)] = null;
if (!m.extra) gameState[c.owner].hand.push(cloneCard(m.id));
if (m.level >= 6) dealDamage(c.owner, 400);
return true;
} },
'Tường Thành Kiên Cố': { on: 'onAttack', can: c => c.defIdx === null,
run: (c, p) => { dealDamage(p, Math.round(getEffectiveAtk(c.attacker, c.owner) * 0.1)); return true; } },
'Dương Đông Kích Tây': { on: 'onAttack', can: (c, p) => decoyFor(c, p) >= 0, run: (c, p) => { c.newDefIdx = decoyFor(c, p); } },
'Phán Quyết Ánh Sáng': { on: 'onAttack', can: (c, p) => targetOf(c, p)?.element === 'Quang' && gameState[p].lp >= gameState[c.owner].lp,
run: c => { const i = attackerZone(c); if (i >= 0) destroyMonster(c.owner, i); return true; } },
'Bẫy Chân Không': { on: 'onSpell', can: c => c.card.subType === 'Phép Thường',
run: (c, p) => {
setTimeout(() => {
const g = gameState[c.owner].grave, i = g.indexOf(c.card);
if (i >= 0) { gameState[p].hand.push(g.splice(i, 1)[0]); updateUI(); if (gameState.isOnline) syncOnlineState(); }
}, 600);
return true;
} },
'Vô Diện': { on: 'onSummon', can: c => c.monster.element === 'Thường' || c.monster.tribe === 'Không Xác Định' || c.monster.tribe === 'Không xác định',
run: c => { destroyMonster(c.owner, c.zoneIdx); return true; } }
};
// Bẫy tự lật khi đủ điều kiện
function fireAuto(side, name, run) {
const st = gameState[side].st;
const i = st.findIndex(c => c && c.name === name && c.setTurn < gameState.turn);
if (i < 0) return false;
const card = st[i];
st[i] = null; gameState[side].grave.push(card);
showBanner(`⚡ BẪY: ${name.toUpperCase()}!`, 'purple');
run();
return true;
}
function trapOnDestroy(m, side) {
if (m.element === 'Hỏa') fireAuto(side, 'Mồi Lửa Bùng Nổ', () => gameState[other(side)].burn = 3);
if (m.element === 'Băng') fireAuto(side, 'Cái Giá Lạnh Không Đo Được', () => {
const a = gameState[other(side)].monsters.find(x => x && x.uid === gameState.lastAttacker);
if (a) a.wakeTurn = gameState.turn + 6;
});
fireAuto(side, 'Nhẫn Tái Sinh', () => {
const match = gameState;
// đợi xử lý xong trận đánh rồi mới hồi sinh
setTimeout(() => {
if (gameState !== match || match.over || findZone(side) < 0) return;
const g = gameState[side].grave, i = g.indexOf(m);
if (i < 0) return;
g.splice(i, 1);
const card = m.extra ? { ...m } : cloneCard(m.id);
if (card.element !== 'Ám') { card.atk = Math.floor(card.atk / 2); card.def = Math.floor(card.def / 2); }
placeMonster(side, card); onRevive(); updateUI();
if (gameState.isOnline) syncOnlineState();
}, 500);
});
}
CARD_DB.push(...[{"id": "n_s40", "name": "Liên Kết Máu", "type": "spell", "subType": "Phép Thường", "desc": "Chọn 2 quái thú trên sân đối thủ . Từ giờ nếu 1 con chết, con kia cũng tự động bị tiêu diệt.", "isNew": true, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#134e4a\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">📜</text></svg>"}, {"id": "n_s41", "name": "Xé Toạc Không Gian", "type": "spell", "subType": "Phép Nhanh", "desc": "Chọn 1 quái thú; trục xuất nó khỏi trận đấu cho đến hết 1 lượt sẽ trở lại", "isNew": true, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#134e4a\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">📜</text></svg>"}, {"id": "n_s42", "name": "Cộng Hưởng Ấn Băng", "type": "spell", "subType": "Phép Thường", "desc": "Nếu đối thủ có quái thú bị gắn Ấn Băng, sao chép số Ấn đó sang 1 quái thú khác của họ.", "isNew": true, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#134e4a\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">📜</text></svg>"}, {"id": "n_s43", "name": "Mũi Tên Phá Vỡ", "type": "spell", "subType": "Phép Nhanh", "desc": "Xóa sạch mọi bài Trang Bị và Ấn (Ấn Đá/Băng) trên sân", "isNew": true, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#134e4a\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">📜</text></svg>"}, {"id": "n_s44", "name": "Mồi Lửa Kẻ Cuồng Chiến", "type": "spell", "subType": "Phép Thường", "desc": "Chọn 1 quái thú Hỏa trên sân:Nó nhận thêm +200 ATK cho mỗi lá bài trên cả hai sân đến hết lượt.", "isNew": true, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#134e4a\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">📜</text></svg>"}, {"id": "n_s45", "name": "Màn Sương Che Khuất", "type": "spell", "subType": "Phép Thường", "desc": "Khiến quái thú Hệ Thủy không bị chọn làm mục tiêu trong 2 lượt", "isNew": true, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#134e4a\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">📜</text></svg>"}, {"id": "n_s46", "name": "Chấn Động Phản Lực", "type": "spell", "subType": "Phép Thường", "desc": "Trong lượt này, mọi quái thú Thổ có thể tấn công bằng DEF", "isNew": true, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#134e4a\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">📜</text></svg>"}, {"id": "n_s47", "name": "Gia Cố Khung Sườn", "type": "spell", "subType": "Phép Thường", "desc": "Gắn 1 quái thú Máy Móc ở Mộ làm trang bị cho 1 quái thú Thổ: Nó nhận +500 DEF", "isNew": true, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#134e4a\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">📜</text></svg>"}, {"id": "n_s48", "name": "Đường Hầm Bí Mật", "type": "spell", "subType": "Phép Nhanh", "desc": "Đưa 1 quái thú Thổ từ tay úp xuống sân ở thế Phòng Thủ (không tốn lượt Triệu hồi thường).", "isNew": true, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#134e4a\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">📜</text></svg>"}, {"id": "n_s49", "name": "Nhật Thực Thức Tỉnh", "type": "spell", "subType": "Phép Thường", "desc": "Cho khả năng hiến tế quái thú hệ Quang để triệu hồi quái thú hệ Quang cấp cao dù cho hết lượt triệu hồi", "isNew": true, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#134e4a\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">📜</text></svg>"}, {"id": "n_s50", "name": "Dây Chuyền Ký Sinh", "type": "spell", "subType": "Phép Thường", "desc": "Gắn vào 1 quái thú đối thủ: Khi nó rời sân, bạn được hồi LP bằng nửa ATK gốc của nó.", "isNew": true, "art": "<svg viewBox=\"0 0 100 70\" class=\"w-full h-full\"><rect width=\"100\" height=\"70\" fill=\"#134e4a\"/><text x=\"50\" y=\"47\" font-size=\"34\" text-anchor=\"middle\">📜</text></svg>"}]);
CARD_DB.filter(c => c.id.startsWith('n_') && !["Mực đen", "Ác Quỷ Hang Sâu", "Đao Phủ Màn Sương"].includes(c.name)).forEach(c => c.desc = c.desc.replace(' (Hiệu ứng chưa hoạt động)', '').replace('; hiệu ứng chưa hoạt động', ''));
CARD_DB.push({ id: 'n_s60', name: 'Bom Hẹn Giờ', type: 'spell', subType: 'Phép Thường', isNew: true,
desc: 'Gắn lên quái thú của mình, nếu bị diệt thì sẽ phát nổ và tiêu diệt quái thú tấn công.',
art: '<svg viewBox="0 0 100 70" class="w-full h-full"><rect width="100" height="70" fill="#134e4a"/><text x="50" y="47" font-size="34" text-anchor="middle">💣</text></svg>' });
CARD_DB.push(
{ id: 'n_s61', name: 'Dòng Chảy Ngược', type: 'spell', subType: 'Phép Nhanh', isNew: true, desc: 'Sàn đấu tạm thời không thể đặt thêm quái thú trong 1 lượt, trừ các quái thú hệ Thủy.' },
{ id: 'n_s62', name: 'Vòng Vây Địa Chấn', type: 'spell', subType: 'Phép Thường', isNew: true, desc: 'Nếu bạn có quái thú hệ Thổ: Khóa 1 ô Phép/Bẫy của đối thủ trong 3 lượt.' });
CARD_DB.filter(c => ['Mực đen', 'Ác Quỷ Hang Sâu', 'Đao Phủ Màn Sương'].includes(c.name)).forEach(c => c.desc = c.desc.replace(' (Hiệu ứng chưa hoạt động)', ''));
// ==================== HÌNH RIÊNG CHO TỪNG LÁ (theo tên) ====================
const ART_BY_NAME = Object.fromEntries('Phượng Hoàng Lửa Thiêng=🦅🔥;Thủy Thần Hamafa=🔱🧜;Hổ Táng=🐅🪨;Lò Phản Ứng Nóng chảy=🏭☢️;Thiên Thần Sa Ngã=👼🖤;Chiến Binh Damat=💂⚔️;Kẻ Đánh Cắp Ánh Sáng=🦹💡;Hỏa Diệm Vương=👹👑;Kẻ Tự Sát=🧨🏃;Phù Thủy Già Cuỗi=🧙📿;Cỗ Máy Tik Tack=⏰⚙️;Vĩ Nhân Cuối Cùng=🧔📜;Cá Mập Săn Mồi=🦈🩸;Tàu Ngầm Hạt Nhân=🚢☢️;Sứa Điện Vực Sâu=🪼⚡;Giao Long Sương Mù=🐉🌫️;Mực đen=🦑🖤;Nữ Hoàng Đại Dương=🧜\u200d♀️👑;Hộ Vệ Đảo San Hô=🪸🛡️;Kiến Trúc Sư Đá Ngầm=👷📐;Rùa Pháo Đài=🐢🏰;Thần Núi=🗻🙏;Golem Đất=🗿🤜;Earth 001=🌍🤖;Đống Cát Bụi=🏜️💨;Cát=⏳🏖️;Bọ Cạp Hầm Mỏ=🦂⛏️;Cỗ Máy Nghiền Nát=🚜💥;Ác Quỷ Hang Sâu=👿🕳️;Địa Long Bọc Thép=🦕🛡️;Chế Tác Viên Thạch Anh=💎🔨;Sát Thủ Gió Lốc=🥷🌪️;Ưng Thần Chớp Nhoáng=🦅⚡;Pháp Sư Giông Tố=🧙\u200d♂️⛈️;Phi Cơ Không Kích=✈️💣;Dực Long Siêu Thanh=🐲💨;Thiên Thần Bão Tố=😇🌀;Sói Tuyết=🐺❄️;Cơn Lốc Cuồng Nộ=🌪️😡;Kỵ Sĩ Chân Không=🏇🌌;Tu Sĩ Quang Minh=🧎✨;Bạch Kim Tinh=🤖⭐;Kỵ Sĩ Nava=🐎🛡️;Chiêu Quang Giả=🕯️🧙;Kỳ Lân Thánh Khiết=🦄✨;Chiến Giáp Ultra Ultimate=🦾🚀;Bù Nhìn Quang Ảnh=🎃🌟;Nữ Thần Tự Do=🗽🕊️;Linh Thú Nhật Thực=🦌🌘;Kẻ Đánh Cắp Mộ=🕵️⚰️;Kẻ Chiêu Hồn=🧟🔮;Bầy Xương Khô=💀🦴;Ký Sinh Trùng=🐛🧠;Đao Phủ Màn Sương=🪓🌫️;Cỗ Máy Tái Chế Hồn=♻️👻;Ma Đoạt Mạng=👻🗡️;Hắc Long Mộ Địa=🐉🪦;Sứ Giả Đêm Đen=🦇🌑;Bóng Ma Lây Nhiễm=👻🦠;Đại Pháp Sư Tà Thuật=🧛📕;Thợ Rèn Tinh Thể=⚒️🧊;Sói Băng Hoang Dã=🐺🧊;Kỵ Sĩ Tuyết Phủ=🛡️☃️;Pháp Sư Băng Tuyết=🧙\u200d♀️❄️;Yeti=🦍🏔️;Nữ Hoàng Băng Giá=👸❄️;Kẻ Giả Danh=🎭❓;Lính Đánh Thuê=🪖💰;Khối Rubik Của Dah=🎲🧩;Hợp Thể Alpha=🧬🅰️;Sói Tuyết Hai Đầu=🐺🐺;Kỵ Sĩ Tinh Vân Nava=🏇🌠;Sứ Giả Đoạt Mệnh=☠️⚖️;Albert Einstein=👨\u200d🔬🧠;Tam Linh Luân Hồi Thú=🐲☯️;Dòng Chảy Ngược=🌊⛔;Vòng Vây Địa Chấn=⛰️🔒;Vùng biển lặng=🌊🌅;Sa Mạc Khô Cằn=🏜️🌵;Tìm Chốn Bình Minh=🌅🕊️;Giao Kèo Quỷ Dữ=😈🤝;Gắn Tay Lửa Đỏ=🥊🔥;Đồng Hồ Cát Vô Cực=⌛♾️;Sóng Hấp Dẫn=🕳️〰️;Liên Kết Máu=🔗🩸;Thanh Gươm Băng Giá=🗡️❄️;Còi Xương Gọi Rồng=📯🐉;Xé Toạc Không Gian=🌀✂️;Cộng Hưởng Ấn Băng=🔔🧊;Mũi Tên Phá Vỡ=🏹💔;Thời Đại Robot=🤖📈;Không Thể Tấn Công=🚫⚔️;Không Thể Phòng Thủ=🚫🛡️;Đào Thải Quang Học=🔦⛓️;Bom Hẹn Giờ=💣⏱️;Mồi Lửa Kẻ Cuồng Chiến=🔥😤;Tro Tàn Tái Sinh=⚱️🐣;Hiến Tế Lửa Thiêng=🛐🔥;Bản Đồ Thủy Triều=🗺️🌊;Màn Sương Che Khuất=🌫️🙈;Lốc Xoáy Cuốn Phẳng=🌪️🏚️;Áp Suất Vực Sâu=🤿⬇️;Chấn Động Phản Lực=💥🌋;Gia Cố Khung Sườn=🔧🏗️;Đường Hầm Bí Mật=🚇🤫;Gió Đổi Chiều=🍃🔁;Song Kiếm Cuồng Phong=⚔️🌪️;Nhật Thực Thức Tỉnh=🌒👁️;Phước Lành Tinh Tú=🌠🙌;Sắc Lệnh Triều Thần=📜👑;Dây Chuyền Ký Sinh=📿🐛;Hồi Ức Bóng Đêm=🌙💭;Băng Giá Vĩnh Cửu=🧊♾️;Kỷ Định Giá Thường Niên=💰📅;Dung Hợp=🧬🌀;Mưa Băng Phản Kích=🌨️↩️;Án Tử Hư Không=⚖️🕳️;Hồi Quang Phản Chiếu=🪞💫;Bước Chân Vô Hình=👣👤;Mồi Lửa Bùng Nổ=🧨🔥;Cơn sóng vỗ bờ=🌊🏖️;Tường Thành Kiên Cố=🏰🧱;Cạm Bẫy Khe Nứt=🕳️⚡;Dương Đông Kích Tây=🧭🔀;Bẫy Chân Không=🫙🌀;Phán Quyết Ánh Sáng=⚖️☀️;Nhẫn Tái Sinh=💍🔄;Vô Diện=😶🎭;Cái Giá Lạnh Không Đo Được=🌡️🥶'.split(';').map(x => x.split('=')));
CARD_DB.filter(c => c.id.startsWith('n_')).forEach(c => {
const h = [...c.name].reduce((n, ch) => (n * 31 + ch.codePointAt(0)) % 100003, 7);
const g = [...new Intl.Segmenter().segment(ART_BY_NAME[c.name] || '✨⭐')].map(x => x.segment);
const tone = { 'Hỏa': [0, 70], 'Thủy': [220, 70], 'Thổ': [28, 55], 'Phong': [135, 55], 'Quang': [48, 85], 'Ám': [265, 15], 'Băng': [190, 75], 'Thường': [0, 0] }[c.element];
const hue = tone ? tone[0] : (c.type === 'trap' ? 320 : 172), sat = tone ? tone[1] : 55, hue2 = (hue + h % 50) % 360;
const shape = [
`<circle cx="50" cy="35" r="30"/><circle cx="50" cy="35" r="20"/>`,
`<polygon points="50,2 84,35 50,68 16,35"/><polygon points="50,12 74,35 50,58 26,35"/>`,
`<path d="M0 55Q25 30 50 55T100 55V70H0Z"/><path d="M0 18Q25 0 50 18T100 18V0H0Z"/>`,
`<polygon points="50,0 62,70 38,70"/><polygon points="0,20 100,35 0,50"/>`,
`<rect x="22" y="7" width="56" height="56" rx="6" transform="rotate(${h % 45} 50 35)"/>`
][h % 5];
c.art = `<svg viewBox="0 0 100 70" preserveAspectRatio="xMidYMid slice" class="w-full h-full"><rect width="100" height="70" fill="hsl(${hue},${sat}%,${c.element === 'Ám' ? 8 : 18 + h % 12}%)"/><g fill="hsl(${hue2},${sat}%,55%)" fill-opacity="0.3">${shape}</g><text x="46" y="45" font-size="27" text-anchor="middle">${g[0]}</text><text x="70" y="52" font-size="14" text-anchor="middle">${g[1] || ''}</text></svg>`;
});
// ==================== BỘ PHỤ DUNG HỢP (tối đa 3 lá) ====================
const fusionCards = () => CARD_DB.filter(c => c.fuse);
function sanitizeExtra(ids) {
const all = fusionCards().map(c => c.id);
return Array.isArray(ids) ? [...new Set(ids)].filter(id => all.includes(id)).slice(0, 3) : all.slice(0, 3);
}
let editingExtra = [];
function renderExtraDeck() {
let box = document.getElementById('deck-extra');
if (!box) {
box = document.createElement('div');
box.id = 'deck-extra';
box.className = 'col-span-full rounded-xl border-2 border-fuchsia-500/60 bg-fuchsia-950/30 p-3 space-y-2';
const screen = document.getElementById('screen-deckbuilder');
screen.insertBefore(box, screen.children[1] || null);
}
box.innerHTML = `<p class="text-sm font-black text-fuchsia-300">🧬 Bộ Phụ Dung Hợp: ${editingExtra.length}/3 (bấm để chọn, rồi Lưu bộ bài)</p>
<p class="text-[11px] text-slate-300">Cần lá phép “Dung Hợp” trong 40 lá chính và đủ nguyên liệu trên sân.</p>
<div class="grid grid-cols-2 sm:grid-cols-5 gap-2">${fusionCards().map(c => `
<button type="button" onclick="toggleExtra('${c.id}')" class="rounded-lg border-2 p-1 text-left ${editingExtra.includes(c.id) ? 'border-fuchsia-300 bg-fuchsia-900' : 'border-slate-700 bg-slate-900 opacity-60'}">
<span class="block h-16 overflow-hidden rounded">${c.art}</span>
<span class="block text-[11px] font-bold">${editingExtra.includes(c.id) ? '✓ ' : ''}${c.name}</span>
<span class="block text-[10px] text-amber-300">⭐${c.level} • A:${c.atk} D:${c.def}</span>
<span class="block text-[10px] text-slate-300">${c.fuse.join(' + ')}</span>
</button>`).join('')}</div>`;
}
window.toggleExtra = function(id) {
if (editingExtra.includes(id)) editingExtra = editingExtra.filter(x => x !== id);
else if (editingExtra.length < 3) editingExtra.push(id);
else showInfoModal('Bộ Phụ Đã Đủ', 'Chỉ được mang 3 lá dung hợp. Hãy bỏ 1 lá trước.');
renderExtraDeck();
};
const freeze = (m, turns = 1) => m.wakeTurn = gameState.turn + turns * 2;
const addIce = m => { if (m && !m.ice) { m.ice = true; m.atk = Math.max(0, m.atk - 400); } };
const silence = m => { if (m && !m.name.endsWith('🔇')) m.name += ' 🔇'; };
const topFoe = side => fieldOf(other(side)).sort((a, b) => b.atk - a.atk)[0];
const byName = name => cloneCard(CARD_DB.find(c => c.name === name).id);
// Hiệu ứng khi triệu hồi (đợt cuối)
function lastSummon(m, owner) {
if (SKILLS[m.name]) return;
const foe = other(owner), me = gameState[owner], op = gameState[foe], mine = fieldOf(owner);
const winds = mine.filter(x => x.element === 'Phong');
const dropSet = () => { const i = op.st.findIndex(Boolean); if (i >= 0) { op.grave.push(op.st[i]); op.st[i] = null; } return i >= 0; };
switch (m.name) {
case 'Mực đen': op.inkUntil = gameState.turn + 2; break;
case 'Ác Quỷ Hang Sâu': { const i = op.monsters.findIndex((x, k) => !x && !isLocked(foe, k)); if (i >= 0) m.lockZones = [i]; break; }
case 'Cỗ Máy Tik Tack': op.noSetUntil = gameState.turn + 2; break;
case 'Vĩ Nhân Cuối Cùng': fieldOf(foe).forEach(silence); break;
case 'Kiến Trúc Sư Đá Ngầm': { const x = mine[Math.floor(Math.random() * mine.length)]; if (x) x.seal = (x.seal || 0) + 1; break; }
case 'Chế Tác Viên Thạch Anh': if (takeRandom(me.grave, c => c.element === 'Thổ' && c.type === 'monster')) m.atk += 300; break;
case 'Thiên Thần Bão Tố': {
const x = winds.find(c => c !== m);
if (x) { destroyMonster(owner, me.monsters.indexOf(x)); winds.filter(c => c !== x).forEach(c => c.attacksLeft++); }
break;
}
case 'Cơn Lốc Cuồng Nộ': m.attacksLeft = Math.min(3, winds.length); break;
case 'Pháp Sư Giông Tố': bounceStrongest(foe); break;
case 'Phi Cơ Không Kích': if (dropSet()) destroyMonster(owner, me.monsters.indexOf(m)); break;
case 'Chiến Giáp Ultra Ultimate': if (me.lp > 1000) { dealDamage(owner, 1000); m.tempAtk += 1000; } break;
case 'Thợ Rèn Tinh Thể': addIce(topFoe(owner)); break;
case 'Pháp Sư Băng Tuyết': fieldOf(foe).filter(x => x.ice).forEach(x => { x.ice = false; x.atk += 400; dealDamage(foe, 500); }); break;
case 'Yeti': fieldOf(foe).forEach(addIce); break;
case 'Nữ Hoàng Băng Giá': {
const zones = [0, 1, 2, 3, 4].sort((a, b) => !!op.monsters[b] - !!op.monsters[a]).slice(0, 3);
zones.forEach(i => op.monsters[i] && destroyMonster(foe, i));
m.lockZones = zones;
break;
}
case 'Hợp Thể Alpha': if (new Set(mine.filter(x => x !== m).map(x => x.element)).size >= 3) me.normalSummoned = false; break;
case 'Kỵ Sĩ Tinh Vân Nava': for (let i = 0; i < 3; i++) drawCard(gameState, owner, false); break;
case 'Tam Linh Luân Hồi Thú': dealDamage(foe, 2000); break;
case 'Albert Einstein': dealDamage(foe, Math.floor(op.lp * 0.3)); break;
}
}
function lastTurn(m, side, age) {
const foe = other(side);
if (false && age > 0 && age % 4 === 0) gameState[foe].inkUntil = gameState.turn + 2;
if (m.name === 'Ký Sinh Trùng') dealDamage(side, 500);
if (age > 0 && age % 6 === 0) {
}
if (m.name === 'Albert Einstein' && age > 0 && age % 4 === 0 && findZone(side) >= 0)
placeMonster(side, takeRandom(gameState[side].deck, c => c.tribe === 'Máy Móc' && c.level <= 5));
}
function lastDestroy(m, side) {
const foe = other(side);
const killer = gameState[foe].monsters.find(x => x && x.uid === gameState.lastAttacker);
if (m.tribe === 'Máy Móc') [...fieldOf('me'), ...fieldOf('opp')].filter(x => x.name === 'Lò Phản Ứng Nóng chảy').forEach(x => x.def += 300);
if (killer && m.name === 'Ma Đoạt Mạng') { killer.atk = Math.max(0, killer.atk - 500); killer.def = Math.max(0, killer.def - 600); }
if (killer && m.name === 'Bóng Ma Lây Nhiễm') { killer.element = 'Ám'; silence(killer); }
if (m.link) { const i = gameState[side].monsters.findIndex(x => x && x.link === m.link); if (i >= 0) { gameState[side].monsters[i].link = null; destroyMonster(side, i); } }
if (m.bomb && killer) destroyMonster(foe, gameState[foe].monsters.indexOf(killer));
if (m.chain) healLP(m.chain, Math.floor(m.atk / 2));
['me', 'opp'].forEach(p => {
if (fieldOf(p).some(x => x.name === 'Sứ Giả Đoạt Mệnh') && gameState[p].usedReaper !== gameState.turn) {
const c = takeRandom(gameState[other(p)].hand);
if (c) { gameState[other(p)].grave.push(c); gameState[p].usedReaper = gameState.turn; }
}
});
}
// Hiệu ứng trong giao tranh. Trả về true nếu đòn đánh đã được xử lý xong
function battleEffects(b) {
const { attacker: a, attSide, defSide } = b;
const field = gameState[defSide].monsters;
const swapTo = m => { b.defender = m; b.defIdx = field.indexOf(m); };
let d = b.defender;
if (d) {
const guard = field.find(x => x && x.name === 'Thần Núi');
if (guard) swapTo(guard);
else if (d.name === 'Tàu Ngầm Hạt Nhân' && d.pos === 'DEF') { const o = field.find(x => x && x !== d); if (o) swapTo(o); }
d = b.defender;
}
if (a.name === 'Rùa Pháo Đài') b.atk = a.def;
if (!d) return false;
const stat = () => d.pos === 'ATK' ? getEffectiveAtk(d, defSide) : getEffectiveDef(d);
if (d.hiddenUntil > gameState.turn) return true;
if (d.name === 'Cỗ Máy Tik Tack' && !d.used) { d.used = true; showBanner('⏰ TIK TACK GÂY NHIỄU! (chỉ 1 lần)', 'purple'); fieldOf(attSide).forEach(x => freeze(x)); return true; }
if (a.name === 'Thủy Thần Hamafa' && d.element === 'Hỏa') b.atk += 200;
if (a.name === 'Kẻ Tự Sát') {
if (d.level < 6) { destroyMonster(attSide, b.attIdx); destroyMonster(defSide, b.defIdx); return true; }
if (d.level > 6) d.atk = Math.max(0, d.atk - 1000);
}
if (a.name === 'Sói Tuyết Hai Đầu') { const n = field.find(x => x && x !== d); if (n) n.atk = Math.max(0, n.atk - 200); }
if (d.name === 'Kỵ Sĩ Tuyết Phủ') { addIce(a); freeze(a, 2); }
if (a.name === 'Sói Băng Hoang Dã' && d.ice) dealDamage(defSide, Math.max(0, b.atk - stat()));
if (d.name === 'Dực Long Siêu Thanh' && !d.absorbed) { d.absorbed = true; d.atk += 200; return true; }
if (d.name === 'Hổ Táng' && !d.halved && b.atk >= stat()) { d.halved = true; d.atk = Math.floor(d.atk / 2); return true; }
if (a.name === 'Cỗ Máy Nghiền Nát' && getEffectiveAtk(d, defSide) < a.def) { destroyMonster(defSide, b.defIdx); return true; }
if (d.name === 'Bù Nhìn Quang Ảnh' && b.atk > stat()) { const extra = b.atk - stat(); destroyMonster(defSide, b.defIdx); healLP(defSide, extra); return true; }
if (a.name === 'Cá Mập Săn Mồi' && d.pos === 'DEF') dealDamage(defSide, b.atk);
return false;
}
function afterAttack(a, side) {
const z = gameState[side].monsters.indexOf(a);
const ok = c => c.type === 'monster' && c.element === 'Phong' && c.level <= 4;
if (z >= 0 && a.name === 'Sát Thủ Gió Lốc' && gameState[side].hand.some(ok)) {
const next = takeRandom(gameState[side].hand, ok);
gameState[side].monsters[z] = null; gameState[side].hand.push(cloneCard(a.id)); placeMonster(side, next);
}
}
function lastSpell(name, side, card) {
const foe = other(side), me = gameState[side], mine = fieldOf(side), foes = fieldOf(foe).sort((a, b) => b.atk - a.atk);
const best = el => mine.filter(x => x.element === el).sort((a, b) => b.atk - a.atk)[0];
switch (name) {
case 'Bom Hẹn Giờ': { const m = [...mine].sort((a, b) => a.atk - b.atk).find(x => !x.bomb); return m ? () => m.bomb = true : null; }
case 'Dòng Chảy Ngược': return () => ['me', 'opp'].forEach(p => gameState[p].dryUntil = gameState.turn + 2);
case 'Vòng Vây Địa Chấn': {
const i = gameState[foe].st.findIndex((c, k) => !c);
return best('Thổ') && i >= 0 ? () => gameState[foe].stLock = { i, until: gameState.turn + 6 } : null;
}
case 'Liên Kết Máu': return foes.length >= 2 ? () => { const id = 'L' + Math.random(); foes[0].link = id; foes[1].link = id; } : null;
case 'Xé Toạc Không Gian': return foes[0] ? () => {
const i = gameState[foe].monsters.indexOf(foes[0]);
gameState[foe].monsters[i] = null;
(gameState[foe].exile = gameState[foe].exile || []).push({ m: foes[0], back: gameState.turn + 2 });
} : null;
case 'Cộng Hưởng Ấn Băng': { const t = foes.find(x => !x.ice); return t && foes.some(x => x.ice) ? () => addIce(t) : null; }
case 'Mũi Tên Phá Vỡ': return () => [...fieldOf('me'), ...fieldOf('opp')].forEach(x => { if (x.ice) { x.ice = false; x.atk += 400; } x.seal = 0; });
case 'Mồi Lửa Kẻ Cuồng Chiến': {
const m = best('Hỏa');
return m && (() => { m.tempAtk += 200 * ['me', 'opp'].reduce((t, p) => t + fieldOf(p).length + gameState[p].st.filter(Boolean).length, 0); });
}
case 'Màn Sương Che Khuất': { const l = mine.filter(x => x.element === 'Thủy'); return l.length ? () => l.forEach(x => x.hiddenUntil = gameState.turn + 4) : null; }
case 'Chấn Động Phản Lực': { const l = mine.filter(x => x.element === 'Thổ' && x.def > x.atk); return l.length ? () => l.forEach(x => x.tempAtk += x.def - x.atk) : null; }
case 'Gia Cố Khung Sườn': {
const m = best('Thổ'), ok = c => c.type === 'monster' && c.tribe === 'Máy Móc';
return m && me.grave.some(ok) ? () => { takeRandom(me.grave, ok); m.def += 500; } : null;
}
case 'Đường Hầm Bí Mật': {
const ok = c => c.type === 'monster' && c.element === 'Thổ' && c.level <= 4;
return findZone(side) >= 0 && me.hand.some(ok) ? () => { const z = findZone(side); placeMonster(side, takeRandom(me.hand, ok)); me.monsters[z].pos = 'DEF'; } : null;
}
case 'Nhật Thực Thức Tỉnh': return me.normalSummoned && best('Quang') ? () => me.normalSummoned = false : null;
case 'Dây Chuyền Ký Sinh': return foes[0] ? () => foes[0].chain = side : null;
}
return null;
}
// Quái từ 5 sao trở xuống không cần hiến tế
CARD_DB.filter(c => c.type === 'monster' && c.level <= 5).forEach(c => c.desc = c.desc.replace(/^Cần hiến tế 1 quái (vật|thú)( để triệu hồi)?\. /, ''));
for (const gone of ['s_dark_hole', 't_royal_decree']) {
const i = CARD_DB.findIndex(c => c.id === gone);
if (i >= 0) CARD_DB.splice(i, 1);
}
const ONE_COPY = ['s_lightning_strike', 't_aether_barrier', 's_hypnosis', 't_mirror_force', 's_dark_revival'];
const maxCopies = id => ONE_COPY.includes(id) ? 1 : 3;
// Bỏ lá đã xóa / vượt giới hạn rồi bù cho đủ 40
function sanitizeDeck(ids) {
const count = {}, out = [];
const add = id => {
const c = CARD_DB.find(x => x.id === id);
if (!c || c.extra || (count[id] || 0) >= maxCopies(id) || out.length >= 40) return;
count[id] = (count[id] || 0) + 1; out.push(id);
};
ids.forEach(add);
if (ids.length === 40) CARD_DB.filter(c => c.type === 'monster' && c.level <= 4).forEach(c => { add(c.id); add(c.id); });
return out;
}
const findZone = side => freeMon(side);
const fieldOf = side => gameState[side].monsters.filter(Boolean);
function takeRandom(list, test = () => true) {
const ok = list.filter(test);
if (!ok.length) return null;
const c = ok[Math.floor(Math.random() * ok.length)];
return list.splice(list.indexOf(c), 1)[0];
}
function placeMonster(side, card) {
const z = freeMon(side, card);
if (z < 0 || !card) return false;
gameState[side].monsters[z] = { ...card, pos: 'ATK', canAttack: true, attacksLeft: 1, tempAtk: 0, tempDef: 0, summonTurn: gameState.turn, wakeTurn: gameState.turn };
return true;
}
function bounceStrongest(side) {
const x = fieldOf(side).sort((a, b) => b.atk - a.atk)[0];
if (!x) return;
gameState[side].monsters[gameState[side].monsters.indexOf(x)] = null;
if (!x.extra) gameState[side].hand.push(cloneCard(x.id));
}
function newSummonEffect(m, owner) {
if (SKILLS[m.name]) return;
const foe = owner === 'me' ? 'opp' : 'me', me = gameState[owner], op = gameState[foe];
const others = () => [...fieldOf('me'), ...fieldOf('opp')].filter(x => x !== m);
switch (m.name) {
case 'Giao Long Sương Mù': fieldOf(foe).sort((a, b) => b.atk - a.atk).slice(0, 2).forEach(x => x.pos = 'DEF'); break;
case 'Nữ Hoàng Đại Dương': bounceStrongest(foe); break;
case 'Cỗ Máy Tái Chế Hồn': {
const ok = x => x.type === 'monster' && x.element === 'Ám' && x.level === 6;
const z = me.monsters.findIndex(x => x && x !== m);
if (z >= 0 && me.deck.some(ok)) { destroyMonster(owner, z); me.hand.push(takeRandom(me.deck, ok)); }
break;
}
case 'Đại Pháp Sư Tà Thuật': fieldOf(foe).filter(x => x.element === 'Ám').forEach(() => drawCard(gameState, owner, false)); break;
case 'Kẻ Giả Danh': {
const x = fieldOf(foe).filter(c => c.level <= 5).sort((a, b) => b.atk - a.atk)[0];
if (x) Object.assign(m, { atk: x.atk, def: x.def, element: x.element, tribe: x.tribe });
break;
}
case 'Lính Đánh Thuê': { const x = fieldOf(owner).find(c => c !== m); if (x) m.element = x.element; break; }
case 'Phượng Hoàng Lửa Thiêng': fieldOf(foe).forEach(x => x.atk = Math.max(0, x.atk - 100)); break;
case 'Kỵ Sĩ Chân Không': { const c = takeRandom(op.hand); if (c) op.grave.push(c); break; }
case 'Kẻ Đánh Cắp Ánh Sáng': { const c = takeRandom(op.hand); if (c) me.hand.push(c); break; }
case 'Kẻ Đánh Cắp Mộ': { const c = takeRandom(op.grave, x => x.type === 'monster'); if (c) me.grave.push(c); break; }
case 'Chiêu Quang Giả':
if (me.lp > op.lp) { drawCard(gameState, owner, false); drawCard(gameState, owner, false); const c = takeRandom(me.hand); if (c) me.grave.push(c); }
break;
case 'Kỳ Lân Thánh Khiết': dealDamage(foe, 1000); break;
case 'Bọ Cạp Hầm Mỏ': {
const i = op.st.findIndex(Boolean);
if (i < 0) break;
const c = op.st[i]; op.st[i] = null; op.grave.push(c);
const earth = fieldOf(owner).find(x => x.element === 'Thổ');
if (c.type === 'trap' && earth) earth.def += 800;
break;
}
case 'Hỏa Diệm Vương': others().forEach(x => x.def = Math.floor(x.def / 2)); break;
case 'Earth 001': fieldOf(owner).filter(x => x !== m).forEach(x => x.def += 1000); fieldOf(foe).forEach(x => x.def = 0); break;
case 'Nữ Thần Tự Do': if (me.lp < 5000) healLP(owner, 2000); break;
case 'Ưng Thần Chớp Nhoáng': m.attacksLeft = 2; break;
}
}
function newTurnEffects(side) {
gameState[side].exile = (gameState[side].exile || []).filter(e => !(gameState.turn >= e.back && placeMonster(side, e.m)));
if (gameState[side].burn > 0) {
gameState[side].burn--;
dealDamage(side, fieldOf(side).reduce((t, m) => t + (m.level >= 6 ? 500 : 200), 0));
}
const foe = side === 'me' ? 'opp' : 'me';
fieldOf(side).forEach(m => {
const age = gameState.turn - m.summonTurn, zone = gameState[side].monsters.indexOf(m);
const summonByName = name => placeMonster(side, cloneCard(CARD_DB.find(c => c.name === name).id));
if (zone < 0) return;
lastTurn(m, side, age);
if (m.name === 'Thiên Thần Sa Ngã' && age >= 4) {
destroyMonster(side, zone);
const zones = gameState[foe].monsters.map((x, i) => x ? i : -1).filter(i => i >= 0);
if (zones.length) destroyMonster(foe, zones[Math.floor(Math.random() * zones.length)]);
}
if (m.name === 'Kẻ Chiêu Hồn' && age > 0 && age % 4 === 0) summonByName('Bầy Xương Khô');
if (m.name === 'Sói Tuyết' && age >= 4 && !m.called) { m.called = true; summonByName('Sói Tuyết'); }
if (false && age > 0 && age % 6 === 0) fieldOf(foe).forEach(x => { x.atk = Math.max(0, x.atk - 200); x.def = Math.max(0, x.def - 200); });
if (m.name === 'Khối Rubik Của Dah' && age % 4 === 0) {
if (Math.random() < 0.6) drawCard(gameState, side, false); else destroyMonster(side, zone);
}
if (m.name === 'Chiến Binh Damat') { m.atk += 100; m.def += 100; }
if (m.name === 'Linh Thú Nhật Thực') healLP(side, 500);
if (m.name === 'Phù Thủy Già Cuỗi') dealDamage(foe, 300);
if (m.name === 'Ưng Thần Chớp Nhoáng') m.attacksLeft = 2;
});
}
function newDestroyEffect(m, side) {
const foe = side === 'me' ? 'opp' : 'me';
if (m.name === 'Đống Cát Bụi') placeMonster(side, CARD_DB.find(c => c.name === 'Cát') && cloneCard(CARD_DB.find(c => c.name === 'Cát').id));
if (m.name === 'Kỵ Sĩ Nava') healLP(side, 1000);
if (m.name === 'Sứa Điện Vực Sâu') {
const i = gameState[foe].monsters.findIndex(Boolean);
if (i >= 0) { const x = gameState[foe].monsters[i]; gameState[foe].monsters[i] = null; gameState[foe].hand.push(cloneCard(x.id)); }
}
}
function newStatBonus(m, side, stat) {
let v = 0;
const graves = [...gameState.me.grave, ...gameState.opp.grave];
if (stat === 'atk') {
if (m.element === 'Ám') v += 300 * fieldOf(side).filter(x => x.name === 'Sứ Giả Đêm Đen').length;
if (m.name === 'Hắc Long Mộ Địa') v += 100 * graves.filter(x => x.element === 'Ám').length;
if (m.name === 'Địa Long Bọc Thép') v += 200 * gameState[side].grave.filter(x => x.element === 'Thổ').length;
if (gameState.fieldSpell?.name === 'Vùng biển lặng' && m.element === 'Thủy') v += 400;
if (m.name === 'Sói Tuyết' && fieldOf(side).filter(x => x.name === 'Sói Tuyết').length >= 2) v += 200;
} else {
if (m.name === 'Hộ Vệ Đảo San Hô' && fieldOf(side).some(x => x !== m && x.element === 'Thủy')) v += 200;
if (gameState.fieldSpell?.name === 'Sa Mạc Khô Cằn') {
if (m.element === 'Thổ') v += 400;
if (!fieldOf(gameState.fieldOwner || 'me').includes(m)) v -= 400;
}
}
return v;
}
// Tìm công thức Dung Hợp từ quái trên sân
function findFusion(side) {
for (const f of fusionCards().filter(c => gameState[side].extra?.includes(c.id))) {
const zones = [];
for (const need of f.fuse) {
const z = gameState[side].monsters.findIndex((m, i) => m && !zones.includes(i) && m.name === need);
if (z >= 0) zones.push(z);
}
if (zones.length === f.fuse.length) return { f, zones };
}
return null;
}
// Lá Phép mới: trả về hàm thực hiện, hoặc null nếu chưa đủ điều kiện
function newSpell(card, side) {
const foe = side === 'me' ? 'opp' : 'me', me = gameState[side], op = gameState[foe];
const mine = fieldOf(side), best = test => mine.filter(test).sort((a, b) => b.atk - a.atk)[0];
const draw = test => () => { const c = takeRandom(me.deck, test); me.hand.push(c); };
const field = () => () => { gameState.fieldSpell = card; gameState.fieldOwner = side; };
switch (card.name) {
case 'Tìm Chốn Bình Minh': return () => { healLP('me', 1000); healLP('opp', 1000); };
case 'Gắn Tay Lửa Đỏ': { const m = best(x => x.element === 'Hỏa'); return m && (() => m.atk += 400); }
case 'Thanh Gươm Băng Giá': { const m = best(x => x.element === 'Băng'); return m && (() => m.atk += 400); }
case 'Thời Đại Robot': { const l = mine.filter(x => x.tribe === 'Máy Móc'); return l.length ? () => l.forEach(x => x.atk += Math.round(x.atk * 0.3)) : null; }
case 'Đồng Hồ Cát Vô Cực': return () => ['me', 'opp'].forEach(p => {
const s = gameState[p];
s.deck.push(...s.hand.splice(0), ...s.grave.splice(0).filter(c => !c.extra).map(c => cloneCard(c.id)));
s.deck.sort(() => Math.random() - 0.5);
for (let i = 0; i < 5; i++) drawCard(gameState, p, false);
});
case 'Lốc Xoáy Cuốn Phẳng': return () => ['me', 'opp'].forEach(p => gameState[p].monsters.forEach((m, i) => {
if (m && m.element !== 'Thủy' && m.atk <= 1900) { gameState[p].monsters[i] = null; if (!m.extra) gameState[p].hand.push(cloneCard(m.id)); }
}));
case 'Áp Suất Vực Sâu': return () => [...fieldOf('me'), ...fieldOf('opp')].filter(x => x.element !== 'Thủy').forEach(x => { x.atk = Math.round(x.atk * 0.8); x.def = Math.round(x.def * 0.8); });
case 'Còi Xương Gọi Rồng': {
const ok = x => x.type === 'monster' && x.tribe === 'Rồng' && x.level <= 5;
return findZone(side) >= 0 && me.deck.some(ok) ? () => placeMonster(side, takeRandom(me.deck, ok)) : null;
}
case 'Bản Đồ Thủy Triều': { const ok = x => x.element === 'Thủy' && x.level >= 6; return me.deck.some(ok) ? draw(ok) : null; }
case 'Hiến Tế Lửa Thiêng': {
const i = me.monsters.findIndex(x => x && x.element === 'Hỏa');
return i < 0 ? null : () => { const d = Math.floor(me.monsters[i].atk / 2); destroyMonster(side, i); dealDamage(foe, d); drawCard(gameState, side, false); };
}
case 'Phước Lành Tinh Tú': { const m = best(x => x.element === 'Quang'), v = Math.min(1000, Math.floor((me.lp - op.lp) / 4)); return m && v > 0 ? () => m.atk += v : null; }
case 'Song Kiếm Cuồng Phong': { const m = best(x => x.element === 'Phong' && x.attacksLeft < 2); return m && (() => m.attacksLeft += 1); }
case 'Dung Hợp': {
const r = findFusion(side);
return r && (() => { me.extra.splice(me.extra.indexOf(r.f.id), 1); r.zones.forEach(z => { me.grave.push(me.monsters[z]); me.monsters[z] = null; }); placeMonster(side, cloneCard(r.f.id)); });
}
case 'Giao Kèo Quỷ Dữ': {
const top = me.deck.filter(c => c.type === 'monster').sort((a, b) => b.atk - a.atk)[0];
return top && me.lp > 1000 ? () => { me.hand.push(me.deck.splice(me.deck.indexOf(top), 1)[0]); dealDamage(side, 1000); } : null;
}
case 'Sắc Lệnh Triều Thần': {
const ok = c => c.id === 'm_royal_servant';
if (!mine.some(c => c.id === 'm_immortal_king') || findZone(side) < 0 || ![...me.deck, ...me.grave].some(ok)) return null;
return () => { for (let i = 0; i < 2 && findZone(side) >= 0; i++) placeMonster(side, takeRandom(me.deck, ok) || takeRandom(me.grave, ok)); };
}
case 'Hồi Ức Bóng Đêm': {
const ok = c => c.type === 'monster' && c.element === 'Ám' && c.level <= 5;
return findZone(side) >= 0 && me.grave.some(ok) ? () => (placeMonster(side, takeRandom(me.grave, ok)), onRevive()) : null;
}
case 'Tro Tàn Tái Sinh': {
const ok = c => c.type === 'monster' && c.element === 'Hỏa';
return me.grave.some(ok) ? () => {
const c = takeRandom(me.grave, ok); me.deck.push(cloneCard(c.id)); me.deck.sort(() => Math.random() - 0.5);
if (['Rồng', 'Thần Thú'].includes(c.tribe) && findZone(side) >= 0) placeMonster(side, takeRandom(me.hand, x => ok(x) && x.level <= 4));
} : null;
}
case 'Gió Đổi Chiều': {
const wind = c => c && c.type === 'monster' && c.element === 'Phong';
const z = me.monsters.findIndex(wind);
return z >= 0 && me.hand.some(c => wind(c) && c.level <= 4) ? () => {
const next = takeRandom(me.hand, c => wind(c) && c.level <= 4), old = me.monsters[z];
me.monsters[z] = null; if (!old.extra) me.hand.push(cloneCard(old.id)); placeMonster(side, next);
} : null;
}
case 'Không Thể Tấn Công': case 'Không Thể Phòng Thủ': {
const pos = card.name === 'Không Thể Tấn Công' ? 'DEF' : 'ATK';
const m = fieldOf(foe).filter(x => x.pos !== pos).sort((a, b) => b.atk - a.atk)[0];
return m && (() => m.pos = pos);
}
case 'Đào Thải Quang Học': case 'Băng Giá Vĩnh Cửu': {
const m = fieldOf(foe).sort((a, b) => b.atk - a.atk)[0];
return m && (() => m.wakeTurn = gameState.turn + 2);
}
case 'Sóng Hấp Dẫn': {
const big = [...fieldOf('me'), ...fieldOf('opp')].filter(x => x.level >= 5);
return big.length ? () => big.forEach(x => x.wakeTurn = gameState.turn + 4) : null;
}
case 'Kỷ Định Giá Thường Niên': {
const zones = me.monsters.map((x, i) => x && x.element === 'Thường' ? i : -1).filter(i => i >= 0);
return zones.length >= 2 && fieldOf(foe).length ? () => {
zones.slice(0, 2).forEach(i => destroyMonster(side, i));
gameState[foe].monsters.forEach((x, i) => x && destroyMonster(foe, i));
} : null;
}
case 'Sa Mạc Khô Cằn': case 'Vùng biển lặng': return field();
}
return lastSpell(card.name, side, card);
}
function isLocked(side, i) {
return gameState[side === 'me' ? 'opp' : 'me'].monsters.some(m => m?.lockZones?.includes(i));
}
function freeMon(side, card) {
const dry = gameState[side].dryUntil > gameState.turn && card?.element !== 'Thủy';
return dry ? -1 : gameState[side].monsters.findIndex((m, i) => !m && !isLocked(side, i));
}
function freeSt(side) {
const lock = gameState[side].stLock;
return gameState[side].st.findIndex((c, i) => !c && !(lock && lock.i === i && lock.until > gameState.turn));
}
// Đao Phủ: mỗi lần có quái hồi sinh thì phá 1 lá của đối thủ
function onRevive() {
['me', 'opp'].forEach(side => {
if (!gameState[side].monsters.some(m => m?.name === 'Đao Phủ Màn Sương')) return;
const foe = side === 'me' ? 'opp' : 'me', f = gameState[foe];
const z = f.monsters.findIndex(Boolean), t = f.st.findIndex(Boolean);
if (z >= 0) destroyMonster(foe, z);
else if (t >= 0) { f.grave.push(f.st[t]); f.st[t] = null; }
});
}
function cloneCard(cardId) {
const base = CARD_DB.find(c => c.id === cardId) || CARD_DB[0];
return JSON.parse(JSON.stringify(base));
}
function build40CardDeck(deckIds) {
const ids = sanitizeDeck((Array.isArray(deckIds) && deckIds.length === 40) ? deckIds : DEFAULT_DECK_40);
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
state.me.extra = sanitizeExtra(playerProfile.extraDeck);
state.opp.extra = sanitizeExtra(onlineOpts?.oppExtra);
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
atk += newStatBonus(monster, side, 'atk');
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
def += newStatBonus(monster, gameState.me.monsters.includes(monster) ? 'me' : 'opp', 'def');
return Math.max(0, def);
}
function dealDamage(side, amount) {
if (!gameState.over && amount >= gameState[side].lp && fireAuto(side, 'Hồi Quang Phản Chiếu', () => {
gameState[side].lp = 100;
drawCard(gameState, side, false); drawCard(gameState, side, false);
})) return;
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
if (fieldOf(side).some(m => m.name === 'Tu Sĩ Quang Minh')) dealDamage(side === 'me' ? 'opp' : 'me', Math.floor(amount / 2));
playSfx('buff');
showFloatingDamage(side, amount, true);
if (side === 'me') updateCriticalAlertState(gameState.me.lp);
}
function spellProof(m) { return (m.id === 'm_iron_guardian' && m.pos === 'DEF') || m.name === 'Phù Thủy Già Cuỗi' || m.name === 'Cỗ Máy Nghiền Nát' ||
(m.name === 'Bạch Kim Tinh' && gameState && ['me', 'opp'].some(p => gameState[p].monsters.includes(m) && gameState[p].lp >= 5000)); }
function canBolt(m) { return !!m && m.level < 6 && !spellProof(m); }
function destroyMonster(side, zoneIdx) {
const m = gameState[side].monsters[zoneIdx];
if (!m) return;
gameState[side].grave.push(m);
if (m && m.seal > 0) { m.seal--; showBanner('🪨 ẤN ĐÁ CHẶN ĐÒN!', 'cyan'); return; }
gameState[side].monsters[zoneIdx] = null;
newDestroyEffect(m, side);
trapOnDestroy(m, side);
lastDestroy(m, side);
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
guestExtra: sanitizeExtra(playerProfile.extraDeck),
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
oppDeck: data.guestDeck,
oppExtra: data.guestExtra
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
const reqTributes = card.level >= 7 ? 2 : (card.level >= 6 ? 1 : 0);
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
if (card.id.startsWith('n_s') && mode === 'ACTIVATE' && !newSpell(card, 'me')) {
setHint(card.name === 'Dung Hợp'
? 'Chưa đủ nguyên liệu. Bộ phụ của bạn: ' + fusionCards().filter(c => gameState.me.extra?.includes(c.id)).map(c => `${c.name} = ${c.fuse.join(' + ')}`).join(' | ')
: 'Chưa đủ điều kiện để dùng lá này.');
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
const reqTributes = card.level >= 7 ? 2 : (card.level >= 6 ? 1 : 0);
const currentMons = gameState.me.monsters.filter(Boolean).length;
const canFreeMech = (card.id === 'm_mech_striker' && currentMons === 0);
if (gameState.me.normalSummoned && !canFreeMech) return;
if (currentMons < reqTributes) return;
(pendingTribute || []).forEach(m => destroyMonster('me', gameState.me.monsters.indexOf(m)));
pendingTribute = null;
const emptyZone = freeMon('me', card);
if (emptyZone === -1) { setHint('Không triệu hồi được: sân đầy, ô bị khóa hoặc Dòng Chảy Ngược đang chặn (chỉ hệ Thủy).'); return; }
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
if (gameState.me.noSetUntil > gameState.turn) { setHint('⏰ Cỗ Máy Tik Tack: lượt này bạn không thể úp bài phép, bài bẫy!'); return; }
const emptyST = freeSt('me');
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
afterAttack(attacker, attSide);
updateUI();
if (gameState.isOnline) syncOnlineState();
});
}
function triggerOnSummonEffect(monster, owner) {
const enemy = owner === 'me' ? 'opp' : 'me';
newSummonEffect(monster, owner);
lastSummon(monster, owner);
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
if (card.id.startsWith('n_s')) { newSpell(card, arguments[1])?.(); return; }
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
const freeSlot = freeMon(owner);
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
const emptyZone = freeMon(owner);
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
onRevive();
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
const extra = TRAPS[c.name];
if (extra && extra.on === triggerType && extra.can(context, responder)) validCards.push({ card: c, idx });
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
if (!card) return;
gameState[responder].st[stIdx] = null;
gameState[responder].grave.push(card);
triggerTrapDramaticEffect();
showBanner(`⚡ PHẢN KÍCH: ${card.name.toUpperCase()}!`, 'purple');
let negated = false;
fireAuto(other(responder), 'Cạm Bẫy Khe Nứt', () => { if (gameState.fieldSpell) gameState.fieldSpell = null; });
if (TRAPS[card.name]) {
negated = !!TRAPS[card.name].run(context, responder);
} else if (card.id === 't_mirror_force') {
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
attacker.uid = attacker.uid || Math.random().toString(36).slice(2);
gameState.lastAttacker = attacker.uid;
const ctx = { attacker, owner: attSide, defIdx };
checkChainWindow('onAttack', ctx, (negated) => {
if (ctx.newDefIdx !== undefined) defIdx = ctx.newDefIdx;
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
const b = { attacker, attSide, attIdx, defSide, defIdx, defender, atk: atkVal };
const handled = battleEffects(b);
({ defender, defIdx, atk: atkVal } = b);
if (handled) {
// hiệu ứng đã giải quyết đòn đánh
} else if (!defender) {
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
newTurnEffects(side);
if (gameState.over) return;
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
const emptySlot = freeMon(p === gameState.me ? 'me' : 'opp');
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
const tributeCost = c => c.level >= 7 ? 2 : (c.level >= 6 ? 1 : 0);
const monsOf = side => gameState[side].monsters.filter(Boolean);
const atkSum = side => monsOf(side).filter(m => !spellProof(m)).reduce((t, m) => t + getEffectiveAtk(m, side), 0);
const strongestFoe = () => Math.max(0, ...monsOf('me').map(m => getEffectiveAtk(m, 'me')));
function wantsSpell(c, level) {
const ai = gameState.opp, me = gameState.me;
const free = freeMon('opp') >= 0;
if (c.id.startsWith('n_s')) return !!newSpell(c, 'opp');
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
aiSkills();
if (gameState.over) return;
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
if (mine.length < cost || (!cost && freeMon('opp') < 0) || (ai.dryUntil > gameState.turn && c.element !== 'Thủy')) return false;
// Cấp cao không hiến tế quái mạnh để đổi lấy quái yếu hơn
return level === 'normal' || !cost || (isRule('reverse') ? c.def : c.atk) > mine[cost - 1].v + 200;
});
const bonus = c => level === 'expert' && ['m_inferno_dragon', 'm_chaos_emperor', 'm_celestial_archon', 'm_spark_fox', 'm_valkyrie_knight'].includes(c.id) ? 500 : 0;
const power = c => (isRule('reverse') ? c.def : c.atk) + bonus(c);
list.sort((a, b) => power(b) - power(a) || tributeCost(a) - tributeCost(b));
const card = list[0];
if (!card) return done();
weakest().slice(0, tributeCost(card)).forEach(t => destroyMonster('opp', t.i));
const zoneIdx = freeMon('opp', card);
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
if (ai.noSetUntil > gameState.turn) return;
const prio = ['t_mirror_force', 't_aether_barrier', 't_trap_hole', 't_royal_decree', 's_quick_shield', 't_scale_power'];
const traps = ai.hand.filter(c => c.type === 'trap' || c.id === 's_quick_shield');
if (level !== 'normal') traps.sort((a, b) => prio.indexOf(a.id) - prio.indexOf(b.id));
for (const t of traps.slice(0, { normal: 1, hard: 2, expert: 5 }[level])) {
const slot = freeSt('opp');
if (slot === -1) break;
ai.hand.splice(ai.hand.indexOf(t), 1);
ai.st[slot] = { ...t, setTurn: gameState.turn };
}
}
// Chọn cặp (quái tấn công, mục tiêu) tốt nhất; boost = ATK được cộng thêm
function aiBestAttack(level, boost = 0) {
if (gameState.opp.inkUntil > gameState.turn) level = 'normal';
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
const key = { 'Hỏa': 'hoa', 'Thủy': 'thuy', 'Thổ': 'tho', 'Phong': 'phong', 'Quang': 'quang', 'Ám': 'am', 'Băng': 'bang' }[card.element] || 'thuong';
return `el-card el-${key}`;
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
['me', 'opp'].forEach(p => {
const lock = gameState[p].stLock, who = p === 'me' ? 'my' : 'opp';
[...document.getElementById(`${who}-monster-zones`).children].forEach((el, i) => el.classList.toggle('zone-locked', isLocked(p, i) && !gameState[p].monsters[i]));
[...document.getElementById(`${who}-st-zones`).children].forEach((el, i) => el.classList.toggle('zone-locked', !!lock && lock.i === i && lock.until > gameState.turn));
});
document.body.classList.toggle('inked', gameState.me.inkUntil > gameState.turn);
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
[...grid.children].forEach((el, i) => { el.style.cursor = 'pointer'; el.onclick = () => showCardInfo(cards[i]); });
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
// ==================== TỰ CHỌN: MỤC TIÊU, HIẾN TẾ, KỸ NĂNG ====================
{ const v = CARD_DB.find(c => c.name === 'Nữ Thần Chiến Trận'); v.level = 6; v.desc = 'Cần hiến tế 1 quái thú. ' + v.desc.replace(/^Cần hiến tế[^.]*\. /, ''); }
let pendingTribute = null, pendingPick = null;
CARD_DB.find(c => c.name === 'Cỗ Máy Tik Tack').desc = 'Khi triệu hồi: đối thủ không thể úp bài phép, bài bẫy trong lượt kế tiếp. Lần đầu bị chọn làm mục tiêu tấn công: gây nhiễu, đối thủ kết thúc lượt tấn công (chỉ 1 lần).';
CARD_DB.find(c => c.name === 'Hổ Táng').desc = 'Lần đầu bị tấn công đến mức phải chết: tự trừ một nửa ATK để tồn tại trên sân. Chỉ dùng được 1 lần, sau đó chiến đấu như quái thường.';
function modalBox(id) {
let el = document.getElementById(id);
if (!el) {
el = document.createElement('div'); el.id = id;
el.className = 'hidden fixed inset-0 z-[70] bg-black/85 flex items-center justify-center p-4';
document.body.appendChild(el);
}
el.innerHTML = '<div class="bg-slate-900 border-2 border-amber-400/70 rounded-2xl w-full max-w-sm max-h-full overflow-y-auto p-4 space-y-2 text-white"></div>';
el.classList.remove('hidden');
return el.firstChild;
}
const closeBox = id => document.getElementById(id)?.classList.add('hidden');
function addButton(box, text, onClick, cls = 'bg-slate-800') {
const b = document.createElement('button');
b.type = 'button'; b.textContent = text; b.onclick = onClick;
b.className = `w-full py-2 rounded-xl text-xs font-bold ${cls}`;
box.appendChild(b);
return b;
}
// Chọn đúng n lá trong danh sách; trả về null nếu hủy
function pickCards(title, list, n = 1) {
n = Math.min(n, list.length);
return new Promise(resolve => {
const box = modalBox('modal-pick'), chosen = [];
box.innerHTML = `<p class="font-black text-sm text-amber-300">${title} (chọn ${n})</p>`;
const done = v => { closeBox('modal-pick'); resolve(v); };
list.forEach(c => {
const where = gameState.me.monsters.includes(c) || gameState.me.st.includes(c) ? 'Của bạn' : 'Đối thủ / Mộ';
const b = addButton(box, `${c.setTurn !== undefined && !gameState.me.st.includes(c) ? 'Bài úp' : c.name}${c.type === 'monster' ? ` • ⭐${c.level} • ${c.atk}/${c.def}` : ''} — ${where}`, () => {
const i = chosen.indexOf(c);
if (i >= 0) chosen.splice(i, 1); else chosen.push(c);
b.classList.toggle('ring-2', i < 0);
if (chosen.length === n) done(chosen);
});
});
addButton(box, 'Hủy', () => done(null), 'bg-rose-700');
});
}
const foeMons = () => gameState.opp.monsters.filter(Boolean);
const myMons = () => gameState.me.monsters.filter(Boolean);
const myEl = el => () => myMons().filter(c => c.element === el);
const graveMons = (side, test = () => true) => () => gameState[side].grave.filter(c => c.type === 'monster' && test(c));
// Mục tiêu của bài phép và hiệu ứng triệu hồi
const TARGETS = {
'Thiên Lôi Giáng Thế': () => foeMons().filter(canBolt),
'Thôi Miên': () => foeMons().filter(c => c.level <= 5),
'Hồi Sinh Hắc Ám': graveMons('me'),
'Gắn Tay Lửa Đỏ': myEl('Hỏa'), 'Hiến Tế Lửa Thiêng': myEl('Hỏa'), 'Mồi Lửa Kẻ Cuồng Chiến': myEl('Hỏa'),
'Thanh Gươm Băng Giá': myEl('Băng'), 'Phước Lành Tinh Tú': myEl('Quang'), 'Song Kiếm Cuồng Phong': myEl('Phong'),
'Bom Hẹn Giờ': myMons, 'Xé Toạc Không Gian': foeMons, 'Đào Thải Quang Học': foeMons, 'Băng Giá Vĩnh Cửu': foeMons,
'Không Thể Tấn Công': () => foeMons().filter(c => c.pos === 'ATK'), 'Không Thể Phòng Thủ': () => foeMons().filter(c => c.pos === 'DEF'),
'Dây Chuyền Ký Sinh': foeMons, 'Liên Kết Máu': foeMons,
'Hồi Ức Bóng Đêm': graveMons('me', c => c.element === 'Ám' && c.level <= 5),
'Thợ Rèn Tinh Thể': foeMons, 'Giao Long Sương Mù': foeMons, 'Kẻ Giả Danh': () => foeMons().filter(c => c.level <= 5),
'Lính Đánh Thuê': m => myMons().filter(c => c !== m), 'Kẻ Đánh Cắp Mộ': graveMons('opp')
};
const pickCount = name => ['Liên Kết Máu', 'Giao Long Sương Mù'].includes(name) ? 2 : 1;
// Tạm cất các ứng viên không được chọn để hiệu ứng chỉ tác động lên lá đã chọn
function withOnly(pool, chosen, run) {
const hidden = [];
['me', 'opp'].forEach(p => ['monsters', 'grave'].forEach(zone => {
const arr = gameState[p][zone];
for (let i = arr.length - 1; i >= 0; i--) {
const c = arr[i];
if (!c || !pool.includes(c) || chosen.includes(c)) continue;
hidden.push({ arr, i, c, zone });
if (zone === 'monsters') arr[i] = null; else arr.splice(i, 1);
}
}));
try { run(); } finally {
hidden.reverse().forEach(h => {
if (h.zone === 'grave') h.arr.splice(h.i, 0, h.c);
else h.arr[h.arr[h.i] ? h.arr.indexOf(null) : h.i] = h.c;
});
}
}
const baseResolve = resolveSpellEffect;
resolveSpellEffect = function(card, owner, ...rest) {
const p = pendingPick;
if (owner !== 'me' || !p || p.name !== card.name) return baseResolve(card, owner, ...rest);
pendingPick = null;
withOnly(p.pool, p.chosen, () => baseResolve(card, owner, ...rest));
};
const baseSummon = triggerOnSummonEffect;
triggerOnSummonEffect = function(m, owner) {
const pool = owner === 'me' ? TARGETS[m.name]?.(m) : null;
if (!pool?.length) return baseSummon(m, owner);
pickCards(`${m.name}: chọn mục tiêu`, pool, pickCount(m.name)).then(chosen => {
if (!chosen) return;
withOnly(pool, chosen, () => baseSummon(m, owner));
updateUI(); if (gameState.isOnline) syncOnlineState();
});
};
const baseUse = window.useHandCard;
window.useHandCard = async function(idx, mode) {
const card = gameState?.me.hand[idx], match = gameState;
if (!card || !isMyTurn() || gameState.phase !== 'MAIN') return;
closeActionModal();
pendingTribute = pendingPick = null;
if (card.type === 'monster' && mode !== 'SET') {
const need = card.level >= 7 ? 2 : (card.level >= 6 ? 1 : 0);
if (need && !gameState.me.normalSummoned && myMons().length >= need) {
pendingTribute = await pickCards(`Hiến tế để triệu hồi ${card.name}`, myMons(), need);
if (!pendingTribute) return;
}
} else if (mode === 'ACTIVATE' && TARGETS[card.name]) {
const pool = TARGETS[card.name]();
if (pool.length) {
const chosen = await pickCards(`${card.name}: chọn mục tiêu`, pool, pickCount(card.name));
if (!chosen) return;
pendingPick = { name: card.name, pool, chosen };
}
}
const now = gameState === match ? gameState.me.hand.indexOf(card) : -1;
if (now >= 0) baseUse(now, mode);
};
// Kỹ năng: cd = số lượt chờ (mỗi vòng 2 lượt). pool = mục tiêu phải chọn
const enemy = s => s === 'me' ? 'opp' : 'me';
const top = list => [...list].sort((a, b) => b.atk - a.atk);
const mons = s => gameState[s].monsters.filter(Boolean);
const bounce = (s, t) => { const z = gameState[s].monsters.indexOf(t); if (z < 0) return; gameState[s].monsters[z] = null; if (!t.extra) gameState[s].hand.push(cloneCard(t.id)); };
const kill = (s, c) => { const z = gameState[s].monsters.indexOf(c); if (z >= 0) destroyMonster(s, z); };
const SKILLS = {
'Mực đen': { label: 'Phun Mực', cd: 4, run: (m, s) => gameState[enemy(s)].inkUntil = gameState.turn + 2 },
'Nữ Hoàng Đại Dương': { label: 'Sóng Thần: trả 1 quái về tay', cd: 4, pool: s => mons(enemy(s)), run: (m, s, t) => bounce(enemy(s), t) },
'Pháp Sư Giông Tố': { label: 'Gió Lốc: trả 1 quái về tay', cd: 4, pool: s => mons(enemy(s)), run: (m, s, t) => bounce(enemy(s), t) },
'Golem Đất': { label: 'Ném Đất: -200/-200', cd: 6, pool: s => mons(enemy(s)), run: (m, s, t) => { t.atk = Math.max(0, t.atk - 200); t.def = Math.max(0, t.def - 200); } },
'Chiến Giáp Ultra Ultimate': { label: 'Tâm Quang: -1000 LP, +1000 ATK', cd: 4, can: s => gameState[s].lp > 1000, run: (m, s) => { dealDamage(s, 1000); m.tempAtk += 1000; } },
'Đại Pháp Sư Tà Thuật': { label: 'Rút bài theo số quái Ám địch', cd: 4, can: s => mons(enemy(s)).some(x => x.element === 'Ám'), run: (m, s) => mons(enemy(s)).filter(x => x.element === 'Ám').forEach(() => drawCard(gameState, s, false)) },
'Yeti': { label: 'Phủ Kỳ Băng', cd: 6, run: (m, s) => mons(enemy(s)).forEach(addIce) },
'Tam Linh Luân Hồi Thú': { label: 'Vũ Điệu Của Lửa: -2000 LP', cd: 6, run: (m, s) => dealDamage(enemy(s), 2000) },
'Albert Einstein': { label: 'Thuyết Tương Đối: -30% LP (1 lần)', cd: 999, run: (m, s) => dealDamage(enemy(s), Math.floor(gameState[enemy(s)].lp * 0.3)) },
'Kỵ Sĩ Tinh Vân Nava': { label: 'Gia Tốc Vạn Niên: rút 3 lá', cd: 6, run: (m, s) => { for (let i = 0; i < 3; i++) drawCard(gameState, s, false); } },
'Phi Cơ Không Kích': { label: 'Tự hủy, phá 1 bài úp', cd: 1, pool: s => gameState[enemy(s)].st.filter(Boolean),
run: (m, s, t) => { const f = gameState[enemy(s)]; f.st[f.st.indexOf(t)] = null; f.grave.push(t); kill(s, m); } },
'Tàu Ngầm Hạt Nhân': { label: 'Hiến tế quái Thủy: +600/+500', cd: 2, pool: (s, m) => mons(s).filter(x => x !== m && x.element === 'Thủy'), run: (m, s, t) => { kill(s, t); m.tempAtk += 600; m.tempDef += 500; } },
'Cỗ Máy Tái Chế Hồn': { label: 'Hiến tế 1 quái, lấy quái Ám 6 sao', cd: 2, pool: (s, m) => mons(s).filter(x => x !== m), can: s => gameState[s].deck.some(c => c.element === 'Ám' && c.level === 6),
run: (m, s, t) => { kill(s, t); gameState[s].hand.push(takeRandom(gameState[s].deck, c => c.element === 'Ám' && c.level === 6)); } },
'Thiên Thần Bão Tố': { label: 'Hiến tế quái Phong: quái Phong đánh thêm', cd: 2, pool: (s, m) => mons(s).filter(x => x !== m && x.element === 'Phong'),
run: (m, s, t) => { kill(s, t); mons(s).filter(x => x.element === 'Phong').forEach(x => x.attacksLeft++); } }
};
const skillReady = (m, s) => {
const k = SKILLS[m.name];
return !!k && gameState.turn >= (m.readyTurn || 0) && (!k.can || k.can(s)) && (!k.pool || k.pool(s, m).length > 0);
};
function runSkill(m, s, target) {
m.readyTurn = gameState.turn + SKILLS[m.name].cd;
showBanner(`✨ ${m.name}: ${SKILLS[m.name].label}`, 'purple');
SKILLS[m.name].run(m, s, target);
updateUI();
}
function aiSkills() {
mons('opp').forEach(m => { if (!gameState.over && gameState.opp.monsters.includes(m) && skillReady(m, 'opp')) runSkill(m, 'opp', SKILLS[m.name].pool && top(SKILLS[m.name].pool('opp', m))[0]); });
}
// Bảng thông tin lá bài
window.showCardInfo = function(card, actions = []) {
const box = modalBox('modal-cardinfo');
box.innerHTML = renderCardLarge(card);
actions.forEach(([text, fn]) => addButton(box, text, () => { closeBox('modal-cardinfo'); fn(); }, 'bg-emerald-600'));
addButton(box, 'Đóng', () => closeBox('modal-cardinfo'));
};
const baseMyClick = window.onMyMonsterClick;
window.onMyMonsterClick = function(idx) {
const m = gameState?.me.monsters[idx];
if (!m || document.body.classList.contains('inked') || (isMyTurn() && gameState.phase === 'BATTLE')) return baseMyClick(idx);
const actions = [];
if (isMyTurn() && gameState.phase === 'MAIN') actions.push([m.pos === 'ATK' ? '🛡️ Chuyển sang thế Phòng Thủ' : '⚔️ Chuyển sang thế Tấn Công', () => {
if (isMyTurn() && gameState.phase === 'MAIN' && gameState.me.monsters[idx] === m) baseMyClick(idx);
}]);
if (isMyTurn() && gameState.phase === 'MAIN' && skillReady(m, 'me')) actions.push([`✨ Dùng kỹ năng: ${SKILLS[m.name].label}`, async () => {
const k = SKILLS[m.name], chosen = k.pool ? await pickCards(k.label, k.pool('me', m)) : [];
if (!chosen || !gameState.me.monsters.includes(m) || !isMyTurn()) return;
runSkill(m, 'me', chosen[0]);
if (gameState.isOnline) syncOnlineState();
}]);
showCardInfo(m, actions);
};
const baseOppClick = window.onOppMonsterZoneClick;
window.onOppMonsterZoneClick = function(idx) {
const m = gameState?.opp.monsters[idx];
if (m && !document.body.classList.contains('inked') && !(isMyTurn() && gameState.phase === 'BATTLE')) return showCardInfo(m);
return baseOppClick(idx);
};
// ==================== TRANH VẼ CHO TỪNG LÁ (dựng theo tên) ====================
function paintCard(c) {
const name = c.name, h = [...name].reduce((n, ch) => (n * 33 + ch.codePointAt(0)) % 1000003, 11);
const r = n => Math.floor(h / (n + 1)) % 100 / 100;
const el = c.element || (name.match(/Lửa|Hỏa/) ? 'Hỏa' : name.match(/Thủy|Biển|biển|Sóng|sóng/) ? 'Thủy' : name.match(/Băng/) ? 'Băng' : name.match(/Đất|Địa|Sa Mạc|Đá|Hầm/) ? 'Thổ' : name.match(/Gió|Phong|Lốc/) ? 'Phong' : name.match(/Quang|Sáng|Tinh|Bình Minh/) ? 'Quang' : name.match(/Ám|Đêm|Quỷ|Hồn|Ký Sinh/) ? 'Ám' : c.type === 'trap' ? 'bẫy' : 'phép');
const [hue, sat] = { 'Hỏa': [8, 75], 'Thủy': [210, 70], 'Thổ': [30, 50], 'Phong': [140, 45], 'Quang': [45, 80], 'Ám': [265, 35], 'Băng': [192, 65], 'Thường': [220, 8], 'bẫy': [325, 45], 'phép': [170, 45] }[el] || [220, 10];
const hs = (dh, s, l) => `hsl(${(hue + dh + 360) % 360},${s}%,${l}%)`;
const shift = Math.floor(r(3) * 40) - 20;
const sky = hs(shift, sat, el === 'Ám' ? 10 : 22), glow = hs(shift + 15, sat, 42), land = hs(shift - 10, sat, 11);
const body = hs(shift + (r(5) > 0.5 ? 25 : -25), Math.min(90, sat + 10), 52 + r(7) * 12), dark = hs(shift, sat, 28), lite = hs(shift + 40, 80, 78), ink = '#14101a';
const P = (d, fill, extra = '') => `<path d="${d}" fill="${fill}" stroke="${ink}" stroke-width=".9" stroke-linejoin="round" ${extra}/>`;
const C = (x, y, rad, fill) => `<circle cx="${x}" cy="${y}" r="${rad}" fill="${fill}" stroke="${ink}" stroke-width=".9"/>`;
const L = (d, col, w = 2) => `<path d="${d}" fill="none" stroke="${col}" stroke-width="${w}" stroke-linecap="round"/>`;
const eyes = (x, y, gap = 6) => `<circle cx="${x}" cy="${y}" r="1.5" fill="${lite}"/><circle cx="${x + gap}" cy="${y}" r="1.5" fill="${lite}"/>`;
const wings = col => P('M44 34Q26 8 8 20Q20 22 18 30Q27 27 30 38Q36 34 44 42Z', col) + P('M56 34Q74 8 92 20Q80 22 82 30Q73 27 70 38Q64 34 56 42Z', col);
const man = robe => P('M37 66L42 38Q50 33 58 38L63 66Z', robe) + P('M42 40L31 53L36 55L45 47Z', robe) + P('M58 40L69 53L64 55L55 47Z', robe) + C(50, 28, 8, '#e8c3a0') + `<circle cx="47" cy="28" r="1" fill="${ink}"/><circle cx="53" cy="28" r="1" fill="${ink}"/>`;
const sword = (x, col) => P(`M${x} 14L${x + 3} 19L${x + 2} 46L${x - 2} 46L${x - 3} 19Z`, col) + P(`M${x - 7} 46H${x + 7}V49H${x - 7}Z`, dark) + P(`M${x - 2} 49H${x + 2}V57H${x - 2}Z`, dark);
const crown = y => P(`M42 ${y}L40 ${y - 10}L46 ${y - 5}L50 ${y - 13}L54 ${y - 5}L60 ${y - 10}L58 ${y}Z`, '#f6c945');
const beast = extra => L('M30 48Q14 46 18 32', body, 5) + P('M28 44Q34 34 56 38L62 48Q52 56 32 54Z', body) + [33, 40, 52, 58].map(x => P(`M${x} 50H${x + 5}L${x + 4} 66H${x}Z`, body)).join('') + P('M56 40L60 24L65 30L72 24L76 38L84 44L74 50L60 48Z', body) + eyes(66, 36, 7) + extra;
const art = [
[/Xúc Xắc/, () => P('M28 22L50 12L72 22L50 32Z', '#fff') + P('M28 22L50 32V62L28 52Z', '#d7d2c4') + P('M72 22L50 32V62L72 52Z', '#b9b2a0') + [[50, 22], [36, 34], [42, 48], [58, 40], [64, 44], [60, 52]].map(([x, y]) => C(x, y, 2, body)).join('')],
[/Hoán Đổi|Đổi Chiều|Dung Hợp/, () => L('M26 28Q50 8 72 26', body, 6) + P('M78 32L62 30L74 16Z', body) + L('M74 46Q50 66 28 48', lite, 6) + P('M22 42L38 44L26 58Z', lite)],
[/Bình Tham Vọng/, () => P('M40 14H60V22H40Z', dark) + P('M42 22Q22 36 32 58Q50 70 68 58Q78 36 58 22Z', body) + C(50, 44, 9, '#f6c945') + L('M50 39V49', ink, 1.5) + C(26, 20, 4, '#f6c945') + C(76, 28, 3, '#f6c945')],
[/Đền/, () => P('M18 24L50 6L82 24Z', body) + [26, 40, 54, 68].map(x => P(`M${x} 26H${x + 6}V58H${x}Z`, '#e7e0cf')).join('') + P('M18 58H82V66H18Z', dark)],
[/Đấu Trường|Dung Nham/, () => P('M14 66L38 22H62L86 66Z', dark) + P('M38 22L44 34L50 28L56 38L62 22Z', '#f97316') + [[46, 12, 5], [56, 6, 3], [36, 10, 3]].map(([x, y, s]) => C(x, y, s, '#fbbf24')).join('')],
[/Cán Cân|Án Tử|Phán Quyết/, () => L('M50 12V60M24 22H76', '#f6c945', 3) + P('M38 60H62L66 66H34Z', dark) + [24, 76].map((x, i) => L(`M${x} 22L${x - 9} 40M${x} 22L${x + 9} 40`, lite, 1) + P(`M${x - 11} 40Q${x} ${52 + i * 4} ${x + 11} 40Z`, body)).join('') + C(50, 12, 4, lite)],
[/Hố|Khe Nứt|Hư Không|Chân Không|Đường Hầm/, () => `<ellipse cx="50" cy="48" rx="34" ry="15" fill="${ink}" stroke="${body}" stroke-width="3"/><ellipse cx="50" cy="50" rx="20" ry="8" fill="#000"/>` + L('M26 44L14 30M74 44L88 34M50 33L48 20', lite) + P('M40 8L60 12L56 30L38 26Z', body)],
[/Bước Chân/, () => [[30, 52], [46, 38], [62, 48], [76, 30]].map(([x, y], i) => `<g opacity="${0.35 + i * 0.2}"><ellipse cx="${x}" cy="${y}" rx="6" ry="9" fill="${lite}"/>${[-5, 0, 5].map(d => `<circle cx="${x + d}" cy="${y - 12}" r="2" fill="${lite}"/>`).join('')}</g>`).join('')],
[/Không Thể/, () => (name.includes('Tấn') ? sword(50, '#dbe4ee') : P('M32 16H68Q68 46 50 60Q32 46 32 16Z', body)) + `<circle cx="50" cy="36" r="27" fill="none" stroke="#ef4444" stroke-width="6"/>` + L('M31 17L69 55', '#ef4444', 6)],
[/Dương Đông/, () => C(50, 36, 26, '#eadbb2') + P('M50 14L56 36L50 32L44 36Z', '#ef4444') + P('M50 58L44 36L50 40L56 36Z', dark) + L('M28 36H34M66 36H72', ink, 1.5) + C(50, 36, 3, body)],
[/Đào Thải|Nhật Thực Thức/, () => C(50, 34, 21, '#fde047') + C(58, 30, 19, ink) + L('M50 6V2M22 34H14M28 14L22 8M28 54L22 60M78 54L84 60', '#fde047', 2.5)],
[/Nhẫn/, () => `<circle cx="50" cy="44" r="19" fill="none" stroke="#f6c945" stroke-width="7"/>` + P('M50 8L62 20L50 32L38 20Z', body) + L('M46 18L50 14', '#fff', 2)],
[/Cái Giá Lạnh/, () => P('M44 8Q50 4 56 8V44Q66 50 62 60Q50 72 38 60Q34 50 44 44Z', '#e8f7ff') + C(50, 55, 7, '#3b82f6') + L('M50 55V20', '#3b82f6', 4) + [16, 26, 36].map(y => L(`M58 ${y}H66`, lite, 1.5)).join('')],
[/Sắc Lệnh|Bản Đồ/, () => P('M18 16L38 10L62 18L82 12V56L62 62L38 54L18 60Z', '#eadbb2') + L('M38 10V54M62 18V62', '#a8956a', 1) + L('M26 46Q36 24 50 36T72 26', body, 2) + L('M68 22L76 30M76 22L68 30', '#b91c1c', 3)],
[/Tay Lửa/, () => P('M36 66V44Q30 30 40 28L40 18Q45 12 50 18Q55 12 60 18Q66 14 68 22V46L62 66Z', '#e8c3a0') + P('M22 50Q20 30 32 24Q30 36 38 38Q34 20 50 2Q52 20 64 22Q74 24 72 12Q88 30 76 52Q66 40 58 46Q52 30 44 46Q34 40 22 50Z', '#f97316', 'opacity=".85"')],
[/Bù Nhìn/, () => L('M50 30V66M24 42H76', '#8b5a2b', 4) + P('M36 38H64L68 58L58 54L50 60L42 54L32 58Z', body) + C(50, 26, 10, '#e9c46a') + L('M45 23L49 27M49 23L45 27M53 23L57 27M57 23L53 27M45 31H55', ink, 1.2) + P('M34 18H66L58 14L56 4H44L42 14Z', dark) + L('M24 42L16 48M76 42L84 48', '#e9c46a')],
[/Rubik/, () => [0, 1, 2].map(i => [0, 1, 2].map(j => P(`M${32 + i * 12} ${16 + j * 14}h12v14h-12Z`, ['#ef4444', '#3b82f6', '#22c55e', '#facc15', '#f97316', '#fff'][(h >> (i * 3 + j)) % 6])).join('')).join('')],
[/Giả Danh/, () => man(dark) + P('M58 20Q82 16 82 32Q80 48 70 48Q58 44 58 20Z', '#fff') + C(66, 30, 2.5, ink) + C(75, 29, 2.5, ink) + L('M66 39Q70 43 76 38', ink, 1.5)],
[/Einstein/, () => man('#f4f1e6') + [[40, 24], [42, 18], [50, 15], [58, 18], [60, 24]].map(([x, y]) => C(x, y, 5, '#e5e7eb')).join('') + L('M45 33Q50 31 55 33', '#9ca3af', 2.5) + `<text x="78" y="22" font-size="9" font-weight="bold" fill="${lite}" text-anchor="middle">E=mc²</text>`],
[/Đánh Cắp/, () => man(dark) + P('M40 25H60V31H40Z', ink) + eyes(46, 28, 8) + P('M64 44Q80 40 82 56Q74 66 62 58Z', '#a8763e') + (name.includes('Mộ') ? P('M14 66V46Q22 36 30 46V66Z', '#9ca3af') : C(24, 30, 7, '#fde047'))],
[/Rồng|Long|Dực|Tam Linh/i, () => wings(dark) + L('M52 52Q40 68 22 60Q12 54 20 48', body, 7) + P('M42 58Q38 36 52 30L62 40Q60 56 54 62Z', body) + P('M50 32L52 16L58 22L66 10L66 22L82 28L76 34L62 34L60 42Z', body) + eyes(62, 24, 6) + L('M50 40Q52 50 50 58', lite, 3)],
[/Phượng|Ưng|Chim/i, () => wings(body) + P('M50 22Q60 34 54 52L62 66L50 58L38 66L46 52Q40 34 50 22Z', body) + P('M50 26L57 31L50 35Z', '#f6c945') + eyes(46, 28, 5)],
[/Cá |Mập|Thủy Thần/i, () => P('M16 42Q38 18 68 32L86 20L80 42L86 62L68 52Q40 66 16 42Z', body) + P('M42 28L52 12L58 29Z', dark) + P('M18 46Q30 52 44 50L24 46Z', '#fff') + C(30, 38, 2.5, lite)],
[/Sứa|Mực|Ký Sinh/i, () => [34, 42, 50, 58, 66].map((x, i) => L(`M${x} 38Q${x - 8 + i * 3} 52 ${x + (i % 2 ? 6 : -6)} 66`, body, 4)).join('') + P('M28 40Q28 12 50 12Q72 12 72 40Q50 48 28 40Z', body) + eyes(43, 30, 14)],
[/Rùa/i, () => [30, 62].map(x => P(`M${x} 52H${x + 9}V64H${x}Z`, dark)).join('') + P('M22 54Q26 22 50 22Q74 22 78 54Z', body) + L('M36 30L44 54M64 30L56 54M30 42H70', dark, 1.5) + C(82, 48, 8, lite) + `<circle cx="84" cy="46" r="1.5" fill="${ink}"/>` + P('M40 22V12H45V16H48V12H53V16H56V12H61V22Z', dark)],
[/Sói|Hổ|Chó|Cáo|Kỳ Lân|Linh Thú/i, () => beast(name.includes('Hổ') ? L('M36 40L38 48M44 39L46 50M52 40L54 47', ink, 2) : name.includes('Lân') ? P('M68 28L78 8L73 30Z', '#f6c945') : name.includes('Thú') ? L('M64 26Q56 10 48 14M72 26Q80 10 90 14', lite, 2) : P('M30 40L36 28L40 38L46 28L50 40Z', lite))],
[/Bọ Cạp|Bọ/i, () => L('M50 48Q78 52 76 28Q74 14 62 18', body, 6) + P('M62 18L54 14L60 26Z', lite) + [36, 44, 54].map(x => L(`M${x} 50L${x - 8} 66M${x + 8} 50L${x + 16} 66`, dark, 2.5)).join('') + P('M30 50Q40 34 60 46Q50 60 30 50Z', body) + P('M30 48L12 36L22 34L18 26L32 42Z', body) + eyes(35, 45, 7)],
[/Golem|Thần Núi|Đống Cát|Cát$|Yeti|Earth/i, () => P('M32 66L34 44L20 48L22 30L38 30L40 18L60 16L64 30L80 32L80 50L68 44L68 66L54 66L50 52L46 66Z', body) + L('M40 32L48 42L44 50M62 32L58 40', dark, 1.5) + eyes(45, 25, 10)],
[/Phi Cơ/i, () => P('M12 40L40 34L62 14L66 18L56 34L82 32L92 22L96 25L90 40L84 46L56 46L66 62L62 66L40 46L16 46Z', body) + C(28, 40, 3, lite)],
[/Tàu Ngầm/i, () => P('M18 44Q18 30 40 30H70Q88 34 88 44Q88 58 66 58H38Q18 58 18 44Z', body) + P('M42 30V18H58V30Z', dark) + L('M52 18V8H60', lite, 2) + [34, 50, 66].map(x => C(x, 44, 4, lite)).join('') + P('M18 44L6 32V56Z', dark)],
[/Cỗ Máy|Máy|Robot|Chiến Giáp|Cơ Giới|Bạch Kim|Thợ Chế|Rubik/i, () => P('M34 66V40H66V66H56V56H44V66Z', body) + P('M22 40H34V58H22ZM66 40H78V58H66Z', dark) + P('M39 16H61V38H39Z', body) + L('M50 16V8', lite, 2) + C(50, 7, 2.5, lite) + `<rect x="43" y="23" width="14" height="5" fill="${lite}"/>` + C(50, 48, 5, lite) + L('M50 45V48L53 50', ink, 1.2)],
[/Lò/i, () => P('M26 66L34 20H48L50 66ZM52 66L58 30H70L76 66Z', body) + [[40, 14, 7], [47, 8, 5], [66, 23, 6]].map(([x, y, s]) => C(x, y, s, lite)).join('') + C(50, 54, 6, '#f97316')],
[/Xương/i, () => [30, 50, 70].map((x, i) => C(x, 34 + (i % 2) * -8, 10, '#e7e0cf') + `<circle cx="${x - 4}" cy="${33 - (i % 2) * 8}" r="2.5" fill="${ink}"/><circle cx="${x + 4}" cy="${33 - (i % 2) * 8}" r="2.5" fill="${ink}"/>` + L(`M${x} ${44 - (i % 2) * 8}V62M${x - 6} 50H${x + 6}`, '#e7e0cf', 2.5)).join('')],
[/Ma |Ma$|Bóng Ma|Hắc Ám|Vô Diện/i, () => P('M28 64Q24 14 50 12Q76 14 72 64L64 57L57 66L50 57L43 66L36 57Z', body) + C(41, 32, 4, ink) + C(59, 32, 4, ink) + eyes(41, 32, 18) + P('M44 44Q50 54 56 44Z', ink)],
[/Quỷ|Hỏa Diệm|Sa Ngã|Đêm|Dơi/i, () => wings(ink) + man(dark) + P('M42 24L34 10L47 20ZM58 24L66 10L53 20Z', body) + eyes(47, 28)],
[/Thiên Thần|Nữ Thần|Tự Do|Tiên|Valkyrie|Tinh Linh/i, () => wings('#f4f1e6') + man(body) + L('M42 16Q50 11 58 16', '#f6c945', 2.5)],
[/Nữ Hoàng|Vua|Vương|Chúa|Triều/i, () => P('M26 66L42 36H58L74 66Z', dark) + man(body) + crown(22) + L('M68 54V20', '#f6c945', 2.5) + C(68, 17, 4, lite)],
[/Pháp Sư|Phù Thủy|Tu Sĩ|Chiêu|Thủy Tổ/i, () => man(body) + P('M36 25L52 2L58 14L54 14L64 25Z', dark) + L('M70 66V20', '#8b5a2b', 2.5) + C(70, 17, 5, lite) + P('M44 33Q50 48 56 33Z', '#ddd')],
[/Kỵ|Chiến Binh|Hộ Vệ|Lính|Sát Thủ|Đao Phủ|Kẻ Cuồng|Damat/i, () => man(body) + P('M41 28Q40 15 50 15Q60 15 59 28L54 24H46Z', dark) + L('M50 15Q54 6 62 10', lite, 2.5) + (name.includes('Đao') ? L('M72 60V18', '#8b5a2b', 3) + P('M72 18Q90 22 84 40Q78 32 72 34Z', '#cbd5e1') : sword(70, '#dbe4ee')) + P('M22 40H38V52Q30 62 22 52Z', lite)],
// ---- đồ vật cho bài phép và bẫy ----
[/Kiếm|Gươm|Mũi Tên/i, () => `<g transform="rotate(35 50 36)">${sword(50, body)}</g><g transform="rotate(-35 50 36)">${sword(50, lite)}</g>`],
[/Đồng Hồ|Thời|Định Giá|Hẹn/i, () => P('M32 10H68V15H32ZM32 59H68V64H32Z', dark) + P('M36 15H64Q64 30 53 37Q64 44 64 59H36Q36 44 47 37Q36 30 36 15Z', lite) + P('M42 58Q50 44 58 58ZM42 22H58L50 33Z', body)],
[/Bom|Mồi Lửa|Nổ/i, () => C(46, 44, 18, dark) + P('M54 26L60 20L68 28L62 34Z', body) + L('M64 22Q70 10 80 14', lite, 2) + P('M80 4L83 11L91 12L84 17L86 25L79 20L72 24L75 16L70 10L78 11Z', '#f97316')],
[/Liên Kết|Chuyền|Giao Kèo|Vòng Vây/i, () => [[32, 30], [48, 40], [64, 50]].map(([x, y]) => `<ellipse cx="${x}" cy="${y}" rx="13" ry="8" transform="rotate(35 ${x} ${y})" fill="none" stroke="${lite}" stroke-width="5"/>`).join('') + C(72, 20, 5, body)],
[/Khiên|Gương|Tường|Thành|Gia Cố|Phản/i, () => P('M26 14L50 8L74 14Q74 48 50 66Q26 48 26 14Z', body) + P('M34 20L50 16L66 20Q66 44 50 57Q34 44 34 20Z', lite) + L('M40 40L60 22M46 48L62 34', '#fff', 2.5)],
[/Sóng|sóng|Biển|biển|Dòng|Thủy|Xé|Xoáy|Lốc|Hút|Hấp Dẫn|Gió|Áp Suất/i, () => [26, 20, 14, 8, 3].map((s, i) => L(`M${50 - s} 36A${s} ${s * 0.8} 0 1 ${i % 2} ${50 + s} 36`, i % 2 ? lite : body, 4)).join('') + C(50, 36, 3, '#fff')],
[/Sét|Thiên Lôi|Bùng|Chấn|Động/i, () => P('M56 4L30 40H46L38 68L72 28H54L68 4Z', '#fde047') + L('M22 20L30 24M76 50L86 54M24 58L32 52', lite)],
[/Mắt|Thôi Miên|Sương|Che|Mù/i, () => P('M12 36Q50 2 88 36Q50 70 12 36Z', lite) + C(50, 36, 14, body) + C(50, 36, 6, ink) + `<circle cx="54" cy="32" r="3" fill="#fff"/>`],
[/Hồi|Sinh|Phước|Hồi Phục|Suối|Bình Minh|Tro/i, () => C(50, 36, 20, glow) + P('M50 58Q22 40 30 24Q40 12 50 26Q60 12 70 24Q78 40 50 58Z', body) + L('M50 28V46M41 37H59', '#fff', 4)],
[/Băng/i, () => [0, 60, 120].map(a => `<g transform="rotate(${a} 50 36)">${L('M50 8V64M43 14L50 21L57 14M43 58L50 51L57 58', lite, 3)}</g>`).join('')]
].find(x => x[0].test(name));
const T = (x, y, t, s = 9, col = lite) => `<text x="${x}" y="${y}" font-size="${s}" font-weight="bold" fill="${col}" text-anchor="middle">${t}</text>`;
const Q = (x, y, w, ht, col) => P(`M${x} ${y}h${w}v${ht}h${-w}Z`, col);
const gem = (x, y, s, col) => P(`M${x} ${y - s * 1.6}L${x + s} ${y}L${x} ${y + s * 1.6}L${x - s} ${y}Z`, col) + L(`M${x} ${y - s}L${x - s / 2} ${y}`, '#fff', .8);
const gear = (x, y, s, col) => Array.from({ length: 8 }, (_, i) => `<g transform="rotate(${i * 45} ${x} ${y})">${Q(x - 2, y - s - 4, 4, 5, col)}</g>`).join('') + C(x, y, s, col) + C(x, y, s / 2.6, dark);
const rock = (x, y, s, col) => P(`M${x - s} ${y}L${x - s * .6} ${y - s}L${x + s * .4} ${y - s * 1.1}L${x + s} ${y - s * .2}L${x + s * .5} ${y + s * .5}Z`, col);
const own = {
'Chiến Binh Mùa Đông': () => man('#7dd3fc') + P('M40 38Q50 30 60 38L56 46H44Z', '#f8fafc') + P('M41 26Q40 12 50 12Q60 12 59 26Z', '#64748b') + P('M42 18L30 8L40 24ZM58 18L70 8L60 24Z', '#f1f5f9') + L('M74 60V18', '#8b5a2b', 3) + P('M74 16L88 24L84 40L74 34Z', '#bae6fd') + gem(22, 44, 6, '#e0f2fe') + gem(16, 56, 4, '#bae6fd'),
'Kẻ Cuồng Chiến': () => man('#b91c1c') + P('M42 24L44 8L48 18L52 4L55 18L62 10L58 24Z', '#f97316') + L('M43 25L48 28M57 25L52 28', ink, 1.6) + P('M45 32Q50 37 55 32Z', '#fff') + [[26, -30], [74, 30]].map(([x, a]) => `<g transform="rotate(${a} ${x} 40)">${L(`M${x} 62V22`, '#8b5a2b', 3)}${P(`M${x - 12} 20Q${x} 30 ${x + 12} 20Q${x + 12} 40 ${x} 34Q${x - 12} 40 ${x - 12} 20Z`, '#cbd5e1')}</g>`).join('') + L('M44 46L56 60M56 46L44 60', '#fde047', 1.5),
'Phù Thủy Tinh Linh': () => P('M46 40Q16 10 20 34Q22 48 46 46ZM54 40Q84 10 80 34Q78 48 54 46Z', '#bbf7d0', 'opacity=".75"') + man('#16a34a') + P('M42 28L34 16L45 22ZM58 28L66 16L55 22Z', '#e8c3a0') + P('M42 22Q50 10 58 22Q54 18 50 21Q46 18 42 22Z', '#fde047') + L('M70 62Q66 40 72 20', '#a16207', 2.5) + [[72, 14], [66, 20], [78, 22]].map(([x, y]) => C(x, y, 4, '#f9a8d4')).join('') + [[20, 56], [30, 12], [84, 48]].map(([x, y]) => C(x, y, 2, '#fef9c3')).join(''),
'Tinh Linh Pha Lê': () => [[22, 30, 7], [78, 24, 9], [80, 52, 5], [20, 54, 5]].map(([x, y, s]) => gem(x, y, s, '#a5f3fc')).join('') + gem(50, 22, 9, '#e0f2fe') + eyes(46, 22, 8) + P('M50 34L66 44L58 66H42L34 44Z', '#67e8f9') + L('M50 34V66M34 44L58 66M66 44L42 66', '#fff', .8),
'Nữ Thần Chiến Trận': () => wings('#fff7d6') + man('#dc2626') + P('M38 30Q34 10 50 10Q66 10 62 30L57 20H43Z', '#f6c945') + P('M50 10Q60 0 70 8Q58 8 56 14Z', '#ef4444') + L('M72 66V8', '#f6c945', 2.5) + P('M72 2L78 14H66Z', '#e2e8f0') + C(28, 48, 11, '#f6c945') + P('M28 40L31 47L38 48L32 52L34 60L28 55L22 60L24 52L18 48L25 47Z', '#fff'),
'Thánh Kỵ Sĩ Ánh Sáng': () => P('M36 34L22 66H44Z', '#1d4ed8') + man('#e2e8f0') + Q(40, 17, 20, 20, '#cbd5e1') + Q(43, 25, 14, 3, ink) + L('M50 17V8Q58 2 64 10', '#f6c945', 3) + sword(76, '#fef08a') + P('M20 36H40V50Q30 66 20 50Z', '#f8fafc') + L('M30 40V58M23 47H37', '#f6c945', 3),
'Kẻ Tự Sát': () => man('#7c2d12') + [40, 46, 52].map(x => Q(x, 42, 5, 14, '#dc2626')).join('') + L('M42 42Q30 20 40 12', '#1f2937', 1.5) + P('M40 2L43 10L50 11L44 15L46 22L40 17L34 22L36 15L30 11L37 10Z', '#fde047') + L('M43 26L48 28M57 26L52 28M45 34L55 33', ink, 1.4),
'Vĩ Nhân Cuối Cùng': () => man('#44403c') + P('M43 31Q50 56 57 31Q50 36 43 31Z', '#d6d3d1') + P('M40 24Q50 10 60 24Q50 18 40 24Z', '#a8a29e') + P('M22 40Q30 36 38 42V58Q30 52 22 56ZM38 42Q46 36 52 40V54Q46 52 38 58Z', '#eadbb2') + L('M72 66V16Q72 10 80 12', '#8b5a2b', 3) + C(82, 18, 5, '#fef08a'),
'Kiến Trúc Sư Đá Ngầm': () => man('#0f766e') + P('M40 25Q40 13 50 13Q60 13 60 25Z', '#facc15') + Q(38, 24, 24, 3, '#eab308') + Q(16, 40, 22, 16, '#1e3a8a') + L('M19 52L26 44L34 52M19 47H34', '#bfdbfe', 1) + [[68, 66], [78, 66], [73, 57], [84, 57], [79, 48]].map(([x, y]) => Q(x - 5, y - 8, 10, 8, '#a8a29e')).join(''),
'Chế Tác Viên Thạch Anh': () => man('#7e22ce') + C(46, 27, 3.5, '#bae6fd') + C(54, 27, 3.5, '#bae6fd') + Q(18, 52, 36, 5, '#8b5a2b') + gem(26, 42, 6, '#f0abfc') + gem(38, 46, 4, '#e9d5ff') + L('M68 50L82 26', '#8b5a2b', 3) + Q(74, 18, 16, 9, '#94a3b8') + L('M44 44L50 50M48 40L56 44', '#fff', 1),
'Thợ Rèn Tinh Thể': () => man('#334155') + P('M43 44H57L60 66H40Z', '#78350f') + P('M43 31Q50 48 57 31Z', '#e2e8f0') + L('M64 42L78 20', '#8b5a2b', 3) + Q(70, 12, 18, 10, '#64748b') + P('M14 48H40L34 54H30V66H20V54Z', '#1f2937') + gem(27, 38, 6, '#7dd3fc') + L('M18 30L22 34M36 30L32 34M27 22V28', '#fde047', 1.5),
'Lính Đánh Thuê': () => man('#4d7c0f') + P('M41 26Q40 14 50 14Q60 14 59 26L50 22Z', '#365314') + Q(41, 24, 9, 5, ink) + L('M42 40L58 60', '#1c1917', 3) + L('M68 58L80 14', '#1f2937', 4) + Q(72, 30, 7, 14, '#8b5a2b') + P('M16 46Q24 36 32 46Q36 64 24 64Q12 64 16 46Z', '#a16207') + T(24, 58, '$', 12, '#fde047'),
'Hợp Thể Alpha': () => man('#475569') + P('M42 24Q42 16 50 20V36Q42 34 42 24Z', '#f87171') + P('M58 24Q58 16 50 20V36Q58 34 58 24Z', '#60a5fa') + [[18, 20, '#ef4444'], [84, 20, '#3b82f6'], [50, 8, '#22c55e']].map(([x, y, col]) => L(`M${x} ${y}L50 46`, col, 1.5) + C(x, y, 6, col)).join('') + C(50, 46, 6, '#fff') + T(50, 50, 'α', 11, ink),
'Sứ Giả Đoạt Mệnh': () => wings('#1f1230') + P('M34 66Q34 20 50 12Q66 20 66 66Z', '#2e1065') + C(50, 28, 9, '#e7e0cf') + C(46, 27, 2.2, ink) + C(54, 27, 2.2, ink) + L('M46 33H54', ink, 1) + L('M74 66L68 10', '#8b5a2b', 3) + P('M68 10Q40 0 30 24Q48 12 70 18Z', '#cbd5e1') + C(26, 50, 6, '#f87171') + L('M26 44Q30 36 24 32', '#fca5a5', 1.5),
'Chiến Binh Damat': () => man('#b45309') + P('M40 24Q50 4 60 24Q66 20 62 30L56 20H44L38 30Q34 20 40 24Z', '#fef3c7') + C(50, 19, 3, '#dc2626') + [-1, 1].map(d => P(`M${50 + d * 18} 20Q${50 + d * 40} 30 ${50 + d * 28} 58Q${50 + d * 30} 36 ${50 + d * 18} 26Z`, '#e2e8f0')).join('') + Q(42, 46, 16, 4, '#f6c945') + T(82, 14, '▲', 9, '#4ade80'),
'Golem Đất': () => rock(50, 52, 20, '#a16207') + rock(50, 24, 11, '#ca8a04') + rock(24, 48, 10, '#92400e') + rock(76, 48, 10, '#92400e') + rock(82, 20, 8, '#78350f') + L('M72 28L66 34M86 30L84 36', lite, 1.5) + Q(36, 54, 10, 12, '#78350f') + Q(54, 54, 10, 12, '#78350f') + eyes(45, 18, 10) + L('M42 40L50 48L46 54M60 38L56 46', '#4ade80', 2),
'Earth 001': () => Q(34, 30, 32, 26, '#475569') + Q(36, 56, 10, 10, '#334155') + Q(54, 56, 10, 10, '#334155') + Q(18, 30, 14, 24, '#64748b') + Q(68, 30, 14, 24, '#64748b') + C(50, 42, 10, '#2563eb') + P('M44 38Q50 34 54 39L50 44L46 42ZM52 47L58 44L56 50Z', '#22c55e') + Q(39, 13, 22, 16, '#94a3b8') + Q(42, 18, 16, 5, '#f87171') + T(50, 63, '001', 7, '#fde047'),
'Đống Cát Bụi': () => P('M10 66Q30 30 46 46Q58 20 72 44Q84 38 92 66Z', '#d6a75c') + eyes(44, 54, 14) + P('M44 60Q52 66 60 60Z', ink) + [[20, 24], [80, 18], [66, 10], [32, 14]].map(([x, y]) => L(`M${x} ${y}q8 -6 12 0t-6 4`, '#fde68a', 1.5)).join('') + [[28, 36], [76, 32], [54, 16]].map(([x, y]) => C(x, y, 2, '#fde68a')).join(''),
'Cát': () => C(50, 52, 12, '#eab35a') + eyes(46, 49, 8) + L('M46 56Q50 59 54 56', ink, 1.2) + L('M40 52L32 46M60 52L68 46M45 63L42 68M55 63L58 68', '#a16207', 2.5) + P('M47 40Q50 28 56 34Q52 34 51 41Z', '#65a30d') + [[24, 64], [30, 66], [72, 65], [80, 62]].map(([x, y]) => C(x, y, 1.5, '#fde68a')).join(''),
'Yeti': () => P('M26 66Q14 40 30 28Q34 8 50 8Q66 8 70 28Q86 40 74 66L62 66L58 52H42L38 66Z', '#f1f5f9') + P('M40 24Q50 16 60 24Q62 40 50 42Q38 40 40 24Z', '#93c5fd') + eyes(45, 27, 10) + P('M43 34Q50 30 57 34L54 39L52 35L48 35L46 39Z', ink) + L('M30 34L18 50M70 34L82 50', '#e2e8f0', 7) + L('M16 50l-4 6m6-5v8m4-9l3 6M84 50l4 6m-6-5v8m-4-9l-3 6', '#1e3a8a', 1.5),
'Thần Núi': () => P('M8 66L34 20L42 32L50 8L62 30L68 22L92 66Z', '#78716c') + P('M50 8L58 22L53 20L50 27L46 19L43 22Z', '#fff') + L('M36 40L46 38M54 38L64 40', ink, 2.5) + eyes(39, 44, 20) + P('M40 54Q50 48 60 54Q58 66 50 68Q42 66 40 54Z', '#d6d3d1') + [[22, 56], [78, 56]].map(([x, y]) => P(`M${x} ${y - 10}L${x + 7} ${y + 4}H${x - 7}Z`, '#15803d')).join(''),
'Thợ Chế Tạo': () => man('#c2410c') + P('M40 24Q50 10 60 24Z', '#78716c') + C(46, 27, 3.5, '#fde68a') + C(54, 27, 3.5, '#fde68a') + gear(22, 44, 9, '#94a3b8') + gear(80, 24, 7, '#f6c945') + L('M68 56L80 44', '#cbd5e1', 4) + C(82, 42, 4, '#cbd5e1') + Q(16, 56, 20, 9, '#b91c1c'),
'Chiến Giáp Xung Kích': () => P('M24 62L6 66L16 56L4 50L26 48Z', '#f97316') + P('M32 30L70 22L78 46L56 52L62 66H50L44 52L34 64H24L34 46Z', '#64748b') + P('M48 10L64 12L62 26L46 26Z', '#94a3b8') + Q(52, 16, 12, 4, '#22d3ee') + P('M68 30L96 36L72 44Z', '#e2e8f0') + C(52, 36, 5, '#22d3ee') + L('M6 24H24M10 34H28', '#fff', 1.5),
'Chúa Tể Cơ Giới': () => P('M20 66L28 30L40 38L50 30L60 38L72 30L80 66Z', '#1f2937') + Q(38, 36, 24, 24, '#475569') + [-1, 1].map(d => gear(50 + d * 26, 30, 8, '#b45309')).join('') + Q(40, 14, 20, 20, '#64748b') + crown(15) + Q(43, 21, 14, 4, '#ef4444') + C(50, 47, 7, '#ef4444') + gem(50, 47, 3, '#fecaca') + L('M45 29H55', ink, 1.5),
'Cỗ Máy Tik Tack': () => [-1, 1].map(d => C(50 + d * 20, 14, 9, '#f6c945')).join('') + C(50, 40, 25, '#dc2626') + C(50, 40, 19, '#f8fafc') + [0, 90, 180, 270].map(a => `<g transform="rotate(${a} 50 40)">${L('M50 23V27', ink, 1.8)}</g>`).join('') + L('M50 40V27M50 40L61 45', ink, 2.5) + C(50, 40, 2.5, '#dc2626') + L('M34 60L28 68M66 60L72 68', '#94a3b8', 4) + gear(86, 52, 6, '#94a3b8') + T(16, 40, 'TIK', 8) + T(84, 30, 'TACK', 8),
'Cỗ Máy Nghiền Nát': () => Q(22, 24, 44, 24, '#d97706') + Q(30, 10, 24, 16, '#b45309') + Q(34, 14, 16, 8, '#bae6fd') + Q(12, 50, 60, 14, '#1f2937') + [20, 34, 48, 62].map(x => C(x, 57, 5, '#6b7280')).join('') + gear(80, 40, 13, '#cbd5e1') + rock(88, 66, 6, '#a8a29e') + rock(74, 68, 4, '#a8a29e') + L('M22 24V8', '#6b7280', 4) + C(20, 6, 4, '#9ca3af'),
'Cỗ Máy Tái Chế Hồn': () => Q(30, 30, 40, 34, '#4c1d95') + P('M26 30L34 20H66L74 30Z', '#6d28d9') + C(50, 47, 12, '#0f0a1e') + [0, 120, 240].map(a => `<g transform="rotate(${a} 50 47)">${P('M46 38L54 36L56 42Z', '#4ade80')}</g>`).join('') + [[22, 14], [78, 10]].map(([x, y]) => P(`M${x - 7} ${y + 10}Q${x - 8} ${y - 8} ${x} ${y - 8}Q${x + 8} ${y - 8} ${x + 7} ${y + 10}l-4 -3l-3 3l-3 -3Z`, '#a5f3fc') + eyes(x - 3, y, 6)).join('') + L('M28 20Q40 8 46 22M72 16Q62 8 54 22', '#a5f3fc', 1.5),
'Tế Tư Hắc Ám': () => P('M30 66Q30 16 50 10Q70 16 70 66Z', '#1e1033') + P('M40 30Q40 18 50 18Q60 18 60 30Q56 40 50 40Q44 40 40 30Z', '#000') + eyes(46, 29, 8) + Q(47, 42, 6, 20, '#7c3aed') + C(50, 46, 5, '#dc2626') + L('M74 66V22', '#8b5a2b', 3) + C(74, 18, 6, '#e7e0cf') + eyes(72, 18, 4) + [18, 28].map((x, i) => Q(x, 44 + i * 6, 4, 18, '#e7e0cf') + P(`M${x + 2} ${34 + i * 6}q5 7 0 9q-5 -2 0 -9Z`, '#a855f7')).join(''),
'Ma Đế Hỗn Mang': () => [0, 60, 120, 180, 240, 300].map((a, i) => `<g transform="rotate(${a} 50 36)">${L('M50 36Q68 20 62 2', ['#ef4444', '#3b82f6', '#a855f7'][i % 3], 5)}</g>`).join('') + P('M32 30Q32 12 50 16Q68 12 68 30Q68 56 50 62Q32 56 32 30Z', '#111827') + P('M34 20L22 2L44 16ZM66 20L78 2L56 16Z', '#f87171') + crown(17) + eyes(42, 34, 16) + C(50, 25, 3, '#fde047') + P('M40 46L45 52L50 46L55 52L60 46Q50 58 40 46Z', '#fff'),
'Hồi Sinh Hắc Ám': () => P('M58 66V34Q70 16 82 34V66Z', '#6b7280') + T(70, 46, 'R.I.P', 8, '#1f2937') + P('M14 66Q30 52 48 66Z', '#3b2410') + L('M30 62V36', '#86a88a', 7) + L('M30 38L20 24M30 38L27 18M30 38L35 18M30 38L41 26M30 42L18 34', '#86a88a', 3.5) + [[18, 12], [44, 10], [50, 30]].map(([x, y]) => gem(x, y, 3, '#c084fc')).join(''),
'Vô Diện': () => man('#334155') + `<ellipse cx="50" cy="25" rx="12" ry="14" fill="#e8c3a0" stroke="${ink}" stroke-width=".9"/>` + L('M38 22Q40 8 52 10Q64 10 62 24', '#1f2937', 4) + T(22, 30, '?', 18) + T(80, 22, '?', 13) + T(76, 48, '?', 9) + [[18, 46], [84, 58]].map(([x, y]) => `<ellipse cx="${x}" cy="${y}" rx="7" ry="9" fill="#f8fafc" stroke="${ink}" transform="rotate(${x > 50 ? 20 : -20} ${x} ${y})"/>` + L(`M${x - 4} ${y - 2}h3M${x + 1} ${y - 2}h3M${x - 2} ${y + 3}q2 2 4 0`, ink, 1)).join(''),
'Tu Sĩ Quang Minh': () => man('#fef3c7') + C(50, 19, 6.5, '#e8c3a0') + `<circle cx="50" cy="20" r="14" fill="none" stroke="#fde047" stroke-width="2.5"/>` + [0, 1, 2, 3, 4, 5].map(i => C(40 + i * 4, 40 + Math.sin(i / 5 * 3.14) * 8, 2, '#92400e')).join('') + P('M44 52Q50 40 56 52L50 58Z', '#e8c3a0') + gem(22, 30, 4, '#fef08a') + gem(78, 30, 4, '#fef08a'),
'Chiêu Quang Giả': () => man('#1d4ed8') + P('M38 24Q50 4 62 24Z', '#1e3a8a') + [[-1, 22], [1, 78]].map(([d, x]) => L(`M${50 + d * 12} 46L${x} 36`, '#1d4ed8', 5) + C(x, 32, 8, '#fef08a') + C(x, 32, 3, '#fff')).join('') + L('M30 20L50 8L70 20', '#fde047', 1.5) + T(50, 60, '✦', 10, '#fde047'),
'Kẻ Chiêu Hồn': () => man('#14532d') + P('M38 30Q36 12 50 12Q64 12 62 30Q58 18 50 18Q42 18 38 30Z', '#052e16') + eyes(46, 27, 8) + [[20, 44], [80, 40], [72, 12]].map(([x, y]) => C(x, y, 7, '#d9f99d') + C(x - 2.5, y - 1, 1.6, ink) + C(x + 2.5, y - 1, 1.6, ink) + L(`M${x} ${y + 7}Q${x - 8} ${y + 16} ${x - 2} ${y + 22}`, '#86efac', 1.5)).join(''),
'Đại Pháp Sư Tà Thuật': () => man('#581c87') + P('M34 26L50 0L66 26Z', '#3b0764') + gem(50, 16, 3, '#f87171') + P('M43 31Q50 60 57 31Q50 36 43 31Z', '#9ca3af') + `<circle cx="50" cy="50" r="17" fill="none" stroke="#e879f9" stroke-width="1.5"/>` + L('M50 33L60 64L34 45H66L40 64Z', '#e879f9', 1) + C(20, 38, 7, '#a855f7') + C(80, 38, 7, '#a855f7'),
'Pháp Sư Băng Tuyết': () => man('#e0f2fe') + P('M38 25Q40 6 50 8Q62 6 62 25L56 18H44Z', '#38bdf8') + L('M74 66V18', '#93c5fd', 3) + [0, 60, 120].map(a => `<g transform="rotate(${a} 74 14)">${L('M74 4V24', '#fff', 2)}</g>`).join('') + [[14, 56], [24, 62], [32, 58]].map(([x, y]) => gem(x, y, 4, '#bae6fd')).join('') + L('M20 20q10 -8 18 2t-8 10', '#fff', 1.5),
'Pháp Sư Giông Tố': () => man('#365314') + P('M36 26L46 4L64 26Z', '#1a2e05') + [[22, 16], [78, 14]].map(([x, y]) => [-7, 0, 7].map(d => C(x + d, y + (d ? 2 : -3), 6, '#64748b')).join('') + P(`M${x} ${y + 8}l-6 12h5l-3 12l11 -16h-5l4 -8Z`, '#fde047')).join('') + L('M30 62q20 8 40 0M36 56q14 5 28 0', '#bbf7d0', 2),
'Phù Thủy Già Cuỗi': () => man('#7f1d1d') + P('M30 24H70L58 20L62 2L44 18Z', '#450a0a') + P('M42 31Q36 62 50 54Q64 62 58 31Q50 37 42 31Z', '#f8fafc') + L('M72 66Q64 40 76 18Q86 10 84 22', '#78350f', 3) + C(79, 21, 4, '#4ade80') + Q(16, 40, 15, 19, '#78350f') + T(23, 53, '★', 9, '#fde047'),
'Thiên Thần Bão Tố': () => wings('#cbd5e1') + man('#0f766e') + L('M40 17Q50 11 60 17', '#fde047', 2) + L('M72 66V12', '#e2e8f0', 2.5) + P('M72 2l6 10h-12Z', '#22d3ee') + [0, 1, 2].map(i => L(`M${18 + i * 3} ${52 + i * 5}q16 8 34 0t30 -2`, '#a7f3d0', 1.8)).join('') + P('M26 6l-5 12h5l-4 12l12 -16h-6l4 -8Z', '#fde047'),
'Thiên Thần Sa Ngã': () => P('M44 36Q16 14 8 46L18 40L20 52L28 44L34 56L44 46Z', '#111827') + P('M56 36Q76 22 92 30Q82 32 84 40Q74 36 72 48Z', '#f3f4f6') + man('#374151') + L('M38 10Q50 4 62 14', '#a8a29e', 2.5) + L('M47 29v6', '#60a5fa', 1.5) + [[14, 58], [22, 64], [82, 56]].map(([x, y]) => P(`M${x} ${y}q6 -8 10 -2q-6 0 -10 2Z`, '#111827')).join(''),
'Tiên Kiếm Song Đao': () => wings('#d9f99d') + man('#15803d') + C(50, 17, 6, '#1f2937') + L('M42 16L58 12', '#f472b6', 2) + [-40, 40].map(a => `<g transform="rotate(${a} 50 44)">${sword(50, '#ecfeff')}</g>`).join('') + [[16, 20], [84, 22], [80, 58]].map(([x, y]) => P(`M${x} ${y}q5 -7 9 0q-4 6 -9 0Z`, '#f9a8d4')).join(''),
'Nữ Thần Tự Do': () => man('#5eead4') + [-60, -30, 0, 30, 60].map(a => `<g transform="rotate(${a} 50 26)">${P('M47 18L50 2L53 18Z', '#99f6e4')}</g>`).join('') + C(50, 27, 8, '#99f6e4') + eyes(47, 27) + L('M62 42L74 22', '#5eead4', 5) + Q(71, 14, 7, 9, '#f6c945') + P('M74 14Q66 6 75 0Q84 8 74 14Z', '#f97316') + Q(24, 42, 12, 17, '#99f6e4'),
'Bóng Ma Lây Nhiễm': () => P('M30 64Q26 16 50 14Q74 16 70 64L62 56L56 66L48 56L40 66Z', '#84cc16', 'opacity=".9"') + C(42, 32, 5, ink) + C(59, 30, 7, ink) + eyes(42, 32, 17) + P('M40 46Q50 58 62 44Z', ink) + [[18, 24], [82, 18], [80, 52], [20, 52]].map(([x, y]) => [0, 45, 90, 135].map(a => `<g transform="rotate(${a} ${x} ${y})">${L(`M${x - 7} ${y}h14`, '#bef264', 1.5)}</g>`).join('') + C(x, y, 4, '#4d7c0f')).join(''),
'Ma Đoạt Mạng': () => P('M34 66Q26 18 50 10Q74 18 66 66L56 56L50 66L44 56Z', '#3b0764') + P('M40 26Q40 16 50 16Q60 16 60 26Q60 36 50 38Q40 36 40 26Z', '#0b0212') + eyes(46, 26, 8) + [-1, 1].map(d => L(`M${50 + d * 14} 40Q${50 + d * 28} 36 ${50 + d * 30} 24`, '#c4b5fd', 3) + L(`M${50 + d * 30} 24l${d * 6} -6m${-d * 6} 6l0 -9m0 9l${-d * 6} -6`, '#c4b5fd', 1.5)).join('') + P('M50 54C38 44 44 38 50 44C56 38 62 44 50 54Z', '#ef4444') + L('M50 43l-3 5l5 2l-2 5', ink, 1),
'Thủy Quái Vực Thẳm': () => P('M26 44Q28 14 50 14Q74 14 74 44Q50 56 26 44Z', '#4338ca') + C(50, 32, 10, '#fef08a') + Q(48, 24, 4, 16, ink) + [26, 38, 62, 74].map((x, i) => L(`M${x} 44q${i < 2 ? -20 : 20} 6 ${i < 2 ? -12 : 12} 20t${i < 2 ? -6 : 6} 4`, '#6366f1', 5)).join('') + P('M38 48L42 56L46 49L50 58L54 49L58 56L62 48Z', '#fff') + C(18, 16, 3, '#bae6fd') + C(84, 24, 2, '#bae6fd'),
'Lốc Xoáy Song Sinh': () => [28, 72].map((x, k) => [16, 13, 10, 7, 4].map((w, i) => `<ellipse cx="${x + (i % 2 ? 2 : -2)}" cy="${14 + i * 11}" rx="${w}" ry="4.5" fill="${k ? '#5eead4' : '#a7f3d0'}" stroke="${ink}" stroke-width=".8"/>`).join('')).join('') + gem(50, 22, 4, '#fde047') + Q(46, 44, 8, 11, '#eadbb2'),
'Cơn Lốc Cuồng Nộ': () => [32, 26, 21, 15, 10, 6].map((w, i) => `<ellipse cx="${50 + (i % 2 ? 5 : -4)}" cy="${10 + i * 10.5}" rx="${w}" ry="5.5" fill="${i % 2 ? '#4ade80' : '#16a34a'}" stroke="${ink}" stroke-width=".9"/>`).join('') + P('M36 16L48 22L38 26ZM64 16L52 22L62 26Z', '#fde047') + L('M42 31l4 -3l4 3l4 -3l4 3', ink, 1.5) + Q(12, 40, 9, 9, '#a16207') + rock(86, 22, 7, '#a8a29e'),
'Áp Suất Vực Sâu': () => Q(32, 26, 36, 30, '#94a3b8') + P('M32 30L44 36L40 42L48 46L32 52Z', '#475569') + [[50, 4, 0], [50, 68, 180], [14, 40, -90], [86, 40, 90]].map(([x, y, a]) => `<g transform="rotate(${a} ${x} ${y})">${P(`M${x - 5} ${y}h10v9h6l-11 11l-11 -11h6Z`, '#38bdf8')}</g>`).join(''),
'Cơn sóng vỗ bờ': () => P('M0 66Q6 20 46 14Q76 12 70 34Q66 22 52 28Q40 36 54 52Q66 62 100 58V70H0Z', '#0ea5e9') + L('M12 50Q20 24 46 20M24 58Q24 36 44 28', '#bae6fd', 2.5) + [[70, 34], [64, 22], [74, 24], [56, 16]].map(([x, y]) => C(x, y, 3, '#fff')).join('') + P('M68 62L90 56L100 66H66Z', '#fcd34d') + Q(82, 44, 4, 16, '#b45309') + P('M84 44L98 48L84 53Z', '#ef4444'),
'Vùng biển lặng': () => C(74, 18, 10, '#fef3c7') + Q(-40, 40, 180, 30, '#0369a1') + [46, 54, 62].map((y, i) => L(`M${20 + i * 8} ${y}h${60 - i * 16}`, '#bae6fd', 1.5)).join('') + P('M26 40Q30 50 46 50Q52 46 54 40Z', '#92400e') + L('M40 40V12', '#78350f', 2) + P('M41 12L58 36H41Z', '#f8fafc') + P('M70 44h10M72 48h6', 'none'),
'Sóng Hấp Dẫn': () => [36, 27, 18].map(w => `<ellipse cx="50" cy="36" rx="${w}" ry="${w * .55}" fill="none" stroke="#c4b5fd" stroke-width="2" stroke-dasharray="7 4"/>`).join('') + C(50, 36, 11, '#000') + [[14, 20], [86, 52], [80, 14]].map(([x, y]) => rock(x, y, 5, '#a8a29e') + L(`M${x} ${y}Q50 ${y} 50 36`, '#fff', .8)).join(''),
'Xé Toạc Không Gian': () => P('M54 0L42 22L52 28L38 46L48 50L42 72L62 44L52 40L68 22L58 18L66 0Z', '#0b0220') + [[52, 14], [50, 36], [48, 56], [57, 28]].map(([x, y]) => C(x, y, 1.5, '#fff')).join('') + L('M20 20L36 32M80 54L64 42', '#f0abfc', 2) + P('M14 44l14 -4l-4 14ZM76 14l12 6l-10 8Z', '#a78bfa'),
'Dòng Chảy Ngược': () => [22, 50, 78].map(x => L(`M${x} 66C${x - 14} 50 ${x + 14} 38 ${x} 18`, '#38bdf8', 7) + P(`M${x - 9} 20L${x} 6L${x + 9} 20Z`, '#bae6fd')).join('') + [[36, 30], [64, 48]].map(([x, y]) => P(`M${x} ${y}q8 -6 14 0l5 -4v9l-5 -4q-6 6 -14 -1Z`, '#fbbf24')).join(''),
'Suối Nguồn Sinh Mệnh': () => P('M14 54Q50 40 86 54L78 66H22Z', '#a8a29e') + `<ellipse cx="50" cy="53" rx="30" ry="7" fill="#22d3ee" stroke="${ink}"/>` + Q(45, 32, 10, 20, '#d6d3d1') + [-1, 1].map(d => L(`M50 30Q${50 + d * 18} 4 ${50 + d * 24} 44`, '#a5f3fc', 3)).join('') + P('M50 30C36 18 44 8 50 16C56 8 64 18 50 30Z', '#4ade80') + T(18, 32, '+', 14, '#86efac') + T(82, 26, '+', 11, '#86efac'),
'Tìm Chốn Bình Minh': () => [0, 30, 60, 90, 120, 150, 180].map(a => `<g transform="rotate(${a} 50 48)">${L('M14 48H26', '#fde047', 3)}</g>`).join('') + P('M30 50Q30 28 50 28Q70 28 70 50Z', '#fb923c') + P('M-10 66L24 44L44 56L66 42L110 66Z', '#365314') + L('M46 66Q54 60 50 54T56 50', '#fde68a', 2.5) + L('M16 18q5 -5 9 0q4 -5 9 0M72 14q4 -4 7 0q3 -4 7 0', ink, 1.2),
'Nhẫn Tái Sinh': () => `<circle cx="50" cy="46" r="17" fill="none" stroke="#f6c945" stroke-width="6"/>` + gem(50, 24, 6, '#34d399') + wings('#f97316').replace('<path', '<path opacity=".85"') + `<circle cx="50" cy="46" r="17" fill="none" stroke="#f6c945" stroke-width="6"/>` + gem(50, 26, 6, '#34d399'),
'Gương Phản Chiếu': () => Q(46, 56, 8, 12, '#b45309') + `<ellipse cx="50" cy="32" rx="22" ry="27" fill="#f6c945" stroke="${ink}"/><ellipse cx="50" cy="32" rx="17" ry="22" fill="#bae6fd" stroke="${ink}"/>` + L('M40 24L50 14M42 34L58 18', '#fff', 2.5) + L('M4 12L34 30', '#ef4444', 4) + L('M34 30L6 52', '#fde047', 4) + P('M4 56l12 -10v12Z', '#fde047'),
'Khiên Năng Lượng': () => man('#475569') + P('M50 2L84 20V52L50 70L16 52V20Z', '#22d3ee', 'opacity=".38"') + L('M50 2L84 20V52L50 70L16 52V20ZM16 20L50 38L84 20M50 38V70', '#a5f3fc', 1.3) + T(12, 12, '⚡', 10) + T(90, 66, '⚡', 10),
'Tường Thành Kiên Cố': () => Q(8, 34, 84, 32, '#9ca3af') + [8, 72].map(x => Q(x, 16, 20, 50, '#78716c') + P(`M${x - 2} 16L${x + 10} 2L${x + 22} 16Z`, '#b91c1c') + Q(x + 7, 26, 6, 10, ink)).join('') + [30, 42, 54, 66].map(x => Q(x, 28, 7, 7, '#9ca3af')).join('') + P('M40 66V50Q50 38 60 50V66Z', '#78350f') + L('M30 46h12M60 46h10M28 56h12M62 58h10', ink, .8),
'Mưa Băng Phản Kích': () => [-1, 0, 1].map(d => C(50 + d * 20, d ? 16 : 10, 12, '#64748b')).join('') + [[16, 32], [32, 44], [50, 30], [66, 48], [84, 34], [42, 58], [76, 60]].map(([x, y]) => P(`M${x + 5} ${y - 8}L${x + 3} ${y + 6}L${x - 5} ${y + 12}L${x - 1} ${y - 2}Z`, '#bae6fd')).join(''),
'Mùa Đông Giá Lạnh': () => [[20, 66, 1], [78, 66, 1.3]].map(([x, y, k]) => [0, 1, 2].map(i => P(`M${x - (14 - i * 3) * k} ${y - i * 11 * k}L${x} ${y - (18 + i * 11) * k}L${x + (14 - i * 3) * k} ${y - i * 11 * k}Z`, '#e0f2fe')).join('')).join('') + C(50, 54, 10, '#fff') + C(50, 38, 7, '#fff') + eyes(47, 36) + P('M50 39l9 2l-9 2Z', '#f97316') + L('M43 45h14', '#dc2626', 3) + [[12, 12], [40, 10], [62, 18], [90, 8]].map(([x, y]) => T(x, y + 4, '❄', 10, '#fff')).join('')
};
// Vật đặc trưng riêng của từng lá: tên vật + vị trí (0 trên giữa, 1-2 góc trên, 3-4 hai bên, 5-6 góc dưới)
const PR = {
ice: () => P('M0 -10L5 0L0 10L-5 0Z', '#bae6fd') + L('M0 -10V10', '#fff', .8),
fire: () => P('M0 -11Q9 -1 6 6Q3 11 0 10Q-7 11 -6 4Q-6 -2 -2 -3Q-3 -7 0 -11Z', '#f97316') + P('M0 0Q4 5 0 9Q-4 5 0 0Z', '#fde047'),
bolt: () => P('M2 -11L-6 2H0L-3 11L7 -3H1L6 -11Z', '#fde047'),
star: () => P('M0 -9L2.5 -3L9 -3L4 1.5L6 8L0 4L-6 8L-4 1.5L-9 -3L-2.5 -3Z', '#fde047'),
heart: () => P('M0 8C-14 -1 -7 -12 0 -4C7 -12 14 -1 0 8Z', '#f43f5e'),
skull: () => C(0, -1, 7, '#e7e0cf') + Q(-3.5, 4, 7, 4, '#e7e0cf') + `<path d="M-4 -2h3v3h-3ZM1 -2h3v3h-3Z" fill="${ink}"/>`,
moon: () => P('M3 -9Q-9 -7 -8 2Q-5 11 6 7Q-2 6 -2 -1Q-2 -6 3 -9Z', '#fef3c7'),
sun: () => [0, 45, 90, 135].map(a => `<g transform="rotate(${a})">${L('M-11 0H11', '#fde047', 1.5)}</g>`).join('') + C(0, 0, 5.5, '#fb923c'),
crown: () => P('M-9 5L-10 -6L-4 -1L0 -8L4 -1L10 -6L9 5Z', '#f6c945'),
shield: () => P('M-8 -8H8Q8 5 0 10Q-8 5 -8 -8Z', '#93c5fd') + L('M0 -6V7M-5 -2H5', '#fff', 1.5),
sword: () => `<g transform="rotate(40)">${P('M0 -12L2 -8V5H-2V-8Z', '#e2e8f0')}${L('M-5 5H5M0 5V11', '#b45309', 2)}</g>`,
axe: () => L('M-4 11L4 -8', '#8b5a2b', 2.5) + P('M3 -10Q13 -7 9 4Q6 -2 0 -2Z', '#cbd5e1'),
bow: () => L('M-3 -11Q12 0 -3 11', '#a16207', 2.5) + L('M-3 -11V11', '#fff', .7) + L('M-10 0H9M5 -3L9 0L5 3', lite, 1.5),
drop: () => P('M0 -10Q8 1 6 5Q0 12 -6 5Q-8 1 0 -10Z', '#38bdf8'),
bubble: () => `<g fill="none" stroke="#bae6fd" stroke-width="1.3"><circle r="5"/><circle cx="6" cy="-7" r="3"/><circle cx="-5" cy="7" r="2"/></g>`,
leaf: () => P('M-9 6Q-6 -10 10 -7Q8 8 -9 6Z', '#4ade80') + L('M-9 6L5 -3', '#166534', 1),
wind: () => L('M-10 -4H4Q10 -4 8 -9M-8 2H9Q13 5 7 8M-10 8H-1', '#e0f2fe', 1.7),
rock: () => rock(0, 5, 9, '#a8a29e'),
gear: () => gear(0, 0, 6, '#cbd5e1'),
eye: () => P('M-10 0Q0 -11 10 0Q0 11 -10 0Z', '#fff') + C(0, 0, 4, '#7c3aed') + C(0, 0, 1.5, ink),
coin: () => C(0, 0, 8, '#f6c945') + T(0, 3.5, '$', 10, '#78350f'),
book: () => P('M-10 -7Q-5 -10 0 -6Q5 -10 10 -7V7Q5 4 0 8Q-5 4 -10 7Z', '#eadbb2') + L('M0 -6V8', '#8b5a2b', 1),
key: () => `<circle cx="-5" r="4.5" fill="none" stroke="#f6c945" stroke-width="2.5"/>` + L('M0 0H10M7 0V5M10 0V4', '#f6c945', 2.5),
chain: () => [-6, 0, 6].map(x => `<ellipse cx="${x}" rx="5" ry="3" fill="none" stroke="#cbd5e1" stroke-width="2"/>`).join(''),
bird: () => L('M-10 -2Q-5 -8 0 0Q5 -8 10 -2', ink, 2.2),
fish: () => P('M-9 0Q0 -9 7 0Q0 9 -9 0ZM6 0L12 -5V5Z', '#fbbf24') + C(-4, -1, 1, ink),
paw: () => C(0, 3, 5, lite) + [[-7, -2], [-2.5, -7], [2.5, -7], [7, -2]].map(([x, y]) => C(x, y, 2.3, lite)).join(''),
bomb: () => C(-1, 2, 7, '#1f2937') + L('M3 -3Q5 -10 10 -8', '#d6d3d1', 1.5) + C(10, -8, 2, '#fde047'),
clock: () => C(0, 0, 9, '#f8fafc') + L('M0 -6V0L5 3', ink, 1.6),
mist: () => [[-6, 2, 5], [0, -2, 7], [7, 2, 5]].map(([x, y, s]) => `<circle cx="${x}" cy="${y}" r="${s}" fill="#e5e7eb" opacity=".75"/>`).join(''),
up: () => P('M0 -11L9 -1H4V10H-4V-1H-9Z', '#4ade80'),
down: () => P('M0 11L9 1H4V-10H-4V1H-9Z', '#f87171'),
cross: () => L('M-7 -7L7 7M7 -7L-7 7', '#ef4444', 3.5),
card: () => `<g transform="rotate(-12)">${Q(-6, -9, 12, 18, '#7c3aed')}${gem(0, 0, 3, '#fde047')}</g>`,
halo: () => `<ellipse rx="10" ry="4" fill="none" stroke="#fde047" stroke-width="2.5"/>`,
bone: () => L('M-7 5L7 -5', '#e7e0cf', 3) + [[-9, 4], [-6, 8], [9, -4], [6, -8]].map(([x, y]) => C(x, y, 2.4, '#e7e0cf')).join(''),
flag: () => L('M-6 11V-10', '#8b5a2b', 2) + P('M-5 -10L10 -6L-5 0Z', '#ef4444'),
flower: () => [0, 72, 144, 216, 288].map(a => `<g transform="rotate(${a})">${C(0, -5, 3.5, '#f9a8d4')}</g>`).join('') + C(0, 0, 2.5, '#fde047'),
gem: () => gem(0, 0, 6, '#c084fc'),
pillar: () => Q(-4, -9, 8, 18, '#d6d3d1') + Q(-7, -12, 14, 3, '#a8a29e') + Q(-7, 9, 14, 3, '#a8a29e'),
mask: () => P('M-8 -8H8Q9 8 0 10Q-9 8 -8 -8Z', '#f8fafc') + `<path d="M-5 -2h4M1 -2h4M-3 4q3 2 6 0" stroke="${ink}" stroke-width="1.4" fill="none"/>`,
no: () => `<circle r="8" fill="none" stroke="#ef4444" stroke-width="3"/>` + L('M-5.5 -5.5L5.5 5.5', '#ef4444', 3)
};
const SIG = `Rồng Băng 1000 Tuổi:ice1 ice2 clock5 t1000
Bù Nhìn Thế Thân:bird1 mask6 leaf5
Vị Vua Bất Tử:crown0 heart3 halo1 sword6
Đầy Tớ Nhà Vua:key3 crown2 shield5
Cáo Lửa Tinh Nghịch:fire1 fire2 star6
Hộ Vệ Thép Cổ Đại:shield3 pillar4 gear2
Sát Thủ Bóng Đêm:sword3 sword4 moon2 eye5
Chim Ưng Bão Tố:bolt1 wind2 bolt6
Chó Săn Địa Ngục:fire5 fire6 skull1 chain3
Hỏa Long Vương:crown0 fire1 fire5 rock6
Thần Sứ Thiên Giới:halo0 book3 star2
Hoán Đổi Thẻ Bài:card3 card4
Tung Xúc Xắc:star1 coin6 star2
Thôi Miên:clock5 bubble1 moon2
Bùng Nổ Nguyên Khí:up3 up4 bomb5
Thiên Lôi Giáng Thế:mist1 mist2 skull6
Chiếc Bình Tham Vọng:card5 card6 gem1
Giáp Hộ Mệnh Nhanh:bolt2 heart1 shield5
Đấu Trường Dung Nham:sword5 sword6 skull1
Đền Thờ Cổ Đại:leaf5 bird2 sun1
Cán Cân Quyền Lực:crown5 coin6 eye1
Cạm Bẫy Hố Đen:gear1 chain2 skull5
Phượng Hoàng Lửa Thiêng:sun0 fire5 fire6
Thủy Thần Hamafa:drop1 drop2 crown0 bubble5
Hổ Táng:rock1 rock5 paw2
Lò Phản Ứng Nóng chảy:gear1 bolt4 fire5
Kẻ Đánh Cắp Ánh Sáng:sun1 card6 eye3
Hỏa Diệm Vương:crown0 fire3 fire4 skull5
Cá Mập Săn Mồi:fish5 fish2 drop1
Tàu Ngầm Hạt Nhân:fish1 bubble2 bomb6
Sứa Điện Vực Sâu:bolt3 bolt4 bubble1
Giao Long Sương Mù:mist1 mist5 mist6
Mực đen:drop3 drop4 eye1 cross6
Nữ Hoàng Đại Dương:crown1 fish5 drop2 bubble6
Hộ Vệ Đảo San Hô:flower5 flower6 fish1
Rùa Pháo Đài:flag2 bomb1 rock5
Bọ Cạp Hầm Mỏ:gem1 axe2 rock6
Ác Quỷ Hang Sâu:rock1 rock2 chain5 eye6
Địa Long Bọc Thép:shield1 gear2 rock5
Sát Thủ Gió Lốc:wind1 sword4 leaf6
Ưng Thần Chớp Nhoáng:bolt3 bolt4 halo0
Phi Cơ Không Kích:bomb5 bomb6 mist1
Dực Long Siêu Thanh:wind1 wind3 up2
Sói Tuyết:ice1 moon2 paw6
Kỵ Sĩ Chân Không:star1 moon2 mist5
Bạch Kim Tinh:star1 star2 shield3
Kỵ Sĩ Nava:flag3 heart2 shield1
Kỳ Lân Thánh Khiết:flower5 star1 clock2 halo0
Chiến Giáp Ultra Ultimate:bolt1 bolt2 up4 heart6
Bù Nhìn Quang Ảnh:sun1 heart2 leaf6
Linh Thú Nhật Thực:moon1 sun2 heart5
Kẻ Đánh Cắp Mộ:bone5 skull2 key1
Bầy Xương Khô:bone1 bone2 moon0
Ký Sinh Trùng:heart5 down2 drop1
Đao Phủ Màn Sương:mist5 mist6 skull1
Hắc Long Mộ Địa:bone5 bone6 skull1
Sứ Giả Đêm Đen:moon0 card3 eye4
Sói Băng Hoang Dã:ice5 ice6 paw1 drop2
Kỵ Sĩ Tuyết Phủ:ice1 ice2 ice3
Nữ Hoàng Băng Giá:crown0 ice3 ice4 chain6
Kẻ Giả Danh:mask1 card5
Khối Rubik Của Dah:clock2 bomb6 star1
Sói Tuyết Hai Đầu:ice1 ice2 paw5 paw6
Kỵ Sĩ Tinh Vân Nava:star1 star2 moon5 clock6
Albert Einstein:book5 gear2 clock6
Tam Linh Luân Hồi Thú:fire1 drop2 rock5 halo0
Gắn Tay Lửa Đỏ:up1 up2 sword6
Thanh Gươm Băng Giá:ice1 ice2 up4
Đồng Hồ Cát Vô Cực:card3 card4 t∞
Thời Đại Robot:gear1 gear2 up6
Lốc Xoáy Cuốn Phẳng:card1 rock2 leaf6
Còi Xương Gọi Rồng:bone5 bone6 wind1
Bản Đồ Thủy Triều:drop1 fish2 moon0
Hiến Tế Lửa Thiêng:fire1 fire2 skull5 card6
Phước Lành Tinh Tú:star1 star2 up4 halo0
Song Kiếm Cuồng Phong:wind1 wind2 leaf5
Dung Hợp:paw3 gem4 t+
Sa Mạc Khô Cằn:sun1 bone5 skull6
Giao Kèo Quỷ Dữ:coin5 book6 fire1
Sắc Lệnh Triều Thần:crown0 flag3 sword4
Hồi Ức Bóng Đêm:clock1 skull5 moon0
Tro Tàn Tái Sinh:fire5 bird2 up3
Gió Đổi Chiều:wind1 bird2 leaf6
Không Thể Tấn Công:shield1 down6
Không Thể Phòng Thủ:sword1 sword2 down6
Đào Thải Quang Học:eye3 chain6 t✕
Băng Giá Vĩnh Cửu:clock0 chain5 chain6
Kỷ Định Giá Thường Niên:coin3 coin4 book5
Án Tử Hư Không:skull5 cross6 coin1
Hồi Quang Phản Chiếu:heart0 card3 card4
Bước Chân Vô Hình:mist1 mist2 sword6
Mồi Lửa Bùng Nổ:fire1 fire2 fire6
Cạm Bẫy Khe Nứt:rock1 rock2 bolt6
Dương Đông Kích Tây:sword3 shield4 flag2
Bẫy Chân Không:wind1 card2 book6
Phán Quyết Ánh Sáng:sun0 sword5 halo1
Cái Giá Lạnh Không Đo Được:ice1 ice2 ice3 coin6
Liên Kết Máu:drop5 drop6 skull1 heart2
Cộng Hưởng Ấn Băng:ice3 ice4 up2
Mũi Tên Phá Vỡ:bow3 cross6 gem1
Mồi Lửa Kẻ Cuồng Chiến:axe5 axe6 fire1
Màn Sương Che Khuất:mist3 mist4 drop1 cross6
Chấn Động Phản Lực:rock5 rock6 bolt1 up2
Gia Cố Khung Sườn:gear1 gear6 up2
Đường Hầm Bí Mật:key1 axe2 eye6
Nhật Thực Thức Tỉnh:eye0 halo5 star2
Dây Chuyền Ký Sinh:chain1 chain6 heart2
Bom Hẹn Giờ:clock1 clock2 fire6
Vòng Vây Địa Chấn:rock1 rock2 rock5 no6`;
const SLOT = [[50, 8], [14, 13], [86, 13], [11, 38], [89, 38], [17, 57], [83, 57]];
const line = SIG.split('\n').find(l => l.startsWith(name + ':'));
const extras = !line ? '' : line.slice(name.length + 1).split(' ').map((w, i) => {
if (w[0] === 't' && !PR[w]) return T(i % 2 ? 82 : 18, 30, w.slice(1), 12, '#fff');
const [x, y] = SLOT[+w.slice(-1)];
return `<g transform="translate(${x} ${y})">${PR[w.slice(0, -1)]?.() || ''}</g>`;
}).join('');
const subject = own[name] ? own[name]() : art ? art[1]() : c.type === 'monster' ? man(body) + sword(72, lite) :
P('M30 12H70V60H30Z', '#eadbb2') + C(30, 12, 4, dark) + C(70, 60, 4, dark) + L('M37 22H63M37 30H60M37 38H63M37 46H55', dark, 2) + C(62, 52, 6, body);
const decor = {
'Hỏa': [0, 1, 2, 3, 4, 5, 6].map(i => P(`M${-20 + i * 22} 70Q${-14 + i * 22} ${44 + (h >> i) % 14} ${-8 + i * 22} 70Z`, '#f97316')).join(''),
'Thủy': [52, 60].map(y => L(`M-40 ${y}q10 -6 20 0t20 0t20 0t20 0t20 0t20 0t20 0t20 0t20 0`, glow, 2.5)).join(''),
'Thổ': P(`M-30 62L4 ${30 + h % 12}L30 62ZM66 62L94 ${24 + h % 16}L130 62Z`, dark),
'Phong': [14, 26, 48].map((y, i) => L(`M${-30 + i * 10} ${y}q30 -8 55 0t45 0`, glow, 1.2)).join(''),
'Quang': [0, 1, 2, 3, 4, 5, 6, 7].map(i => `<path d="M50 34L${-60 + i * 30} -10L${-46 + i * 30} -10Z" fill="${glow}" opacity=".5"/>`).join(''),
'Ám': `<circle cx="${12 + h % 20}" cy="14" r="8" fill="#e9e2ff"/><circle cx="${16 + h % 20}" cy="11" r="7" fill="${sky}"/>`,
'Băng': [-20, 2, 24, 70, 94, 116].map((x, i) => P(`M${x} 0L${x + 5} ${12 + (h >> i) % 12}L${x + 10} 0Z`, '#dff8ff')).join('')
}[el] || '';
const stars = Array.from({ length: 12 }, (_, i) => `<circle cx="${(h * (i + 3)) % 190 - 45}" cy="${(h * (i + 7)) % 46 + 3}" r="${0.5 + i % 3 * 0.35}" fill="${lite}"/>`).join('');
const flip = h % 2 && art && !own[name] && !name.includes('Einstein') ? 'translate(100 0) scale(-1 1)' : '';
return `<svg viewBox="0 0 100 70" preserveAspectRatio="xMidYMid meet" class="w-full h-full" style="background:${sky}"><rect x="-150" width="400" height="70" fill="${sky}"/><circle cx="50" cy="38" r="${28 + h % 9}" fill="${glow}" opacity=".55"/>${stars}${decor}<path d="M-150 62Q${20 + h % 30} ${52 + h % 7} 100 63T250 60V70H-150Z" fill="${land}"/><g transform="${flip}">${subject}</g>${extras}</svg>`;
}
CARD_DB.forEach(c => c.art = paintCard(c));
// ==================== ÂM THANH THẬT (thay cho tiếng tổng hợp) ====================
const SFX_FILES = {
draw: ['https://anvolworks.com/games/sounds/casino-audio/card-slide-1.mp3', 0.5],
attack: ['https://anvolworks.com/games/sounds/impact-sounds/impactSoft_heavy_001.mp3', 0.45],
damage: ['https://anvolworks.com/games/sounds/impact-sounds/impactSoft_heavy_003.mp3', 0.45],
summon: ['https://anvolworks.com/games/sounds/casino-audio/card-place-2.mp3', 0.55],
spell: ['https://anvolworks.com/games/sounds/opengameart/chime-1.mp3', 0.35],
buff: ['https://anvolworks.com/games/sounds/opengameart/bell-2.mp3', 0.3],
coin: ['https://anvolworks.com/games/sounds/rpg-audio/handleCoins.mp3', 0.4],
trap: ['https://anvolworks.com/games/sounds/impact-sounds/impactBell_heavy_002.mp3', 0.35],
destroy: ['https://anvolworks.com/games/sounds/impact-sounds/impactSoft_heavy_004.mp3', 0.35],
win: ['https://anvolworks.com/games/sounds/opengameart/bell-1.mp3', 0.45],
lose: ['https://anvolworks.com/games/sounds/impact-sounds/impactBell_heavy_001.mp3', 0.35],
};
const sfxAudio = {}, sfxLast = {};
Object.entries(SFX_FILES).forEach(([name, [url]]) => {
const a = new Audio();
a.preload = 'auto';
a.src = url;
a.addEventListener('error', () => { a.failed = true; });
sfxAudio[name] = a;
});
const synthSfx = playSfx;
// Phát file thật; nếu chưa tải được (mất mạng) thì dùng tiếng tổng hợp cũ
playSfx = function(type) {
if (!soundEnabled) return;
const a = sfxAudio[type];
if (!a || a.failed) return ['win', 'lose', 'click', 'destroy', 'unlock', 'chime', 'whoosh'].includes(type) ? undefined : synthSfx(type);
const now = performance.now();
if (now - (sfxLast[type] || 0) < 60) return;
sfxLast[type] = now;
try {
const node = a.cloneNode();
node.volume = SFX_FILES[type][1] * 0.8;
node.play().catch(() => { if (!['win', 'lose', 'click', 'destroy', 'unlock', 'chime', 'whoosh'].includes(type)) synthSfx(type); });
} catch (e) { synthSfx(type); }
};
// Tiếng bấm cho mọi nút, tiếng nổ khi quái bị tiêu diệt, tiếng thắng thua
const soundDestroy = destroyMonster;
destroyMonster = function(side, idx) {
const had = gameState?.[side]?.monsters[idx];
soundDestroy(side, idx);
if (had && gameState?.[side]?.monsters[idx] === null) playSfx('destroy');
};
const soundEnd = triggerEndgameModal;
triggerEndgameModal = function(didWin, reason) { playSfx(didWin ? 'win' : 'lose'); return soundEnd(didWin, reason); };
// ==================== NHẠC NỀN (tự soạn bằng Web Audio, không cần tải file) ====================
// Sảnh: La thứ, chậm, huyền bí. Trận đấu: Rê thứ, nhanh, dồn dập với trống trận và dàn dây.
const Midi = n => 440 * Math.pow(2, (n - 69) / 12);
const TRACKS = {
lobby: {
bpm: 68,
chords: [[45, 3], [41, 4], [48, 4], [40, 4]],
melody: [
[[0, 76, 5], [6, 79, 2], [8, 81, 8]],
[[0, 77, 5], [6, 76, 2], [8, 72, 8]],
[[0, 72, 3], [3, 76, 3], [6, 79, 6], [12, 76, 4]],
[[0, 80, 5], [6, 76, 2], [8, 71, 4], [12, 68, 4]]
]
},
duel: {
bpm: 104,
chords: [[38, 3], [34, 4], [36, 4], [33, 4]],
melody: [
[[0, 74, 3], [4, 77, 3], [8, 81, 4], [12, 79, 2], [14, 77, 2]],
[[0, 77, 3], [4, 74, 3], [8, 70, 4], [12, 74, 4]],
[[0, 76, 3], [4, 79, 3], [8, 84, 4], [12, 79, 4]],
[[0, 81, 3], [4, 76, 3], [8, 73, 4], [12, 74, 4]]
]
}
};
function buildMusic(ctx, out) {
const tone = (type, freq, t, dur, vol, cut = 1400, att = 0.02, det = 0) => {
const o = ctx.createOscillator(), f = ctx.createBiquadFilter(), g = ctx.createGain();
o.type = type; o.frequency.value = freq; o.detune.value = det;
f.type = 'lowpass'; f.frequency.value = cut;
g.gain.setValueAtTime(0.0001, t);
g.gain.linearRampToValueAtTime(vol, t + att);
g.gain.exponentialRampToValueAtTime(0.0001, t + dur);
o.connect(f); f.connect(g); g.connect(out);
o.start(t); o.stop(t + dur + 0.05);
};
const boom = (t, vol, f0 = 120) => {
const o = ctx.createOscillator(), g = ctx.createGain();
o.type = 'sine';
o.frequency.setValueAtTime(f0, t);
o.frequency.exponentialRampToValueAtTime(38, t + 0.35);
g.gain.setValueAtTime(vol, t);
g.gain.exponentialRampToValueAtTime(0.0001, t + 0.7);
o.connect(g); g.connect(out);
o.start(t); o.stop(t + 0.75);
};
const bell = (freq, t, dur, vol) => {
tone('sine', freq, t, dur, vol, 5000, 0.01);
tone('sine', freq * 2.01, t, dur * 0.5, vol * 0.3, 5000, 0.01);
};
// Phát một bước 1/16 của bài
return function playStep(name, step, t) {
const tr = TRACKS[name], spb = 60 / tr.bpm / 4, bar = Math.floor(step / 16), s = step % 16;
const [root, third] = tr.chords[bar % 4], barLen = spb * 16, duel = name === 'duel';
if (s === 0) {
[0, third, 7].forEach((iv, i) => {
tone('sawtooth', Midi(root + 24 + iv), t, barLen, duel ? 0.03 : 0.028, duel ? 900 : 650, duel ? 0.25 : 0.8, i * 5 - 5);
tone('sawtooth', Midi(root + 12 + iv), t, barLen, 0.02, 500, 0.6, 6);
});
boom(t, duel ? 0.2 : 0.11, duel ? 110 : 80);
}
if (duel) {
if (s % 2 === 0) tone('sawtooth', Midi(root + (s % 8 === 6 ? 12 : 0)), t, spb * 1.7, 0.06, 320, 0.01);
if (s === 8) boom(t, 0.12, 100);
if (s === 12 && bar % 2 === 1) boom(t, 0.08, 150);
if (s === 10 || s === 14) boom(t, 0.05, 170);
} else {
const arp = [0, third, 7, 12, 12 + third, 12, 7, third];
if (s % 2 === 0) tone('triangle', Midi(root + 24 + arp[(s / 2) % 8]), t, spb * 4, 0.05, 2200, 0.01);
}
tr.melody[bar % 4].forEach(([at, note, len]) => {
if (at === s) {
if (duel) tone('triangle', Midi(note), t, spb * len * 1.1, 0.075, 2600, 0.03);
else bell(Midi(note), t, spb * len * 1.6, 0.045);
}
});
};
}
const Music = (() => {
let ctx = null, master = null, play = null, timer = null, current = null, target = null, nextT = 0, step = 0;
let on = true, unlocked = false;
try { on = localStorage.getItem('aether_music') !== 'off'; } catch (e) {}
const VOL = 1.0;
function start() {
if (ctx) return;
ctx = new AudioCtx();
const comp = ctx.createDynamicsCompressor();
master = ctx.createGain();
master.gain.value = 0.0001;
master.connect(comp); comp.connect(ctx.destination);
play = buildMusic(ctx, master);
timer = setInterval(() => {
if (!current || ctx.state !== 'running') return;
const spb = 60 / TRACKS[current].bpm / 4;
while (nextT < ctx.currentTime + 0.35) { play(current, step++, nextT); nextT += spb; }
}, 100);
}
function fade(to, secs) {
master.gain.cancelScheduledValues(ctx.currentTime);
master.gain.setValueAtTime(master.gain.value, ctx.currentTime);
master.gain.linearRampToValueAtTime(to, ctx.currentTime + secs);
}
// Chọn bài theo màn hình, tắt khi người chơi tắt nhạc hoặc âm thanh
function sync() {
if (!unlocked) return;
start();
const want = on && soundEnabled && !document.hidden ? (document.body.classList.contains('in-duel') ? 'duel' : 'lobby') : null;
if (want === target) return;
target = want;
if (ctx.state === 'suspended') ctx.resume();
fade(0.0001, 0.7);
setTimeout(() => {
if (target !== want) return;
current = want; step = 0; nextT = ctx.currentTime + 0.1;
if (want) fade(VOL, 1.2);
}, 750);
}
const unlock = () => { unlocked = true; sync(); };
['pointerdown', 'keydown'].forEach(ev => window.addEventListener(ev, unlock, { once: true }));
setInterval(sync, 600);
return {
toggle() {
on = !on;
try { localStorage.setItem('aether_music', on ? 'on' : 'off'); } catch (e) {}
document.getElementById('btn-music').textContent = on ? '🎵 Nhạc' : '🔕 Tắt Nhạc';
sync();
},
label: () => on ? '🎵 Nhạc' : '🔕 Tắt Nhạc',
get track() { return current; }
};
})();
window.toggleMusic = () => Music.toggle();
document.getElementById('btn-music').textContent = Music.label();
// ==================== GIỌNG NÓI AI (file MP3 nằm trong thư mục voice/) ====================
const AI_LINES = {"attack": {"ai_attack_01": "Quái thú của ta tấn công mau", "ai_attack_02": "Đây là đòn tấn công của ta", "ai_attack_03": "Tấn công đi quái thú của ta"}, "draw": {"ai_draw_01": "Rút bài !!", "ai_draw_02": "Ta tin vào lá này", "ai_draw_03": "Đây rồi haha !!"}, "hurt": {"ai_hurt_01": "Không quái thú của ta", "ai_hurt_02": "Tại sao người dám !!", "ai_hurt_03": "Thù này ta sẽ trả ở lượt sau"}, "idle": {"ai_idle_01": "Thế trận này có lẽ rất khó", "ai_idle_02": "Buồn ngủ quá ta muốn làm một giấc", "ai_idle_03": "Tiếp tục đi người chơi hahaha", "ai_idle_04": "Một trận chiến tuyệt vời nhỉ"}, "lose": {"ai_lose_01": "AAA Tại sao chứ sai lầm sai lầm của ta", "ai_lose_02": "Được rồi chiến binh ta chấp nhận trận thua này", "ai_lose_03": "Được lắm hay thách đấu 1 lần nữa nào"}, "set": {"ai_set_01": "Ta úp lá này", "ai_set_02": "Ta sẽ cho ngươi xem cái bẫy đã chuẩn bị", "ai_set_03": "Sẳn sàng chưa người chơi"}, "start": {"ai_start_01": "Haha trận chiến nay thật tuyệt vời", "ai_start_02": "Ngươi đến đây để thách thức ta ?", "ai_start_03": "Đừng làm ta thất vọng người chơi à", "ai_start_04": "Đã lâu rồi mới có kẻ thách thức ta"}, "win": {"ai_win_01": "Haha kẻ yếu đuối như người sao đáng thắng", "ai_win_02": "Đúng như ta nghĩ người cần rèn luyện nhiều thêm đó", "ai_win_03": "Lại một chiến thắng vào bộ sưu tập"}};
let voiceBusy = false, voiceLast = {};
function aiSay(kind, chance = 1) {
if (!soundEnabled || !gameState || gameState.isOnline || gameState.over && !['win', 'lose'].includes(kind)) return;
if (voiceBusy || Math.random() > chance) return;
const ids = Object.keys(AI_LINES[kind]);
let id = ids[Math.floor(Math.random() * ids.length)];
if (ids.length > 1 && id === voiceLast[kind]) id = ids[(ids.indexOf(id) + 1) % ids.length];
voiceLast[kind] = id;
voiceBusy = true;
const audio = new Audio(`voice/${id}.mp3`);
audio.volume = 0.95;
const done = () => { voiceBusy = false; document.getElementById('ai-caption')?.classList.add('hidden'); };
audio.addEventListener('ended', done);
audio.addEventListener('error', done);
audio.play().then(() => {
let cap = document.getElementById('ai-caption');
if (!cap) {
cap = document.createElement('div');
cap.id = 'ai-caption';
cap.className = 'hidden fixed left-1/2 z-[65] px-4 py-2 rounded-xl text-sm font-bold text-amber-100 text-center';
cap.style.cssText = 'transform:translateX(-50%);top:92px;max-width:90vw;background:rgba(20,8,30,.88);border:1px solid #f59e0b;pointer-events:none';
document.body.appendChild(cap);
}
cap.textContent = '🤖 ' + AI_LINES[kind][id];
cap.classList.remove('hidden');
}).catch(done);
}
const voiceStart = window.startDuel;
window.startDuel = function(...a) {
const r = voiceStart.apply(this, a);
voiceBusy = false;
setTimeout(() => aiSay('start'), 1500);
return r;
};
const voiceTurn = processStartOfTurnEffects;
processStartOfTurnEffects = function(side) { const r = voiceTurn(side); if (side === 'opp') aiSay('draw', 0.35); return r; };
const voiceTraps = aiSetTraps;
aiSetTraps = function(level) {
const before = gameState.opp.st.filter(Boolean).length;
voiceTraps(level);
if (gameState.opp.st.filter(Boolean).length > before) aiSay('set', 0.7);
};
const voiceAttack = executeAttack;
executeAttack = function(attSide, attIdx, defSide, defIdx) {
const hit = attSide === 'me' && defSide === 'opp' && defIdx !== null && gameState?.opp.monsters[defIdx];
if (attSide === 'opp') aiSay('attack', 0.5);
else if (hit) aiSay('hurt', 0.6);
return voiceAttack(attSide, attIdx, defSide, defIdx);
};
const voiceEnd = triggerEndgameModal;
triggerEndgameModal = function(didWin, reason) { if (gameState && !gameState.isOnline) { voiceBusy = false; aiSay(didWin ? 'lose' : 'win'); } return voiceEnd(didWin, reason); };
setInterval(() => { if (gameState && !gameState.over && document.body.classList.contains('in-duel')) aiSay('idle', 0.35); }, 22000);
// Số lá trong kho và các lá bay trang trí ở sảnh
document.querySelectorAll('.pool-count').forEach(el => el.textContent = CARD_DB.filter(c => !c.extra).length);
document.querySelectorAll('.all-count').forEach(el => el.textContent = CARD_DB.length);
{
const layer = document.createElement('div');
layer.id = 'float-cards';
layer.setAttribute('aria-hidden', 'true');
const pool = CARD_DB.filter(c => c.type === 'monster').sort(() => Math.random() - 0.5);
// [trái %, trên %, góc nghiêng]: xếp dọc hai bên để không che nội dung
[[3, 8, -14], [14, 30, 9], [5, 55, 12], [15, 78, -8], [91, 10, 13], [81, 32, -10], [90, 58, -13], [80, 80, 8]].forEach(([x, y, tilt], i) => {
const card = pool[i], el = document.createElement('div');
el.className = getCardFrameClass(card);
el.style.cssText = `left:${x}%;top:${y}%;--tilt:${tilt}deg;--time:${5 + i % 4}s;--delay:-${i * 1.3}s`;
el.innerHTML = `<span>${card.art}</span><b>${card.name}</b>`;
layer.appendChild(el);
});
document.body.appendChild(layer);
}
// ==================== SÂN ĐẤU THEO CHỦ ĐỀ ====================
// [tên, giá, màu nền trên, màu nền dưới, viền, biểu tượng bay, bay lên]
const ARENAS = {
hoa: ['Hỏa Ngục', 5000, '#e0431f', '#7c1a12', '#ffb38a', '🔥', true],
thuy: ['Đại Dương', 5000, '#1e8be0', '#0c3f86', '#a8dcff', '🫧', true],
tho: ['Núi Đá', 5000, '#b9853f', '#6b4519', '#ffe0ac', '🪨', false],
phong: ['Rừng Gió', 5000, '#23a35a', '#0e5a33', '#b5f5c9', '🍃', false],
quang: ['Thánh Điện', 5000, '#c9a21a', '#7a5c08', '#fff3a8', '✨', true],
am: ['Bóng Đêm', 5000, '#6d47a8', '#2a1a4a', '#d3bcff', '🦇', true],
bang: ['Băng Giá', 5000, '#27b3cf', '#11637c', '#dcfbff', '❄️', false],
thuong: ['Đấu Trường Cổ', 5000, '#8b8d99', '#45464f', '#f1f1f4', '⚔️', false],
tet2027: ['Happy New Year 2027', 0, '#e8262f', '#93101f', '#ffd75e', '🎆 🎉 🧧 ✨', false]
};
function applyArena() {
const a = ARENAS[playerProfile?.arena];
let fx = document.getElementById('arena-fx');
if (!fx) { fx = document.createElement('div'); fx.id = 'arena-fx'; fx.setAttribute('aria-hidden', 'true'); document.body.appendChild(fx); }
fx.innerHTML = '';
if (!a) { delete document.body.dataset.arena; return; }
const [, , top, bottom, line, icons, rise] = a;
document.body.dataset.arena = playerProfile.arena;
// họa tiết: lưới thoi và biểu tượng của hệ lặp lại
const marks = icons.split(' ');
const tile = `<svg xmlns="http://www.w3.org/2000/svg" width="120" height="120"><path d="M60 4L116 60 60 116 4 60Z M60 30L90 60 60 90 30 60Z" fill="none" stroke="${line}" stroke-opacity=".28" stroke-width="1.5"/><text x="60" y="68" font-size="22" text-anchor="middle" opacity=".3">${marks[0]}</text><text x="0" y="12" font-size="20" opacity=".25">${marks[marks.length - 1]}</text></svg>`;
const pattern = `url("data:image/svg+xml,${encodeURIComponent(tile)}")`;
document.body.style.setProperty('--arena-pattern', pattern);
document.body.style.setProperty('--arena-bg', `${pattern}, radial-gradient(circle at 50% 30%, ${top}, ${bottom}) fixed`);
document.body.style.setProperty('--arena-panel', `linear-gradient(160deg, ${top}d9, ${bottom}e6)`);
document.body.style.setProperty('--arena-line', line);
document.body.style.setProperty('--arena-glow', `${line}66`);
fx.className = rise ? 'rise' : '';
const list = playerProfile.arena === 'tet2027' ? ['🏮', '🎆', '🧧', '✨', '🌸', '🎉'] : icons.split(' ');
for (let i = 0; i < 18; i++) {
const p = document.createElement('span');
p.textContent = list[i % list.length];
p.style.cssText = `left:${(i * 37) % 100}%;font-size:${14 + (i % 4) * 5}px;animation-duration:${9 + i % 7}s;animation-delay:-${(i * 1.7) % 12}s`;
fx.appendChild(p);
}
}
let arenaConfirm = null;
function renderArenaShop() {
const owned = playerProfile.ownedArenas || [];
document.getElementById('shop-arenas').innerHTML = '<p class="text-sm font-black text-amber-300 mb-2">🏟️ Sân Đấu</p><div class="grid grid-cols-1 sm:grid-cols-2 gap-2">' +
Object.entries(ARENAS).map(([id, [name, price, top, bottom, line, icons]]) => {
const have = price === 0 || owned.includes(id), on = playerProfile.arena === id;
const label = on ? '✓ Đang dùng (bấm để bỏ)' : have ? 'Sử dụng' : arenaConfirm === id ? 'Bấm lần nữa để mua' : `Mua ${price.toLocaleString('vi-VN')} 🪙`;
return `<div class="rounded-xl border-2 p-2 space-y-2" style="border-color:${line};background:linear-gradient(135deg,${top},${bottom})">
<p class="text-xs font-bold text-white">${icons.split(' ')[0]} ${name}${price === 0 ? ' • Miễn phí' : ''}</p>
<button type="button" onclick="pickArena('${id}')" class="w-full py-1.5 rounded-lg bg-black/60 text-white text-xs font-bold">${label}</button></div>`;
}).join('') + '</div>';
}
window.pickArena = async function(id) {
const a = ARENAS[id];
if (!a || !currentAccountKey) return;
playerProfile.ownedArenas = playerProfile.ownedArenas || [];
if (a[1] > 0 && !playerProfile.ownedArenas.includes(id)) {
if (playerProfile.gold < a[1]) return showInfoModal('Không Đủ Vàng', `Sân này giá ${a[1].toLocaleString('vi-VN')} Vàng.`);
if (arenaConfirm !== id) { arenaConfirm = id; return renderArenaShop(); }
playerProfile.gold -= a[1];
playerProfile.ownedArenas.push(id);
playerProfile.arena = id;
playSfx('coin');
} else {
playerProfile.arena = playerProfile.arena === id ? '' : id;
}
arenaConfirm = null;
applyArena();
applyProfileUI();
renderShopItems();
await saveProfileToCloud();
};
const baseShop = window.openShop;
window.openShop = function() { arenaConfirm = null; baseShop(); renderArenaShop(); };
const baseShopItems = renderShopItems;
renderShopItems = function() { baseShopItems(); renderArenaShop(); };
// Mỗi lần vào trận thì dùng sân của tài khoản đang đăng nhập
new MutationObserver(() => { if (!document.getElementById('screen-duel').classList.contains('hidden')) applyArena(); })
.observe(document.getElementById('screen-duel'), { attributes: true, attributeFilter: ['class'] });
// ==================== BẠN BÈ & TRÒ CHUYỆN ====================
let myPlayerId = '', friendUid = '', friendLinks = [], stopLinks = null, stopChat = null, chatPair = '';
async function idFromUid(uid) {
const hash = await crypto.subtle.digest('SHA-256', new TextEncoder().encode(uid));
return 'AD-' + [...new Uint8Array(hash)].slice(0, 4).map(x => x.toString(16).padStart(2, '0')).join('').toUpperCase();
}
const online = () => !!(db && auth?.currentUser && currentAccountKey);
const pairOf = (a, b) => [a, b].sort().join('_');
function node(tag, cls, text) {
const el = document.createElement(tag);
el.className = cls || '';
if (text !== undefined) el.textContent = text;
return el;
}
const friendError = err => showInfoModal('Bạn Bè', err?.code === 'permission-denied'
? 'Máy chủ từ chối. Hãy dán bộ rule mới (firestore.rules) vào Firebase rồi bấm Publish.'
: 'Không kết nối được máy chủ. Thử lại sau.');
// Đăng ký ID và nghe danh sách bạn bè của tài khoản đang đăng nhập
async function startFriends() {
if (!online() || friendUid === auth.currentUser.uid) return;
stopFriends();
const uid = friendUid = auth.currentUser.uid;
try {
myPlayerId = await idFromUid(uid);
await setDoc(doc(db, 'players', myPlayerId), { uid, name: playerProfile.name, level: playerProfile.level });
stopLinks = onSnapshot(query(collection(db, 'friendLinks'), where('users', 'array-contains', uid)), snap => {
friendLinks = [];
snap.forEach(d => { const x = d.data(); if (x.users?.includes(uid)) friendLinks.push(x); });
renderFriends();
}, err => { friendUid = ''; console.warn(err); });
} catch (err) { friendUid = ''; console.warn(err); }
}
function stopFriends() {
stopLinks?.(); stopChat?.();
stopLinks = stopChat = null;
friendUid = myPlayerId = chatPair = '';
friendLinks = [];
}
function friendBox() {
let el = document.getElementById('modal-friends');
if (el) return el;
el = node('div', 'hidden fixed inset-0 z-50 bg-black/85 flex items-center justify-center p-4');
el.id = 'modal-friends';
el.innerHTML = '<div class="bg-slate-900 border-2 border-indigo-400/70 rounded-2xl w-full max-w-sm p-4 space-y-2 text-white" style="max-height:100%;overflow-y:auto">' +
'<h3 class="font-black text-lg text-indigo-300 text-center">👥 Bạn Bè</h3><button type="button" id="friend-myid" onclick="copyMyId()" class="w-full py-1.5 rounded-lg bg-slate-950 text-sky-300 text-xs font-bold"></button>' +
'<div class="flex gap-2"><input id="friend-search" maxlength="11" placeholder="Nhập ID, ví dụ AD-1A2B3C4D" class="flex-1 min-w-0 bg-slate-950 border border-slate-600 rounded-lg p-2 text-sm"><button type="button" onclick="addFriend()" class="px-3 rounded-lg bg-indigo-600 text-xs font-bold">Kết bạn</button></div>' +
'<p id="friend-msg" class="text-xs text-amber-300" style="min-height:16px"></p><div id="friend-list" class="space-y-1"></div>' +
'<div id="chat-panel" class="hidden space-y-2 border-t border-slate-700 pt-2"><p id="chat-title" class="text-sm font-bold"></p><div id="chat-log" class="bg-slate-950 rounded-lg p-2 space-y-1" style="height:180px;overflow-y:auto"></div>' +
'<div class="flex gap-2"><input id="chat-input" maxlength="300" placeholder="Nhắn tin..." class="flex-1 min-w-0 bg-slate-950 border border-slate-600 rounded-lg p-2 text-sm"><button type="button" onclick="sendChat()" class="px-3 rounded-lg bg-emerald-600 text-xs font-bold">Gửi</button></div></div>' +
'<button type="button" onclick="closeFriends()" class="w-full py-2 rounded-xl bg-slate-800 text-xs font-bold">Đóng</button></div>';
document.body.appendChild(el);
el.querySelector('#chat-input').addEventListener('keydown', e => { if (e.key === 'Enter' && !e.isComposing) window.sendChat(); });
return el;
}
const otherName = link => link.names?.[link.users.find(u => u !== friendUid)] || 'Người chơi';
function renderFriends() {
const pending = friendLinks.filter(l => l.status === 'pending' && l.from !== friendUid).length;
const btn = document.getElementById('btn-friends');
if (btn) btn.textContent = pending ? `👥 Bạn Bè (${pending} lời mời)` : '👥 Bạn Bè';
const list = friendBox().querySelector('#friend-list');
friendBox().querySelector('#friend-myid').textContent = `ID của bạn: ${myPlayerId} (bấm để chép)`;
list.replaceChildren();
if (!friendLinks.length) list.appendChild(node('p', 'text-xs text-slate-400', 'Chưa có bạn nào. Gửi ID của bạn cho bạn bè hoặc nhập ID của họ.'));
friendLinks.forEach(link => {
const pair = pairOf(...link.users), row = node('div', 'flex items-center gap-2 bg-slate-800 rounded-lg p-2');
const mine = link.from === friendUid, ok = link.status === 'accepted';
row.appendChild(node('span', 'flex-1 text-xs font-bold truncate', otherName(link) + (ok ? '' : mine ? ' • đã gửi lời mời' : ' • muốn kết bạn')));
const add = (text, cls, fn) => { const b = node('button', `px-2 py-1 rounded-lg text-xs font-bold ${cls}`, text); b.type = 'button'; b.onclick = fn; row.appendChild(b); };
if (ok) add('💬 Chat', 'bg-indigo-600', () => openChat(pair, otherName(link)));
else if (!mine) add('Đồng ý', 'bg-emerald-600', () => updateDoc(doc(db, 'friendLinks', pair), { status: 'accepted' }).catch(friendError));
add('✖', 'bg-rose-700', async () => {
if (chatPair === pair) closeChat();
await deleteDoc(doc(db, 'friendLinks', pair)).catch(friendError);
});
list.appendChild(row);
});
if (chatPair && !friendLinks.some(l => l.status === 'accepted' && pairOf(...l.users) === chatPair)) closeChat();
}
function closeChat() {
stopChat?.(); stopChat = null; chatPair = '';
friendBox().querySelector('#chat-panel').classList.add('hidden');
}
function openChat(pair, name) {
closeChat();
chatPair = pair;
const box = friendBox(), log = box.querySelector('#chat-log');
box.querySelector('#chat-panel').classList.remove('hidden');
box.querySelector('#chat-title').textContent = `💬 ${name}`;
log.replaceChildren();
stopChat = onSnapshot(collection(db, 'friendLinks', pair, 'messages'), snap => {
const msgs = [];
snap.forEach(d => msgs.push(d.data()));
msgs.sort((a, b) => a.at - b.at);
log.replaceChildren(...msgs.slice(-60).map(m => {
const row = node('div', m.from === friendUid ? 'text-right' : 'text-left');
const bubble = node('span', `inline-block px-2 py-1 rounded-lg text-xs ${m.from === friendUid ? 'bg-indigo-600' : 'bg-slate-700'}`, String(m.text));
bubble.style.overflowWrap = 'anywhere';
row.appendChild(bubble);
return row;
}));
log.scrollTop = log.scrollHeight;
}, friendError);
}
window.sendChat = async function() {
const input = friendBox().querySelector('#chat-input'), text = input.value.trim().slice(0, 300);
if (!text || !chatPair || !online()) return;
input.value = '';
const at = Date.now(), id = `${at}_${Math.random().toString(36).slice(2, 7)}`;
try { await setDoc(doc(db, 'friendLinks', chatPair, 'messages', id), { from: friendUid, text, at }); }
catch (err) { input.value = text; friendError(err); }
};
window.addFriend = async function() {
if (!online()) return;
const msg = friendBox().querySelector('#friend-msg');
let id = friendBox().querySelector('#friend-search').value.trim().toUpperCase();
if (!id.startsWith('AD-')) id = 'AD-' + id;
if (!/^AD-[0-9A-F]{8}$/.test(id)) { msg.textContent = 'ID gồm AD- và 8 ký tự.'; return; }
if (id === myPlayerId) { msg.textContent = 'Đây là ID của chính bạn.'; return; }
try {
const snap = await getDoc(doc(db, 'players', id));
if (!snap.exists()) { msg.textContent = 'Không tìm thấy ID này. Bạn của bạn cần đăng nhập bản mới ít nhất một lần.'; return; }
const other = snap.data(), pair = pairOf(friendUid, other.uid);
if (friendLinks.some(l => pairOf(...l.users) === pair)) { msg.textContent = 'Đã có trong danh sách.'; return; }
await setDoc(doc(db, 'friendLinks', pair), { users: [friendUid, other.uid], from: friendUid, status: 'pending', names: { [friendUid]: playerProfile.name, [other.uid]: other.name } });
msg.textContent = `Đã gửi lời mời cho ${other.name}.`;
} catch (err) { msg.textContent = ''; friendError(err); }
};
window.openFriends = async function() {
if (!online()) return showInfoModal('Bạn Bè', 'Cần đăng nhập tài khoản online (đã cài rule Firebase) để kết bạn và trò chuyện.');
friendBox().classList.remove('hidden');
await startFriends();
renderFriends();
};
window.closeFriends = function() { closeChat(); friendBox().classList.add('hidden'); };
window.copyMyId = async function() {
try { await navigator.clipboard.writeText(myPlayerId); showBanner('📋 Đã chép ID', 'cyan'); } catch (e) {}
};
const baseProfile = renderProfile;
renderProfile = function() {
baseProfile();
const el = document.getElementById('profile-id');
el.textContent = 'ID: cần đăng nhập online';
if (online()) idFromUid(auth.currentUser.uid).then(id => { myPlayerId = id; el.textContent = `ID: ${id} (bấm để chép)`; });
};
new MutationObserver(() => { if (!document.getElementById('screen-menu').classList.contains('hidden')) startFriends(); })
.observe(document.getElementById('screen-menu'), { attributes: true, attributeFilter: ['class'] });
const baseLogout = window.logoutAccount;
window.logoutAccount = function() { window.closeFriends(); stopFriends(); document.getElementById('btn-friends').textContent = '👥 Bạn Bè'; baseLogout(); };
restoreSession();
</script>
</body>
</html>


