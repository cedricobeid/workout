<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Fix Body First — 4-Month Program</title>
<link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=DM+Sans:ital,opsz,wght@0,9..40,300;0,9..40,400;0,9..40,500;1,9..40,300&family=DM+Mono:wght@400;500&display=swap" rel="stylesheet">
<style>
  :root {
    --bg: #0a0a08;
    --bg2: #111110;
    --bg3: #1a1a17;
    --border: rgba(255,255,255,0.07);
    --border2: rgba(255,255,255,0.12);
    --text: #f0ede6;
    --text2: #9a9589;
    --text3: #5a5750;
    --accent: #c8f060;
    --accent2: #8bc43a;
    --teal: #3ecf8e;
    --blue: #5ba3f5;
    --amber: #f5a623;
    --coral: #f06a50;
    --purple: #b49ef0;
  }
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
  html { scroll-behavior: smooth; }
  body {
    background: var(--bg);
    color: var(--text);
    font-family: 'DM Sans', sans-serif;
    font-size: 15px;
    line-height: 1.7;
    overflow-x: hidden;
  }
  /* NOISE OVERLAY */
  body::before {
    content: '';
    position: fixed;
    inset: 0;
    background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)' opacity='0.04'/%3E%3C/svg%3E");
    pointer-events: none;
    z-index: 9999;
    opacity: 0.4;
  }

  /* HERO */
  .hero {
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    justify-content: flex-end;
    padding: 0 60px 60px;
    position: relative;
    overflow: hidden;
  }
  .hero-grid {
    position: absolute;
    inset: 0;
    background-image:
      linear-gradient(rgba(200,240,96,0.04) 1px, transparent 1px),
      linear-gradient(90deg, rgba(200,240,96,0.04) 1px, transparent 1px);
    background-size: 60px 60px;
    mask-image: radial-gradient(ellipse 80% 60% at 50% 100%, black, transparent);
  }
  .hero-orb {
    position: absolute;
    top: -200px;
    right: -200px;
    width: 600px;
    height: 600px;
    border-radius: 50%;
    background: radial-gradient(circle, rgba(200,240,96,0.12) 0%, transparent 70%);
    pointer-events: none;
  }
  .hero-label {
    font-family: 'DM Mono', monospace;
    font-size: 11px;
    color: var(--accent);
    letter-spacing: 0.15em;
    text-transform: uppercase;
    margin-bottom: 20px;
    opacity: 0;
    animation: fadeUp 0.6s 0.2s forwards;
  }
  .hero-title {
    font-family: 'Bebas Neue', sans-serif;
    font-size: clamp(72px, 12vw, 160px);
    line-height: 0.9;
    letter-spacing: 0.01em;
    color: var(--text);
    opacity: 0;
    animation: fadeUp 0.7s 0.4s forwards;
  }
  .hero-title span { color: var(--accent); }
  .hero-sub {
    margin-top: 28px;
    max-width: 480px;
    color: var(--text2);
    font-size: 15px;
    font-weight: 300;
    opacity: 0;
    animation: fadeUp 0.7s 0.6s forwards;
  }
  .hero-pills {
    display: flex;
    gap: 10px;
    margin-top: 28px;
    flex-wrap: wrap;
    opacity: 0;
    animation: fadeUp 0.7s 0.8s forwards;
  }
  .pill {
    padding: 6px 14px;
    border-radius: 100px;
    font-size: 12px;
    font-family: 'DM Mono', monospace;
    border: 1px solid var(--border2);
    color: var(--text2);
  }
  .pill.accent { border-color: rgba(200,240,96,0.4); color: var(--accent); background: rgba(200,240,96,0.06); }
  .hero-scroll {
    margin-top: 60px;
    display: flex;
    align-items: center;
    gap: 12px;
    font-size: 11px;
    font-family: 'DM Mono', monospace;
    color: var(--text3);
    letter-spacing: 0.1em;
    text-transform: uppercase;
    opacity: 0;
    animation: fadeUp 0.7s 1s forwards;
  }
  .hero-scroll::before {
    content: '';
    width: 40px;
    height: 1px;
    background: var(--text3);
  }

  /* NAV */
  nav {
    position: sticky;
    top: 0;
    z-index: 100;
    background: rgba(10,10,8,0.85);
    backdrop-filter: blur(20px);
    border-bottom: 1px solid var(--border);
    padding: 0 60px;
    display: flex;
    align-items: center;
    height: 60px;
    gap: 4px;
    overflow-x: auto;
  }
  nav::-webkit-scrollbar { display: none; }
  .nav-btn {
    padding: 6px 16px;
    border-radius: 6px;
    border: none;
    background: transparent;
    color: var(--text2);
    font-family: 'DM Sans', sans-serif;
    font-size: 13px;
    cursor: pointer;
    white-space: nowrap;
    transition: all 0.2s;
    letter-spacing: 0.01em;
  }
  .nav-btn:hover { color: var(--text); background: rgba(255,255,255,0.05); }
  .nav-btn.active { color: var(--bg); background: var(--accent); font-weight: 500; }
  .nav-logo {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 20px;
    color: var(--accent);
    margin-right: 20px;
    white-space: nowrap;
    flex-shrink: 0;
    letter-spacing: 0.05em;
  }

  /* SECTIONS */
  .section { display: none; padding: 60px; max-width: 1100px; margin: 0 auto; }
  .section.active { display: block; }

  /* SECTION HEADERS */
  .sec-eyebrow {
    font-family: 'DM Mono', monospace;
    font-size: 11px;
    color: var(--accent);
    letter-spacing: 0.15em;
    text-transform: uppercase;
    margin-bottom: 12px;
  }
  .sec-title {
    font-family: 'Bebas Neue', sans-serif;
    font-size: clamp(40px, 6vw, 72px);
    line-height: 1;
    margin-bottom: 40px;
    letter-spacing: 0.02em;
  }

  /* CARDS */
  .card {
    background: var(--bg2);
    border: 1px solid var(--border);
    border-radius: 16px;
    padding: 28px 32px;
    margin-bottom: 20px;
    transition: border-color 0.2s;
  }
  .card:hover { border-color: var(--border2); }
  .card-label {
    font-family: 'DM Mono', monospace;
    font-size: 10px;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    color: var(--text3);
    margin-bottom: 14px;
  }
  .card h3 {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 28px;
    letter-spacing: 0.04em;
    margin-bottom: 12px;
    color: var(--text);
  }
  .card p { color: var(--text2); font-size: 14px; line-height: 1.75; }

  /* PHASE CARDS */
  .phase-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 16px; margin-bottom: 40px; }
  .phase-card {
    border-radius: 16px;
    padding: 28px;
    border: 1px solid transparent;
    position: relative;
    overflow: hidden;
    cursor: pointer;
    transition: transform 0.2s, box-shadow 0.2s;
  }
  .phase-card:hover { transform: translateY(-2px); }
  .phase-card.p1 { background: rgba(62,207,142,0.06); border-color: rgba(62,207,142,0.2); }
  .phase-card.p2 { background: rgba(91,163,245,0.06); border-color: rgba(91,163,245,0.2); }
  .phase-card.p3 { background: rgba(245,166,35,0.06); border-color: rgba(245,166,35,0.2); }
  .phase-card.p4 { background: rgba(240,106,80,0.06); border-color: rgba(240,106,80,0.2); }
  .phase-num {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 80px;
    line-height: 1;
    opacity: 0.1;
    position: absolute;
    bottom: -10px;
    right: 16px;
  }
  .phase-card.p1 .phase-num { color: var(--teal); }
  .phase-card.p2 .phase-num { color: var(--blue); }
  .phase-card.p3 .phase-num { color: var(--amber); }
  .phase-card.p4 .phase-num { color: var(--coral); }
  .phase-dot {
    width: 8px; height: 8px; border-radius: 50%;
    display: inline-block; margin-right: 8px; margin-bottom: 14px;
  }
  .p1 .phase-dot { background: var(--teal); }
  .p2 .phase-dot { background: var(--blue); }
  .p3 .phase-dot { background: var(--amber); }
  .p4 .phase-dot { background: var(--coral); }
  .phase-card h3 {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 22px;
    margin-bottom: 8px;
    letter-spacing: 0.04em;
  }
  .phase-card p { font-size: 13px; color: var(--text2); line-height: 1.6; }
  .phase-badge {
    display: inline-block;
    margin-top: 14px;
    padding: 4px 10px;
    border-radius: 100px;
    font-size: 11px;
    font-family: 'DM Mono', monospace;
  }
  .p1 .phase-badge { background: rgba(62,207,142,0.12); color: var(--teal); }
  .p2 .phase-badge { background: rgba(91,163,245,0.12); color: var(--blue); }
  .p3 .phase-badge { background: rgba(245,166,35,0.12); color: var(--amber); }
  .p4 .phase-badge { background: rgba(240,106,80,0.12); color: var(--coral); }

  /* WEEK SCHEDULE */
  .week-row {
    display: grid;
    grid-template-columns: repeat(7, 1fr);
    gap: 8px;
    margin-bottom: 24px;
  }
  .day-cell {
    border-radius: 12px;
    padding: 12px 8px;
    text-align: center;
    border: 1px solid var(--border);
    background: var(--bg3);
  }
  .day-cell .day-name {
    font-family: 'DM Mono', monospace;
    font-size: 10px;
    letter-spacing: 0.1em;
    color: var(--text3);
    text-transform: uppercase;
    margin-bottom: 6px;
  }
  .day-cell .day-content { font-size: 11px; color: var(--text2); line-height: 1.4; }
  .day-run { border-color: rgba(62,207,142,0.3); background: rgba(62,207,142,0.05); }
  .day-run .day-name { color: var(--teal); }
  .day-run .day-content { color: var(--teal); }
  .day-str { border-color: rgba(91,163,245,0.3); background: rgba(91,163,245,0.05); }
  .day-str .day-name { color: var(--blue); }
  .day-str .day-content { color: var(--blue); }
  .day-combo { border-color: rgba(245,166,35,0.3); background: rgba(245,166,35,0.05); }
  .day-combo .day-name { color: var(--amber); }
  .day-combo .day-content { color: var(--amber); }

  /* STAT ROW */
  .stat-row { display: grid; grid-template-columns: repeat(3, 1fr); gap: 14px; margin-bottom: 24px; }
  .stat-box {
    background: var(--bg3);
    border: 1px solid var(--border);
    border-radius: 12px;
    padding: 20px;
    text-align: center;
  }
  .stat-val {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 36px;
    letter-spacing: 0.04em;
    color: var(--accent);
    line-height: 1;
  }
  .stat-label { font-size: 11px; color: var(--text3); font-family: 'DM Mono', monospace; letter-spacing: 0.08em; margin-top: 4px; text-transform: uppercase; }

  /* EXERCISE TABLE */
  .ex-table-wrap {
    overflow-x: auto;
    border-radius: 12px;
    border: 1px solid var(--border);
    margin-bottom: 20px;
  }
  table { width: 100%; border-collapse: collapse; font-size: 13px; }
  th {
    background: var(--bg3);
    padding: 12px 16px;
    text-align: left;
    font-family: 'DM Mono', monospace;
    font-size: 10px;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    color: var(--text3);
    font-weight: 400;
    border-bottom: 1px solid var(--border);
  }
  td {
    padding: 12px 16px;
    border-bottom: 1px solid var(--border);
    color: var(--text2);
    vertical-align: top;
    line-height: 1.55;
  }
  tr:last-child td { border-bottom: none; }
  tr:hover td { background: rgba(255,255,255,0.02); }
  .ex-name { color: var(--text); font-weight: 400; }
  .tag {
    display: inline-block;
    padding: 2px 8px;
    border-radius: 4px;
    font-size: 10px;
    font-family: 'DM Mono', monospace;
    letter-spacing: 0.04em;
    margin-left: 6px;
    vertical-align: middle;
  }
  .tag-rehab { background: rgba(62,207,142,0.12); color: var(--teal); }
  .tag-core { background: rgba(91,163,245,0.12); color: var(--blue); }
  .tag-str { background: rgba(245,166,35,0.1); color: var(--amber); }
  .tag-mob { background: rgba(180,158,240,0.12); color: var(--purple); }
  .reps-cell { font-family: 'DM Mono', monospace; color: var(--accent); white-space: nowrap; }

  /* PROTOCOL BLOCKS */
  .proto-block {
    border-left: 2px solid var(--accent);
    padding: 14px 20px;
    margin-bottom: 16px;
    background: rgba(200,240,96,0.03);
    border-radius: 0 10px 10px 0;
  }
  .proto-block.teal { border-color: var(--teal); background: rgba(62,207,142,0.03); }
  .proto-block.blue { border-color: var(--blue); background: rgba(91,163,245,0.03); }
  .proto-block.amber { border-color: var(--amber); background: rgba(245,166,35,0.03); }
  .proto-block.coral { border-color: var(--coral); background: rgba(240,106,80,0.03); }
  .proto-block h4 { font-size: 14px; font-weight: 500; color: var(--text); margin-bottom: 6px; }
  .proto-block p { font-size: 13px; color: var(--text2); }

  /* ALERT BOX */
  .alert {
    padding: 14px 18px;
    border-radius: 10px;
    margin-bottom: 20px;
    font-size: 13px;
    line-height: 1.6;
  }
  .alert-green { background: rgba(62,207,142,0.1); border: 1px solid rgba(62,207,142,0.25); color: #6ee7b0; }
  .alert-amber { background: rgba(245,166,35,0.1); border: 1px solid rgba(245,166,35,0.25); color: #fbbf60; }

  /* RULE LIST */
  .rule-list { list-style: none; }
  .rule-list li {
    padding: 10px 0;
    border-bottom: 1px solid var(--border);
    font-size: 13px;
    color: var(--text2);
    display: flex;
    gap: 12px;
    align-items: flex-start;
    line-height: 1.6;
  }
  .rule-list li:last-child { border-bottom: none; }
  .rule-list li::before { content: "→"; color: var(--accent); flex-shrink: 0; font-family: 'DM Mono', monospace; margin-top: 1px; }

  /* POSTURE GRID */
  .posture-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; }
  .posture-card {
    border-radius: 12px;
    padding: 20px;
    border: 1px solid var(--border);
  }
  .posture-card.strengthen { border-color: rgba(91,163,245,0.25); background: rgba(91,163,245,0.04); }
  .posture-card.lengthen { border-color: rgba(240,106,80,0.25); background: rgba(240,106,80,0.04); }
  .posture-card-label {
    font-family: 'DM Mono', monospace;
    font-size: 10px;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    margin-bottom: 12px;
  }
  .strengthen .posture-card-label { color: var(--blue); }
  .lengthen .posture-card-label { color: var(--coral); }
  .posture-card ul { list-style: none; }
  .posture-card li { font-size: 13px; color: var(--text2); padding: 4px 0; border-bottom: 1px solid var(--border); }
  .posture-card li:last-child { border-bottom: none; }

  /* SECTION TABS (within page) */
  .inner-tabs { display: flex; gap: 6px; margin-bottom: 28px; flex-wrap: wrap; }
  .inner-tab {
    padding: 7px 16px;
    border-radius: 8px;
    border: 1px solid var(--border);
    background: transparent;
    color: var(--text2);
    font-family: 'DM Sans', sans-serif;
    font-size: 13px;
    cursor: pointer;
    transition: all 0.2s;
  }
  .inner-tab:hover { border-color: var(--border2); color: var(--text); }
  .inner-tab.active { background: var(--bg3); border-color: var(--border2); color: var(--text); }
  .sub-pane { display: none; }
  .sub-pane.active { display: block; }

  /* TWO COL */
  .two-col { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; }

  /* FOOTER */
  footer {
    border-top: 1px solid var(--border);
    padding: 40px 60px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    max-width: 1100px;
    margin: 0 auto;
  }
  footer span { font-size: 12px; color: var(--text3); font-family: 'DM Mono', monospace; }

  /* ANIMATIONS */
  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(20px); }
    to { opacity: 1; transform: translateY(0); }
  }

  /* RESPONSIVE */
  @media (max-width: 768px) {
    .hero { padding: 0 24px 48px; }
    nav { padding: 0 16px; }
    .section { padding: 40px 24px; }
    .phase-grid { grid-template-columns: 1fr; }
    .week-row { grid-template-columns: repeat(4, 1fr); }
    .stat-row { grid-template-columns: repeat(3, 1fr); }
    .posture-grid { grid-template-columns: 1fr; }
    .two-col { grid-template-columns: 1fr; }
    footer { padding: 32px 24px; flex-direction: column; gap: 12px; text-align: center; }
  }

  /* DIVIDER */
  .divider { border: none; border-top: 1px solid var(--border); margin: 32px 0; }

  /* SECTION TITLE ACCENT */
  .title-line {
    display: inline-block;
    width: 40px;
    height: 3px;
    background: var(--accent);
    border-radius: 2px;
    margin-bottom: 16px;
  }
