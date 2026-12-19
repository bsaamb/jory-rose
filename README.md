<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Glowing Lilies • I Love You Jory</title>
    <!-- Romantic & Clean Google Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Great+Vibes&family=Montserrat:wght@300;400;500&display=swap" rel="stylesheet">
    <script src="https://cdn.tailwindcss.com"></script>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            user-select: none;
            -webkit-user-select: none;
        }

        html, body {
            width: 100%;
            height: 100%;
            overflow: hidden;
            background-color: #050307;
            font-family: 'Montserrat', sans-serif;
            touch-action: none;
        }

        /* Deep subtle ambient vignette */
        .bg-vignette {
            position: fixed;
            inset: 0;
            background: radial-gradient(circle at 50% 48%, rgba(75, 16, 48, 0.22) 0%, rgba(16, 4, 14, 0.45) 45%, #050307 85%);
            z-index: 1;
            pointer-events: none;
        }

        /* Background Layer: "I Love You Jory" behind the blooming lilies */
        .bg-text-layer {
            position: fixed;
            inset: 0;
            z-index: 2;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            pointer-events: none;
            padding: 1.5rem;
            text-align: center;
        }

        .love-bg-text {
            font-family: 'Great Vibes', cursive;
            font-size: clamp(3.6rem, 15.5vw, 12rem);
            line-height: 1.1;
            color: rgba(255, 198, 224, 0.48);
            letter-spacing: 0.02em;
            text-shadow:
                0 0 18px rgba(255, 85, 160, 0.55),
                0 0 42px rgba(215, 40, 125, 0.42),
                0 0 85px rgba(170, 20, 110, 0.32);
            animation: textBreathe 6.5s ease-in-out infinite, textShimmer 4s ease-in-out infinite alternate;
            transform: translateY(-6%);
            will-change: transform, opacity, text-shadow;
        }

        .love-bg-sub {
            margin-top: 0.75rem;
            font-size: clamp(0.65rem, 1.8vw, 0.9rem);
            letter-spacing: 0.45em;
            text-transform: uppercase;
            color: rgba(255, 175, 210, 0.3);
            text-shadow: 0 0 12px rgba(255, 90, 165, 0.35);
            transform: translateY(-6%);
        }

        @keyframes textBreathe {
            0%, 100% {
                transform: translateY(-6%) scale(1);
                opacity: 0.76;
            }
            50% {
                transform: translateY(-7.2%) scale(1.03);
                opacity: 0.94;
            }
        }

        @keyframes textShimmer {
            0% {
                text-shadow:
                    0 0 14px rgba(255, 95, 170, 0.42),
                    0 0 36px rgba(210, 45, 130, 0.35),
                    0 0 75px rgba(155, 20, 100, 0.28);
            }
            100% {
                text-shadow:
                    0 0 22px rgba(255, 155, 205, 0.7),
                    0 0 52px rgba(240, 65, 150, 0.55),
                    0 0 105px rgba(190, 35, 125, 0.4);
            }
        }

        /* Subtle scanline / CRT halftone texture overlay */
        .crt-overlay {
            position: fixed;
            inset: 0;
            z-index: 4;
            pointer-events: none;
            background: repeating-linear-gradient(
                0deg,
                rgba(255, 255, 255, 0.015) 0px,
                rgba(255, 255, 255, 0.015) 1px,
                transparent 1px,
                transparent 4px
            );
            opacity: 0.45;
        }

        /* Foreground Canvas for Dot-Matrix Lilies */
        #lilyCanvas {
            position: fixed;
            inset: 0;
            width: 100%;
            height: 100%;
            z-index: 3;
            display: block;
            cursor: pointer;
        }

        /* Minimal Floating Replay Button */
        .replay-btn {
            position: fixed;
            bottom: 1.25rem;
            right: 1.25rem;
            z-index: 10;
            display: inline-flex;
            align-items: center;
            gap: 0.45rem;
            padding: 0.6rem 1.05rem;
            border-radius: 9999px;
            background: rgba(24, 9, 20, 0.65);
            border: 1px solid rgba(255, 130, 185, 0.35);
            color: rgba(255, 220, 236, 0.9);
            font-size: 0.78rem;
            letter-spacing: 0.08em;
            text-transform: uppercase;
            backdrop-filter: blur(8px);
            -webkit-backdrop-filter: blur(8px);
            box-shadow: 0 0 18px rgba(255, 65, 145, 0.22);
            transition: all 0.25s ease;
            cursor: pointer;
        }

        .replay-btn:hover {
            background: rgba(52, 16, 40, 0.85);
            border-color: rgba(255, 165, 208, 0.7);
            box-shadow: 0 0 24px rgba(255, 80, 155, 0.45);
            transform: translateY(-1px);
        }

        .replay-btn:active {
            transform: scale(0.96);
        }

        /* Tiny hint at bottom-left */
        .hint-pill {
            position: fixed;
            bottom: 1.45rem;
            left: 1.25rem;
            z-index: 10;
            font-size: 0.68rem;
            letter-spacing: 0.16em;
            text-transform: uppercase;
            color: rgba(255, 195, 220, 0.38);
            pointer-events: none;
        }
    </style>
