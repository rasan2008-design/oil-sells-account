<!DOCTYPE html>
<html lang="ta">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>மலர் மேக்கப் சென்டர் | Malar Makeup Center</title>
  <link rel="preconnect" href="https://googleapis.com">
  <link rel="preconnect" href="https://gstatic.com" crossorigin>
  <link href="https://googleapis.com" rel="stylesheet">
  <style>
    :root {
      --bg: #fffaf7;
      --surface: #ffffff;
      --accent: #b85d6f;
      --accent-dark: #934354;
      --soft: #f7e6ea;
      --text: #2c2123;
      --muted: #6c595d;
      --border: #ecd9dd;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: 'Noto Sans Tamil', 'Poppins', sans-serif;
      background-color: var(--bg);
      color: var(--text);
      line-height: 1.6;
    }

    header {
      position: sticky;
      top: 0;
      z-index: 100;
      background: rgba(255, 250, 247, 0.95);
      backdrop-filter: blur(8px);
      border-bottom: 1px solid var(--border);
    }

    .nav-wrap {
      max-width: 1100px;
      margin: 0 auto;
      padding: 14px 20px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 16px;
      flex-wrap: wrap;
    }

    .brand {
      font-family: 'Playfair Display', 'Noto Sans Tamil', serif;
      font-size: 1.35rem;
      font-weight: 700;
      color: var(--accent-dark);
      text-decoration: none;
    }

    nav {
      display: flex;
      align-items: center;
      gap: 18px;
      flex-wrap: wrap;
    }

    nav a {
      text-decoration: none;
      color: var(--text);
      font-size: 0.95rem;
      font-weight: 500;
    }

    nav a:hover {
      color: var(--accent);
    }

    .lang-btn {
      background: var(--soft);
      color: var(--accent-dark);
      border: 1px solid var(--border);
      padding: 6px 14px;
      border-radius: 999px;
      cursor: pointer;
      font-weight: 600;
      font-size: 0.85rem;
    }

    .hero {
      max-width: 1100px;
      margin: 0 auto;
      padding: 64px 20px 56px;
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(290px, 1fr));
      gap: 36px;
      align-items: center;
    }

    .hero h1 {
      font-size: clamp(1.9rem, 3.6vw, 2.8rem);
      line-height: 1.25;
      margin-bottom: 16px;
      color: var(--text);
    }

    .hero p {
      color: var(--muted);
      margin-bottom: 24px;
      font-size: 1.02rem;
    }

    .btn-primary {
      display: inline-block;
      background: var(--accent);
      color: #ffffff;
      text-decoration: none;
      border: none;
      padding: 12px 26px;
      border-radius: 999px;
      font-weight: 600;
      font-size: 0.96rem;
      cursor: pointer;
    }

    .btn-primary:hover {
      background: var(--accent-dark);
    }

    .hero-card {
      background: linear-gradient(145deg, #f9e3e8, #f3d0c4);
      border-radius: 24px;
      padding: 36px 28px;
      border: 1px solid var(--border);
      box-shadow: 0 14px 30px rgba(147, 67, 84, 0.1);
    }

    .hero-card h2 {
      font-size: 1.25rem;
      margin-bottom: 12px;
      color: var(--accent-dark);
    }

    .hero-list {
      list-style: none;
      display: grid;
      gap: 10px;
      font-size: 0.95rem;
    }

    section {
      max-width: 1100px;
      margin: 0 auto;
      padding: 48px 20px;
    }

    .section-title {
      font-size: 1.65rem;
      margin-bottom: 8px;
      text-align: center;
    }

    .section-sub {
      text-align: center;
      color: var(--muted);
      margin-bottom: 30px;
      font-size: 0.96rem;
    }

    .grid-3 {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 20px;
    }

    .card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 18px;
      padding: 24px;
      box-shadow: 0 6px 18px rgba(44, 33, 35, 0.04);
    }

    .card h3 {
      font-size: 1.15rem;
      margin-bottom: 8px;
      color: var(--accent-dark);
    }

    .card p {
      color: var(--muted);
      font-size: 0.94rem;
      margin-bottom: 14px;
    }

    .price {
      font-weight: 700;
      font-size: 1.05rem;
      color: var(--text);
    }

    .gallery-tile {
      height: 180px;
      border-radius: 16px;
      padding: 20px;
      display: flex;
      align-items: flex-end;
      font-weight: 600;
      color: #2c2123;
      border: 1px solid var(--border);
    }

    .tile-1 { background: linear-gradient(160deg, #fce8ec, #e8b8c2); }
    .tile-2 { background: linear-gradient(160deg, #faefe4, #e7c6aa); }
    .tile-3 { background: linear-gradient(160deg, #f6e7f2, #d8b5d0); }

    .booking-box {
      max-width: 660px;
      margin: 0 auto;
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 20px;
      padding: 28px;
      box-shadow: 0 8px 24px rgba(44, 33, 35, 0.05);
    }

    .form-grid {
      display: grid;
      gap: 14px;
    }

    label {
      display: block;
      font-size: 0.9rem;
      font-weight: 600;
      margin-bottom: 5px;
    }

    input, select, textarea {
      width: 100%;
      padding: 11px 12px;
      border: 1px solid var(--border);
      border-radius: 10px;
      font-family: inherit;
      font-size: 0.95rem;
      background: #fffdfb;
    }

    #status-msg {
      margin-top: 14px;
      font-weight: 600;
      color: #216e4e;
      display: none;
    }

    footer {
      border-top: 1px solid var(--border);
      padding: 28px 20px;
      text-align: center;
      color: var(--muted);
      font-size: 0.9rem;
      margin-top: 24px;
    }
  </style>
</head>
<body>
  <header>
    <div class="nav-wrap">
      <a href="#" class="brand" data-ta="மலர் மேக்கப் சென்டர்" data-en="Malar Makeup Center">மலர் மேக்கப் சென்டர்</a>
      <nav>
        <a href="#services" data-ta="சேவைகள்" data-en="Services">சேவைகள்</a>
        <a href="#gallery" data-ta="தோற்றங்கள்" data-en="Looks">தோற்றங்கள்</a>
        <a href="#booking" data-ta="முன்பதிவு" data-en="Book Now">முன்பதிவு</a>
        <button type="button" class="lang-btn" id="langToggle">English</button>
      </nav>
    </div>
  </header>

  <main>
    <div class="hero">
      <div>
        <h1 data-ta="உங்கள் விசேஷ நாளை மேலும் அழகாக்கும் தொழில்முறை மேக்கப்" data-en="Timeless Makeup Artistry for Every Special Occasion">
          உங்கள் விசேஷ நாளை மேலும் அழகாக்கும் தொழில்முறை மேக்கப்
        </h1>
        <p data-ta="மணமகள் அலங்காரம், சாஃப்ட் கிளாம், புடவை கட்டுதல் மற்றும் தனிப்பட்ட மேக்கப் பயிற்சி வகுப்புகள் ஒரே இடத்தில்." data-en="Bridal makeup, soft glam party looks, saree draping, and hands-on beauty classes in one studio.">
          மணமகள் அலங்காரம், சாஃப்ட் கிளாம், புடவை கட்டுதல் மற்றும் தனிப்பட்ட மேக்கப் பயிற்சி வகுப்புகள் ஒரே இடத்தில்.
        </p>
        <a href="#booking" class="btn-primary" data-ta="தேதியை முன்பதிவு செய்க" data-en="Reserve Your Date">தேதியை முன்பதிவு செய்க</a>
      </div>

      <div class="hero-card">
        <h2 data-ta="ஏன் எங்களைத் தேர்ந்தெடுக்க வேண்டும்?" data-en="Why Clients Choose Us">ஏன் எங்களைத் தேர்ந்தெடுக்க வேண்டும்?</h2>
        <ul class="hero-list">
          <li data-ta="• சரும நிறத்திற்கு ஏற்ற HD மற்றும் நீண்ட நேரம் நீடிக்கும் மேக்கப்" data-en="• Skin-matched HD and long-wear humidity-ready finishes">• சரும நிறத்திற்கு ஏற்ற HD மற்றும் நீண்ட நேரம் நீடிக்கும் மேக்கப்</li>
          <li data-ta="• தரமான, சுத்தமான பிராண்ட் அழகுசாதனப் பொருட்கள்" data-en="• Sanitized brushes and trusted international cosmetics">• தரமான, சுத்தமான பிராண்ட் அழகுசாதனப் பொருட்கள்</li>
          <li data-ta="• ஸ்டுடியோ மற்றும் உங்கள் இடத்திற்கே வந்து அலங்கரிக்கும் வசதி" data-en="• In-studio appointments and on-location bridal service">• ஸ்டுடியோ மற்றும் உங்கள் இடத்திற்கே வந்து அலங்கரிக்கும் வசதி</li>
        </ul>
      </div>
    </div>

    <section id="services">
      <h2 class="section-title" data-ta="எங்கள் சேவைகள்" data-en="Our Services">எங்கள் சேவைகள்</h2>
      <p class="section-sub" data-ta="உங்கள் தேவைக்கேற்ற தொகுப்பைத் தேர்ந்தெடுக்கவும்" data-en="Flexible packages tailored to your event">உங்கள் தேவைக்கேற்ற தொகுப்பைத் தேர்ந்தெடுக்கவும்</p>
      <div class="grid-3">
        <article class="card">
          <h3 data-ta="மணமகள் அலங்காரம்" data-en="Bridal Makeup">மணமகள் அலங்காரம்</h3>
          <p data-ta="HD மேக்கப், சிகை அலங்காரம், பூ வைத்தல் மற்றும் புடவை கட்டுதல் அடங்கும்." data-en="Includes HD bridal makeup, hairstyling, floral setting, and saree draping.">
            HD மேக்கப், சிகை அலங்காரம், பூ வைத்தல் மற்றும் புடவை கட்டுதல் அடங்கும்.
          </p>
          <div class="price">LKR 35,000+</div>
        </article>

        <article class="card">
          <h3 data-ta="பார்ட்டி & சாஃப்ட் கிளாம்" data-en="Party & Soft Glam">பார்ட்டி & சாஃப்ட் கிளாம்</h3>
          <p data-ta="வரவேற்பு, நிச்சயதார்த்தம் மற்றும் குடும்ப விழாக்களுக்கான இயற்கையான தோற்றம்." data-en="Natural, camera-ready glam for engagements, receptions, and family events.">
            வரவேற்பு, நிச்சயதார்த்தம் மற்றும் குடும்ப விழாக்களுக்கான இயற்கையான தோற்றம்.
          </p>
          <div class="price">LKR 12,000+</div>
        </article>

        <article class="card">
          <h3 data-ta="மேக்கப் பயிற்சி வகுப்பு" data-en="Self & Pro Makeup Class">மேக்கப் பயிற்சி வகுப்பு</h3>
          <p data-ta="சருமப் பராமரிப்பு, ஃபவுண்டேஷன் தேர்வு மற்றும் கண் அலங்காரத்திற்கான நேரடிப் பயிற்சி." data-en="Practical guidance on skin prep, shade matching, and eye makeup techniques.">
            சருமப் பராமரிப்பு, ஃபவுண்டேஷன் தேர்வு மற்றும் கண் அலங்காரத்திற்கான நேரடிப் பயிற்சி.
          </p>
          <div class="price">LKR 18,000+</div>
        </article>
      </div>
    </section>

    <section id="gallery">
      <h2 class="section-title" data-ta="பிரபல தோற்றங்கள்" data-en="Signature Looks">பிரபல தோற்றங்கள்</h2>
