# QuickCalc
<!DOCTYPE html>
<html lang="de">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, user-scalable=no">
<title>QuickCalc – iPad Mini-App</title>
<link rel="apple-touch-icon" href="data:image/svg+xml;utf8,
<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 120 120'>
  <rect width='120' height='120' rx='24' fill='%23007aff'/>
  <text x='50%' y='54%' dominant-baseline='middle' text-anchor='middle'
        font-size='64' font-family='-apple-system,BlinkMacSystemFont,Segoe UI,Roboto,Helvetica,Arial,sans-serif'
        fill='white'>%</text>
</svg>">
<style>
  :root {
    --bg: #0b1116;
    --card: #111923;
    --text: #e6edf3;
    --muted: #9fb2c7;
    --accent: #2f81f7;
    --border: #203042;
  }
  @media (prefers-color-scheme: light) {
    :root { --bg:#f7f9fc; --card:#ffffff; --text:#0b1116; --muted:#4b647a; --accent:#0a84ff; --border:#e6eef7; }
  }
  * { box-sizing:border-box; }
  html,body{ margin:0; height:100%; background:var(--bg); color:var(--text); font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif; }
  header{ position:sticky; top:0; background:var(--bg); padding:16px 16px 8px; z-index:10; border-bottom:1px solid var(--border); }
  h1{ margin:0; font-size:22px; letter-spacing:.2px; }
  main{ padding:16px; display:grid; gap:16px; grid-template-columns:1fr; max-width:900px; margin:0 auto; }
  .card{ background:var(--card); border:1px solid var(--border); border-radius:14px; padding:16px; box-shadow: 0 6px 24px rgba(0,0,0,.08); }
  .card h2{ margin:0 0 10px; font-size:18px; }
  label{ display:block; font-size:13px; color:var(--muted); margin:12px 0 6px; }
  input{ width:100%; font-size:16px; padding:12px 14px; border-radius:12px; border:1px solid var(--border); background:transparent; color:var(--text); outline:none; }
  input:focus{ border-color:var(--accent); box-shadow:0 0 0 3px color-mix(in oklab, var(--accent) 25%, transparent); }
  .row{ display:grid; grid-template-columns:1fr 1fr; gap:12px; }
  button{ width:100%; padding:12px 14px; margin-top:14px; border-radius:12px; border:1px solid var(--accent); background:var(--accent); color:white; font-weight:600; font-size:16px; }
  button.ghost{ background:transparent; color:var(--accent); }
  .out{ margin-top:12px; font-size:16px; font-weight:600; }
  footer{ padding:24px; text-align:center; color:var(--muted); font-size:12px; }
  .tiny{ font-size:12px; color:var(--muted); }
</style>
</head>
<body>
<header>
  <h1>QuickCalc – Mini-App</h1>
  <div class="tiny">Funktioniert offline im Safari-Tab. Zum Homescreen hinzufügen: <em>Teilen → Zum Home-Bildschirm</em>.</div>
</header>
<main>
  <section class="card" id="pct">
    <h2>1) Prozentänderung</h2>
    <div class="row">
      <div>
        <label>Anfangswert</label>
        <input type="number" id="p_start" inputmode="decimal" placeholder="z.B. 100">
      </div>
      <div>
        <label>Endwert</label>
        <input type="number" id="p_end" inputmode="decimal" placeholder="z.B. 112">
      </div>
    </div>
    <button onclick="pctChange()">Berechnen</button>
    <div class="out" id="p_out"></div>
  </section>

  <section class="card" id="cagr">
    <h2>2) Annualisierte Rate (CAGR)</h2>
    <div class="row">
      <div>
        <label>Anfangswert</label>
        <input type="number" id="c_start" inputmode="decimal" placeholder="z.B. 100">
      </div>
      <div>
        <label>Endwert</label>
        <input type="number" id="c_end" inputmode="decimal" placeholder="z.B. 125">
      </div>
    </div>
    <label>Dauer in Jahren</label>
    <input type="number" id="c_years" inputmode="decimal" placeholder="z.B. 2.5">
    <button onclick="cagr()">Berechnen</button>
    <div class="out" id="c_out"></div>
    <div class="tiny">Formel: (Ende/Start)<sup>1/n</sup> − 1</div>
  </section>

  <section class="card" id="r72">
    <h2>3) Verdopplungszeit (Regel von 72)</h2>
    <label>Rendite / Zins (% p.a.)</label>
    <input type="number" id="r_rate" inputmode="decimal" placeholder="z.B. 5">
    <button onclick="rule72()">Berechnen</button>
    <div class="out" id="r_out"></div>
    <div class="tiny">Faustregel: 72 ÷ Rate ≈ Jahre bis zur Verdopplung</div>
  </section>
</main>

<footer>© 2025 – Lokale Einzelseite. Keine Datenübertragung.</footer>

<script>
  function fmtPct(x){ return (x*100).toFixed(2).replace('.', ',') + ' %'; }
  function fmtYears(x){ return Number(x).toFixed(2).replace('.', ',') + ' Jahre'; }

  function pctChange(){
    const s = parseFloat(document.getElementById('p_start').value);
    const e = parseFloat(document.getElementById('p_end').value);
    const out = document.getElementById('p_out');
    if(isFinite(s) && isFinite(e) && s !== 0){
      const r = (e - s) / s;
      const sign = r >= 0 ? 'Zunahme' : 'Abnahme';
      out.textContent = sign + ': ' + fmtPct(r);
    } else {
      out.textContent = 'Bitte gültige Zahlen eingeben (Start ≠ 0).';
    }
  }

  function cagr(){
    const s = parseFloat(document.getElementById('c_start').value);
    const e = parseFloat(document.getElementById('c_end').value);
    const n = parseFloat(document.getElementById('c_years').value);
    const out = document.getElementById('c_out');
    if(isFinite(s) && isFinite(e) && isFinite(n) && s>0 && e>0 && n>0){
      const r = Math.pow(e/s, 1/n) - 1;
      out.textContent = 'CAGR: ' + fmtPct(r);
    } else {
      out.textContent = 'Bitte positive Zahlen eingeben.';
    }
  }

  function rule72(){
    const r = parseFloat(document.getElementById('r_rate').value);
    const out = document.getElementById('r_out');
    if(isFinite(r) && r>0){
      out.textContent = '≈ ' + fmtYears(72 / r);
    } else {
      out.textContent = 'Bitte eine positive Rate eingeben.';
    }
  }
</script>
</body>
</html>
