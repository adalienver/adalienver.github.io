---
layout: none
---

<html lang="tr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Enver Adalı — Çeviribilim, Çeviri Teknolojileri &amp; İngilizce Özel Ders</title>
  <meta name="description" content="Çeviribilim, Mütercim Tercümanlık perspektifi, yapay zekâ çağında çevirinin etik değeri, Subtitle Edit &amp; SDL Trados Studio sunumları ve yüz yüze / online İngilizce özel ders.">
  <meta name="keywords" content="Enver Adalı, Çeviribilim, Mütercim Tercümanlık, Subtitle Edit sunumu, SDL Trados Studio eğitimi, yapay zeka ve çeviri, yüz yüze İngilizce özel ders, online İngilizce özel ders, YDS, YÖKDİL, TOEFL">
  <meta name="robots" content="index, follow">
  <link rel="canonical" href="https://adalienver.site/">

  <!-- Open Graph / Sosyal Medya Önizleme -->
  <meta property="og:type" content="website">
  <meta property="og:title" content="Enver Adalı — Çeviribilim, Çeviri Teknolojileri &amp; Dil Eğitimi">
  <meta property="og:description" content="Mütercim Tercümanlık ve Çeviribilim perspektifi, Subtitle Edit &amp; SDL Trados Studio atölyeleri ve yüz yüze / online İngilizce özel ders.">
  <meta property="og:url" content="https://adalienver.site/">

  <!-- FONTS -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Lora:ital,wght@0,400;0,600;0,700;1,400&family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">

  <style>
    :root {
      --primary: #1a2b3d;
      --secondary: #2d5a6e;
      --accent: #d4a574;
      --accent-text: #9a6b3a;
      --muted: #5a6c7d;
      --light: #f5f7fa;
      --border: #dde3e8;
      --success: #2a7f62;
      --danger: #9b2c2c;
      --danger-bg: #fdf2f2;
      --text: #1f2937;
    }

    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    html { scroll-behavior: smooth; scroll-padding-top: 90px; }

    html, body {
      height: 100%;
      overflow-x: hidden;
      width: 100%;
    }

    body {
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
      background-color: #f4f6f9;
      color: var(--text);
      line-height: 1.65;
      -webkit-font-smoothing: antialiased;
      -moz-osx-font-smoothing: grayscale;
      display: flex;
      flex-direction: column;
      min-height: 100vh;
      position: relative;
    }

    /* TÜM SAYFA ARKA PLAN KOLAJI */
    body::before {
      content: "";
      position: fixed;
      inset: 0;
      z-index: -1;
      background-image:
        linear-gradient(135deg, rgba(255, 255, 255, 0.72) 0%, rgba(244, 246, 249, 0.66) 50%, rgba(255, 255, 255, 0.74) 100%),
        url('/assets/Picture2.webp'),
        url('/assets/translation-and-interpreting-scrabble-words.jpg');
      background-position: center center, center center, right center;
      background-size: cover, 420px auto, cover;
      background-repeat: no-repeat, repeat, no-repeat;
      background-blend-mode: normal, multiply, multiply;
    }

    /* NAVBAR */
    nav {
      background: rgba(255, 255, 255, 0.95);
      backdrop-filter: blur(8px);
      -webkit-backdrop-filter: blur(8px);
      border-bottom: 1px solid var(--border);
      box-shadow: 0 2px 8px rgba(0, 0, 0, 0.04);
      position: sticky;
      top: 0;
      z-index: 100;
    }

    .nav-container {
      max-width: 980px;
      margin: 0 auto;
      padding: 0 2rem;
      display: flex;
      justify-content: space-between;
      align-items: center;
      height: 70px;
      position: relative;
    }

    .nav-brand {
      font-family: 'Lora', serif;
      font-size: 1.3rem;
      font-weight: 700;
      color: var(--primary);
      text-decoration: none;
      letter-spacing: -0.5px;
    }

    .nav-brand small {
      display: block;
      font-size: 0.65rem;
      font-weight: 400;
      color: var(--accent-text);
      letter-spacing: 1px;
      text-transform: uppercase;
    }

    .nav-menu {
      display: flex;
      list-style: none;
      gap: 1.35rem;
      align-items: center;
    }

    .nav-menu a {
      text-decoration: none;
      color: var(--text);
      font-size: 0.9rem;
      font-weight: 500;
      transition: color 0.3s ease;
      position: relative;
    }

    .nav-menu a:hover,
    .nav-menu a.active {
      color: var(--accent-text);
    }

    .nav-menu a::after {
      content: '';
      position: absolute;
      bottom: -4px;
      left: 0;
      width: 0;
      height: 2px;
      background: var(--accent);
      transition: width 0.3s ease;
    }

    .nav-menu a:hover::after,
    .nav-menu a.active::after {
      width: 100%;
    }

    .nav-login-btn {
      background: var(--primary);
      color: #ffffff !important;
      padding: 0.45rem 0.95rem;
      border-radius: 5px;
      font-size: 0.85rem !important;
      transition: background 0.25s ease !important;
    }

    .nav-login-btn:hover {
      background: var(--secondary);
    }

    .nav-login-btn::after {
      display: none !important;
    }

    .hamburger {
      display: none;
      flex-direction: column;
      cursor: pointer;
      gap: 5px;
      padding: 10px;
      margin-right: -10px;
      z-index: 1001;
      position: relative;
      background: none;
      border: 0;
      user-select: none;
      -webkit-tap-highlight-color: transparent;
    }

    .hamburger span {
      width: 24px;
      height: 2px;
      background: var(--primary);
      border-radius: 2px;
      transition: all 0.3s ease;
      display: block;
    }

    /* LAYOUT */
    .container {
      max-width: 900px;
      width: 100%;
      margin: 0 auto;
      padding: 2.5rem 2rem;
      flex: 1;
    }

    /* HERO KARTI */
    header.hero-collage {
      background: rgba(255, 255, 255, 0.88);
      backdrop-filter: blur(8px);
      -webkit-backdrop-filter: blur(8px);
      border: 1px solid var(--border);
      border-top: 3px solid var(--primary);
      border-radius: 10px;
      padding: 2.3rem 2rem;
      margin-bottom: 2.3rem;
      box-shadow: 0 4px 18px rgba(26, 43, 61, 0.08);
      text-align: left;
    }

    .hero-inner {
      max-width: 680px;
    }

    .hero-kicker {
      display: inline-block;
      font-size: 0.74rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 1.1px;
      color: var(--secondary);
      background: rgba(255, 255, 255, 0.9);
      border: 1px solid var(--border);
      padding: 0.25rem 0.7rem;
      border-radius: 999px;
      margin-bottom: 0.75rem;
    }

    h1 {
      font-family: 'Lora', serif;
      font-size: 1.75rem;
      font-weight: 700;
      color: var(--primary);
      letter-spacing: -0.3px;
      margin-bottom: 0.35rem;
      line-height: 1.25;
    }

    .tagline {
      font-family: 'Lora', serif;
      font-size: 1.04rem;
      font-weight: 400;
      color: var(--secondary);
      font-style: italic;
      margin-bottom: 0.65rem;
    }

    .credentials {
      font-size: 0.9rem;
      color: var(--text);
      margin-bottom: 1.35rem;
      letter-spacing: 0.1px;
    }

    .social-links {
      display: flex;
      justify-content: flex-start;
      gap: 0.8rem;
      flex-wrap: wrap;
    }

    .social-links a {
      display: inline-flex;
      align-items: center;
      gap: 0.45rem;
      padding: 0.6rem 1.15rem;
      background: var(--primary);
      color: #fff;
      text-decoration: none;
      border-radius: 5px;
      font-size: 0.88rem;
      font-weight: 500;
      transition: all 0.25s ease;
      border: 1px solid var(--primary);
    }

    .social-links a:hover {
      background: #ffffff;
      color: var(--primary);
      transform: translateY(-2px);
    }

    .social-links a.secondary {
      background: rgba(255, 255, 255, 0.92);
      color: var(--primary);
      border: 1px solid var(--border);
    }

    .social-links a.secondary:hover {
      background: var(--primary);
      color: #fff;
    }

    .social-links a.accent-link {
      background: var(--accent);
      border-color: var(--accent);
      color: #fff;
    }

    .social-links a.accent-link:hover {
      background: var(--primary);
      border-color: var(--primary);
      color: #fff;
    }

    /* SECTIONS & CARDS */
    .section {
      background: rgba(255, 255, 255, 0.93);
      backdrop-filter: blur(6px);
      -webkit-backdrop-filter: blur(6px);
      border-radius: 8px;
      padding: 2.3rem;
      margin-bottom: 2.2rem;
      box-shadow: 0 2px 10px rgba(0, 0, 0, 0.06);
      border-top: 3px solid var(--primary);
      transition: box-shadow 0.3s ease;
    }

    .section:hover {
      box-shadow: 0 4px 16px rgba(0, 0, 0, 0.1);
    }

    .section.accent {
      border-top-color: var(--accent);
    }

    .section.success {
      border-top-color: var(--success);
    }

    .section-label {
      display: inline-block;
      font-size: 0.75rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 1px;
      color: var(--accent-text);
      margin-bottom: 0.8rem;
    }

    .section-label.success {
      color: var(--success);
    }

    h2 {
      font-family: 'Lora', serif;
      font-size: 1.65rem;
      font-weight: 600;
      color: var(--primary);
      margin-bottom: 1.15rem;
      line-height: 1.3;
    }

    h3 {
      font-family: 'Lora', serif;
      font-size: 1.2rem;
      font-weight: 600;
      color: var(--primary);
      margin-bottom: 0.8rem;
    }

    .section p {
      margin-bottom: 1rem;
    }

    .section p:last-child {
      margin-bottom: 0;
    }

    .quote {
      background: var(--light);
      border-left: 4px solid var(--accent);
      padding: 1.4rem;
      margin: 1.4rem 0;
      font-size: 0.98rem;
      font-style: italic;
      color: var(--primary);
      line-height: 1.75;
    }

    .features-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
      gap: 1.35rem;
      margin-top: 1.4rem;
    }

    .feature-box {
      background: var(--light);
      padding: 1.35rem;
      border-radius: 6px;
      border-left: 3px solid var(--accent);
      transition: all 0.3s ease;
    }

    .feature-box:hover {
      transform: translateY(-3px);
      border-left-color: var(--primary);
    }

    .feature-box strong {
      display: block;
      color: var(--primary);
      font-size: 0.98rem;
      margin-bottom: 0.5rem;
    }

    .feature-box p {
      font-size: 0.88rem;
      color: var(--muted);
      line-height: 1.6;
      margin: 0;
    }

    /* YAPAY ZEKÂ ÇEVİRİ HATALARI */
    #ai-hatalari {
      border-top-color: var(--secondary);
    }

    .sub-heading {
      font-family: 'Lora', serif;
      font-size: 1.12rem;
      color: var(--secondary);
      margin: 1.5rem 0 0.75rem;
      padding-bottom: 0.3rem;
      border-bottom: 2px solid var(--accent);
      display: inline-block;
    }

    .source-box {
      background: var(--light);
      border: 1px dashed var(--border);
      padding: 0.9rem 1.1rem;
      border-radius: 6px;
      font-size: 0.93rem;
      color: var(--primary);
      margin-bottom: 1rem;
    }

    .compare-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 1rem;
      margin: 1rem 0 1.4rem;
    }

    .compare-card {
      padding: 1.2rem;
      border-radius: 6px;
      border: 1px solid var(--border);
      font-size: 0.92rem;
    }

    .compare-card.bad {
      background: var(--danger-bg);
      border-left: 4px solid var(--danger);
    }

    .compare-card.good {
      background: #eef6f3;
      border-left: 4px solid var(--success);
    }

    .compare-tag {
      display: inline-block;
      font-size: 0.72rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.6px;
      margin-bottom: 0.5rem;
    }

    .compare-card.bad .compare-tag { color: var(--danger); }
    .compare-card.good .compare-tag { color: var(--success); }

    .error-list {
      display: flex;
      flex-direction: column;
      gap: 0.85rem;
      margin-top: 0.8rem;
    }

    .error-item {
      background: var(--light);
      border: 1px solid var(--border);
      border-radius: 6px;
      padding: 1rem 1.2rem;
      font-size: 0.9rem;
    }

    .error-item strong { color: var(--primary); }
    .wrong-text { color: var(--danger); text-decoration: line-through; font-weight: 500; }
    .right-text { color: var(--success); font-weight: 600; }

    .cta-group {
      display: flex;
      gap: 1rem;
      flex-wrap: wrap;
      align-items: center;
      margin-top: 1.6rem;
      padding-top: 1.4rem;
      border-top: 1px solid var(--border);
    }

    .btn {
      display: inline-flex;
      align-items: center;
      gap: 0.5rem;
      padding: 0.68rem 1.4rem;
      border-radius: 4px;
      font-size: 0.9rem;
      font-weight: 600;
      text-decoration: none;
      transition: all 0.3s ease;
      cursor: pointer;
      border: none;
    }

    .btn-primary {
      background: var(--primary);
      color: #fff;
      border: 1px solid var(--primary);
    }

    .btn-primary:hover {
      background: transparent;
      color: var(--primary);
      transform: translateY(-2px);
    }

    .btn-secondary {
      background: var(--accent);
      color: #fff;
      border: 1px solid var(--accent);
    }

    .btn-secondary:hover {
      background: var(--primary);
      border-color: var(--primary);
      transform: translateY(-2px);
    }

    .btn-outline {
      background: transparent;
      color: var(--primary);
      border: 1px solid var(--border);
    }

    .btn-outline:hover {
      background: var(--light);
      border-color: var(--primary);
    }

    .btn-success {
      background: var(--success);
      color: #fff;
      border: 1px solid var(--success);
    }

    .btn-success:hover {
      background: transparent;
      color: var(--success);
      transform: translateY(-2px);
    }

    .badge {
      display: inline-block;
      background: #ecf5e8;
      color: var(--success);
      padding: 0.35rem 0.85rem;
      border-radius: 999px;
      font-size: 0.8rem;
      font-weight: 600;
      border: 1px solid #c7e5b4;
    }

    .portal-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 1.4rem;
      margin-top: 1.4rem;
    }

    .portal-card {
      display: block;
      padding: 1.4rem;
      border: 1px solid var(--border);
      border-radius: 6px;
      text-decoration: none;
      color: inherit;
      transition: all 0.3s ease;
      background: #fafbfc;
    }

    .portal-card:hover {
      border-color: var(--accent);
      background: var(--light);
      transform: translateY(-3px);
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
    }

    .portal-card strong {
      display: block;
      font-size: 1.02rem;
      color: var(--primary);
      margin-bottom: 0.35rem;
    }

    .portal-card .description {
      font-size: 0.85rem;
      color: var(--muted);
      margin-bottom: 0.75rem;
    }

    .portal-card .portal-tag {
      display: inline-block;
      font-size: 0.75rem;
      color: var(--accent-text);
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.5px;
    }

    /* FOOTER */
    footer {
      background: var(--primary);
      color: white;
      padding: 3.2rem 2rem 2.2rem;
      margin-top: auto;
    }

    .footer-container {
      max-width: 900px;
      margin: 0 auto;
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 2rem;
      margin-bottom: 2rem;
    }

    .footer-section h4 {
      font-family: 'Lora', serif;
      font-size: 1.05rem;
      margin-bottom: 1rem;
      color: var(--accent);
    }

    .footer-section ul {
      list-style: none;
    }

    .footer-section ul li {
      margin-bottom: 0.7rem;
    }

    .footer-section a {
      color: #e2e8f0;
      text-decoration: none;
      font-size: 0.9rem;
      transition: color 0.3s ease;
    }

    .footer-section a:hover {
      color: var(--accent);
    }

    .footer-contact {
      font-size: 0.9rem;
      line-height: 1.8;
    }

    .footer-contact strong {
      display: block;
      color: var(--accent);
      margin-bottom: 0.2rem;
    }

    .footer-divider {
      border-top: 1px solid rgba(255, 255, 255, 0.12);
      padding-top: 1.8rem;
      text-align: center;
      color: #94a3b8;
      font-size: 0.85rem;
    }

    /* RESPONSIVE */
    @media (max-width: 860px) {
      .nav-container {
        padding: 0 1.2rem;
      }

      .nav-menu {
        display: none;
        position: absolute;
        top: 70px;
        left: 0;
        right: 0;
        flex-direction: column;
        background: white;
        padding: 1.5rem;
        border-bottom: 1px solid var(--border);
        box-shadow: 0 10px 25px rgba(0, 0, 0, 0.12);
        z-index: 1000;
        gap: 1rem;
      }

      .nav-menu.active {
        display: flex;
      }

      .hamburger {
        display: flex;
      }

      .container {
        padding: 1.5rem 1.2rem;
      }

      .section {
        padding: 1.6rem;
      }

      body::before {
        background-image:
          linear-gradient(to right, rgba(255, 255, 255, 0.84) 0%, rgba(244, 246, 249, 0.72) 55%, rgba(255, 255, 255, 0.36) 100%),
          url('/assets/Picture2.webp'),
          url('/assets/translation-and-interpreting-scrabble-words.jpg');
        background-position: center center, left center, right center;
        background-size: cover, 420px auto, auto 100%;
        background-repeat: no-repeat, repeat, no-repeat;
        background-blend-mode: normal, multiply, normal;
      }
    }
  </style>
  .pair-list {
      display: flex;
      flex-direction: column;
      gap: 0.65rem;
      margin-top: 0.4rem;
    }

    .pair-row {
      background: var(--light);
      border: 1px solid var(--border);
      border-radius: 6px;
      padding: 0.75rem 1rem;
      font-size: 0.9rem;
      line-height: 1.55;
    }

    .pair-row .pair-title {
      display: block;
      font-weight: 700;
      color: var(--primary);
      margin-bottom: 0.25rem;
      font-size: 0.88rem;
    }

    .pair-row .pair-detail {
      display: block;
      color: var(--muted);
      font-size: 0.82rem;
      margin-top: 0.2rem;
    }