</style>
</head>
<body>

<section class="hero" id="hero">
  <div class="hero-grid"></div>
  <div class="hero-orb"></div>
  <div class="hero-label">4-Month Performance Program · Male 30 · 85 kg</div>
  <h1 class="hero-title">FIX BODY<br><span>FIRST.</span></h1>
  <p class="hero-sub">A scoliosis-aware, posture-first training system designed around your biomechanics, psychology, and real life — not a generic fitness plan.</p>
  <div class="hero-pills">
    <span class="pill accent">Belly Fat Reduction</span>
    <span class="pill">Posture Correction</span>
    <span class="pill">Scoliosis-Safe</span>
    <span class="pill">APT Correction</span>
    <span class="pill">Core Rehab</span>
    <span class="pill">Running Progression</span>
  </div>
  <div class="hero-scroll">Scroll to explore</div>
</section>

<nav>
  <div class="nav-logo">FBF</div>
  <button class="nav-btn active" onclick="showSection('overview')">Overview</button>
  <button class="nav-btn" onclick="showSection('phase1')">Phase 1</button>
  <button class="nav-btn" onclick="showSection('phase2')">Phase 2</button>
  <button class="nav-btn" onclick="showSection('phase3')">Phase 3</button>
  <button class="nav-btn" onclick="showSection('phase4')">Phase 4</button>
  <button class="nav-btn" onclick="showSection('protocols')">Daily Protocols</button>
  <button class="nav-btn" onclick="showSection('rules')">Rules & Recovery</button>
  <button class="nav-btn" onclick="showSection('nutrition')">Nutrition</button>
