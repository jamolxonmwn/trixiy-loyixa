# trixiy-loyixa
buxoro  xiva va amir temur avlodi 3d korini va malumotlar harbir qadam tarixga sarguzash
<!DOCTYPE html>
<html lang="uz">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>O'zbekiston Tarixi 3D Virtual Muzeyi</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Three.js (r128) & OrbitControls -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/controls/OrbitControls.js"></script>
    <!-- Google Fonts: Inter & Cinzel -->
    <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@600;700&family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <style>
        body, html {
            margin: 0;
            padding: 0;
            width: 100%;
            height: 100%;
            overflow: hidden;
            font-family: 'Inter', sans-serif;
            background-color: #0b132b;
            user-select: none;
        }
        #canvas-container {
            position: fixed;
            inset: 0;
            width: 100%;
            height: 100%;
            z-index: 1;
        }
        .font-historical {
            font-family: 'Cinzel', serif;
        }
        .glass-panel {
            background: rgba(15, 23, 42, 0.82);
            backdrop-filter: blur(14px);
            -webkit-backdrop-filter: blur(14px);
            border: 1px solid rgba(212, 175, 55, 0.38);
            box-shadow: 0 8px 32px rgba(0, 0, 0, 0.5);
        }
        ::-webkit-scrollbar {
            width: 6px;
        }
        ::-webkit-scrollbar-track {
            background: rgba(15, 23, 42, 0.4);
        }
        ::-webkit-scrollbar-thumb {
            background: rgba(234, 179, 8, 0.55);
            border-radius: 3px;
        }
        @keyframes pulseGlow {
            0%, 100% { box-shadow: 0 0 12px rgba(56, 189, 248, 0.5); }
            50% { box-shadow: 0 0 24px rgba(234, 179, 8, 0.85); }
        }
        .active-tab {
            background: linear-gradient(135deg, #0284c7 0%, #0369a1 100%);
            border-color: #facc15;
            color: #ffffff;
            animation: pulseGlow 3s infinite;
        }
        @keyframes bounceKey {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-4px); }
        }
        .key-badge {
            animation: bounceKey 1.4s infinite;
        }
    </style>
