<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>LoopMotion – Play more, own less</title>
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <meta
    name="description"
    content="LoopMotion – circular subscription for sports gear. Explore Solo, Family and Premium plans."
  />

  <!-- Optional Google Font -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link
    href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap"
    rel="stylesheet"
  >

  <style>
    :root {
      --bg: #050608;
      --bg-soft: #11131a;
      --card: #ffffff;
      --card-soft: #1a1d26;
      --accent: #f6c844;
      --text-main: #f5f5f7;
      --text-muted: #c3c6d2;
      --border-subtle: rgba(255, 255, 255, 0.06);
      --shadow-soft: 0 18px 40px rgba(0, 0, 0, 0.55);
      --radius-lg: 18px;
      --transition-fast: 0.2s ease-out;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: "Poppins", system-ui, -apple-system, BlinkMacSystemFont,
        "Segoe UI", sans-serif;
      background: radial-gradient(circle at top, #161827 0, var(--bg) 45%);
      color: var(--text-main);
      line-height: 1.5;
      -webkit-font-smoothing: antialiased;
    }

    a {
      color: inherit;
      text-decoration: none;
    }

    img {
      max-width: 100%;
      display: block;
    }

    /* Layout */

    .page {
      max-width: 1120px;
      margin: 0 auto;
      padding: 24px 16px 80px;
    }

    header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 8px 0 16px;
    }

    .logo {
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .logo-icon {
      width: 36px;
      height: 36px;
      border-radius: 999px;
      background: radial-gradient(circle at 30% 30%, #ffffff 0, #fffbdd 25%, #f3b814 80%);
      display: flex;
      align-items: center;
      justify-content: center;
      color: #000;
      font-weight: 700;
      font-size: 18px;
      box-shadow: 0 10px 30px rgba(0, 0, 0, 0.7);
    }

    .logo-text-main {
      font-weight: 600;
      letter-spacing: 0.05em;
      font-size: 18px;
    }

    .logo-text-main span {
      color: var(--accent);
    }

    nav {
      display: flex;
      align-items: center;
      gap: 24px;
      font-size: 14px;
    }

    nav a {
      color: var(--text-muted);
      position: relative;
      padding-bottom: 2px;
    }

    nav a::after {
      content: "";
      position: absolute;
      left: 0;
      bottom: 0;
      width: 0;
      height: 2px;
      background: var(--accent);
      transition: width var(--transition-fast);
    }

    nav a:hover::after {
      width: 100%;
    }

    .btn-nav {
      border-radius: 999px;
      padding: 8px 18px;
      background: var(--accent);
      color: #000;
      font-weight: 600;
      font-size: 13px;
      border: none;
      cursor: pointer;
      box-shadow: 0 10px 25px rgba(246, 200, 68, 0.4);
      transition: transform var(--transition-fast),
        box-shadow var(--transition-fast),
        filter var(--transition-fast);
    }

    .btn-nav:hover {
      transform: translateY(-1px);
      filter: brightness(1.05);
      box-shadow: 0 14px 32px rgba(246, 200, 68, 0.55);
    }

    /* Hero */

    .hero {
      display: grid;
      grid-template-columns: minmax(0, 3fr) minmax(0, 2.8fr);
      gap: 40px;
      align-items: center;
      margin-top: 32px;
      margin-bottom: 56px;
    }

    .hero-tagline {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      padding: 4px 10px 4px 4px;
      border-radius: 999px;
      background: rgba(255, 255, 255, 0.04);
      border: 1px solid rgba(255, 255, 255, 0.06);
      margin-bottom: 16px;
      font-size: 12px;
      color: var(--text-muted);
    }

    .hero-tagline span {
      border-radius: 999px;
      padding: 4px 9px;
      background: #151823;
      color: var(--accent);
      font-weight: 600;
      font-size: 11px;
      letter-spacing: 0.12em;
      text-transform: uppercase;
    }

    .hero h1 {
      font-size: clamp(32px, 4vw, 40px);
      margin-bottom: 12px;
    }

    .hero h1 span {
      color: var(--accent);
    }

    .hero p {
      color: var(--text-muted);
      font-size: 14px;
      margin-bottom: 24px;
      max-width: 480px;
    }

    .hero-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 12px;
      margin-bottom: 18px;
    }

    .btn-primary,
    .btn-ghost {
      border-radius: 999px;
      padding: 10px 20px;
      font-size: 14px;
      border: none;
      cursor: pointer;
      font-weight: 500;
      display: inline-flex;
      align-items: center;
      gap: 8px;
      transition: transform var(--transition-fast),
        box-shadow var(--transition-fast),
        background var(--transition-fast),
        color var(--transition-fast),
        border-color var(--transition-fast);
    }

    .btn-primary {
      background: var(--accent);
      color: #000;
      box-shadow: 0 12px 32px rgba(246, 200, 68, 0.5);
    }

    .btn-primary:hover {
      transform: translateY(-1px);
      box-shadow: 0 16px 42px rgba(246, 200, 68, 0.7);
    }

    .btn-ghost {
      background: transparent;
      border: 1px solid rgba(255, 255, 255, 0.3);
      color: var(--text-main);
    }

    .btn-ghost:hover {
      background: rgba(255, 255, 255, 0.04);
      border-color: var(--accent);
      color: var(--accent);
    }

    .hero-meta {
      display: flex;
      flex-wrap: wrap;
      gap: 16px;
      font-size: 11px;
      color: var(--text-muted);
    }

    .hero-meta span strong {
      color: var(--text-main);
    }

    /* Phone mockup */

    .phone-wrapper {
      display: flex;
      justify-content: center;
    }

    .phone {
      position: relative;
      width: 270px;
      max-width: 100%;
      border-radius: 36px;
      padding: 10px;
      background: linear-gradient(145deg, #1c1f2a, #050608);
      box-shadow: var(--shadow-soft);
    }

    .phone-inner {
      border-radius: 26px;
      overflow: hidden;
      background: radial-gradient(circle at top, #242839 0, #050608 55%);
      border: 1px solid rgba(255, 255, 255, 0.06);
      padding: 14px 14px 18px;
      position: relative;
    }

    .phone-status {
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 10px;
      color: var(--text-muted);
      margin-bottom: 10px;
    }

    .phone-pills {
      width: 84px;
      height: 16px;
      border-radius: 999px;
      background: rgba(0, 0, 0, 0.9);
      margin: 0 auto 10px auto;
    }

    .phone-title {
      font-size: 12px;
      color: var(--text-muted);
      text-transform: uppercase;
      letter-spacing: 0.14em;
      margin-bottom: 4px;
    }

    .phone-heading {
      font-size: 18px;
      margin-bottom: 14px;
    }

    .plan-badge {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      padding: 4px 8px;
      border-radius: 999px;
      background: rgba(246, 200, 68, 0.12);
      color: var(--accent);
      font-size: 10px;
      margin-bottom: 10px;
    }

    .plan-badge-dot {
      width: 8px;
      height: 8px;
      border-radius: 999px;
      background: var(--accent);
    }

    .plan-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 8px 10px;
      border-radius: 14px;
      background: rgba(255, 255, 255, 0.02);
      border: 1px solid rgba(255, 255, 255, 0.06);
      margin-bottom: 8px;
      font-size: 11px;
    }

    .plan-row strong {
      font-size: 12px;
    }

    .plan-row span {
      color: var(--text-muted);
    }

    .plan-tag {
      font-size: 10px;
      color: var(--accent);
    }

    .phone-bottom {
      margin-top: 10px;
      padding-top: 10px;
      border-top: 1px dashed rgba(255, 255, 255, 0.08);
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 10px;
      color: var(--text-muted);
    }

    .phone-bottom strong {
      color: var(--text-main);
    }

    /* Section generic */

    section {
      margin-bottom: 64px;
    }

    .section-heading {
      display: flex;
      align-items: baseline;
      justify-content: space-between;
      gap: 16px;
      margin-bottom: 24px;
    }

    .section-heading h2 {
      font-size: 22px;
    }

    .section-heading p {
      font-size: 13px;
      color: var(--text-muted);
      max-width: 420px;
    }

    /* Plans section */

    .plans-layout {
      display: grid;
      grid-template-columns: minmax(0, 2.2fr) minmax(0, 2.4fr);
      gap: 24px;
    }

    .plans-grid {
      display: grid;
      grid-template-columns: 1fr;
      gap: 14px;
    }

    .plan-card {
      background: var(--card-soft);
      border-radius: var(--radius-lg);
      padding: 14px 14px 12px;
      border: 1px solid var(--border-subtle);
      cursor: pointer;
      position: relative;
      overflow: hidden;
      transition: border-color var(--transition-fast),
        background var(--transition-fast),
        transform var(--transition-fast),
        box-shadow var(--transition-fast);
    }

    .plan-card::before {
      content: "";
      position: absolute;
      inset: 0;
      background: radial-gradient(
        circle at top right,
        rgba(246, 200, 68, 0.16),
        transparent 55%
      );
      opacity: 0;
      transition: opacity var(--transition-fast);
      pointer-events: none;
    }

    .plan-card.active {
      border-color: rgba(246, 200, 68, 0.9);
      transform: translateY(-2px);
      box-shadow: 0 14px 34px rgba(0, 0, 0, 0.6);
    }

    .plan-card.active::before {
      opacity: 1;
    }

    .plan-name-row {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 4px;
    }

    .plan-name-row h3 {
      font-size: 16px;
    }

    .plan-highlight {
      font-size: 10px;
      text-transform: uppercase;
      letter-spacing: 0.14em;
      color: var(--accent);
      padding: 3px 7px;
      border-radius: 999px;
      background: rgba(246, 200, 68, 0.12);
      border: 1px solid rgba(246, 200, 68, 0.5);
    }

    .plan-price {
      font-size: 13px;
      margin-bottom: 3px;
    }

    .plan-price span {
      color: var(--text-muted);
      font-size: 11px;
      margin-left: 4px;
    }

    .plan-short {
      color: var(--text-muted);
      font-size: 11px;
    }

    .plan-meta {
      display: flex;
      gap: 10px;
      margin-top: 6px;
      font-size: 10px;
      color: var(--text-muted);
      opacity: 0.9;
    }

    .plan-dot {
      width: 6px;
      height: 6px;
      border-radius: 999px;
      background: var(--accent);
      margin-right: 6px;
    }

    .plan-detail {
      background: rgba(8, 10, 16, 0.9);
      border-radius: var(--radius-lg);
      border: 1px solid rgba(255, 255, 255, 0.08);
      padding: 18px 18px 16px;
      box-shadow: var(--shadow-soft);
    }

    .plan-detail-label {
      font-size: 11px;
      color: var(--accent);
      text-transform: uppercase;
      letter-spacing: 0.18em;
      margin-bottom: 6px;
    }

    .plan-detail h3 {
      font-size: 18px;
      margin-bottom: 6px;
    }

    .plan-detail-subtitle {
      font-size: 13px;
      color: var(--text-muted);
      margin-bottom: 12px;
    }

    .plan-detail ul {
      list-style: none;
      margin-bottom: 12px;
      font-size: 12px;
    }

    .plan-detail li {
      margin-bottom: 6px;
      display: flex;
      align-items: flex-start;
      gap: 8px;
    }

    .plan-detail li::before {
      content: "•";
      color: var(--accent);
      font-size: 16px;
      line-height: 1;
    }

    .plan-detail-footer {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      font-size: 11px;
      color: var(--text-muted);
    }

    .pill-soft {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      padding: 4px 8px;
      border-radius: 999px;
      background: rgba(255, 255, 255, 0.03);
      border: 1px solid rgba(255, 255, 255, 0.08);
      font-size: 10px;
    }

    /* Info blocks (problem / env / etc.) */

    .info-grid {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 16px;
    }

    .info-card {
      background: rgba(18, 21, 30, 0.95);
      border-radius: var(--radius-lg);
      padding: 14px 14px 12px;
      border: 1px solid var(--border-subtle);
    }

    .info-card h3 {
      font-size: 13px;
      text-transform: uppercase;
      letter-spacing: 0.14em;
      color: #000;
      background: var(--accent);
      display: inline-block;
      padding: 4px 8px;
      border-radius: 999px;
      margin-bottom: 8px;
    }

    .info-card p,
    .info-card ul {
      font-size: 12px;
      color: var(--text-muted);
    }

    .info-card ul {
      list-style: disc;
      padding-left: 18px;
    }

    .info-card li {
      margin-bottom: 4px;
    }

    .compare-table {
      width: 100%;
      border-collapse: collapse;
      font-size: 11px;
      margin-top: 8px;
      border-radius: var(--radius-lg);
      overflow: hidden;
      box-shadow: 0 10px 26px rgba(0, 0, 0, 0.5);
    }

    .compare-table th,
    .compare-table td {
      padding: 9px 10px;
      text-align: left;
      background: rgba(7, 9, 14, 0.96);
      border-bottom: 1px solid rgba(255, 255, 255, 0.04);
      color: var(--text-muted);
    }

    .compare-table th {
      background: var(--accent);
      color: #000;
      font-weight: 600;
      font-size: 11px;
    }

    .compare-table tr:last-child td {
      border-bottom: none;
    }

    footer {
      margin-top: 40px;
      font-size: 11px;
      color: var(--text-muted);
      text-align: center;
    }

    /* Responsive */

    @media (max-width: 840px) {
      nav {
        display: none;
      }

      .hero {
        grid-template-columns: 1fr;
      }

      .hero {
        margin-top: 12px;
      }

      .phone-wrapper {
        order: -1;
      }

      .plans-layout {
        grid-template-columns: 1fr;
      }
    }

    @media (max-width: 520px) {
      .page {
        padding-inline: 14px;
      }

      .info-grid {
        grid-template-columns: 1fr;
      }
    }
  </style>
</head>
<body>
  <div class="page">
    <!-- Header -->
    <header>
      <div class="logo">
        <div class="logo-icon">LM</div>
        <div class="logo-text-main">Loop<span>Motion</span></div>
      </div>
      <nav>
        <a href="#app">App</a>
        <a href="#plans">Subscriptions</a>
        <a href="#impact">Impact</a>
        <button class="btn-nav" onclick="document.querySelector('#plans').scrollIntoView({behavior:'smooth'})">
          Explore plans
        </button>
      </nav>
    </header>

    <!-- Hero -->
    <main>
      <section class="hero" id="app">
        <div>
          <div class="hero-tagline">
            <span>New</span>
            Circular access to sports gear
          </div>
          <h1>
            Play every sport you want.<br />
            <span>Own only what you love.</span>
          </h1>
          <p>
            LoopMotion is an app that lets you rent sports gear on subscription.
            Book from your phone, pick up in partner stores and lockers, and
            swap whenever your size or sport changes.
          </p>

          <div class="hero-actions">
            <button class="btn-primary" onclick="document.querySelector('#plans').scrollIntoView({behavior:'smooth'})">
              Explore subscriptions
            </button>
            <button class="btn-ghost">
              Preview the app
            </button>
          </div>

          <div class="hero-meta">
            <span><strong>Solo</strong> – short access to one product</span>
            <span><strong>Family</strong> – same benefits for up to 5 members</span>
            <span><strong>Premium</strong> – multiple items, longer periods</span>
          </div>
        </div>

        <!-- Phone mockup -->
        <div class="phone-wrapper">
          <div class="phone" aria-hidden="true">
            <div class="phone-inner">
              <div class="phone-status">
                <span>LoopMotion</span>
                <span>09:41</span>
              </div>
              <div class="phone-pills"></div>
              <div class="phone-title">Your plan</div>
              <div class="phone-heading">Pick your next session</div>

              <div class="plan-badge">
                <span class="plan-badge-dot"></span>
                Active: Solo – 3 days left
              </div>

              <div class="plan-row">
                <div>
                  <strong>Bike + helmet</strong>
                  <div><span>Pick-up: City Sport Hub</span></div>
                </div>
                <div class="plan-tag">Today</div>
              </div>

              <div class="plan-row">
                <div>
                  <strong>Trail running pack</strong>
                  <div><span>Available to swap tomorrow</span></div>
                </div>
                <div class="plan-tag">Next</div>
              </div>

              <div class="phone-bottom">
                <span>Swipe up to explore <strong>Family</strong> &amp;
                  <strong>Premium</strong></span>
                <span>▲</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Plans -->
      <section id="plans">
        <div class="section-heading">
          <h2>Subscriptions made for how you move</h2>
          <p>
            Explore LoopMotion’s three plans. Solo is perfect for short,
            focused sessions. Family duplicates the Solo logic for a whole
            household. Premium unlocks more items for longer periods.
          </p>
        </div>

        <div class="plans-layout">
          <!-- Cards -->
          <div class="plans-grid">
            <article class="plan-card active" data-plan="solo">
              <div class="plan-name-row">
                <h3>Solo</h3>
              </div>
              <div class="plan-price">
                €19 / month <span>short access to 1 item</span>
              </div>
              <div class="plan-short">
                Ideal for individuals who need occasional gear for a few days.
              </div>
              <div class="plan-meta">
                <span><span class="plan-dot"></span> 1 user</span>
                <span>Up to 1 product at a time</span>
                <span>Short rental window</span>
              </div>
            </article>

            <article class="plan-card" data-plan="family">
              <div class="plan-name-row">
                <h3>Family</h3>
                <span class="plan-highlight">Most popular</span>
              </div>
              <div class="plan-price">
                €39 / month <span>up to 5 members</span>
              </div>
              <div class="plan-short">
                Same logic as Solo but shared with the whole family account.
              </div>
              <div class="plan-meta">
                <span><span class="plan-dot"></span> Up to 5 profiles</span>
                <span>1 product active at a time per account</span>
              </div>
            </article>

            <article class="plan-card" data-plan="premium">
              <div class="plan-name-row">
                <h3>Premium</h3>
              </div>
              <div class="plan-price">
                €59 / month <span>multi-item &amp; extended access</span>
              </div>
              <div class="plan-short">
                Rent more than one item at once and keep them for longer
                periods.
              </div>
              <div class="plan-meta">
                <span><span class="plan-dot"></span> 1–3 active items</span>
                <span>Extended rental window</span>
                <span>Priority on new gear</span>
              </div>
            </article>
          </div>

          <!-- Detail panel -->
          <aside class="plan-detail" id="plan-detail" aria-live="polite">
            <div class="plan-detail-label">Plan overview</div>
            <h3 id="plan-detail-title">Solo</h3>
            <div class="plan-detail-subtitle" id="plan-detail-subtitle">
              Short access to a single product – perfect for individuals who
              plan one sport at a time.
            </div>

            <ul id="plan-detail-features">
              <li>Use one sports item at a time from the LoopMotion catalogue.</li>
              <li>Short rental window (for example up to 3–5 days per booking).</li>
              <li>Swap to another item once you return the current one.</li>
              <li>Access to bikes, skis, camping gear and more via the app.</li>
            </ul>

            <div class="plan-detail-footer">
              <div class="pill-soft" id="plan-detail-tagline">
                Best for: focused solo users who want flexibility without
                owning gear.
              </div>
              <button class="btn-primary" type="button">
                Start with this plan
              </button>
            </div>
          </aside>
        </div>
      </section>

      <!-- Problem & impact / comparison -->
      <section id="impact">
        <div class="section-heading">
          <h2>Why LoopMotion exists</h2>
          <p>
            The service solves real pain points for users while aligning with
            environmental and ethical concerns around overconsumption.
          </p>
        </div>

        <div class="info-grid">
          <article class="info-card">
            <h3>Problem</h3>
            <p>
              People buy sports gear they rarely use. This creates three main
              issues:
            </p>
            <ul>
              <li>High cost for occasional users and families.</li>
              <li>Little storage space in urban apartments.</li>
              <li>Large environmental impact for under-used products.</li>
            </ul>
          </article>

          <article class="info-card">
            <h3>Environmental impact</h3>
            <ul>
              <li>More uses per product → fewer new items produced.</li>
              <li>Life extended thanks to systematic repair & refurbishment.</li>
              <li>But extra transport, cleaning and digital infrastructure
                also have a footprint.</li>
            </ul>
          </article>

          <article class="info-card">
            <h3>Ethical issues</h3>
            <ul>
              <li>Data about users’ sports habits and locations requires strong
                privacy protection.</li>
              <li>Smartphone and card requirements risk excluding some users;
                inclusive design and tariffs are needed.</li>
            </ul>
          </article>

          <article class="info-card">
            <h3>Comparison</h3>
            <table class="compare-table">
              <thead>
                <tr>
                  <th>Aspect</th>
                  <th>LoopMotion (hyp.)</th>
                  <th>Decathlon (real)</th>
                  <th>Patagonia Worn Wear (real)</th>
                </tr>
              </thead>
              <tbody>
                <tr>
                  <td>Value &amp; revenue</td>
                  <td>Subscription with flexible access &amp; rent-to-own.</td>
                  <td>Product sales in-store &amp; online.</td>
                  <td>Repair and resale of existing gear.</td>
                </tr>
                <tr>
                  <td>Digital technologies</td>
                  <td>App + IoT tags + AI for stock &amp; maintenance.</td>
                  <td>E-commerce platform &amp; loyalty app.</td>
                  <td>Online repair &amp; resale platform.</td>
                </tr>
                <tr>
                  <td>Role in sustainability</td>
                  <td>Optimises use → less production, extends product life.</td>
                  <td>Mainly sales-driven – limited direct circularity.</td>
                  <td>Supports repair &amp; reuse, extends life of items.</td>
                </tr>
              </tbody>
            </table>
          </article>
        </div>
      </section>
    </main>

    <footer>
      LoopMotion is a hypothetical company created for a Digital Innovation
      project. ©
      <span id="year"></span>
    </footer>
  </div>

  <script>
    // Plan data for the detail panel
    const PLAN_DATA = {
      solo: {
        title: "Solo",
        subtitle:
          "Short access to a single product – perfect for individuals who plan one sport at a time.",
        features: [
          "Use one sports item at a time from the LoopMotion catalogue.",
          "Short rental window (for example, up to 3–5 days per booking).",
          "Swap to another item once you return the current one.",
          "Access to bikes, skis, camping gear and more via the app."
        ],
        tagline:
          "Best for focused solo users who want flexibility without owning gear."
      },
      family: {
        title: "Family",
        subtitle:
          "Same logic as Solo, but shared with up to five family members on one account.",
        features: [
          "Up to 5 individual profiles under one subscription.",
          "Each member can reserve the shared product in turn.",
          "Ideal for kids who constantly change sizes and sports.",
          "Shared history and budgeting for the whole household."
        ],
        tagline:
          "Best for families who want a flexible pool of gear without buying everything."
      },
      premium: {
        title: "Premium",
        subtitle:
          "Multiple items at once and longer rental periods for heavy users or enthusiasts.",
        features: [
          "Rent between 1 and 3 items at the same time.",
          "Longer booking windows (such as full holidays or multi-week training blocks).",
          "Priority access to new and high-end gear.",
          "Perfect for people mixing several sports or training regularly."
        ],
        tagline:
          "Best for multi-sport users who need more gear, more often and for longer."
      }
    };

    const cards = document.querySelectorAll(".plan-card");
    const detailTitle = document.getElementById("plan-detail-title");
    const detailSubtitle = document.getElementById("plan-detail-subtitle");
    const detailFeatures = document.getElementById("plan-detail-features");
    const detailTagline = document.getElementById("plan-detail-tagline");

    cards.forEach((card) => {
      card.addEventListener("click", () => {
        const planKey = card.getAttribute("data-plan");
        const data = PLAN_DATA[planKey];
        if (!data) return;

        cards.forEach((c) => c.classList.remove("active"));
        card.classList.add("active");

        detailTitle.textContent = data.title;
        detailSubtitle.textContent = data.subtitle;

        detailFeatures.innerHTML = "";
        data.features.forEach((f) => {
          const li = document.createElement("li");
          li.textContent = f;
          detailFeatures.appendChild(li);
        });

        detailTagline.textContent = data.tagline;
      });
    });

    // year in footer
    document.getElementById("year").textContent =
      new Date().getFullYear().toString();
  </script>
</body>
</html>