</head>
<body>

  <!-- NAVBAR -->
  <nav aria-label="Ana gezinme">
    <div class="nav-container">
      <a href="/" class="nav-brand">
        <small>Enver Adalı</small>
        Çeviribilim &amp; Dil
      </a>
      <ul class="nav-menu" id="site-menu">
        <li><a href="/" class="active" aria-current="page">Ana Sayfa</a></li>
        <li><a href="/edebiyat/">Edebî Seçki</a></li>
        <li><a href="/kaynaklar/">Kaynaklar</a></li>
        <li><a href="/podcast.html">Podcast</a></li>
        <li><a href="#iletisim">İletişim</a></li>
        <li><a href="/login.html" class="nav-login-btn">Öğrenci Girişi</a></li>
      </ul>
      <button type="button" class="hamburger" id="menu-toggle" aria-label="Menüyü Aç/Kapat" aria-expanded="false" aria-controls="site-menu">
        <span></span>
        <span></span>
        <span></span>
      </button>
    </div>
  </nav>

  <!-- MAIN CONTENT -->
  <div class="container">

    <!-- HERO -->
    <header id="ana-sayfa" class="hero-collage">
      <div class="hero-inner">
        <span class="hero-kicker">Çeviribilim • Çeviri Teknolojileri • İngiliz Dili Eğitimi</span>
        <h1>Enver Adalı</h1>
        <p class="tagline">Metin, Kültür ve Teknoloji Ekseninde Çeviribilim &amp; Dil Eğitimi</p>
        <div class="credentials">
          <span>İngilizce Mütercim Tercümanlık (Lisans) &amp; İngiliz Dili ve Edebiyatı (Yüksek Lisans)</span>
        </div>
        <div class="social-links">
          <a href="/kaynaklar/#name" class="accent-link">
            ✉ Yüz Yüze &amp; Online İletişim
          </a>
          <a href="mailto:enveradali195@gmail.com" class="secondary">
            enveradali195@gmail.com
          </a>
          <a href="https://www.linkedin.com/in/enver-adalı/" target="_blank" rel="noopener noreferrer">
            💼 LinkedIn
          </a>
        </div>
      </div>
    </header>

    <!-- ÇEVİRİBİLİM, MÜTERCİM TERCÜMANLIK & YAPAY ZEKÂ PERSPEKTİFİ -->
    <section class="section" id="ceviribilim-perspektif">
      <span class="section-label">Dil, Teknoloji ve Uzmanlık</span>
      <h2>Yapay Zekâ Döneminde Çevirmenlik Neden Hâlâ Önemli?</h2>

      <p>Yapay zekâ ve makine çevirisi araçları işi gerçekten hızlandırdı. Ama çeviriyi tamamen insanın elinden almadı. Aksine, <strong>iyi çeviri yapan insanlara duyulan ihtiyaç arttı</strong>. Çünkü çeviri, kelimeleri rastgele yan yana koymakla bitmiyor. Metnin geçmişini, taşıdığı anlamları, kültürel göndermeleri ve bağlamı doğru şekilde yakalamak gerekiyor.</p>

      <p>İşte bu yüzden <strong>Mütercim Tercümanlık ve Çeviribilim bölümleri</strong> bugün daha fazla önem kazandı. Bu bölümler yalnızca yabancı dil öğretmiyor. Öğrencilere teknolojiyi akıllıca kullanmayı, ne zaman kendi kararlarını vermeleri gerektiğini ve kültürler arası iletişimin sorumluluğunu nasıl taşıyacaklarını öğretiyor.</p>

      <div class="quote">
        “Yapay zekâ olası olanı üretir; çevirmen ise metnin <em>etik sorumluluğunu</em>, <em>kültürel sadakatini</em> ve <em>insani anlamını</em> kurar.”
      </div>

      <div class="features-grid">
        <div class="feature-box">
          <strong>⚖️ Etik Sorumluluk &amp; Güven</strong>
          <p>Hukuki, tıbbi, akademik ve edebî metinlerde makine halüsinasyonlarını ve anlam kaymalarını denetleyecek etik özne yalnızca çevirmendir.</p>
        </div>
        <div class="feature-box">
          <strong>🧠 Kültürel &amp; Yorumbilimsel Derinlik</strong>
          <p>İroni, alt metin, deyimler ve tarihsel hafıza algoritmik kalıplara sığmaz; yorumlayıcı insan bilinci gerektirir.</p>
        </div>
        <div class="feature-box">
          <strong>⚙️ Teknolojiyi Yöneten Çevirmen</strong>
          <p>Çeviribilim eğitimi, çevirmeni teknolojinin pasif bir kullanıcısı olmaktan çıkarıp CAT ve altyazı yazılımlarını etkin kullanan bir uzmana dönüştürür.</p>
        </div>
      </div>
    </section>
