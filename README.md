<!doctype html>
<html lang="el">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>SKR MARMARA - Ισολογισμός 2025</title>
  <style>
    :root{--bg:#f7f7f9;--card:#fff;--accent:#0f62fe;--muted:#6b7280}
    *{box-sizing:border-box}
    body{font-family:Inter, system-ui, -apple-system, 'Segoe UI', Roboto, 'Helvetica Neue', Arial; margin:0; background:var(--bg); color:#111}
    header{background:linear-gradient(90deg,rgba(15,98,254,0.08),transparent);padding:28px 20px}
    .container{max-width:920px;margin:20px auto;padding:0 16px}
    .brand{display:flex;align-items:center;gap:14px}
    .logo{width:56px;height:56px;border-radius:8px;background:linear-gradient(135deg,var(--accent),#7c3aed);display:flex;align-items:center;justify-content:center;color:white;font-weight:700}
    h1{margin:0;font-size:20px}
    p.muted{color:var(--muted);margin:6px 0 0}
    .card{background:var(--card);padding:18px;border-radius:12px;box-shadow:0 6px 20px rgba(16,24,40,0.04);margin-top:16px}
    dl{display:grid;grid-template-columns:120px 1fr;gap:8px 16px;margin:0}
    dt{font-weight:600;color:var(--muted)}
    dd{margin:0}
    .files{display:grid;gap:10px;margin-top:12px}
    .file{display:flex;align-items:center;justify-content:space-between;padding:12px;border-radius:10px;background:#fbfbfd;border:1px solid #eef2ff}
    .file a{text-decoration:none;color:var(--accent);font-weight:600}
    footer{margin:30px 0 60px;text-align:center;color:var(--muted);font-size:14px}
    @media (max-width:560px){dl{grid-template-columns:1fr} .brand{gap:10px}}
  </style>
</head>
<body>
  <header>
    <div class="container">
      <div class="brand">
        <div class="logo">SM</div>
        <div>
          <h1>SKR MARMARA — Εμπόριο Μαρμάρων</h1>
          <p class="muted">Εταιρική σελίδα — Ισολογισμός 2025</p>
        </div>
      </div>
    </div>
  </header>

  <main class="container">
    <section class="card">
      <h2 style="margin:0 0 10px">Στοιχεία Εταιρείας</h2>
      <dl>
        <dt>Έδρα</dt>
        <dd>Στραΐτσα 2, Τ.Κ. 57001 — Θέρμη</dd>

        <dt>Τηλ.</dt>
        <dd>694 823 8886</dd>

        <dt>ΑΦΜ</dt>
        <dd>803067908</dd>

        <dt>Δ.Ο.Υ.</dt>
        <dd>Ζ’ Θεσσαλονίκης</dd>

        <dt>Αρ. ΓΕΜΗ</dt>
        <dd>188610004000</dd>
      </dl>
    </section>

    <section class="card" style="margin-top:18px">
      <h2 style="margin:0 0 10px">Ισολογισμός 2025</h2>
      <p class="muted" style="margin-bottom:8px">Κάντε κλικ για να ανοίξετε ή να κατεβάσετε το PDF.</p>

      <div class="files">
        <div class="file">
          <span>Ισολογισμός 2025</span>
          <a href="pdfs/isologismos_2025.pdf" target="_blank" rel="noopener">Άνοιγμα</a>
        </div>
      </div>
    </section>

    <section class="card" style="margin-top:18px">
      <h2 style="margin:0 0 10px">Οδηγίες Ανέβασμα στο GitHub Pages</h2>
      <ol style="margin:0 0 0 18px;padding:0;color:var(--muted)">
        <li>Δημιούργησε λογαριασμό στο <strong>github.com</strong> (αν δεν έχεις).</li>
        <li>Δημιούργησε νέο repository με όνομα <code>username.github.io</code> (όπου username είναι το GitHub username σου).</li>
        <li>Ανέβασε αυτό το αρχείο ως <code>index.html</code> και δημιούργησε φάκελο <code>pdfs/</code> όπου θα βάλεις το αρχείο PDF.</li>
        <li>Η σελίδα θα είναι διαθέσιμη στο <code>https://username.github.io</code>.</li>
      </ol>
      <p style="margin-top:8px;color:var(--muted)">Εναλλακτικά, μπορείς να χρησιμοποιήσεις Google Sites αν προτιμάς πιο απλό περιβάλλον (χωρίς Git).</p>
    </section>

    <footer>
      &copy; SKR MARMARA — Εμπόριο Μαρμάρων
    </footer>
  </main>
</body>
</html>
