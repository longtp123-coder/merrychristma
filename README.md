<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Giáng Sinh An Lành - Gửi Người Yêu Dấu</title>

    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>

    <!-- Google Fonts hỗ trợ tiếng Việt đẹp mắt -->
    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
    <link href="https://fonts.googleapis.com/css2?family=Be+Vietnam+Pro:wght@300;400;500;600;700&family=Dancing+Script:wght@600;700&family=Playfair+Display:ital,wght@0,600;0,700;1,600&family=Quicksand:wght@400;500;600;700&display=swap" rel="stylesheet" />

    <style>
        :root {
            --gold: #fcd34d;
            --gold-soft: #fde68a;
            --velvet-center: #8f1422;
            --velvet-mid: #5c0b15;
            --velvet-edge: #2b0308;
        }

        * {
            box-sizing: border-box;
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            margin: 0;
            padding: 0;
            min-height: 100vh;
            font-family: 'Quicksand', 'Be Vietnam Pro', sans-serif;
            color: #fff7ed;
            background: radial-gradient(circle at 50% 28%, var(--velvet-center) 0%, var(--velvet-mid) 52%, var(--velvet-edge) 100%);
            background-attachment: fixed;
            overflow-x: hidden;
            position: relative;
        }

        .font-script {
            font-family: 'Dancing Script', cursive;
        }

        .font-serif-vn {
            font-family: 'Playfair Display', serif;
        }

        .font-body-vn {
            font-family: 'Be Vietnam Pro', 'Quicksand', sans-serif;
        }

        /* Ánh sáng bokeh vàng ấm áp ở lớp nền */
        .bokeh-layer {
            position: fixed;
            inset: 0;
            pointer-events: none;
            z-index: 0;
            overflow: hidden;
        }

        .bokeh-dot {
            position: absolute;
            border-radius: 9999px;
            background: radial-gradient(circle, rgba(254, 240, 138, 0.5) 0%, rgba(251, 191, 36, 0.16) 45%, rgba(251, 191, 36, 0) 72%);
            filter: blur(2px);
            animation: bokehFloat var(--dur, 12s) ease-in-out infinite alternate;
            opacity: var(--op, 0.55);
        }

        @keyframes bokehFloat {
            0% {
                transform: translate3d(0, 0, 0) scale(0.95);
            }
            100% {
                transform: translate3d(var(--dx, 18px), var(--dy, -26px), 0) scale(1.12);
            }
        }

        /* Canvas tuyết rơi toàn màn hình */
        #snowCanvas {
            position: fixed;
            inset: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 15;
        }

        /* Lớp chứa trái tim bay */
        #heartsLayer {
            position: fixed;
            inset: 0;
            pointer-events: none;
            z-index: 25;
            overflow: hidden;
        }

        .floating-heart {
            position: fixed;
            bottom: -40px;
            user-select: none;
            pointer-events: none;
            animation: heartRise var(--h-dur, 4.5s) ease-out forwards;
            filter: drop-shadow(0 0 8px rgba(255, 110, 140, 0.65));
        }

        @keyframes heartRise {
            0% {
                transform: translate3d(0, 0, 0) scale(0.6) rotate(0deg);
                opacity: 0;
            }
            12% {
                opacity: 0.95;
            }
            85% {
                opacity: 0.85;
            }
            100% {
                transform: translate3d(var(--h-drift, 40px), calc(-100vh - 80px), 0) scale(1.25) rotate(var(--h-rot, 24deg));
                opacity: 0;
            }
        }

        .burst-heart {
            position: fixed;
            user-select: none;
            pointer-events: none;
            z-index: 60;
            animation: heartBurst var(--b-dur, 1.8s) cubic-bezier(0.16, 1, 0.3, 1) forwards;
            filter: drop-shadow(0 0 10px rgba(255, 120, 150, 0.8));
        }

        @keyframes heartBurst {
            0% {
                transform: translate(-50%, -50%) scale(0.4) rotate(0deg);
                opacity: 1;
            }
            100% {
                transform: translate(calc(-50% + var(--bx, 0px)), calc(-50% + var(--by, -160px))) scale(var(--bs, 1.3)) rotate(var(--br, 25deg));
                opacity: 0;
            }
        }

        /* Hiệu ứng nhấp nháy dây đèn fairy lights */
        @keyframes twinkleSlow {
            0%, 100% { opacity: 0.35; transform: scale(0.85); }
            50% { opacity: 1; transform: scale(1.18); }
        }

        @keyframes twinkleFast {
            0%, 100% { opacity: 0.25; }
            50% { opacity: 1; }
        }

        .fairy-bulb {
            transform-box: fill-box;
            transform-origin: center;
            animation: twinkleSlow var(--t-dur, 2.2s) ease-in-out infinite;
            animation-delay: var(--t-delay, 0s);
        }

        .star-glow {
            transform-box: fill-box;
            transform-origin: center;
            animation: twinkleFast 2.4s ease-in-out infinite;
            filter: drop-shadow(0 0 12px rgba(253, 224, 71, 0.95));
        }

        /* Thẻ kính mờ sang trọng */
        .glass-card {
            background: linear-gradient(145deg, rgba(88, 12, 24, 0.72), rgba(45, 5, 12, 0.62));
            backdrop-filter: blur(12px);
            -webkit-backdrop-filter: blur(12px);
            border: 1px solid rgba(253, 224, 71, 0.32);
            box-shadow: 0 20px 50px rgba(10, 0, 2, 0.55), inset 0 1px 0 rgba(255, 255, 255, 0.12);
        }

        /* Hiệu ứng hộp quà tương tác */
        .gift-wrapper {
            position: relative;
            width: 170px;
            height: 150px;
            cursor: pointer;
            transition: transform 0.25s ease;
        }

        .gift-wrapper:hover {
            transform: translateY(-4px) scale(1.03);
        }

        .gift-wobble {
            animation: wobbleGift 2.8s ease-in-out infinite;
        }

        @keyframes wobbleGift {
            0%, 82%, 100% { transform: rotate(0deg); }
            86% { transform: rotate(-4deg); }
            90% { transform: rotate(4deg); }
            94% { transform: rotate(-2.5deg); }
            98% { transform: rotate(2.5deg); }
        }

        .gift-lid {
            transition: transform 0.65s cubic-bezier(0.34, 1.56, 0.64, 1), opacity 0.5s ease;
            transform-origin: left bottom;
        }

        .gift-open .gift-lid {
            transform: translate(-18px, -48px) rotate(-32deg);
        }

        .gift-glow {
            opacity: 0;
            transition: opacity 0.6s ease;
        }

        .gift-open .gift-glow {
            opacity: 1;
        }

        @keyframes popReveal {
            0% {
                opacity: 0;
                transform: translateY(20px) scale(0.92);
            }
            100% {
                opacity: 1;
                transform: translateY(0) scale(1);
            }
        }

        .pop-reveal {
            animation: popReveal 0.55s cubic-bezier(0.16, 1, 0.3, 1) forwards;
        }

        /* Khung ảnh Polaroid */
        .polaroid-card {
            background: linear-gradient(180deg, #fffdf9 0%, #f8f1e5 100%);
            color: #4a151e;
            padding: 12px 12px 18px;
            border-radius: 6px;
            box-shadow: 0 14px 30px rgba(15, 0, 3, 0.52), 0 2px 6px rgba(0, 0, 0, 0.25);
            transform: rotate(var(--tilt, -2deg));
            transition: transform 0.35s cubic-bezier(0.22, 1, 0.36, 1), box-shadow 0.35s ease;
            position: relative;
        }

        .polaroid-card:hover {
            transform: rotate(0deg) translateY(-8px) scale(1.03);
            box-shadow: 0 24px 44px rgba(15, 0, 3, 0.68), 0 0 18px rgba(253, 224, 71, 0.28);
            z-index: 10;
        }

        .polaroid-tape {
            position: absolute;
            top: -10px;
            left: 50%;
            transform: translateX(-50%) rotate(-1.5deg);
            width: 58px;
            height: 18px;
            background: rgba(253, 230, 138, 0.62);
            border: 1px solid rgba(255, 255, 255, 0.35);
            box-shadow: 0 2px 4px rgba(0, 0, 0, 0.12);
            backdrop-filter: blur(2px);
            border-radius: 2px;
        }

        /* Nút nhạc nổi */
        .music-pulse {
            animation: musicPulse 2s ease-in-out infinite;
        }

        @keyframes musicPulse {
            0%, 100% { box-shadow: 0 0 0 0 rgba(253, 224, 71, 0.55), 0 10px 25px rgba(0, 0, 0, 0.45); }
            50% { box-shadow: 0 0 0 10px rgba(253, 224, 71, 0), 0 10px 25px rgba(0, 0, 0, 0.45); }
        }
    </style>
</head>
<body>
    <!-- Lớp ánh sáng bokeh vàng phía sau -->
    <div class="bokeh-layer" id="bokehLayer" aria-hidden="true"></div>

    <!-- Canvas tuyết rơi toàn màn hình -->
    <canvas id="snowCanvas" aria-hidden="true"></canvas>

    <!-- Lớp chứa trái tim bay lên liên tục -->
    <div id="heartsLayer" aria-hidden="true"></div>

    <!-- Dây đèn Fairy Lights treo phía trên cùng -->
    <div class="relative z-10 w-full overflow-hidden pointer-events-none select-none">
        <svg viewBox="0 0 1200 95" class="w-full h-auto max-h-24" preserveAspectRatio="xMidYMin slice" aria-hidden="true">
            <path d="M-20,20 Q150,78 320,25 T650,28 T960,22 T1220,30" fill="none" stroke="#1f2937" stroke-width="3" />
            <!-- Các bóng đèn nhiều màu -->
            <g>
                <circle class="fairy-bulb" style="--t-dur:1.9s;--t-delay:0.1s" cx="70" cy="43" r="7" fill="#fde047" />
                <circle class="fairy-bulb" style="--t-dur:2.4s;--t-delay:0.4s" cx="155" cy="54" r="7.5" fill="#fb7185" />
                <circle class="fairy-bulb" style="--t-dur:2.1s;--t-delay:0.8s" cx="240" cy="42" r="7" fill="#4ade80" />
                <circle class="fairy-bulb" style="--t-dur:1.7s;--t-delay:0.2s" cx="320" cy="28" r="7.5" fill="#fcd34d" />
                <circle class="fairy-bulb" style="--t-dur:2.5s;--t-delay:0.6s" cx="410" cy="14" r="6.5" fill="#38bdf8" />
                <circle class="fairy-bulb" style="--t-dur:2.0s;--t-delay:1.1s" cx="495" cy="12" r="7.5" fill="#f87171" />
                <circle class="fairy-bulb" style="--t-dur:2.3s;--t-delay:0.3s" cx="575" cy="20" r="7" fill="#fde047" />
                <circle class="fairy-bulb" style="--t-dur:1.8s;--t-delay:0.9s" cx="655" cy="31" r="7.5" fill="#4ade80" />
                <circle class="fairy-bulb" style="--t-dur:2.6s;--t-delay:0.5s" cx="745" cy="42" r="7" fill="#fb7185" />
                <circle class="fairy-bulb" style="--t-dur:2.0s;--t-delay:1.2s" cx="835" cy="41" r="7.5" fill="#fcd34d" />
                <circle class="fairy-bulb" style="--t-dur:2.2s;--t-delay:0.7s" cx="925" cy="30" r="7" fill="#38bdf8" />
                <circle class="fairy-bulb" style="--t-dur:1.9s;--t-delay:0.2s" cx="1015" cy="22" r="7.5" fill="#f87171" />
                <circle class="fairy-bulb" style="--t-dur:2.4s;--t-delay:1.0s" cx="1110" cy="26" r="7" fill="#fde047" />
            </g>
        </svg>
    </div>

    <!-- Nút bật/tắt nhạc nền cố định góc màn hình -->
    <button id="musicToggleBtn" type="button"
            class="fixed bottom-4 right-4 sm:bottom-6 sm:right-6 z-50 flex items-center gap-2.5 px-4 py-2.5 rounded-full bg-red-950/85 border border-yellow-300/60 text-yellow-100 shadow-2xl backdrop-blur-md hover:bg-red-900 hover:border-yellow-200 active:scale-95 transition cursor-pointer"
            aria-label="Bật hoặc tắt nhạc nền Giáng Sinh">
        <span id="musicIcon" class="text-lg leading-none">🎵</span>
        <div class="text-left leading-tight">
            <div id="musicStatus" class="text-xs font-bold text-yellow-200">Bật nhạc Giáng Sinh</div>
            <div id="musicTrackName" class="text-[10px] sm:text-[11px] text-amber-100/80">Chạm để nghe hộp nhạc</div>
        </div>
    </button>

    <!-- Thông báo nổi (Toast) không dùng alert() -->
    <div id="toastNotification"
         class="fixed top-5 left-1/2 -translate-x-1/2 z-50 px-5 py-2.5 rounded-full bg-red-950/95 border border-yellow-300/60 text-yellow-100 text-xs sm:text-sm font-medium shadow-2xl backdrop-blur-md opacity-0 pointer-events-none transition-all duration-300 -translate-y-4">
    </div>

    <!-- Nội dung chính -->
    <main class="relative z-10 w-full max-w-5xl mx-auto px-4 sm:px-6 pb-28 pt-2 flex flex-col items-center">
        <!-- Phần đầu: Cây thông Noel SVG & Tiêu đề lãng mạn -->
        <header class="w-full flex flex-col items-center text-center">
            <!-- Cây thông Noel SVG sắc nét -->
            <div class="w-40 sm:w-48 md:w-52 drop-shadow-[0_18px_28px_rgba(0,0,0,0.45)] select-none -mt-2 mb-2">
                <svg viewBox="0 0 220 260" class="w-full h-auto" aria-label="Cây thông Noel lung linh">
                    <!-- Hào quang sau cây -->
                    <ellipse cx="110" cy="128" rx="82" ry="96" fill="url(#treeGlow)" opacity="0.35" />
                    <defs>
                        <radialGradient id="treeGlow" cx="50%" cy="50%" r="50%">
                            <stop offset="0%" stop-color="#fde047" />
                            <stop offset="100%" stop-color="#fde047" stop-opacity="0" />
                        </radialGradient>
                        <linearGradient id="treeGreen1" x1="0%" y1="0%" x2="100%" y2="100%">
                            <stop offset="0%" stop-color="#22c55e" />
                            <stop offset="100%" stop-color="#14532d" />
                        </linearGradient>
                        <linearGradient id="treeGreen2" x1="0%" y1="0%" x2="100%" y2="100%">
                            <stop offset="0%" stop-color="#16a34a" />
                            <stop offset="100%" stop-color="#052e16" />
                        </linearGradient>
                    </defs>

                    <!-- Thân cây -->
                    <rect x="96" y="205" width="28" height="36" rx="4" fill="#5c2d16" />
                    <!-- Đế tuyết nhỏ -->
                    <ellipse cx="110" cy="242" rx="48" ry="8" fill="#fef3c7" opacity="0.8" />

                    <!-- Tán cây 3 tầng -->
                    <polygon points="110,82 28,210 192,210" fill="url(#treeGreen2)" />
                    <polygon points="110,56 42,158 178,158" fill="url(#treeGreen1)" />
                    <polygon points="110,30 62,108 158,108" fill="url(#treeGreen2)" />

                    <!-- Dây kim tuyến uốn lượn -->
                    <path d="M78,86 Q110,104 142,84" fill="none" stroke="#fde047" stroke-width="2.5" stroke-linecap="round" opacity="0.9" />
                    <path d="M58,136 Q110,162 162,134" fill="none" stroke="#fde047" stroke-width="3" stroke-linecap="round" opacity="0.9" />
                    <path d="M42,188 Q110,214 178,186" fill="none" stroke="#fde047" stroke-width="3" stroke-linecap="round" opacity="0.9" />

                    <!-- Đèn & quả châu trên cây -->
                    <circle class="fairy-bulb" style="--t-dur:1.8s;--t-delay:0.1s" cx="95" cy="90" r="5" fill="#fb7185" />
                    <circle class="fairy-bulb" style="--t-dur:2.2s;--t-delay:0.5s" cx="128" cy="86" r="4.5" fill="#fde047" />
                    <circle class="fairy-bulb" style="--t-dur:2.0s;--t-delay:0.3s" cx="76" cy="142" r="5.5" fill="#38bdf8" />
                    <circle class="fairy-bulb" style="--t-dur:2.4s;--t-delay:0.8s" cx="110" cy="148" r="6" fill="#ef4444" />
                    <circle class="fairy-bulb" style="--t-dur:1.9s;--t-delay:0.2s" cx="144" cy="138" r="5.5" fill="#fde047" />
                    <circle class="fairy-bulb" style="--t-dur:2.3s;--t-delay:0.6s" cx="62" cy="192" r="6" fill="#fde047" />
                    <circle class="fairy-bulb" style="--t-dur:1.7s;--t-delay:1.0s" cx="94" cy="198" r="5.5" fill="#f472b6" />
                    <circle class="fairy-bulb" style="--t-dur:2.5s;--t-delay:0.4s" cx="126" cy="197" r="6" fill="#38bdf8" />
                    <circle class="fairy-bulb" style="--t-dur:2.0s;--t-delay:0.9s" cx="158" cy="188" r="5.5" fill="#ef4444" />

                    <!-- Ngôi sao đỉnh cây -->
                    <polygon class="star-glow"
                             points="110,8 115,23 131,23 118,32 123,47 110,38 97,47 102,32 89,23 105,23"
                             fill="#fde047" />
                </svg>
            </div>

            <p class="text-xs sm:text-sm uppercase tracking-[0.28em] text-yellow-200/90 font-semibold mb-1">
                Merry Christmas • 25 / 12
            </p>
            <h1 class="font-script text-5xl sm:text-6xl md:text-7xl text-yellow-200 drop-shadow-[0_4px_16px_rgba(253,224,71,0.35)] leading-tight">
                Giáng Sinh An Lành
            </h1>
            <p class="font-serif-vn italic text-lg sm:text-xl text-amber-100/90 mt-2">
                Gửi người thương tuyệt vời nhất của anh
            </p>
        </header>

        <!-- Khung thư chúc mừng chính -->
        <section class="w-full max-w-2xl mt-8">
            <div class="glass-card rounded-3xl p-6 sm:p-8 text-center relative overflow-hidden">
                <div class="text-yellow-300 text-2xl mb-3 select-none">❄️ ✨ ❄️</div>
                <h2 class="font-serif-vn text-2xl sm:text-3xl text-yellow-200 font-bold mb-4">
                    Mùa Đông Ấm Áp Khi Có Em
                </h2>
                <p class="font-body-vn text-sm sm:text-base text-amber-50/90 leading-relaxed sm:leading-loose">
                    Giáng Sinh này không cần điều gì quá lớn lao, anh chỉ mong em luôn khỏe mạnh, bình yên và giữ mãi nụ cười rạng rỡ trên môi.
                    Dù ngoài trời có lạnh đến đâu, chỉ cần nhớ đến em là lòng anh lại thấy ấm áp lạ thường.
                    Cảm ơn em đã đến và làm cho những ngày tháng bên nhau trở thành món quà đẹp nhất.
                </p>
                <div class="mt-5 font-script text-3xl text-yellow-300">
                    Chúc em một mùa Giáng Sinh ngập tràn yêu thương ❤️
                </div>
            </div>
        </section>

        <!-- Khu vực Hộp quà tương tác & Sửa lời chúc -->
        <section class="w-full max-w-lg mt-12 flex flex-col items-center text-center">
            <h2 class="font-serif-vn text-2xl sm:text-3xl text-yellow-200 font-bold mb-2">
                Món Quà Bí Mật Dành Cho Em
            </h2>
            <p id="giftHint" class="text-xs sm:text-sm text-amber-100/85 mb-6">
                Chạm vào hộp quà bên dưới để mở điều bất ngờ nhé 🎁
            </p>

            <!-- Hộp quà SVG tương tác -->
            <button id="giftBoxBtn" type="button" class="gift-wrapper gift-wobble focus:outline-none" aria-label="Mở hộp quà Giáng Sinh">
                <svg viewBox="0 0 180 160" class="w-full h-full overflow-visible">
                    <!-- Ánh sáng phát ra khi mở nắp -->
                    <ellipse class="gift-glow" cx="90" cy="68" rx="68" ry="30" fill="#fde047" opacity="0.45" />

                    <!-- Thân hộp -->
                    <rect x="28" y="68" width="124" height="78" rx="8" fill="#b91c1c" stroke="#7f1d1d" stroke-width="2" />
                    <!-- Dải ruy băng dọc -->
                    <rect x="78" y="68" width="24" height="78" fill="#fcd34d" />
                    <!-- Dải ruy băng ngang -->
                    <rect x="28" y="98" width="124" height="18" fill="#fbbf24" />

                    <!-- Nắp hộp & Nơ -->
                    <g class="gift-lid">
                        <rect x="20" y="44" width="140" height="28" rx="6" fill="#dc2626" stroke="#7f1d1d" stroke-width="2" />
                        <rect x="78" y="44" width="24" height="28" fill="#fde047" />
                        <!-- Nơ trái -->
                        <path d="M90,44 C64,10 38,24 58,44 Z" fill="#fcd34d" stroke="#d97706" stroke-width="1.5" />
                        <!-- Nơ phải -->
                        <path d="M90,44 C116,10 142,24 122,44 Z" fill="#fcd34d" stroke="#d97706" stroke-width="1.5" />
                        <!-- Nút thắt giữa -->
                        <circle cx="90" cy="42" r="9" fill="#f59e0b" stroke="#b45309" stroke-width="1.5" />
                    </g>
                </svg>
            </button>

            <!-- Tấm thiệp lời chúc bên trong hộp quà -->
            <div id="surpriseMessage" class="hidden w-full mt-7 glass-card rounded-3xl p-6 sm:p-7 text-center relative z-20 pop-reveal">
                <!-- Chế độ hiển thị lời chúc -->
                <div id="giftWishDisplay">
                    <div class="text-2xl mb-2 select-none">💌</div>
                    <h3 id="giftWishTitle" class="font-serif-vn text-xl sm:text-2xl text-yellow-200 font-bold mb-3">
                        Gửi người anh yêu thương nhất
                    </h3>
                    <p id="giftWishBody" class="font-body-vn text-sm sm:text-base text-amber-50/95 leading-relaxed whitespace-pre-line">
                        Cảm ơn em đã luôn là ánh sáng ấm áp nhất trong mùa đông của anh. Chúc em một Giáng Sinh an lành, ngập tràn tiếng cười và luôn hạnh phúc bên anh nhé!
                    </p>
                    <p id="giftWishSignature" class="font-script text-2xl sm:text-3xl text-yellow-300 mt-4">
                        Yêu em thật nhiều ❤️
                    </p>

                    <div class="mt-5 flex justify-center">
                        <button type="button" id="editGiftWishBtn"
                                class="inline-flex items-center gap-1.5 px-4 py-2 rounded-full bg-red-950/75 border border-yellow-300/50 text-yellow-200 text-xs sm:text-sm font-medium hover:bg-red-900 hover:border-yellow-200 active:scale-95 transition cursor-pointer">
                            <span>✏️ Sửa lời chúc</span>
                        </button>
                    </div>
                </div>

                <!-- Chế độ chỉnh sửa lời chúc -->
                <form id="giftWishForm" class="hidden text-left space-y-4">
                    <h3 class="font-serif-vn text-lg sm:text-xl text-yellow-200 font-bold text-center">
                        Chỉnh sửa lời chúc hộp quà
                    </h3>

                    <div>
                        <label for="giftTitleInput" class="block text-xs sm:text-sm text-yellow-200/90 font-semibold mb-1">
                            Tiêu đề lời chúc
                        </label>
                        <input id="giftTitleInput" type="text"
                               class="w-full rounded-xl bg-red-950/75 border border-yellow-300/40 px-3.5 py-2 text-sm text-amber-50 placeholder-amber-200/40 focus:outline-none focus:border-yellow-200 focus:ring-1 focus:ring-yellow-200"
                               placeholder="Ví dụ: Gửi người anh yêu thương nhất" />
                    </div>

                    <div>
                        <label for="giftBodyInput" class="block text-xs sm:text-sm text-yellow-200/90 font-semibold mb-1">
                            Nội dung lời chúc
                        </label>
                        <textarea id="giftBodyInput" rows="4"
                                  class="w-full rounded-xl bg-red-950/75 border border-yellow-300/40 px-3.5 py-2 text-sm text-amber-50 placeholder-amber-200/40 focus:outline-none focus:border-yellow-200 focus:ring-1 focus:ring-yellow-200 resize-y"
                                  placeholder="Viết những lời chúc ngọt ngào của bạn..."></textarea>
                    </div>

                    <div>
                        <label for="giftSignatureInput" class="block text-xs sm:text-sm text-yellow-200/90 font-semibold mb-1">
                            Chữ ký / Người gửi
                        </label>
                        <input id="giftSignatureInput" type="text"
                               class="w-full rounded-xl bg-red-950/75 border border-yellow-300/40 px-3.5 py-2 text-sm text-amber-50 placeholder-amber-200/40 focus:outline-none focus:border-yellow-200 focus:ring-1 focus:ring-yellow-200"
                               placeholder="Ví dụ: Yêu em thật nhiều ❤️" />
                    </div>

                    <div class="flex flex-wrap items-center justify-between gap-2 pt-2">
                        <button type="button" id="resetGiftWishBtn"
                                class="px-3.5 py-2 rounded-full bg-transparent border border-amber-200/35 text-amber-100/85 text-xs sm:text-sm hover:bg-red-900/50 hover:text-yellow-100 transition cursor-pointer">
                            Khôi phục mặc định
                        </button>

                        <div class="flex items-center gap-2">
                            <button type="button" id="cancelGiftWishBtn"
                                    class="px-4 py-2 rounded-full bg-red-950/80 border border-yellow-300/40 text-amber-100 text-xs sm:text-sm font-medium hover:bg-red-900 transition cursor-pointer">
                                Hủy
                            </button>
                            <button type="submit"
                                    class="px-5 py-2 rounded-full bg-gradient-to-r from-yellow-500 via-yellow-300 to-yellow-500 text-red-950 text-xs sm:text-sm font-bold shadow-lg hover:brightness-110 active:scale-95 transition cursor-pointer">
                                Lưu lời chúc
                            </button>
                        </div>
                    </div>
                </form>
            </div>
        </section>

        <!-- Khu vực Album ảnh kỷ niệm Polaroid -->
        <section class="w-full mt-16">
            <div class="flex flex-col items-center text-center mb-8">
                <h2 class="font-serif-vn text-2xl sm:text-3xl md:text-4xl text-yellow-200 font-bold mb-2">
                    Album Ảnh Kỷ Niệm Của Hai Đứa
                </h2>
                <p class="text-xs sm:text-sm text-amber-100/85 max-w-xl mb-5">
                    Thêm những khoảnh khắc đáng nhớ của hai đứa, viết chú thích ngay dưới mỗi tấm ảnh và chạm vào ảnh để xem toàn màn hình nhé.
                </p>

                <!-- Nút tải nhiều ảnh -->
                <div class="flex flex-wrap items-center justify-center gap-3">
                    <label for="photoUploadInput"
                           class="inline-flex items-center gap-2 px-5 py-2.5 rounded-full bg-gradient-to-r from-yellow-500 via-yellow-300 to-yellow-500 text-red-950 text-sm font-bold shadow-xl hover:brightness-110 active:scale-95 transition cursor-pointer">
                        <span>📸</span>
                        <span>Thêm ảnh kỷ niệm</span>
                    </label>
                    <input id="photoUploadInput" type="file" accept="image/*" multiple class="hidden" />
                </div>

                <p id="galleryHint" class="text-xs text-amber-200/75 mt-3"></p>
            </div>

            <!-- Lưới ảnh Polaroid -->
            <div id="polaroidGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-8 sm:gap-9 px-2 sm:px-4"></div>
        </section>
    </main>

    <!-- Lightbox phóng to ảnh toàn màn hình -->
    <div id="photoLightbox"
         class="fixed inset-0 z-50 hidden items-center justify-center bg-black/88 backdrop-blur-md p-4 sm:p-6">
        <button id="closeLightboxBtn" type="button"
                class="absolute top-4 right-4 sm:top-6 sm:right-6 w-11 h-11 rounded-full bg-red-950/90 border border-yellow-300/60 text-yellow-100 text-xl font-bold flex items-center justify-center hover:bg-red-900 active:scale-95 transition cursor-pointer"
                aria-label="Đóng ảnh phóng to">
            ✕
        </button>

        <div class="max-w-4xl w-full flex flex-col items-center">
            <img id="lightboxImage" src="" alt="Ảnh kỷ niệm phóng to"
                 class="max-h-[75vh] w-auto max-w-full rounded-xl border-4 border-amber-50/95 shadow-2xl object-contain" />
            <p id="lightboxCaption"
               class="font-script text-2xl sm:text-3xl text-yellow-200 mt-4 text-center px-4"></p>
        </div>
    </div>

    <script>
        /* =========================================================
           1. TIỆN ÍCH THÔNG BÁO (TOAST) THAY THẾ ALERT()
           ========================================================= */
        const toastEl = document.getElementById('toastNotification');
        let toastTimer = null;

        function showToast(message) {
            toastEl.textContent = message;
            toastEl.classList.remove('opacity-0', '-translate-y-4', 'pointer-events-none');
            toastEl.classList.add('opacity-100', 'translate-y-0');

            clearTimeout(toastTimer);
            toastTimer = setTimeout(() => {
                toastEl.classList.remove('opacity-100', 'translate-y-0');
                toastEl.classList.add('opacity-0', '-translate-y-4', 'pointer-events-none');
            }, 3200);
        }

        /* =========================================================
           2. HIỆU ỨNG ÁNH SÁNG BOKEH VÀNG PHÍA SAU
           ========================================================= */
        function initBokeh() {
            const layer = document.getElementById('bokehLayer');
            const count = window.innerWidth < 640 ? 14 : 24;

            for (let i = 0; i < count; i++) {
                const dot = document.createElement('div');
                dot.className = 'bokeh-dot';
                const size = 40 + Math.random() * 140;
                dot.style.width = `${size}px`;
                dot.style.height = `${size}px`;
                dot.style.left = `${Math.random() * 100}%`;
                dot.style.top = `${Math.random() * 100}%`;
                dot.style.setProperty('--dur', `${10 + Math.random() * 12}s`);
                dot.style.setProperty('--dx', `${(Math.random() - 0.5) * 60}px`);
                dot.style.setProperty('--dy', `${(Math.random() - 0.5) * 60}px`);
                dot.style.setProperty('--op', (0.25 + Math.random() * 0.45).toFixed(2));
                layer.appendChild(dot);
            }
        }

        /* =========================================================
           3. HIỆU ỨNG TUYẾT RƠI TRÊN HTML5 CANVAS
           ========================================================= */
        const snowCanvas = document.getElementById('snowCanvas');
        const snowCtx = snowCanvas.getContext('2d');
        let snowflakes = [];

        function resizeCanvas() {
            snowCanvas.width = window.innerWidth;
            snowCanvas.height = window.innerHeight;
        }

        function initSnowflakes() {
            const count = window.innerWidth < 640 ? 55 : 95;
            snowflakes = Array.from({ length: count }, () => ({
                x: Math.random() * snowCanvas.width,
                y: Math.random() * snowCanvas.height,
                r: 1.2 + Math.random() * 3.2,
                speedY: 0.45 + Math.random() * 1.15,
                speedX: (Math.random() - 0.5) * 0.5,
                angle: Math.random() * Math.PI * 2,
                opacity: 0.35 + Math.random() * 0.55
            }));
        }

        function animateSnow() {
            snowCtx.clearRect(0, 0, snowCanvas.width, snowCanvas.height);

            for (const f of snowflakes) {
                f.angle += 0.01;
                f.y += f.speedY;
                f.x += f.speedX + Math.sin(f.angle) * 0.35;

                if (f.y > snowCanvas.height + 10) {
                    f.y = -10;
                    f.x = Math.random() * snowCanvas.width;
                }
                if (f.x > snowCanvas.width + 10) f.x = -10;
                if (f.x < -10) f.x = snowCanvas.width + 10;

                snowCtx.beginPath();
                snowCtx.arc(f.x, f.y, f.r, 0, Math.PI * 2);
                snowCtx.fillStyle = `rgba(255, 250, 240, ${f.opacity})`;
                snowCtx.fill();
            }

            requestAnimationFrame(animateSnow);
        }

        window.addEventListener('resize', () => {
            resizeCanvas();
            initSnowflakes();
        });

        /* =========================================================
           4. HIỆU ỨNG TRÁI TIM BAY LIÊN TỤC & BÙNG NỔ KHI TƯƠNG TÁC
           ========================================================= */
        const heartsLayer = document.getElementById('heartsLayer');
        const heartSymbols = ['❤️', '💖', '💕', '💗', '💓'];

        function spawnAmbientHeart() {
            const heart = document.createElement('span');
            heart.className = 'floating-heart';
            heart.textContent = heartSymbols[Math.floor(Math.random() * heartSymbols.length)];
            heart.style.left = `${5 + Math.random() * 90}%`;
            heart.style.fontSize = `${14 + Math.random() * 16}px`;
            heart.style.setProperty('--h-dur', `${4.2 + Math.random() * 3.5}s`);
            heart.style.setProperty('--h-drift', `${(Math.random() - 0.5) * 120}px`);
            heart.style.setProperty('--h-rot', `${(Math.random() - 0.5) * 50}deg`);
            heartsLayer.appendChild(heart);
            setTimeout(() => heart.remove(), 8000);
        }

        function spawnHeartsBurst(targetEl, count = 24) {
            const rect = targetEl.getBoundingClientRect();
            const originX = rect.left + rect.width / 2;
            const originY = rect.top + rect.height / 2;

            for (let i = 0; i < count; i++) {
                const heart = document.createElement('span');
                heart.className = 'burst-heart';
                heart.textContent = heartSymbols[Math.floor(Math.random() * heartSymbols.length)];
                heart.style.left = `${originX}px`;
                heart.style.top = `${originY}px`;
                heart.style.fontSize = `${16 + Math.random() * 18}px`;

                const angle = Math.random() * Math.PI * 2;
                const distance = 70 + Math.random() * 170;
                const bx = Math.cos(angle) * distance;
                const by = Math.sin(angle) * distance - 120;

                heart.style.setProperty('--bx', `${bx}px`);
                heart.style.setProperty('--by', `${by}px`);
                heart.style.setProperty('--bs', (0.8 + Math.random() * 0.9).toFixed(2));
                heart.style.setProperty('--br', `${(Math.random() - 0.5) * 60}deg`);
                heart.style.setProperty('--b-dur', `${1.2 + Math.random() * 1.1}s`);

                document.body.appendChild(heart);
                setTimeout(() => heart.remove(), 2500);
            }
        }

        /* =========================================================
           5. NHẠC NỀN HỘP NHẠC GIÁNG SINH (WEB AUDIO API)
              Gồm 2 bản: We Wish You a Merry Christmas & Jingle Bells
           ========================================================= */
        const NOTES = {
            C4: 261.63, D4: 293.66, E4: 329.63, F4: 349.23, G4: 392.00,
            A4: 440.00, B4: 493.88, Bb4: 466.16,
            C5: 523.25, D5: 587.33, E5: 659.25, F5: 698.46, G5: 783.99, A5: 880.00,
            REST: 0
        };

        const PLAYLIST = [
            {
                name: 'We Wish You a Merry Christmas',
                bpm: 138,
                notes: [
                    ['G4', 1], ['C5', 1], ['C5', 0.5], ['D5', 0.5], ['C5', 0.5], ['B4', 0.5], ['A4', 1], ['A4', 1],
                    ['A4', 1], ['D5', 1], ['D5', 0.5], ['E5', 0.5], ['D5', 0.5], ['C5', 0.5], ['B4', 1], ['G4', 1],
                    ['G4', 1], ['E5', 1], ['E5', 0.5], ['F5', 0.5], ['E5', 0.5], ['D5', 0.5], ['C5', 1], ['A4', 1],
                    ['G4', 0.5], ['G4', 0.5], ['A4', 1], ['D5', 1], ['B4', 1], ['C5', 2], ['REST', 1]
                ]
            },
            {
                name: 'Jingle Bells',
                bpm: 152,
                notes: [
                    ['E5', 1], ['E5', 1], ['E5', 2],
                    ['E5', 1], ['E5', 1], ['E5', 2],
                    ['E5', 1], ['G5', 1], ['C5', 1.5], ['D5', 0.5], ['E5', 4],
                    ['F5', 1], ['F5', 1], ['F5', 1.5], ['F5', 0.5],
                    ['F5', 1], ['E5', 1], ['E5', 1], ['E5', 0.5], ['E5', 0.5],
                    ['E5', 1], ['D5', 1], ['D5', 1], ['E5', 1], ['D5', 2], ['G5', 2], ['REST', 1]
                ]
            }
        ];

        let audioCtx = null;
        let isPlayingMusic = false;
        let currentTrackIdx = 0;
        let currentNoteIdx = 0;
        let musicTimeout = null;

        const musicToggleBtn = document.getElementById('musicToggleBtn');
        const musicIcon = document.getElementById('musicIcon');
        const musicStatus = document.getElementById('musicStatus');
        const musicTrackName = document.getElementById('musicTrackName');

        // Tạo âm thanh hộp nhạc êm dịu bằng oscillator kết hợp envelope
        function playMusicBoxNote(freq, durationSec) {
            if (!audioCtx || freq <= 0) return;

            const now = audioCtx.currentTime;
            const osc = audioCtx.createOscillator();
            const overtone = audioCtx.createOscillator();
            const gain = audioCtx.createGain();
            const overtoneGain = audioCtx.createGain();

            osc.type = 'sine';
            osc.frequency.setValueAtTime(freq, now);

            overtone.type = 'triangle';
            overtone.frequency.setValueAtTime(freq * 2, now);

            gain.gain.setValueAtTime(0.0001, now);
            gain.gain.linearRampToValueAtTime(0.16, now + 0.015);
            gain.gain.exponentialRampToValueAtTime(0.0008, now + durationSec * 1.45);

            overtoneGain.gain.setValueAtTime(0.0001, now);
            overtoneGain.gain.linearRampToValueAtTime(0.03, now + 0.01);
            overtoneGain.gain.exponentialRampToValueAtTime(0.0001, now + durationSec * 0.9);

            osc.connect(gain);
            overtone.connect(overtoneGain);
            overtoneGain.connect(gain);
            gain.connect(audioCtx.destination);

            osc.start(now);
            overtone.start(now);
            osc.stop(now + durationSec * 1.5);
            overtone.stop(now + durationSec * 1.5);
        }

        function scheduleNextNote() {
            if (!isPlayingMusic) return;

            const track = PLAYLIST[currentTrackIdx];
            const [noteName, beats] = track.notes[currentNoteIdx];
            const beatSec = 60 / track.bpm;
            const durSec = beats * beatSec;

            musicTrackName.textContent = `♪ ${track.name}`;
            playMusicBoxNote(NOTES[noteName] || 0, durSec);

            currentNoteIdx++;
            if (currentNoteIdx >= track.notes.length) {
                currentNoteIdx = 0;
                currentTrackIdx = (currentTrackIdx + 1) % PLAYLIST.length;
            }

            musicTimeout = setTimeout(scheduleNextNote, durSec * 1000);
        }

        function startMusic() {
            if (!audioCtx) {
                const AudioCtx = window.AudioContext || window.webkitAudioContext;
                audioCtx = new AudioCtx();
            }
            if (audioCtx.state === 'suspended') {
                audioCtx.resume();
            }
            isPlayingMusic = true;
            musicIcon.textContent = '🎶';
            musicStatus.textContent = 'Đang phát nhạc';
            musicToggleBtn.classList.add('music-pulse');
            scheduleNextNote();
        }

        function stopMusic() {
            isPlayingMusic = false;
            clearTimeout(musicTimeout);
            musicIcon.textContent = '🔇';
            musicStatus.textContent = 'Đã tắt nhạc';
            musicTrackName.textContent = 'Chạm để bật lại';
            musicToggleBtn.classList.remove('music-pulse');
        }

        musicToggleBtn.addEventListener('click', (e) => {
            e.stopPropagation();
            if (isPlayingMusic) {
                stopMusic();
            } else {
                startMusic();
            }
        });

        /* =========================================================
           6. HỘP QUÀ TƯƠNG TÁC & CHỈNH SỬA LỜI CHÚC (LOCALSTORAGE)
           ========================================================= */
        const giftBoxBtn = document.getElementById('giftBoxBtn');
        const giftHint = document.getElementById('giftHint');
        const surpriseMessage = document.getElementById('surpriseMessage');
        let giftOpened = false;

        giftBoxBtn.addEventListener('click', (e) => {
            e.stopPropagation();
            if (!giftOpened) {
                giftOpened = true;
                giftBoxBtn.classList.remove('gift-wobble');
                giftBoxBtn.classList.add('gift-open');
                giftHint.textContent = '💖 Yêu thương đã được mở ra! Chạm tiếp để thả tim nhé 💖';
                surpriseMessage.classList.remove('hidden');
            }
            spawnHeartsBurst(giftBoxBtn, 26);
        });

        const GIFT_WISH_STORAGE_KEY = 'christmas_gift_wish_v1';
        const DEFAULT_GIFT_WISH = {
            title: 'Gửi người anh yêu thương nhất',
            body: 'Cảm ơn em đã luôn là ánh sáng ấm áp nhất trong mùa đông của anh. Chúc em một Giáng Sinh an lành, ngập tràn tiếng cười và luôn hạnh phúc bên anh nhé!',
            signature: 'Yêu em thật nhiều ❤️'
        };

        const giftWishDisplay = document.getElementById('giftWishDisplay');
        const giftWishTitle = document.getElementById('giftWishTitle');
        const giftWishBody = document.getElementById('giftWishBody');
        const giftWishSignature = document.getElementById('giftWishSignature');
        const editGiftWishBtn = document.getElementById('editGiftWishBtn');

        const giftWishForm = document.getElementById('giftWishForm');
        const giftTitleInput = document.getElementById('giftTitleInput');
        const giftBodyInput = document.getElementById('giftBodyInput');
        const giftSignatureInput = document.getElementById('giftSignatureInput');
        const cancelGiftWishBtn = document.getElementById('cancelGiftWishBtn');
        const resetGiftWishBtn = document.getElementById('resetGiftWishBtn');

        let currentGiftWish = { ...DEFAULT_GIFT_WISH };

        function loadGiftWish() {
            try {
                const saved = localStorage.getItem(GIFT_WISH_STORAGE_KEY);
                if (saved) {
                    const parsed = JSON.parse(saved);
                    if (parsed && typeof parsed === 'object') {
                        currentGiftWish = {
                            title: (parsed.title ?? DEFAULT_GIFT_WISH.title).toString(),
                            body: (parsed.body ?? DEFAULT_GIFT_WISH.body).toString(),
                            signature: (parsed.signature ?? DEFAULT_GIFT_WISH.signature).toString()
                        };
                    }
                }
            } catch (err) {
                currentGiftWish = { ...DEFAULT_GIFT_WISH };
            }
            renderGiftWish();
        }

        function renderGiftWish() {
            giftWishTitle.textContent = currentGiftWish.title || DEFAULT_GIFT_WISH.title;
            giftWishBody.textContent = currentGiftWish.body || DEFAULT_GIFT_WISH.body;
            giftWishSignature.textContent = currentGiftWish.signature || DEFAULT_GIFT_WISH.signature;
        }

        editGiftWishBtn.addEventListener('click', (e) => {
            e.stopPropagation();
            giftTitleInput.value = currentGiftWish.title;
            giftBodyInput.value = currentGiftWish.body;
            giftSignatureInput.value = currentGiftWish.signature;
            giftWishDisplay.classList.add('hidden');
            giftWishForm.classList.remove('hidden');
        });

        cancelGiftWishBtn.addEventListener('click', (e) => {
            e.stopPropagation();
            giftWishForm.classList.add('hidden');
            giftWishDisplay.classList.remove('hidden');
        });

        resetGiftWishBtn.addEventListener('click', (e) => {
            e.stopPropagation();
            giftTitleInput.value = DEFAULT_GIFT_WISH.title;
            giftBodyInput.value = DEFAULT_GIFT_WISH.body;
            giftSignatureInput.value = DEFAULT_GIFT_WISH.signature;
            showToast('Đã khôi phục nội dung mặc định vào ô nhập');
        });

        giftWishForm.addEventListener('submit', (e) => {
            e.preventDefault();
            e.stopPropagation();

            currentGiftWish = {
                title: giftTitleInput.value.trim() || DEFAULT_GIFT_WISH.title,
                body: giftBodyInput.value.trim() || DEFAULT_GIFT_WISH.body,
                signature: giftSignatureInput.value.trim() || DEFAULT_GIFT_WISH.signature
            };

            try {
                localStorage.setItem(GIFT_WISH_STORAGE_KEY, JSON.stringify(currentGiftWish));
                showToast('Đã lưu lời chúc hộp quà ❤️');
            } catch (err) {
                showToast('Không thể lưu vào trình duyệt (bộ nhớ có thể đầy)');
            }

            renderGiftWish();
            giftWishForm.classList.add('hidden');
            giftWishDisplay.classList.remove('hidden');
        });

        /* =========================================================
           7. ALBUM ẢNH POLAROID (UPLOAD, SỬA CHÚ THÍCH, XÓA, LIGHTBOX)
           ========================================================= */
        const PHOTOS_STORAGE_KEY = 'christmas_polaroid_photos_v1';
        const polaroidGrid = document.getElementById('polaroidGrid');
        const photoUploadInput = document.getElementById('photoUploadInput');
        const galleryHint = document.getElementById('galleryHint');

        const photoLightbox = document.getElementById('photoLightbox');
        const lightboxImage = document.getElementById('lightboxImage');
        const lightboxCaption = document.getElementById('lightboxCaption');
        const closeLightboxBtn = document.getElementById('closeLightboxBtn');

        // Ảnh minh họa mặc định (SVG nội bộ không cần URL ngoài)
        function createPlaceholderSvg(text, bg1, bg2) {
            const svg = `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 400 320">
                <defs>
                    <linearGradient id="g" x1="0%" y1="0%" x2="100%" y2="100%">
                        <stop offset="0%" stop-color="${bg1}"/>
                        <stop offset="100%" stop-color="${bg2}"/>
                    </linearGradient>
                </defs>
                <rect width="400" height="320" fill="url(#g)"/>
                <circle cx="320" cy="60" r="35" fill="#fde047" opacity="0.25"/>
                <circle cx="70" cy="250" r="50" fill="#fde047" opacity="0.18"/>
                <text x="200" y="150" text-anchor="middle" font-size="48">❤️</text>
                <text x="200" y="205" text-anchor="middle" fill="#fef3c7" font-family="sans-serif" font-size="20" font-weight="600">${text}</text>
            </svg>`;
            return 'data:image/svg+xml;charset=utf-8,' + encodeURIComponent(svg);
        }

        const DEFAULT_PHOTOS = [
            {
                id: 'demo-1',
                src: createPlaceholderSvg('Khoảnh khắc đầu tiên', '#9f1239', '#4c0519'),
                caption: 'Giáng Sinh đầu tiên bên nhau 🎄',
                tilt: -2.4
            },
            {
                id: 'demo-2',
                src: createPlaceholderSvg('Thêm ảnh của hai đứa', '#b91c1c', '#450a0a'),
                caption: 'Chạm "Thêm ảnh kỷ niệm" ở trên nhé 💕',
                tilt: 2.1
            },
            {
                id: 'demo-3',
                src: createPlaceholderSvg('Mãi luôn hạnh phúc', '#881337', '#3b0764'),
                caption: 'Mùa đông ấm áp nhất ✨',
                tilt: -1.6
            }
        ];

        let photos = [];

        function loadPhotos() {
            try {
                const saved = localStorage.getItem(PHOTOS_STORAGE_KEY);
                if (saved) {
                    const parsed = JSON.parse(saved);
                    if (Array.isArray(parsed)) {
                        photos = parsed;
                    } else {
                        photos = [...DEFAULT_PHOTOS];
                    }
                } else {
                    photos = [...DEFAULT_PHOTOS];
                }
            } catch (err) {
                photos = [...DEFAULT_PHOTOS];
            }
            renderPhotos();
        }

        function savePhotos() {
            try {
                localStorage.setItem(PHOTOS_STORAGE_KEY, JSON.stringify(photos));
                return true;
            } catch (err) {
                showToast('⚠️ Bộ nhớ localStorage đã đầy! Hãy xóa bớt ảnh hoặc chọn ảnh nhẹ hơn.');
                return false;
            }
        }

        function updateGalleryHint() {
            if (photos.length === 0) {
                galleryHint.textContent = 'Chưa có ảnh nào. Hãy bấm "Thêm ảnh kỷ niệm" để bắt đầu nhé!';
            } else {
                galleryHint.textContent = `Đang lưu ${photos.length} tấm ảnh kỷ niệm • Bấm vào ảnh để phóng to`;
            }
        }

        function openLightbox(photo) {
            lightboxImage.src = photo.src;
            lightboxCaption.textContent = photo.caption || 'Khoảnh khắc yêu thương ❤️';
            photoLightbox.classList.remove('hidden');
            photoLightbox.classList.add('flex');
        }

        function closeLightbox() {
            photoLightbox.classList.add('hidden');
            photoLightbox.classList.remove('flex');
            lightboxImage.src = '';
        }

        closeLightboxBtn.addEventListener('click', closeLightbox);
        photoLightbox.addEventListener('click', (e) => {
            if (e.target === photoLightbox) closeLightbox();
        });
        document.addEventListener('keydown', (e) => {
            if (e.key === 'Escape' && !photoLightbox.classList.contains('hidden')) {
                closeLightbox();
            }
        });

        function renderPhotos() {
            polaroidGrid.innerHTML = '';

            photos.forEach((photo) => {
                const card = document.createElement('article');
                card.className = 'polaroid-card flex flex-col';
                card.style.setProperty('--tilt', `${photo.tilt ?? ((Math.random() - 0.5) * 5).toFixed(1)}deg`);

                // Băng dính trang trí trên đỉnh khung ảnh
                const tape = document.createElement('div');
                tape.className = 'polaroid-tape';
                card.appendChild(tape);

                // Nút xóa ảnh góc trên phải
                const deleteBtn = document.createElement('button');
                deleteBtn.type = 'button';
                deleteBtn.className = 'absolute top-3 right-3 z-10 w-8 h-8 rounded-full bg-red-900/85 text-amber-50 text-xs font-bold flex items-center justify-center shadow hover:bg-red-700 active:scale-95 transition cursor-pointer';
                deleteBtn.title = 'Xóa ảnh này';
                deleteBtn.textContent = '✕';
                deleteBtn.addEventListener('click', (e) => {
                    e.stopPropagation();
                    photos = photos.filter((p) => p.id !== photo.id);
                    savePhotos();
                    renderPhotos();
                    showToast('Đã xóa ảnh khỏi album');
                });
                card.appendChild(deleteBtn);

                // Khung ảnh (click để mở Lightbox)
                const imgWrap = document.createElement('div');
                imgWrap.className = 'w-full aspect-[4/3] overflow-hidden rounded-sm bg-rose-950/10 cursor-zoom-in';
                const img = document.createElement('img');
                img.src = photo.src;
                img.alt = photo.caption || 'Ảnh kỷ niệm';
                img.className = 'w-full h-full object-cover transition-transform duration-500 hover:scale-105';
                imgWrap.appendChild(img);
                imgWrap.addEventListener('click', () => openLightbox(photo));
                card.appendChild(imgWrap);

                // Ô chỉnh sửa chú thích trực tiếp dưới ảnh
                const captionInput = document.createElement('input');
                captionInput.type = 'text';
                captionInput.value = photo.caption || '';
                captionInput.placeholder = 'Viết chú thích kỷ niệm...';
                captionInput.className = 'mt-3 w-full bg-transparent text-center font-script text-xl sm:text-2xl text-red-950 placeholder-red-900/40 border-b border-transparent focus:border-red-400 focus:outline-none px-1 py-0.5';
                captionInput.addEventListener('input', () => {
                    photo.caption = captionInput.value;
                    savePhotos();
                });
                card.appendChild(captionInput);

                polaroidGrid.appendChild(card);
            });

            updateGalleryHint();
        }

        // Xử lý tải nhiều ảnh từ thiết bị
        photoUploadInput.addEventListener('change', (e) => {
            const files = Array.from(e.target.files || []);
            if (!files.length) return;

            let loadedCount = 0;
            files.forEach((file) => {
                if (!file.type.startsWith('image/')) return;
                const reader = new FileReader();
                reader.onload = (evt) => {
                    const newPhoto = {
                        id: `photo-${Date.now()}-${Math.random().toString(36).slice(2, 7)}`,
                        src: evt.target.result,
                        caption: file.name.replace(/\.[^/.]+$/, ''),
                        tilt: Number(((Math.random() - 0.5) * 6).toFixed(1))
                    };
                    photos.unshift(newPhoto);
                    loadedCount++;
                    if (savePhotos()) {
                        showToast(`Đã thêm ${loadedCount} ảnh kỷ niệm ❤️`);
                    }
                    renderPhotos();
                };
                reader.readAsDataURL(file);
            });

            photoUploadInput.value = '';
        });

        /* =========================================================
           8. KHỞI ĐỘNG KHI TRANG TẢI XONG
           ========================================================= */
        window.onload = function () {
            initBokeh();
            resizeCanvas();
            initSnowflakes();
            animateSnow();
            loadGiftWish();
            loadPhotos();
            setInterval(spawnAmbientHeart, 1500);
        };
    </script>
</body>
</html>