</head>
<body>
    <!-- Deep Pure Black Ambient Vignette -->
    <div class="bg-vignette"></div>

    <!-- Background Romantic Message (behind the dot-matrix lilies) -->
    <div class="bg-text-layer">
        <h1 class="love-bg-text">I Love You Jory</h1>
        <p class="love-bg-sub">Forever &amp; Always</p>
    </div>

    <!-- Foreground Canvas: Glowing Dot-Matrix / Halftone Lilies -->
    <canvas id="lilyCanvas"></canvas>

    <!-- Faint CRT / Diamond-Art Micro Texture -->
    <div class="crt-overlay"></div>

    <!-- Subtle Hint & Replay Control -->
    <div class="hint-pill">Tap anywhere for sparkles</div>
    <button id="replayBtn" class="replay-btn" aria-label="Replay lily blooming animation">
        <svg class="w-3.5 h-3.5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
            <path d="M3 12a9 9 0 1 0 3-6.7L3 8"></path>
            <path d="M3 3v5h5"></path>
        </svg>
        <span>Replay Bloom</span>
    </button>

    <script>
        (function () {
            const canvas = document.getElementById('lilyCanvas');
            const ctx = canvas.getContext('2d');
            const replayBtn = document.getElementById('replayBtn');

            let width = window.innerWidth;
            let height = window.innerHeight;
            let dpr = Math.min(window.devicePixelRatio || 1, 2);

            // Offscreen buffer where we render the shaded lily geometry
            // and then sample it onto a crisp glowing dot-matrix / LED grid.
            const offCanvas = document.createElement('canvas');
            const offCtx = offCanvas.getContext('2d', { willReadFrequently: true });

            // Grid spacing (adapts slightly to viewport size for optimal diamond-art clarity)
            let gridStep = 6;
            let offW = 0;
            let offH = 0;

            function resize() {
                width = window.innerWidth;
                height = window.innerHeight;
                dpr = Math.min(window.devicePixelRatio || 1, 2);

                canvas.width = Math.floor(width * dpr);
                canvas.height = Math.floor(height * dpr);
                canvas.style.width = width + 'px';
                canvas.style.height = height + 'px';
                ctx.setTransform(dpr, 0, 0, dpr, 0, 0);

                // Responsive dot-matrix resolution
                if (width < 480) {
                    gridStep = 5;
                } else if (width < 900) {
                    gridStep = 5.5;
                } else {
                    gridStep = 6.5;
                }

                offW = Math.ceil(width / gridStep);
                offH = Math.ceil(height / gridStep);
                offCanvas.width = offW;
                offCanvas.height = offH;
            }

            window.addEventListener('resize', resize);
            resize();

            // Animation timeline state
            let growthStart = performance.now();
            const GROW_DURATION = 5200; // ms for full stem growth + lily bloom

            function clamp(v, min, max) {
                return Math.max(min, Math.min(max, v));
            }

            function easeOutCubic(t) {
                return 1 - Math.pow(1 - clamp(t, 0, 1), 3);
            }

            function easeInOutQuad(t) {
                t = clamp(t, 0, 1);
                return t < 0.5 ? 2 * t * t : 1 - Math.pow(-2 * t + 2, 2) / 2;
            }

            // Sparkle & click burst particles
            const sparkles = [];
            const ambientTwinkles = [];

            function initTwinkles() {
                ambientTwinkles.length = 0;
                const count = Math.min(55, Math.floor((width * height) / 14000));
                for (let i = 0; i < count; i++) {
                    ambientTwinkles.push({
                        x: Math.random() * width,
                        y: Math.random() * height,
                        size: Math.random() * 2.5 + 1.2,
                        phase: Math.random() * Math.PI * 2,
                        speed: Math.random() * 0.03 + 0.015,
                        color: Math.random() > 0.35 ? '#ffd4e8' : '#ff7ab8'
                    });
                }
            }
            initTwinkles();

            function spawnBurst(x, y, count = 18) {
                const palette = ['#ffffff', '#ffd6e9', '#ff7ebb', '#ff4799', '#d99bff'];
                for (let i = 0; i < count; i++) {
                    const angle = Math.random() * Math.PI * 2;
                    const speed = Math.random() * 3.4 + 0.8;
                    sparkles.push({
                        x,
                        y,
                        vx: Math.cos(angle) * speed,
                        vy: Math.sin(angle) * speed - 0.5,
                        life: 1,
                        decay: Math.random() * 0.02 + 0.014,
                        size: Math.random() * 3.2 + 1.4,
                        color: palette[Math.floor(Math.random() * palette.length)]
                    });
                }
            }

            canvas.addEventListener('pointerdown', (e) => {
                spawnBurst(e.clientX, e.clientY, 20);
            });

            replayBtn.addEventListener('click', (e) => {
                e.stopPropagation();
                growthStart = performance.now();
                spawnBurst(width * 0.5, height * 0.55, 22);
            });

            // Helper: draw a single lily petal on the offscreen buffer with rich 3D-like shading
            function drawPetal(c, length, maxWidth, angle, bloomAmount, shadeBias) {
                if (bloomAmount <= 0.02) return;
                const len = length * (0.25 + 0.75 * bloomAmount);
                const w = maxWidth * (0.2 + 0.8 * bloomAmount);

                c.save();
                c.rotate(angle);

                // Petal silhouette (pointed elegant lily petal)
                c.beginPath();
                c.moveTo(0, 0);
                c.bezierCurveTo(-w * 0.58, -len * 0.25, -w * 0.65, -len * 0.72, 0, -len);
                c.bezierCurveTo(w * 0.65, -len * 0.72, w * 0.58, -len * 0.25, 0, 0);
                c.closePath();

                // Radial-linear gradient from throat -> bright pink/white mid -> deep magenta tip/edges
                const grad = c.createLinearGradient(0, 0, 0, -len);
                if (shadeBias === 'front') {
                    grad.addColorStop(0.0, 'rgba(65, 25, 42, 0.95)');
                    grad.addColorStop(0.18, 'rgba(215, 78, 138, 0.98)');
                    grad.addColorStop(0.48, 'rgba(255, 195, 224, 1)');
                    grad.addColorStop(0.76, 'rgba(225, 86, 152, 0.98)');
                    grad.addColorStop(1.0, 'rgba(135, 38, 88, 0.9)');
                } else {
                    grad.addColorStop(0.0, 'rgba(50, 18, 34, 0.95)');
                    grad.addColorStop(0.22, 'rgba(170, 52, 108, 0.96)');
                    grad.addColorStop(0.55, 'rgba(235, 130, 180, 0.98)');
                    grad.addColorStop(0.84, 'rgba(182, 58, 118, 0.96)');
                    grad.addColorStop(1.0, 'rgba(105, 28, 70, 0.85)');
                }
                c.fillStyle = grad;
                c.fill();

                // Glowing rim light edge
                c.strokeStyle = 'rgba(255, 215, 236, 0.78)';
                c.lineWidth = Math.max(0.8, w * 0.055);
                c.stroke();

                // Luminous midrib vein running up the center of the petal
                c.beginPath();
                c.moveTo(0, -len * 0.05);
                c.quadraticCurveTo(w * 0.04, -len * 0.5, 0, -len * 0.96);
                c.strokeStyle = 'rgba(255, 245, 250, 0.92)';
                c.lineWidth = Math.max(0.9, w * 0.075);
                c.stroke();

                // Delicate side veins
                c.strokeStyle = 'rgba(255, 200, 228, 0.35)';
                c.lineWidth = Math.max(0.45, w * 0.028);
                for (let s = -1; s <= 1; s += 2) {
                    c.beginPath();
                    c.moveTo(0, -len * 0.22);
                    c.quadraticCurveTo(s * w * 0.24, -len * 0.45, s * w * 0.3, -len * 0.72);
                    c.stroke();
                }

                // Soft darker dots/freckles near the lily throat
                c.fillStyle = 'rgba(110, 20, 62, 0.55)';
                for (let d = 0; d < 6; d++) {
                    const fx = ((d % 2 === 0 ? 1 : -1) * (w * 0.1 + (d % 3) * w * 0.06));
                    const fy = -len * (0.18 + d * 0.045);
                    c.beginPath();
                    c.arc(fx, fy, Math.max(0.5, w * 0.03), 0, Math.PI * 2);
                    c.fill();
                }

                c.restore();
            }

            // Helper: draw a lush open lily bloom head
            function drawLilyHead(c, x, y, radius, bloomAmount, rotation, isBud) {
                if (bloomAmount <= 0.01) return;
                c.save();
                c.translate(x, y);
                c.rotate(rotation);

                if (isBud) {
                    // Graceful elongated closed/semi-opening lily bud
                    const len = radius * (0.65 + 0.55 * bloomAmount);
                    const w = radius * (0.34 + 0.14 * bloomAmount);
                    c.beginPath();
                    c.moveTo(0, len * 0.25);
                    c.bezierCurveTo(-w * 0.85, -len * 0.15, -w * 0.65, -len * 0.78, 0, -len);
                    c.bezierCurveTo(w * 0.65, -len * 0.78, w * 0.85, -len * 0.15, 0, len * 0.25);
                    c.closePath();

                    const bg = c.createLinearGradient(0, len * 0.2, 0, -len);
                    bg.addColorStop(0, 'rgba(110, 145, 92, 0.95)');
                    bg.addColorStop(0.28, 'rgba(205, 88, 145, 0.98)');
                    bg.addColorStop(0.68, 'rgba(255, 195, 224, 1)');
                    bg.addColorStop(1, 'rgba(185, 65, 122, 0.95)');
                    c.fillStyle = bg;
                    c.fill();

                    // Center bright crease on bud
                    c.beginPath();
                    c.moveTo(0, len * 0.1);
                    c.lineTo(0, -len * 0.95);
                    c.strokeStyle = 'rgba(255, 240, 248, 0.85)';
                    c.lineWidth = Math.max(0.8, radius * 0.05);
                    c.stroke();

                    c.strokeStyle = 'rgba(255, 200, 226, 0.7)';
                    c.lineWidth = Math.max(0.7, radius * 0.04);
                    c.stroke();
                    c.restore();
                    return;
                }

                // Back layer (3 petals)
                const backAngles = [-2.1, 0, 2.1];
                for (let i = 0; i < backAngles.length; i++) {
                    const spread = backAngles[i] * (0.25 + 0.75 * bloomAmount);
                    drawPetal(c, radius * 0.98, radius * 0.44, spread, bloomAmount, 'back');
                }

                // Front layer (3 prominent petals)
                const frontAngles = [-1.15, 1.15, 3.14];
                for (let i = 0; i < frontAngles.length; i++) {
                    const a = frontAngles[i] === 3.14
                        ? 3.14
                        : frontAngles[i] * (0.28 + 0.72 * bloomAmount);
                    drawPetal(c, radius * 1.06, radius * 0.48, a, bloomAmount, 'front');
                }

                // Luminous white-gold center throat & delicate stamens
                if (bloomAmount > 0.35) {
                    const sAlpha = clamp((bloomAmount - 0.35) / 0.65, 0, 1);
                    const throat = c.createRadialGradient(0, 0, 0, 0, 0, radius * 0.28);
                    throat.addColorStop(0, `rgba(255, 252, 240, ${sAlpha})`);
                    throat.addColorStop(0.5, `rgba(255, 190, 220, ${sAlpha * 0.7})`);
                    throat.addColorStop(1, 'rgba(255, 120, 175, 0)');
                    c.fillStyle = throat;
                    c.beginPath();
                    c.arc(0, 0, radius * 0.28, 0, Math.PI * 2);
                    c.fill();

                    // Tiny glowing stamens
                    for (let i = 0; i < 5; i++) {
                        const ang = -1.2 + i * 0.6;
                        const slen = radius * (0.34 + (i % 2) * 0.08) * sAlpha;
                        const sx = Math.sin(ang) * slen;
                        const sy = -Math.cos(ang) * slen;

                        c.beginPath();
                        c.moveTo(0, 0);
                        c.quadraticCurveTo(sx * 0.4, sy * 0.7, sx, sy);
                        c.strokeStyle = `rgba(235, 255, 210, ${sAlpha * 0.85})`;
                        c.lineWidth = Math.max(0.6, radius * 0.028);
                        c.stroke();

                        c.fillStyle = `rgba(255, 225, 155, ${sAlpha})`;
                        c.beginPath();
                        c.arc(sx, sy, Math.max(1.0, radius * 0.045), 0, Math.PI * 2);
                        c.fill();
                    }
                }

                c.restore();
            }

            // Helper: draw curved olive/sage green lily leaf along stem
            function drawLeaf(c, x, y, angle, length, maxWidth, grow) {
                if (grow <= 0.02) return;
                const len = length * grow;
                const w = maxWidth * (0.4 + 0.6 * grow);

                c.save();
                c.translate(x, y);
                c.rotate(angle);

                c.beginPath();
                c.moveTo(0, 0);
                c.quadraticCurveTo(-w, -len * 0.45, 0, -len);
                c.quadraticCurveTo(w, -len * 0.45, 0, 0);
                c.closePath();

                const lg = c.createLinearGradient(0, 0, 0, -len);
                lg.addColorStop(0, 'rgba(65, 92, 58, 0.95)');
                lg.addColorStop(0.5, 'rgba(135, 178, 112, 0.96)');
                lg.addColorStop(1, 'rgba(198, 228, 165, 0.9)');
                c.fillStyle = lg;
                c.fill();

                c.beginPath();
                c.moveTo(0, 0);
                c.lineTo(0, -len * 0.9);
                c.strokeStyle = 'rgba(225, 250, 200, 0.65)';
                c.lineWidth = Math.max(0.6, w * 0.14);
                c.stroke();

                c.restore();
            }

            // Helper: draw a growing curved stem from bottom to tip using quadratic curve sampling
            function drawStemAndTip(c, startX, startY, ctrlX, ctrlY, endX, endY, growProgress, thickness) {
                if (growProgress <= 0.005) return { x: startX, y: startY };

                const steps = 26;
                const maxStep = Math.floor(steps * growProgress);

                c.save();
                c.beginPath();
                let tipX = startX;
                let tipY = startY;

                for (let i = 0; i <= maxStep; i++) {
                    const t = i / steps;
                    const inv = 1 - t;
                    const px = inv * inv * startX + 2 * inv * t * ctrlX + t * t * endX;
                    const py = inv * inv * startY + 2 * inv * t * ctrlY + t * t * endY;
                    if (i === 0) c.moveTo(px, py);
                    else c.lineTo(px, py);
                    tipX = px;
                    tipY = py;
                }

                const sg = c.createLinearGradient(startX, startY, endX, endY);
                sg.addColorStop(0, 'rgba(110, 148, 86, 0.95)');
                sg.addColorStop(0.55, 'rgba(155, 198, 128, 0.98)');
                sg.addColorStop(1, 'rgba(205, 232, 175, 0.96)');
                c.strokeStyle = sg;
                c.lineWidth = thickness;
                c.lineCap = 'round';
                c.stroke();
                c.restore();

                return { x: tipX, y: tipY };
            }

            // Main Render Loop
            function render(now) {
                const elapsed = now - growthStart;
                const tGlobal = clamp(elapsed / GROW_DURATION, 0, 1);

                // Gentle breathing breeze sway
                const swayBase = Math.sin(now * 0.00125) * 0.032;
                const swayFast = Math.sin(now * 0.0021) * 0.015;

                // Clear offscreen buffer (where shaded flower geometry is painted)
                offCtx.clearRect(0, 0, offW, offH);

                // Anchor bouquet at bottom center of offscreen canvas
                const baseX = offW * 0.5;
                const baseY = offH * 1.03;
                const scaleUnit = Math.min(offW, offH * 0.92);

                // Bouquet definitions (3 blooming lilies + 1 elegant rising bud)
                const stems = [
                    // Left blooming lily
                    {
                        ctrlX: baseX - scaleUnit * 0.24,
                        ctrlY: baseY - offH * 0.34,
                        endX: baseX - scaleUnit * 0.27 + Math.sin(now * 0.0014 + 1) * scaleUnit * 0.018,
                        endY: offH * 0.48,
                        delay: 0.08,
                        radius: scaleUnit * 0.22,
                        rot: -0.42 + swayBase,
                        isBud: false,
                        leaves: [
                            { t: 0.38, ang: -1.15, len: scaleUnit * 0.26, w: scaleUnit * 0.045 },
                            { t: 0.55, ang: 0.72, len: scaleUnit * 0.2, w: scaleUnit * 0.038 }
                        ]
                    },
                    // Right elegant bud
                    {
                        ctrlX: baseX + scaleUnit * 0.22,
                        ctrlY: baseY - offH * 0.36,
                        endX: baseX + scaleUnit * 0.23 + Math.sin(now * 0.0015 + 2) * scaleUnit * 0.015,
                        endY: offH * 0.44,
                        delay: 0.16,
                        radius: scaleUnit * 0.2,
                        rot: 0.36 + swayFast,
                        isBud: true,
                        leaves: [
                            { t: 0.42, ang: 1.05, len: scaleUnit * 0.27, w: scaleUnit * 0.045 },
                            { t: 0.62, ang: -0.6, len: scaleUnit * 0.18, w: scaleUnit * 0.035 }
                        ]
                    },
                    // Upper right secondary bloom
                    {
                        ctrlX: baseX + scaleUnit * 0.11,
                        ctrlY: baseY - offH * 0.52,
                        endX: baseX + scaleUnit * 0.13 + Math.sin(now * 0.0012 + 0.5) * scaleUnit * 0.016,
                        endY: offH * 0.29,
                        delay: 0.22,
                        radius: scaleUnit * 0.18,
                        rot: 0.22 + swayBase * 1.1,
                        isBud: false,
                        leaves: [
                            { t: 0.34, ang: 0.92, len: scaleUnit * 0.24, w: scaleUnit * 0.04 }
                        ]
                    },
                    // Hero central giant lily
                    {
                        ctrlX: baseX + scaleUnit * 0.02,
                        ctrlY: baseY - offH * 0.48,
                        endX: baseX + Math.sin(now * 0.0011) * scaleUnit * 0.015,
                        endY: offH * 0.24,
                        delay: 0.0,
                        radius: scaleUnit * 0.27,
                        rot: -0.04 + swayBase * 0.9,
                        isBud: false,
                        leaves: [
                            { t: 0.28, ang: -0.95, len: scaleUnit * 0.28, w: scaleUnit * 0.048 },
                            { t: 0.45, ang: 0.85, len: scaleUnit * 0.24, w: scaleUnit * 0.042 },
                            { t: 0.64, ang: -0.65, len: scaleUnit * 0.18, w: scaleUnit * 0.034 }
                        ]
                    }
                ];

                // Draw stems & leaves first
                const tipPositions = [];
                for (let i = 0; i < stems.length; i++) {
                    const s = stems[i];
                    const localT = clamp((tGlobal - s.delay) / (1 - s.delay), 0, 1);
                    const stemGrow = easeOutCubic(clamp(localT / 0.58, 0, 1));
                    const tip = drawStemAndTip(
                        offCtx,
                        baseX + (i - 1.5) * scaleUnit * 0.025,
                        baseY,
                        s.ctrlX,
                        s.ctrlY,
                        s.endX,
                        s.endY,
                        stemGrow,
                        Math.max(1.8, scaleUnit * 0.022)
                    );
                    tipPositions.push({ tip, localT, stemGrow });

                    // Unfurl leaves along stem
                    for (let l = 0; l < s.leaves.length; l++) {
                        const lf = s.leaves[l];
                        if (stemGrow > lf.t) {
                            const inv = 1 - lf.t;
                            const lx = inv * inv * (baseX + (i - 1.5) * scaleUnit * 0.025)
                                + 2 * inv * lf.t * s.ctrlX + lf.t * lf.t * s.endX;
                            const ly = inv * inv * baseY + 2 * inv * lf.t * s.ctrlY + lf.t * lf.t * s.endY;
                            const leafGrow = easeOutCubic(clamp((stemGrow - lf.t) / 0.35, 0, 1));
                            drawLeaf(offCtx, lx, ly, lf.ang + swayFast, lf.len, lf.w, leafGrow);
                        }
                    }
                }

                // Draw blooming flower heads on top of stems
                for (let i = 0; i < stems.length; i++) {
                    const s = stems[i];
                    const info = tipPositions[i];
                    const bloomGrow = easeInOutQuad(clamp((info.localT - 0.38) / 0.62, 0, 1));
                    drawLilyHead(offCtx, info.tip.x, info.tip.y, s.radius, bloomGrow, s.rot, s.isBud);
                }

                // --- CLEAR MAIN CANVAS & RENDER GLOWING DOT-MATRIX / DIAMOND-ART ---
                ctx.clearRect(0, 0, width, height);

                // Subtle ghostly smoky glow behind the dotted flowers (like ethereal light trails)
                ctx.save();
                ctx.globalAlpha = 0.24;
                ctx.filter = 'blur(18px)';
                ctx.drawImage(offCanvas, 0, 0, offW, offH, 0, 0, width, height);
                ctx.restore();

                // Read pixels from the offscreen shaded lily geometry
                const imgData = offCtx.getImageData(0, 0, offW, offH).data;

                // Subtle shimmer wave running across the LED matrix
                const shimmerTime = now * 0.0028;

                // Render LED / diamond-art halftone pixels
                for (let y = 0; y < offH; y++) {
                    const rowOffset = y * offW;
                    for (let x = 0; x < offW; x++) {
                        const idx = (rowOffset + x) * 4;
                        const a = imgData[idx + 3];
                        if (a < 32) continue;

                        const r = imgData[idx];
                        const g = imgData[idx + 1];
                        const b = imgData[idx + 2];

                        // Perceived luminance determines dot size & radiance
                        const lum = (0.299 * r + 0.587 * g + 0.114 * b) / 255;
                        const twinkle = 0.88 + 0.12 * Math.sin(shimmerTime + x * 0.32 + y * 0.25);

                        // Diamond-art crisp pixel size scaled by brightness
                        const maxDot = gridStep * 0.82;
                        const dotSize = Math.max(1.2, maxDot * (0.34 + 0.66 * lum) * twinkle);

                        const px = x * gridStep + (gridStep - dotSize) * 0.5;
                        const py = y * gridStep + (gridStep - dotSize) * 0.5;

                        // Slight highlight boost for bright white-pink cores
                        const boost = lum > 0.7 ? 24 : 8;
                        const cr = Math.min(255, r + boost);
                        const cg = Math.min(255, g + boost);
                        const cb = Math.min(255, b + boost);

                        ctx.fillStyle = `rgba(${cr}, ${cg}, ${cb}, ${(a / 255) * 0.96})`;
                        ctx.fillRect(px, py, dotSize, dotSize);
                    }
                }

                // Draw twinkling star-like sparkles drifting around the petals
                for (let i = 0; i < ambientTwinkles.length; i++) {
                    const tw = ambientTwinkles[i];
                    tw.phase += tw.speed;
                    const alpha = Math.max(0, Math.sin(tw.phase));
                    if (alpha < 0.08) continue;

                    ctx.save();
                    ctx.translate(tw.x, tw.y);
                    ctx.globalAlpha = alpha * 0.75;
                    ctx.fillStyle = tw.color;
                    ctx.shadowBlur = 10;
                    ctx.shadowColor = tw.color;

                    // 4-point tiny diamond star
                    const sz = tw.size * (0.6 + 0.6 * alpha);
                    ctx.beginPath();
                    ctx.moveTo(0, -sz * 2.1);
                    ctx.quadraticCurveTo(0, 0, sz * 2.1, 0);
                    ctx.quadraticCurveTo(0, 0, 0, sz * 2.1);
                    ctx.quadraticCurveTo(0, 0, -sz * 2.1, 0);
                    ctx.quadraticCurveTo(0, 0, 0, -sz * 2.1);
                    ctx.fill();
                    ctx.restore();
                }

                // Draw interactive tap/click sparkle bursts
                for (let i = sparkles.length - 1; i >= 0; i--) {
                    const p = sparkles[i];
                    p.x += p.vx;
                    p.y += p.vy;
                    p.vx *= 0.96;
                    p.vy *= 0.96;
                    p.vy -= 0.02;
                    p.life -= p.decay;

                    if (p.life <= 0) {
                        sparkles.splice(i, 1);
                        continue;
                    }

                    const sz = p.size * p.life;
                    ctx.save();
                    ctx.globalAlpha = p.life;
                    ctx.fillStyle = p.color;
                    ctx.shadowBlur = 10;
                    ctx.shadowColor = p.color;
                    ctx.fillRect(p.x - sz * 0.5, p.y - sz * 0.5, sz, sz);
                    ctx.restore();
                }

                requestAnimationFrame(render);
            }

            window.onload = function () {
                growthStart = performance.now();
                requestAnimationFrame(render);
            };
        })();
    </script>
</body>
</html>