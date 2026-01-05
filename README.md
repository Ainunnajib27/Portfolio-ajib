<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Portfolio Ainunnajib | Creative Designer</title>
    <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    
    <style>
        /* --- 1. VARIABLES & GLOBAL SETTINGS --- */
        :root {
            --bg-color: #FAFAFA;
            --text-main: #1e1e2f;
            --text-muted: #64748b;
            --accent-color: #4f46e5;
            --accent-hover: #4338ca;
            --radius-full: 999px;
            --shadow-soft: 0 10px 40px -10px rgba(0,0,0,0.05);
            --shadow-hover: 0 20px 40px -10px rgba(0,0,0,0.1);
        }

        html {
            scroll-behavior: smooth;
            scroll-padding-top: 100px;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Plus Jakarta Sans', sans-serif;
            background-color: var(--bg-color);
            color: var(--text-main);
            line-height: 1.6;
            overflow-x: hidden;
            background-image: 
                radial-gradient(circle at 10% 20%, rgba(79, 70, 229, 0.05) 0%, transparent 40%),
                radial-gradient(circle at 90% 80%, rgba(236, 72, 153, 0.05) 0%, transparent 40%);
        }

        a { text-decoration: none; color: inherit; display: inline-block; }

        .container { max-width: 1200px; margin: 0 auto; padding: 0 24px; }

        /* --- ANIMATIONS --- */
        @keyframes fadeUp {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }
        .animate-up { animation: fadeUp 0.8s cubic-bezier(0.2, 0.8, 0.2, 1) forwards; opacity: 0; }
        .delay-100 { animation-delay: 0.1s; }
        .delay-200 { animation-delay: 0.2s; }
        .delay-300 { animation-delay: 0.3s; }

        /* --- NAVBAR --- */
        .navbar-container {
            position: fixed; top: 20px; left: 0; right: 0;
            display: flex; justify-content: center; z-index: 1000; padding: 0 20px;
        }
        .navbar {
            background-color: rgba(255, 255, 255, 0.8);
            backdrop-filter: blur(16px); -webkit-backdrop-filter: blur(16px);
            border: 1px solid rgba(255, 255, 255, 0.6);
            padding: 12px 24px; border-radius: var(--radius-full);
            display: flex; align-items: center; justify-content: space-between;
            width: 100%; max-width: 900px;
            box-shadow: 0 8px 32px rgba(0, 0, 0, 0.04);
            transition: all 0.3s ease;
        }
        .nav-logo { font-weight: 800; font-size: 1.1rem; letter-spacing: -0.5px; color: var(--text-main); display: flex; align-items: center; gap: 8px; }
        .nav-logo::before { content: ''; width: 10px; height: 10px; background: var(--accent-color); border-radius: 50%; display: block; }
        .nav-links { display: flex; gap: 8px; background: rgba(0,0,0,0.03); padding: 4px; border-radius: var(--radius-full); }
        .nav-link { font-size: 0.85rem; font-weight: 500; color: var(--text-muted); padding: 8px 16px; border-radius: var(--radius-full); transition: all 0.3s; }
        .nav-link:hover { color: var(--text-main); background: #fff; box-shadow: 0 2px 8px rgba(0,0,0,0.05); }
        .nav-btn-contact { background-color: var(--text-main); color: #fff; padding: 10px 24px; border-radius: var(--radius-full); font-size: 0.9rem; font-weight: 600; transition: all 0.3s; box-shadow: 0 4px 12px rgba(0,0,0,0.1); }
        .nav-btn-contact:hover { background-color: var(--accent-color); transform: translateY(-2px); box-shadow: 0 8px 16px rgba(79, 70, 229, 0.2); }

        /* --- HERO SECTION --- */
        .hero { min-height: 100vh; display: flex; flex-direction: row; align-items: center; padding: 140px 20px 80px 20px; gap: 60px; max-width: 1200px; margin: 0 auto; }
        .hero-content { flex: 1.2; text-align: left; }
        .hero-quote-wrapper { background: #fff; padding: 16px 24px; border-radius: 16px 16px 16px 0; box-shadow: var(--shadow-soft); display: inline-block; margin-bottom: 24px; border: 1px solid rgba(0,0,0,0.03); }
        .hero-quote { color: var(--text-muted); font-size: 1rem; line-height: 1.6; font-style: italic; }
        .hero-name { font-size: 4.5rem; font-weight: 800; margin-bottom: 10px; letter-spacing: -2px; line-height: 1.4; background: linear-gradient(135deg, var(--text-main) 0%, #4b5563 100%); -webkit-background-clip: text; background-clip: text; -webkit-text-fill-color: transparent; }
        .hero-subtitle { color: var(--accent-color); font-size: 1.1rem; margin-bottom: 40px; font-weight: 600; letter-spacing: 0.5px; text-transform: uppercase; }
        .hero-buttons { display: flex; gap: 15px; }
        .btn { padding: 14px 32px; border-radius: var(--radius-full); font-weight: 600; cursor: pointer; transition: all 0.3s ease; font-size: 1rem; display: flex; align-items: center; gap: 8px; }
        .btn-black { background-color: var(--text-main); color: #fff; box-shadow: 0 4px 15px rgba(0,0,0,0.1); }
        .btn-black:hover { background-color: var(--accent-color); transform: translateY(-2px); }
        .btn-white { background-color: #fff; color: var(--text-main); border: 1px solid #eee; box-shadow: var(--shadow-soft); }
        .btn-white:hover { border-color: var(--text-main); transform: translateY(-2px); }

        .hero-image { flex: 1; display: flex; justify-content: center; position: relative; }
        .main-photo { width: 100%; max-width: 380px; height: auto; border-radius: 30px; box-shadow: 20px 20px 60px rgba(0,0,0,0.08); position: relative; z-index: 1; transition: transform 0.5s ease; }
        .image-wrapper:hover .main-photo { transform: scale(1.02); }
        
        .tech-icon { position: absolute; width: 70px; height: 70px; background: rgba(255, 255, 255, 0.9); backdrop-filter: blur(10px); border: 1px solid rgba(255,255,255,0.8); border-radius: 20px; box-shadow: 0 10px 30px rgba(0,0,0,0.1); display: flex; justify-content: center; align-items: center; z-index: 2; transition: all 0.3s; animation: float 4s ease-in-out infinite; }
        .tech-icon img { width: 55%; height: auto; object-fit: contain; }
        .tech-icon:hover { transform: scale(1.1) rotate(5deg); }
        .icon-1 { top: 30px; left: 20px; } .icon-2 { top: 60px; right: 30px; animation-delay: 0.8s; } .icon-3 { bottom: 80px; left: 30px; animation-delay: 0.4s; } .icon-4 { bottom: 40px; right: 10px; animation-delay: 1.2s; }
        @keyframes float { 0%, 100% { transform: translateY(0); } 50% { transform: translateY(-15px); } }

        /* --- 4. SHOWCASE (Bento Grid) --- */
        .showcase { padding: 100px 0; }
        .section-header { text-align: center; margin-bottom: 60px; }
        .section-tag { display: inline-block; padding: 6px 16px; background: rgba(79, 70, 229, 0.1); color: var(--accent-color); border-radius: var(--radius-full); font-size: 0.85rem; font-weight: 700; text-transform: uppercase; letter-spacing: 1px; margin-bottom: 16px; }
        .section-title { font-size: 3rem; font-weight: 800; color: var(--text-main); letter-spacing: -1px; }

        .bento-grid {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            grid-auto-rows: 260px; 
            gap: 24px;
        }

        .card { position: relative; border-radius: 24px; overflow: hidden; cursor: pointer; transition: all 0.4s ease; box-shadow: var(--shadow-soft); background: #fff; border: 1px solid rgba(0,0,0,0.03); }
        .card:hover { transform: translateY(-8px); box-shadow: var(--shadow-hover); z-index: 5; }

        /* --- GRID SPANS --- */
        .span-2x2 { grid-column: span 2; grid-row: span 2; }
        .span-col-2 { grid-column: span 2; }
        .span-row-2 { grid-row: span 2; }
        .span-1 { grid-column: span 1; }
        
        /* UPDATE: Span Khusus Poster A4 (2 Kolom x 3 Baris) */
        /* Rasio ini (sekitar 1:1.4) sangat mendekati A4 */
        .span-poster { 
            grid-column: span 2; 
            grid-row: span 3; 
        }

        .card-image-wrapper { width: 100%; height: 100%; overflow: hidden; }
        .card-image-wrapper img { width: 100%; height: 100%; object-fit: cover; transition: transform 0.6s cubic-bezier(0.2, 0.8, 0.2, 1); }
        
        /* Agar gambar poster fokus ke bagian atas (judul) jika ada sedikit crop */
        .span-poster .card-image-wrapper img {
            object-position: center top;
        }
        
        .card-image-wrapper { width: 100%; height: 100%; overflow: hidden; }
        .card-image-wrapper img { width: 100%; height: 100%; object-fit: cover; transition: transform 0.6s cubic-bezier(0.2, 0.8, 0.2, 1); }
        .span-poster .card-image-wrapper img { object-position: center center; }
        .card:hover .card-image-wrapper img { transform: scale(1.08); }

        .card-overlay { position: absolute; inset: 0; background: linear-gradient(to top, rgba(0,0,0,0.85) 0%, rgba(0,0,0,0.4) 50%, rgba(0,0,0,0) 100%); display: flex; flex-direction: column; justify-content: flex-end; padding: 30px; opacity: 0; transition: all 0.3s ease; }
        .card:hover .card-overlay { opacity: 1; }
        .overlay-category { font-size: 0.75rem; color: #a5b4fc; text-transform: uppercase; font-weight: 700; letter-spacing: 1px; margin-bottom: 8px; transform: translateY(20px); transition: transform 0.3s ease; }
        .overlay-title { color: #fff; font-size: 1.5rem; font-weight: 700; line-height: 1.2; margin-bottom: 8px; transform: translateY(20px); transition: transform 0.3s ease 0.1s; }
        .overlay-desc { color: rgba(255,255,255,0.8); font-size: 0.9rem; line-height: 1.5; transform: translateY(20px); transition: transform 0.3s ease 0.2s; display: -webkit-box; -webkit-line-clamp: 2; line-clamp: 2; -webkit-box-orient: vertical; overflow: hidden; }
        .card:hover .overlay-category, .card:hover .overlay-title, .card:hover .overlay-desc { transform: translateY(0); }

        /* --- EXPERIENCE --- */
        .experience-section { padding: 100px 0; background: #fff; position: relative; }
        .experience-section::before { content: ''; position: absolute; top: 50%; left: 0; width: 300px; height: 300px; background: radial-gradient(circle, rgba(79, 70, 229, 0.03) 0%, transparent 70%); z-index: 0; }
        .timeline { max-width: 800px; margin: 0 auto; position: relative; padding-left: 40px; }
        .timeline::before { content: ''; position: absolute; left: 0; top: 0; bottom: 0; width: 2px; background: #e2e8f0; border-radius: 2px; }
        .exp-item { position: relative; margin-bottom: 50px; }
        .exp-item::after { content: ''; position: absolute; left: -45px; top: 0px; width: 12px; height: 12px; background: var(--accent-color); border: 4px solid #fff; box-shadow: 0 0 0 1px #e2e8f0; border-radius: 50%; }
        .exp-role { font-size: 1.25rem; font-weight: 700; color: var(--text-main); }
        .exp-header { display: flex; justify-content: space-between; align-items: flex-start; margin-bottom: 12px; }
        .exp-company { color: var(--accent-color); font-weight: 600; font-size: 0.95rem; }
        .exp-date { font-size: 0.85rem; color: var(--text-muted); background: #f1f5f9; padding: 4px 12px; border-radius: 20px; font-weight: 500; }
        .exp-desc { color: var(--text-muted); font-size: 1rem; background: var(--bg-color); padding: 20px; border-radius: 12px; border: 1px solid rgba(0,0,0,0.03); }

        /* --- 6. CONTACT SECTION (UPDATED) --- */
        .contact-section {
            padding: 100px 0 140px 0; /* Padding bawah lebih besar */
            background-color: var(--text-main);
            color: #fff;
            border-radius: 40px 40px 0 0;
            margin-top: 40px;
            position: relative;
            overflow: hidden;
        }

        /* Dekorasi background contact */
        .contact-section::after {
            content: '';
            position: absolute;
            top: -20%;
            right: -10%;
            width: 500px;
            height: 500px;
            background: radial-gradient(circle, rgba(79, 70, 229, 0.15) 0%, transparent 70%);
            z-index: 0;
        }

        /* Grid Layout: Kiri (Text) & Kanan (Link Contacts) */
        .contact-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 60px;
            position: relative;
            z-index: 1;
            text-align: left; /* Default alignment */
        }

        .contact-left {
            display: flex;
            flex-direction: column;
            justify-content: center;
        }

        .contact-right {
            display: grid;
            grid-template-columns: 1fr 1fr; /* 2 Kolom untuk item kontak */
            gap: 20px;
        }

        .contact-title {
            font-size: 3.5rem;
            font-weight: 800;
            margin-bottom: 20px;
            letter-spacing: -1px;
            line-height: 1.1;
        }

        .contact-text {
            color: #94a3b8;
            font-size: 1.1rem;
            max-width: 450px;
            margin-bottom: 40px;
        }

        /* Card Kontak Style */
        .contact-card {
            background: rgba(255, 255, 255, 0.05);
            border: 1px solid rgba(255, 255, 255, 0.1);
            padding: 24px;
            border-radius: 20px;
            display: flex;
            flex-direction: column;
            gap: 12px;
            text-decoration: none;
            transition: all 0.3s ease;
        }

        .contact-card:hover {
            background: rgba(255, 255, 255, 0.1);
            transform: translateY(-5px);
            border-color: var(--accent-color);
        }

        .contact-icon {
            font-size: 1.8rem;
            color: var(--accent-color);
            margin-bottom: 8px;
        }

        .contact-label {
            font-size: 0.85rem;
            color: #94a3b8;
            font-weight: 500;
        }

        .contact-value {
            font-size: 1rem;
            font-weight: 700;
            color: #fff;
        }

        /* Tombol Utama (CTA) di kiri */
        .cta-button {
            display: inline-flex;
            align-items: center;
            gap: 12px;
            background: #fff;
            color: var(--text-main);
            padding: 16px 32px;
            border-radius: var(--radius-full);
            font-weight: 700;
            font-size: 1.1rem;
            transition: all 0.3s;
            width: fit-content;
        }

        .cta-button:hover {
            transform: translateY(-3px);
            box-shadow: 0 10px 30px rgba(255, 255, 255, 0.2);
        }

        @media (max-width: 900px) {
            .navbar { justify-content: space-between; } .nav-links { display: none; }
            .hero { flex-direction: column-reverse; padding-top: 120px; gap: 40px; text-align: center; }
            .hero-content { align-items: center; } .hero-buttons { justify-content: center; } .hero-name { font-size: 3rem; }
            .main-photo { max-width: 320px; } .icon-1 { left: 0; } .icon-2 { right: 0; }
            .bento-grid { grid-template-columns: 1fr; grid-auto-rows: 300px; }
            .span-2x2, .span-col-2, .span-row-2, .span-poster { grid-column: span 1; grid-row: span 1; }
            
            /* Responsive Contact */
            .contact-grid { grid-template-columns: 1fr; gap: 40px; text-align: center; }
            .contact-left { align-items: center; }
            .contact-title { font-size: 2.5rem; }
            .contact-right { grid-template-columns: 1fr; } /* Stack cards on mobile */
        }
    </style>
</head>
<body>

    <div class="navbar-container animate-up delay-100">
        <nav class="navbar">
            <a href="#home" class="nav-logo">Ainunnajib</a>
            <div class="nav-links">
                <a href="#home" class="nav-link">Home</a>
                <a href="#home" class="nav-link">About</a>
                <a href="#showcase" class="nav-link">Showcase</a>
                <a href="#experience" class="nav-link">Experience</a>
            </div>
            <a href="#contact" class="nav-btn-contact">Let's Talk</a>
        </nav>
    </div>

    <section id="home" class="hero">
        <div class="hero-content animate-up delay-200">
            <div class="hero-quote-wrapper">
                <p class="hero-quote">"Memiliki passion di bidang IT dan desain visual. Saya menggabungkan ilmu kesehatan masyarakat dengan IT dan estetika desain untuk menciptakan edukasi yang tidak hanya akurat, tapi juga menggerakkan."</p>
            </div>
            <h1 class="hero-name">Ainunnajib</h1>
            <p class="hero-subtitle">Public Health • Visual Communicator • Designer</p>
            <div class="hero-buttons">
                <a href="#contact" class="btn btn-black">Contact Me <i class="fas fa-arrow-right"></i></a>
                <a href="#showcase" class="btn btn-white">View Portfolio</a>
            </div>
        </div>
        <div class="hero-image animate-up delay-300">
            <div class="image-wrapper">
                <img src="Foto profil.png" alt="Foto Profil Ainunnajib" class="main-photo">
                <div class="tech-icon icon-1"><img src="Canva.png" alt="Canva"></div>
                <div class="tech-icon icon-2"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/figma/figma-original.svg" alt="Figma"></div>
                <div class="tech-icon icon-3"><img src="Davinci.png" alt="Davinci"></div>
                <div class="tech-icon icon-4"><img src="VSC.png" alt="VS Code"></div>
            </div>
        </div>
    </section>

    <section id="showcase" class="showcase">
        <div class="container">
            <div class="section-header animate-up">
                <span class="section-tag">Portfolio</span>
                <h2 class="section-title">Selected Works</h2>
            </div>
            
            <div class="bento-grid">
                
                <a href="project 1.html" class="card span-col-2">
                    <div class="card-image-wrapper">
                        <img src="d:\Project Ajib\Project BIOS\Cuplikan layar 2025-12-28 144441.png" alt="Web Project">
                        <div class="card-overlay">
                            <span class="overlay-category">Project Website</span>
                            <h3 class="overlay-title">Peta Sebaran Emosi</h3>
                            <p class="overlay-desc">Visualisasi data interaktif mood responden secara real-time.</p>
                        </div>
                    </div>
                </a>

                <a href="project 2.html" class="card span-poster">
                    <div class="card-image-wrapper">
                        <img src="d:\Perkuliahan\Tugas Semester 3\EPID\Poster EPID.png" alt="Poster Design">
                        <div class="card-overlay">
                            <span class="overlay-category">Graphic Design</span>
                            <h3 class="overlay-title">Poster</h3>
                            <p class="overlay-desc">Poster edukasi kesehatan dengan pendekatan visual modern.</p>
                        </div>
                    </div>
                </a>

                <a href="project 3.html" class="card span-poster">
                    <div class="card-image-wrapper">
                        <img src="d:\JOB\Volunteer Ephicfest\PAMFLET OFC.png" alt="Event Design">
                        <div class="card-overlay">
                            <span class="overlay-category">Graphic Design</span>
                            <h3 class="overlay-title">Pamflet event</h3>
                            <p class="overlay-desc">Visual identitas untuk EPHICFEST.</p>
                        </div>
                    </div>
                </a>

                <a href="#" class="card span-1">
                    <div class="card-image-wrapper">
                        <img src="d:\JOB\Mockup\2.png" alt="UI Design">
                        <div class="card-overlay">
                            <span class="overlay-category">Mockup</span>
                            <h3 class="overlay-title">Branding Product</h3>
                            <p class="overlay-desc">Visualisasi product desain pada gelas mug.</p>
                        </div>
                    </div>
                </a>

                <a href="#" class="card span-1">
                    <div class="card-image-wrapper">
                        <img src="d:\JOB\Mockup\3.png" alt="Tech">
                        <div class="card-overlay">
                            <span class="overlay-category">Mockup</span>
                            <h3 class="overlay-title">Branding Product</h3>
                            <p class="overlay-desc">Visualisasi product desain pada tas serut.</p>
                        </div>
                    </div>
                </a>

                <a href="#" class="card span-col-2">
                    <div class="card-image-wrapper">
                        <img src="d:\JOB\Volunteer Ephicfest\After Movie Ephicfest\FINAL-Thumbnail.jpg" alt="More Project">
                        <div class="card-overlay">
                            <span class="overlay-category">Videography</span>
                            <h3 class="overlay-title">Editing video event</h3>
                            <p class="overlay-desc">After movie event EPHICFEST.</p>
                        </div>
                    </div>
                </a>

                <a href="#" class="card span-1">
                    <div class="card-image-wrapper">
                        <img src="d:\JOB\Honkai Bella\PRABRORO.png" alt="More Project">
                        <div class="card-overlay">
                            <span class="overlay-category">Graphic Design</span>
                            <h3 class="overlay-title">Pricelist</h3>
                            <p class="overlay-desc">Freelance membuat desain pricelist.</p>
                        </div>
                    </div>
                </a>

                <a href="#" class="card span-1">
                    <div class="card-image-wrapper">
                        <img src="d:\JOB\Honkai Bella\PRABRORO (2).png" alt="More Project">
                        <div class="card-overlay">
                            <span class="overlay-category">Graphic Design</span>
                            <h3 class="overlay-title">Pricelist</h3>
                            <p class="overlay-desc">Freelance membuat desain pricelist.</p>
                        </div>
                    </div>
                </a>

                <a href="project 3.html" class="card span-poster">
                    <div class="card-image-wrapper">
                        <img src="d:\JOB\Poster Pahlawan (Bella)\Dr. Abdulrachman Saleh_Final.png" alt="Event Design">
                        <div class="card-overlay">
                            <span class="overlay-category">Graphic Design</span>
                            <h3 class="overlay-title">Poster</h3>
                            <p class="overlay-desc">Freelance membuat desain poster identitas pahlawan.</p>
                        </div>
                    </div>
                </a>

                <a href="project 3.html" class="card span-col-2">
                    <div class="card-image-wrapper">
                        <img src="d:\Back Up RealMe\FEED\lesung\Lesung.png" alt="Event Design">
                        <div class="card-overlay">
                            <span class="overlay-category">Graphic Design</span>
                            <h3 class="overlay-title">Feed Instagram Courseal</h3>
                            <p class="overlay-desc">Personal branding di Instagram.</p>
                        </div>
                    </div>
                </a>

                <a href="project 3.html" class="card span-1">
                    <div class="card-image-wrapper">
                        <img src="d:\Back Up RealMe\Color grading\Durmulen.jpeg" alt="Event Design">
                        <div class="card-overlay">
                            <span class="overlay-category">Photography</span>
                            <h3 class="overlay-title">Color Grading</h3>
                            <p class="overlay-desc">Street photography di pasar malam.</p>
                        </div>
                    </div>
                </a>

                <a href="project 3.html" class="card span-1">
                    <div class="card-image-wrapper">
                        <img src="d:\Back Up RealMe\Color grading\Color.jpeg" alt="Event Design">
                        <div class="card-overlay">
                            <span class="overlay-category">Photography</span>
                            <h3 class="overlay-title">Color Grading</h3>
                            <p class="overlay-desc">Potrait photography untuk poster film.</p>
                        </div>
                    </div>
                </a>

                <a href="project 3.html" class="card span-1">
                    <div class="card-image-wrapper">
                        <img src="d:\Back Up RealMe\Color grading\panning.jpeg" alt="Event Design">
                        <div class="card-overlay">
                            <span class="overlay-category">Photography</span>
                            <h3 class="overlay-title">Color Grading</h3>
                            <p class="overlay-desc">Panning shot (memotret menyesuaikan dengan kecepatan objek).</p>
                        </div>
                    </div>
                </a>

                <a href="project 3.html" class="card span-1">
                    <div class="card-image-wrapper">
                        <img src="d:\Back Up RealMe\Color grading\anajy.jpeg" alt="Event Design">
                        <div class="card-overlay">
                            <span class="overlay-category">Photography</span>
                            <h3 class="overlay-title">Color Grading</h3>
                            <p class="overlay-desc">Nature photography dengan tone warna soft cool.</p>
                        </div>
                    </div>
                </a>

                <a href="project 3.html" class="card span-1">
                    <div class="card-image-wrapper">
                        <img src="d:\Back Up RealMe\ntahlah\1735035790237.jpg" alt="Event Design">
                        <div class="card-overlay">
                            <span class="overlay-category">Photography</span>
                            <h3 class="overlay-title">Color Grading</h3>
                            <p class="overlay-desc">Product photography dengan highlight.</p>
                        </div>
                    </div>
                </a>

                <a href="project 3.html" class="card span-1">
                    <div class="card-image-wrapper">
                        <img src="d:\Back Up RealMe\Camera\IMG20240601155544.jpg" alt="Event Design">
                        <div class="card-overlay">
                            <span class="overlay-category">Photography</span>
                            <h3 class="overlay-title">Color Grading</h3>
                            <p class="overlay-desc">Leading line photography.</p>
                        </div>
                    </div>
                </a>

                <a href="project 3.html" class="card span-row-2">
                    <div class="card-image-wrapper">
                        <img src="d:\JOB\X-Banner\Chiking.png" alt="Event Design">
                        <div class="card-overlay">
                            <span class="overlay-category">Graphic Design</span>
                            <h3 class="overlay-title">X-Banner</h3>
                            <p class="overlay-desc">Infografis product.</p>
                        </div>
                    </div>
                </a>

                <a href="project 3.html" class="card span-row-2">
                    <div class="card-image-wrapper">
                        <img src="d:\JOB\X-Banner\Infografis.png" alt="Event Design">
                        <div class="card-overlay">
                            <span class="overlay-category">Graphic Design</span>
                            <h3 class="overlay-title">X-Banner</h3>
                            <p class="overlay-desc">Infografis epidemiologi penyakit menular seksual.</p>
                        </div>
                    </div>
                </a>

                <a href="project 3.html" class="card span-col-2">
                    <div class="card-image-wrapper">
                        <img src="d:\JOB\Volunteer Ephicfest\VBG TM JURI 2025.png" alt="Event Design">
                        <div class="card-overlay">
                            <span class="overlay-category">Graphic Design</span>
                            <h3 class="overlay-title">Virtual Background</h3>
                            <p class="overlay-desc">VBG untuk zoom meeting.</p>
                        </div>
                    </div>
                </a>

            </div>
        </div>
    </section>

    <section id="experience" class="experience-section">
        <div class="container">
            <div class="section-header">
                <span class="section-tag">Career Path</span>
                <h2 class="section-title">Experience</h2>
            </div>
            <div class="timeline">
                <div class="exp-item">
                <div class="exp-header">
                    <div>
                        <div class="exp-role">Wakil Ketua MPK (Majelis Perwakilan Kelas) </div>
                        <div class="exp-company">High School Org.</div>
                    </div>
                    <div class="exp-date">Okt 2022 - Okt 2023</div>
                </div>
                <div class="exp-desc">
                    <ul style="margin-left: 20px; margin-bottom: 0;">
                        <li style="margin-bottom: 8px;">Mengawasi dan mengevaluasi kinerja OSIS dalam melaksanakan program kerja sekolah untuk memastikan kesesuaian dengan visi misi.</li>
                        <li>Menjadi jembatan komunikasi strategis antara pihak sekolah dan siswa dalam menampung serta menindaklanjuti aspirasi siswa.</li>
                    </ul>
                </div>
            </div>
                <div class="exp-item">
                <div class="exp-header">
                    <div>
                        <div class="exp-role">Ketua Remus (Remaja Musholla) </div>
                        <div class="exp-company">High School Org.</div>
                    </div>
                    <div class="exp-date">Okt 2022 - Okt 2023</div>
                </div>
                <div class="exp-desc">
                    <ul style="margin-left: 20px; margin-bottom: 0;">
                        <li style="margin-bottom: 8px;">Bertanggung jawab penuh atas pengelolaan kegiatan keagamaan di lingkungan sekolah, termasuk peringatan hari besar Islam.</li>
                        <li>Mengelola jadwal petugas ibadah harian dan memastikan kebersihan serta kelengkapan inventaris fasilitas ibadah.</li>
                        <li>Membangun komunitas remaja yang solid melalui kegiatan rutin yang berfokus pada pengembangan karakter dan kerohanian.</li>
                    </ul>
                </div>
            </div>
                <div class="exp-item">
                <div class="exp-header">
                    <div>
                        <div class="exp-role">Koor. Divisi Perlengkapan PCE (Pasuruan Campus Expo) </div>
                        <div class="exp-company">Pasuruan Students Com.</div>
                    </div>
                    <div class="exp-date">Sept 2024 - Sept 2025</div>
                </div>
                <div class="exp-desc">
                    <ul style="margin-left: 20px; margin-bottom: 0;">
                        <li style="margin-bottom: 8px;">Memimpin tim dalam merencanakan, mendata, dan menyediakan seluruh kebutuhan logistik serta sarana prasarana acara.</li>
                        <li>Mengelola inventaris peralatan dan memastikan keamanan serta ketersediaan alat selama acara berlangsung.</li>
                        <li>Berkoordinasi dengan vendor eksternal dan menangani kendala teknis di lapangan secara cepat untuk memastikan kelancaran alur acara.</li>
                    </ul>
                </div>
            </div>
                <div class="exp-item">
                <div class="exp-header">
                    <div>
                        <div class="exp-role">Anggota Divisi Pubdok EPHICFEST </div>
                        <div class="exp-company">Public Health Event.</div>
                    </div>
                    <div class="exp-date">Mar 2025 - Mei 2025</div>
                </div>
                <div class="exp-desc">
                    <ul style="margin-left: 20px; margin-bottom: 0;">
                        <li style="margin-bottom: 8px;">Bertanggung jawab mendokumentasikan momen-momen selama acara (foto/video) untuk keperluan arsip dan konten media sosial.</li>
                        <li>Membantu penyebaran informasi acara melalui pembuatan materi visual (poster/pamflet) dan pengelolaan media sosial untuk meningkatkan awareness peserta.</li>
                    </ul>
                </div>
            </div>
                <div class="exp-item">
                <div class="exp-header">
                    <div>
                        <div class="exp-role">Anggota Divisi Pubdok HAORNAS </div>
                        <div class="exp-company">Faculty Event.</div>
                    </div>
                    <div class="exp-date">Juni 2025 - Okt 2025</div>
                </div>
                <div class="exp-desc">
                    <ul style="margin-left: 20px; margin-bottom: 0;">
                        <li style="margin-bottom: 8px;">Bertanggung jawab mendokumentasikan momen-momen selama acara (foto/video) untuk keperluan arsip dan konten media sosial.</li>
                        <li>Membantu penyebaran informasi acara melalui pembuatan materi visual (poster/pamflet) dan pengelolaan media sosial untuk meningkatkan awareness peserta.</li>
                    </ul>
                </div>
            </div>
        </div>
    </section>

    <section id="contact" class="contact-section">
        <div class="container">
            <div class="contact-grid">
                
                <div class="contact-left">
                    <h2 class="contact-title">Let's create something meaningful together.</h2>
                    <p class="contact-text">
                        Tertarik berkolaborasi? Saya selalu terbuka untuk diskusi mengenai proyek desain, kampanye kesehatan, atau kolaborasi kreatif lainnya.
                    </p>
                    <a href="https://wa.me/6288228405210" class="cta-button">
                        Start a Project <i class="fas fa-arrow-right"></i>
                    </a>
                </div>

                <div class="contact-right">
                    
                    <a href="mailto:ajibunn27@gmail.com" class="contact-card">
                        <i class="fas fa-envelope contact-icon"></i>
                        <div>
                            <span class="contact-label">Email Me</span>
                            <div class="contact-value">ajibunn27@gmail.com</div>
                        </div>
                    </a>

                    <a href="https://www.linkedin.com/in/ainunnajib-60b64a246/" target="_blank" class="contact-card">
                        <i class="fab fa-linkedin contact-icon"></i>
                        <div>
                            <span class="contact-label">Connect on</span>
                            <div class="contact-value">LinkedIn</div>
                        </div>
                    </a>

                    <a href="https://wa.me/6288228405210" target="_blank" class="contact-card">
                        <i class="fab fa-whatsapp contact-icon"></i>
                        <div>
                            <span class="contact-label">Chat on</span>
                            <div class="contact-value">WhatsApp</div>
                        </div>
                    </a>

                    <a href="https://www.instagram.com/n_ajiib/" target="_blank" class="contact-card">
                        <i class="fab fa-instagram contact-icon"></i>
                        <div>
                            <span class="contact-label">Follow on</span>
                            <div class="contact-value">Instagram</div>
                        </div>
                    </a>

                </div>
            </div>
        </div>
    </section>

</body>
</html>
