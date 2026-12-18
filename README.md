# MerryXmas
<!DOCTYPE html>
<html lang="it">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
    <title>Cherry Flowers Lab - Christmas Interactive</title>
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            user-select: none;
            -webkit-user-select: none;
        }
        body, html {
            width: 100%;
            height: 100%;
            background-color: #030205;
            overflow: hidden;
            font-family: 'Courier New', Courier, monospace;
            cursor: grab;
        }
        body:active { cursor: grabbing; }
        canvas {
            display: block;
            width: 100vw;
            height: 100vh;
            background: radial-gradient(circle at center, #140f1a 0%, #020103 100%);
        }
        .info-overlay {
            position: absolute;
            top: 22px;
            left: 50%;
            transform: translateX(-50%);
            color: #f6d383;
            text-align: center;
            font-size: 13px;
            letter-spacing: 2px;
            text-transform: uppercase;
            text-shadow: 0 0 10px rgba(246, 211, 131, 0.7);
            pointer-events: none;
            z-index: 10;
            width: 92%;
            font-weight: bold;
        }
        .subtitle {
            font-size: 11px;
            color: #f7a8b8;
            margin-top: 6px;
            letter-spacing: 1px;
        }
        .toggle-btn {
            position: absolute;
            bottom: 28px;
            left: 50%;
            transform: translateX(-50%);
            background: rgba(246, 211, 131, 0.14);
            border: 1px solid rgba(246, 211, 131, 0.7);
            border-radius: 30px;
            color: #f6d383;
            padding: 12px 26px;
            font-size: 12px;
            letter-spacing: 1.5px;
            font-family: inherit;
            font-weight: bold;
            cursor: pointer;
            backdrop-filter: blur(5px);
            -webkit-backdrop-filter: blur(5px);
            transition: all 0.3s ease;
            z-index: 10;
            text-transform: uppercase;
        }
        .toggle-btn:hover {
            background: rgba(246, 211, 131, 0.3);
            color: #fff;
        }
    </style>
</head>
<body>

    <div class="info-overlay">
        <span id="instruction-title">✨ MUOVI PER RUOTARE • TOCCA PER IL QR CODE ✨</span>
        <div class="subtitle" id="instruction-sub">Trascina verso l'alto o premi il bottone</div>
    </div>

    <button class="toggle-btn" id="toggle-view">MOSTRA QR CODE</button>

    <canvas id="scene"></canvas>

    <script>
        const canvas = document.getElementById('scene');
        const ctx = canvas.getContext('2d');
        const toggleBtn = document.getElementById('toggle-view');
        const instTitle = document.getElementById('instruction-title');
        const instSub = document.getElementById('instruction-sub');

        let width = canvas.width = window.innerWidth;
        let height = canvas.height = window.innerHeight;

        const CHARS = ['#', '@', '%', '*', '+', '=', ':', '•'];
        const GOLD = '#f7d686';
        const GOLD_DARK = '#c9973e';
        const PINK = '#ffc2cf';
        const WHITE = '#fffbf2';

        // Stato vista e 3D
        let mode = 0; // 0 = Pallina, 1 = QR Code dritto
        let progress = 0;
        let rotX = 0, rotY = 0;
        let targetRotX = 0, targetRotY = 0;
        let isDragging = false, lastX = 0, lastY = 0;

        // Stelle di sfondo
        const stars = Array.from({ length: 140 }, () => ({
            x: Math.random() * width,
            y: Math.random() * height,
            r: Math.random() * 1.6 + 0.5,
            a: Math.random(),
            s: Math.random() * 0.02 + 0.005,
            c: Math.random() > 0.4 ? GOLD : PINK
        }));

        // Contenitori particelle reali
        let particles = [];
        let ready = false;

        // Carica un'immagine e la trasforma in una griglia di punti ASCII
        function sampleImage(src, step, maxSize, callback) {
            const img = new Image();
            img.crossOrigin = "anonymous";
            img.onload = () => {
                const off = document.createElement('canvas');
                const octx = off.getContext('2d');
                off.width = maxSize;
                off.height = maxSize;
                octx.drawImage(img, 0, 0, maxSize, maxSize);
                const data = octx.getImageData(0, 0, maxSize, maxSize).data;
                callback(data, maxSize, step);
            };
            img.onerror = () => {
                instTitle.innerText = "⚠️ CARICA logo.png E qr.png NELLA STESSA CARTELLA";
                instSub.innerText = "Controlla che i nomi dei file su GitHub siano esattamente logo.png e qr.png";
            };
            img.src = src;
        }

        // Genera la pallina 3D con il VERO logo frontale
        function buildScene() {
            const logoPts = [];
            const qrPts = [];

            sampleImage('logo.png', 2, 160, (data, size, step) => {
                const radius = 190;

                // 1. Punti del logo mappati sulla superficie frontale della sfera
                for (let y = 0; y < size; y += step) {
                    for (let x = 0; x < size; x += step) {
                        const i = (y * size + x) * 4;
                        const r = data[i], g = data[i+1], b = data[i+2], a = data[i+3];
                        const brightness = (r + g + b) / 3;

                        // Ignora lo sfondo nero del logo
                        if (a > 128 && brightness > 25) {
                            const nx = (x / size) * 2 - 1;
                            const ny = (y / size) * 2 - 1;
                            const d2 = nx * nx + ny * ny;

                            if (d2 <= 0.92) {
                                const px = nx * (radius * 0.85);
                                const py = ny * (radius * 0.85);
                                const pz = Math.sqrt(Math.max(0, 1 - d2)) * (radius * 0.85);

                                // Usa il colore reale del logo leggermente illuminato
                                const isDarkText = brightness < 185;
                                const color = isDarkText ? GOLD : `rgb(${r},${g},${b})`;
                                const char = isDarkText ? '#' : (brightness > 235 ? '•' : '*');

                                logoPts.push({
                                    bx: px, by: py, bz: pz,
                                    bc: color, bChar: char, bSize: isDarkText ? 7.5 : 5.5
                                });
                            }
                        }
                    }
                }

                // 2. Guscio dorato esterno della pallina (sfera 3D + bordo brillante)
                for (let i = 0; i < 650; i++) {
                    const phi = Math.acos(-1 + (2 * i) / 650);
                    const theta = Math.sqrt(650 * Math.PI) * phi;
                    const x = radius * Math.sin(phi) * Math.cos(theta);
                    const y = radius * Math.sin(phi) * Math.sin(theta);
                    const z = radius * Math.cos(phi);
                    logoPts.push({
                        bx: x, by: y, bz: z,
                        bc: Math.random() > 0.3 ? GOLD : GOLD_DARK,
                        bChar: CHARS[i % CHARS.length],
                        bSize: Math.random() * 4 + 7
                    });
                }

                // 3. Carica il VERO QR code dritto
                sampleImage('qr.png', 2, 160, (qData, qSize, qStep) => {
                    for (let y = 0; y < qSize; y += qStep) {
                        for (let x = 0; x < qSize; x += qStep) {
                            const i = (y * qSize + x) * 4;
                            const r = qData[i], g = qData[i+1], b = qData[i+2];
                            const brightness = (r + g + b) / 3;

                            // Prende i pixel dorati/scuri del QR code (esclude lo sfondo bianco)
                            const isGoldOrDark = brightness < 200 && (r - b > 30 || brightness < 120);
                            if (isGoldOrDark && x > 18 && x < qSize - 18 && y > 24 && y < qSize - 24) {
                                const px = ((x / qSize) - 0.5) * 420;
                                const py = ((y / qSize) - 0.5) * 420;
                                qrPts.push({
                                    qx: px, qy: py, qz: 0,
                                    qc: Math.random() > 0.15 ? GOLD : PINK,
                                    qChar: brightness < 110 ? '#' : '@',
                                    qSize: 8
                                });
                            }
                        }
                    }

                    // Abbina i punti per la transizione fluida
                    const total = Math.max(logoPts.length, qrPts.length);
                    particles = [];
                    for (let i = 0; i < total; i++) {
                        const l = logoPts[i % logoPts.length];
                        const q = qrPts[i % qrPts.length];
                        particles.push({
                            ...l, ...q,
                            phase: Math.random() * Math.PI * 2
                        });
                    }
                    ready = true;
                });
            });
        }

        function setMode(m) {
            mode = m;
            if (mode === 1) {
                targetRotX = 0; // Completamente DRITTO
                targetRotY = 0; // Completamente FRONTALE
                toggleBtn.innerText = "MOSTRA PALLINA";
                instTitle.innerText = "✨ SCANSIONA @CHERRYFLOWERS.LAB ✨";
                instSub.innerText = "Premi il bottone per tornare alla pallina";
            } else {
                targetRotX = 0;
                targetRotY = 0;
                toggleBtn.innerText = "MOSTRA QR CODE";
                instTitle.innerText = "✨ MUOVI PER RUOTARE • TOCCA PER IL QR CODE ✨";
                instSub.innerText = "Trascina verso l'alto o premi il bottone";
            }
        }

        toggleBtn.addEventListener('click', () => setMode(mode === 0 ? 1 : 0));

        // Controlli mouse & touch
        canvas.addEventListener('mousedown', (e) => { isDragging = true; lastX = e.clientX; lastY = e.clientY; });
        window.addEventListener('mouseup', () => { isDragging = false; });
        window.addEventListener('mousemove', (e) => {
            if (!isDragging || mode === 1) return;
            const dx = e.clientX - lastX;
            const dy = e.clientY - lastY;
            targetRotY += dx * 0.008;
            targetRotX += dy * 0.008;
            if (targetRotX < -0.9) setMode(1);
            lastX = e.clientX; lastY = e.clientY;
        });

        canvas.addEventListener('touchstart', (e) => { isDragging = true; lastX = e.touches[0].clientX; lastY = e.touches[0].clientY; });
        window.addEventListener('touchend', () => { isDragging = false; });
        window.addEventListener('touchmove', (e) => {
            if (!isDragging || mode === 1) return;
            const dx = e.touches[0].clientX - lastX;
            const dy = e.touches[0].clientY - lastY;
            targetRotY += dx * 0.01;
            targetRotX += dy * 0.01;
            if (targetRotX < -0.8) setMode(1);
            lastX = e.touches[0].clientX; lastY = e.touches[0].clientY;
        });

        function animate(t) {
            ctx.clearRect(0, 0, width, height);

            // Stelle
            stars.forEach(s => {
                s.a += s.s;
                ctx.globalAlpha = 0.3 + Math.abs(Math.sin(s.a)) * 0.6;
                ctx.fillStyle = s.c;
                ctx.beginPath();
                ctx.arc(s.x, s.y, s.r, 0, Math.PI * 2);
                ctx.fill();
            });
            ctx.globalAlpha = 1;

            if (!ready) {
                requestAnimationFrame(animate);
                return;
            }

            // Interpolazioni fluide
            const targetP = mode === 1 ? 1 : 0;
            progress += (targetP - progress) * 0.09;
            rotX += (targetRotX - rotX) * 0.09;
            rotY += (targetRotY - rotY) * 0.09;

            const cosX = Math.cos(rotX), sinX = Math.sin(rotX);
            const cosY = Math.cos(rotY), sinY = Math.sin(rotY);
            const cx = width / 2, cy = height / 2;
            const fov = 620;

            ctx.textAlign = 'center';
            ctx.textBaseline = 'middle';

            // Filo dorato in alto (solo in modalità pallina)
            if (progress < 0.7) {
                ctx.globalAlpha = 1 - progress;
                ctx.strokeStyle = GOLD;
                ctx.lineWidth = 2;
                ctx.beginPath();
                ctx.moveTo(cx, 0);
                ctx.lineTo(cx, cy - 190);
                ctx.stroke();
                ctx.globalAlpha = 1;
            }

            const renderList = [];
            for (let i = 0; i < particles.length; i++) {
                const p = particles[i];
                const x = p.bx * (1 - progress) + p.qx * progress;
                const y = p.by * (1 - progress) + p.qy * progress;
                const z = p.bz * (1 - progress) + p.qz * progress;

                const x1 = x * cosY - z * sinY;
                const z1 = z * cosY + x * sinY;
                const y1 = y * cosX - z1 * sinX;
                const z2 = z1 * cosX + y * sinX + 520;

                if (z2 > 50) {
                    const scale = fov / z2;
                    renderList.push({
                        sx: cx + x1 * scale,
                        sy: cy + y1 * scale,
                        z: z2,
                        c: progress > 0.5 ? p.qc : p.bc,
                        ch: progress > 0.5 ? p.qChar : p.bChar,
                        sz: (progress > 0.5 ? p.qSize : p.bSize) * scale
                    });
                }
            }

            renderList.sort((a, b) => b.z - a.z);
            for (let i = 0; i < renderList.length; i++) {
                const pt = renderList[i];
                ctx.fillStyle = pt.c;
                ctx.font = `bold ${pt.sz}px 'Courier New', monospace`;
                ctx.fillText(pt.ch, pt.sx, pt.sy);
            }

            requestAnimationFrame(animate);
        }

        window.addEventListener('resize', () => {
            width = canvas.width = window.innerWidth;
            height = canvas.height = window.innerHeight;
        });

        buildScene();
        requestAnimationFrame(animate);
    </script>
</body>
</html>
