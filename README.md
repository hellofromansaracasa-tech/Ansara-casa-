<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Ansara Casa — Home • Heart • Harmony</title>
  <meta name="description" content="Ansara Casa — luxury homewear made affordable. Bamboo-poly co-ords, lounge sets & pre-booking." />
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@600;700&family=Inter:wght@300;400;600&display=swap" rel="stylesheet">
  <style>
    /* Brand colors */
    :root{
      --pastel-green:#A8D5BA;
      --offwhite:#F7F7F5;
      --beige:#DCC7AA;
      --charcoal:#2B2B2B;
      --muted:#6B8A78;
      --card:#EEF6EE;
      --line:#E6EAE6;
    }
    *{box-sizing:border-box}
    body{margin:0;font-family:Inter,system-ui,-apple-system,Segoe UI,Roboto,'Helvetica Neue',Arial; color:var(--charcoal); background:var(--offwhite); -webkit-font-smoothing:antialiased}
    a{color:inherit;text-decoration:none}
    .container{width:min(1100px,94%);margin:0 auto}
    header{background:linear-gradient(180deg,rgba(168,213,186,0.12),transparent);border-bottom:1px solid var(--line);backdrop-filter:blur(4px)}
    .nav{display:flex;align-items:center;justify-content:space-between;padding:18px 0}
    .brand{display:flex;align-items:center;gap:14px}
    .logo-badge{width:54px;height:54px;border-radius:12px;background:var(--pastel-green);display:grid;place-items:center;color:var(--charcoal);font-weight:700;font-family:'Playfair Display',serif}
    .brand-title{line-height:1}
    .brand-title h1{margin:0;font-family:'Playfair Display',serif;font-size:20px;letter-spacing:.08em;color:var(--charcoal)}
    .brand-title p{margin:0;font-size:12px;color:var(--muted)}
    nav.links{display:flex;gap:18px;align-items:center}
    nav.links a{font-weight:600;color:var(--charcoal);opacity:.85}
    .cta{background:var(--pastel-green);color:#fff;padding:8px 14px;border-radius:12px;font-weight:600}
    /* HERO */
    .hero{display:grid;grid-template-columns:1fr 420px;gap:34px;align-items:center;padding:44px 0}
    .hero h2{font-family:'Playfair Display',serif;font-size:40px;margin:0;color:var(--charcoal);line-height:1.02}
    .hero p.lead{margin-top:14px;color:#415a4d;font-size:17px}
    .pill-row{display:flex;gap:10px;margin-top:16px;flex-wrap:wrap}
    .pill{background:#fff;border:1px solid var(--line;padding:6px 10px;border-radius:999px;font-size:13px;color:var(--muted)}
    .hero-illustration{background:linear-gradient(180deg, #ffffff 0%, var(--card) 100%);border-radius:16px;padding