</nav>

<!-- OVERVIEW -->
<section class="section active" id="overview">
  <div class="title-line"></div>
  <div class="sec-eyebrow">Program Structure</div>
  <h2 class="sec-title">4-MONTH ROADMAP</h2>

  <div class="phase-grid">
    <div class="phase-card p1" onclick="showSection('phase1')">
      <span class="phase-dot"></span>
      <h3>Phase 1 — Foundation</h3>
      <p>Rehab-first. Restore movement patterns. Establish running base. Habit-building is the primary goal. No heavy loading.</p>
      <div class="phase-badge">Weeks 1–4 · 3 days/week</div>
      <div class="phase-num">1</div>
    </div>
    <div class="phase-card p2" onclick="showSection('phase2')">
      <span class="phase-dot"></span>
      <h3>Phase 2 — Build</h3>
      <p>Introduce structured strength. Increase run volume. Add anti-rotation and single-leg work. Core stability deepens.</p>
      <div class="phase-badge">Weeks 5–8 · 3–4 days/week</div>
      <div class="phase-num">2</div>
    </div>
    <div class="phase-card p3" onclick="showSection('phase3')">
      <span class="phase-dot"></span>
      <h3>Phase 3 — Strengthen</h3>
      <p>Progressive overload begins. Shoulder/scapular strength. True body composition change starts here.</p>
      <div class="phase-badge">Weeks 9–12 · 4 days/week</div>
      <div class="phase-num">3</div>
    </div>
    <div class="phase-card p4" onclick="showSection('phase4')">
      <span class="phase-dot"></span>
      <h3>Phase 4 — Sustain</h3>
      <p>Lock in the lifestyle. Smart deload. Reflect. Progressive challenges. Build toward what comes next.</p>
      <div class="phase-badge">Weeks 13–16 · 4 days/week</div>
      <div class="phase-num">4</div>
    </div>
  </div>

  <div class="card">
    <div class="card-label">Posture correction map</div>
    <div class="posture-grid">
      <div class="posture-card strengthen">
        <div class="posture-card-label">Strengthen — underactive muscles</div>
        <ul>
          <li>Deep neck flexors</li>
          <li>Glutes / glute medius</li>
          <li>Mid & lower trapezius</li>
          <li>Serratus anterior</li>
          <li>Transverse abdominis</li>
          <li>Hip flexor antagonists</li>
        </ul>
      </div>
      <div class="posture-card lengthen">
        <div class="posture-card-label">Lengthen — overactive muscles</div>
        <ul>
          <li>Hip flexors (iliopsoas)</li>
          <li>Thoracic extensors</li>
          <li>Pec major / minor</li>
          <li>Upper trapezius</li>
          <li>Lumbar erectors</li>
          <li>Hamstrings</li>
        </ul>
      </div>
    </div>
  </div>

  <div class="card">
    <div class="card-label">Monthly posture checkpoints</div>
    <ul class="rule-list">
      <li>Wall test: gap between low back and wall — reduce to 1–2 cm by month 3</li>
      <li>Ear-over-shoulder (side view): forward head posture reducing?</li>
      <li>Rounded shoulders: can you hold neutral standing for 60 sec without effort?</li>
      <li>Single-leg balance: right side improving toward 30+ sec by month 2?</li>
      <li>Morning stiffness: duration reducing week over week?</li>
      <li>Overhead reach: getting closer to neutral without compensating?</li>
      <li>Knee pain: correlating with desk breaks and glute activation habit?</li>
    </ul>
  </div>
