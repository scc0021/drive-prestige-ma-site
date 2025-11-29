# drive-prestige-ma-site
Landing page for Drive Prestige MA Auto Services
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>Drive Prestige MA</title>
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <style>
    body {
      margin: 0;
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      background: #050608;
      color: #f5f5f5;
    }
    header {
      padding: 16px 32px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      border-bottom: 1px solid #2a2d33;
      background: #050608ee;
      backdrop-filter: blur(10px);
      position: sticky;
      top: 0;
      z-index: 10;
    }
    .logo {
      font-weight: 700;
      letter-spacing: 0.12em;
      text-transform: uppercase;
      font-size: 14px;
    }
    .logo span {
      color: #e11b22; /* MA red accent */
    }
    main {
      max-width: 1000px;
      margin: 0 auto;
      padding: 32px 16px 64px;
    }
    .hero {
      display: grid;
      gap: 24px;
      grid-template-columns: minmax(0, 3fr);
    }
    .hero h1 {
      font-size: 32px;
      margin: 0 0 12px;
    }
    .hero p {
      margin: 0 0 8px;
      color: #c7c9ce;
    }
    .tag {
      display: inline-block;
      padding: 4px 10px;
      border-radius: 999px;
      border: 1px solid #2a2d33;
      font-size: 11px;
      letter-spacing: 0.08em;
      text-transform: uppercase;
      color: #9ca3af;
      margin-bottom: 10px;
    }
    .hero-actions {
      margin-top: 16px;
      display: flex;
      flex-wrap: wrap;
      gap: 12px;
    }
    .btn {
      border-radius: 999px;
      padding: 10px 18px;
      font-size: 14px;
      border: 1px solid transparent;
      cursor: pointer;
      text-decoration: none;
    }
    .btn-primary {
      background: #e11b22;
      color: white;
      border-color: #e11b22;
    }
    .btn-ghost {
      background: transparent;
      color: #e5e7eb;
      border-color: #374151;
    }
    .section {
      margin-top: 40px;
      padding-top: 24px;
      border-top: 1px solid #111827;
    }
    .section h2 {
      font-size: 20px;
      margin-bottom: 12px;
    }
    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(230px, 1fr));
      gap: 16px;
    }
    .card {
      border-radius: 16px;
      border: 1px solid #111827;
      padding: 16px 14px;
      background: #050608;
      box-shadow: 0 0 0 1px #050608;
    }
    .card h3 {
      margin: 0 0 6px;
      font-size: 15px;
    }
    .card p {
      margin: 0;
      font-size: 13px;
      color: #9ca3af;
    }
    .badge {
      display: inline-block;
      padding: 3px 8px;
      border-radius: 999px;
      border: 1px solid #1f2933;
      font-size: 11px;
      color: #9ca3af;
      margin-top: 8px;
    }
    .contact-list {
      list-style: none;
      padding: 0;
      margin: 0;
      font-size: 14px;
    }
    .contact-list li {
      margin-bottom: 6px;
      color: #d1d5db;
    }
    .contact-list span.label {
      display: inline-block;
      width: 80px;
      color: #9ca3af;
      font-size: 13px;
    }
    footer {
      text-align: center;
      padding: 16px;
      font-size: 12px;
      color: #6b7280;
      border-top: 1px solid #111827;
      background: #050608;
    }
    @media (min-width: 768px) {
      .hero {
        grid-template-columns: minmax(0, 3fr) minmax(0, 2fr);
        align-items: center;
      }
    }
  </style>
</head>
<body>
  <header>
    <div class="logo">Drive Prestige <span>MA</span></div>
    <nav style="font-size: 13px; color:#9ca3af;">
      Automotive diagnostics • Buying advice • Inspections
    </nav>
  </header>

  <main>
    <section class="hero">
      <div>
        <div class="tag">Massachusetts • Mobile & Remote</div>
        <h1>Precision diagnostics, honest advice, better cars.</h1>
        <p>Independent Audi technician based in Central MA, offering pre-purchase inspections, scan reports, and consultation so you don’t get stuck with someone else’s problem.</p>
        <p>Perfect for auction cars, private sales, and anyone who wants a straight answer before they buy.</p>
        <div class="hero-actions">
          <a class="btn btn-primary" href="mailto:your@email.com?subject=Drive%20Prestige%20MA%20Booking">
            Book an inspection
          </a>
          <a class="btn btn-ghost" href="#services">
            View services
          </a>
        </div>
      </div>
      <div>
        <div class="card">
          <h3>Quick Snapshot</h3>
          <p>• Certified Audi technician<br>
             • Advanced diagnostics & OBD scanning<br>
             • Pre-purchase and auction support<br>
             • Honest, no-BS recommendations</p>
          <span class="badge">Serving Central MA</span>
        </div>
      </div>
    </section>

    <section id="services" class="section">
      <h2>Services</h2>
      <div class="grid">
        <div class="card">
          <h3>Pre-Purchase Inspections</h3>
          <p>On-site or seller-location inspections with full scan, visual inspection, and an honest breakdown of risks, needed repairs, and fair value.</p>
          <span class="badge">Great for private sales & Facebook Marketplace</span>
        </div>
        <div class="card">
          <h3>Auction & Wholesale Scans</h3>
          <p>Fast, targeted scans of key modules, fuel trims, and common failures so you don’t overpay for problem cars at auction.</p>
          <span class="badge">Built for flippers & dealers</span>
        </div>
        <div class="card">
          <h3>Diagnostics & Second Opinions</h3>
          <p>Already have codes or quotes? Get an experienced technician to review, explain, and help you decide what’s actually worth fixing.</p>
          <span class="badge">Remote report option available</span>
        </div>
        <div class="card">
          <h3>Consulting for Builds & Flips</h3>
          <p>Help choosing the right platform, understanding common issues, and planning a realistic budget for repairs or modifications.</p>
          <span class="badge">Audi, VW, Subaru focused</span>
        </div>
      </div>
    </section>

    <section class="section">
      <h2>How it works</h2>
      <div class="grid">
        <div class="card">
          <h3>1. Reach out</h3>
          <p>Send a quick message with the car’s year, make, model, mileage, and location. If you have a listing link, include it.</p>
        </div>
        <div class="card">
          <h3>2. Inspection / Scan</h3>
          <p>On-site visit or remote review of photos, videos, and scan data. You’ll get straight answers, not sales pressure.</p>
        </div>
        <div class="card">
          <h3>3. Clear report</h3>
          <p>You get a simple summary: what’s good, what’s bad, what’s coming, and whether the deal is worth it.</p>
        </div>
      </div>
    </section>

    <section class="section">
      <h2>Contact</h2>
      <ul class="contact-list">
        <li><span class="label">Email</span> <a href="mailto:your@email.com" style="color:#e5e7eb;">your@email.com</a></li>
        <li><span class="label">Location</span> Central Massachusetts (Leominster and surrounding)</li>
        <li><span class="label">Hours</span> By appointment only</li>
      </ul>
    </section>
  </main>

  <footer>
    © <span id="year"></span> Drive Prestige MA. All rights reserved.
  </footer>

  <script>
    document.getElementById('year').textContent = new Date().getFullYear();
  </script>
</body>
</html>
