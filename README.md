# inlmacapagal.github.io
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Ivan Macapagal | Virtual Assistant Portfolio</title>

  <!-- Google Font -->
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">

  <style>
    :root {
      --bg: #5e8385;
      --card: #111827;
      --muted: #9ca3af;
      --text: #f9fafb;
      --accent: #38bdf8;
      --accent-soft: rgba(56,189,248,0.15);
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      font-family: 'Inter', sans-serif;
      background: radial-gradient(circle at top, #111827, #020617);
      color: var(--text);
      line-height: 1.7;
    }

    header {
      padding: 5rem 1.5rem 4rem;
      text-align: center;
    }

    header h1 {
      font-size: 2.75rem;
      font-weight: 700;
      margin-bottom: 0.75rem;
      letter-spacing: -0.02em;
    }

    header p {
      color: var(--muted);
      font-size: 1.1rem;
      max-width: 700px;
      margin: auto;
    }

    nav {
      position: sticky;
      top: 0;
      z-index: 10;
      backdrop-filter: blur(10px);
      background: rgba(2,6,23,0.8);
      border-bottom: 1px solid rgba(255,255,255,0.05);
      text-align: center;
      padding: 0.75rem;
    }

    nav a {
      color: var(--muted);
      margin: 0 1rem;
      text-decoration: none;
      font-weight: 500;
      font-size: 0.95rem;
    }

    nav a:hover {
      color: var(--accent);
    }

    section {
      max-width: 1100px;
      margin: auto;
      padding: 4rem 1.5rem;
    }

    h2 {
      font-size: 1.8rem;
      margin-bottom: 1.5rem;
      letter-spacing: -0.02em;
    }

    .subtitle {
      color: var(--muted);
      max-width: 700px;
      margin-bottom: 2.5rem;
    }

    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 1.75rem;
    }

    .card {
      background: linear-gradient(180deg, var(--card), #020617);
      border: 1px solid rgba(255,255,255,0.05);
      border-radius: 16px;
      padding: 2rem;
      transition: transform 0.25s ease, box-shadow 0.25s ease;
    }

    .card:hover {
      transform: translateY(-6px);
      box-shadow: 0 20px 40px rgba(0,0,0,0.35);
    }

    .card h3 {
      margin-top: 0;
      margin-bottom: 0.5rem;
      font-size: 1.2rem;
    }

    .meta {
      font-size: 0.85rem;
      color: var(--muted);
      margin-bottom: 1rem;
    }

    .skills ul {
      list-style: none;
      padding: 0;
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 0.75rem;
    }

    .skills li {
      background: var(--accent-soft);
      color: var(--accent);
      padding: 0.7rem 1rem;
      border-radius: 999px;
      font-size: 0.9rem;
      font-weight: 500;
      text-align: center;
    }

    #contact {
      text-align: center;
      padding-bottom: 5rem;
    }

    #contact p {
      color: var(--muted);
      font-size: 1.05rem;
    }

    footer {
      border-top: 1px solid rgba(255,255,255,0.05);
      padding: 2rem 1rem;
      text-align: center;
      color: var(--muted);
      font-size: 0.85rem;
    }

    @media (max-width: 600px) {
      header h1 { font-size: 2.2rem; }
      h2 { font-size: 1.6rem; }
    }
  </style>
</head>
<body>

  <header>
    <h1>Ivan Macapagal</h1>
    <p>Virtual Assistant · Customer Operations · Order & Data Management</p>
  </header>

  <nav>
    <a href="#about">About</a>
    <a href="#projects">Projects</a>
    <a href="#work">Work</a>
    <a href="#skills">Skills</a>
    <a href="#contact">Contact</a>
  </nav>

  <section id="about">
    <h2>About</h2>
    <p class="subtitle">
      I’m a detail-oriented virtual assistant with hands-on experience in customer operations, order management, and process-driven support. This portfolio highlights simulated and real-world tasks that reflect how I help teams stay organized, accurate, and efficient in remote environments.
    </p>
  </section>

  <section id="projects">
    <h2>Virtual Experience Projects</h2>
    <div class="grid">
      <div class="card">
        <h3>Marketing Operations Simulation</h3>
        <p class="meta">Campaign Coordination · Content Updates</p>
        <p>Managed email campaigns, website updates, and product listings with a focus on timing, accuracy, and execution.</p>
      </div>
      <div class="card">
        <h3>Customer Support & Order Management</h3>
        <p class="meta">Ticket Handling · SLA Accuracy</p>
        <p>Resolved customer requests, shipping discrepancies, and order-related issues using structured tracking and documentation.</p>
      </div>
      <div class="card">
        <h3>Content & Data Management</h3>
        <p class="meta">Spreadsheets · Reporting</p>
        <p>Maintained organized records, updated databases, and ensured consistency across operational documents.</p>
      </div>
    </div>
  </section>

  <section id="work">
    <h2>Work History</h2>
    <div class="grid">
      <div class="card">
        <h3>Rep II</h3>
        <p class="meta">Cardinal Health International Philippines · April 2023 – Present</p>
        <p>Ensured high accuracy in order processing and credit adjustments, prioritized urgent cases to improve SLA compliance, reduced resolution times through same-day handling, and managed escalated concerns professionally.</p>
      </div>
      <div class="card">
        <h3>Collections Specialist</h3>
        <p class="meta">Bill Gosling Outsourcing · April 2023 – Present</p>
        <p>Handled high-volume calls, negotiated payment arrangements, processed payments, documented customer interactions, and consistently exceeded KPI expectations while de-escalating complex situations.</p>
      </div>
    </div>
  </section>

  <section id="skills" class="skills">
    <h2>Core Skills</h2>
    <ul>
      <li>Customer Operations & Support</li>
      <li>Order & Data Management</li>
      <li>CRM & Ticketing Systems</li>
      <li>Email & Campaign Coordination</li>
      <li>Process Documentation</li>
      <li>Client Communication</li>
      <li>Task & Time Management</li>
      <li>Accuracy & Quality Control</li>
    </ul>
  </section>

  <section id="contact">
    <h2>Let’s Work Together</h2>
    <p>Email me at <strong>inlmacapagal@gmail.com</strong></p>
  </section>

  <footer>
    © 2025 Ivan Macapagal · Virtual Assistant Portfolio
  </footer>

</body>
</html>