</section>

<!-- PHASE 1 -->
<section class="section" id="phase1">
  <div class="title-line" style="background: var(--teal);"></div>
  <div class="sec-eyebrow" style="color: var(--teal);">Weeks 1–4</div>
  <h2 class="sec-title">FOUNDATION</h2>

  <div class="alert alert-green">The primary goal this phase is showing up consistently — not performing perfectly. 3 sessions per week is the target. Missing one? Do the minimum viable version. Habit before performance.</div>

  <div class="inner-tabs">
    <button class="inner-tab active" onclick="showSub('p1', 'schedule')">Schedule</button>
    <button class="inner-tab" onclick="showSub('p1', 'running')">Running</button>
    <button class="inner-tab" onclick="showSub('p1', 'strengthA')">Strength A</button>
    <button class="inner-tab" onclick="showSub('p1', 'strengthB')">Strength B</button>
    <button class="inner-tab" onclick="showSub('p1', 'minimum')">Minimum Week</button>
  </div>

  <div id="p1-schedule" class="sub-pane active">
    <div class="card-label">Weekly layout</div>
    <div class="week-row">
      <div class="day-cell day-combo"><div class="day-name">Mon</div><div class="day-content">Run + Strength A</div></div>
      <div class="day-cell"><div class="day-name">Tue</div><div class="day-content" style="color:var(--text3)">Rest / Posture</div></div>
      <div class="day-cell day-str"><div class="day-name">Wed</div><div class="day-content">Strength B</div></div>
      <div class="day-cell"><div class="day-name">Thu</div><div class="day-content" style="color:var(--text3)">Rest / Walk</div></div>
      <div class="day-cell day-run"><div class="day-name">Fri</div><div class="day-content">Easy Run</div></div>
      <div class="day-cell"><div class="day-name">Sat</div><div class="day-content" style="color:var(--text3)">Mobility</div></div>
      <div class="day-cell"><div class="day-name">Sun</div><div class="day-content" style="color:var(--text3)">Full Rest</div></div>
    </div>
    <p style="color: var(--text2); font-size: 13px;">Run first, then strength (30 min rest between). Afternoons and evenings preferred. All non-training days = 10 min posture protocol.</p>
  </div>

  <div id="p1-running" class="sub-pane">
    <div class="stat-row">
      <div class="stat-box"><div class="stat-val">2×</div><div class="stat-label">runs / week</div></div>
      <div class="stat-box"><div class="stat-val">2–3</div><div class="stat-label">km per run</div></div>
      <div class="stat-box"><div class="stat-val">8:30</div><div class="stat-label">min/km pace</div></div>
    </div>
    <div class="proto-block teal">
      <h4>Run warm-up — 5 min (always, no exceptions)</h4>
      <p>2 min brisk walk → 10 leg swings each side → 10 hip circles each side → 10 ankle circles → 2 min easy jog build</p>
    </div>
    <ul class="rule-list">
      <li>Run/walk format if needed: 3 min run / 1 min walk, repeat × 4–5</li>
      <li>Nasal breathing test: if you can't breathe through your nose, you're going too fast — slow down</li>
      <li>Posture cue while running: "tall spine, soft shoulders, chin level"</li>
      <li>Progression: add 0.5 km every 2 weeks maximum — never rush this</li>
      <li>Target total weekly volume: 6–8 km across both runs</li>
    </ul>
  </div>

  <div id="p1-strengthA" class="sub-pane">
    <div class="alert alert-green">Warm-up: 2 min walk, 10 cat-cow, 10 glute bridges, 10 band pull-aparts — 5 min total, always done.</div>
    <div class="ex-table-wrap">
      <table>
        <thead><tr><th>Exercise</th><th>Sets × Reps</th><th>Coaching note</th></tr></thead>
        <tbody>
          <tr><td><span class="ex-name">Dead bug</span><span class="tag tag-core">core</span></td><td class="reps-cell">3 × 8 each</td><td>Exhale on extension. Low back must not arch off floor.</td></tr>
          <tr><td><span class="ex-name">Glute bridge</span><span class="tag tag-rehab">rehab</span></td><td class="reps-cell">3 × 12</td><td>Squeeze hard at top, hold 2 sec. Primary APT correction.</td></tr>
          <tr><td><span class="ex-name">Bird dog</span><span class="tag tag-core">core</span></td><td class="reps-cell">3 × 8 each</td><td>No hip rotation. Pause at extension. Think length.</td></tr>
          <tr><td><span class="ex-name">DB Romanian deadlift</span><span class="tag tag-str">strength</span></td><td class="reps-cell">3 × 10</td><td>Start light (8–10 kg). Hinge, not squat. Scoliosis-safe.</td></tr>
          <tr><td><span class="ex-name">Side-lying clamshell</span><span class="tag tag-rehab">rehab</span></td><td class="reps-cell">3 × 15 each</td><td>Band above knees. Glute medius activation is key.</td></tr>
          <tr><td><span class="ex-name">Wall slide</span><span class="tag tag-mob">mobility</span></td><td class="reps-cell">3 × 10</td><td>Arms on wall. Slide up without shrugging. Scapular control.</td></tr>
          <tr><td><span class="ex-name">Prone cobra</span><span class="tag tag-rehab">rehab</span></td><td class="reps-cell">3 × 8</td><td>Gently lift chest, retract scapula. No neck strain.</td></tr>
        </tbody>
      </table>
    </div>
  </div>

  <div id="p1-strengthB" class="sub-pane">
    <div class="alert alert-green">Warm-up: 10 neck half-circles, 10 thoracic rotations each side, 10 band pull-aparts, 10 shoulder circles — 5 min.</div>
    <div class="ex-table-wrap">
      <table>
        <thead><tr><th>Exercise</th><th>Sets × Reps</th><th>Coaching note</th></tr></thead>
        <tbody>
          <tr><td><span class="ex-name">Incline push-up</span><span class="tag tag-str">strength</span></td><td class="reps-cell">3 × 8–10</td><td>Hands on bench. Full body rigid. Better for posture than floor.</td></tr>
          <tr><td><span class="ex-name">Chest-supported DB row</span><span class="tag tag-str">strength</span></td><td class="reps-cell">3 × 10</td><td>Prone on incline bench. Eliminates lumbar stress entirely.</td></tr>
          <tr><td><span class="ex-name">Band face pull</span><span class="tag tag-rehab">rehab</span></td><td class="reps-cell">3 × 15</td><td>Elbows high, pull to ears. Posterior deltoid + mid trap.</td></tr>
          <tr><td><span class="ex-name">Pallof press</span><span class="tag tag-core">core</span></td><td class="reps-cell">3 × 10 each</td><td>Anti-rotation. Critical for scoliosis asymmetry correction.</td></tr>
          <tr><td><span class="ex-name">Standing DB curl</span><span class="tag tag-str">strength</span></td><td class="reps-cell">2 × 12</td><td>No body swing. Controlled. Shoulder-friendly.</td></tr>
          <tr><td><span class="ex-name">Chin tuck (wall)</span><span class="tag tag-rehab">rehab</span></td><td class="reps-cell">3 × 10</td><td>Against wall. Hold 3 sec. Corrects forward head posture.</td></tr>
          <tr><td><span class="ex-name">Forearm plank</span><span class="tag tag-core">core</span></td><td class="reps-cell">3 × 20–30 sec</td><td>No sagging hips. Quality over duration every time.</td></tr>
        </tbody>
      </table>
    </div>
  </div>

  <div id="p1-minimum" class="sub-pane">
    <div class="alert alert-amber">Bad week? High stress? Traveling? Do only this — it counts as a full training week. Don't skip it because you can't do everything.</div>
    <ul class="rule-list">
      <li>1 × 20 min easy walk or run at any pace</li>
      <li>10 min daily posture protocol (see Protocols section)</li>
      <li>5 min before bed: 3 sets glute bridges + dead bugs — this alone keeps the habit alive</li>
    </ul>
  </div>
