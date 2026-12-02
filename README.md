# Visual Booth <!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>VIRTUAL BOOTH - Capture Your Best Moments</title>
    <!-- Google Fonts -->
    <link href="https://fonts.googleapis.com/css2?family=Outfit:wght@300;400;500;600;700&family=Playfair+Display:ital,wght@0,600;1,400&display=swap" rel="stylesheet">
    <style>
        :root {
            --bg-color: #faf9f6;
            --primary: #ffb7c5;
            --primary-dark: #e89fb0;
            --text-main: #2b2b2b;
            --text-muted: #666666;
            --accent: #2b2b2b;
            --card-bg: #ffffff;
            --border-color: #e5e3de;
            --shadow: 0 10px 30px rgba(0,0,0,0.05);
            --radius: 16px;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            font-family: 'Outfit', sans-serif;
            background-color: var(--bg-color);
            color: var(--text-main);
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            overflow-x: hidden;
        }

        /* Navbar */
        header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 1.2rem 5%;
            background: rgba(255, 255, 255, 0.85);
            backdrop-filter: blur(10px);
            position: sticky;
            top: 0;
            z-index: 1000;
            border-bottom: 1px solid var(--border-color);
        }

        .logo {
            font-weight: 700;
            font-size: 1.3rem;
            letter-spacing: 1px;
            color: var(--accent);
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .logo span {
            color: #ff8fa3;
        }

        nav ul {
            display: flex;
            list-style: none;
            gap: 2rem;
        }

        nav a {
            text-decoration: none;
            color: var(--text-muted);
            font-weight: 500;
            transition: color 0.3s;
            cursor: pointer;
            font-size: 0.95rem;
        }

        nav a:hover, nav a.active {
            color: var(--accent);
            font-weight: 600;
        }

        /* Views / Pages */
        .view {
            display: none;
            flex: 1;
            animation: fadeIn 0.4s ease-in-out forwards;
        }

        .view.active {
            display: flex;
            flex-direction: column;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(8px); }
            to { opacity: 1; transform: translateY(0); }
        }

        /* Landing Page (Home) */
        #home {
            justify-content: center;
            align-items: center;
            text-align: center;
            padding: 4rem 5%;
        }

        .hero-content {
            max-width: 700px;
        }

        .hero-badge {
            background-color: var(--primary);
            color: #5c3a42;
            padding: 6px 16px;
            border-radius: 50px;
            font-size: 0.85rem;
            font-weight: 600;
            letter-spacing: 0.5px;
            display: inline-block;
            margin-bottom: 1.5rem;
        }

        h1 {
            font-family: 'Playfair Display', serif;
            font-size.size: 3.5rem;
            font-size: clamp(2.5rem, 5vw, 4rem);
            margin-bottom: 1rem;
            color: var(--accent);
            line-height: 1.2;
        }

        .hero-content p {
            color: var(--text-muted);
            font-size: 1.1rem;
            margin-bottom: 2.5rem;
            line-height: 1.6;
        }

        .btn {
            background-color: var(--accent);
            color: white;
            border: none;
            padding: 14px 32px;
            border-radius: 50px;
            font-size: 1rem;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(0,0,0,0.1);
            text-decoration: none;
            display: inline-flex;
            align-items: center;
            gap: 8px;
        }

        .btn:hover {
            transform: translateY(-2px);
            background-color: #000;
            box-shadow: 0 6px 20px rgba(0,0,0,0.15);
        }

        .btn-secondary {
            background-color: transparent;
            color: var(--accent);
            border: 2px solid var(--border-color);
        }

        .btn-secondary:hover {
            background-color: var(--border-color);
            color: var(--accent);
        }

        /* Booth Page */
        #booth {
            padding: 2rem 5%;
            max-width: 1200px;
            margin: 0 auto;
            width: 100%;
        }

        .booth-container {
            display: grid;
            grid-template-columns: 1fr 380px;
            gap: 2rem;
            align-items: start;
        }

        @media (max-width: 900px) {
            .booth-container {
                grid-template-columns: 1fr;
            }
        }

        .camera-section {
            background: var(--card-bg);
            border-radius: var(--radius);
            padding: 1.5rem;
            box-shadow: var(--shadow);
            border: 1px solid var(--border-color);
            display: flex;
            flex-direction: column;
            align-items: center;
            position: relative;
        }

        .camera-box {
            width: 100%;
            aspect-ratio: 4/3;
            background: #111;
            border-radius: 12px;
            overflow: hidden;
            position: relative;
            display: flex;
            justify-content: center;
            align-items: center;
        }

        video, canvas.preview-canvas {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transform: scaleX(-1); /* Efek cermin */
        }

        /* Filter classes */
        .filter-vintage { filter: sepia(0.5) contrast(1.2) brightness(0.9); }
        .filter-bw { filter: grayscale(100%) contrast(1.3); }
        .filter-sepia { filter: sepia(100%); }
        .filter-softpink { filter: hue-rotate(310deg) saturate(1.4) brightness(1.1); }
        .filter-warm { filter: sepia(0.3) saturate(1.5) hue-rotate(-10deg); }
        .filter-cool { filter: hue-rotate(180deg) saturate(1.2); }
        .filter-retro { filter: contrast(1.4) saturate(0.8) sepia(0.3); }

        .countdown-overlay {
            position: absolute;
            top: 0; left: 0; width: 100%; height: 100%;
            background: rgba(0,0,0,0.4);
            display: flex;
            justify-content: center;
            align-items: center;
            font-size: 6rem;
            font-weight: 700;
            color: white;
            font-family: 'Playfair Display', serif;
            display: none;
            z-index: 10;
        }

        .shutter-flash {
            position: absolute;
            top: 0; left: 0; width: 100%; height: 100%;
            background: white;
            opacity: 0;
            pointer-events: none;
            z-index: 20;
        }

        @keyframes flashAnim {
            0% { opacity: 1; }
            100% { opacity: 0; }
        }

        .camera-controls {
            margin-top: 1.5rem;
            display: flex;
            gap: 1rem;
            width: 100%;
            justify-content: center;
        }

        /* Control Panels (Sidebar) */
        .control-sidebar {
            background: var(--card-bg);
            border-radius: var(--radius);
            padding: 1.5rem;
            box-shadow: var(--shadow);
            border: 1px solid var(--border-color);
            display: flex;
            flex-direction: column;
            gap: 1.5rem;
        }

        .control-group h3 {
            font-size: 0.95rem;
            font-weight: 600;
            margin-bottom: 0.8rem;
            color: var(--accent);
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .filter-grid, .frame-grid, .layout-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 8px;
        }

        .option-btn {
            background: var(--bg-color);
            border: 1px solid var(--border-color);
            padding: 8px;
            border-radius: 8px;
            font-size: 0.8rem;
            font-weight: 500;
            cursor: pointer;
            text-align: center;
            transition: all 0.2s;
            font-family: 'Outfit', sans-serif;
        }

        .option-btn:hover {
            border-color: var(--primary-dark);
        }

        .option-btn.active {
            background: var(--primary);
            color: #5c3a42;
            border-color: var(--primary-dark);
            font-weight: 600;
        }

        /* Result View */
        #result-view {
            padding: 2rem 5%;
            max-width: 900px;
            margin: 0 auto;
            width: 100%;
            align-items: center;
            text-align: center;
        }

        .result-card {
            background: var(--card-bg);
            padding: 2rem;
            border-radius: var(--radius);
            box-shadow: var(--shadow);
            border: 1px solid var(--border-color);
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 1.5rem;
            width: 100%;
        }

        .canvas-preview-container {
            max-height: 550px;
            overflow-y: auto;
            border: 1px solid var(--border-color);
            border-radius: 8px;
            padding: 10px;
            background: #fff;
        }

        #finalCanvas {
            max-width: 100%;
            height: auto;
            display: block;
            margin: 0 auto;
            box-shadow: 0 4px 12px rgba(0,0,0,0.08);
        }

        .result-actions {
            display: flex;
            gap: 1rem;
            flex-wrap: wrap;
            justify-content: center;
        }

        /* Gallery View */
        #gallery {
            padding: 2rem 5%;
            max-width: 1200px;
            margin: 0 auto;
            width: 100%;
        }

        .section-title {
            font-family: 'Playfair Display', serif;
            font-size: 2.2rem;
            margin-bottom: 1.5rem;
            color: var(--accent);
        }

        .gallery-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
            gap: 1.5rem;
        }

        .gallery-item {
            background: var(--card-bg);
            border-radius: 12px;
            overflow: hidden;
            box-shadow: var(--shadow);
            border: 1px solid var(--border-color);
            display: flex;
            flex-direction: column;
            transition: transform 0.3s;
        }

        .gallery-item:hover {
            transform: translateY(-4px);
        }

        .gallery-img-wrap {
            background: #eee;
            padding: 10px;
            display: flex;
            justify-content: center;
            align-items: center;
            cursor: pointer;
        }

        .gallery-img-wrap img {
            width: 100%;
            height: auto;
            border-radius: 4px;
        }

        .gallery-footer {
            padding: 10px 15px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            background: white;
            border-top: 1px solid var(--border-color);
        }

        .gallery-date {
            font-size: 0.75rem;
            color: var(--text-muted);
        }

        .icon-btn {
            background: none;
            border: none;
            cursor: pointer;
            font-size: 1rem;
            color: var(--text-muted);
            transition: color 0.2s;
        }

        .icon-btn:hover { color: #d9534f; }

        .empty-gallery {
            grid-column: 1 / -1;
            text-align: center;
            padding: 4rem;
            color: var(--text-muted);
        }

        /* About View */
        #about {
            padding: 3rem 5%;
            max-width: 800px;
            margin: 0 auto;
            width: 100%;
        }

        .about-card {
            background: var(--card-bg);
            padding: 2.5rem;
            border-radius: var(--radius);
            box-shadow: var(--shadow);
            border: 1px solid var(--border-color);
            line-height: 1.7;
        }

        .about-card h2 {
            font-family: 'Playfair Display', serif;
            font-size: 2rem;
            margin-bottom: 1rem;
            color: var(--accent);
        }

        .about-card h3 {
            margin-top: 1.5rem;
            margin-bottom: 0.5rem;
            color: var(--accent);
        }

        .about-card p, .about-card ul {
            color: var(--text-muted);
            margin-bottom: 1rem;
        }

        .about-card ul {
            padding-left: 1.5rem;
        }

        /* Lightbox Modal */
        .lightbox {
            position: fixed;
            top: 0; left: 0; width: 100%; height: 100%;
            background: rgba(0,0,0,0.8);
            display: none;
            justify-content: center;
            align-items: center;
            z-index: 2000;
            padding: 2rem;
        }

        .lightbox.active { display: flex; }

        .lightbox-content {
            background: white;
            padding: 1.5rem;
            border-radius: var(--radius);
            max-height: 90vh;
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 1rem;
            position: relative;
        }

        .lightbox-content img {
            max-height: 70vh;
            width: auto;
            border-radius: 6px;
        }

        .close-lightbox {
            position: absolute;
            top: 10px; right: 15px;
            background: none; border: none;
            font-size: 1.5rem; cursor: pointer;
        }

        /* Footer info */
        footer {
            text-align: center;
            padding: 1.5rem;
            font-size: 0.85rem;
            color: var(--text-muted);
            border-top: 1px solid var(--border-color);
            margin-top: auto;
            background: white;
        }
    </style>