</head>
<body class="text-slate-100">

    <!-- 3D Render Canvas -->
    <div id="canvas-container"></div>

    <!-- ========================================== -->
    <!-- RO'YXATDAN O'TISH VA PERSONAJ TANLASH OYNASI -->
    <!-- ========================================== -->
    <div id="auth-modal" class="fixed inset-0 z-50 flex items-center justify-center p-4 bg-slate-950/90 backdrop-blur-md">
        <div class="glass-panel max-w-md w-full rounded-3xl overflow-hidden border-2 border-amber-400/60 shadow-2xl">
            <!-- Header -->
            <div class="bg-gradient-to-r from-sky-900 via-slate-900 to-amber-900/70 px-6 py-5 border-b border-amber-400/30 text-center">
                <div class="w-12 h-12 mx-auto mb-2 rounded-2xl bg-gradient-to-br from-sky-400 to-amber-500 flex items-center justify-center shadow-lg text-2xl">
                    🏛️
                </div>
                <h1 class="text-lg md:text-xl font-historical font-bold text-amber-300 tracking-wide">
                    O'ZBEKISTON TARIXI 3D MUZEYI
                </h1>
                <p class="text-xs text-sky-200 mt-1">Virtual dunyoga kirish uchun ro'yxatdan o'ting</p>
            </div>

            <div class="p-6 space-y-4 max-h-[82vh] overflow-y-auto">
                <!-- Kirish Usuli Tanlovi -->
                <div>
                    <label class="block text-[11px] uppercase tracking-wider text-slate-400 font-semibold mb-2">1. Kirish usulini tanlang:</label>
                    <div class="grid grid-cols-3 gap-2">
                        <button type="button" id="method-google" onclick="selectAuthMethod('google')" class="auth-method-btn active-tab py-2.5 px-2 rounded-xl border border-slate-700 text-xs font-semibold flex flex-col items-center gap-1 transition">
                            <span class="text-base">🌐</span>
                            <span>Google</span>
                        </button>
                        <button type="button" id="method-phone" onclick="selectAuthMethod('phone')" class="auth-method-btn py-2.5 px-2 rounded-xl bg-slate-800/80 hover:bg-slate-800 border border-slate-700 text-xs font-semibold flex flex-col items-center gap-1 transition">
                            <span class="text-base">📱</span>
                            <span>iPhone / Tel</span>
                        </button>
                        <button type="button" id="method-guest" onclick="selectAuthMethod('guest')" class="auth-method-btn py-2.5 px-2 rounded-xl bg-slate-800/80 hover:bg-slate-800 border border-slate-700 text-xs font-semibold flex flex-col items-center gap-1 transition">
                            <span class="text-base">👤</span>
                            <span>Mehmon</span>
                        </button>
                    </div>
                </div>

                <!-- Dynamic Auth Method Sub-Panel -->
                <div id="auth-subpanel-google" class="p-3 rounded-2xl bg-sky-950/50 border border-sky-500/30 text-xs text-sky-200 flex items-center justify-between">
                    <div class="flex items-center gap-2.5">
                        <span class="w-7 h-7 rounded-full bg-white text-slate-900 font-extrabold flex items-center justify-center">G</span>
                        <div>
                            <div class="font-semibold text-white">Google orqali tezkor kirish</div>
                            <div class="text-[11px] text-sky-300">Hisobingiz muzey profiliga ulanadi</div>
                        </div>
                    </div>
                    <span class="px-2 py-0.5 rounded bg-emerald-500/20 text-emerald-300 border border-emerald-400/30 text-[10px] font-bold">Tayyor</span>
                </div>

                <div id="auth-subpanel-phone" class="hidden p-3.5 rounded-2xl bg-slate-900/80 border border-amber-400/30 space-y-2.5">
                    <label class="block text-xs font-semibold text-amber-300">Telefon raqamingiz (iPhone / SMS):</label>
                    <div class="flex gap-2">
                        <input id="auth-phone-input" type="tel" value="+998 " placeholder="+998 90 123 45 67" class="flex-1 px-3 py-2 rounded-xl bg-slate-800 border border-slate-600 text-sm text-white focus:outline-none focus:border-amber-400">
                        <button type="button" onclick="sendMockOtp()" class="px-3 py-2 rounded-xl bg-sky-600 hover:bg-sky-500 text-xs font-bold text-white transition">
                            Kod olish
                        </button>
                    </div>
                    <div id="otp-verify-box" class="hidden pt-1">
                        <div class="text-[11px] text-emerald-300 mb-1">📲 SMS kod yuborildi (Sinov kodi: <strong>1234</strong>)</div>
                        <input id="auth-otp-input" type="text" maxlength="4" placeholder="4 xonali SMS kodni kiriting" class="w-full px-3 py-2 rounded-xl bg-slate-800 border border-emerald-400/50 text-sm text-center tracking-widest font-bold text-white focus:outline-none">
                    </div>
                </div>

                <div id="auth-subpanel-guest" class="hidden p-3 rounded-2xl bg-slate-800/60 border border-slate-600/50 text-xs text-slate-300">
                    ℹ️ <strong class="text-white">Mehmon rejimi:</strong> Ro'yxatdan o'tmasdan darhol kirishingiz mumkin, faqat ismingiz, familiyangiz va jinsingizni kiriting.
                </div>

                <!-- Mandatory Ism & Familiya -->
                <div class="space-y-2.5">
                    <label class="block text-[11px] uppercase tracking-wider text-slate-400 font-semibold">2. Shaxsiy ma'lumotlar (Tepangizda ko'rinadi):</label>
                    <div class="grid grid-cols-2 gap-2.5">
                        <div>
                            <input id="auth-firstname" type="text" placeholder="Ismingiz (masalan: Ali)" class="w-full px-3.5 py-2.5 rounded-xl bg-slate-900/90 border border-slate-700 text-sm text-white placeholder-slate-500 focus:outline-none focus:border-amber-400">
                        </div>
                        <div>
                            <input id="auth-lastname" type="text" placeholder="Familiyangiz (Valiyev)" class="w-full px-3.5 py-2.5 rounded-xl bg-slate-900/90 border border-slate-700 text-sm text-white placeholder-slate-500 focus:outline-none focus:border-amber-400">
                        </div>
                    </div>
                </div>

                <!-- Mandatory Gender Selection -->
                <div>
                    <label class="block text-[11px] uppercase tracking-wider text-slate-400 font-semibold mb-2">3. Jinsingizni tanlang (3D personaj ko'rinishi):</label>
                    <div class="grid grid-cols-2 gap-3">
                        <button type="button" id="gender-male" onclick="selectGender('male')" class="py-3 px-3 rounded-2xl border-2 border-amber-400 bg-sky-900/50 text-white flex items-center justify-center gap-2.5 transition">
                            <span class="text-2xl">🧔🏻‍♂️</span>
                            <div class="text-left">
                                <div class="text-xs font-bold">Erkak</div>
                                <div class="text-[10px] text-sky-300">Milliy do'ppi va chopon</div>
                            </div>
                        </button>
                        <button type="button" id="gender-female" onclick="selectGender('female')" class="py-3 px-3 rounded-2xl border border-slate-700 bg-slate-900/70 hover:bg-slate-800 text-slate-300 flex items-center justify-center gap-2.5 transition">
                            <span class="text-2xl">🧕🏻</span>
                            <div class="text-left">
                                <div class="text-xs font-bold">Ayol</div>
                                <div class="text-[10px] text-pink-300">Atlas libos va ro'mol</div>
                            </div>
                        </button>
                    </div>
                </div>

                <!-- Validation Message -->
                <div id="auth-error" class="hidden p-2.5 rounded-xl bg-red-500/20 border border-red-400/50 text-xs text-red-200 text-center"></div>

                <!-- Submit Enter Button -->
                <button type="button" onclick="completeRegistration()" class="w-full py-3.5 rounded-2xl bg-gradient-to-r from-amber-500 via-yellow-500 to-amber-600 hover:from-amber-400 hover:to-yellow-500 text-slate-950 font-extrabold text-sm shadow-xl transition transform active:scale-98">
                    🚪 3D Muzeyga Kirish
                </button>
            </div>
        </div>
    </div>

    <!-- ========================================== -->
    <!-- TOP HEADER & ROOM TELEPORT / PROFILE BAR   -->
    <!-- ========================================== -->
    <header class="fixed top-0 left-0 right-0 z-20 p-3 pointer-events-none">
        <div class="max-w-7xl mx-auto flex flex-col lg:flex-row items-center justify-between gap-2.5">
            <!-- Brand & Current Hall -->
            <div class="glass-panel px-4 py-2 rounded-2xl pointer-events-auto flex items-center justify-between gap-3 w-full lg:w-auto">
                <div class="flex items-center gap-2.5">
                    <div class="w-9 h-9 rounded-xl bg-gradient-to-br from-sky-500 to-amber-500 flex items-center justify-center text-lg shadow">
                        🏛️
                    </div>
                    <div>
                        <h1 class="text-xs md:text-sm font-bold text-amber-300 tracking-wide">O'ZBEKISTON TARIXI 3D</h1>
                        <p id="current-room-label" class="text-[11px] text-sky-300 font-medium">1-Zal: Buxoro Qasrlari Zali</p>
                    </div>
                </div>

                <!-- User Profile Chip + Logout -->
                <div class="flex items-center gap-2 pl-2 border-l border-slate-700">
                    <div class="text-right">
                        <div id="hud-user-name" class="text-xs font-bold text-white">Mehmon</div>
                        <div id="hud-user-badge" class="text-[10px] text-amber-300">Erkak • Google</div>
                    </div>
                    <button onclick="openAuthForEdit()" class="px-2.5 py-1.5 rounded-xl bg-slate-800 hover:bg-red-900/60 border border-slate-600 text-[11px] text-slate-200 transition" title="Profilni almashtirish">
                        Chiqish
                    </button>
                </div>
            </div>

            <!-- Interconnected Halls Quick Walk/Jump Bar -->
            <nav class="glass-panel p-1.5 rounded-2xl pointer-events-auto flex flex-wrap items-center justify-center gap-1 w-full lg:w-auto">
                <button id="nav-hall-1" onclick="teleportToZone('bukhara')" class="active-tab px-3 py-1.5 rounded-xl border border-transparent text-xs font-semibold transition">
                    1. Buxoro Zali
                </button>
                <button id="nav-hall-2" onclick="teleportToZone('gallery')" class="px-3 py-1.5 rounded-xl border border-transparent hover:bg-slate-800 text-xs font-semibold transition">
                    2. Ajdodlar Galereyasi
                </button>
                <button id="nav-hall-3" onclick="teleportToZone('kokand')" class="px-3 py-1.5 rounded-xl border border-transparent hover:bg-slate-800 text-xs font-semibold transition">
                    3. Xudoyorxon Saroyi
                </button>
                <button id="nav-hall-4" onclick="teleportToZone('courtyard')" class="px-3 py-1.5 rounded-xl border border-transparent hover:bg-slate-800 text-xs font-semibold transition">
                    4. Tashqi Maydon (3D)
                </button>
            </nav>

            <!-- Quiz & Mini-Map Toggle -->
            <div class="hidden lg:flex items-center gap-2 pointer-events-auto">
                <button onclick="toggleCameraMode()" id="btn-cam-mode" class="glass-panel hover:bg-sky-900/50 px-3 py-2 rounded-xl text-xs font-semibold text-sky-300 transition">
                    🎥 3-shaxs ko'rinishi
                </button>
                <button onclick="openQuizModal()" class="bg-gradient-to-r from-amber-500 to-yellow-600 hover:from-amber-400 hover:to-yellow-500 text-slate-950 px-3.5 py-2 rounded-xl text-xs font-bold shadow transition">
                    🧠 Viktorina
                </button>
            </div>
        </div>
    </header>

    <!-- ========================================== -->
    <!-- INTERACTIVE [E] WALL PROMPT BANNER         -->
    <!-- ========================================== -->
    <div id="interact-prompt" onclick="triggerWallInteraction()" class="hidden fixed bottom-28 left-1/2 -translate-x-1/2 z-30 glass-panel px-5 py-3 rounded-2xl border-2 border-amber-400 cursor-pointer shadow-2xl flex items-center gap-3 transition transform hover:scale-105">
        <span class="key-badge w-9 h-9 rounded-xl bg-amber-400 text-slate-950 font-extrabold text-base flex items-center justify-center shadow-md">
            E
        </span>
        <div>
            <div class="text-[11px] uppercase tracking-wider text-amber-300 font-bold">Devordagi Ma'lumot</div>
            <div id="interact-prompt-title" class="text-sm font-bold text-white">Ma'lumotni ochish uchun [E] bosing</div>
        </div>
    </div>

    <!-- Door Status Toast -->
    <div id="door-toast" class="hidden fixed top-24 left-1/2 -translate-x-1/2 z-20 px-4 py-1.5 rounded-full bg-emerald-600/85 border border-emerald-300/60 text-white text-xs font-semibold shadow-lg backdrop-blur">
        🚪 Eshik tashqariga ochildi
    </div>

    <!-- ========================================== -->
    <!-- BOTTOM LEFT MINI-MAP & CONTROLS LEGEND     -->
    <!-- ========================================== -->
    <div class="fixed bottom-4 left-4 z-20 pointer-events-none flex items-end gap-3">
        <!-- Live 2D Architectural Mini-Map -->
        <div class="glass-panel p-2 rounded-2xl pointer-events-auto">
            <div class="text-[10px] text-center text-amber-300 font-bold mb-1">Muzey Xaritasi</div>
            <canvas id="minimap-canvas" width="130" height="170" class="rounded-xl bg-slate-950/90 border border-slate-700"></canvas>
        </div>

        <div class="glass-panel p-3 rounded-2xl hidden sm:block max-w-xs">
            <div class="text-xs font-bold text-amber-300 mb-1">🎮 Boshqaruv:</div>
            <ul class="text-[11px] text-slate-300 space-y-1">
                <li><strong class="text-white">W A S D / Strelkalar:</strong> Odamchani yurgizish</li>
                <li><strong class="text-white">Shift:</strong> Tezroq yugurish</li>
                <li><strong class="text-amber-300">E tugmasi:</strong> Devordagi rasm/ma'lumotni ochish</li>
                <li><strong class="text-sky-300">Eshiklar:</strong> Yaqinlashsangiz tashqariga ochiladi</li>
            </ul>
        </div>
    </div>

    <!-- ========================================== -->
    <!-- BOTTOM RIGHT TOUCH / ON-SCREEN CONTROLS    -->
    <!-- ========================================== -->
    <div class="fixed bottom-4 right-4 z-20 flex flex-col items-end gap-2 pointer-events-none">
        <!-- Mobile Quick Action Buttons -->
        <div class="flex lg:hidden gap-2 pointer-events-auto">
            <button onclick="toggleCameraMode()" class="glass-panel px-3 py-2 rounded-xl text-xs font-semibold text-sky-300">🎥 Kamera</button>
            <button onclick="openQuizModal()" class="glass-panel px-3 py-2 rounded-xl text-xs font-semibold text-amber-300">🧠 Viktorina</button>
        </div>

        <!-- D-Pad for Touch & Mouse Movement -->
        <div class="glass-panel p-2 rounded-2xl pointer-events-auto grid grid-cols-3 gap-1.5 w-36">
            <div></div>
            <button onmousedown="setVirtualKey('forward', true)" onmouseup="setVirtualKey('forward', false)" onmouseleave="setVirtualKey('forward', false)" ontouchstart="setVirtualKey('forward', true)" ontouchend="setVirtualKey('forward', false)" class="h-10 rounded-xl bg-slate-800 hover:bg-sky-700 active:bg-sky-500 flex items-center justify-center text-white font-bold">▲</button>
            <div></div>
            <button onmousedown="setVirtualKey('left', true)" onmouseup="setVirtualKey('left', false)" onmouseleave="setVirtualKey('left', false)" ontouchstart="setVirtualKey('left', true)" ontouchend="setVirtualKey('left', false)" class="h-10 rounded-xl bg-slate-800 hover:bg-sky-700 active:bg-sky-500 flex items-center justify-center text-white font-bold">◀</button>
            <button onclick="triggerWallInteraction()" class="h-10 rounded-xl bg-amber-500/80 hover:bg-amber-400 text-slate-950 font-extrabold text-xs flex items-center justify-center">E</button>
            <button onmousedown="setVirtualKey('right', true)" onmouseup="setVirtualKey('right', false)" onmouseleave="setVirtualKey('right', false)" ontouchstart="setVirtualKey('right', true)" ontouchend="setVirtualKey('right', false)" class="h-10 rounded-xl bg-slate-800 hover:bg-sky-700 active:bg-sky-500 flex items-center justify-center text-white font-bold">▶</button>
            <div></div>
            <button onmousedown="setVirtualKey('backward', true)" onmouseup="setVirtualKey('backward', false)" onmouseleave="setVirtualKey('backward', false)" ontouchstart="setVirtualKey('backward', true)" ontouchend="setVirtualKey('backward', false)" class="h-10 rounded-xl bg-slate-800 hover:bg-sky-700 active:bg-sky-500 flex items-center justify-center text-white font-bold">▼</button>
            <div></div>
        </div>
    </div>

    <!-- ========================================== -->
    <!-- HISTORICAL INFO / PORTRAIT DETAIL MODAL    -->
    <!-- ========================================== -->
    <div id="detail-modal" class="hidden fixed inset-0 z-40 flex items-center justify-center p-4 bg-slate-950/75 backdrop-blur-sm">
        <div class="glass-panel max-w-lg w-full rounded-3xl overflow-hidden border-2 border-amber-400/60 shadow-2xl">
            <div class="bg-gradient-to-r from-sky-900 via-slate-900 to-amber-900/60 px-6 py-4 flex items-center justify-between border-b border-amber-400/30">
                <div>
                    <span id="modal-category" class="text-[11px] uppercase tracking-wider text-amber-300 font-bold">Devordagi Tarixiy Ma'lumot</span>
                    <h3 id="modal-title" class="text-lg md:text-xl font-bold text-white mt-0.5">Sarlavha</h3>
                </div>
                <button onclick="closeDetailModal()" class="w-9 h-9 rounded-full bg-slate-800/80 hover:bg-red-500/80 text-white flex items-center justify-center text-xl transition">&times;</button>
            </div>
            <div class="p-6 space-y-4 max-h-[72vh] overflow-y-auto">
                <div id="modal-portrait-preview" class="hidden flex justify-center">
                    <canvas id="modal-portrait-canvas" width="210" height="250" class="rounded-xl border-4 border-amber-400 shadow-xl"></canvas>
                </div>
                <div class="flex flex-wrap gap-2 text-xs">
                    <span id="modal-period" class="px-3 py-1 rounded-full bg-sky-500/20 text-sky-300 border border-sky-400/30 font-medium">Davr</span>
                    <span id="modal-location" class="px-3 py-1 rounded-full bg-emerald-500/20 text-emerald-300 border border-emerald-400/30 font-medium">Joy</span>
                </div>
                <p id="modal-body" class="text-sm text-slate-200 leading-relaxed"></p>
                <div class="p-3.5 rounded-2xl bg-amber-500/10 border border-amber-400/30">
                    <div class="text-xs font-bold text-amber-300 mb-1">💡 Tarixiy Fakt va Ahamiyati:</div>
                    <p id="modal-fact" class="text-xs text-slate-300 leading-relaxed"></p>
                </div>
            </div>
            <div class="px-6 py-3 bg-slate-900/80 border-t border-slate-800 flex justify-between items-center">
                <span class="text-[11px] text-slate-400">Yopish uchun <strong>ESC</strong> yoki <strong>E</strong> bosing</span>
                <button onclick="closeDetailModal()" class="px-5 py-2 rounded-xl bg-gradient-to-r from-sky-500 to-teal-500 hover:from-sky-400 hover:to-teal-400 text-white text-xs font-bold shadow transition">
                    Davom etish
                </button>
            </div>
        </div>
    </div>

    <!-- ========================================== -->
    <!-- EDUCATIONAL QUIZ MODAL                     -->
    <!-- ========================================== -->
    <div id="quiz-modal" class="hidden fixed inset-0 z-40 flex items-center justify-center p-4 bg-slate-950/80 backdrop-blur-sm">
        <div class="glass-panel max-w-md w-full rounded-3xl overflow-hidden border border-amber-400/50 shadow-2xl">
            <div class="px-6 py-4 bg-gradient-to-r from-amber-600/30 to-sky-900/50 border-b border-amber-400/30 flex items-center justify-between">
                <h3 class="text-base font-bold text-amber-300">🧠 O'zbekiston Tarixi Viktorinasi</h3>
                <button onclick="closeQuizModal()" class="text-slate-300 hover:text-white text-xl">&times;</button>
            </div>
            <div class="p-6 space-y-4">
                <div class="flex justify-between text-xs text-slate-400">
                    <span id="quiz-progress">Savol 1 / 4</span>
                    <span id="quiz-score" class="text-amber-300 font-semibold">Ball: 0</span>
                </div>
                <p id="quiz-question" class="text-sm md:text-base font-semibold text-white leading-snug"></p>
                <div id="quiz-options" class="space-y-2"></div>
                <div id="quiz-feedback" class="hidden p-3 rounded-xl text-xs font-medium"></div>
            </div>
        </div>
    </div>

    <script>
        // ==========================================
        // 1. RO'YXATDAN O'TISH VA PROFIL LOGIKASI
        // ==========================================
        let userProfile = {
            method: 'google',
            firstName: '',
            lastName: '',
            gender: 'male',
            phone: ''
        };

        let selectedMethod = 'google';
        let selectedGender = 'male';
        let otpSent = false;

        function selectAuthMethod(method) {
            selectedMethod = method;
            ['google', 'phone', 'guest'].forEach(m => {
                const btn = document.getElementById(`method-${m}`);
                const sub = document.getElementById(`auth-subpanel-${m}`);
                if (m === method) {
                    btn.classList.add('active-tab');
                    btn.classList.remove('bg-slate-800/80');
                    sub.classList.remove('hidden');
                } else {
                    btn.classList.remove('active-tab');
                    btn.classList.add('bg-slate-800/80');
                    sub.classList.add('hidden');
                }
            });
            document.getElementById('auth-error').classList.add('hidden');
        }

        function selectGender(gender) {
            selectedGender = gender;
            const maleBtn = document.getElementById('gender-male');
            const femaleBtn = document.getElementById('gender-female');
            if (gender === 'male') {
                maleBtn.className = "py-3 px-3 rounded-2xl border-2 border-amber-400 bg-sky-900/50 text-white flex items-center justify-center gap-2.5 transition";
                femaleBtn.className = "py-3 px-3 rounded-2xl border border-slate-700 bg-slate-900/70 hover:bg-slate-800 text-slate-300 flex items-center justify-center gap-2.5 transition";
            } else {
                femaleBtn.className = "py-3 px-3 rounded-2xl border-2 border-amber-400 bg-pink-950/50 text-white flex items-center justify-center gap-2.5 transition";
                maleBtn.className = "py-3 px-3 rounded-2xl border border-slate-700 bg-slate-900/70 hover:bg-slate-800 text-slate-300 flex items-center justify-center gap-2.5 transition";
            }
        }

        function sendMockOtp() {
            const phoneVal = document.getElementById('auth-phone-input').value.trim();
            const errEl = document.getElementById('auth-error');
            if (phoneVal.length < 9) {
                errEl.textContent = "Iltimos, to'g'ri telefon raqamini kiriting (masalan: +998 90 123 45 67)";
                errEl.classList.remove('hidden');
                return;
            }
            errEl.classList.add('hidden');
            otpSent = true;
            document.getElementById('otp-verify-box').classList.remove('hidden');
            document.getElementById('auth-otp-input').value = '1234';
        }

        function completeRegistration() {
            const fName = document.getElementById('auth-firstname').value.trim();
            const lName = document.getElementById('auth-lastname').value.trim();
            const errEl = document.getElementById('auth-error');

            if (!fName || !lName) {
                errEl.textContent = "Iltimos, ismingiz va familiyangizni to'liq kiriting!";
                errEl.classList.remove('hidden');
                return;
            }

            if (selectedMethod === 'phone') {
                const phoneVal = document.getElementById('auth-phone-input').value.trim();
                const otpVal = document.getElementById('auth-otp-input').value.trim();
                if (phoneVal.length < 9) {
                    errEl.textContent = "Telefon raqamingizni kiriting!";
                    errEl.classList.remove('hidden');
                    return;
                }
                if (otpSent && otpVal.length < 4) {
                    errEl.textContent = "SMS orqali kelgan 4 xonali kodni kiriting!";
                    errEl.classList.remove('hidden');
                    return;
                }
            }

            errEl.classList.add('hidden');

            userProfile = {
                method: selectedMethod,
                firstName: fName,
                lastName: lName,
                gender: selectedGender,
                phone: document.getElementById('auth-phone-input').value.trim()
            };

            try {
                localStorage.setItem('uz_museum_user', JSON.stringify(userProfile));
            } catch (e) {}

            applyUserProfileToWorld();
            document.getElementById('auth-modal').classList.add('hidden');
        }

        function openAuthForEdit() {
            document.getElementById('auth-firstname').value = userProfile.firstName || '';
            document.getElementById('auth-lastname').value = userProfile.lastName || '';
            selectAuthMethod(userProfile.method || 'google');
            selectGender(userProfile.gender || 'male');
            document.getElementById('auth-modal').classList.remove('hidden');
        }

        function applyUserProfileToWorld() {
            const fullName = `${userProfile.firstName} ${userProfile.lastName}`;
            const methodLabel = userProfile.method === 'google' ? 'Google' : (userProfile.method === 'phone' ? 'Telefon' : 'Mehmon');
            const genderLabel = userProfile.gender === 'male' ? 'Erkak' : 'Ayol';

            document.getElementById('hud-user-name').textContent = fullName;
            document.getElementById('hud-user-badge').textContent = `${genderLabel} • ${methodLabel}`;

            if (playerGroup) {
                rebuildPlayerAvatar(userProfile);
            }
        }

        // ==========================================
        // 2. TARIXIY MA'LUMOTLAR VA DEVOR EXPONATLARI
        // ==========================================
        const ANCESTORS_DATA = [
            {
                id: 'amir_temur',
                name: 'Amir Temur',
                years: '1336 – 1405',
                role: 'Buyuk Sarkarda va Davlat Arbobi',
                location: 'Shahrisabz / Samarqand',
                color1: '#1e3a8a',
                color2: '#d97706',
                crown: true,
                beard: 'white',
                bio: 'Amir Temur (Sohibqiron) — Oʻrta Osiyo tarixida ulkan saltanat barpo etgan buyuk davlat arbobi, sarkarda, ilm-fan va madaniyat homiysi. U Samarqandni dunyoning eng goʻzal poytaxtlaridan biriga aylantirdi.',
                fact: 'Amir Temur "Kuch — adolatdadir" shiori ostida davlat boshqargan va Buyuk Ipak yoʻlida xavfsiz savdo-sotiqni taʼminlagan.'
            },
            {
                id: 'mirzo_ulugbek',
                name: 'Mirzo Ulugʻbek',
                years: '1394 – 1449',
                role: 'Buyuk Astronom va Hukmdor',
                location: 'Samarqand',
                color1: '#0f766e',
                color2: '#eab308',
                crown: true,
                beard: 'dark',
                bio: 'Muhammad Taragʻay Mirzo Ulugʻbek — Temuriylar sulolasining yirik vakili, buyuk astronom va matematik. Samarqandda oʻz davrining eng mukammal rasadxonasini va madrasalarini qurdirgan.',
                fact: 'Uning "Ziji jadidi Koʻragoniy" asarida 1018 ta yulduzning oʻrni oʻta yuqori aniqlikda hisoblab chiqilgan.'
            },
            {
                id: 'alisher_navoiy',
                name: 'Alisher Navoiy',
                years: '1441 – 1501',
                role: 'Mutafakkir Shoir va Davlat Arbobi',
                location: 'Hirot / Samarqand',
                color1: '#7c2d12',
                color2: '#f59e0b',
                turban: true,
                beard: 'grey',
                bio: 'Nizomiddin Mir Alisher Navoiy — oʻzbek mumtoz adabiyotining asoschisi, buyuk gʻazal mulkining sultoni. Turkiy (eski oʻzbek) tilining boyligi va qudratini butun dunyoga isbotlagan.',
                fact: 'Navoiy oʻz mablagʻlari hisobidan oʻnlab madrasalar, shifoxonalar, koʻpriklar va kutubxonalar qurdirgan.'
            },
            {
                id: 'bobur',
                name: 'Zahiriddin M. Bobur',
                years: '1483 – 1530',
                role: 'Shoh, Shoir va Tarixchi',
                location: 'Andijon / Agra',
                color1: '#065f46',
                color2: '#fbbf24',
                crown: true,
                beard: 'short',
                bio: 'Zahiriddin Muhammad Bobur — Andijonda tugʻilgan buyuk oʻzbek shoiri, sarkarda va Boburiylar saltanati asoschisi. Uning "Boburnoma" asari jahon adabiyoti va tarixshunosligining nodir durdonasidir.',
                fact: '"Boburnoma" asarida Oʻrta Osiyo, Afgʻoniston va Hindistonning tabiati, shaharlari va xalqlari haqida qimmatli maʼlumotlar jamlangan.'
            },
            {
                id: 'ibn_sino',
                name: 'Abu Ali ibn Sino',
                years: '980 – 1037',
                role: 'Tabobat Ilmining Sultoni',
                location: 'Afshona (Buxoro)',
                color1: '#1d4ed8',
                color2: '#38bdf8',
                turban: true,
                beard: 'dark',
                bio: 'Buxoro yaqinidagi Afshona qishlogʻida tugʻilgan qomusiy olim, faylasuf va tabib. Yevropada "Avitsenna" nomi bilan mashhur boʻlib, zamonaviy tibbiyot rivojiga ulkan hissa qoʻshgan.',
                fact: 'Uning 5 jildlik "Tib qonunlari" asari Yevropa universitetlarida 600 yil davomida asosiy darslik sifatida oʻqitilgan.'
            },
            {
                id: 'al_xorazmiy',
                name: 'Muso al-Xorazmiy',
                years: '783 – 850',
                role: 'Algebra va Algoritm Asoschisi',
                location: 'Xiva (Xorazm)',
                color1: '#312e81',
                color2: '#a855f7',
                turban: true,
                beard: 'grey',
                bio: 'Muhammad ibn Muso al-Xorazmiy — Xorazmda tugʻilib ijod qilgan buyuk matematik, astronom va geograf. U algebrani mustaqil fan darajasiga olib chiqqan.',
                fact: 'Zamonaviy kompyuter texnologiyalarining asosi boʻlgan "Algoritm" soʻzi aynan Al-Xorazmiy nomining lotincha talaffuzidan olingan.'
            },
            {
                id: 'jaloliddin',
                name: 'Jaloliddin Manguberdi',
                years: '1199 – 1231',
                role: 'Xorazmshohlar Sarkardasi, Vatan Qahramoni',
                location: 'Urganch (Xorazm)',
                color1: '#991b1b',
                color2: '#f97316',
                helmet: true,
                beard: 'short',
                bio: 'Jaloliddin Manguberdi — Xorazmshohlar davlatining soʻnggi hukmdori, moʻgʻul bosqinchilariga qarshi mislsiz jasorat bilan kurashgan xalq qahramoni va mohir sarkarda.',
                fact: 'Sind daryosi boʻyidagi jangda uning jasoratiga hatto dushman sarkardasi Chingizxon ham tan bergan.'
            },
            {
                id: 'xudoyorxon',
                name: 'Sayyid M. Xudoyorxon',
                years: '1829 – 1886',
                role: 'Qoʻqon Xoni va Saroy Bunyodkori',
                location: 'Qoʻqon (Fargʻona vodiysi)',
                color1: '#0e7490',
                color2: '#facc15',
                crown: true,
                beard: 'dark',
                bio: 'Sayyid Muhammad Xudoyorxon — Qoʻqon xonligining eng mashhur hukmdorlaridan biri. Uning davrida Qoʻqonda koʻplab madrasalar, karvonsaroylar va mashhur Xudoyorxon Oʻrdasi qurilgan.',
                fact: '1871-yilda qurib bitkazilgan Xudoyorxon saroyi dastlab 7 ta hovli va 114 ta xonadan iborat boʻlgan, bugungi kunda oʻlkashunoslik muzeyi sifatida faoliyat yuritadi.'
            }
        ];

        const WALL_PLAQUES_DATA = [
            {
                id: 'bukhara_ark_plaque',
                title: 'Buxoro Ark Qalʼasi Tarixi',
                subtitle: 'Mil. avv. IV asr – XX asr',
                period: 'Mil. avv. IV asr – XX asr',
                location: '1-Zal: Buxoro Qasrlari Zali',
                body: 'Ark — Buxoroning eng qadimiy meʼmoriy yodgorligi boʻlib, asrlar davomida Buxoro hukmdorlarining rasmiy qarorgohi boʻlib xizmat qilgan. Qalʼa devorlarining balandligi 16-20 metrgacha yetadi.',
                fact: 'Ark ichida nafaqat amir saroyi, balki Abu Ali ibn Sino, Rudakiy va Firdavsiy kabi buyuk allomalar foydalangan boy kutubxona ham mavjud boʻlgan.'
            },
            {
                id: 'minorai_kalon_plaque',
                title: 'Minorai Kalon va Poi Kalon Ansambli',
                subtitle: '1127-yil (Qoraxoniylar davri)',
                period: '1127-yil',
                location: '1-Zal: Buxoro Qasrlari Zali',
                body: 'Arslonxon buyrugʻi bilan usta Baqo tomonidan pishiq gʻishtdan qurilgan Minorai Kalonning balandligi 46,5 metrni tashkil etadi. U 900 yildan beri zilzilalarga bardosh berib kelmoqda.',
                fact: 'Buxoro tarixiy markazi YUNESKOning Butunjahon merosi roʻyxatiga kiritilgan.'
            },
            {
                id: 'kokand_palace_plaque',
                title: 'Xudoyorxon Oʻrdasi (Qoʻqon Saroyi)',
                subtitle: '1863 – 1871-yillar',
                period: '1871-yil',
                location: '3-Zal: Xudoyorxon Saroyi Zali',
                body: 'Xudoyorxon saroyi Fargʻona vodiysidagi eng yirik meʼmoriy obida boʻlib, meʼmor Mir Ubaydullo Muhandis loyihasi asosida qurilgan. Bosh peshtoq yorqin koʻk, sariq va yashil sirli koshinlar bilan bezatilgan.',
                fact: 'Saroy dastlab 7 ta hovli va 114 ta xonadan iborat boʻlgan. Peshtoq tepasida "Buyuk Sayyid Muhammad Xudoyorxonning oliy oʻrdasi" degan bitik bor.'
            },
            {
                id: 'kokand_museum_plaque',
                title: 'Qoʻqon Davlat Muzeyi Xazinalari',
                subtitle: '1925-yildan beri muzey',
                period: 'XIX – XXI asrlar',
                location: '3-Zal: Xudoyorxon Saroyi Zali',
                body: 'Bugungi kunda saroy binosida Qoʻqon shahar tarixi va madaniyati davlat muzeyi faoliyat yuritadi. Zallarda xonlik davri tangalari, milliy liboslar, yogʻoch oʻymakorligi va nodir qoʻlyozmalar saqlanadi.',
                fact: 'Saroy shiftlari rang-barang naqshlar va oltin suvi yuritilgan ganchkorlik sanʼati bilan bezatilgan.'
            }
        ];

        const QUIZ_QUESTIONS = [
            {
                q: "Buxorodagi mashhur Minorai Kalon nechanchi yilda qurilgan?",
                options: ["1127-yilda", "1405-yilda", "1871-yilda", "980-yilda"],
                correct: 0,
                explain: "To'g'ri! Minorai Kalon 1127-yilda Arslonxon davrida usta Baqo tomonidan qurilgan."
            },
            {
                q: "Xudoyorxon saroyi (O'rdasi) qaysi shaharda joylashgan?",
                options: ["Samarqandda", "Qo'qonda", "Xivada", "Buxoroda"],
                correct: 1,
                explain: "Barakalla! Xudoyorxon O'rdasi 1871-yilda Qo'qon shahrida qurib bitkazilgan."
            },
            {
                q: "1018 ta yulduz jadvalini tuzgan buyuk o'zbek astronomi kim?",
                options: ["Alisher Navoiy", "Mirzo Ulug'bek", "Ibn Sino", "Jaloliddin Manguberdi"],
                correct: 1,
                explain: "To'g'ri! Mirzo Ulug'bek Samarqandda rasadxona qurdirib, 1018 ta yulduz katalogini yaratgan."
            },
            {
                q: "Zamonaviy 'Algoritm' atamasi qaysi buyuk ajdodimiz nomi bilan bog'liq?",
                options: ["Muso al-Xorazmiy", "Amir Temur", "Zahiriddin Bobur", "Xudoyorxon"],
                correct: 0,
                explain: "Ajoyib! Muso al-Xorazmiyning lotincha nomi (Algoritmi) tufayli fanga 'algoritm' tushunchasi kirib kelgan."
            }
        ];

        // ==========================================
        // 3. TEXTURE VA DEVOR LAVHALARI GENERATORI
        // ==========================================
        function createPatternTexture(baseColor, lineColor, type = 'brick') {
            const canvas = document.createElement('canvas');
            canvas.width = 512;
            canvas.height = 512;
            const ctx = canvas.getContext('2d');

            ctx.fillStyle = baseColor;
            ctx.fillRect(0, 0, 512, 512);

            if (type === 'brick') {
                // Rasmdagi iliq qum-terrakota (sandy-ochre) g'isht terimi (yuqori aniqlikda)
                const rows = 12;
                const cols = 6;
                const rowH = 512 / rows;
                const colW = 512 / cols;
                const brickShades = ['#E7B77D', '#DFAC6E', '#E3B276', '#D9A465', '#EAB980', '#DCAA6C'];

                for (let r = 0; r < rows; r++) {
                    const y = r * rowH;
                    const offset = (r % 2) * (colW * 0.5);

                    for (let c = -1; c <= cols; c++) {
                        const x = c * colW + offset;
                        const shade = brickShades[(r * 7 + c * 3 + 24) % brickShades.length];

                        ctx.fillStyle = shade;
                        ctx.fillRect(x, y, colW, rowH);

                        // Yuqori qirradagi tabiiy yorug'lik
                        ctx.fillStyle = 'rgba(255, 244, 224, 0.25)';
                        ctx.fillRect(x + 2, y + 2, colW - 4, 3);

                        // Pastki qirradagi yumshoq soya
                        ctx.fillStyle = 'rgba(148, 95, 45, 0.22)';
                        ctx.fillRect(x + 2, y + rowH - 4, colW - 4, 3);
                    }
                }

                // Tabiiy loy va qum donachalari teksturasi
                for (let i = 0; i < 4500; i++) {
                    ctx.fillStyle = Math.random() > 0.5 ? 'rgba(255, 248, 235, 0.06)' : 'rgba(145, 92, 42, 0.07)';
                    ctx.fillRect(Math.random() * 512, Math.random() * 512, 2, 2);
                }

                // Yumshoq chuqur chok (mortar) chiziqlari (#C48D52)
                ctx.strokeStyle = lineColor || '#C48D52';
                ctx.lineWidth = 3;
                for (let r = 0; r <= rows; r++) {
                    const y = r * rowH;
                    ctx.beginPath();
                    ctx.moveTo(0, y);
                    ctx.lineTo(512, y);
                    ctx.stroke();

                    if (r < rows) {
                        const offset = (r % 2) * (colW * 0.5);
                        for (let x = offset; x <= 512 + colW; x += colW) {
                            ctx.beginPath();
                            ctx.moveTo(x, y);
                            ctx.lineTo(x, y + rowH);
                            ctx.stroke();
                        }
                    }
                }
            } else if (type === 'brick_bump') {
                // 3D bo'rtma (Bump/Height) xaritasi: g'ishtlar baland (oq), choklar chuqur (qora)
                const rows = 12;
                const cols = 6;
                const rowH = 512 / rows;
                const colW = 512 / cols;

                ctx.fillStyle = '#dcdcdc';
                ctx.fillRect(0, 0, 512, 512);

                for (let i = 0; i < 6000; i++) {
                    const v = 195 + Math.floor(Math.random() * 55);
                    ctx.fillStyle = `rgb(${v},${v},${v})`;
                    ctx.fillRect(Math.random() * 512, Math.random() * 512, 3, 3);
                }

                ctx.strokeStyle = '#383838';
                ctx.lineWidth = 4;
                for (let r = 0; r <= rows; r++) {
                    const y = r * rowH;
                    ctx.beginPath();
                    ctx.moveTo(0, y);
                    ctx.lineTo(512, y);
                    ctx.stroke();

                    if (r < rows) {
                        const offset = (r % 2) * (colW * 0.5);
                        for (let x = offset; x <= 512 + colW; x += colW) {
                            ctx.beginPath();
                            ctx.moveTo(x, y);
                            ctx.lineTo(x, y + rowH);
                            ctx.stroke();
                        }
                    }
                }
            } else if (type === 'uzbek_tile') {
                // Xudoyorxon saroyining sirli koshin naqshlari
                ctx.fillStyle = '#0369a1';
                ctx.fillRect(0, 0, 512, 512);
                const step = 64;
                for (let y = 0; y < 512; y += step) {
                    for (let x = 0; x < 512; x += step) {
                        ctx.fillStyle = '#0284c7';
                        ctx.fillRect(x + 2, y + 2, step - 4, step - 4);

                        ctx.fillStyle = '#38bdf8';
                        ctx.beginPath();
                        ctx.moveTo(x + 32, y + 5);
                        ctx.lineTo(x + 59, y + 32);
                        ctx.lineTo(x + 32, y + 59);
                        ctx.lineTo(x + 5, y + 32);
                        ctx.closePath();
                        ctx.fill();

                        ctx.fillStyle = '#facc15';
                        ctx.beginPath();
                        ctx.arc(x + 32, y + 32, 11, 0, Math.PI * 2);
                        ctx.fill();

                        ctx.fillStyle = '#0f766e';
                        ctx.beginPath();
                        ctx.arc(x + 32, y + 32, 5, 0, Math.PI * 2);
                        ctx.fill();

                        ctx.strokeStyle = '#f8fafc';
                        ctx.lineWidth = 1.5;
                        ctx.strokeRect(x + 2, y + 2, step - 4, step - 4);
                    }
                }
            } else if (type === 'marble') {
                // G'ozg'on qaymoqrang-kulrang jilolangan marmar plitalar
                ctx.fillStyle = '#ebe6dc';
                ctx.fillRect(0, 0, 512, 512);

                for (let i = 0; i < 28; i++) {
                    ctx.strokeStyle = i % 2 === 0 ? 'rgba(180, 165, 145, 0.25)' : 'rgba(255, 255, 255, 0.45)';
                    ctx.lineWidth = 1 + Math.random() * 2.5;
                    ctx.beginPath();
                    let vx = 0;
                    let vy = Math.random() * 512;
                    ctx.moveTo(vx, vy);
                    while (vx < 512) {
                        vx += 40;
                        vy += (Math.random() - 0.5) * 28;
                        ctx.lineTo(vx, vy);
                    }
                    ctx.stroke();
                }

                // Plita choklari va oltin hoshiya chiziqlari
                ctx.strokeStyle = 'rgba(140, 125, 105, 0.38)';
                ctx.lineWidth = 2;
                ctx.strokeRect(1, 1, 254, 254);
                ctx.strokeRect(257, 1, 254, 254);
                ctx.strokeRect(1, 257, 254, 254);
                ctx.strokeRect(257, 257, 254, 254);
            } else if (type === 'carpet') {
                // Milliy Buxoro-Qo'qon qizil-oltin gilam naqshi
                ctx.fillStyle = '#7f1d1d';
                ctx.fillRect(0, 0, 512, 512);

                // Yon hoshiyalar
                ctx.fillStyle = '#1e293b';
                ctx.fillRect(0, 0, 48, 512);
                ctx.fillRect(464, 0, 48, 512);

                ctx.strokeStyle = '#facc15';
                ctx.lineWidth = 4;
                ctx.strokeRect(52, 4, 408, 504);

                // Markaziy ko'l (medalyon) naqshlari
                for (let y = 64; y < 512; y += 128) {
                    ctx.fillStyle = '#991b1b';
                    ctx.beginPath();
                    ctx.moveTo(256, y - 48);
                    ctx.lineTo(356, y);
                    ctx.lineTo(256, y + 48);
                    ctx.lineTo(156, y);
                    ctx.closePath();
                    ctx.fill();
                    ctx.strokeStyle = '#fbbf24';
                    ctx.lineWidth = 3;
                    ctx.stroke();

                    ctx.fillStyle = '#0369a1';
                    ctx.beginPath();
                    ctx.arc(256, y, 18, 0, Math.PI * 2);
                    ctx.fill();
                }
            } else if (type === 'wood') {
                // O'ymakor yong'oq yog'ochi (eshi va shift to'sinlari uchun)
                ctx.fillStyle = '#523018';
                ctx.fillRect(0, 0, 512, 512);

                for (let i = 0; i < 60; i++) {
                    ctx.fillStyle = i % 2 === 0 ? 'rgba(35, 18, 8, 0.25)' : 'rgba(115, 70, 35, 0.18)';
                    ctx.fillRect(0, i * 8.5, 512, 4);
                }

                ctx.strokeStyle = '#2d180a';
                ctx.lineWidth = 8;
                ctx.strokeRect(20, 20, 472, 472);
                ctx.strokeRect(48, 48, 416, 416);

                // Isfara-Qo'qon uslubidagi girih yulduz o'ymakorligi
                ctx.strokeStyle = '#d97706';
                ctx.lineWidth = 3;
                ctx.save();
                ctx.translate(256, 256);
                ctx.strokeRect(-95, -95, 190, 190);
                ctx.rotate(Math.PI / 4);
                ctx.strokeRect(-95, -95, 190, 190);
                ctx.restore();
            } else if (type === 'stone_plaza') {
                // Tashqi maydon tosh terimi
                ctx.fillStyle = '#d6c3a5';
                ctx.fillRect(0, 0, 512, 512);
                const s = 64;
                for (let y = 0; y < 512; y += s) {
                    for (let x = 0; x < 512; x += s) {
                        const tone = 200 + Math.floor(Math.random() * 25);
                        ctx.fillStyle = `rgb(${tone}, ${tone - 18}, ${tone - 42})`;
                        ctx.fillRect(x + 2, y + 2, s - 4, s - 4);
                    }
                }
            }

            const tex = new THREE.CanvasTexture(canvas);
            tex.wrapS = THREE.RepeatWrapping;
            tex.wrapT = THREE.RepeatWrapping;
            tex.anisotropy = 8;
            return tex;
        }

        function drawAncestorPortraitCanvas(ancestor, targetCanvas = null) {
            const canvas = targetCanvas || document.createElement('canvas');
            canvas.width = 300;
            canvas.height = 360;
            const ctx = canvas.getContext('2d');

            const bgGrad = ctx.createRadialGradient(150, 140, 20, 150, 180, 220);
            bgGrad.addColorStop(0, ancestor.color2);
            bgGrad.addColorStop(0.65, ancestor.color1);
            bgGrad.addColorStop(1, '#090d16');
            ctx.fillStyle = bgGrad;
            ctx.fillRect(0, 0, 300, 360);

            ctx.strokeStyle = 'rgba(250, 204, 21, 0.3)';
            ctx.lineWidth = 3;
            ctx.beginPath();
            ctx.moveTo(35, 320);
            ctx.lineTo(35, 120);
            ctx.quadraticCurveTo(35, 45, 150, 30);
            ctx.quadraticCurveTo(265, 45, 265, 120);
            ctx.lineTo(265, 320);
            ctx.stroke();

            // Chapan
            ctx.fillStyle = ancestor.color1;
            ctx.beginPath();
            ctx.moveTo(45, 340);
            ctx.quadraticCurveTo(60, 225, 150, 220);
            ctx.quadraticCurveTo(240, 225, 255, 340);
            ctx.closePath();
            ctx.fill();

            ctx.strokeStyle = '#fbbf24';
            ctx.lineWidth = 5;
            ctx.beginPath();
            ctx.moveTo(120, 225);
            ctx.lineTo(150, 335);
            ctx.lineTo(180, 225);
            ctx.stroke();

            ctx.fillStyle = '#f8fafc';
            ctx.beginPath();
            ctx.moveTo(125, 222);
            ctx.lineTo(150, 275);
            ctx.lineTo(175, 222);
            ctx.closePath();
            ctx.fill();

            // Face
            ctx.fillStyle = '#e0ac69';
            ctx.fillRect(134, 190, 32, 36);
            ctx.beginPath();
            ctx.ellipse(150, 152, 42, 52, 0, 0, Math.PI * 2);
            ctx.fill();

            ctx.fillStyle = '#1e293b';
            ctx.beginPath();
            ctx.ellipse(134, 145, 5, 3, 0, 0, Math.PI * 2);
            ctx.ellipse(166, 145, 5, 3, 0, 0, Math.PI * 2);
            ctx.fill();

            if (ancestor.beard) {
                ctx.fillStyle = ancestor.beard === 'white' ? '#f1f5f9' : (ancestor.beard === 'grey' ? '#94a3b8' : '#1e293b');
                ctx.beginPath();
                ctx.moveTo(112, 162);
                ctx.quadraticCurveTo(115, 215, 150, 222);
                ctx.quadraticCurveTo(185, 215, 188, 162);
                ctx.quadraticCurveTo(150, 182, 112, 162);
                ctx.fill();
            }

            if (ancestor.turban) {
                ctx.fillStyle = '#f8fafc';
                ctx.beginPath();
                ctx.ellipse(150, 102, 56, 34, 0, 0, Math.PI * 2);
                ctx.fill();
            } else if (ancestor.crown) {
                ctx.fillStyle = '#f59e0b';
                ctx.beginPath();
                ctx.moveTo(108, 115);
                ctx.lineTo(114, 76);
                ctx.lineTo(132, 95);
                ctx.lineTo(150, 68);
                ctx.lineTo(168, 95);
                ctx.lineTo(186, 76);
                ctx.lineTo(192, 115);
                ctx.closePath();
                ctx.fill();
            } else if (ancestor.helmet) {
                ctx.fillStyle = '#64748b';
                ctx.beginPath();
                ctx.arc(150, 112, 46, Math.PI, 0);
                ctx.fill();
            }

            ctx.fillStyle = 'rgba(15, 23, 42, 0.92)';
            ctx.fillRect(14, 300, 272, 46);
            ctx.strokeStyle = '#facc15';
            ctx.lineWidth = 2;
            ctx.strokeRect(14, 300, 272, 46);

            ctx.fillStyle = '#facc15';
            ctx.font = 'bold 16px Inter, sans-serif';
            ctx.textAlign = 'center';
            ctx.fillText(ancestor.name, 150, 320);

            ctx.fillStyle = '#38bdf8';
            ctx.font = 'bold 11px Inter, sans-serif';
            ctx.fillText("[E] Ma'lumotni ochish", 150, 338);

            return canvas;
        }

        // Devorga osiladigan tarixiy ma'lumot lavhasi (Wall Info Plaque Canvas)
        function drawWallPlaqueCanvas(plaque) {
            const canvas = document.createElement('canvas');
            canvas.width = 420;
            canvas.height = 280;
            const ctx = canvas.getContext('2d');

            ctx.fillStyle = '#0f172a';
            ctx.fillRect(0, 0, 420, 280);

            ctx.strokeStyle = '#facc15';
            ctx.lineWidth = 6;
            ctx.strokeRect(10, 10, 400, 260);

            ctx.fillStyle = '#0369a1';
            ctx.fillRect(22, 22, 376, 48);

            ctx.fillStyle = '#ffffff';
            ctx.font = 'bold 17px Inter, sans-serif';
            ctx.textAlign = 'center';
            ctx.fillText(plaque.title, 210, 52);

            ctx.fillStyle = '#fbbf24';
            ctx.font = 'bold 14px Inter, sans-serif';
            ctx.fillText(plaque.subtitle, 210, 96);

            // Wrapped preview lines
            ctx.fillStyle = '#cbd5e1';
            ctx.font = '13px Inter, sans-serif';
            const words = plaque.body.split(' ');
            let line = '';
            let y = 128;
            for (let n = 0; n < words.length; n++) {
                const testLine = line + words[n] + ' ';
                if (ctx.measureText(testLine).width > 350 && n > 0) {
                    ctx.fillText(line, 210, y);
                    line = words[n] + ' ';
                    y += 20;
                    if (y > 205) break;
                } else {
                    line = testLine;
                }
            }
            if (y <= 205) ctx.fillText(line + '...', 210, y);

            // Bottom [E] Prompt Banner on the Wall Board
            ctx.fillStyle = '#facc15';
            ctx.fillRect(60, 224, 300, 32);
            ctx.fillStyle = '#0f172a';
            ctx.font = 'bold 14px Inter, sans-serif';
            ctx.fillText("O'qish uchun [E] tugmasini bosing", 210, 245);

            return canvas;
        }

        // ==========================================
        // 4. THREE.JS DUNYO VA BIR-BIRIGA ULANGAN XONALAR
        // ==========================================
        let scene, camera, renderer, controls;
        let clock = new THREE.Clock();

        // Player & Camera Controls
        let playerGroup, leftLeg, rightLeg, leftArm, rightArm, nameSprite;
        let playerPos = new THREE.Vector3(0, 0, 22);
        let playerRotY = Math.PI;
        let walkCycle = 0;
        let isFirstPerson = false;

        // Movement Input State
        const keys = {
            forward: false,
            backward: false,
            left: false,
            right: false,
            shift: false
        };

        // Interconnected Doors & Wall Exhibits Arrays
        let doorsList = [];       // { z, x, width, leftPivot, rightPivot, currentAngle, targetAngle, label }
        let wallExhibits = [];    // { pos: Vector3, type: 'portrait'|'plaque', data: Object }
        let wallColliders = [];   // { minX, maxX, minZ, maxZ }
        let nearestExhibit = null;
        let dustParticles = null;
        let fountainWater = null;
        let treeCrowns = [];

        function initThree() {
            const container = document.getElementById('canvas-container');

            scene = new THREE.Scene();
            scene.background = new THREE.Color(0x87b5d6);
            scene.fog = new THREE.FogExp2(0x9fc5e0, 0.0042);

            camera = new THREE.PerspectiveCamera(56, window.innerWidth / window.innerHeight, 0.1, 320);
            camera.position.set(0, 5.2, 29);

            renderer = new THREE.WebGLRenderer({ antialias: true, powerPreference: 'high-performance' });
            renderer.setSize(window.innerWidth, window.innerHeight);
            renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
            renderer.shadowMap.enabled = true;
            renderer.shadowMap.type = THREE.PCFSoftShadowMap;
            renderer.toneMapping = THREE.ACESFilmicToneMapping;
            renderer.toneMappingExposure = 1.06;
            renderer.outputEncoding = THREE.sRGBEncoding;
            container.appendChild(renderer.domElement);

            controls = new THREE.OrbitControls(camera, renderer.domElement);
            controls.enableDamping = true;
            controls.dampingFactor = 0.08;
            controls.maxPolarAngle = Math.PI / 2 - 0.04;
            controls.minDistance = 2.5;
            controls.maxDistance = 18;

            // Realistik Osmon va Yer Aks-Sado Yorug'ligi (HemisphereLight)
            const hemiLight = new THREE.HemisphereLight(0xfff8eb, 0xb88b58, 0.78);
            hemiLight.position.set(0, 40, 0);
            scene.add(hemiLight);

            // Asosiy Quyosh Nuri (yumshoq 2048x2048 soyalar bilan)
            const sun = new THREE.DirectionalLight(0xfff1d6, 1.15);
            sun.position.set(35, 55, 30);
            sun.castShadow = true;
            sun.shadow.mapSize.width = 2048;
            sun.shadow.mapSize.height = 2048;
            sun.shadow.camera.near = 5;
            sun.shadow.camera.far = 180;
            const d = 65;
            sun.shadow.camera.left = -d;
            sun.shadow.camera.right = d;
            sun.shadow.camera.top = d;
            sun.shadow.camera.bottom = -d;
            sun.shadow.bias = -0.0005;
            scene.add(sun);

            // Zallar ichidagi iliq muzey chiroqlari
            [17, -8, -22, -45].forEach(zLight => {
                const pt = new THREE.PointLight(0xffedd5, 0.55, 24, 1.6);
                pt.position.set(0, 6.8, zLight);
                scene.add(pt);
            });

            // Build the entire interconnected architectural complex
            buildInterconnectedMuseumWorld();
            createDustMotes();

            // Build 3D Player Avatar
            playerGroup = new THREE.Group();
            playerGroup.position.copy(playerPos);
            scene.add(playerGroup);
            rebuildPlayerAvatar(userProfile);

            // Listeners
            window.addEventListener('resize', onWindowResize);
            window.addEventListener('keydown', handleKeyDown);
            window.addEventListener('keyup', handleKeyUp);
        }

        // ==========================================
        // 5. 3D ODAMCHA (ERKAK / AYOL) VA TEPASIDAGI ISM
        // ==========================================
        function createOverheadNameSprite(fullName, gender) {
            const canvas = document.createElement('canvas');
            canvas.width = 512;
            canvas.height = 128;
            const ctx = canvas.getContext('2d');

            // Pill background
            ctx.fillStyle = 'rgba(15, 23, 42, 0.85)';
            ctx.beginPath();
            ctx.roundRect(26, 28, 460, 72, 36);
            ctx.fill();

            ctx.strokeStyle = gender === 'female' ? '#f472b6' : '#facc15';
            ctx.lineWidth = 5;
            ctx.stroke();

            // Name text
            ctx.fillStyle = '#ffffff';
            ctx.font = 'bold 34px Inter, sans-serif';
            ctx.textAlign = 'center';
            ctx.textBaseline = 'middle';
            const icon = gender === 'female' ? '👩🏻 ' : '👨🏻 ';
            ctx.fillText(icon + fullName, 256, 65);

            const tex = new THREE.CanvasTexture(canvas);
            const mat = new THREE.SpriteMaterial({ map: tex, transparent: true, depthTest: false });
            const sprite = new THREE.Sprite(mat);
            sprite.scale.set(2.9, 0.72, 1);
            sprite.position.set(0, 2.55, 0);
            return sprite;
        }

        function rebuildPlayerAvatar(profile) {
            while (playerGroup.children.length > 0) {
                playerGroup.remove(playerGroup.children[0]);
            }

            const isFemale = profile.gender === 'female';
            const skinMat = new THREE.MeshStandardMaterial({ color: 0xe6b88a, roughness: 0.55 });
            const robeMat = new THREE.MeshStandardMaterial({
                color: isFemale ? 0xbe185d : 0x0369a1, // Atlas crimson-pink for Female, Royal Blue Chapan for Male
                roughness: 0.48
            });
            const innerShirtMat = new THREE.MeshStandardMaterial({ color: 0xf8fafc, roughness: 0.6 });
            const accentMat = new THREE.MeshStandardMaterial({ color: 0xfacc15, roughness: 0.3, metalness: 0.45 });
            const darkMat = new THREE.MeshStandardMaterial({ color: 0x1e293b, roughness: 0.7 });
            const bootMat = new THREE.MeshStandardMaterial({ color: 0x29180e, roughness: 0.45 });

            // Yumshoq yer soyasi (Contact Shadow)
            const shadowDisc = new THREE.Mesh(
                new THREE.CircleGeometry(0.45, 24),
                new THREE.MeshBasicMaterial({ color: 0x000000, transparent: true, opacity: 0.28 })
            );
            shadowDisc.rotation.x = -Math.PI / 2;
            shadowDisc.position.y = 0.025;
            playerGroup.add(shadowDisc);

            // Oyoqlar va etiklar (CylinderGeometry bilan tabiiyroq shakl)
            const legGeo = new THREE.CylinderGeometry(0.095, 0.08, 0.76, 14);
            leftLeg = new THREE.Mesh(legGeo, darkMat);
            leftLeg.position.set(-0.15, 0.38, 0);
            leftLeg.castShadow = true;
            const leftBoot = new THREE.Mesh(new THREE.BoxGeometry(0.16, 0.14, 0.24), bootMat);
            leftBoot.position.set(0, -0.32, 0.04);
            leftLeg.add(leftBoot);
            playerGroup.add(leftLeg);

            rightLeg = new THREE.Mesh(legGeo, darkMat);
            rightLeg.position.set(0.15, 0.38, 0);
            rightLeg.castShadow = true;
            const rightBoot = new THREE.Mesh(new THREE.BoxGeometry(0.16, 0.14, 0.24), bootMat);
            rightBoot.position.set(0, -0.32, 0.04);
            rightLeg.add(rightBoot);
            playerGroup.add(rightLeg);

            // Tana (Chopon yoki Atlas ko'ylak - yumaloqroq yelka va gavda)
            const torso = new THREE.Mesh(new THREE.CylinderGeometry(0.26, 0.31, 0.86, 18), robeMat);
            torso.scale.set(1.12, 1, 0.68);
            torso.position.set(0, 1.18, 0);
            torso.castShadow = true;
            playerGroup.add(torso);

            // Ichki oq ko'ylak yoqasi
            const collar = new THREE.Mesh(new THREE.CylinderGeometry(0.13, 0.16, 0.22, 14), innerShirtMat);
            collar.position.set(0, 1.54, 0.06);
            playerGroup.add(collar);

            // Oltin kashtali belbog'
            const belt = new THREE.Mesh(new THREE.CylinderGeometry(0.305, 0.315, 0.11, 18), accentMat);
            belt.scale.set(1.13, 1, 0.7);
            belt.position.set(0, 0.92, 0);
            playerGroup.add(belt);

            if (isFemale) {
                // Xon-atlas etak
                const skirt = new THREE.Mesh(new THREE.CylinderGeometry(0.30, 0.47, 0.66, 20), robeMat);
                skirt.scale.set(1.08, 1, 0.75);
                skirt.position.set(0, 0.68, 0);
                skirt.castShadow = true;
                playerGroup.add(skirt);
            }

            // Qo'llar va kaftlar
            const armGeo = new THREE.CylinderGeometry(0.08, 0.07, 0.68, 12);
            leftArm = new THREE.Mesh(armGeo, robeMat);
            leftArm.position.set(-0.38, 1.18, 0);
            leftArm.castShadow = true;
            const leftHand = new THREE.Mesh(new THREE.SphereGeometry(0.075, 12, 12), skinMat);
            leftHand.position.set(0, -0.36, 0);
            leftArm.add(leftHand);
            playerGroup.add(leftArm);

            rightArm = new THREE.Mesh(armGeo, robeMat);
            rightArm.position.set(0.38, 1.18, 0);
            rightArm.castShadow = true;
            const rightHand = new THREE.Mesh(new THREE.SphereGeometry(0.075, 12, 12), skinMat);
            rightHand.position.set(0, -0.36, 0);
            rightArm.add(rightHand);
            playerGroup.add(rightArm);

            // Bo'yin va Bosh
            const neck = new THREE.Mesh(new THREE.CylinderGeometry(0.09, 0.1, 0.16, 12), skinMat);
            neck.position.set(0, 1.65, 0);
            playerGroup.add(neck);

            const head = new THREE.Mesh(new THREE.SphereGeometry(0.24, 24, 24), skinMat);
            head.position.set(0, 1.86, 0);
            head.castShadow = true;
            playerGroup.add(head);

            // Ko'zlar (old tomonni aniq ko'rsatadi)
            const eyeMat = new THREE.MeshBasicMaterial({ color: 0x0f172a });
            const eyeL = new THREE.Mesh(new THREE.SphereGeometry(0.026, 8, 8), eyeMat);
            eyeL.position.set(-0.08, 1.88, 0.215);
            const eyeR = new THREE.Mesh(new THREE.SphereGeometry(0.026, 8, 8), eyeMat);
            eyeR.position.set(0.08, 1.88, 0.215);
            playerGroup.add(eyeL, eyeR);

            if (isFemale) {
                // Oq-oltin ro'mol
                const scarf = new THREE.Mesh(
                    new THREE.SphereGeometry(0.265, 22, 22, 0, Math.PI * 2, 0, Math.PI * 0.68),
                    new THREE.MeshStandardMaterial({ color: 0xf8fafc, roughness: 0.5 })
                );
                scarf.position.set(0, 1.88, -0.02);
                playerGroup.add(scarf);
            } else {
                // Chust / Marg'ilon do'ppisi
                const doppi = new THREE.Mesh(new THREE.CylinderGeometry(0.19, 0.22, 0.13, 16), darkMat);
                doppi.position.set(0, 2.08, 0);
                playerGroup.add(doppi);

                const doppiTrim = new THREE.Mesh(new THREE.TorusGeometry(0.205, 0.018, 8, 20), accentMat);
                doppiTrim.rotation.x = Math.PI / 2;
                doppiTrim.position.set(0, 2.03, 0);
                playerGroup.add(doppiTrim);
            }

            // Floating Nameplate above head
            const displayName = (profile.firstName && profile.lastName)
                ? `${profile.firstName} ${profile.lastName}`
                : 'Tashrif Buyuruvchi';
            nameSprite = createOverheadNameSprite(displayName, profile.gender);
            playerGroup.add(nameSprite);
        }

        // ==========================================
        // 6. BIR-BIRIGA ULANGAN ZALLAR VA ESHIKLAR QURILISHI
        // ==========================================
        function buildInterconnectedMuseumWorld() {
            // Rasmdagi (image_aff92d.png) qum-terrakota g'isht teksturasi + 3D bo'rtma (bumpMap)
            const sandyBrickLongTex = createPatternTexture('#E7B77D', '#C48D52', 'brick');
            sandyBrickLongTex.repeat.set(15, 1.7);
            const sandyBrickLongBump = createPatternTexture('#dcdcdc', '#383838', 'brick_bump');
            sandyBrickLongBump.repeat.set(15, 1.7);

            const sandyBrickPartitionTex = createPatternTexture('#E7B77D', '#C48D52', 'brick');
            sandyBrickPartitionTex.repeat.set(2.2, 1.7);
            const sandyBrickPartitionBump = createPatternTexture('#dcdcdc', '#383838', 'brick_bump');
            sandyBrickPartitionBump.repeat.set(2.2, 1.7);

            const sandyBrickTowerTex = createPatternTexture('#E7B77D', '#C48D52', 'brick');
            sandyBrickTowerTex.repeat.set(4, 3);
            const sandyBrickTowerBump = createPatternTexture('#dcdcdc', '#383838', 'brick_bump');
            sandyBrickTowerBump.repeat.set(4, 3);

            const sandyBrickFacadeTex = createPatternTexture('#E7B77D', '#C48D52', 'brick');
            sandyBrickFacadeTex.repeat.set(6, 2);

            const marbleTex = createPatternTexture('#ebe6dc', '#94a3b8', 'marble');
            marbleTex.repeat.set(8, 22);

            const carpetTex = createPatternTexture('#7f1d1d', '#facc15', 'carpet');
            carpetTex.repeat.set(1, 22);

            const woodDoorTex = createPatternTexture('#523018', '#d97706', 'wood');
            const tileTex = createPatternTexture('#0369a1', '#facc15', 'uzbek_tile');
            tileTex.repeat.set(3, 2);

            const stonePlazaTex = createPatternTexture('#d6c3a5', '#a89274', 'stone_plaza');
            stonePlazaTex.repeat.set(26, 16);

            const floorMat = new THREE.MeshStandardMaterial({ map: marbleTex, roughness: 0.26, metalness: 0.05 });
            const wallMat = new THREE.MeshStandardMaterial({
                map: sandyBrickLongTex,
                bumpMap: sandyBrickLongBump,
                bumpScale: 0.045,
                roughness: 0.84
            });
            const partitionWallMat = new THREE.MeshStandardMaterial({
                map: sandyBrickPartitionTex,
                bumpMap: sandyBrickPartitionBump,
                bumpScale: 0.045,
                roughness: 0.84
            });
            const bukharaWallMat = new THREE.MeshStandardMaterial({
                map: sandyBrickTowerTex,
                bumpMap: sandyBrickTowerBump,
                bumpScale: 0.04,
                roughness: 0.82
            });
            const kokandFacadeMat = new THREE.MeshStandardMaterial({
                map: sandyBrickFacadeTex,
                bumpMap: sandyBrickTowerBump,
                bumpScale: 0.04,
                roughness: 0.82
            });
            const plinthMat = new THREE.MeshStandardMaterial({ color: 0xb0895a, roughness: 0.65 });
            const goldMat = new THREE.MeshStandardMaterial({ color: 0xfacc15, roughness: 0.25, metalness: 0.75 });
            const woodBeamMat = new THREE.MeshStandardMaterial({ color: 0x452612, roughness: 0.6 });
            const doorMat = new THREE.MeshStandardMaterial({ map: woodDoorTex, roughness: 0.45 });
            const tileMat = new THREE.MeshStandardMaterial({ map: tileTex, roughness: 0.25, metalness: 0.1 });

            // Jilolangan G'ozg'on Marmar Pol (Z = +28 dan Z = -58 gacha)
            const mainFloor = new THREE.Mesh(new THREE.PlaneGeometry(29, 88), floorMat);
            mainFloor.rotation.x = -Math.PI / 2;
            mainFloor.position.set(0, 0, -15);
            mainFloor.receiveShadow = true;
            scene.add(mainFloor);

            // Markaziy Milliy Naqshli Gilam Yo'lak (barcha eshiklardan o'tadi)
            const carpet = new THREE.Mesh(
                new THREE.BoxGeometry(4.2, 0.025, 86),
                new THREE.MeshStandardMaterial({ map: carpetTex, roughness: 0.88 })
            );
            carpet.position.set(0, 0.012, -15);
            carpet.receiveShadow = true;
            scene.add(carpet);

            // Tashqi Chap va O'ng Devorlar + Pastki Tosh Tsokol + Yuqori Yog'och Karniz
            const leftOuterWall = new THREE.Mesh(new THREE.BoxGeometry(0.8, 8.5, 86), wallMat);
            leftOuterWall.position.set(-14, 4.25, -15);
            leftOuterWall.castShadow = true;
            leftOuterWall.receiveShadow = true;
            scene.add(leftOuterWall);
            wallColliders.push({ minX: -15, maxX: -13.4, minZ: -58, maxZ: 28 });

            const leftPlinth = new THREE.Mesh(new THREE.BoxGeometry(0.95, 0.55, 86), plinthMat);
            leftPlinth.position.set(-13.95, 0.275, -15);
            scene.add(leftPlinth);

            const leftCornice = new THREE.Mesh(new THREE.BoxGeometry(1.1, 0.35, 86), woodBeamMat);
            leftCornice.position.set(-13.85, 8.35, -15);
            scene.add(leftCornice);

            const rightOuterWall = new THREE.Mesh(new THREE.BoxGeometry(0.8, 8.5, 86), wallMat);
            rightOuterWall.position.set(14, 4.25, -15);
            rightOuterWall.castShadow = true;
            rightOuterWall.receiveShadow = true;
            scene.add(rightOuterWall);
            wallColliders.push({ minX: 13.4, maxX: 15, minZ: -58, maxZ: 28 });

            const rightPlinth = new THREE.Mesh(new THREE.BoxGeometry(0.95, 0.55, 86), plinthMat);
            rightPlinth.position.set(13.95, 0.275, -15);
            scene.add(rightPlinth);

            const rightCornice = new THREE.Mesh(new THREE.BoxGeometry(1.1, 0.35, 86), woodBeamMat);
            rightCornice.position.set(13.85, 8.35, -15);
            scene.add(rightCornice);

            // Orqa kirish devori (Z = +28)
            const southWall = new THREE.Mesh(new THREE.BoxGeometry(28.8, 8.5, 0.8), kokandFacadeMat);
            southWall.position.set(0, 4.25, 28);
            southWall.receiveShadow = true;
            scene.add(southWall);
            wallColliders.push({ minX: -14.5, maxX: 14.5, minZ: 27.4, maxZ: 28.6 });

            // Shiftdagi O'ymakor Yog'och To'sinlar (Vassa-juft shift uslubi)
            for (let zBeam = 26; zBeam >= -56; zBeam -= 6) {
                const beam = new THREE.Mesh(new THREE.BoxGeometry(28.2, 0.32, 0.38), woodBeamMat);
                beam.position.set(0, 8.35, zBeam);
                beam.castShadow = true;
                scene.add(beam);
            }

            // Bo'linma devor va Tashqariga ochiladigan o'ymakor qo'sh eshiklar yaratuvchisi
            function createPartitionWithOutwardDoors(zPos, mat, doorLabel) {
                const doorOpeningWidth = 4.6;
                const sideWallWidth = (28 - doorOpeningWidth) / 2;

                const leftSeg = new THREE.Mesh(new THREE.BoxGeometry(sideWallWidth, 8.5, 0.8), mat);
                leftSeg.position.set(-(doorOpeningWidth / 2 + sideWallWidth / 2), 4.25, zPos);
                leftSeg.castShadow = true;
                leftSeg.receiveShadow = true;
                scene.add(leftSeg);
                wallColliders.push({ minX: -14.5, maxX: -doorOpeningWidth / 2 + 0.2, minZ: zPos - 0.5, maxZ: zPos + 0.5 });

                const leftSegPlinth = new THREE.Mesh(new THREE.BoxGeometry(sideWallWidth, 0.55, 0.94), plinthMat);
                leftSegPlinth.position.set(-(doorOpeningWidth / 2 + sideWallWidth / 2), 0.275, zPos);
                scene.add(leftSegPlinth);

                const rightSeg = new THREE.Mesh(new THREE.BoxGeometry(sideWallWidth, 8.5, 0.8), mat);
                rightSeg.position.set(doorOpeningWidth / 2 + sideWallWidth / 2, 4.25, zPos);
                rightSeg.castShadow = true;
                rightSeg.receiveShadow = true;
                scene.add(rightSeg);
                wallColliders.push({ minX: doorOpeningWidth / 2 - 0.2, maxX: 14.5, minZ: zPos - 0.5, maxZ: zPos + 0.5 });

                const rightSegPlinth = new THREE.Mesh(new THREE.BoxGeometry(sideWallWidth, 0.55, 0.94), plinthMat);
                rightSegPlinth.position.set(doorOpeningWidth / 2 + sideWallWidth / 2, 0.275, zPos);
                scene.add(rightSegPlinth);

                // Eshik tepasidagi devor va koshinli peshtoq hoshiyasi
                const lintel = new THREE.Mesh(new THREE.BoxGeometry(doorOpeningWidth + 0.4, 3.7, 0.9), mat);
                lintel.position.set(0, 6.65, zPos);
                scene.add(lintel);

                const tileArch = new THREE.Mesh(new THREE.BoxGeometry(doorOpeningWidth + 0.9, 0.55, 1.02), tileMat);
                tileArch.position.set(0, 5.15, zPos);
                scene.add(tileArch);

                const frameTop = new THREE.Mesh(new THREE.BoxGeometry(doorOpeningWidth + 0.5, 0.24, 1.08), goldMat);
                frameTop.position.set(0, 4.82, zPos);
                scene.add(frameTop);

                // Yon ustunchalar
                [-doorOpeningWidth / 2 - 0.14, doorOpeningWidth / 2 + 0.14].forEach(px => {
                    const jamb = new THREE.Mesh(new THREE.BoxGeometry(0.28, 4.9, 1.06), woodBeamMat);
                    jamb.position.set(px, 2.45, zPos);
                    scene.add(jamb);
                });

                // QO'SH ESHIKLAR (Tashqariga ochiladi)
                const leafW = doorOpeningWidth / 2 - 0.04;
                const leafH = 4.72;

                const leftPivot = new THREE.Group();
                leftPivot.position.set(-doorOpeningWidth / 2, 0, zPos);
                const leftLeaf = new THREE.Mesh(new THREE.BoxGeometry(leafW, leafH, 0.18), doorMat);
                leftLeaf.position.set(leafW / 2, leafH / 2, 0);
                leftLeaf.castShadow = true;
                const handleL = new THREE.Mesh(new THREE.CylinderGeometry(0.04, 0.04, 0.36, 12), goldMat);
                handleL.position.set(leafW - 0.24, 2.1, 0.13);
                leftLeaf.add(handleL);
                const handleLBack = handleL.clone();
                handleLBack.position.z = -0.13;
                leftLeaf.add(handleLBack);
                leftPivot.add(leftLeaf);
                scene.add(leftPivot);

                const rightPivot = new THREE.Group();
                rightPivot.position.set(doorOpeningWidth / 2, 0, zPos);
                const rightLeaf = new THREE.Mesh(new THREE.BoxGeometry(leafW, leafH, 0.18), doorMat);
                rightLeaf.position.set(-leafW / 2, leafH / 2, 0);
                rightLeaf.castShadow = true;
                const handleR = new THREE.Mesh(new THREE.CylinderGeometry(0.04, 0.04, 0.36, 12), goldMat);
                handleR.position.set(-leafW + 0.24, 2.1, 0.13);
                rightLeaf.add(handleR);
                const handleRBack = handleR.clone();
                handleRBack.position.z = -0.13;
                rightLeaf.add(handleRBack);
                rightPivot.add(rightLeaf);
                scene.add(rightPivot);

                doorsList.push({
                    z: zPos,
                    x: 0,
                    leftPivot,
                    rightPivot,
                    currentAngle: 0,
                    targetAngle: 0,
                    label: doorLabel,
                    wasOpen: false
                });
            }

            // Muzey eksponatlari atrofidagi oltin to'siq ustunchalari (Stanchions) yordamchisi
            function addMuseumBarrier(cx, cz, w, d) {
                const hw = w / 2;
                const hd = d / 2;
                const corners = [
                    [cx - hw, cz - hd],
                    [cx + hw, cz - hd],
                    [cx + hw, cz + hd],
                    [cx - hw, cz + hd]
                ];
                corners.forEach(([px, pz]) => {
                    const post = new THREE.Mesh(new THREE.CylinderGeometry(0.045, 0.06, 0.85, 12), goldMat);
                    post.position.set(px, 0.425, pz);
                    post.castShadow = true;
                    scene.add(post);
                    const knob = new THREE.Mesh(new THREE.SphereGeometry(0.075, 12, 12), goldMat);
                    knob.position.set(px, 0.88, pz);
                    scene.add(knob);
                });
                const ropeMat = new THREE.MeshStandardMaterial({ color: 0x991b1b, roughness: 0.7 });
                const frontRail = new THREE.Mesh(new THREE.CylinderGeometry(0.025, 0.025, w, 8), ropeMat);
                frontRail.rotation.z = Math.PI / 2;
                frontRail.position.set(cx, 0.76, cz + hd);
                const backRail = frontRail.clone();
                backRail.position.z = cz - hd;
                const leftRail = new THREE.Mesh(new THREE.CylinderGeometry(0.025, 0.025, d, 8), ropeMat);
                leftRail.rotation.x = Math.PI / 2;
                leftRail.position.set(cx - hw, 0.76, cz);
                const rightRail = leftRail.clone();
                rightRail.position.x = cx + hw;
                scene.add(frontRail, backRail, leftRail, rightRail);
            }

            // ---------------------------------------------------------
            // ZAL 1: BUXORO QASRLARI ZALI (Z: +28 dan +6 gacha)
            // ---------------------------------------------------------
            // Chap tomonda: Buxoro Ark Qal'asi batafsil 3D maketi
            const arkBase = new THREE.Mesh(new THREE.BoxGeometry(5.6, 0.75, 4.2), plinthMat);
            arkBase.position.set(-7.6, 0.375, 17);
            arkBase.castShadow = true;
            arkBase.receiveShadow = true;
            scene.add(arkBase);

            const arkKeep = new THREE.Mesh(new THREE.BoxGeometry(4.2, 1.9, 2.8), bukharaWallMat);
            arkKeep.position.set(-7.6, 1.7, 17);
            arkKeep.castShadow = true;
            scene.add(arkKeep);

            // Ark burchak burjlari va darvoza peshtoqi
            [[-9.5, 15.7], [-5.7, 15.7], [-9.5, 18.3], [-5.7, 18.3]].forEach(([bx, bz]) => {
                const tower = new THREE.Mesh(new THREE.CylinderGeometry(0.38, 0.52, 2.35, 16), bukharaWallMat);
                tower.position.set(bx, 1.9, bz);
                tower.castShadow = true;
                scene.add(tower);
            });
            const arkGate = new THREE.Mesh(new THREE.BoxGeometry(1.3, 2.6, 0.7), tileMat);
            arkGate.position.set(-7.6, 2.05, 18.35);
            scene.add(arkGate);
            addMuseumBarrier(-7.6, 17, 6.2, 4.8);

            // O'ng tomonda: Minorai Kalon va Poi Kalon gumbazi maketi
            const minBase = new THREE.Mesh(new THREE.BoxGeometry(4.6, 0.75, 4.2), plinthMat);
            minBase.position.set(7.6, 0.375, 17);
            minBase.castShadow = true;
            scene.add(minBase);

            const miniMinaret = new THREE.Mesh(new THREE.CylinderGeometry(0.42, 0.78, 5.4, 24), bukharaWallMat);
            miniMinaret.position.set(7.0, 3.45, 17);
            miniMinaret.castShadow = true;
            scene.add(miniMinaret);

            const minLantern = new THREE.Mesh(new THREE.CylinderGeometry(0.54, 0.54, 0.65, 16), tileMat);
            minLantern.position.set(7.0, 6.25, 17);
            scene.add(minLantern);

            const minDome = new THREE.Mesh(new THREE.SphereGeometry(0.54, 16, 12, 0, Math.PI * 2, 0, Math.PI * 0.5), goldMat);
            minDome.position.set(7.0, 6.55, 17);
            scene.add(minDome);

            const miniMadrasaDome = new THREE.Mesh(
                new THREE.SphereGeometry(1.15, 20, 16, 0, Math.PI * 2, 0, Math.PI * 0.65),
                new THREE.MeshStandardMaterial({ color: 0x0284c7, roughness: 0.22, metalness: 0.15 })
            );
            miniMadrasaDome.position.set(8.6, 1.9, 17);
            scene.add(miniMadrasaDome);
            addMuseumBarrier(7.6, 17, 5.2, 4.8);

            // Devorga osilgan tarixiy ma'lumot lavhalari ([E] tugmasi bilan ochiladi)
            mountWallPlaque(WALL_PLAQUES_DATA[0], -13.55, 2.3, 17, Math.PI / 2);
            mountWallPlaque(WALL_PLAQUES_DATA[1], 13.55, 2.3, 17, -Math.PI / 2);

            // ESHIK 1 (Z = +6): Buxoro Zali -> Ajdodlar Galereyasi
            createPartitionWithOutwardDoors(6, partitionWallMat, "Ajdodlar Galereyasi eshigi");

            // ---------------------------------------------------------
            // ZAL 2: AJDODLAR GALEREYASI (Z: +6 dan -32 gacha)
            // ---------------------------------------------------------
            // Har bir ajdodning devor portreti + ma'lumot lavhasi YONIDA qimirlamaydigan 3D muzey haykali
            mountWallPortraitWithStatue(ANCESTORS_DATA[0], -13.55, 2.35, -1.5, Math.PI / 2, -4.3);
            mountWallPortraitWithStatue(ANCESTORS_DATA[1], -13.55, 2.35, -9.5, Math.PI / 2, -12.3);
            mountWallPortraitWithStatue(ANCESTORS_DATA[2], -13.55, 2.35, -17.5, Math.PI / 2, -20.3);
            mountWallPortraitWithStatue(ANCESTORS_DATA[3], -13.55, 2.35, -25.5, Math.PI / 2, -28.3);

            mountWallPortraitWithStatue(ANCESTORS_DATA[4], 13.55, 2.35, -1.5, -Math.PI / 2, -4.3);
            mountWallPortraitWithStatue(ANCESTORS_DATA[5], 13.55, 2.35, -9.5, -Math.PI / 2, -12.3);
            mountWallPortraitWithStatue(ANCESTORS_DATA[6], 13.55, 2.35, -17.5, -Math.PI / 2, -20.3);
            mountWallPortraitWithStatue(ANCESTORS_DATA[7], 13.55, 2.35, -25.5, -Math.PI / 2, -28.3);

            // ESHIK 2 (Z = -32): Ajdodlar Galereyasi -> Xudoyorxon Saroyi Zali
            createPartitionWithOutwardDoors(-32, partitionWallMat, "Xudoyorxon Saroyi Zali eshigi");

            // ---------------------------------------------------------
            // ZAL 3: XUDOYORXON SAROYI MUZEYI ZALI (Z: -32 dan -58 gacha)
            // ---------------------------------------------------------
            [-7.4, 7.4].forEach(xPos => {
                const colBase = new THREE.Mesh(new THREE.BoxGeometry(1.6, 0.7, 1.6), plinthMat);
                colBase.position.set(xPos, 0.35, -45);
                scene.add(colBase);

                const col = new THREE.Mesh(new THREE.CylinderGeometry(0.58, 0.68, 7.2, 24), bukharaWallMat);
                col.position.set(xPos, 4.1, -45);
                col.castShadow = true;
                scene.add(col);

                const capital = new THREE.Mesh(new THREE.CylinderGeometry(0.88, 0.58, 0.65, 16), tileMat);
                capital.position.set(xPos, 7.85, -45);
                scene.add(capital);
            });

            // Devordagi Qo'qon Saroyi ma'lumot lavhalari
            mountWallPlaque(WALL_PLAQUES_DATA[2], -13.55, 2.3, -45, Math.PI / 2);
            mountWallPlaque(WALL_PLAQUES_DATA[3], 13.55, 2.3, -45, -Math.PI / 2);

            // ESHIK 3 (Z = -58): Xudoyorxon Saroyi -> Tashqi Tarixiy Maydon
            createPartitionWithOutwardDoors(-58, partitionWallMat, "Tashqi Tarixiy Maydon eshigi");

            // ---------------------------------------------------------
            // ZONA 4: TASHQI TARIXIY MAYDON (Z < -58) - REALISTIK MAYDON VA HOVUZ
            // ---------------------------------------------------------
            const outdoorGround = new THREE.Mesh(
                new THREE.PlaneGeometry(170, 95),
                new THREE.MeshStandardMaterial({ map: stonePlazaTex, roughness: 0.82 })
            );
            outdoorGround.rotation.x = -Math.PI / 2;
            outdoorGround.position.set(0, -0.02, -100);
            outdoorGround.receiveShadow = true;
            scene.add(outdoorGround);

            // Markaziy Firuza Hovuz (Reflecting Pool)
            const poolRim = new THREE.Mesh(new THREE.BoxGeometry(11, 0.45, 7), plinthMat);
            poolRim.position.set(0, 0.22, -70);
            poolRim.receiveShadow = true;
            scene.add(poolRim);

            fountainWater = new THREE.Mesh(
                new THREE.PlaneGeometry(10.1, 6.1),
                new THREE.MeshStandardMaterial({
                    color: 0x0284c7,
                    roughness: 0.12,
                    metalness: 0.55
                })
            );
            fountainWater.rotation.x = -Math.PI / 2;
            fountainWater.position.set(0, 0.46, -70);
            scene.add(fountainWater);

            // Ulug'vor Xudoyorxon Saroyi & Buxoro Majmuasi Fasad ko'rinishi
            const grandFacade = new THREE.Mesh(new THREE.BoxGeometry(32, 9.5, 8), kokandFacadeMat);
            grandFacade.position.set(0, 4.75, -88);
            grandFacade.castShadow = true;
            grandFacade.receiveShadow = true;
            scene.add(grandFacade);

            const tilePanelL = new THREE.Mesh(new THREE.BoxGeometry(10, 7.5, 0.3), tileMat);
            tilePanelL.position.set(-9.5, 4.5, -83.9);
            const tilePanelR = tilePanelL.clone();
            tilePanelR.position.x = 9.5;
            scene.add(tilePanelL, tilePanelR);

            // Bosh Peshtoq va Guldasta Minoralar
            const grandPishtoq = new THREE.Mesh(new THREE.BoxGeometry(8.6, 13.5, 9.2), bukharaWallMat);
            grandPishtoq.position.set(0, 6.75, -87.5);
            grandPishtoq.castShadow = true;
            scene.add(grandPishtoq);

            const pishtoqTile = new THREE.Mesh(new THREE.BoxGeometry(7.6, 12.2, 0.3), tileMat);
            pishtoqTile.position.set(0, 6.6, -82.8);
            scene.add(pishtoqTile);

            [-4.5, 4.5].forEach(gx => {
                const guldasta = new THREE.Mesh(new THREE.CylinderGeometry(0.65, 0.85, 14.5, 20), tileMat);
                guldasta.position.set(gx, 7.25, -83);
                guldasta.castShadow = true;
                scene.add(guldasta);
                const gDome = new THREE.Mesh(new THREE.SphereGeometry(0.75, 16, 12), goldMat);
                gDome.position.set(gx, 14.7, -83);
                scene.add(gDome);
            });

            // Chap tomonda ulkan Minorai Kalon
            const tallMinaret = new THREE.Mesh(new THREE.CylinderGeometry(1.4, 2.4, 25, 28), bukharaWallMat);
            tallMinaret.position.set(-20, 12.5, -84);
            tallMinaret.castShadow = true;
            scene.add(tallMinaret);

            const tallLantern = new THREE.Mesh(new THREE.CylinderGeometry(1.75, 1.75, 2.2, 20), tileMat);
            tallLantern.position.set(-20, 25.8, -84);
            scene.add(tallLantern);

            // O'ng tomonda Moviy Gumbazli Madrasa
            const madrasaBody = new THREE.Mesh(new THREE.BoxGeometry(9, 7.5, 9), bukharaWallMat);
            madrasaBody.position.set(20, 3.75, -84);
            madrasaBody.castShadow = true;
            scene.add(madrasaBody);

            const blueDome = new THREE.Mesh(
                new THREE.SphereGeometry(3.8, 28, 20, 0, Math.PI * 2, 0, Math.PI * 0.68),
                new THREE.MeshStandardMaterial({ color: 0x0284c7, roughness: 0.2, metalness: 0.15 })
            );
            blueDome.position.set(20, 7.5, -84);
            blueDome.castShadow = true;
            scene.add(blueDome);

            const domeSpire = new THREE.Mesh(new THREE.CylinderGeometry(0.08, 0.18, 1.6, 12), goldMat);
            domeSpire.position.set(20, 11.8, -84);
            scene.add(domeSpire);

            // Tashqi Maydondagi Yashil Chinor Daraxtlari
            const trunkMat = new THREE.MeshStandardMaterial({ color: 0x4a321f, roughness: 0.9 });
            const leafMat1 = new THREE.MeshStandardMaterial({ color: 0x2d6a4f, roughness: 0.75 });
            const leafMat2 = new THREE.MeshStandardMaterial({ color: 0x40916c, roughness: 0.72 });

            [[-15, -67], [15, -67], [-25, -75], [25, -75]].forEach(([tx, tz]) => {
                const treeGroup = new THREE.Group();
                treeGroup.position.set(tx, 0, tz);
                const trunk = new THREE.Mesh(new THREE.CylinderGeometry(0.32, 0.55, 3.8, 12), trunkMat);
                trunk.position.y = 1.9;
                trunk.castShadow = true;
                treeGroup.add(trunk);

                const crown = new THREE.Group();
                crown.position.y = 4.6;
                const c1 = new THREE.Mesh(new THREE.DodecahedronGeometry(2.1, 1), leafMat1);
                c1.castShadow = true;
                const c2 = new THREE.Mesh(new THREE.DodecahedronGeometry(1.6, 1), leafMat2);
                c2.position.set(1.1, 0.7, 0.5);
                const c3 = new THREE.Mesh(new THREE.DodecahedronGeometry(1.5, 1), leafMat2);
                c3.position.set(-1.0, 0.5, -0.6);
                crown.add(c1, c2, c3);
                treeGroup.add(crown);
                treeCrowns.push(crown);
                scene.add(treeGroup);
            });

            // Shaffof Shisha Muzey Tomi (tabiiy quyosh nuri o'tadi)
            const roof = new THREE.Mesh(
                new THREE.PlaneGeometry(28.8, 86),
                new THREE.MeshStandardMaterial({
                    color: 0xe0f2fe,
                    transparent: true,
                    opacity: 0.24,
                    roughness: 0.1,
                    side: THREE.DoubleSide
                })
            );
            roof.rotation.x = Math.PI / 2;
            roof.position.set(0, 8.52, -15);
            scene.add(roof);
        }

        // Quyosh nurida suzib yuruvchi mayin oltin chang zarralari
        function createDustMotes() {
            const count = 240;
            const positions = new Float32Array(count * 3);
            for (let i = 0; i < count; i++) {
                positions[i * 3] = (Math.random() - 0.5) * 26;
                positions[i * 3 + 1] = 0.6 + Math.random() * 7.2;
                positions[i * 3 + 2] = 26 - Math.random() * 82;
            }
            const geo = new THREE.BufferGeometry();
            geo.setAttribute('position', new THREE.BufferAttribute(positions, 3));
            const mat = new THREE.PointsMaterial({
                color: 0xfef08a,
                size: 0.08,
                transparent: true,
                opacity: 0.45
            });
            dustParticles = new THREE.Points(geo, mat);
            scene.add(dustParticles);
        }

        // Devorga o'rtacha o'lchamda ajdodlar rasmini va ustidagi muzey projektorini ilish
        function mountWallPortrait(ancestor, x, y, z, rotY) {
            const group = new THREE.Group();
            group.position.set(x, y, z);
            group.rotation.y = rotY;

            const frameW = 2.15;
            const frameH = 2.6;
            const goldMat = new THREE.MeshStandardMaterial({ color: 0xf59e0b, roughness: 0.25, metalness: 0.78 });
            const darkFrameMat = new THREE.MeshStandardMaterial({ color: 0x3b210e, roughness: 0.5 });

            // Tashqi o'ymakor yog'och + ichki oltin ramka
            const outerFrame = new THREE.Mesh(new THREE.BoxGeometry(frameW + 0.16, frameH + 0.16, 0.1), darkFrameMat);
            outerFrame.castShadow = true;
            group.add(outerFrame);

            const frame = new THREE.Mesh(new THREE.BoxGeometry(frameW, frameH, 0.14), goldMat);
            group.add(frame);

            const tex = new THREE.CanvasTexture(drawAncestorPortraitCanvas(ancestor));
            const art = new THREE.Mesh(
                new THREE.PlaneGeometry(frameW - 0.24, frameH - 0.24),
                new THREE.MeshStandardMaterial({ map: tex, roughness: 0.35 })
            );
            art.position.z = 0.08;
            group.add(art);

            // Rasm tepasidagi kichik muzey yoritgich lampasi
            const lampArm = new THREE.Mesh(new THREE.BoxGeometry(0.08, 0.08, 0.45), goldMat);
            lampArm.position.set(0, frameH / 2 + 0.18, 0.22);
            const lampShade = new THREE.Mesh(new THREE.CylinderGeometry(0.08, 0.12, 0.42, 12), goldMat);
            lampShade.rotation.z = Math.PI / 2;
            lampShade.position.set(0, frameH / 2 + 0.15, 0.42);
            group.add(lampArm, lampShade);

            scene.add(group);

            wallExhibits.push({
                pos: new THREE.Vector3(x, 0, z),
                type: 'portrait',
                title: `${ancestor.name} (${ancestor.years})`,
                data: ancestor
            });
        }

        // Poydevordagi jez (latun) lavha teksturasi
        function createStatueBrassPlaqueTexture(ancestor) {
            const canvas = document.createElement('canvas');
            canvas.width = 360;
            canvas.height = 110;
            const ctx = canvas.getContext('2d');

            const grad = ctx.createLinearGradient(0, 0, 360, 110);
            grad.addColorStop(0, '#78350f');
            grad.addColorStop(0.5, '#b45309');
            grad.addColorStop(1, '#78350f');
            ctx.fillStyle = grad;
            ctx.fillRect(0, 0, 360, 110);

            ctx.strokeStyle = '#fde047';
            ctx.lineWidth = 4;
            ctx.strokeRect(6, 6, 348, 98);

            ctx.fillStyle = '#fef08a';
            ctx.font = 'bold 20px Cinzel, Georgia, serif';
            ctx.textAlign = 'center';
            ctx.fillText(ancestor.name.toUpperCase(), 180, 42);

            ctx.fillStyle = '#ffffff';
            ctx.font = 'bold 14px Inter, sans-serif';
            ctx.fillText(ancestor.years, 180, 68);

            ctx.fillStyle = '#bae6fd';
            ctx.font = '12px Inter, sans-serif';
            ctx.fillText("[E] Haykal va alloma haqida ma'lumot", 180, 91);

            const tex = new THREE.CanvasTexture(canvas);
            tex.anisotropy = 4;
            return tex;
        }

        // Mutlaqo qimirlamaydigan (statik) realistik 3D muzey haykalini yaratish va portret yoniga qo'yish
        function mountWallPortraitWithStatue(ancestor, wallX, wallY, portraitZ, rotY, statueZ) {
            // 1. Devordagi o'rtacha o'lchamdagi portret va ma'lumot lavhasi
            mountWallPortrait(ancestor, wallX, wallY, portraitZ, rotY);

            // 2. Portret yonidagi poydevor va mutlaqo statik 3D haykal
            const isLeftWall = wallX < 0;
            const statueX = isLeftWall ? wallX + 1.55 : wallX - 1.55;

            const monumentGroup = new THREE.Group();
            monumentGroup.position.set(statueX, 0, statueZ);
            monumentGroup.rotation.y = rotY; // Zal markaziga (tomoshabinga) qarab turadi
            monumentGroup.matrixAutoUpdate = true;

            // Poydevor materiallari (qora-kulrang jilolangan granit va oltin hoshiya)
            const graniteMat = new THREE.MeshStandardMaterial({
                color: 0x1e293b,
                roughness: 0.25,
                metalness: 0.2
            });
            const marbleTrimMat = new THREE.MeshStandardMaterial({
                color: 0xe2e8f0,
                roughness: 0.3,
                metalness: 0.1
            });
            const goldTrimMat = new THREE.MeshStandardMaterial({
                color: 0xf59e0b,
                roughness: 0.28,
                metalness: 0.8
            });

            // Haykal materiallari (antik bronza va oltin-patina qoplamasi)
            const bronzeBodyMat = new THREE.MeshStandardMaterial({
                color: 0x6b4c2a,
                roughness: 0.36,
                metalness: 0.72
            });
            const bronzeRobeMat = new THREE.MeshStandardMaterial({
                color: 0x52381d,
                roughness: 0.44,
                metalness: 0.65
            });
            const bronzeHighlightMat = new THREE.MeshStandardMaterial({
                color: 0xb8863b,
                roughness: 0.3,
                metalness: 0.82
            });
            const ivoryTurbanMat = new THREE.MeshStandardMaterial({
                color: 0xd6c7b2,
                roughness: 0.45,
                metalness: 0.15
            });

            // Ikki pog'onali marmar-granit poydevor (Pedestal)
            const baseStep = new THREE.Mesh(new THREE.BoxGeometry(1.48, 0.18, 1.48), graniteMat);
            baseStep.position.y = 0.09;
            baseStep.castShadow = true;
            baseStep.receiveShadow = true;
            monumentGroup.add(baseStep);

            const pedestalBody = new THREE.Mesh(new THREE.BoxGeometry(1.18, 0.84, 1.18), graniteMat);
            pedestalBody.position.y = 0.60;
            pedestalBody.castShadow = true;
            pedestalBody.receiveShadow = true;
            monumentGroup.add(pedestalBody);

            const pedestalCap = new THREE.Mesh(new THREE.BoxGeometry(1.30, 0.12, 1.30), marbleTrimMat);
            pedestalCap.position.y = 1.08;
            pedestalCap.castShadow = true;
            monumentGroup.add(pedestalCap);

            const goldBand = new THREE.Mesh(new THREE.BoxGeometry(1.22, 0.04, 1.22), goldTrimMat);
            goldBand.position.y = 1.00;
            monumentGroup.add(goldBand);

            // Poydevor old qismidagi jez (latun) ma'lumot lavhasi
            const plaqueMesh = new THREE.Mesh(
                new THREE.PlaneGeometry(0.96, 0.30),
                new THREE.MeshStandardMaterial({
                    map: createStatueBrassPlaqueTexture(ancestor),
                    roughness: 0.3,
                    metalness: 0.5
                })
            );
            plaqueMesh.position.set(0, 0.62, 0.60);
            monumentGroup.add(plaqueMesh);

            // Statik 3D Haykal guruhi (hech qachon qimirlamaydi!)
            const statue = new THREE.Group();
            statue.position.y = 1.14;

            // Haykal tagligi (plinth)
            const plinth = new THREE.Mesh(new THREE.CylinderGeometry(0.46, 0.50, 0.08, 24), bronzeHighlightMat);
            plinth.position.y = 0.04;
            plinth.castShadow = true;
            statue.add(plinth);

            // Oyoqlar va etiklar (barqaror, sal oldinga qadam tashlagan haykal holati)
            const leftLegMesh = new THREE.Mesh(new THREE.CylinderGeometry(0.10, 0.085, 0.82, 14), bronzeBodyMat);
            leftLegMesh.position.set(-0.14, 0.46, 0.04);
            leftLegMesh.castShadow = true;
            statue.add(leftLegMesh);

            const rightLegMesh = new THREE.Mesh(new THREE.CylinderGeometry(0.10, 0.085, 0.82, 14), bronzeBodyMat);
            rightLegMesh.position.set(0.14, 0.46, -0.03);
            rightLegMesh.castShadow = true;
            statue.add(rightLegMesh);

            // Uzun shohona yoki olimona chopon (burmalari bilan)
            const robeLower = new THREE.Mesh(new THREE.CylinderGeometry(0.27, 0.42, 0.98, 22), bronzeRobeMat);
            robeLower.scale.set(1.12, 1, 0.78);
            robeLower.position.set(0, 0.62, 0);
            robeLower.castShadow = true;
            statue.add(robeLower);

            // Old ochiq chopon qanotlari (drapery folds)
            [-0.17, 0.17].forEach(fx => {
                const fold = new THREE.Mesh(new THREE.BoxGeometry(0.08, 0.96, 0.08), bronzeHighlightMat);
                fold.position.set(fx, 0.64, 0.24);
                fold.rotation.z = fx < 0 ? 0.05 : -0.05;
                statue.add(fold);
            });

            // Ko'krak va yelka qismi
            const chest = new THREE.Mesh(new THREE.CylinderGeometry(0.26, 0.30, 0.68, 20), bronzeRobeMat);
            chest.scale.set(1.18, 1, 0.72);
            chest.position.set(0, 1.32, 0);
            chest.castShadow = true;
            statue.add(chest);

            // Yelkalar (anatomik yumaloqlik)
            [-0.31, 0.31].forEach(sx => {
                const shoulder = new THREE.Mesh(new THREE.SphereGeometry(0.125, 14, 14), bronzeRobeMat);
                shoulder.position.set(sx, 1.56, 0);
                statue.add(shoulder);
            });

            // Belbog' (kamar)
            const belt = new THREE.Mesh(new THREE.CylinderGeometry(0.285, 0.295, 0.11, 20), bronzeHighlightMat);
            belt.scale.set(1.14, 1, 0.75);
            belt.position.set(0, 1.04, 0);
            statue.add(belt);

            // Bo'yin va Bosh (anatomik haykal portreti)
            const neck = new THREE.Mesh(new THREE.CylinderGeometry(0.085, 0.10, 0.14, 14), bronzeBodyMat);
            neck.position.set(0, 1.70, 0.01);
            statue.add(neck);

            const head = new THREE.Mesh(new THREE.SphereGeometry(0.21, 24, 24), bronzeBodyMat);
            head.scale.set(0.92, 1.08, 0.96);
            head.position.set(0, 1.89, 0.02);
            head.castShadow = true;
            statue.add(head);

            // Burun va qosh relyefi
            const nose = new THREE.Mesh(new THREE.ConeGeometry(0.028, 0.08, 8), bronzeHighlightMat);
            nose.rotation.x = Math.PI * 0.42;
            nose.position.set(0, 1.88, 0.22);
            statue.add(nose);

            // Soqol (ajdodga mos)
            if (ancestor.beard) {
                const beardGeo = ancestor.beard === 'short'
                    ? new THREE.SphereGeometry(0.15, 16, 14, 0, Math.PI * 2, Math.PI * 0.45, Math.PI * 0.55)
                    : new THREE.ConeGeometry(0.16, 0.26, 16);
                const beardMesh = new THREE.Mesh(beardGeo, bronzeHighlightMat);
                if (ancestor.beard === 'short') {
                    beardMesh.position.set(0, 1.82, 0.08);
                } else {
                    beardMesh.rotation.x = Math.PI;
                    beardMesh.position.set(0, 1.72, 0.11);
                }
                statue.add(beardMesh);
            }

            // Bosh kiyimi: Salla, Toj yoki Jangovar Dubulg'a
            if (ancestor.turban) {
                const turbanBase = new THREE.Mesh(new THREE.TorusGeometry(0.17, 0.075, 12, 24), ivoryTurbanMat);
                turbanBase.rotation.x = Math.PI / 2;
                turbanBase.position.set(0, 2.04, 0.01);
                const turbanTop = new THREE.Mesh(new THREE.SphereGeometry(0.19, 18, 14), ivoryTurbanMat);
                turbanTop.scale.set(1, 0.75, 1);
                turbanTop.position.set(0, 2.08, 0.01);
                statue.add(turbanBase, turbanTop);
            } else if (ancestor.crown) {
                const crownBand = new THREE.Mesh(new THREE.CylinderGeometry(0.19, 0.18, 0.12, 20), bronzeHighlightMat);
                crownBand.position.set(0, 2.06, 0.02);
                const crownDome = new THREE.Mesh(new THREE.SphereGeometry(0.175, 16, 12, 0, Math.PI * 2, 0, Math.PI * 0.5), bronzeRobeMat);
                crownDome.position.set(0, 2.11, 0.02);
                const crownSpire = new THREE.Mesh(new THREE.ConeGeometry(0.03, 0.12, 10), bronzeHighlightMat);
                crownSpire.position.set(0, 2.30, 0.02);
                statue.add(crownBand, crownDome, crownSpire);
            } else if (ancestor.helmet) {
                const helmet = new THREE.Mesh(new THREE.SphereGeometry(0.22, 20, 16, 0, Math.PI * 2, 0, Math.PI * 0.62), bronzeHighlightMat);
                helmet.position.set(0, 1.93, 0.01);
                const spike = new THREE.Mesh(new THREE.ConeGeometry(0.025, 0.14, 10), bronzeHighlightMat);
                spike.position.set(0, 2.19, 0.01);
                statue.add(helmet, spike);
            }

            // Qo'llar va har bir ajdodning o'ziga xos tarixiy ramziy buyumi (qimirlamaydigan haykal pozasi)
            const leftArm = new THREE.Mesh(new THREE.CylinderGeometry(0.078, 0.068, 0.66, 12), bronzeRobeMat);
            const rightArm = new THREE.Mesh(new THREE.CylinderGeometry(0.078, 0.068, 0.66, 12), bronzeRobeMat);

            if (ancestor.id === 'amir_temur' || ancestor.id === 'jaloliddin') {
                // Qilich tutgan sarkarda haykali
                rightArm.position.set(0.36, 1.28, 0.08);
                rightArm.rotation.x = -0.35;
                leftArm.position.set(-0.36, 1.30, 0.06);
                leftArm.rotation.x = -0.2;

                // Qilich dastasi va tig'i (yerga tayangan tantanavor poza)
                const hilt = new THREE.Mesh(new THREE.CylinderGeometry(0.025, 0.025, 0.24, 10), bronzeHighlightMat);
                hilt.position.set(0.36, 1.02, 0.24);
                const crossguard = new THREE.Mesh(new THREE.BoxGeometry(0.24, 0.035, 0.045), bronzeHighlightMat);
                crossguard.position.set(0.36, 0.92, 0.24);
                const blade = new THREE.Mesh(new THREE.BoxGeometry(0.055, 0.88, 0.016), bronzeHighlightMat);
                blade.position.set(0.36, 0.48, 0.24);
                statue.add(hilt, crossguard, blade);

                if (ancestor.id === 'jaloliddin') {
                    // Dumaloq qalqon
                    const shield = new THREE.Mesh(new THREE.CylinderGeometry(0.32, 0.32, 0.04, 24), bronzeHighlightMat);
                    shield.rotation.x = Math.PI / 2;
                    shield.rotation.y = 0.35;
                    shield.position.set(-0.42, 1.05, 0.16);
                    statue.add(shield);
                }
            } else if (ancestor.id === 'mirzo_ulugbek') {
                // Qo'lida astronomik usturlob (astrolab) tutgan olim-hukmdor
                rightArm.position.set(0.34, 1.32, 0.14);
                rightArm.rotation.x = -0.65;
                leftArm.position.set(-0.34, 1.32, 0.12);
                leftArm.rotation.x = -0.45;

                const astrolabeRing = new THREE.Mesh(new THREE.TorusGeometry(0.16, 0.022, 10, 24), bronzeHighlightMat);
                astrolabeRing.position.set(0.24, 1.24, 0.38);
                const astrolabeBar = new THREE.Mesh(new THREE.BoxGeometry(0.30, 0.02, 0.02), bronzeHighlightMat);
                astrolabeBar.rotation.z = 0.6;
                astrolabeBar.position.set(0.24, 1.24, 0.38);
                statue.add(astrolabeRing, astrolabeBar);
            } else if (ancestor.id === 'alisher_navoiy' || ancestor.id === 'ibn_sino' || ancestor.id === 'bobur') {
                // Qo'lida kitob / devon tutgan mutafakkir haykali
                leftArm.position.set(-0.32, 1.32, 0.15);
                leftArm.rotation.x = -0.65;
                leftArm.rotation.z = -0.2;
                rightArm.position.set(0.34, 1.26, 0.06);
                rightArm.rotation.x = -0.22;

                const book = new THREE.Mesh(new THREE.BoxGeometry(0.28, 0.34, 0.07), bronzeHighlightMat);
                book.rotation.set(-0.45, 0.25, 0.15);
                book.position.set(-0.18, 1.22, 0.34);
                statue.add(book);
            } else {
                // Qo'lida qo'lyozma o'rami (scroll) yoki shohona aso tutgan haykal
                rightArm.position.set(0.34, 1.32, 0.14);
                rightArm.rotation.x = -0.55;
                leftArm.position.set(-0.35, 1.26, 0.04);

                const scroll = new THREE.Mesh(new THREE.CylinderGeometry(0.038, 0.038, 0.36, 14), ivoryTurbanMat);
                scroll.rotation.z = Math.PI / 3;
                scroll.rotation.x = 0.4;
                scroll.position.set(0.24, 1.22, 0.34);
                statue.add(scroll);
            }

            leftArm.castShadow = true;
            rightArm.castShadow = true;
            statue.add(leftArm, rightArm);

            // Haykalga yo'naltirilgan muzey projektor chirog'i
            const spotTarget = new THREE.Object3D();
            spotTarget.position.set(statueX, 2.2, statueZ);
            scene.add(spotTarget);

            const statueLight = new THREE.PointLight(0xffedd5, 0.45, 6.5, 1.8);
            statueLight.position.set(statueX + (isLeftWall ? 0.9 : -0.9), 4.6, statueZ);
            scene.add(statueLight);

            monumentGroup.add(statue);
            scene.add(monumentGroup);

            // Haykal poydevori uchun to'qnashuv (collision) chegarasi
            wallColliders.push({
                minX: statueX - 0.85,
                maxX: statueX + 0.85,
                minZ: statueZ - 0.85,
                maxZ: statueZ + 0.85
            });

            // Haykal yoniga kelganda ham [E] tugmasi orqali ma'lumot ochish
            wallExhibits.push({
                pos: new THREE.Vector3(statueX, 0, statueZ),
                type: 'portrait',
                title: `${ancestor.name} haykali (${ancestor.years})`,
                data: ancestor
            });
        }

        // Devorga tarixiy ma'lumot lavhasini ilish
        function mountWallPlaque(plaque, x, y, z, rotY) {
            const group = new THREE.Group();
            group.position.set(x, y, z);
            group.rotation.y = rotY;

            const w = 3.1;
            const h = 2.1;
            const goldMat = new THREE.MeshStandardMaterial({ color: 0xfacc15, roughness: 0.3, metalness: 0.6 });

            const frame = new THREE.Mesh(new THREE.BoxGeometry(w, h, 0.12), goldMat);
            group.add(frame);

            const tex = new THREE.CanvasTexture(drawWallPlaqueCanvas(plaque));
            const board = new THREE.Mesh(
                new THREE.PlaneGeometry(w - 0.2, h - 0.2),
                new THREE.MeshStandardMaterial({ map: tex, roughness: 0.45 })
            );
            board.position.z = 0.07;
            group.add(board);

            scene.add(group);

            wallExhibits.push({
                pos: new THREE.Vector3(x, 0, z),
                type: 'plaque',
                title: plaque.title,
                data: plaque
            });
        }

        // ==========================================
        // 7. HARAKATLANISH, ESHIKLAR VA [E] TUGMASI
        // ==========================================
        function handleKeyDown(e) {
            // Do not hijack typing inside Auth Modal inputs
            if (!document.getElementById('auth-modal').classList.contains('hidden')) return;

            const code = e.code;
            if (code === 'KeyW' || code === 'ArrowUp') keys.forward = true;
            if (code === 'KeyS' || code === 'ArrowDown') keys.backward = true;
            if (code === 'KeyA' || code === 'ArrowLeft') keys.left = true;
            if (code === 'KeyD' || code === 'ArrowRight') keys.right = true;
            if (code === 'ShiftLeft' || code === 'ShiftRight') keys.shift = true;

            // [E] Key opens or closes nearby wall information
            if (code === 'KeyE') {
                const detailModal = document.getElementById('detail-modal');
                if (!detailModal.classList.contains('hidden')) {
                    closeDetailModal();
                } else if (nearestExhibit) {
                    triggerWallInteraction();
                }
            }

            if (code === 'Escape') {
                closeDetailModal();
                closeQuizModal();
            }
        }

        function handleKeyUp(e) {
            const code = e.code;
            if (code === 'KeyW' || code === 'ArrowUp') keys.forward = false;
            if (code === 'KeyS' || code === 'ArrowDown') keys.backward = false;
            if (code === 'KeyA' || code === 'ArrowLeft') keys.left = false;
            if (code === 'KeyD' || code === 'ArrowRight') keys.right = false;
            if (code === 'ShiftLeft' || code === 'ShiftRight') keys.shift = false;
        }

        function setVirtualKey(dir, state) {
            keys[dir] = state;
        }

        function updatePlayerMovement(dt) {
            // Pause movement if modal is open
            if (!document.getElementById('auth-modal').classList.contains('hidden') ||
                !document.getElementById('detail-modal').classList.contains('hidden')) {
                return;
            }

            const speed = (keys.shift ? 11.5 : 6.8) * dt;
            let moveX = 0;
            let moveZ = 0;

            // Camera-relative horizontal movement
            const camForward = new THREE.Vector3();
            camera.getWorldDirection(camForward);
            camForward.y = 0;
            camForward.normalize();

            const camRight = new THREE.Vector3();
            camRight.crossVectors(camForward, new THREE.Vector3(0, 1, 0)).normalize();

            if (keys.forward) {
                moveX += camForward.x;
                moveZ += camForward.z;
            }
            if (keys.backward) {
                moveX -= camForward.x;
                moveZ -= camForward.z;
            }
            if (keys.left) {
                moveX -= camRight.x;
                moveZ -= camRight.z;
            }
            if (keys.right) {
                moveX += camRight.x;
                moveZ += camRight.z;
            }

            const isMoving = (moveX !== 0 || moveZ !== 0);

            if (isMoving) {
                const len = Math.hypot(moveX, moveZ);
                moveX = (moveX / len) * speed;
                moveZ = (moveZ / len) * speed;

                // Smoothly turn character toward movement direction
                const targetAngle = Math.atan2(moveX, moveZ);
                let diff = targetAngle - playerRotY;
                while (diff < -Math.PI) diff += Math.PI * 2;
                while (diff > Math.PI) diff -= Math.PI * 2;
                playerRotY += diff * Math.min(1, dt * 12);
                playerGroup.rotation.y = playerRotY;

                // Collision check X & Z separately for smooth wall sliding
                const nextX = playerPos.x + moveX;
                const nextZ = playerPos.z + moveZ;

                if (!checkWallCollision(nextX, playerPos.z)) {
                    playerPos.x = nextX;
                }
                if (!checkWallCollision(playerPos.x, nextZ)) {
                    playerPos.z = nextZ;
                }

                // World bounds clamp
                playerPos.x = Math.max(-28, Math.min(28, playerPos.x));
                playerPos.z = Math.max(-80, Math.min(26.5, playerPos.z));

                playerGroup.position.copy(playerPos);

                // Animate walking limbs
                walkCycle += dt * (keys.shift ? 15 : 10);
                leftLeg.rotation.x = Math.sin(walkCycle) * 0.65;
                rightLeg.rotation.x = -Math.sin(walkCycle) * 0.65;
                leftArm.rotation.x = -Math.sin(walkCycle) * 0.5;
                rightArm.rotation.x = Math.sin(walkCycle) * 0.5;
            } else {
                // Idle pose
                leftLeg.rotation.x *= 0.8;
                rightLeg.rotation.x *= 0.8;
                leftArm.rotation.x *= 0.8;
                rightArm.rotation.x *= 0.8;
            }

            // Update Camera to follow Player
            updateFollowCamera(moveX, moveZ);

            // Update Current Hall HUD Badge
            updateCurrentZoneHUD();
        }

        function checkWallCollision(x, z) {
            const radius = 0.55;
            for (let i = 0; i < wallColliders.length; i++) {
                const w = wallColliders[i];
                if (x + radius > w.minX && x - radius < w.maxX &&
                    z + radius > w.minZ && z - radius < w.maxZ) {
                    return true;
                }
            }
            return false;
        }

        function updateFollowCamera(dx, dz) {
            if (isFirstPerson) {
                camera.position.set(playerPos.x, 1.95, playerPos.z);
                const lookX = playerPos.x + Math.sin(playerRotY) * 5;
                const lookZ = playerPos.z + Math.cos(playerRotY) * 5;
                controls.target.set(lookX, 1.9, lookZ);
            } else {
                // Shift camera and orbit target by player delta so user keeps their orbit angle
                camera.position.x += dx;
                camera.position.z += dz;
                controls.target.set(playerPos.x, 1.85, playerPos.z);
            }
            controls.update();
        }

        function toggleCameraMode() {
            isFirstPerson = !isFirstPerson;
            const btn = document.getElementById('btn-cam-mode');
            if (isFirstPerson) {
                btn.textContent = "👁️ 1-shaxs ko'rinishi";
                playerGroup.visible = false;
            } else {
                btn.textContent = "🎥 3-shaxs ko'rinishi";
                playerGroup.visible = true;
                camera.position.set(playerPos.x, 5.2, playerPos.z + 7.5);
            }
        }

        // ==========================================
        // 8. ODAM YAQINLASHGANDA TASHQARIGA OCHILADIGAN ESHIKLAR
        // ==========================================
        let doorToastTimeout = null;

        function updateDoors(dt) {
            doorsList.forEach(door => {
                const distZ = playerPos.z - door.z;
                const distX = Math.abs(playerPos.x - door.x);
                const isNear = Math.abs(distZ) < 4.2 && distX < 3.5;

                if (isNear) {
                    // Swing OUTWARD away from the approaching player!
                    // If player approaches from South (distZ > 0), doors swing North (-Z, away from player).
                    // If player approaches from North (distZ < 0), doors swing South (+Z, away from player).
                    const outwardDir = distZ >= 0 ? 1 : -1;
                    door.targetAngle = outwardDir * (Math.PI * 0.54);

                    if (!door.wasOpen) {
                        door.wasOpen = true;
                        showDoorToast(`🚪 ${door.label} tashqariga ochildi`);
                    }
                } else {
                    door.targetAngle = 0;
                    door.wasOpen = false;
                }

                // Smooth spring interpolation
                door.currentAngle += (door.targetAngle - door.currentAngle) * Math.min(1, dt * 6.5);
                door.leftPivot.rotation.y = door.currentAngle;
                door.rightPivot.rotation.y = -door.currentAngle;
            });
        }

        function showDoorToast(msg) {
            const toast = document.getElementById('door-toast');
            toast.textContent = msg;
            toast.classList.remove('hidden');
            clearTimeout(doorToastTimeout);
            doorToastTimeout = setTimeout(() => {
                toast.classList.add('hidden');
            }, 2200);
        }

        // ==========================================
        // 9. DEVORDAGI MA'LUMOTLARNI [E] BILAN OCHISH
        // ==========================================
        function updateWallProximity() {
            let closest = null;
            let minDist = 4.3; // Interaction radius in meters

            for (let i = 0; i < wallExhibits.length; i++) {
                const ex = wallExhibits[i];
                const d = Math.hypot(playerPos.x - ex.pos.x, playerPos.z - ex.pos.z);
                if (d < minDist) {
                    minDist = d;
                    closest = ex;
                }
            }

            nearestExhibit = closest;
            const promptEl = document.getElementById('interact-prompt');
            const titleEl = document.getElementById('interact-prompt-title');

            if (nearestExhibit && document.getElementById('detail-modal').classList.contains('hidden')) {
                titleEl.textContent = `${nearestExhibit.title} — [E] bosing`;
                promptEl.classList.remove('hidden');
            } else {
                promptEl.classList.add('hidden');
            }
        }

        function triggerWallInteraction() {
            if (!nearestExhibit) return;

            if (nearestExhibit.type === 'portrait') {
                const a = nearestExhibit.data;
                openDetailModal({
                    category: `Buyuk Ajdodimiz • ${a.role}`,
                    title: a.name,
                    period: `Yashagan yillari: ${a.years}`,
                    location: a.location,
                    body: a.bio,
                    fact: a.fact,
                    ancestor: a
                });
            } else if (nearestExhibit.type === 'plaque') {
                const p = nearestExhibit.data;
                openDetailModal({
                    category: 'Devordagi Tarixiy Lavha',
                    title: p.title,
                    period: p.period,
                    location: p.location,
                    body: p.body,
                    fact: p.fact,
                    ancestor: null
                });
            }
        }

        function openDetailModal({ category, title, period, location, body, fact, ancestor }) {
            document.getElementById('interact-prompt').classList.add('hidden');
            document.getElementById('modal-category').textContent = category;
            document.getElementById('modal-title').textContent = title;
            document.getElementById('modal-period').textContent = period;
            document.getElementById('modal-location').textContent = location;
            document.getElementById('modal-body').textContent = body;
            document.getElementById('modal-fact').textContent = fact;

            const preview = document.getElementById('modal-portrait-preview');
            if (ancestor) {
                preview.classList.remove('hidden');
                drawAncestorPortraitCanvas(ancestor, document.getElementById('modal-portrait-canvas'));
            } else {
                preview.classList.add('hidden');
            }

            document.getElementById('detail-modal').classList.remove('hidden');
        }

        function closeDetailModal() {
            document.getElementById('detail-modal').classList.add('hidden');
        }

        // ==========================================
        // 10. ZONALARNI ANIQLASH VA MINI-XARITA
        // ==========================================
        function updateCurrentZoneHUD() {
            const label = document.getElementById('current-room-label');
            let activeIdx = 1;

            if (playerPos.z > 6) {
                label.textContent = "1-Zal: Buxoro Qasrlari Zali";
                activeIdx = 1;
            } else if (playerPos.z > -32) {
                label.textContent = "2-Zal: Buyuk Ajdodlar Galereyasi";
                activeIdx = 2;
            } else if (playerPos.z > -58) {
                label.textContent = "3-Zal: Qo'qon — Xudoyorxon Saroyi Zali";
                activeIdx = 3;
            } else {
                label.textContent = "4-Zona: Tashqi Tarixiy Maydon (3D Obidalar)";
                activeIdx = 4;
            }

            [1, 2, 3, 4].forEach(idx => {
                const btn = document.getElementById(`nav-hall-${idx}`);
                if (idx === activeIdx) btn.classList.add('active-tab');
                else btn.classList.remove('active-tab');
            });
        }

        function teleportToZone(zone) {
            if (zone === 'bukhara') playerPos.set(0, 0, 21);
            else if (zone === 'gallery') playerPos.set(0, 0, -4);
            else if (zone === 'kokand') playerPos.set(0, 0, -40);
            else if (zone === 'courtyard') playerPos.set(0, 0, -64);

            playerGroup.position.copy(playerPos);
            camera.position.set(playerPos.x, 5.2, playerPos.z + 7.5);
            controls.target.set(playerPos.x, 1.85, playerPos.z);
        }

        function drawMiniMap() {
            const canvas = document.getElementById('minimap-canvas');
            const ctx = canvas.getContext('2d');
            ctx.clearRect(0, 0, 130, 170);

            // Map Z from +28 (bottom y=160) to -85 (top y=10)
            const mapX = (wx) => 65 + (wx / 30) * 50;
            const mapY = (wz) => 10 + ((wz + 85) / 115) * 150;

            // Zones background
            ctx.fillStyle = 'rgba(180, 130, 70, 0.25)'; // Hall 1 Bukhara
            ctx.fillRect(mapX(-14), mapY(6), 46, mapY(28) - mapY(6));

            ctx.fillStyle = 'rgba(14, 165, 233, 0.22)'; // Hall 2 Ancestors
            ctx.fillRect(mapX(-14), mapY(-32), 46, mapY(6) - mapY(-32));

            ctx.fillStyle = 'rgba(16, 185, 129, 0.22)'; // Hall 3 Kokand
            ctx.fillRect(mapX(-14), mapY(-58), 46, mapY(-32) - mapY(-58));

            ctx.fillStyle = 'rgba(234, 179, 8, 0.18)'; // Outdoor courtyard
            ctx.fillRect(mapX(-22), mapY(-85), 73, mapY(-58) - mapY(-85));

            // Walls outline
            ctx.strokeStyle = '#94a3b8';
            ctx.lineWidth = 1.5;
            ctx.strokeRect(mapX(-14), mapY(-58), 46, mapY(28) - mapY(-58));

            // Doors markers (green bars)
            ctx.fillStyle = '#34d399';
            [6, -32, -58].forEach(dz => {
                ctx.fillRect(mapX(-2.5), mapY(dz) - 1.5, 8, 3);
            });

            // Wall Exhibits dots (gold)
            ctx.fillStyle = '#facc15';
            wallExhibits.forEach(ex => {
                ctx.beginPath();
                ctx.arc(mapX(ex.pos.x), mapY(ex.pos.z), 2.3, 0, Math.PI * 2);
                ctx.fill();
            });

            // Player Dot
            ctx.fillStyle = '#38bdf8';
            ctx.beginPath();
            ctx.arc(mapX(playerPos.x), mapY(playerPos.z), 4.2, 0, Math.PI * 2);
            ctx.fill();
            ctx.strokeStyle = '#ffffff';
            ctx.lineWidth = 1.5;
            ctx.stroke();
        }

        // ==========================================
        // 11. VIKTORINA LOGIKASI
        // ==========================================
        let quizIdx = 0, quizScore = 0, quizAnswered = false;

        function openQuizModal() {
            quizIdx = 0;
            quizScore = 0;
            document.getElementById('quiz-modal').classList.remove('hidden');
            renderQuizQuestion();
        }

        function closeQuizModal() {
            document.getElementById('quiz-modal').classList.add('hidden');
        }

        function renderQuizQuestion() {
            quizAnswered = false;
            const feedback = document.getElementById('quiz-feedback');
            feedback.classList.add('hidden');

            if (quizIdx >= QUIZ_QUESTIONS.length) {
                document.getElementById('quiz-progress').textContent = "Yakunlandi!";
                document.getElementById('quiz-question').textContent = `Tabriklaymiz, ${userProfile.firstName || 'Bilimdon'}! Siz ${QUIZ_QUESTIONS.length} ta savoldan ${quizScore} tasiga to'g'ri javob berdingiz!`;
                document.getElementById('quiz-options').innerHTML = `
                    <button onclick="openQuizModal()" class="w-full py-2.5 rounded-xl bg-amber-500 text-slate-950 font-bold text-xs">Qayta o'ynash ↻</button>
                `;
                return;
            }

            const item = QUIZ_QUESTIONS[quizIdx];
            document.getElementById('quiz-progress').textContent = `Savol ${quizIdx + 1} / ${QUIZ_QUESTIONS.length}`;
            document.getElementById('quiz-score').textContent = `Ball: ${quizScore}`;
            document.getElementById('quiz-question').textContent = item.q;

            const optionsEl = document.getElementById('quiz-options');
            optionsEl.innerHTML = '';
            item.options.forEach((opt, i) => {
                const btn = document.createElement('button');
                btn.className = "w-full text-left px-4 py-2.5 rounded-xl bg-slate-800/90 hover:bg-sky-900/60 border border-slate-700 text-xs md:text-sm text-slate-200 transition";
                btn.textContent = opt;
                btn.onclick = () => {
                    if (quizAnswered) return;
                    quizAnswered = true;
                    feedback.classList.remove('hidden');
                    if (i === item.correct) {
                        quizScore++;
                        btn.classList.add('bg-emerald-600/50', 'border-emerald-400');
                        feedback.className = "p-3 rounded-xl text-xs font-medium bg-emerald-500/20 border border-emerald-400/40 text-emerald-200";
                        feedback.textContent = item.explain;
                    } else {
                        btn.classList.add('bg-red-600/50', 'border-red-400');
                        feedback.className = "p-3 rounded-xl text-xs font-medium bg-red-500/20 border border-red-400/40 text-red-200";
                        feedback.textContent = "Noto'g'ri. " + item.explain;
                    }
                    document.getElementById('quiz-score').textContent = `Ball: ${quizScore}`;
                    setTimeout(() => { quizIdx++; renderQuizQuestion(); }, 2000);
                };
                optionsEl.appendChild(btn);
            });
        }

        // ==========================================
        // 12. ASOSIY SIKL VA YUKLANISH
        // ==========================================
        function onWindowResize() {
            camera.aspect = window.innerWidth / window.innerHeight;
            camera.updateProjectionMatrix();
            renderer.setSize(window.innerWidth, window.innerHeight);
        }

        function animate() {
            requestAnimationFrame(animate);
            const dt = Math.min(clock.getDelta(), 0.05);
            const elapsed = clock.getElapsedTime();

            updatePlayerMovement(dt);
            updateDoors(dt);
            updateWallProximity();
            drawMiniMap();

            // Tabiiy muhit jonlanishi (chang zarralari, daraxt shoxlari va hovuz suvi)
            if (dustParticles) {
                dustParticles.position.y = Math.sin(elapsed * 0.6) * 0.18;
                dustParticles.rotation.y = elapsed * 0.015;
            }
            if (fountainWater) {
                fountainWater.material.roughness = 0.1 + Math.sin(elapsed * 2.5) * 0.03;
            }
            treeCrowns.forEach((crown, idx) => {
                crown.rotation.z = Math.sin(elapsed * 1.1 + idx) * 0.035;
            });

            renderer.render(scene, camera);
        }

        window.onload = function () {
            initThree();

            // Check if user already registered previously
            try {
                const saved = localStorage.getItem('uz_museum_user');
                if (saved) {
                    const parsed = JSON.parse(saved);
                    if (parsed && parsed.firstName && parsed.lastName) {
                        userProfile = parsed;
                        applyUserProfileToWorld();
                        document.getElementById('auth-modal').classList.add('hidden');
                    }
                }
            } catch (e) {}

            animate();
        };
    </script>
</body>
</html>