</section>

<!-- PHASE 2 -->
<section class="section" id="phase2">
  <div class="title-line" style="background: var(--blue);"></div>
  <div class="sec-eyebrow" style="color: var(--blue);">Weeks 5–8</div>
  <h2 class="sec-title">BUILD</h2>

  <div class="alert alert-green">You've survived the first month. Now introduce real structure. Add 1 training day. Increase run distance. Start loading the core properly. Body is learning movement — now we progress it.</div>

  <div class="inner-tabs">
    <button class="inner-tab active" onclick="showSub('p2', 'schedule')">Schedule</button>
    <button class="inner-tab" onclick="showSub('p2', 'running')">Running</button>
    <button class="inner-tab" onclick="showSub('p2', 'strengthA')">Strength A</button>
    <button class="inner-tab" onclick="showSub('p2', 'strengthB')">Strength B</button>
    <button class="inner-tab" onclick="showSub('p2', 'strengthC')">Strength C</button>
  </div>

  <div id="p2-schedule" class="sub-pane active">
    <div class="week-row">
      <div class="day-cell day-combo"><div class="day-name">Mon</div><div class="day-content">Run + Str A</div></div>
      <div class="day-cell"><div class="day-name">Tue</div><div class="day-content" style="color:var(--text3)">Posture + Walk</div></div>
      <div class="day-cell day-str"><div class="day-name">Wed</div><div class="day-content">Strength B</div></div>
      <div class="day-cell day-run"><div class="day-name">Thu</div><div class="day-content">Easy Run</div></div>
      <div class="day-cell day-combo"><div class="day-name">Fri</div><div class="day-content">Run + Str C</div></div>
      <div class="day-cell"><div class="day-name">Sat</div><div class="day-content" style="color:var(--text3)">Mobility/Rest</div></div>
      <div class="day-cell"><div class="day-name">Sun</div><div class="day-content" style="color:var(--text3)">Full Rest</div></div>
    </div>
  </div>

  <div id="p2-running" class="sub-pane">
    <div class="stat-row">
      <div class="stat-box"><div class="stat-val">3×</div><div class="stat-label">runs / week</div></div>
      <div class="stat-box"><div class="stat-val">3–4</div><div class="stat-label">km per run</div></div>
      <div class="stat-box"><div class="stat-val">10–12</div><div class="stat-label">km / week total</div></div>
    </div>
    <ul class="rule-list">
      <li>Weeks 5–6: 3 km comfortable continuous runs — no run/walk needed now</li>
      <li>Week 7: extend Friday run to 3.5 km (longest session)</li>
      <li>Week 8: add 1 × 10 min tempo segment mid-run — "could speak 4 words" effort</li>
      <li>Pace target: 8:00–8:30 min/km on easy runs</li>
    </ul>
  </div>

  <div id="p2-strengthA" class="sub-pane">
    <div class="ex-table-wrap">
      <table>
        <thead><tr><th>Exercise</th><th>Sets × Reps</th><th>Coaching note</th></tr></thead>
        <tbody>
          <tr><td><span class="ex-name">Goblet squat</span><span class="tag tag-str">strength</span></td><td class="reps-cell">3 × 10</td><td>DB held at chest. Safer than back squat for lordosis.</td></tr>
          <tr><td><span class="ex-name">DB split squat</span><span class="tag tag-str">strength</span></td><td class="reps-cell">3 × 8 each</td><td>Corrects right/left asymmetry. Front shin stays vertical.</td></tr>
          <tr><td><span class="ex-name">DB Romanian deadlift</span><span class="tag tag-str">strength</span></td><td class="reps-cell">3 × 10</td><td>Progress to 12–14 kg this phase. Hamstring tension focus.</td></tr>
          <tr><td><span class="ex-name">Hip thrust</span><span class="tag tag-rehab">rehab</span></td><td class="reps-cell">3 × 15</td><td>Shoulders on bench. Most effective APT correction exercise.</td></tr>
          <tr><td><span class="ex-name">Hip abduction (band)</span><span class="tag tag-rehab">rehab</span></td><td class="reps-cell">3 × 15 each</td><td>Side-lying. Essential for knee pain + scoliosis balance.</td></tr>
          <tr><td><span class="ex-name">Single-leg balance</span><span class="tag tag-rehab">rehab</span></td><td class="reps-cell">3 × 30 sec</td><td>Right side priority. Eyes open → eyes closed progression.</td></tr>
          <tr><td><span class="ex-name">Dead bug (tempo)</span><span class="tag tag-core">core</span></td><td class="reps-cell">3 × 10 each</td><td>4 sec lower, 2 sec hold. Significantly harder than phase 1.</td></tr>
        </tbody>
      </table>
    </div>
  </div>

  <div id="p2-strengthB" class="sub-pane">
    <div class="ex-table-wrap">
      <table>
        <thead><tr><th>Exercise</th><th>Sets × Reps</th><th>Coaching note</th></tr></thead>
        <tbody>
          <tr><td><span class="ex-name">DB floor/bench press</span><span class="tag tag-str">strength</span></td><td class="reps-cell">3 × 10</td><td>Neutral grip. Floor press limits ROM if shoulder pain exists.</td></tr>
          <tr><td><span class="ex-name">Chest-supported DB row</span><span class="tag tag-str">strength</span></td><td class="reps-cell">3 × 12</td><td>Squeeze shoulder blades fully at top. 3:1 pull-to-push ratio.</td></tr>
          <tr><td><span class="ex-name">Band face pull + ER</span><span class="tag tag-rehab">rehab</span></td><td class="reps-cell">4 × 15</td><td>Now with external rotation at end. Slow eccentric down.</td></tr>
          <tr><td><span class="ex-name">DB lateral raise</span><span class="tag tag-str">strength</span></td><td class="reps-cell">3 × 12</td><td>No higher than shoulder. No shrug. Light weight always.</td></tr>
          <tr><td><span class="ex-name">Serratus punch (band)</span><span class="tag tag-rehab">rehab</span></td><td class="reps-cell">3 × 12</td><td>Protract scapula at end. Critical for rounded shoulders.</td></tr>
          <tr><td><span class="ex-name">Pallof press</span><span class="tag tag-core">core</span></td><td class="reps-cell">3 × 12 each</td><td>Increase resistance or step further from anchor point.</td></tr>
          <tr><td><span class="ex-name">Side plank (modified)</span><span class="tag tag-core">core</span></td><td class="reps-cell">3 × 20 sec each</td><td>Knee-supported acceptable. Progress to full when ready.</td></tr>
        </tbody>
      </table>
    </div>
  </div>

  <div id="p2-strengthC" class="sub-pane">
    <div class="ex-table-wrap">
      <table>
        <thead><tr><th>Exercise</th><th>Sets × Reps</th><th>Coaching note</th></tr></thead>
        <tbody>
          <tr><td><span class="ex-name">DB step-up</span><span class="tag tag-str">strength</span></td><td class="reps-cell">3 × 10 each</td><td>Use bench. Lead with right leg first — it's weaker. Control descent.</td></tr>
          <tr><td><span class="ex-name">Incline → floor push-up</span><span class="tag tag-str">strength</span></td><td class="reps-cell">3 × 10</td><td>If incline form is solid, try 2–3 floor reps at end of set.</td></tr>
          <tr><td><span class="ex-name">DB single-arm row</span><span class="tag tag-str">strength</span></td><td class="reps-cell">3 × 10 each</td><td>Knee on bench. Full range — retract scapula fully at top.</td></tr>
          <tr><td><span class="ex-name">Farmer carry</span><span class="tag tag-core">core</span></td><td class="reps-cell">3 × 20 m</td><td>Tall spine, brace core. Excellent lateral stability for scoliosis.</td></tr>
          <tr><td><span class="ex-name">Plank with reach</span><span class="tag tag-core">core</span></td><td class="reps-cell">3 × 8 each</td><td>Forearm plank, slowly reach one arm forward. Total control.</td></tr>
          <tr><td><span class="ex-name">Kneeling hip flexor stretch</span><span class="tag tag-mob">mobility</span></td><td class="reps-cell">2 × 60 sec</td><td>Tuck pelvis, feel the stretch deep in front of hip. Core on.</td></tr>
        </tbody>
      </table>
    </div>
  </div>
