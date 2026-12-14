# -<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8">
  <title>我的網站</title>

  <!-- 1. Google Analytics 4 (GA4) 追蹤碼 -->
  <script async src="https://www.googletagmanager.com/gtag/js?id=G-你的GA評估ID"></script>
  <script>
    window.dataLayer = window.dataLayer || [];
    function gtag(){dataLayer.push(arguments);}
    gtag('js', new Date());
    gtag('config', 'G-你的GA評估ID');
  </script>

  <!-- 2. Microsoft Clarity (MC) 追蹤碼 -->
  <script type="text/javascript">
    (function(c,l,a,r,i,t,y){
        c[a]=c[a]||function(){(c[a].q=c[a].q||[]).push(arguments)};
        t=l.createElement(r);t.async=1;t.src="https://www.clarity.ms/tag/"+i;
        y=l.getElementsByTagName(r)[0];y.parentNode.insertBefore(t,y);
    })(window, document, "clarity", "script", "你的MC專案ID");
  </script>
</head>
<body>
  <!-- 網頁內容 -->
</body>
</html>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>冬夜煉藥室：暖心影劇魔藥學</title>
    <!-- 引入 Google Fonts: Noto Serif TC (典雅魔法標題) 與 Inter / Noto Sans TC (清晰內文) -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Noto+Sans+TC:wght@400;500;700&family=Noto+Serif+TC:wght@600;700;900&display=swap" rel="stylesheet">
    <!-- 引入 Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'Noto Sans TC', 'sans-serif'],
                        serif: ['Noto Serif TC', 'serif'],
                    },
                    colors: {
                        midnight: '#0B132B',
                        deepPine: '#132A13',
                        pine: '#1E4620',
                        cranberry: '#9E2A2B',
                        amberGlow: '#E09F3E',
                        starlight: '#FFF3B0',
                        parchment: '#FDF6E3',
                        parchmentDark: '#F3E5AB',
                    },
                    animation: {
                        'float': 'float 3.5s ease-in-out infinite',
                        'flicker': 'flicker 2s infinite alternate',
                        'pulse-glow': 'pulseGlow 2.5s infinite',
                        'spin-slow': 'spin 12s linear infinite',
                    },
                    keyframes: {
                        float: {
                            '0%, 100%': { transform: 'translateY(0px)' },
                            '50%': { transform: 'translateY(-8px)' },
                        },
                        flicker: {
                            '0%': { opacity: '0.85', transform: 'scale(0.98)' },
                            '100%': { opacity: '1', transform: 'scale(1.03)' },
                        },
                        pulseGlow: {
                            '0%, 100%': { boxShadow: '0 0 20px rgba(224, 159, 62, 0.35)' },
                            '50%': { boxShadow: '0 0 40px rgba(224, 159, 62, 0.75)' },
                        }
                    }
                }
            }
        }
    </script>
    <style>
        /* 自訂捲軸與魔法細節樣式 */
        body {
            background: radial-gradient(circle at 50% 0%, #1C2541 0%, #0B132B 60%, #060913 100%);
            color: #F8FAFC;
            overflow-x: hidden;
        }

        /* 飄雪畫布層 */
        #snowCanvas {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 1;
        }

        /* 羊皮紙質感卡片 */
        .parchment-card {
            background: linear-gradient(145deg, #FFFDF7 0%, #F7E8C8 100%);
            color: #2B1D0E;
            box-shadow: 0 20px 50px rgba(0, 0, 0, 0.6), inset 0 0 30px rgba(180, 130, 70, 0.25);
            border: 2px solid #D4A359;
        }

        /* 玻璃擬態深色魔法面板 */
        .glass-panel {
            background: rgba(20, 30, 58, 0.72);
            backdrop-filter: blur(12px);
            -webkit-backdrop-filter: blur(12px);
            border: 1px solid rgba(255, 243, 176, 0.18);
            box-shadow: 0 12px 32px rgba(0, 0, 0, 0.45);
        }

        /* 食材卡片互動效果 */
        .ingredient-card {
            transition: all 0.25s cubic-bezier(0.34, 1.56, 0.64, 1);
            user-select: none;
            -webkit-user-select: none;
        }
        .ingredient-card:hover:not(.selected) {
            transform: translateY(-4px) scale(1.02);
            border-color: rgba(255, 243, 176, 0.6);
            box-shadow: 0 8px 20px rgba(224, 159, 62, 0.25);
        }
        .ingredient-card.selected {
            border-color: #FFF3B0;
            background: rgba(224, 159, 62, 0.22);
            box-shadow: 0 0 18px rgba(255, 243, 176, 0.35);
        }

        /* 大鍋拖曳高亮狀態 */
        .cauldron-drop-active {
            transform: scale(1.06);
            filter: drop-shadow(0 0 28px rgba(255, 243, 176, 0.85));
        }

        /* 泡泡上升動畫 */
        @keyframes bubbleRise {
            0% {
                transform: translateY(0) scale(0.6);
                opacity: 0.9;
            }
            100% {
                transform: translateY(-55px) scale(1.3);
                opacity: 0;
            }
        }
        .potion-bubble {
            animation: bubbleRise 1.6s ease-in infinite;
        }

        /* 烈火閃爍動畫 */
        @keyframes fireDance {
            0%, 100% { transform: scaleY(1) scaleX(1); }
            50% { transform: scaleY(1.15) scaleX(0.92); }
        }
        .fire-flame {
            transform-origin: bottom center;
            animation: fireDance 0.8s ease-in-out infinite;
        }

        /* 熬煮中劇烈沸騰搖晃 */
        @keyframes cauldronBoil {
            0%, 100% { transform: rotate(0deg) scale(1.03); }
            25% { transform: rotate(-2deg) scale(1.05); }
            75% { transform: rotate(2deg) scale(1.05); }
        }
        .brewing-shake {
            animation: cauldronBoil 0.28s ease-in-out infinite;
        }

        /* 飛入大鍋的粒子動畫 */
        .flying-emoji {
            position: fixed;
            z-index: 9999;
            font-size: 2.2rem;
            pointer-events: none;
            transition: all 0.65s cubic-bezier(0.22, 1, 0.36, 1);
        }
    </style>
</head>
<body class="min-h-screen flex flex-col relative selection:bg-amberGlow selection:text-midnight">

    <!-- 背景飄雪畫布 -->
    <canvas id="snowCanvas"></canvas>

    <!-- 頂部魔法導覽列 -->
    <header class="relative z-20 w-full max-w-6xl mx-auto px-4 sm:px-6 pt-5 pb-3 flex flex-wrap items-center justify-between gap-3">
        <div class="flex items-center gap-3 cursor-pointer" onclick="showPrologue()">
            <div class="w-10 h-10 rounded-2xl bg-gradient-to-br from-cranberry to-amberGlow flex items-center justify-center text-xl shadow-lg border border-starlight/40">
                🔮
            </div>
            <div>
                <h1 class="font-serif font-bold text-lg sm:text-xl tracking-wide text-starlight">冬夜煉藥室</h1>
                <p class="text-xs text-amber-200/80 hidden sm:block">暖心影劇魔藥學・解救永冬計畫</p>
            </div>
        </div>

        <div class="flex items-center gap-2 sm:gap-3">
            <!-- 音效開關按鈕 -->
            <button id="soundToggleBtn" onclick="toggleSound()" class="px-3 py-2 rounded-xl text-xs sm:text-sm bg-white/10 hover:bg-white/20 text-amber-100 border border-white/15 transition flex items-center gap-1.5" title="切換魔法音效">
                <span id="soundIcon">🔊</span>
                <span class="hidden md:inline">魔法音效</span>
            </button>

            <!-- 前情提要回顧按鈕 -->
            <button onclick="showPrologue()" class="px-3 py-2 rounded-xl text-xs sm:text-sm bg-white/10 hover:bg-white/20 text-amber-100 border border-white/15 transition flex items-center gap-1.5">
                <span>📜</span>
                <span class="hidden sm:inline">前情提要</span>
            </button>

            <!-- 我的冬日片單按鈕 -->
            <button onclick="toggleWatchlistModal()" class="relative px-3.5 py-2 rounded-xl text-xs sm:text-sm bg-gradient-to-r from-amberGlow/25 to-cranberry/25 hover:from-amberGlow/40 hover:to-cranberry/40 text-starlight border border-starlight/40 transition flex items-center gap-1.5 font-medium">
                <span>⭐</span>
                <span>冬日片單</span>
                <span id="watchlistBadge" class="ml-0.5 px-1.5 py-0.5 text-[11px] font-bold bg-cranberry text-white rounded-full">0</span>
            </button>

            <!-- 瀏覽全部魔導書圖鑑按鈕 -->
            <button onclick="toggleCatalogModal()" class="px-3.5 py-2 rounded-xl text-xs sm:text-sm bg-starlight/15 hover:bg-starlight/25 text-starlight border border-starlight/35 transition flex items-center gap-1.5 font-medium">
                <span>📚</span>
                <span class="hidden sm:inline">魔導書全圖鑑</span>
            </button>
        </div>
    </header>

    <!-- 主內容區 -->
    <main class="relative z-10 flex-1 w-full max-w-6xl mx-auto px-4 sm:px-6 py-4 flex flex-col justify-center">

        <!-- ========================================================= -->
        <!-- 場景 1：前情提要故事序章 (PROLOGUE)                        -->
        <!-- ========================================================= -->
        <section id="prologueSection" class="max-w-3xl mx-auto w-full my-auto transition-all duration-500">
            <div class="glass-panel rounded-3xl p-6 sm:p-10 md:p-12 text-center relative overflow-hidden border-2 border-amberGlow/40">
                <!-- 裝飾角落星芒 -->
                <div class="absolute top-4 left-4 text-starlight/40 text-xl animate-pulse">✦</div>
                <div class="absolute top-4 right-4 text-starlight/40 text-xl animate-pulse">✦</div>
                <div class="absolute bottom-4 left-4 text-starlight/40 text-xl animate-pulse">✦</div>
                <div class="absolute bottom-4 right-4 text-starlight/40 text-xl animate-pulse">✦</div>

                <div class="inline-flex items-center gap-2 px-4 py-1.5 rounded-full bg-cranberry/30 border border-cranberry/60 text-amber-200 text-xs sm:text-sm font-medium mb-6">
                    <span>❄️ 緊急魔導書卷軸・第 12 月 24 夜</span>
                </div>

                <!-- 魔法水晶球與大鍋徽章 -->
                <div class="w-24 h-24 mx-auto mb-6 rounded-full bg-gradient-to-b from-amberGlow/30 to-cranberry/30 border-2 border-starlight/50 flex items-center justify-center text-5xl shadow-2xl animate-float">
                    🕯️
                </div>

                <h2 class="font-serif text-2xl sm:text-4xl font-bold text-starlight mb-5 leading-snug tracking-wide">
                    永冬降臨，唯有「暖心魔藥」能點亮聖誕星火！
                </h2>

                <!-- 打字機敘事區塊 -->
                <div class="bg-midnight/60 rounded-2xl p-5 sm:p-7 border border-white/10 text-left sm:text-center mb-8 shadow-inner">
                    <p id="storyText" class="text-slate-200 text-base sm:text-lg leading-relaxed font-normal min-h-[110px]">
                        <!-- 由 JS 打字機動態填入 -->
                    </p>
                </div>

                <div class="flex flex-col sm:flex-row items-center justify-center gap-4">
                    <button onclick="enterStudio()" class="w-full sm:w-auto px-8 py-4 rounded-2xl bg-gradient-to-r from-cranberry via-red-700 to-amberGlow hover:from-red-600 hover:to-amber-400 text-white font-bold text-base sm:text-lg shadow-xl border border-starlight/50 transition transform hover:scale-105 active:scale-95 flex items-center justify-center gap-2.5 animate-pulse-glow">
                        <span>🪄</span>
                        <span>點燃壁爐，進入煉藥室</span>
                    </button>
                </div>
            </div>
        </section>

        <!-- ========================================================= -->
        <!-- 場景 2：煉藥大鍋互動工作室 (BREWING STUDIO)                -->
        <!-- ========================================================= -->
        <section id="studioSection" class="hidden w-full transition-all duration-500">
            <!-- 頂部任務提示橫幅 -->
            <div class="glass-panel rounded-2xl px-4 py-3 mb-5 flex flex-col sm:flex-row items-center justify-between gap-2 text-center sm:text-left">
                <div class="flex items-center gap-2.5">
                    <span class="text-xl">🧙‍♂️</span>
                    <p class="text-xs sm:text-sm text-amber-100">
                        <strong class="text-starlight">煉藥指南：</strong>點擊或拖曳下方 <span class="underline decoration-amberGlow font-bold">2 ～ 4 種你喜歡的元素</span> 丟進魔法大鍋，熬煮專屬冬日好劇！
                    </p>
                </div>
                <button onclick="randomMagicDrop()" class="px-3.5 py-1.5 rounded-xl bg-amberGlow/20 hover:bg-amberGlow/35 text-starlight border border-amberGlow/50 text-xs font-semibold transition shrink-0 flex items-center gap-1.5">
                    <span>🎲</span>
                    <span>施展隨機靈感咒</span>
                </button>
            </div>

            <!-- 左右雙欄：左側魔法大鍋區 + 右側冬日食材櫃 -->
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">

                <!-- 左側：魔法大鍋互動舞台 (佔 5 欄) -->
                <div class="lg:col-span-5 glass-panel rounded-3xl p-5 sm:p-6 flex flex-col items-center relative border border-amberGlow/30">
                    <div class="w-full flex items-center justify-between mb-2">
                        <span class="text-xs font-semibold uppercase tracking-wider text-amber-300/80">✦ 千年星辰黑曜鍋</span>
                        <span id="ingredientCountBadge" class="px-2.5 py-0.5 rounded-full text-xs font-bold bg-white/10 text-starlight">
                            已投入 0 / 4 種元素
                        </span>
                    </div>

                    <!-- 大鍋拖放感應區 -->
                    <div id="cauldronDropZone"
                         ondragover="handleDragOver(event)"
                         ondragleave="handleDragLeave(event)"
                         ondrop="handleDrop(event)"
                         class="relative w-full max-w-[310px] aspect-square flex flex-col items-center justify-center my-2 rounded-full transition-all duration-300 cursor-pointer"
                         title="將食材拖曳到這裡！">

                        <!-- 大鍋後方魔法光暈 -->
                        <div id="cauldronAura" class="absolute inset-6 rounded-full blur-2xl opacity-45 transition-colors duration-700" style="background: #10B981;"></div>

                        <!-- 精緻 SVG 魔法大鍋 -->
                        <svg id="cauldronSvg" viewBox="0 0 300 300" class="w-full h-full relative z-10 drop-shadow-2xl transition-transform duration-300">
                            <defs>
                                <!-- 大鍋金屬漸層 -->
                                <radialGradient id="potBodyGrad" cx="35%" cy="30%" r="70%">
                                    <stop offset="0%" stop-color="#334155"/>
                                    <stop offset="55%" stop-color="#1E293B"/>
                                    <stop offset="100%" stop-color="#090D16"/>
                                </radialGradient>
                                <!-- 鍋口液體動態漸層 -->
                                <linearGradient id="potionLiquidGrad" x1="0%" y1="0%" x2="100%" y2="0%">
                                    <stop id="liquidStop1" offset="0%" stop-color="#059669"/>
                                    <stop id="liquidStop2" offset="50%" stop-color="#10B981"/>
                                    <stop id="liquidStop3" offset="100%" stop-color="#34D399"/>
                                </linearGradient>
                                <!-- 火焰漸層 -->
                                <linearGradient id="flameGrad" x1="0%" y1="100%" x2="0%" y2="0%">
                                    <stop offset="0%" stop-color="#DC2626"/>
                                    <stop offset="55%" stop-color="#F59E0B"/>
                                    <stop offset="100%" stop-color="#FEF08A"/>
                                </linearGradient>
                            </defs>

                            <!-- 底部木柴與魔法火焰 -->
                            <g transform="translate(0, 8)">
                                <!-- 木柴 -->
                                <rect x="95" y="254" width="110" height="10" rx="5" fill="#5C3A21" transform="rotate(-6 150 259)"/>
                                <rect x="100" y="256" width="100" height="10" rx="5" fill="#3E2514" transform="rotate(7 150 261)"/>
                                <!-- 跳動火焰 -->
                                <path class="fire-flame" d="M120,255 Q112,230 130,222 Q125,240 138,245 Q138,215 152,208 Q162,225 156,245 Q168,228 178,220 Q186,238 175,255 Z" fill="url(#flameGrad)"/>
                            </g>

                            <!-- 大鍋雙耳提把 -->
                            <path d="M52,135 C25,135 25,175 56,175" fill="none" stroke="#475569" stroke-width="9" stroke-linecap="round"/>
                            <path d="M248,135 C275,135 275,175 244,175" fill="none" stroke="#475569" stroke-width="9" stroke-linecap="round"/>

                            <!-- 大鍋腳座 -->
                            <path d="M95,232 L85,255 L105,255 L112,235 Z" fill="#0F172A"/>
                            <path d="M205,232 L215,255 L195,255 L188,235 Z" fill="#0F172A"/>

                            <!-- 大鍋圓潤主體 -->
                            <path d="M55,115 C42,175 68,242 150,242 C232,242 258,175 245,115 Z" fill="url(#potBodyGrad)" stroke="#475569" stroke-width="2"/>

                            <!-- 鍋身金色符文裝飾 -->
                            <text x="150" y="185" text-anchor="middle" fill="#FBBF24" opacity="0.35" font-size="18" font-family="serif">❄ ✦ ❄</text>

                            <!-- 大鍋厚實鍋緣 -->
                            <ellipse cx="150" cy="115" rx="98" ry="24" fill="#1E293B" stroke="#64748B" stroke-width="3"/>

                            <!-- 鍋內翻滾魔藥液面 -->
                            <ellipse id="potionSurface" cx="150" cy="116" rx="88" ry="18" fill="url(#potionLiquidGrad)"/>

                            <!-- 魔藥冒泡特效群組 -->
                            <g id="bubblesGroup">
                                <circle class="potion-bubble" cx="120" cy="114" r="5" fill="#FFF3B0" style="animation-delay: 0s;"/>
                                <circle class="potion-bubble" cx="155" cy="112" r="7" fill="#FFFFFF" style="animation-delay: 0.5s;"/>
                                <circle class="potion-bubble" cx="180" cy="116" r="4" fill="#FFF3B0" style="animation-delay: 1.1s;"/>
                                <circle class="potion-bubble" cx="138" cy="118" r="4.5" fill="#FDE68A" style="animation-delay: 0.8s;"/>
                            </g>
                        </svg>

                        <!-- 熬煮中遮罩提示 -->
                        <div id="brewingOverlay" class="hidden absolute inset-0 z-20 flex flex-col items-center justify-center rounded-full bg-midnight/65 backdrop-blur-xs">
                            <div class="text-4xl animate-spin-slow mb-2">✨</div>
                            <p class="font-serif font-bold text-starlight text-lg tracking-widest animate-pulse">魔藥融合中...</p>
                        </div>
                    </div>

                    <!-- 目前已加入鍋中的食材膠囊列 -->
                    <div class="w-full mt-1 mb-4">
                        <p class="text-xs text-center text-slate-300 mb-2">鍋中正在熬煮的配方（點擊可撈出）：</p>
                        <div id="selectedPillsContainer" class="min-h-[44px] p-2 rounded-2xl bg-midnight/70 border border-white/10 flex flex-wrap items-center justify-center gap-2">
                            <span class="text-xs text-slate-400 italic">大鍋目前只有清泉水，快丟入食材吧！</span>
                        </div>
                    </div>

                    <!-- 底部雙按鈕：清空大鍋 + 開始熬煮 -->
                    <div class="w-full flex items-center gap-3">
                        <button onclick="clearCauldron()" id="clearBtn" disabled class="px-4 py-3.5 rounded-2xl bg-white/10 hover:bg-white/20 disabled:opacity-40 disabled:pointer-events-none text-slate-200 text-sm font-medium transition">
                            清空重來
                        </button>
                        <button onclick="brewPotion()" id="brewBtn" disabled class="flex-1 py-3.5 px-5 rounded-2xl bg-gradient-to-r from-cranberry to-amberGlow hover:from-red-600 hover:to-amber-400 disabled:from-slate-700 disabled:to-slate-700 disabled:text-slate-400 disabled:pointer-events-none text-white font-bold text-base shadow-lg border border-starlight/40 transition transform hover:scale-[1.02] active:scale-95 flex items-center justify-center gap-2">
                            <span>🪄</span>
                            <span id="brewBtnText">請至少放入 2 種食材</span>
                        </button>
                    </div>
                </div>

                <!-- 右側：冬日魔法食材櫃 (佔 7 欄) -->
                <div class="lg:col-span-7 glass-panel rounded-3xl p-5 sm:p-6 border border-white/15">
                    <div class="flex flex-wrap items-center justify-between gap-2 mb-4">
                        <div>
                            <h3 class="font-serif text-xl font-bold text-starlight flex items-center gap-2">
                                <span>🧺 冬日魔法食材櫃</span>
                            </h3>
                            <p class="text-xs text-slate-300 mt-0.5">選擇代表你此刻心情的元素（最多可混搭 4 種）</p>
                        </div>
                        <span class="text-xs px-3 py-1 rounded-full bg-pine/70 text-emerald-200 border border-emerald-500/30">
                            支援點擊投入 / 拖曳丟鍋
                        </span>
                    </div>

                    <!-- 10種食材網格 -->
                    <div id="pantryGrid" class="grid grid-cols-2 sm:grid-cols-2 md:grid-cols-2 gap-3 sm:gap-3.5 max-h-[540px] overflow-y-auto pr-1">
                        <!-- 由 JavaScript 動態渲染食材卡片 -->
                    </div>
                </div>
            </div>
        </section>

        <!-- ========================================================= -->
        <!-- 場景 3：魔藥完成・專屬影劇處方箋 (RECOMMENDATION REVEAL)   -->
        <!-- ========================================================= -->
        <section id="resultSection" class="hidden max-w-4xl mx-auto w-full my-auto transition-all duration-500">
            <div class="parchment-card rounded-3xl p-6 sm:p-9 md:p-10 relative overflow-hidden">
                <!-- 頂部魔藥完成徽章 -->
                <div class="flex flex-wrap items-center justify-between gap-3 pb-5 mb-6 border-b-2 border-amber-900/15">
                    <div class="flex items-center gap-2.5">
                        <span class="text-2xl sm:text-3xl">🧪</span>
                        <div>
                            <span class="text-xs font-bold uppercase tracking-widest text-cranberry block">永冬解咒魔藥・煉成成功！</span>
                            <h3 id="resultPotionName" class="font-serif text-lg sm:text-2xl font-black text-amber-950">
                                「肉桂星光暖心魔藥」
                            </h3>
                        </div>
                    </div>

                    <div class="flex items-center gap-2">
                        <button onclick="resetToStudio()" class="px-4 py-2 rounded-xl bg-amber-900/10 hover:bg-amber-900/20 text-amber-950 font-semibold text-xs sm:text-sm transition flex items-center gap-1.5">
                            <span>🔄</span>
                            <span>重新調配</span>
                        </button>
                    </div>
                </div>

                <!-- 主要推薦影劇展示卡 -->
                <div class="grid grid-cols-1 md:grid-cols-12 gap-6 sm:gap-8 items-center mb-8">
                    <!-- 左側：視覺海報封面卡 (純 CSS/SVG 精美設計，無外部破圖風險) -->
                    <div class="md:col-span-5">
                        <div id="posterArtwork" class="aspect-[3/4] w-full max-w-[260px] mx-auto rounded-2xl p-6 flex flex-col justify-between text-white shadow-2xl relative overflow-hidden border-4 border-amber-300/60"
                             style="background: linear-gradient(135deg, #9E2A2B 0%, #1E4620 100%);">
                            <!-- 裝飾雪花浮水印 -->
                            <div class="absolute -right-6 -top-6 text-8xl opacity-15 select-none">❄️</div>
                            <div class="absolute -left-4 -bottom-4 text-7xl opacity-15 select-none">🎄</div>

                            <div class="relative z-10 flex items-center justify-between">
                                <span id="posterTypeBadge" class="px-3 py-1 rounded-full text-xs font-bold bg-black/35 backdrop-blur-xs border border-white/25">
                                    🎄 聖誕電影
                                </span>
                                <span id="posterYear" class="text-xs font-semibold opacity-90">2019</span>
                            </div>

                            <div class="relative z-10 my-auto text-center py-4">
                                <div id="posterMainEmoji" class="text-6xl sm:text-7xl mb-3 drop-shadow-lg animate-float">🛷</div>
                                <h4 id="posterTitleZh" class="font-serif text-2xl font-black tracking-wide leading-tight drop-shadow">
                                    克勞斯：聖誕節的秘密
                                </h4>
                                <p id="posterTitleEn" class="text-xs uppercase tracking-widest opacity-85 mt-1 font-medium">
                                    KLAUS
                                </p>
                            </div>

                            <div class="relative z-10 pt-3 border-t border-white/25 flex items-center justify-between text-xs">
                                <span>暖冬指數</span>
                                <span id="posterFestiveStars" class="tracking-widest">🔥🔥🔥🔥🔥</span>
                            </div>
                        </div>
                    </div>

                    <!-- 右側：影劇詳細解析與收藏操作 -->
                    <div class="md:col-span-7 flex flex-col justify-between">
                        <div>
                            <!-- 標籤列 -->
                            <div id="mediaTagsContainer" class="flex flex-wrap gap-2 mb-3">
                                <!-- 動態填入標籤 -->
                            </div>

                            <h2 id="resultMainTitle" class="font-serif text-2xl sm:text-3xl font-black text-stone-900 mb-1">
                                克勞斯：聖誕節的秘密
                            </h2>
                            <p id="resultSubTitle" class="text-sm font-medium text-amber-900/75 mb-4">
                                Klaus (2019・動畫電影)
                            </p>

                            <!-- 煉金術師推薦理由 (結合使用者選的食材) -->
                            <div class="bg-amber-500/15 border-l-4 border-cranberry rounded-r-xl p-4 mb-4">
                                <p class="text-xs font-bold text-cranberry uppercase tracking-wider mb-1">✨ 魔藥師配方解析</p>
                                <p id="resultReason" class="text-sm sm:text-base text-stone-800 leading-relaxed font-medium">
                                    你投入的食材完美融合出聖誕奇蹟的能量！
                                </p>
                            </div>

                            <!-- 劇情簡介 -->
                            <div class="mb-6">
                                <p class="text-xs font-bold text-stone-500 uppercase tracking-wider mb-1">📖 故事大綱</p>
                                <p id="resultSynopsis" class="text-sm text-stone-700 leading-relaxed">
                                    劇情簡介載入中...
                                </p>
                            </div>
                        </div>

                        <!-- 行動按鈕列 -->
                        <div class="flex flex-wrap items-center gap-3 pt-2">
                            <button id="saveWatchlistBtn" onclick="toggleSaveToWatchlist()" class="flex-1 sm:flex-none px-6 py-3.5 rounded-2xl bg-cranberry hover:bg-red-700 text-white font-bold text-sm shadow-lg transition transform hover:scale-[1.02] active:scale-95 flex items-center justify-center gap-2">
                                <span id="saveWatchlistIcon">⭐</span>
                                <span id="saveWatchlistText">收藏至冬日片單</span>
                            </button>

                            <button onclick="shareCurrentResult()" class="px-5 py-3.5 rounded-2xl bg-pine hover:bg-emerald-800 text-white font-semibold text-sm shadow transition flex items-center justify-center gap-2">
                                <span>📋</span>
                                <span>複製推薦處方</span>
                            </button>
                        </div>
                    </div>
                </div>

                <!-- 備選相似魔藥配方 (Runner-ups) -->
                <div class="pt-6 border-t-2 border-amber-900/15">
                    <h5 class="font-serif font-bold text-base text-stone-800 mb-3 flex items-center gap-2">
                        <span>✨ 鍋底餘溫衍生的其他暖心好劇（點擊可切換查看）：</span>
                    </h5>
                    <div id="runnerUpGrid" class="grid grid-cols-1 sm:grid-cols-3 gap-3.5">
                        <!-- 動態填入 3 部備選推薦 -->
                    </div>
                </div>
            </div>
        </section>

    </main>

    <!-- ========================================================= -->
    <!-- 彈出視窗：魔導書全片單圖鑑 (ALL CATALOG MODAL)             -->
    <!-- ========================================================= -->
    <div id="catalogModal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-black/80 backdrop-blur-sm">
        <div class="glass-panel rounded-3xl max-w-4xl w-full p-6 sm:p-8 border-starlight/40 max-h-[88vh] flex flex-col">
            <div class="flex items-center justify-between pb-4 border-b border-white/15">
                <div class="flex items-center gap-2.5">
                    <span class="text-2xl">📚</span>
                    <div>
                        <h3 class="font-serif text-xl font-bold text-starlight">冬夜煉藥室・魔導書全圖鑑</h3>
                        <p class="text-xs text-amber-200/70">收錄你的 11 部專屬片單 + 14 部精選聖誕與療癒好劇（共 25 部）</p>
                    </div>
                </div>
                <button onclick="toggleCatalogModal()" class="w-9 h-9 rounded-full bg-white/10 hover:bg-white/20 flex items-center justify-center text-white transition">
                    ✕
                </button>
            </div>

            <!-- 分類篩選列 -->
            <div class="flex flex-wrap gap-2 py-3 border-b border-white/10" id="catalogFilterTabs">
                <button onclick="filterCatalog('all')" data-filter="all" class="catalog-tab px-3.5 py-1.5 rounded-xl text-xs font-bold bg-starlight text-midnight transition">全部 (25)</button>
                <button onclick="filterCatalog('custom')" data-filter="custom" class="catalog-tab px-3.5 py-1.5 rounded-xl text-xs font-bold bg-white/10 text-amber-100 hover:bg-white/20 transition">✨ 你的專屬片單 (11)</button>
                <button onclick="filterCatalog('christmas')" data-filter="christmas" class="catalog-tab px-3.5 py-1.5 rounded-xl text-xs font-bold bg-white/10 text-amber-100 hover:bg-white/20 transition">🎄 聖誕限定</button>
                <button onclick="filterCatalog('movie')" data-filter="movie" class="catalog-tab px-3.5 py-1.5 rounded-xl text-xs font-bold bg-white/10 text-amber-100 hover:bg-white/20 transition">🎬 電影</button>
                <button onclick="filterCatalog('series')" data-filter="series" class="catalog-tab px-3.5 py-1.5 rounded-xl text-xs font-bold bg-white/10 text-amber-100 hover:bg-white/20 transition">📺 影集</button>
            </div>

            <!-- 圖鑑清單區 -->
            <div id="catalogGridContainer" class="my-4 overflow-y-auto grid grid-cols-1 md:grid-cols-2 gap-3.5 flex-1 pr-1">
                <!-- 動態渲染全部片單卡片 -->
            </div>
        </div>
    </div>

    <!-- ========================================================= -->
    <!-- 彈出視窗：我的冬日片單魔導書 (WATCHLIST MODAL)             -->
    <!-- ========================================================= -->
    <div id="watchlistModal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-black/75 backdrop-blur-sm">
        <div class="glass-panel rounded-3xl max-w-xl w-full p-6 sm:p-8 border-starlight/40 max-h-[85vh] flex flex-col">
            <div class="flex items-center justify-between pb-4 border-b border-white/15">
                <div class="flex items-center gap-2.5">
                    <span class="text-2xl">📖</span>
                    <div>
                        <h3 class="font-serif text-xl font-bold text-starlight">我的冬日片單魔導書</h3>
                        <p class="text-xs text-amber-200/70">已解鎖的暖心影劇收藏清單</p>
                    </div>
                </div>
                <button onclick="toggleWatchlistModal()" class="w-9 h-9 rounded-full bg-white/10 hover:bg-white/20 flex items-center justify-center text-white transition">
                    ✕
                </button>
            </div>

            <div id="watchlistContainer" class="my-4 overflow-y-auto space-y-3 flex-1 pr-1">
                <!-- 動態渲染收藏清單 -->
            </div>

            <div class="pt-4 border-t border-white/15 flex items-center justify-between gap-3">
                <button onclick="copyWatchlistToClipboard()" class="flex-1 py-3 px-4 rounded-xl bg-amberGlow hover:bg-amber-400 text-midnight font-bold text-sm transition flex items-center justify-center gap-2">
                    <span>📋</span>
                    <span>一鍵複製整份片單</span>
                </button>
                <button onclick="toggleWatchlistModal()" class="py-3 px-5 rounded-xl bg-white/10 hover:bg-white/20 text-white text-sm font-medium transition">
                    關閉
                </button>
            </div>
        </div>
    </div>

    <!-- 自訂魔法通知氣泡 (取代 alert) -->
    <div id="toastMessage" class="fixed bottom-6 left-1/2 -translate-x-1/2 z-50 px-5 py-3 rounded-2xl bg-midnight/95 border border-starlight/60 text-starlight text-sm font-medium shadow-2xl opacity-0 pointer-events-none transition-all duration-300 flex items-center gap-2">
        <span id="toastIcon">✨</span>
        <span id="toastText">提示訊息</span>
    </div>

    <!-- ========================================================= -->
    <!-- JAVASCRIPT 核心互動、音效合成與影劇配方資料庫              -->
    <!-- ========================================================= -->
    <script>
        // ==========================================
        // 1. 魔法食材資料庫 (10種觀影元素)
        // ==========================================
        const INGREDIENTS = [
            {
                id: 'cinnamon_cocoa',
                name: '肉桂與熱可可',
                emoji: '☕',
                tag: '小鎮日常・溫暖療癒',
                desc: '星辰谷般的咖啡與可可香氣，充滿對話溫度與被陪伴的安心感。',
                color: '#D97706',
                potNamePart: '肉桂暖陽'
            },
            {
                id: 'christmas_bell',
                name: '聖誕鈴鐺與雪花',
                emoji: '🎄',
                tag: '聖誕奇蹟・節慶魔法',
                desc: '濃郁的聖誕樹燈光與雪橇鈴聲，把冬日節慶儀式感拉到最滿。',
                color: '#10B981',
                potNamePart: '聖誕奇蹟'
            },
            {
                id: 'popping_candy',
                name: '爆笑跳跳糖',
                emoji: '🍿',
                tag: '幽默喜劇・荒謬反轉',
                desc: '霹靂啪啦炸開的機智吐槽與爆笑能量，保證笑到忘記寒流！',
                color: '#FACC15',
                potNamePart: '星光歡笑'
            },
            {
                id: 'rose_stardust',
                name: '玫瑰花瓣與星塵',
                emoji: '🌹',
                tag: '浪漫心動・古典深情',
                desc: '微醺的浪漫星塵，讓莊園雨夜與冬日街頭的每次對視都怦然心動。',
                color: '#E63946',
                potNamePart: '玫瑰微醺'
            },
            {
                id: 'fluffy_paw',
                name: '毛茸茸肉球印',
                emoji: '🐾',
                tag: '萌寵治癒・忠犬陪伴',
                desc: '軟綿綿的溫暖肉球魔法，用毛孩的無條件愛意融化整座冰原。',
                color: '#F4A261',
                potNamePart: '暖絨萌寵'
            },
            {
                id: 'antique_watch',
                name: '古董放大鏡與懷錶',
                emoji: '🔍',
                tag: '懸疑推理・奇幻冒險',
                desc: '維多利亞時代的探險羅盤，帶你穿梭謎團、熱血任務與史詩旅程。',
                color: '#38BDF8',
                potNamePart: '時光探險'
            },
            {
                id: 'witch_herbs',
                name: '魔法巫師草藥',
                emoji: '🔮',
                tag: '超自然靈異・鬼魂巫術',
                desc: '午夜瑪格麗特與古宅幽靈的低語，神秘、可愛又充滿奇幻魅力。',
                color: '#C084FC',
                potNamePart: '秘境巫術'
            },
            {
                id: 'hearth_pages',
                name: '壁爐暖火與書頁',
                emoji: '🪵',
                tag: '家庭親情・靈魂共鳴',
                desc: '靜靜燃燒的壁爐餘溫，適合在深夜細細品味人性光輝與真摯友誼。',
                color: '#F97316',
                potNamePart: '壁爐深情'
            },
            {
                id: 'candy_cane',
                name: '薄荷拐杖糖霜',
                emoji: '🍬',
                tag: '青春成長・奇妙變身',
                desc: '清甜又帶點調皮的魔法糖霜，喚醒心底那個古靈精怪的靈魂。',
                color: '#FB7185',
                potNamePart: '薄荷糖霜'
            },
            {
                id: 'reindeer_melody',
                name: '馴鹿金鈴樂譜',
                emoji: '🎶',
                tag: '音樂歌舞・動人節奏',
                desc: '清脆悅耳的魔法旋律，讓每個冬夜畫面都隨著動人樂章起舞。',
                color: '#FBBF24',
                potNamePart: '金鈴旋律'
            }
        ];

        // ==========================================
        // 2. 精選影劇資料庫 (你的11部專屬片單 + 14部精選推薦 = 25部)
        // ==========================================
        const MEDIA_DATABASE = [
            // --- 使用者指定片單 (11部，標記 isCustom: true) ---
            {
                id: 'gilmore_girls',
                titleZh: '吉莫爾女孩',
                titleEn: 'Gilmore Girls',
                type: '影集 (7季)',
                category: 'series',
                isCustom: true,
                isChristmas: false,
                year: 2000,
                festiveLevel: 4,
                emoji: '☕',
                gradient: 'linear-gradient(135deg, #78350F 0%, #B45309 100%)',
                tags: ['私藏必看', '溫馨日常', '機智對話', '秋冬季神劇'],
                ingredients: ['cinnamon_cocoa', 'popping_candy', 'hearth_pages', 'rose_stardust'],
                synopsis: '在如童話般的星辰谷小鎮，年輕單親媽媽蘿萊萊與學霸女兒蘿莉宛如一對無話不談的閨蜜。伴隨永不見底的熱咖啡、連珠炮般的機智吐槽與小鎮怪可愛的鄰居們，交織出最溫暖的成長日常。',
                reasonTemplate: '你投入的【{ings}】完美重現了星辰谷小鎮的咖啡館香氣！這部被公認為「秋冬最治癒神劇」的經典，每句機智對話都像熱可可一樣暖進心坎裡。'
            },
            {
                id: 'dogs_perfect_christmas',
                titleZh: '狗狗的完美聖誕',
                titleEn: "A Dog's Perfect Christmas",
                type: '電影',
                category: 'movie',
                isCustom: true,
                isChristmas: true,
                year: 2024,
                festiveLevel: 5,
                emoji: '🐶',
                gradient: 'linear-gradient(135deg, #991B1B 0%, #15803D 100%)',
                tags: ['私藏必看', '聖誕限定', '萌寵治癒', '家庭親情'],
                ingredients: ['fluffy_paw', 'christmas_bell', 'hearth_pages', 'cinnamon_cocoa'],
                synopsis: '聖誕佳節前夕，一個正面臨心碎與疏離的家庭齊聚一堂。忠心耿耿的巴吉度獵犬與活潑調皮的小柯基決定聯手出擊，用毛孩獨有的純真魔法，為祖孫三代重新牽起溫暖羈絆！',
                reasonTemplate: '【{ings}】在鍋裡化作了毛茸茸的聖誕奇蹟！沒有什麼寒冬是兩隻可愛狗狗融化不了的，這部充滿愛與陪伴的聖誕電影保證讓你嘴角全程上揚。'
            },
            {
                id: 'christmas_chronicles',
                titleZh: '聖誕急救隊',
                titleEn: 'The Christmas Chronicles',
                type: '電影',
                category: 'movie',
                isCustom: true,
                isChristmas: true,
                year: 2018,
                festiveLevel: 5,
                emoji: '🎸',
                gradient: 'linear-gradient(135deg, #7F1D1D 0%, #1E3A8A 100%)',
                tags: ['私藏必看', '聖誕限定', '奇幻冒險', '闔家爆笑'],
                ingredients: ['christmas_bell', 'antique_watch', 'popping_candy', 'reindeer_melody'],
                synopsis: '一對兄妹原本想在聖誕夜偷拍聖誕老人，卻意外導致雪橇墜毀、禮物散落一地！他們必須在天亮前協助這位超酷、愛唱搖滾樂的聖誕老人展開一場拯救聖誕夜的瘋狂大冒險！',
                reasonTemplate: '你加入的【{ings}】召喚出了史上最酷的搖滾聖誕老人！刺激的雪橇飛車與兄妹情深完美融合，是聖誕夜絕無冷場的歡樂首選。'
            },
            {
                id: 'dead_boy_detectives',
                titleZh: '死亡男孩偵探社',
                titleEn: 'Dead Boy Detectives',
                type: '影集 (1季)',
                category: 'series',
                isCustom: true,
                isChristmas: false,
                year: 2024,
                festiveLevel: 3,
                emoji: '👻',
                gradient: 'linear-gradient(135deg, #312E81 0%, #0F766E 100%)',
                tags: ['私藏必看', '奇幻推理', '靈異幽默', '青春冒險'],
                ingredients: ['witch_herbs', 'antique_watch', 'popping_candy', 'candy_cane'],
                synopsis: '兩個來自不同時代、拒絕前往來世的少年鬼魂聯手一位通靈少女，在人間成立「死亡男孩偵探社」破解超自然懸案。暗黑奇幻的設定中帶著熱血吐槽與超級可愛的友情火花！',
                reasonTemplate: '【{ings}】調配出了既神秘又熱血的靈異推理魔藥！英倫紳士鬼魂與叛逆夥伴的默契搭檔，讓每個解謎夜晚都充滿驚喜與笑聲。'
            },
            {
                id: 'enola_holmes',
                titleZh: '天才少女福爾摩斯',
                titleEn: 'Enola Holmes',
                type: '電影',
                category: 'movie',
                isCustom: true,
                isChristmas: false,
                year: 2020,
                festiveLevel: 3,
                emoji: '🔎',
                gradient: 'linear-gradient(135deg, #1E3A8A 0%, #B45309 100%)',
                tags: ['私藏必看', '機智推理', '英倫冒險', '爽快幽默'],
                ingredients: ['antique_watch', 'popping_candy', 'candy_cane', 'rose_stardust'],
                synopsis: '大偵探夏洛克·福爾摩斯最叛逆聰慧的小妹艾諾拉，在16歲生日發現母親神秘失蹤後毅然踏上倫敦尋母之旅。她頻頻打破第四道牆對觀眾機智吐槽，在維多利亞時代展開華麗冒險！',
                reasonTemplate: '【{ings}】激發出了維多利亞時代最聰慧靈動的冒險火花！艾諾拉的機智反轉與微甜的貴族少年互動，讓人看得神清氣爽、心情大好。'
            },
            {
                id: 'practical_magic',
                titleZh: '超異能快感',
                titleEn: 'Practical Magic',
                type: '電影',
                category: 'movie',
                isCustom: true,
                isChristmas: false,
                year: 1998,
                festiveLevel: 3,
                emoji: '🪄',
                gradient: 'linear-gradient(135deg, #581C87 0%, #9D174D 100%)',
                tags: ['私藏必看', '浪漫巫術', '姊妹情深', '奇幻療癒'],
                ingredients: ['witch_herbs', 'rose_stardust', 'hearth_pages', 'cinnamon_cocoa'],
                synopsis: '歐文家族的女巫們世代背負著「凡是她們愛上的男人皆會遭遇不幸」的古老詛咒。性格迥異的兩姊妹在海邊古宅裡調配草藥、喝著午夜瑪格麗特，用愛與姊妹情誼改寫命運。',
                reasonTemplate: '【{ings}】在鍋中喚醒了迷人的海邊女巫美學！桑德拉·布洛克與妮可·基嫚的絕美姊妹情深，加上浪漫奇幻的咒語氛圍，是冬夜裡最醉人的魔法。'
            },
            {
                id: '1917_messenger',
                titleZh: '戰地信差 (1917)',
                titleEn: '1917',
                type: '電影',
                category: 'movie',
                isCustom: true,
                isChristmas: false,
                year: 2019,
                festiveLevel: 2,
                emoji: '✉️',
                gradient: 'linear-gradient(135deg, #1E293B 0%, #475569 100%)',
                tags: ['私藏必看', '史詩張力', '使命羈絆', '震撼人心'],
                ingredients: ['antique_watch', 'hearth_pages', 'reindeer_melody'],
                synopsis: '一次大戰最膠著的時刻，兩名年輕英國士兵接獲幾乎不可能完成的緊急任務：必須在數小時內穿越敵軍防線送達停戰信件，否則前線1600名同袍（包含其中一人的親哥哥）將全軍覆沒。',
                reasonTemplate: '你投入的【{ings}】凝聚成了最震撼靈魂的史詩力量！一鏡到底的沉浸體驗與生死與共的兄弟情誼，讓人在屏息過後深深感受到和平與生命的珍貴。'
            },
            {
                id: 'green_book',
                titleZh: '幸福綠皮書',
                titleEn: 'Green Book',
                type: '電影',
                category: 'movie',
                isCustom: true,
                isChristmas: true,
                year: 2018,
                festiveLevel: 4,
                emoji: '🎹',
                gradient: 'linear-gradient(135deg, #065F46 0%, #D97706 100%)',
                tags: ['私藏必看', '溫馨喜劇', '靈魂友誼', '聖誕暖心'],
                ingredients: ['hearth_pages', 'popping_candy', 'reindeer_melody', 'christmas_bell'],
                synopsis: '粗獷率直、愛吃炸雞的義裔保鑣東尼，受聘擔任優雅孤高的黑人鋼琴家薛利博士的巡迴司機。兩人在橫跨美國南方的旅程中從摩擦不斷到互相理解，並在聖誕夜雪地裡收穫最真摯的友誼。',
                reasonTemplate: '【{ings}】熬出了奧斯卡最佳影片等級的暖心友誼！幽默鬥嘴中藏著對彼此的溫柔尊重，最後聖誕夜歸家擁抱的畫面足以溫暖整個冬天。'
            },
            {
                id: 'family_switch',
                titleZh: '變身沃買尬',
                titleEn: 'Family Switch',
                type: '電影',
                category: 'movie',
                isCustom: true,
                isChristmas: true,
                year: 2023,
                festiveLevel: 5,
                emoji: '🔄',
                gradient: 'linear-gradient(135deg, #BE123C 0%, #2563EB 100%)',
                tags: ['私藏必看', '聖誕限定', '靈魂互換', '闔家爆笑'],
                ingredients: ['christmas_bell', 'popping_candy', 'candy_cane', 'fluffy_paw'],
                synopsis: '聖誕節前夕一場罕見的行星連珠，竟讓正值溝通冰點的爸媽與青春期兒女集體靈魂互換（連家裡的狗狗也換了靈魂）！在各自人生最重要的一天，全家人展開手忙腳亂的爆笑大作戰。',
                reasonTemplate: '【{ings}】在鍋裡炸出了全家靈魂互換的爆笑魔法！荒唐又充滿聖誕節氣氛的鬧劇背後，教會我們站在家人的角度重新擁抱彼此。'
            },
            {
                id: 'pride_and_prejudice',
                titleZh: '傲慢與偏見',
                titleEn: 'Pride & Prejudice',
                type: '電影',
                category: 'movie',
                isCustom: true,
                isChristmas: false,
                year: 2005,
                festiveLevel: 3,
                emoji: '🕯️',
                gradient: 'linear-gradient(135deg, #7C2D12 0%, #9D174D 100%)',
                tags: ['私藏必看', '古典浪漫', '英倫美學', '心動微醺'],
                ingredients: ['rose_stardust', 'hearth_pages', 'reindeer_melody', 'cinnamon_cocoa'],
                synopsis: '19世紀英國鄉間莊園裡，聰慧獨立的伊莉莎白與表面冷峻高傲的達西先生從最初的誤解與針鋒相對，在一次次舞會與書信往來中看清彼此真實的靈魂，譜出影史最經典的英倫戀曲。',
                reasonTemplate: '【{ings}】調出了極致優雅的英倫古典心動！晨霧中大步走來的達西先生與壁爐旁的書信時光，是裹著毛毯重溫一百遍依然怦然心動的浪漫神作。'
            },
            {
                id: 'ghosts_series',
                titleZh: 'GHOSTS (鬼屋歡樂送)',
                titleEn: 'Ghosts',
                type: '影集 (多季)',
                category: 'series',
                isCustom: true,
                isChristmas: true,
                year: 2021,
                festiveLevel: 4,
                emoji: '🏚️',
                gradient: 'linear-gradient(135deg, #4338CA 0%, #D97706 100%)',
                tags: ['私藏必看', '爆笑鬼屋', '超自然喜劇', '溫馨群像'],
                ingredients: ['witch_herbs', 'popping_candy', 'hearth_pages', 'christmas_bell'],
                synopsis: '一對年輕夫妻意外繼承了鄉間古老大宅，卻發現屋裡住滿來自維京時代、咆哮二零年代、童軍領袖等性格迥異的可愛鬼魂！每集20分鐘笑到流淚，聖誕特別集更是溫馨到不行。',
                reasonTemplate: '【{ings}】把古老鬼屋變成了世上最溫暖熱鬧的大家庭！這群雖然透明卻比活人還有愛的鬼魂室友，絕對是你冬夜裡最棒的快樂泉源！'
            },

            // --- 煉藥師精選推薦 (14部聖誕與溫馨好劇) ---
            {
                id: 'klaus',
                titleZh: '克勞斯：聖誕節的秘密',
                titleEn: 'Klaus',
                type: '動畫電影',
                category: 'movie',
                isCustom: false,
                isChristmas: true,
                year: 2019,
                festiveLevel: 5,
                emoji: '🛷',
                gradient: 'linear-gradient(135deg, #1E3A8A 0%, #B91C1C 100%)',
                tags: ['聖誕經典', '暖心催淚', '頂級手繪動畫'],
                ingredients: ['christmas_bell', 'cinnamon_cocoa', 'hearth_pages', 'antique_watch'],
                synopsis: '被流放到極圈冷漠小鎮的驕縱郵差，意外結識了隱居森林的神秘玩具工匠克勞斯。兩人聯手送出玩具，竟奇蹟般融化了小鎮百年的仇恨與寒冬。',
                reasonTemplate: '你投入的【{ings}】完美喚醒了聖誕節最純粹的善意！這部被譽為近年最神作的聖誕動畫，既有爆笑的郵差改造過程，更有讓人眼眶泛紅的溫暖奇蹟。'
            },
            {
                id: 'love_actually',
                titleZh: '愛是您·愛是我',
                titleEn: 'Love Actually',
                type: '電影',
                category: 'movie',
                isCustom: false,
                isChristmas: true,
                year: 2003,
                festiveLevel: 5,
                emoji: '💌',
                gradient: 'linear-gradient(135deg, #991B1B 0%, #D97706 100%)',
                tags: ['聖誕必看', '群像愛情', '英式幽默'],
                ingredients: ['rose_stardust', 'christmas_bell', 'reindeer_melody', 'cinnamon_cocoa'],
                synopsis: '聖誕節前夕的倫敦，十段交織的愛情與親情故事同步上演——從英國首相、過氣搖滾歌手到默默暗戀好友新娘的男子，愛其實無所不在。',
                reasonTemplate: '【{ings}】在鍋中交融出濃郁的倫敦冬日浪漫！沒有這部電影的聖誕節是不完整的，它用幽默又真摯的筆觸告訴你：愛能融化世間所有寒冷。'
            },
            {
                id: 'the_holiday',
                titleZh: '戀愛沒有假期',
                titleEn: 'The Holiday',
                type: '電影',
                category: 'movie',
                isCustom: false,
                isChristmas: true,
                year: 2006,
                festiveLevel: 5,
                emoji: '🏡',
                gradient: 'linear-gradient(135deg, #065F46 0%, #B45309 100%)',
                tags: ['換屋奇緣', '治癒浪漫', '冬日小屋'],
                ingredients: ['rose_stardust', 'cinnamon_cocoa', 'christmas_bell', 'hearth_pages'],
                synopsis: '兩位在感情中受挫的女子——住在洛杉磯豪宅的預告片剪輯師與住在英國雪景小屋的專欄作家，決定在聖誕假期交換住處，卻各自遇見了意想不到的暖心緣分。',
                reasonTemplate: '你挑選的【{ings}】熬出了最愜意的英國雪村壁爐氛圍！看著主角在異國小屋裡重新找回笑容與愛情，整顆心都會跟著變得軟綿綿。'
            },
            {
                id: 'home_alone',
                titleZh: '小鬼當家',
                titleEn: 'Home Alone',
                type: '電影',
                category: 'movie',
                isCustom: false,
                isChristmas: true,
                year: 1990,
                festiveLevel: 5,
                emoji: '🏠',
                gradient: 'linear-gradient(135deg, #B91C1C 0%, #15803D 100%)',
                tags: ['爆笑經典', '聖誕回憶', '機智整蠱'],
                ingredients: ['popping_candy', 'christmas_bell', 'cinnamon_cocoa', 'candy_cane'],
                synopsis: '8歲的凱文在聖誕假期意外被粗心的家人獨自留在家中，面對兩個蠢賊上門光顧，他運用滿屋子的日常用品設下天羅地網，展開一場爆笑家居保衛戰！',
                reasonTemplate: '【{ings}】在鍋裡炸出了最經典的聖誕歡樂火花！無論看過幾次，凱文的機智機關與最後家人團聚的擁抱，永遠是冬夜裡最可靠的快樂源泉。'
            },
            {
                id: 'elf',
                titleZh: '精靈總動員',
                titleEn: 'Elf',
                type: '電影',
                category: 'movie',
                isCustom: false,
                isChristmas: true,
                year: 2003,
                festiveLevel: 5,
                emoji: '🧝',
                gradient: 'linear-gradient(135deg, #15803D 0%, #EAB308 100%)',
                tags: ['無厘頭爆笑', '童心爆棚', '聖誕精神'],
                ingredients: ['popping_candy', 'candy_cane', 'christmas_bell', 'witch_herbs'],
                synopsis: '人類孤兒巴弟誤闖北極被聖誕精靈養大，長大後身高一米九的他決定前往紐約尋找冷漠的親生父親，用超乎常人的聖誕熱情融化整座大蘋果！',
                reasonTemplate: '你加入的【{ings}】釋放了 200% 的純真快樂！巴弟把糖漿當義大利麵醬吃的傻氣與真誠，絕對能瞬間驅散你一整年的疲憊與烏雲。'
            },
            {
                id: 'polar_express',
                titleZh: '北極特快車',
                titleEn: 'The Polar Express',
                type: '動畫電影',
                category: 'movie',
                isCustom: false,
                isChristmas: true,
                year: 2004,
                festiveLevel: 5,
                emoji: '🚂',
                gradient: 'linear-gradient(135deg, #1E1B4B 0%, #0369A1 100%)',
                tags: ['奇幻冒險', '相信奇蹟', '冬夜列車'],
                ingredients: ['christmas_bell', 'reindeer_melody', 'antique_watch', 'cinnamon_cocoa'],
                synopsis: '聖誕夜裡，一個開始懷疑聖誕老人是否存在的男孩，在家門口搭上了一列神秘的蒸氣火車，與一群孩子踏上前往北極的奇幻冒險之旅。',
                reasonTemplate: '【{ings}】化作了通往北極的銀色車票！只要你還聽得見馴鹿鈴鐺的清脆聲響，這趟充滿熱可可與雪夜星光的列車就會為你停靠。'
            },
            {
                id: 'christmas_prince',
                titleZh: '聖誕王子',
                titleEn: 'A Christmas Prince',
                type: '電影',
                category: 'movie',
                isCustom: false,
                isChristmas: true,
                year: 2017,
                festiveLevel: 5,
                emoji: '👑',
                gradient: 'linear-gradient(135deg, #BE185D 0%, #D97706 100%)',
                tags: ['聖誕童話', '皇室愛情', '無腦甜寵'],
                ingredients: ['rose_stardust', 'christmas_bell', 'cinnamon_cocoa'],
                synopsis: '年輕美國記者在聖誕節前夕被派往歐洲小國採訪即將繼位的皇室王子，卻陰錯陽差被誤認為小公主的家庭教師，就此住進白雪皚皚的皇宮並捲入浪漫情緣。',
                reasonTemplate: '【{ings}】烘焙出了充滿白雪城堡與聖誕市集的童話甜點！輕鬆無負擔的劇情加上滿滿聖誕裝飾，最適合配著熱可可放空享受。'
            },
            {
                id: 'dash_and_lily',
                titleZh: '戀愛挑戰書',
                titleEn: 'Dash & Lily',
                type: '影集 (1季)',
                category: 'series',
                isCustom: false,
                isChristmas: true,
                year: 2020,
                festiveLevel: 5,
                emoji: '📕',
                gradient: 'linear-gradient(135deg, #BE123C 0%, #1E293B 100%)',
                tags: ['紐約聖誕', '青春純愛', '書店奇緣'],
                ingredients: ['candy_cane', 'rose_stardust', 'christmas_bell', 'cinnamon_cocoa'],
                synopsis: '厭世毒舌男孩達許與熱愛聖誕節的樂觀女孩莉莉，透過留在紐約書店書架上的一本紅色筆記本互相傳遞謎題與挑戰，在冬日街頭展開一場浪漫尋愛之旅。',
                reasonTemplate: '【{ings}】調配出了專屬於冬日紐約的青春悸動！每集不到30分鐘，節奏輕快甜而不膩，充滿聖誕燈飾與書店香氣，讓人忍不住一口氣追完。'
            },
            {
                id: 'ted_lasso',
                titleZh: '泰德拉索：錯棚教練趣事多',
                titleEn: 'Ted Lasso',
                type: '影集 (3季)',
                category: 'series',
                isCustom: false,
                isChristmas: false,
                year: 2020,
                festiveLevel: 4,
                emoji: '⚽',
                gradient: 'linear-gradient(135deg, #1D4ED8 0%, #CA8A04 100%)',
                tags: ['神級療癒', '正能量爆棚', '暖心喜劇'],
                ingredients: ['cinnamon_cocoa', 'popping_candy', 'hearth_pages'],
                synopsis: '一位對英式足球一竅不通的美國美式足球教練，被聘請到英國執教英超球隊。他用無比樂觀的幽默感與親手烤的小餅乾，逐漸融化了全隊與整座城市的冷漠（還有超讚的聖誕特別集！）。',
                reasonTemplate: '你放入的【{ings}】完美對應了泰德教練的秘密餅乾配方！這部橫掃艾美獎的滿分暖心神劇，就像冬夜裡最燙口的一杯熱可可，治癒所有低潮。'
            },
            {
                id: 'paddington_2',
                titleZh: '柏靈頓熊熊出任務',
                titleEn: 'Paddington 2',
                type: '電影',
                category: 'movie',
                isCustom: false,
                isChristmas: false,
                year: 2017,
                festiveLevel: 3,
                emoji: '🧸',
                gradient: 'linear-gradient(135deg, #B45309 0%, #1E40AF 100%)',
                tags: ['爛番茄滿分', '萌寵治癒', '英倫童話'],
                ingredients: ['fluffy_paw', 'cinnamon_cocoa', 'popping_candy', 'antique_watch'],
                synopsis: '善良有禮貌的柏靈頓熊為了買一本立體書送給露西嬸嬸當生日禮物，努力打工卻意外捲入竊案被關進監獄，結果他用自製橘子果醬感化了整座監獄的惡霸！',
                reasonTemplate: '【{ings}】在鍋中熬出了世上最純粹的良善與橘子果醬香氣！這部被公認為影史最治癒的電影，能讓最堅硬的心也瞬間融化。'
            },
            {
                id: 'spy_x_family',
                titleZh: '間諜家家酒',
                titleEn: 'SPY × FAMILY',
                type: '動畫影集',
                category: 'series',
                isCustom: false,
                isChristmas: false,
                year: 2022,
                festiveLevel: 3,
                emoji: '🥜',
                gradient: 'linear-gradient(135deg, #065F46 0%, #E11D48 100%)',
                tags: ['爆笑日常', '偽裝家庭', '安妮亞與彭德'],
                ingredients: ['popping_candy', 'fluffy_paw', 'candy_cane', 'cinnamon_cocoa'],
                synopsis: '頂尖間諜「黃昏」、女殺手「約兒」、讀心術少女「安妮亞」與能預知未來的超大白狗「彭德」，組成爆笑偽裝家庭，在雞飛狗跳的日常中產生了比血緣更深的羈絆。',
                reasonTemplate: '【{ings}】在鍋裡冒出了「哇庫哇庫」的快樂泡泡！看著安妮亞與大狗狗彭德的可愛互動，保證讓你從頭笑到尾！'
            },
            {
                id: 'the_good_place',
                titleZh: '良善之地',
                titleEn: 'The Good Place',
                type: '影集 (4季)',
                category: 'series',
                isCustom: false,
                isChristmas: false,
                year: 2016,
                festiveLevel: 3,
                emoji: '🍦',
                gradient: 'linear-gradient(135deg, #0284C7 0%, #10B981 100%)',
                tags: ['奇幻哲學', '神級反轉', '爆笑暖心'],
                ingredients: ['witch_herbs', 'popping_candy', 'hearth_pages', 'candy_cane'],
                synopsis: '生前自私毒舌的艾莉諾死後意外被送進天堂般的「良善之地」，為了不被發現自己其實送錯地方，她只好拜託靈魂伴侶哲學教授教她如何當個好人，卻揭開了驚天大秘密！',
                reasonTemplate: '【{ings}】熬出了腦洞大開又充滿善意的來世奇幻喜劇！節奏明快、反轉不斷，在爆笑之餘還會讓你對人性與友誼產生滿滿的溫暖。'
            },
            {
                id: 'brooklyn_99',
                titleZh: '荒唐分局',
                titleEn: 'Brooklyn Nine-Nine',
                type: '影集 (8季)',
                category: 'series',
                isCustom: false,
                isChristmas: false,
                year: 2013,
                festiveLevel: 2,
                emoji: '🚔',
                gradient: 'linear-gradient(135deg, #1E3A8A 0%, #F59E0B 100%)',
                tags: ['無腦爆笑', '職場喜劇', '超暖團隊'],
                ingredients: ['popping_candy', 'candy_cane', 'cinnamon_cocoa'],
                synopsis: '紐約布魯克林第99分局裡，一群個性鮮明的警探與面癱卻內心戲超足的霍特局長，每天在辦案之餘上演無數荒唐爆笑卻又無比有愛的日常！',
                reasonTemplate: '【{ings}】產生了核彈級的快樂化學反應！每集20分鐘毫無冷場，99分局的夥伴們就像你最靠譜的朋友，隨時準備好逗你大笑。'
            },
            {
                id: 'walter_mitty',
                titleZh: '白日夢冒險王',
                titleEn: 'The Secret Life of Walter Mitty',
                type: '電影',
                category: 'movie',
                isCustom: false,
                isChristmas: false,
                year: 2013,
                festiveLevel: 3,
                emoji: '🏔️',
                gradient: 'linear-gradient(135deg, #0369A1 0%, #F59E0B 100%)',
                tags: ['治癒冒險', '絕美風景', '勇敢追夢'],
                ingredients: ['antique_watch', 'reindeer_melody', 'rose_stardust', 'hearth_pages'],
                synopsis: '平凡內向的底片資產管理員華特，平時總愛做白日夢，直到為了尋找一張遺失的關鍵底片，他踏上前往格陵蘭、冰島與喜馬拉雅山的真實奇幻冒險！',
                reasonTemplate: '【{ings}】化作了一張飛往冰島極光與雪山的機票！伴隨震撼人心的配樂，這部電影會點燃你心底對生活與冒險的熱情火花。'
            }
        ];

        // ==========================================
        // 3. 應用程式狀態管理
        // ==========================================
        let selectedIngredients = [];
        let isBrewing = false;
        let soundEnabled = true;
        let currentRecommended = null;
        let currentRunnerUps = [];
        let watchlist = JSON.parse(localStorage.getItem('winter_potion_watchlist') || '[]');
        let typingTimer = null;

        const STORY_CONTENT = "冰封女巫的永冬咒語籠罩了整座城鎮，壁爐的火光日漸微弱……唯有集結人們心中最溫暖的記憶，在古老煉藥鍋中熬煮出『暖心影劇魔藥』，才能融化寒冰、喚醒冬日的奇蹟！身為見習魔藥師的你，請挑選喜愛的魔法食材投入大鍋，為自己熬煮一部能溫暖整個冬夜的專屬好劇吧！";

        // ==========================================
        // 4. Web Audio API 魔法音效合成器 (無需外部檔案)
        // ==========================================
        const AudioEngine = {
            ctx: null,
            init() {
                if (!this.ctx) {
                    const AudioCtx = window.AudioContext || window.webkitAudioContext;
                    if (AudioCtx) this.ctx = new AudioCtx();
                }
                if (this.ctx && this.ctx.state === 'suspended') {
                    this.ctx.resume();
                }
            },
            playPlop() {
                if (!soundEnabled) return;
                try {
                    this.init();
                    const now = this.ctx.currentTime;
                    const osc = this.ctx.createOscillator();
                    const gain = this.ctx.createGain();
                    osc.type = 'sine';
                    osc.frequency.setValueAtTime(220, now);
                    osc.frequency.exponentialRampToValueAtTime(580, now + 0.14);
                    gain.gain.setValueAtTime(0.22, now);
                    gain.gain.exponentialRampToValueAtTime(0.01, now + 0.16);
                    osc.connect(gain);
                    gain.connect(this.ctx.destination);
                    osc.start(now);
                    osc.stop(now + 0.17);
                } catch (e) {}
            },
            playBubbleLoop() {
                if (!soundEnabled) return;
                try {
                    this.init();
                    for (let i = 0; i < 6; i++) {
                        setTimeout(() => {
                            if (!soundEnabled) return;
                            const now = this.ctx.currentTime;
                            const osc = this.ctx.createOscillator();
                            const gain = this.ctx.createGain();
                            osc.type = 'triangle';
                            const baseFreq = 260 + Math.random() * 240;
                            osc.frequency.setValueAtTime(baseFreq, now);
                            osc.frequency.exponentialRampToValueAtTime(baseFreq * 1.6, now + 0.12);
                            gain.gain.setValueAtTime(0.12, now);
                            gain.gain.exponentialRampToValueAtTime(0.005, now + 0.13);
                            osc.connect(gain);
                            gain.connect(this.ctx.destination);
                            osc.start(now);
                            osc.stop(now + 0.14);
                        }, i * 240);
                    }
                } catch (e) {}
            },
            playMagicChord() {
                if (!soundEnabled) return;
                try {
                    this.init();
                    const notes = [523.25, 659.25, 783.99, 1046.50, 1318.51]; // C5 大九和弦夢幻音階
                    notes.forEach((freq, idx) => {
                        setTimeout(() => {
                            const now = this.ctx.currentTime;
                            const osc = this.ctx.createOscillator();
                            const gain = this.ctx.createGain();
                            osc.type = 'sine';
                            osc.frequency.setValueAtTime(freq, now);
                            gain.gain.setValueAtTime(0.14, now);
                            gain.gain.exponentialRampToValueAtTime(0.001, now + 0.85);
                            osc.connect(gain);
                            gain.connect(this.ctx.destination);
                            osc.start(now);
                            osc.stop(now + 0.86);
                        }, idx * 85);
                    });
                } catch (e) {}
            }
        };

        function toggleSound() {
            soundEnabled = !soundEnabled;
            document.getElementById('soundIcon').textContent = soundEnabled ? '🔊' : '🔇';
            showToast(soundEnabled ? '已開啟煉藥室魔法音效' : '已切換為靜音模式');
        }

        // ==========================================
        // 5. 前情提要打字機與場景切換
        // ==========================================
        function playPrologueTyping() {
            const el = document.getElementById('storyText');
            el.textContent = '';
            let idx = 0;
            clearInterval(typingTimer);
            typingTimer = setInterval(() => {
                if (idx < STORY_CONTENT.length) {
                    el.textContent += STORY_CONTENT.charAt(idx);
                    idx++;
                } else {
                    clearInterval(typingTimer);
                }
            }, 32);
        }

        function showPrologue() {
            document.getElementById('studioSection').classList.add('hidden');
            document.getElementById('resultSection').classList.add('hidden');
            document.getElementById('prologueSection').classList.remove('hidden');
            playPrologueTyping();
        }

        function enterStudio() {
            AudioEngine.init();
            AudioEngine.playPlop();
            clearInterval(typingTimer);
            document.getElementById('prologueSection').classList.add('hidden');
            document.getElementById('resultSection').classList.add('hidden');
            document.getElementById('studioSection').classList.remove('hidden');
            renderPantry();
            updateCauldronVisuals();
        }

        // ==========================================
        // 6. 食材櫃渲染與大鍋雙模式互動 (點擊 & 拖曳)
        // ==========================================
        function renderPantry() {
            const grid = document.getElementById('pantryGrid');
            grid.innerHTML = INGREDIENTS.map(ing => {
                const isSelected = selectedIngredients.some(item => item.id === ing.id);
                return `
                    <div id="ing-card-${ing.id}"
                         draggable="true"
                         ondragstart="handleDragStart(event, '${ing.id}')"
                         onclick="toggleIngredient('${ing.id}', event)"
                         class="ingredient-card ${isSelected ? 'selected' : ''} cursor-pointer rounded-2xl p-3.5 bg-midnight/65 border border-white/15 flex items-start gap-3 relative">
                        <div class="w-11 h-11 rounded-xl flex items-center justify-center text-2xl shrink-0 shadow-inner"
                             style="background: ${ing.color}28; border: 1px solid ${ing.color}66;">
                            ${ing.emoji}
                        </div>
                        <div class="flex-1 min-w-0">
                            <div class="flex items-center justify-between gap-1">
                                <h4 class="font-bold text-sm text-starlight truncate">${ing.name}</h4>
                                ${isSelected ? '<span class="text-xs text-emerald-300 font-bold shrink-0">✓ 鍋中</span>' : ''}
                            </div>
                            <span class="inline-block text-[11px] font-medium px-2 py-0.5 rounded-md mt-0.5 mb-1"
                                  style="background: ${ing.color}30; color: #FDE68A;">
                                ${ing.tag}
                            </span>
                            <p class="text-xs text-slate-300/90 leading-snug line-clamp-2">${ing.desc}</p>
                        </div>
                    </div>
                `;
            }).join('');
        }

        // 點擊投入 / 取出食材
        function toggleIngredient(id, event) {
            if (isBrewing) return;
            const existingIdx = selectedIngredients.findIndex(item => item.id === id);

            if (existingIdx > -1) {
                selectedIngredients.splice(existingIdx, 1);
                AudioEngine.playPlop();
                renderPantry();
                updateCauldronVisuals();
                return;
            }

            if (selectedIngredients.length >= 4) {
                showToast('大鍋最多只能容納 4 種魔法元素喔！請先撈出一樣或直接開始熬煮。', '⚠️');
                return;
            }

            const ingredient = INGREDIENTS.find(item => item.id === id);
            if (!ingredient) return;

            // 觸發飛入大鍋視覺粒子
            if (event && event.currentTarget) {
                animateFlyToCauldron(event.currentTarget, ingredient.emoji);
            }

            selectedIngredients.push(ingredient);
            AudioEngine.playPlop();
            renderPantry();
            updateCauldronVisuals();
        }

        // 拋物線飛入大鍋動畫
        function animateFlyToCauldron(sourceEl, emoji) {
            const srcRect = sourceEl.getBoundingClientRect();
            const potRect = document.getElementById('cauldronDropZone').getBoundingClientRect();

            const flyer = document.createElement('div');
            flyer.className = 'flying-emoji';
            flyer.textContent = emoji;
            flyer.style.left = `${srcRect.left + srcRect.width / 2 - 16}px`;
            flyer.style.top = `${srcRect.top + srcRect.height / 2 - 16}px`;
            document.body.appendChild(flyer);

            requestAnimationFrame(() => {
                flyer.style.left = `${potRect.left + potRect.width / 2 - 16}px`;
                flyer.style.top = `${potRect.top + potRect.height * 0.38}px`;
                flyer.style.transform = 'scale(0.4) rotate(360deg)';
                flyer.style.opacity = '0.2';
            });

            setTimeout(() => {
                flyer.remove();
            }, 660);
        }

        // HTML5 拖曳支援
        function handleDragStart(event, id) {
            event.dataTransfer.setData('text/plain', id);
        }

        function handleDragOver(event) {
            event.preventDefault();
            document.getElementById('cauldronDropZone').classList.add('cauldron-drop-active');
        }

        function handleDragLeave(event) {
            document.getElementById('cauldronDropZone').classList.remove('cauldron-drop-active');
        }

        function handleDrop(event) {
            event.preventDefault();
            document.getElementById('cauldronDropZone').classList.remove('cauldron-drop-active');
            const id = event.dataTransfer.getData('text/plain');
            if (!id) return;

            const alreadyIn = selectedIngredients.some(item => item.id === id);
            if (alreadyIn) {
                showToast('這個元素已經在鍋子裡沸騰囉！', '✨');
                return;
            }
            toggleIngredient(id, null);
        }

        // 隨機靈感咒
        function randomMagicDrop() {
            if (isBrewing) return;
            const shuffled = [...INGREDIENTS].sort(() => Math.random() - 0.5);
            selectedIngredients = shuffled.slice(0, 3);
            AudioEngine.playMagicChord();
            renderPantry();
            updateCauldronVisuals();
            showToast('✨ 靈感咒語施展成功！已為你隨機投入 3 種冬日元素', '🪄');
        }

        function clearCauldron() {
            if (isBrewing) return;
            selectedIngredients = [];
            AudioEngine.playPlop();
            renderPantry();
            updateCauldronVisuals();
        }

        // 更新大鍋液體顏色、已選膠囊與按鈕狀態
        function updateCauldronVisuals() {
            const count = selectedIngredients.length;
            document.getElementById('ingredientCountBadge').textContent = `已投入 ${count} / 4 種元素`;

            // 更新大鍋液面漸層色彩
            const stop1 = document.getElementById('liquidStop1');
            const stop2 = document.getElementById('liquidStop2');
            const stop3 = document.getElementById('liquidStop3');
            const aura = document.getElementById('cauldronAura');

            if (count === 0) {
                stop1.setAttribute('stop-color', '#0EA5E9');
                stop2.setAttribute('stop-color', '#38BDF8');
                stop3.setAttribute('stop-color', '#7DD3FC');
                aura.style.background = '#38BDF8';
            } else if (count === 1) {
                const c1 = selectedIngredients[0].color;
                stop1.setAttribute('stop-color', c1);
                stop2.setAttribute('stop-color', c1);
                stop3.setAttribute('stop-color', '#FFF3B0');
                aura.style.background = c1;
            } else {
                const c1 = selectedIngredients[0].color;
                const c2 = selectedIngredients[1].color;
                const c3 = selectedIngredients[count - 1].color;
                stop1.setAttribute('stop-color', c1);
                stop2.setAttribute('stop-color', c2);
                stop3.setAttribute('stop-color', c3);
                aura.style.background = c2;
            }

            // 更新鍋中膠囊列表
            const pillsContainer = document.getElementById('selectedPillsContainer');
            if (count === 0) {
                pillsContainer.innerHTML = `<span class="text-xs text-slate-400 italic">大鍋目前只有清泉水，快丟入食材吧！</span>`;
            } else {
                pillsContainer.innerHTML = selectedIngredients.map(ing => `
                    <button onclick="toggleIngredient('${ing.id}', null)"
                            class="px-3 py-1 rounded-full text-xs font-bold flex items-center gap-1.5 bg-white/15 hover:bg-red-500/30 text-starlight border border-starlight/30 transition"
                            title="點擊撈出">
                        <span>${ing.emoji}</span>
                        <span>${ing.name}</span>
                        <span class="text-[10px] opacity-75">✕</span>
                    </button>
                `).join('');
            }

            // 更新按鈕狀態
            const clearBtn = document.getElementById('clearBtn');
            const brewBtn = document.getElementById('brewBtn');
            const brewBtnText = document.getElementById('brewBtnText');

            clearBtn.disabled = count === 0;
            if (count < 2) {
                brewBtn.disabled = true;
                brewBtnText.textContent = `請至少放入 2 種食材 (還差 ${2 - count} 種)`;
            } else {
                brewBtn.disabled = false;
                brewBtnText.textContent = `開始熬煮暖心魔藥！(${count}種配方)`;
            }
        }

        // ==========================================
        // 7. 魔藥熬煮演算法與結果揭曉
        // ==========================================
        function brewPotion() {
            if (isBrewing || selectedIngredients.length < 2) return;
            isBrewing = true;

            const cauldronSvg = document.getElementById('cauldronSvg');
            const overlay = document.getElementById('brewingOverlay');
            cauldronSvg.classList.add('brewing-shake');
            overlay.classList.remove('hidden');

            AudioEngine.playBubbleLoop();

            // 1.5 秒沸騰特效後揭曉專屬好劇
            setTimeout(() => {
                cauldronSvg.classList.remove('brewing-shake');
                overlay.classList.add('hidden');
                isBrewing = false;

                AudioEngine.playMagicChord();
                calculateAndRevealRecommendation();
            }, 1550);
        }

        function calculateAndRevealRecommendation() {
            const selectedIds = selectedIngredients.map(i => i.id);

            // 計算每部影劇與投入食材的契合度分數
            const scoredMedia = MEDIA_DATABASE.map(media => {
                let matchScore = 0;
                media.ingredients.forEach(reqIng => {
                    if (selectedIds.includes(reqIng)) {
                        matchScore += 10;
                    }
                });
                // 若有選聖誕鈴鐺，聖誕作品額外加分
                if (selectedIds.includes('christmas_bell') && media.isChristmas) {
                    matchScore += 5;
                }
                // 加入微小隨機擾動，讓相同組合偶爾也能探索同等級驚喜
                matchScore += Math.random() * 3.5;
                return { ...media, matchScore };
            });

            // 依分數由高到低排序
            scoredMedia.sort((a, b) => b.matchScore - a.matchScore);

            currentRecommended = scoredMedia[0];
            currentRunnerUps = scoredMedia.slice(1, 4);

            renderResultCard(currentRecommended, currentRunnerUps);

            document.getElementById('studioSection').classList.add('hidden');
            document.getElementById('resultSection').classList.remove('hidden');
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        function renderResultCard(media, runnerUps) {
            // 動態組合專屬魔藥名稱
            const part1 = selectedIngredients[0]?.potNamePart || '冬夜星光';
            const part2 = selectedIngredients[1]?.potNamePart || '暖爐奇蹟';
            document.getElementById('resultPotionName').textContent = `「${part1} × ${part2}・解咒魔藥」`;

            // 左側視覺海報卡
            const poster = document.getElementById('posterArtwork');
            poster.style.background = media.gradient;
            document.getElementById('posterTypeBadge').textContent = `${media.isChristmas ? '🎄' : '✨'} ${media.type}`;
            document.getElementById('posterYear').textContent = media.year;
            document.getElementById('posterMainEmoji').textContent = media.emoji;
            document.getElementById('posterTitleZh').textContent = media.titleZh;
            document.getElementById('posterTitleEn').textContent = media.titleEn;
            document.getElementById('posterFestiveStars').textContent = '🔥'.repeat(media.festiveLevel);

            // 右側詳細文字
            const customBadgeHtml = media.isCustom
                ? `<span class="px-2.5 py-0.5 rounded-md text-xs font-bold bg-amber-500/25 text-amber-950 border border-amber-700/40">✨ 煉藥師私藏片單</span>`
                : '';

            document.getElementById('mediaTagsContainer').innerHTML = customBadgeHtml + media.tags.map(tag => `
                <span class="px-2.5 py-0.5 rounded-md text-xs font-bold bg-cranberry/15 text-cranberry">
                    #${tag}
                </span>
            `).join('');

            document.getElementById('resultMainTitle').textContent = media.titleZh;
            document.getElementById('resultSubTitle').textContent = `${media.titleEn} (${media.year}・${media.type})`;
            document.getElementById('resultSynopsis').textContent = media.synopsis;

            // 組合推薦理由
            const ingNames = selectedIngredients.map(i => i.name).join('、');
            document.getElementById('resultReason').textContent = media.reasonTemplate.replace('{ings}', ingNames);

            // 更新收藏按鈕狀態
            updateSaveButtonState(media.id);

            // 渲染 3 部備選推薦
            const runnerGrid = document.getElementById('runnerUpGrid');
            runnerGrid.innerHTML = runnerUps.map(item => `
                <div onclick="switchToRunnerUp('${item.id}')"
                     class="p-3.5 rounded-2xl bg-white/70 hover:bg-white border border-amber-900/15 hover:border-cranberry/50 transition cursor-pointer flex items-center gap-3 shadow-sm">
                    <div class="w-11 h-11 rounded-xl flex items-center justify-center text-xl shrink-0 text-white shadow"
                         style="background: ${item.gradient};">
                        ${item.emoji}
                    </div>
                    <div class="min-w-0 flex-1">
                        <div class="flex items-center gap-1">
                            <h6 class="font-bold text-sm text-stone-900 truncate">${item.titleZh}</h6>
                        </div>
                        <p class="text-[11px] text-stone-600 truncate mt-0.5">${item.isCustom ? '✨私藏・' : ''}${item.type}</p>
                    </div>
                    <span class="text-xs font-bold text-cranberry shrink-0">查看 →</span>
                </div>
            `).join('');
        }

        function switchToRunnerUp(mediaId) {
            const target = MEDIA_DATABASE.find(m => m.id === mediaId);
            if (!target) return;
            const others = MEDIA_DATABASE.filter(m => m.id !== mediaId).slice(0, 3);
            currentRecommended = target;
            currentRunnerUps = others;
            renderResultCard(currentRecommended, currentRunnerUps);
            AudioEngine.playPlop();
        }

        function resetToStudio() {
            selectedIngredients = [];
            renderPantry();
            updateCauldronVisuals();
            document.getElementById('resultSection').classList.add('hidden');
            document.getElementById('studioSection').classList.remove('hidden');
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        // ==========================================
        // 8. 我的冬日片單魔導書 (Watchlist CRUD & 複製)
        // ==========================================
        function toggleSaveToWatchlist() {
            if (!currentRecommended) return;
            const idx = watchlist.findIndex(item => item.id === currentRecommended.id);
            if (idx > -1) {
                watchlist.splice(idx, 1);
                showToast('已從冬日片單魔導書移除');
            } else {
                const potionTitle = document.getElementById('resultPotionName').textContent;
                watchlist.push({
                    id: currentRecommended.id,
                    titleZh: currentRecommended.titleZh,
                    titleEn: currentRecommended.titleEn,
                    type: currentRecommended.type,
                    year: currentRecommended.year,
                    emoji: currentRecommended.emoji,
                    potionName: potionTitle
                });
                showToast(`✨ 已將《${currentRecommended.titleZh}》收藏至片單！`);
                AudioEngine.playMagicChord();
            }
            localStorage.setItem('winter_potion_watchlist', JSON.stringify(watchlist));
            updateWatchlistBadge();
            updateSaveButtonState(currentRecommended.id);
        }

        function updateSaveButtonState(mediaId) {
            const isSaved = watchlist.some(item => item.id === mediaId);
            const icon = document.getElementById('saveWatchlistIcon');
            const text = document.getElementById('saveWatchlistText');
            const btn = document.getElementById('saveWatchlistBtn');
            if (!icon || !text || !btn) return;
            if (isSaved) {
                icon.textContent = '🌟';
                text.textContent = '已收藏至魔導書';
                btn.classList.remove('bg-cranberry', 'hover:bg-red-700');
                btn.classList.add('bg-pine', 'hover:bg-emerald-800');
            } else {
                icon.textContent = '⭐';
                text.textContent = '收藏至冬日片單';
                btn.classList.add('bg-cranberry', 'hover:bg-red-700');
                btn.classList.remove('bg-pine', 'hover:bg-emerald-800');
            }
        }

        function updateWatchlistBadge() {
            const badge = document.getElementById('watchlistBadge');
            if (badge) badge.textContent = watchlist.length;
        }

        window.toggleWatchlistModal = function () {
            const modal = document.getElementById('watchlistModal');
            if (!modal) return;
            if (modal.classList.contains('hidden')) {
                renderWatchlistItems();
                modal.classList.remove('hidden');
                modal.classList.add('flex');
            } else {
                modal.classList.add('hidden');
                modal.classList.remove('flex');
            }
        };

        function renderWatchlistItems() {
            const container = document.getElementById('watchlistContainer');
            if (!container) return;
            if (watchlist.length === 0) {
                container.innerHTML = `
                    <div class="text-center py-10 text-amber-200/60">
                        <div class="text-4xl mb-2">📜</div>
                        <p class="text-sm">你的魔導書目前還是空白的喔！</p>
                        <p class="text-xs mt-1">快去大鍋熬煮魔藥，把喜歡的影劇收藏進來吧。</p>
                    </div>
                `;
                return;
            }
            container.innerHTML = watchlist.map(item => `
                <div class="flex items-center justify-between gap-3 p-3.5 rounded-2xl bg-midnight/80 border border-white/15">
                    <div class="flex items-center gap-3 min-w-0">
                        <span class="text-2xl shrink-0">${item.emoji}</span>
                        <div class="min-w-0">
                            <h5 class="font-bold text-sm text-starlight truncate">${item.titleZh} <span class="text-xs font-normal text-slate-400">(${item.year})</span></h5>
                            <p class="text-xs text-amber-200/75 truncate">配方：${item.potionName}・${item.type}</p>
                        </div>
                    </div>
                    <button onclick="removeWatchlistItem('${item.id}')" class="px-2.5 py-1.5 rounded-lg bg-white/10 hover:bg-red-500/30 text-xs text-red-200 shrink-0 transition">
                        移除
                    </button>
                </div>
            `).join('');
        }

        window.removeWatchlistItem = function (id) {
            watchlist = watchlist.filter(item => item.id !== id);
            localStorage.setItem('winter_potion_watchlist', JSON.stringify(watchlist));
            updateWatchlistBadge();
            renderWatchlistItems();
            if (currentRecommended && currentRecommended.id === id) {
                updateSaveButtonState(id);
            }
        };

        window.copyWatchlistToClipboard = function () {
            if (watchlist.length === 0) {
                showToast('片單還是空的，先去熬煮幾部好劇吧！');
                return;
            }
            const lines = watchlist.map((item, i) => `${i + 1}. 《${item.titleZh}》(${item.type}, ${item.year}) - ${item.potionName}`);
            const text = `❄️ 我的冬夜煉藥室專屬片單：\n${lines.join('\n')}`;
            copyTextFallback(text);
        };

        function shareCurrentResult() {
            if (!currentRecommended) return;
            const potionTitle = document.getElementById('resultPotionName').textContent;
            const text = `🧪 我在【冬夜煉藥室】熬出了 ${potionTitle}！\n推薦冬日好劇：《${currentRecommended.titleZh}》(${currentRecommended.titleEn}) ❄️🎄`;
            copyTextFallback(text);
        }

        // ==========================================
        // 8.5 魔導書全圖鑑檢視與篩選
        // ==========================================
        window.toggleCatalogModal = function () {
            const modal = document.getElementById('catalogModal');
            if (!modal) return;
            if (modal.classList.contains('hidden')) {
                window.filterCatalog('all');
                modal.classList.remove('hidden');
                modal.classList.add('flex');
            } else {
                modal.classList.add('hidden');
                modal.classList.remove('flex');
            }
        };

        window.filterCatalog = function (filterType) {
            document.querySelectorAll('.catalog-tab').forEach(btn => {
                if (btn.dataset.filter === filterType) {
                    btn.classList.remove('bg-white/10', 'text-amber-100');
                    btn.classList.add('bg-starlight', 'text-midnight');
                } else {
                    btn.classList.add('bg-white/10', 'text-amber-100');
                    btn.classList.remove('bg-starlight', 'text-midnight');
                }
            });

            const filtered = MEDIA_DATABASE.filter(item => {
                if (filterType === 'all') return true;
                if (filterType === 'custom') return item.isCustom;
                if (filterType === 'christmas') return item.isChristmas;
                if (filterType === 'movie') return item.category === 'movie';
                if (filterType === 'series') return item.category === 'series';
                return true;
            });

            const container = document.getElementById('catalogGridContainer');
            if (!container) return;
            container.innerHTML = filtered.map(item => `
                <div class="p-4 rounded-2xl bg-midnight/75 border ${item.isCustom ? 'border-starlight/45' : 'border-white/10'} flex flex-col justify-between gap-2.5">
                    <div>
                        <div class="flex items-start justify-between gap-2">
                            <div class="flex items-center gap-2.5 min-w-0">
                                <span class="text-2xl shrink-0">${item.emoji}</span>
                                <div class="min-w-0">
                                    <h4 class="font-bold text-base text-starlight truncate">${item.titleZh}</h4>
                                    <p class="text-xs text-slate-300 truncate">${item.titleEn} (${item.year}・${item.type})</p>
                                </div>
                            </div>
                            ${item.isCustom ? '<span class="px-2 py-0.5 rounded-full text-[10px] font-bold bg-starlight/20 text-starlight border border-starlight/40 shrink-0">✨ 你的片單</span>' : ''}
                        </div>
                        <p class="text-xs text-amber-50/80 mt-2 line-clamp-2 leading-relaxed">${item.synopsis}</p>
                    </div>
                    <div class="flex items-center justify-between pt-2 border-t border-white/10">
                        <div class="flex flex-wrap gap-1">
                            ${item.tags.slice(0, 2).map(t => `<span class="text-[10px] px-2 py-0.5 rounded bg-white/10 text-amber-200">#${t}</span>`).join('')}
                        </div>
                        <button onclick="quickInspectFromCatalog('${item.id}')" class="text-xs font-bold text-starlight hover:underline">
                            查看處方箋 →
                        </button>
                    </div>
                </div>
            `).join('');
        };

        window.quickInspectFromCatalog = function (mediaId) {
            const target = MEDIA_DATABASE.find(m => m.id === mediaId);
            if (!target) return;
            window.toggleCatalogModal();
            selectedIngredients = target.ingredients
                .map(id => INGREDIENTS.find(ing => ing.id === id))
                .filter(Boolean);
            currentRecommended = target;
            currentRunnerUps = MEDIA_DATABASE.filter(m => m.id !== mediaId).slice(0, 3);
            renderResultCard(currentRecommended, currentRunnerUps);
            document.getElementById('prologueSection').classList.add('hidden');
            document.getElementById('studioSection').classList.add('hidden');
            document.getElementById('resultSection').classList.remove('hidden');
            if (typeof AudioEngine !== 'undefined' && AudioEngine.playPlop) {
                AudioEngine.playPlop();
            }
        };

        // 通用剪貼簿複製 (相容 iFrame 環境)
        function copyTextFallback(text) {
            const textarea = document.createElement('textarea');
            textarea.value = text;
            textarea.style.position = 'fixed';
            textarea.style.opacity = '0';
            document.body.appendChild(textarea);
            textarea.select();
            try {
                document.execCommand('copy');
                showToast('📋 已成功複製到剪貼簿！快分享給朋友一起追劇吧！');
            } catch (err) {
                showToast('複製失敗，請手動選取文字複製', '⚠️');
            }
            document.body.removeChild(textarea);
        }

        // Toast 通知顯示
        let toastTimeout = null;
        function showToast(msg, icon = '✨') {
            const toast = document.getElementById('toastMessage');
            document.getElementById('toastIcon').textContent = icon;
            document.getElementById('toastText').textContent = msg;
            toast.classList.remove('opacity-0', 'translate-y-2');
            toast.classList.add('opacity-100', 'translate-y-0');

            clearTimeout(toastTimeout);
            toastTimeout = setTimeout(() => {
                toast.classList.remove('opacity-100', 'translate-y-0');
                toast.classList.add('opacity-0', 'translate-y-2');
            }, 2800);
        }

        // ==========================================
        // 9. 背景飄雪粒子畫布引擎
        // ==========================================
        function initSnowCanvas() {
            const canvas = document.getElementById('snowCanvas');
            const ctx = canvas.getContext('2d');
            let width = canvas.width = window.innerWidth;
            let height = canvas.height = window.innerHeight;

            window.addEventListener('resize', () => {
                width = canvas.width = window.innerWidth;
                height = canvas.height = window.innerHeight;
            });

            const flakes = Array.from({ length: 65 }, () => ({
                x: Math.random() * width,
                y: Math.random() * height,
                r: Math.random() * 2.8 + 1,
                speedY: Math.random() * 0.8 + 0.3,
                speedX: (Math.random() - 0.5) * 0.4,
                opacity: Math.random() * 0.65 + 0.2
            }));

            function drawSnow() {
                ctx.clearRect(0, 0, width, height);
                flakes.forEach(f => {
                    ctx.beginPath();
                    ctx.arc(f.x, f.y, f.r, 0, Math.PI * 2);
                    ctx.fillStyle = `rgba(255, 250, 240, ${f.opacity})`;
                    ctx.fill();

                    f.y += f.speedY;
                    f.x += f.speedX;

                    if (f.y > height) {
                        f.y = -5;
                        f.x = Math.random() * width;
                    }
                    if (f.x > width) f.x = 0;
                    if (f.x < 0) f.x = width;
                });
                requestAnimationFrame(drawSnow);
            }
            drawSnow();
        }

        // ==========================================
        // 10. 頁面初始化啟動
        // ==========================================
        window.onload = function () {
            initSnowCanvas();
            updateWatchlistBadge();
            playPrologueTyping();
        };
    </script>
</body>
</html>