</head>
<body>

    <!-- Header & Navigasi -->
    <header>
        <div class="logo">VIRTUAL<span>BOOTH</span></div>
        <nav>
            <ul>
                <li><a onclick="switchView('home')" class="nav-link active" data-target="home">Home</a></li>
                <li><a onclick="switchView('booth')" class="nav-link" data-target="booth">Booth</a></li>
                <li><a onclick="switchView('gallery')" class="nav-link" data-target="gallery">Gallery</a></li>
                <li><a onclick="switchView('about')" class="nav-link" data-target="about">About</a></li>
            </ul>
        </nav>
    </header>

    <!-- 1. Halaman Utama (Home) -->
    <section id="home" class="view active">
        <div class="hero-content">
            <div class="hero-badge">✨ Modern Digital Photobooth</div>
            <h1>Capture Your Best Moments</h1>
            <p>Abadikan momen terbaikmu dengan mudah secara langsung dari perangkatmu. Pilih filter aesthetic, bingkai unik, dan simpan hasilnya selamanya!</p>
            <button class="btn" onclick="switchView('booth')">START PHOTOBOOTH 📸</button>
        </div>
    </section>

    <!-- 2. Halaman Kamera & Booth -->
    <section id="booth" class="view">
        <div class="booth-container">
            <div class="camera-section">
                <div class="camera-box" id="cameraBox">
                    <video id="videoElement" autoplay playsinline></video>
                    <div class="countdown-overlay" id="countdownOverlay">3</div>
                    <div class="shutter-flash" id="shutterFlash"></div>
                </div>
                <div class="camera-controls">
                    <button class="btn" id="startCaptureBtn" onclick="startPhotoSession()">Mulai Foto 📷</button>
                    <button class="btn btn-secondary" onclick="switchCamera()">Ganti Kamera 🔄</button>
                </div>
            </div>

            <!-- Panel Pengaturan (Filter, Frame, Layout) -->
            <div class="control-sidebar">
                <div class="control-group">
                    <h3>Filter Foto</h3>
                    <div class="filter-grid">
                        <button class="option-btn active" onclick="setFilter('none', this)">Original</button>
                        <button class="option-btn" onclick="setFilter('filter-vintage', this)">Vintage</button>
                        <button class="option-btn" onclick="setFilter('filter-bw', this)">B & W</button>
                        <button class="option-btn" onclick="setFilter('filter-sepia', this)">Sepia</button>
                        <button class="option-btn" onclick="setFilter('filter-softpink', this)">Soft Pink</button>
                        <button class="option-btn" onclick="setFilter('filter-warm', this)">Warm</button>
                        <button class="option-btn" onclick="setFilter('filter-cool', this)">Cool</button>
                        <button class="option-btn" onclick="setFilter('filter-retro', this)">Retro</button>
                    </div>
                </div>

                <div class="control-group">
                    <h3>Pilihan Frame</h3>
                    <div class="frame-grid">
                        <button class="option-btn active" onclick="setFrame('classic', this)">Classic White</button>
                        <button class="option-btn" onclick="setFrame('pink', this)">Pink Aesthetic</button>
                        <button class="option-btn" onclick="setFrame('black', this)">Black Minimal</button>
                        <button class="option-btn" onclick="setFrame('vintage', this)">Vintage Film</button>
                        <button class="option-btn" onclick="setFrame('retro', this)">Retro Strip</button>
                        <button class="option-btn" onclick="setFrame('cute', this)">Cute Sticker</button>
                    </div>
                </div>

                <div class="control-group">
                    <h3>Layout Foto</h3>
                    <div class="layout-grid">
                        <button class="option-btn" onclick="setLayout(2, this)">2 Foto</button>
                        <button class="option-btn" onclick="setLayout(3, this)">3 Foto</button>
                        <button class="option-btn active" onclick="setLayout(4, this)">4 Vertikal</button>
                        <button class="option-btn" onclick="setLayout('grid4', this)">4 Grid</button>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- 3. Halaman Hasil Foto (Result View) -->
    <section id="result-view" class="view">
        <div class="result-card">
            <h2 class="section-title" style="margin-bottom: 0;">Hasil Photostrip Kamu! ✨</h2>
            <div class="canvas-preview-container">
                <canvas id="finalCanvas"></canvas>
            </div>
            <div class="result-actions">
                <button class="btn" onclick="downloadPhoto()">Unduh Foto 💾</button>
                <button class="btn btn-secondary" onclick="sharePhoto()" id="shareBtn">Bagikan 🔗</button>
                <button class="btn btn-secondary" onclick="switchView('booth'); startCamera();">Foto Ulang 🔄</button>
            </div>
        </div>
    </section>

    <!-- 4. Halaman Galeri (Gallery) -->
    <section id="gallery" class="view">
        <h2 class="section-title">Galeri Foto Saya</h2>
        <div class="gallery-grid" id="galleryGrid">
            <!-- Data galeri akan dimuat melalui JavaScript -->
        </div>
    </section>

    <!-- 5. Halaman About -->
    <section id="about" class="view">
        <div class="about-card">
            <h2>Tentang VIRTUAL BOOTH</h2>
            <p><strong>Virtual Booth</strong> adalah aplikasi photobooth digital interaktif berbasis web yang dirancang untuk memberikan pengalaman berfoto seperti booth fisik profesional secara langsung melalui browser perangkat Anda.</p>
            
            <h3>Tujuan Pembuatan</h3>
            <p>Aplikasi ini dibuat sebagai sarana eksplorasi teknologi web modern (HTML5 Canvas, MediaDevices API, LocalStorage) yang dikemas dengan antarmuka estetis, ringan, dan menyenangkan.</p>

            <h3>Cara Penggunaan</h3>
            <ul>
                <li>Masuk ke menu <strong>Booth</strong> dan izinkan akses kamera perangkat.</li>
                <li>Pilih filter warna, bingkai (*frame*), serta tata letak (*layout*) sesuai selera.</li>
                <li>Klik tombol <strong>Mulai Foto</strong> dan bersiaplah bergaya mengikuti hitung mundur otomatis.</li>
                <li>Unduh hasil photostrip atau simpan ke dalam galeri browser Anda!</li>
            </ul>
        </div>
    </section>

    <!-- Lightbox Modal untuk Galeri -->
    <div class="lightbox" id="lightbox">
        <div class="lightbox-content">
            <button class="close-lightbox" onclick="closeLightbox()">&times;</button>
            <img id="lightboxImg" src="" alt="Zoomed Photo">
            <div style="display: flex; gap: 1rem;">
                <button class="btn" id="lightboxDownload">Unduh Foto</button>
                <button class="btn btn-secondary" id="lightboxDelete" style="color: #d9534f; border-color: #d9534f;">Hapus</button>
            </div>
        </div>
    </div>

    <!-- Footer -->
    <footer>
        <p>&copy; 2026 VIRTUAL BOOTH. Dibuat dengan semangat untuk Tugas Informatika.</p>
    </footer>

    <!-- JavaScript Logika Aplikasi -->
    <script>
        let video = document.getElementById('videoElement');
        let currentStream = null;
        let useFrontCamera = true;
        let currentFilter = 'none';
        let currentFrame = 'classic';
        let currentLayout = 4; // default 4 vertikal
        let capturedImages = [];
        let finalDataUrl = '';

        // Navigasi Single-Page Application (SPA)
        function switchView(viewId) {
            document.querySelectorAll('.view').forEach(v => v.classList.remove('active'));
            document.querySelectorAll('.nav-link').forEach(l => l.classList.remove('active'));
            
            document.getElementById(viewId).classList.add('active');
            const activeLink = document.querySelector(`[data-target="${viewId}"]`);
            if(activeLink) activeLink.classList.add('active');

            if(viewId === 'booth') {
                startCamera();
            } else {
                stopCamera();
            }

            if(viewId === 'gallery') {
                renderGallery();
            }
            window.scrollTo(0, 0);
        }

        // Web MediaDevices API - Kamera
        async function startCamera() {
            stopCamera();
            try {
                const constraints = {
                    video: { facingMode: useFrontCamera ? 'user' : 'environment', width: { ideal: 1280 }, height: { ideal: 720 } },
                    audio: false
                };
                currentStream = await navigator.mediaDevices.getUserMedia(constraints);
                video.srcObject = currentStream;
            } catch (err) {
                alert("Tidak dapat mengakses kamera. Pastikan Anda memberikan izin akses kamera pada browser.");
                console.error(err);
            }
        }

        function stopCamera() {
            if(currentStream) {
                currentStream.getTracks().forEach(track => track.stop());
                currentStream = null;
            }
        }

        function switchCamera() {
            useFrontCamera = !useFrontCamera;
            startCamera();
        }

        // Pengaturan Filter, Frame, & Layout
        function setFilter(filterName, btnElement) {
            currentFilter = filterName;
            video.className = filterName;
            updateActiveButton(btnElement);
        }

        function setFrame(frameName, btnElement) {
            currentFrame = frameName;
            updateActiveButton(btnElement);
        }

        function setLayout(layoutVal, btnElement) {
            currentLayout = layoutVal;
            updateActiveButton(btnElement);
        }

        function updateActiveButton(btn) {
            const parent = btn.parentElement;
            parent.querySelectorAll('.option-btn').forEach(b => b.classList.remove('active'));
            btn.classList.add('active');
        }

        // Sesi Foto Otomatis dengan Hitung Mundur
        async function startPhotoSession() {
            capturedImages = [];
            const count = (currentLayout === 'grid4') ? 4 : (typeof currentLayout === 'number' ? currentLayout : 4);
            const countdownEl = document.getElementById('countdownOverlay');
            const flashEl = document.getElementById('shutterFlash');
            const captureBtn = document.getElementById('startCaptureBtn');
            
            captureBtn.disabled = true;

            for(let i = 0; i < count; i++) {
                // Hitung mundur 3, 2, 1
                countdownEl.style.display = 'flex';
                for(let c = 3; c > 0; c--) {
                    countdownEl.innerText = c;
                    await new Promise(r => setTimeout(r, 1000));
                }
                countdownEl.style.display = 'none';

                // Efek Kilatan Shutter
                flashEl.style.animation = 'none';
                flashEl.offsetHeight; // trigger reflow
                flashEl.style.animation = 'flashAnim 0.4s ease-out';

                // Ambil Gambar dari Video ke Canvas Sementara
                let canvasTemp = document.createElement('canvas');
                canvasTemp.width = video.videoWidth || 640;
                canvasTemp.height = video.videoHeight || 480;
                let ctxTemp = canvasTemp.getContext('2d');

                // Jika kamera depan, balik gambar agar natural
                if(useFrontCamera) {
                    ctxTemp.translate(canvasTemp.width, 0);
                    ctxTemp.scale(-1, 1);
                }

                // Terapkan filter CSS ke Canvas konteks jika didukung
                if(currentFilter !== 'none') {
                    ctxTemp.filter = window.getComputedStyle(video).filter;
                }

                ctxTemp.drawImage(video, 0, 0, canvasTemp.width, canvasTemp.height);
                capturedImages.push(canvasTemp.toDataURL('image/jpeg'));

                // Jeda antar foto jika belum foto terakhir
                if(i < count - 1) {
                    await new Promise(r => setTimeout(r, 1500));
                }
            }

            captureBtn.disabled = false;
            stopCamera();
            generatePhotostrip();
            switchView('result-view');
        }

        // HTML5 Canvas 2D Compositor (Menggabungkan Foto, Filter, & Frame)
        function generatePhotostrip() {
            const canvas = document.getElementById('finalCanvas');
            const ctx = canvas.getContext('2d');

            const imgObjects = [];
            let loadedCount = 0;

            capturedImages.forEach((src, index) => {
                const img = new Image();
                img.src = src;
                img.onload = () => {
                    imgObjects[index] = img;
                    loadedCount++;
                    if(loadedCount === capturedImages.length) {
                        drawComposite(canvas, ctx, imgObjects);
                    }
                }
            });
        }

        function drawComposite(canvas, ctx, imgs) {
            const padding = 30;
            const photoWidth = 600;
            const photoHeight = 450; // rasio 4:3
            const gap = 20;
            const headerHeight = 80;
            const footerHeight = 70;

            let cols = 1;
            let rows = imgs.length;

            if(currentLayout === 'grid4') {
                cols = 2;
                rows = 2;
            }

            const innerWidth = (cols * photoWidth) + ((cols - 1) * gap);
            const innerHeight = (rows * photoHeight) + ((rows - 1) * gap);

            canvas.width = innerWidth + (padding * 2);
            canvas.height = innerHeight + headerHeight + footerHeight + (padding * 2);

            // Warna Background / Bingkai
            let bgColor = '#ffffff';
            let frameAccent = '#f0f0f0';
            if(currentFrame === 'pink') { bgColor = '#fff0f3'; frameAccent = '#ffb7c5'; }
            if(currentFrame === 'black') { bgColor = '#1a1a1a'; frameAccent = '#333333'; }
            if(currentFrame === 'vintage') { bgColor = '#f4f1ea'; frameAccent = '#e3ded3'; }
            if(currentFrame === 'retro') { bgColor = '#fff9e6'; frameAccent = '#ffdb4d'; }
            if(currentFrame === 'cute') { bgColor = '#fff0f9'; frameAccent = '#ff99cc'; }

            ctx.fillStyle = bgColor;
            ctx.fillRect(0, 0, canvas.width, canvas.height);

            // Gambar Header / Judul Booth
            ctx.fillStyle = (currentFrame === 'black') ? '#ffffff' : '#2b2b2b';
            ctx.font = 'bold 32px "Playfair Display", serif';
            ctx.textAlign = 'center';
            ctx.fillText("VIRTUAL BOOTH", canvas.width / 2, padding + 40);

            // Gambar Foto-foto
            let startY = padding + headerHeight;
            let startX = padding;

            imgs.forEach((img, index) => {
                let r = Math.floor(index / cols);
                let c = index % cols;
                let x = startX + c * (photoWidth + gap);
                let y = startY + r * (photoHeight + gap);

                // Bingkai foto individual
                ctx.fillStyle = '#ffffff';
                ctx.fillRect(x - 8, y - 8, photoWidth + 16, photoHeight + 16);
                
                ctx.drawImage(img, x, y, photoWidth, photoHeight);
            });

            // Footer (Tanggal & Caption)
            let textY = canvas.height - padding - 25;
            ctx.font = '500 18px "Outfit", sans-serif';
            ctx.fillStyle = (currentFrame === 'black') ? '#cccccc' : '#666666';
            const dateStr = new Date().toLocaleDateString('id-ID', { dateStyle: 'long' });
            ctx.fillText(`✨ ${dateStr} • #VirtualBooth`, canvas.width / 2, textY);

            // Simpan hasil ke variabel global dan LocalStorage Gallery
            finalDataUrl = canvas.toDataURL('image/png');
            saveToGallery(finalDataUrl);
        }

        // LocalStorage Gallery Management
        function saveToGallery(dataUrl) {
            let gallery = JSON.parse(localStorage.getItem('virtual_booth_gallery')) || [];
            // Hindari duplikat beruntun
            if(gallery.length === 0 || gallery[0].url !== dataUrl) {
                gallery.unshift({
                    id: Date.now(),
                    url: dataUrl,
                    date: new Date().toLocaleDateString('id-ID', { day: 'numeric', month: 'short', year: 'numeric' })
                });
                // Batasi maksimal 20 foto terakhir
                if(gallery.length > 20) gallery.pop();
                localStorage.setItem('virtual_booth_gallery', JSON.stringify(gallery));
            }
        }

        function renderGallery() {
            const grid = document.getElementById('galleryGrid');
            let gallery = JSON.parse(localStorage.getItem('virtual_booth_gallery')) || [];

            if(gallery.length === 0) {
                grid.innerHTML = `<div class="empty-gallery"><h3>Belum ada foto di galeri.</h3><p>Ayo mulai sesi fotomu sekarang di menu Booth!</p></div>`;
                return;
            }

            grid.innerHTML = '';
            gallery.forEach(item => {
                const div = document.createElement('div');
                div.className = 'gallery-item';
                div.innerHTML = `
                    <div class="gallery-img-wrap" onclick="openLightbox('${item.url}', ${item.id})">
                        <img src="${item.url}" alt="Photostrip">
                    </div>
                    <div class="gallery-footer">
                        <span class="gallery-date">${item.date}</span>
                        <button class="icon-btn" onclick="deletePhoto(${item.id})" title="Hapus Foto">🗑️</button>
                    </div>
                `;
                grid.appendChild(div);
            });
        }

        function deletePhoto(id) {
            let gallery = JSON.parse(localStorage.getItem('virtual_booth_gallery')) || [];
            gallery = gallery.filter(item => item.id !== id);
            localStorage.setItem('virtual_booth_gallery', JSON.stringify(gallery));
            closeLightbox();
            renderGallery();
        }

        // Lightbox Modal Handler
        let activePhotoId = null;
        function openLightbox(url, id) {
            activePhotoId = id;
            document.getElementById('lightboxImg').src = url;
            document.getElementById('lightbox').classList.add('active');

            document.getElementById('lightboxDownload').onclick = function() {
                const a = document.createElement('a');
                a.href = url;
                a.download = `VirtualBooth-${id}.png`;
                a.click();
            };

            document.getElementById('lightboxDelete').onclick = function() {
                deletePhoto(id);
            };
        }

        function closeLightbox() {
            document.getElementById('lightbox').classList.remove('active');
        }

        // Tombol Unduh & Berbagi Utama
        function downloadPhoto() {
            if(!finalDataUrl) return;
            const a = document.createElement('a');
            a.href = finalDataUrl;
            a.download = `VirtualBooth-${Date.now()}.png`;
            a.click();
        }

        async function sharePhoto() {
            if(!finalDataUrl) return;
            if(navigator.share) {
                try {
                    const blob = await (await fetch(finalDataUrl)).blob();
                    const file = new File([blob], 'virtual-booth.png', { type: 'image/png' });
                    await navigator.share({
                        title: 'Virtual Booth Photo',
                        text: 'Lihat hasil photostrip ku dari Virtual Booth!',
                        files: [file]
                    });
                } catch (err) {
                    console.log('Gagal berbagi:', err);
                }
            } else {
                alert("Fitur Web Share tidak didukung di browser ini. Silakan gunakan tombol Unduh.");
            }
        }
    </script>
</body>
</html>