</section>

<!-- PHASE 3 -->
<section class="section" id="phase3">
  <div class="title-line" style="background: var(--amber);"></div>
  <div class="sec-eyebrow" style="color: var(--amber);">Weeks 9–12</div>
  <h2 class="sec-title">STRENGTHEN</h2>

  <div class="alert alert-green">This is where real change becomes visible. Posture should feel noticeably different. Running is consistent. Now we load properly and chase the body composition shift.</div>

  <div class="inner-tabs">
    <button class="inner-tab active" onclick="showSub('p3', 'schedule')">Schedule</button>
    <button class="inner-tab" onclick="showSub('p3', 'running')">Running</button>
    <button class="inner-tab" onclick="showSub('p3', 'lower')">Lower Body</button>
    <button class="inner-tab" onclick="showSub('p3', 'upper')">Upper Body</button>
  </div>

  <div id="p3-schedule" class="sub-pane active">
    <div class="week-row">
      <div class="day-cell day-combo"><div class="day-name">Mon</div><div class="day-content">Run + Lower A</div></div>
      <div class="day-cell day-str"><div class="day-name">Tue</div><div class="day-content">Upper Push/Pull</div></div>
      <div class="day-cell day-run"><div class="day-name">Wed</div><div class="day-content">Easy Run</div></div>
      <div class="day-cell"><div class="day-name">Thu</div><div class="day-content" style="color:var(--text3)">Posture + Walk</div></div>
      <div class="day-cell day-combo"><div class="day-name">Fri</div><div class="day-content">Run + Full Body</div></div>
      <div class="day-cell"><div class="day-name">Sat</div><div class="day-content" style="color:var(--text3)">Optional walk</div></div>
      <div class="day-cell"><div class="day-name">Sun</div><div class="day-content" style="color:var(--text3)">Full Rest</div></div>
    </div>
    <div class="alert alert-amber" style="margin-top: 4px;">Week 11 is a deload week. Reduce all weights by 40%, drop sets to 2, keep reps same. Runs: 2 × 3 km easy only.</div>
  </div>

  <div id="p3-running" class="sub-pane">
    <div class="stat-row">
      <div class="stat-box"><div class="stat-val">3×</div><div class="stat-label">runs / week</div></div>
      <div class="stat-box"><div class="stat-val">4–5</div><div class="stat-label">km per run</div></div>
      <div class="stat-box"><div class="stat-val">13–15</div><div class="stat-label">km / week total</div></div>
    </div>
    <ul class="rule-list">
      <li>2 × easy aerobic runs at fully conversational pace</li>
      <li>1 × progression run: start easy, last 10–15 min at comfortably hard effort</li>
      <li>Pace target: 7:30–8:00 min/km on easy runs</li>
      <li>Week 11 full deload: 2 runs only, 3 km each, easy pace — non-negotiable</li>
    </ul>
  </div>

  <div id="p3-lower" class="sub-pane">
    <div class="ex-table-wrap">
      <table>
        <thead><tr><th>Exercise</th><th>Sets × Reps</th><th>Coaching note</th></tr></thead>
        <tbody>
          <tr><td><span class="ex-name">Hip thrust (loaded)</span><span class="tag tag-str">strength</span></td><td class="reps-cell">4 × 12</td><td>DB on hips or barbell. Primary APT correction lift. Go heavy.</td></tr>
          <tr><td><span class="ex-name">Bulgarian split squat</span><span class="tag tag-str">strength</span></td><td class="reps-cell">3 × 8 each</td><td>Rear foot on bench. Major hip flexor lengthening effect.</td></tr>
          <tr><td><span class="ex-name">DB Romanian deadlift</span><span class="tag tag-str">strength</span></td><td class="reps-cell">4 × 10</td><td>Progress to 16–18 kg. Focus on hamstring tension, not depth.</td></tr>
          <tr><td><span class="ex-name">Lateral band walk</span><span class="tag tag-rehab">rehab</span></td><td class="reps-cell">3 × 15 each</td><td>Band above knees. Glute med. Key for knee pain prevention.</td></tr>
          <tr><td><span class="ex-name">Single-leg RDL</span><span class="tag tag-str">strength</span></td><td class="reps-cell">3 × 8 each</td><td>Light DB. Right side priority. Balance + posterior chain combo.</td></tr>
          <tr><td><span class="ex-name">Suitcase carry</span><span class="tag tag-core">core</span></td><td class="reps-cell">3 × 30 m each</td><td>One DB only. Lateral trunk stability — excellent for scoliosis.</td></tr>
        </tbody>
      </table>
    </div>
  </div>

  <div id="p3-upper" class="sub-pane">
    <div class="ex-table-wrap">
      <table>
        <thead><tr><th>Exercise</th><th>Sets × Reps</th><th>Coaching note</th></tr></thead>
        <tbody>
          <tr><td><span class="ex-name">DB bench press (neutral)</span><span class="tag tag-str">strength</span></td><td class="reps-cell">4 × 10</td><td>If shoulder is good, move to bench. Neutral grip protects shoulder.</td></tr>
          <tr><td><span class="ex-name">Chest-supported DB row</span><span class="tag tag-str">strength</span></td><td class="reps-cell">4 × 10</td><td>Go heavier. 3:1 pull-to-push ratio maintained always.</td></tr>
          <tr><td><span class="ex-name">Band face pull + ER</span><span class="tag tag-rehab">rehab</span></td><td class="reps-cell">4 × 15</td><td>Every. Single. Session. Non-negotiable for your shoulders.</td></tr>
          <tr><td><span class="ex-name">DB Y-T-W raise (prone)</span><span class="tag tag-rehab">rehab</span></td><td class="reps-cell">3 × 10 each</td><td>Tiny weights. Lower trap + rhomboid activation. Do not skip.</td></tr>
          <tr><td><span class="ex-name">DB lateral raise</span><span class="tag tag-str">strength</span></td><td class="reps-cell">3 × 14</td><td>No shrug. Shoulder-width height max. Aesthetics start here.</td></tr>
          <tr><td><span class="ex-name">Tricep pushdown (band)</span><span class="tag tag-str">strength</span></td><td class="reps-cell">3 × 12</td><td>Elbow-friendly. Complements pressing without shoulder stress.</td></tr>
          <tr><td><span class="ex-name">DB curl + hammer curl</span><span class="tag tag-str">strength</span></td><td class="reps-cell">3 × 12</td><td>Alternate grips. Controlled eccentric is where growth happens.</td></tr>
        </tbody>
      </table>
    </div>
  </div>