<!-- YAPAY ZEKÂ ÇEVİRİ HATALARI (AKORDİYON - TANE TANE) -->
    <section class="section" id="ai-hatalari">
      <span class="section-label">Uygulamalı Örnekler</span>
      <h2>Yapay Zekâ Çeviri Hataları ve İnsan Emeği</h2>

      <p>Makine çevirisi doğru kelimeleri bulsa bile dilbilgisi, üslup, kurum adları ve Türkçe yazım kurallarında sık sık yanılır. Her bir hatayı ayrı ayrı görmek için başlıklara tıklayabilirsiniz:</p>

      <details class="ai-accordion">
        <summary>1. Örnek Cümle Karşılaştırması (Makine vs. İnsan)</summary>
        <div class="accordion-body">
          <div class="source-box">
            <strong>Kaynak cümle:</strong> “Yapay zekâ böyle çeviriyor, bu hatalı. İşte görüldüğü üzere insan emeğine ihtiyaç vardır.”
          </div>
          <div class="compare-grid">
            <div class="compare-card bad">
              <span class="compare-tag">✗ Makine Çevirisi (Hatalı)</span>
              <p><em>“AI translates like this, it is wrong. Here as it is seen, there is need of human labor.”</em></p>
              <p style="font-size: 0.82rem; color: var(--muted); margin-top: 0.5rem;">“need of” yerine <strong>need for</strong> gerekir; “as it is seen” ise İngilizcede doğal değildir.</p>
            </div>
            <div class="compare-card good">
              <span class="compare-tag">✓ İnsan Çevirisi (Doğal)</span>
              <p><em>“AI translates it this way, and this is wrong. As is evident, human labor is still indispensable.”</em></p>
              <p style="font-size: 0.82rem; color: var(--muted); margin-top: 0.5rem;">Bağlama, doğal sözdizimine ve hedef dilin üslubuna uygun aktarım.</p>
            </div>
          </div>
        </div>
      </details>

      <details class="ai-accordion">
        <summary>2. Deyimler &amp; Kurum Adları</summary>
        <div class="accordion-body">
          <div class="pair-list">
            <div class="pair-row">
              <span class="pair-title">Deyim: “Elinden geleni yapmak”</span>
              <span class="wrong-text">do what comes out of one's hand</span> → <span class="right-text">do one's best</span>
            </div>
            <div class="pair-row">
              <span class="pair-title">Kurum Adı: “Türk Dil Kurumu”</span>
              <span class="wrong-text">Turkish Language Institution</span> → <span class="right-text">Turkish Language Association</span>
            </div>
          </div>
        </div>
      </details>

      <details class="ai-accordion">
        <summary>3. Kesme İşareti Hataları (TDK Kuralı)</summary>
        <div class="accordion-body">
          <p style="font-size: 0.86rem; color: var(--muted); margin-bottom: 0.7rem;">Yapım eki almış özel adlara ve kurum/kurul adlarına gelen ekler kesme işaretiyle ayrılmaz:</p>
          <div class="pair-list">
            <div class="pair-row">
              <span class="wrong-text">Türk'çenin</span> → <span class="right-text">Türkçenin</span>
              <span class="pair-detail">Yapım eki almış özel adlara gelen ek ayrılmaz.</span>
            </div>
            <div class="pair-row">
              <span class="wrong-text">Ankara'lılar</span> → <span class="right-text">Ankaralılar</span>
              <span class="pair-detail">Yapım eki almış özel adlara gelen çokluk eki ayrılmaz.</span>
            </div>
            <div class="pair-row">
              <span class="wrong-text">Türk Dil Kurumu'nda</span> → <span class="right-text">Türk Dil Kurumunda</span>
              <span class="pair-detail">Kurum ve kuruluş adlarına gelen ekler ayrılmaz.</span>
            </div>
          </div>
        </div>
      </details>

      <details class="ai-accordion">
        <summary>4. Yalancı Eşdeğerler (False Friends)</summary>
        <div class="accordion-body">
          <div class="pair-list">
            <div class="pair-row">
              <span class="pair-title">actually</span>
              <span class="wrong-text">şu anda</span> → <span class="right-text">aslında / gerçekte</span>
              <span class="pair-detail">“Şu anda” için İngilizcede <strong>currently</strong> kullanılır.</span>
            </div>
            <div class="pair-row">
              <span class="pair-title">eventually</span>
              <span class="wrong-text">muhtemelen</span> → <span class="right-text">sonunda / nihayetinde</span>
              <span class="pair-detail">“Muhtemelen” için İngilizcede <strong>probably</strong> kullanılır.</span>
            </div>
            <div class="pair-row">
              <span class="pair-title">sensible</span>
              <span class="wrong-text">duygusal / hassas</span> → <span class="right-text">mantıklı / sağduyulu</span>
              <span class="pair-detail">“Hassas / duygusal” için İngilizcede <strong>sensitive</strong> kullanılır.</span>
            </div>
          </div>
        </div>
      </details>

      <details class="ai-accordion">
        <summary>5. Hukuki &amp; Tıbbi Terim Hataları</summary>
        <div class="accordion-body">
          <div class="pair-list">
            <div class="pair-row">
              <span class="pair-title">Hukuki: “The party shall pay...”</span>
              <span class="wrong-text">Taraf ödeyecektir (düz gelecek)</span> → <span class="right-text">Taraf ödemekle yükümlüdür / öder</span>
              <span class="pair-detail">Sözleşmelerde “shall” kipi basit gelecek zaman değil, bağlayıcı yükümlülük bildirir.</span>
            </div>
            <div class="pair-row">
              <span class="pair-title">Tıbbi: “positive test result”</span>
              <span class="wrong-text">olumlu / iyi haber</span> → <span class="right-text">bulgu/hastalık saptanan pozitif sonuç</span>
              <span class="pair-detail">Klinik bağlamda “pozitif” kelimesi iyiye işaret etmez.</span>
            </div>
            <div class="pair-row">
              <span class="pair-title">Tıbbi: “benign” / “malignant”</span>
              <span class="right-text">benign = iyi huylu</span> &nbsp;|&nbsp; <span class="right-text">malignant = kötü huylu</span>
              <span class="pair-detail">İki terimin bağlam içinde hatasız ayrılması yaşamsal önem taşır.</span>
            </div>
          </div>
        </div>
      </details>
    </section>

    <!-- SUBTITLE EDIT & SDL TRADOS STUDIO SUNUMLARI -->
    <section class="section success" id="ceviribilim-atolye">
      <span class="section-label success">Uygulamalı Sunumlar &amp; Mesleki Dayanışma</span>
      <h2>Subtitle Edit &amp; SDL Trados Studio Sunumları</h2>
      <p>Mütercim Tercümanlık ve Çeviribilim öğrencilerinin sektöre hazırlıklı adım atmalarına katkı sunmak amacıyla; uygulamalı <strong>Subtitle Edit</strong> ve <strong>SDL Trados Studio</strong> sunumları ve atölye çalışmaları gerçekleştiriyorum.</p>

      <div class="quote">
        <strong>Subtitle Edit</strong> sunumlarında zaman kodlama (time-coding), okuma hızı (CPS) dengesi, sahne geçişi senkronizasyonu ve görsel-işitsel çevirinin etik ilkeleri; <strong>SDL Trados Studio</strong> oturumlarında ise çeviri belleği (Translation Memory), terim yönetimi ve kalite güvencesi iş akışları uygulamalı olarak ele alınır.
      </div>

      <div class="cta-group">
        <p style="flex: 1; color: var(--text); font-size: 0.92rem; margin: 0;">Öğrenci toplulukları, bölüm etkinlikleri veya birebir yazılım danışmanlığı için yüz yüze ve online iletişime geçebilirsiniz.</p>
        <a href="/kaynaklar/#name" class="btn btn-success">
          🎬 Sunum &amp; Atölye İletişimi
        </a>
      </div>
    </section>



  
    </section>

    <!-- ÖZEL DERS -->
    <section class="section accent" id="dersler" aria-labelledby="baslik-ders">
      <div class="section-head">
        <div>
          <span class="section-label">Birebir Dil Eğitimi</span>
          <h2 id="baslik-ders">Yüz Yüze ve Online İngilizce Özel Ders</h2>
        </div>
        <span class="badge">Yüz Yüze / Online</span>
      </div>

      <p>Akademik ve dilbilimsel altyapımla; öğrencinin hedefine ve mevcut seviyesine göre yapılandırılmış <strong>yüz yüze ve online İngilizce özel ders</strong> desteği sunuyorum.</p>

      <div class="features-grid">
        <div class="feature-box">
          <strong><span aria-hidden="true">📚</span> Sınav Hazırlığı (YDS, YÖKDİL, TOEFL)</strong>
          <p>Akademik okuma stratejileri, ileri sözcük bilgisi, bağlaç analizi ve sınav odaklı kelime çalışmaları.</p>
        </div>
        <div class="feature-box">
          <strong><span aria-hidden="true">🎯</span> Okul Takviyesi ve LGS</strong>
          <p>Müfredata uyumlu kazanım pekiştirme, soru çözüm teknikleri ve temelden kalıcı dil becerisi.</p>
        </div>
        <div class="feature-box">
          <strong><span aria-hidden="true">🗣️</span> Konuşma ve Telaffuz</strong>
          <p>Akıcı sözlü ifade, telaffuz çalışması ve akademik ya da günlük iletişim becerisi.</p>
        </div>
      </div>

      <h3>Yazma Becerisi</h3>
      <p>Konuşma akıcılığı ile yazılı anlatım aynı şey değildir. Akademik başarıda, sınav performansında ve çeviri mesleğinde düzgün, mantıklı ve bağlama uygun yazmak belirleyici bir beceridir. Paragraf kurma, fikirleri bağlaçlarla birbirine bağlama ve tutarlı bir argüman geliştirme bu becerinin temelini oluşturur. Derslerimde yazmayı ayrı bir çalışma alanı olarak ele alıyorum; amaç, öğrencinin yalnızca doğru cümle kurması değil, düşüncesini okuyucuya açık ve ikna edici biçimde aktarmasıdır.</p>

      <div class="cta-group">
        <p style="flex: 1; color: var(--muted); font-size: 0.9rem;">Ders ücreti, süresi ve ön görüşme için e-posta ile yazabilirsiniz.</p>
        <a href="mailto:enveradali195@gmail.com?subject=Ders%20Talebi" class="btn btn-secondary">
          <span aria-hidden="true">✉</span> Ders Talebi
        </a>
      </div>
    </section>

    <!-- KURUMSAL BAĞLANTILAR -->
  <section class="section" aria-labelledby="baslik-baglanti">
      <h2 id="baslik-baglanti">Akademik Bağlantılar</h2>
      <div class="portal-grid">
        <a href="https://www.beykent.edu.tr/aday-ogrenci/bolumler-programlar/lisans/fen-edebiyat-fakultesi/ingilizce-mutercim-ve-tercumanlik" target="_blank" rel="noopener noreferrer" class="portal-card">
          <strong>İngilizce Mütercim ve Tercümanlık</strong>
          <div class="description">İstanbul Beykent Üniversitesi • Lisans Programı</div>
          <span class="portal-tag">Bölüm Detayı →</span>
        </a>
        <a href="https://lisansustu.beykent.edu.tr/yuksek-lisans/ingiliz-dili-ve-edebiyati-abd" target="_blank" rel="noopener noreferrer" class="portal-card">
          <strong>İngiliz Dili ve Edebiyatı</strong>
          <div class="description">Lisansüstü Eğitim Enstitüsü</div>
          <span class="portal-tag">Enstitü Portalı →</span>
        </a>
      </div>
      <p class="portal-note">Bağımsız bir eğitmen olarak çalışmaktayım. Yukarıdaki bağlantılar yalnızca bilgi amaçlıdır ve üniversitelerin resmi sitelerine yöneliktir.</p>
    </section>




    <!-- KAYNAKLAR MERKEZİ -->
    <section class="section" style="text-align: center; background: linear-gradient(135deg, rgba(245, 247, 250, 0.95) 0%, rgba(255, 255, 255, 0.95) 100%);">
      <h3 style="margin-top: 0;">📚 Kaynaklar Merkezi &amp; İnteraktif Testler</h3>
      <p style="color: var(--muted); margin-bottom: 1.5rem;">Korpus veri tabanları, collocation sözlükleri, seviyeli bağlaç ve çeviri testleri ile doğrudan yüz yüze / online iletişim formu.</p>
      <a href="/kaynaklar/" class="btn btn-outline">
        Kaynaklara &amp; Testlere Git →
      </a>
    </section>

  </div>

  <!-- FOOTER -->
  <footer id="iletisim">
    <div class="footer-container">
      <div class="footer-section">
        <h4>Yüz Yüze &amp; Online İletişim</h4>
        <div class="footer-contact">
          <strong>E-posta:</strong>
          <a href="mailto:enveradali195@gmail.com">enveradali195@gmail.com</a>
          <br><br>
          <strong>İletişim Formu:</strong>
          <a href="/kaynaklar/#name">Yüz Yüze &amp; Online İletişim Formu →</a>
          <br><br>
          <strong>Profesyonel Ağ:</strong>
          <a href="https://www.linkedin.com/in/enver-adalı/" target="_blank" rel="noopener noreferrer">LinkedIn Profili</a>
        </div>
      </div>

      <div class="footer-section">
        <h4>Sayfalar</h4>
        <ul>
          <li><a href="/">Ana Sayfa</a></li>
          <li><a href="/edebiyat/">Edebî Seçki</a></li>
          <li><a href="/kaynaklar/">Kaynaklar &amp; İletişim Formu</a></li>
          <li><a href="/podcast.html">Podcast</a></li>
          <li><a href="/login.html">Öğrenci Girişi</a></li>
        </ul>
      </div>

      <div class="footer-section">
        <h4>Çalışma &amp; Uzmanlık Alanları</h4>
        <ul>
          <li><a href="#ceviribilim-perspektif">Çeviribilim &amp; Çeviri Etiği</a></li>
          <li><a href="#ai-hatalari">Yapay Zekâ Çeviri Hataları</a></li>
          <li><a href="#ceviribilim-atolye">Subtitle Edit Uygulamalı Sunumu</a></li>
          <li><a href="#ceviribilim-atolye">SDL Trados Studio Atölyesi</a></li>
          <li><a href="#dersler">Yüz Yüze &amp; Online İngilizce Özel Ders</a></li>
        </ul>
      </div>
    </div>

    <div class="footer-divider">
      <p>© 2026 Enver Adalı. Tüm hakları saklıdır.</p>
      <p style="margin-top: 0.4rem;">Çeviribilim • Mütercim Tercümanlık • İngiliz Dili Eğitimi</p>
    </div>
  </footer>

  <!-- MOBİL MENÜ TETİKLEYİCİ -->
  <script>
    document.addEventListener('DOMContentLoaded', function () {
      var hamburger = document.getElementById('menu-toggle');
      var navMenu = document.getElementById('site-menu');

      function setMenu(open) {
        navMenu.classList.toggle('active', open);
        hamburger.setAttribute('aria-expanded', String(open));
      }

      if (hamburger && navMenu) {
        hamburger.addEventListener('click', function (e) {
          e.stopPropagation();
          setMenu(!navMenu.classList.contains('active'));
        });

        document.querySelectorAll('.nav-menu a').forEach(function (link) {
          link.addEventListener('click', function () { setMenu(false); });
        });

        document.addEventListener('click', function (e) {
          if (!navMenu.contains(e.target) && !hamburger.contains(e.target)) {
            setMenu(false);
          }
        });

        document.addEventListener('keydown', function (e) {
          if (e.key === 'Escape') {
            setMenu(false);
            hamburger.focus();
          }
        });
      }
    });
  </script>

  <!-- ARKA PLAN YAPISAL VERİ SCHEMA.ORG (JSON-LD) -->
  <script type="application/ld+json">
  {
    "@context": "https://schema.org",
    "@graph": [
      {
        "@type": ["Person", "LocalBusiness"],
        "@id": "https://adalienver.site/#person",
        "name": "Enver Adalı",
        "url": "https://adalienver.site/",
        "email": "enveradali195@gmail.com",
        "jobTitle": "Çeviribilimci, Mütercim Tercüman & İngilizce Eğitmeni",
        "description": "Silivri'de yüz yüze ve online İngilizce özel ders. Çeviribilim, çeviri etiği, Subtitle Edit ve SDL Trados Studio sunumları.",
        "knowsAbout": ["Çeviribilim", "Mütercim Tercümanlık", "Çeviri Etiği", "Subtitle Edit", "SDL Trados Studio", "İngiliz Dili Eğitimi"],
        "sameAs": ["https://www.linkedin.com/in/enver-adalı/"],
        "address": {
          "@type": "PostalAddress",
          "addressLocality": "Silivri",
          "addressRegion": "İstanbul",
          "addressCountry": "TR"
        },
        "areaServed": ["Silivri", "İstanbul"],
        "serviceArea": {
          "@type": "GeoCircle",
          "geoMidpoint": {
            "@type": "GeoCoordinates",
            "latitude": 41.073,
            "longitude": 28.227
          },
          "geoRadius": "25000"
        }
      },
      {
        "@type": "ItemList",
        "name": "Sunum, Atölye ve Eğitim Alanları",
        "itemListElement": [
          {
            "@type": "Course",
            "position": 1,
            "name": "Silivri İngilizce Özel Ders",
            "description": "YDS, YÖKDİL, TOEFL, LGS ve konuşma pratiğine yönelik yüz yüze ve online İngilizce dersi.",
            "provider": { "@id": "https://adalienver.site/#person" }
          }
        ]
      }
    ]
  }
  </script>

</body>
</html>