</section>

<!-- PHASE 4 -->
<section class="section" id="phase4">
  <div class="title-line" style="background: var(--coral);"></div>
  <div class="sec-eyebrow" style="color: var(--coral);">Weeks 13–16</div>
  <h2 class="sec-title">SUSTAIN</h2>

  <div class="alert alert-green">You've built the foundation. This phase locks in the lifestyle. Weeks 13–14: push and consolidate. Week 15: full deload. Week 16: reflect and plan what's next.</div>

  <div class="stat-row" style="margin-bottom: 28px;">
    <div class="stat-box"><div class="stat-val">5–6</div><div class="stat-label">long run km</div></div>
    <div class="stat-box"><div class="stat-val">18–20</div><div class="stat-label">km / week</div></div>
    <div class="stat-box"><div class="stat-val">18–20</div><div class="stat-label">kg DB on RDL</div></div>
  </div>

  <div class="card">
    <div class="card-label">Consolidated Strength — 2 sessions/week</div>
    <div class="ex-table-wrap" style="margin: 0;">
      <table>
        <thead><tr><th>Exercise</th><th>Sets × Reps</th><th>Coaching note</th></tr></thead>
        <tbody>
          <tr><td><span class="ex-name">Hip thrust (barbell)</span></td><td class="reps-cell">4 × 12</td><td>Heaviest load this phase. APT correction milestone moment.</td></tr>
          <tr><td><span class="ex-name">DB split squat</span></td><td class="reps-cell">3 × 10 each</td><td>Control tempo: 3 sec down. Feel the difference from week 1.</td></tr>
          <tr><td><span class="ex-name">DB Romanian deadlift</span></td><td class="reps-cell">4 × 10</td><td>18–20 kg target. This is a milestone lift — own it.</td></tr>
          <tr><td><span class="ex-name">DB bench press</span></td><td class="reps-cell">3 × 10</td><td>Shoulder should feel genuinely strong by now.</td></tr>
          <tr><td><span class="ex-name">Chest-supported DB row</span></td><td class="reps-cell">4 × 10</td><td>Go heavy. Scapular control should be automatic at this point.</td></tr>
          <tr><td><span class="ex-name">Band face pull</span></td><td class="reps-cell">3 × 15</td><td>Still. Every. Session. It will be in your program forever.</td></tr>
          <tr><td><span class="ex-name">Core circuit</span><span class="tag tag-core">core</span></td><td class="reps-cell">3 rounds</td><td>Plank reach × 8, side plank × 45 sec, dead bug × 10. Rotate.</td></tr>
        </tbody>
      </table>
    </div>
  </div>

  <div class="card">
    <div class="card-label">Running structure — weeks 13–16</div>
    <ul class="rule-list">
      <li>Long run (Sun or Sat): 5–6 km easy — this is your new identity, protect it</li>
      <li>Mid-week: 3–4 km with 10 min fartlek (speed bursts purely by feel)</li>
      <li>Short run: 3 km easy recovery pace</li>
      <li>Week 15: full deload — 2 × 20 min easy jogs only, no tempo, no effort</li>
    </ul>
  </div>
</section>

<!-- PROTOCOLS -->
<section class="section" id="protocols">
  <div class="title-line"></div>
  <div class="sec-eyebrow">Non-training days</div>
  <h2 class="sec-title">DAILY PROTOCOLS</h2>

  <div class="card">
    <div class="card-label">Daily posture protocol — 10–12 min · every non-training day</div>
    <p style="margin-bottom: 20px;">Morning or lunchtime preferred. If you do nothing else on a rest day, do this. It compounds powerfully over 4 months.</p>
    <div class="proto-block teal">
      <h4>Block 1 — Spine & thoracic mobility (3–4 min)</h4>
      <p>Cat-cow × 10 · Thoracic rotation in 90/90 × 10 each · Thread-the-needle × 8 each · Child's pose with lat reach × 30 sec each</p>
    </div>
    <div class="proto-block blue">
      <h4>Block 2 — Hip flexor & glute activation (3–4 min)</h4>
      <p>Kneeling hip flexor stretch + posterior tilt × 60 sec each · Glute bridge with 2 sec hold × 2 × 10 · Clamshell (no band) × 15 each</p>
    </div>
    <div class="proto-block amber">
      <h4>Block 3 — Shoulder & neck (3–4 min)</h4>
      <p>Chin tuck against wall × 3 × 10 (3 sec hold) · Band pull-apart × 2 × 15 · Doorway pec stretch × 2 × 30 sec · Neck side bend × 5 each, slow</p>
    </div>
  </div>

  <div class="card">
    <div class="card-label">Hourly desk reset — 60 sec · every hour of work</div>
    <p style="margin-bottom: 16px;">Set a phone alarm labeled "POSTURE" every hour of your workday. Non-negotiable habit.</p>
    <ul class="rule-list">
      <li>Stand up — do 5 chin tucks against wall or headrest</li>
      <li>10 shoulder rolls backward, slow and deliberate</li>
      <li>Squeeze glutes hard for 5 sec × 3 while standing (releases hip flexors)</li>
      <li>30 sec standing hip flexor lean — shift weight forward gently</li>
    </ul>
  </div>

  <div class="card">
    <div class="card-label">Before-bed protocol — 5 min · optional but powerful</div>
    <ul class="rule-list">
      <li>3 × 10 glute bridges — releases hip flexors shortened all day from sitting</li>
      <li>5 × 5 diaphragmatic breaths (belly rises, not chest) — resets the nervous system after stress</li>
      <li>90/90 hip stretch × 60 sec each side</li>
      <li>Supine thoracic stretch over rolled towel × 90 sec</li>
    </ul>
  </div>
</section>

<!-- RULES -->
<section class="section" id="rules">
  <div class="title-line" style="background: var(--purple);"></div>
  <div class="sec-eyebrow">System design</div>
  <h2 class="sec-title">RULES & RECOVERY</h2>

  <div class="two-col">
    <div class="card">
      <div class="card-label">Progression rules</div>
      <ul class="rule-list">
        <li>Add weight only when all sets and reps are completed with clean form — never before</li>
        <li>Upper body weight jump: 1–2 kg at a time</li>
        <li>Lower body weight jump: 2–4 kg at a time</li>
        <li>If pain appears: drop weight 20%, fix form, add face pulls</li>
        <li>Never increase run distance AND intensity in the same week</li>
        <li>10% rule: weekly mileage increase never exceeds 10%</li>
        <li>Core: increase duration before difficulty (30 sec plank before variations)</li>
      </ul>
    </div>
    <div class="card">
      <div class="card-label">Recovery non-negotiables</div>
      <ul class="rule-list">
        <li>7+ hours sleep — non-negotiable for fat loss and muscle recovery</li>
        <li>2.5–3 L water daily — stiffness is often dehydration</li>
        <li>After strength: 5 min walk + 5 min light stretch — never skip cooldown</li>
        <li>Foam roll priority: thoracic spine, hip flexors, glutes, calves pre-run</li>
        <li>5 min slow nasal breathing after stressful days — reduces cortisol measurably</li>
        <li>Alcohol: limit to 2–3 occasions/week max (disrupts sleep architecture)</li>
      </ul>
    </div>
  </div>

  <div class="card">
    <div class="card-label">Pain management substitutions</div>
    <div class="ex-table-wrap" style="margin: 0;">
      <table>
        <thead><tr><th>Pain location</th><th>Substitute</th></tr></thead>
        <tbody>
          <tr><td>Lower back during RDL</td><td style="color: var(--accent);">Glute bridge + hamstring curl with band</td></tr>
          <tr><td>Shoulder during press</td><td style="color: var(--accent);">Floor press with neutral grip, reduce range of motion</td></tr>
          <tr><td>Knee during split squat</td><td style="color: var(--accent);">Step-up on bench or box squat</td></tr>
          <tr><td>Neck during plank</td><td style="color: var(--accent);">Dead bug only until neck resolves</td></tr>
          <tr><td>Scoliosis lateral flare</td><td style="color: var(--accent);">Stop rotation work; suitcase carry light; see physio</td></tr>
          <tr><td>Running knee pain</td><td style="color: var(--accent);">Replace run with 30 min low-incline walk; check cadence</td></tr>
        </tbody>
      </table>
    </div>
  </div>

  <div class="card">
    <div class="card-label">High-stress / bad week protocol</div>
    <div class="alert alert-amber" style="margin-bottom: 16px;">Stressful weeks happen. This is not the time to push — this is the time to use the plan as designed.</div>
    <ul class="rule-list">
      <li>Execute the minimum viable week — it counts, it compounds, it preserves the habit</li>
      <li>Drop intensity to 60% — same exercises, lighter weight, shorter runs</li>
      <li>Prioritize sleep over extra training — recovery IS training</li>
      <li>Daily posture protocol counts as a "training day" psychologically — use it</li>
      <li>No guilt: missing 1–2 days is normal, missing 2 weeks is a pattern to address directly</li>
      <li>After a bad week: start the next fresh at the same phase — never "catch up"</li>
    </ul>
  </div>
</section>

<!-- NUTRITION -->
<section class="section" id="nutrition">
  <div class="title-line" style="background: var(--amber);"></div>
  <div class="sec-eyebrow">Fat loss without restriction</div>
  <h2 class="sec-title">NUTRITION</h2>

  <div class="stat-row" style="margin-bottom: 28px;">
    <div class="stat-box"><div class="stat-val">200–300</div><div class="stat-label">kcal daily deficit</div></div>
    <div class="stat-box"><div class="stat-val">130–140g</div><div class="stat-label">protein / day</div></div>
    <div class="stat-box"><div class="stat-val">0.5–0.7</div><div class="stat-label">kg loss / week</div></div>
  </div>

  <div class="alert alert-green">The goal is a 200–300 kcal daily deficit — not a crash diet. Fat loss from a stressed desk worker requires managing cortisol as much as calories. Slower loss = more muscle preserved.</div>

  <div class="card">
    <div class="card-label">Daily meal structure</div>
    <div class="proto-block">
      <h4>Meal 1 — Breakfast (8–9 AM)</h4>
      <p>3–4 eggs + vegetables / Greek yogurt + fruit + seeds. High protein start = fewer cravings all day. This is your most important meal for the plan.</p>
    </div>
    <div class="proto-block blue">
      <h4>Meal 2 — Lunch (12–1 PM)</h4>
      <p>Meat or fish + large salad or cooked veg + complex carb (rice, potato). Avoid ultra-processed lunch options on desk days.</p>
    </div>
    <div class="proto-block amber">
      <h4>Meal 3 — Dinner (7–8 PM)</h4>
      <p>Lean protein + vegetables + moderate carbs. Slightly smaller portion on non-training days.</p>
    </div>
    <div class="proto-block coral">
      <h4>Post-training (within 60 min)</h4>
      <p>20–30 g protein: cottage cheese, protein shake, or chicken/turkey. Only needed on strength days.</p>
    </div>
  </div>

  <div class="card">
    <div class="card-label">Belly fat — specific factors</div>
    <ul class="rule-list">
      <li>Belly fat at 30 with desk job = cortisol + insulin + poor sleep — this program addresses all three simultaneously</li>
      <li>Butter is fine in moderation — the problem is total calorie excess, not butter specifically</li>
      <li>Reduce refined sugar and ultra-processed snacks — these spike insulin and direct fat storage to the abdomen</li>
      <li>Eating after 9 PM: if hungry, choose protein-only option — cottage cheese, boiled eggs</li>
      <li>Add fibre (vegetables, oats, legumes) and reduce dairy if bloating is present</li>
      <li>Alcohol: most impactful single dietary change — increases belly fat via cortisol elevation and empty calories</li>
      <li>Track intake for 2 weeks with Cronometer or MyFitnessPal — awareness only, not obsession</li>
    </ul>
  </div>
</section>

<footer>
  <span>Fix Body First · 4-Month Program</span>
  <span>Male 30 · 175 cm · 85 kg · Scoliosis-Aware Design</span>
</footer>

<script>
  function showSection(id) {
    document.querySelectorAll('.section').forEach(s => s.classList.remove('active'));
    document.getElementById(id).classList.add('active');
    document.querySelectorAll('.nav-btn').forEach(b => b.classList.remove('active'));
    event.target.classList.add('active');
    window.scrollTo({ top: document.querySelector('nav').offsetTop, behavior: 'smooth' });
  }

  function showSub(phase, sub) {
    const paneId = phase + '-' + sub;
    const section = document.getElementById(phase === 'p1' ? 'phase1' : phase === 'p2' ? 'phase2' : phase === 'p3' ? 'phase3' : 'phase4');
    section.querySelectorAll('.sub-pane').forEach(p => p.classList.remove('active'));
    section.querySelectorAll('.inner-tab').forEach(t => t.classList.remove('active'));
    document.getElementById(paneId).classList.add('active');
    event.target.classList.add('active');
  }
</script>
</body>
</html>
