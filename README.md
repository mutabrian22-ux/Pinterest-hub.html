
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>Mutax Home & Style — Affiliate Hub</title>
<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&display=swap" rel="stylesheet"/>
<link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css" rel="stylesheet"/>
<style>
  :root {
    --pinterest: #2563eb;
    --pinterest-dark: #1d4ed8;
    --pinterest-light: #eff6ff;
    --bg: #f5f5f5;
    --card: #ffffff;
    --text: #111827;
    --muted: #6b7280;
    --border: #e5e7eb;
    --green: #10b981;
    --blue: #3b82f6;
    --purple: #8b5cf6;
    --orange: #f59e0b;
    --sidebar-w: 240px;
  }
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body { font-family: 'Inter', sans-serif; background: var(--bg); color: var(--text); display: flex; min-height: 100vh; }

  /* SIDEBAR */
  .sidebar {
    width: var(--sidebar-w); background: #fff; border-right: 1px solid var(--border);
    display: flex; flex-direction: column; position: fixed; height: 100vh; z-index: 100;
  }
  .sidebar-logo {
    padding: 20px; display: flex; align-items: center; gap: 10px;
    border-bottom: 1px solid var(--border);
  }
  .sidebar-logo .logo-icon {
    width: 36px; height: 36px; background: linear-gradient(135deg, #2563eb, #7c3aed); border-radius: 10px;
    display: flex; align-items: center; justify-content: center; color: white; font-size: 18px; font-weight: 800;
  }
  .sidebar-logo span { font-weight: 800; font-size: 15px; color: var(--text); }
  .sidebar-logo small { display: block; font-size: 11px; color: var(--muted); font-weight: 400; }
  .nav { flex: 1; padding: 16px 0; overflow-y: auto; }
  .nav-section { padding: 6px 16px 4px; font-size: 10px; font-weight: 700; color: var(--muted); text-transform: uppercase; letter-spacing: 0.8px; }
  .nav-item {
    display: flex; align-items: center; gap: 10px; padding: 10px 20px; cursor: pointer;
    font-size: 13.5px; font-weight: 500; color: var(--muted); border-radius: 0; transition: all 0.15s;
    border-left: 3px solid transparent;
  }
  .nav-item:hover { background: var(--pinterest-light); color: var(--pinterest); }
  .nav-item.active { background: var(--pinterest-light); color: var(--pinterest); border-left-color: var(--pinterest); font-weight: 600; }
  .nav-item i { width: 16px; text-align: center; font-size: 14px; }
  .sidebar-footer { padding: 16px; border-top: 1px solid var(--border); font-size: 12px; color: var(--muted); }
  .sidebar-footer .avatar { width: 32px; height: 32px; border-radius: 50%; background: linear-gradient(135deg, #2563eb, #7c3aed); color: white; display: flex; align-items: center; justify-content: center; font-weight: 700; font-size: 13px; }

  /* MAIN */
  .main { margin-left: var(--sidebar-w); flex: 1; display: flex; flex-direction: column; min-height: 100vh; }
  .topbar {
    background: #fff; border-bottom: 1px solid var(--border); padding: 14px 28px;
    display: flex; align-items: center; justify-content: space-between; position: sticky; top: 0; z-index: 50;
  }
  .topbar h1 { font-size: 18px; font-weight: 700; }
  .topbar .topbar-right { display: flex; gap: 10px; align-items: center; }
  .btn { padding: 8px 16px; border-radius: 8px; border: none; cursor: pointer; font-size: 13px; font-weight: 600; transition: all 0.15s; display: inline-flex; align-items: center; gap: 6px; }
  .btn-primary { background: var(--pinterest); color: white; }
  .btn-primary:hover { background: var(--pinterest-dark); }
  .btn-outline { background: white; color: var(--text); border: 1px solid var(--border); }
  .btn-outline:hover { background: var(--bg); }
  .btn-green { background: var(--green); color: white; }
  .btn-green:hover { filter: brightness(0.9); }
  .content { padding: 28px; flex: 1; }
  .page { display: none; }
  .page.active { display: block; }

  /* CARDS */
  .card { background: var(--card); border-radius: 12px; border: 1px solid var(--border); padding: 20px; }
  .card-title { font-size: 14px; font-weight: 700; margin-bottom: 16px; display: flex; align-items: center; justify-content: space-between; }

  /* STATS GRID */
  .stats-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 16px; margin-bottom: 24px; }
  .stat-card { background: var(--card); border-radius: 12px; border: 1px solid var(--border); padding: 20px; }
  .stat-card .stat-icon { width: 40px; height: 40px; border-radius: 10px; display: flex; align-items: center; justify-content: center; font-size: 18px; margin-bottom: 12px; }
  .stat-card .stat-value { font-size: 26px; font-weight: 800; }
  .stat-card .stat-label { font-size: 12px; color: var(--muted); margin-top: 2px; }
  .stat-card .stat-change { font-size: 12px; font-weight: 600; margin-top: 6px; }
  .stat-change.up { color: var(--green); }
  .stat-change.down { color: var(--pinterest); }

  /* GRID 2-COL */
  .grid-2 { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; margin-bottom: 24px; }
  .grid-3 { display: grid; grid-template-columns: 1fr 1fr 1fr; gap: 16px; margin-bottom: 24px; }

  /* TABLE */
  table { width: 100%; border-collapse: collapse; font-size: 13px; }
  th { text-align: left; padding: 10px 12px; font-size: 11px; font-weight: 700; color: var(--muted); text-transform: uppercase; letter-spacing: 0.5px; border-bottom: 1px solid var(--border); }
  td { padding: 12px 12px; border-bottom: 1px solid var(--border); vertical-align: middle; }
  tr:last-child td { border-bottom: none; }
  tr:hover td { background: #fafafa; }
  .badge { display: inline-block; padding: 3px 9px; border-radius: 20px; font-size: 11px; font-weight: 600; }
  .badge-green { background: #d1fae5; color: #065f46; }
  .badge-orange { background: #fef3c7; color: #92400e; }
  .badge-blue { background: #dbeafe; color: #1e40af; }
  .badge-red { background: #fee2e2; color: #991b1b; }
  .badge-purple { background: #ede9fe; color: #5b21b6; }
  .badge-gray { background: #f3f4f6; color: #374151; }

  /* PIN CARD GRID */
  .pin-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(200px, 1fr)); gap: 16px; margin-bottom: 24px; }
  .pin-card { background: var(--card); border-radius: 12px; border: 1px solid var(--border); overflow: hidden; transition: box-shadow 0.15s; }
  .pin-card:hover { box-shadow: 0 4px 20px rgba(0,0,0,0.1); }
  .pin-img { height: 140px; display: flex; align-items: center; justify-content: center; font-size: 40px; }
  .pin-body { padding: 12px; }
  .pin-title { font-size: 13px; font-weight: 600; margin-bottom: 6px; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
  .pin-stats { display: flex; gap: 10px; font-size: 11px; color: var(--muted); }
  .pin-stat { display: flex; align-items: center; gap: 3px; }

  /* CALENDAR */
  .calendar-grid { display: grid; grid-template-columns: repeat(7, 1fr); gap: 4px; }
  .cal-header { font-size: 11px; font-weight: 700; text-align: center; color: var(--muted); padding: 4px; }
  .cal-day { min-height: 80px; border-radius: 8px; border: 1px solid var(--border); padding: 6px; font-size: 11px; cursor: pointer; transition: background 0.1s; }
  .cal-day:hover { background: var(--pinterest-light); }
  .cal-day .day-num { font-weight: 700; margin-bottom: 4px; font-size: 12px; }
  .cal-day.today { border-color: var(--pinterest); background: var(--pinterest-light); }
  .cal-event { background: #2563eb; color: white; border-radius: 4px; padding: 2px 5px; font-size: 10px; margin-bottom: 2px; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
  .cal-event.affiliate { background: var(--green); }
  .cal-event.idea { background: var(--blue); }

  /* AFFILIATE TABLE */
  .link-copy { cursor: pointer; color: var(--blue); font-size: 11px; }
  .progress-bar { height: 6px; background: var(--border); border-radius: 3px; overflow: hidden; margin-top: 4px; }
  .progress-fill { height: 100%; background: #2563eb; border-radius: 3px; }

  /* AI CAPTION */
  .caption-box { background: var(--bg); border-radius: 8px; padding: 14px; font-size: 13px; line-height: 1.6; border: 1px solid var(--border); margin-top: 10px; }
  .caption-tags { display: flex; flex-wrap: wrap; gap: 6px; margin-top: 10px; }
  .tag { background: #eff6ff; color: #2563eb; padding: 3px 10px; border-radius: 20px; font-size: 12px; font-weight: 500; }

  /* MODAL */
  .modal-overlay { display: none; position: fixed; inset: 0; background: rgba(0,0,0,0.4); z-index: 999; align-items: center; justify-content: center; }
  .modal-overlay.open { display: flex; }
  .modal { background: white; border-radius: 16px; padding: 28px; width: 480px; max-width: 95vw; max-height: 90vh; overflow-y: auto; }
  .modal h2 { font-size: 18px; font-weight: 700; margin-bottom: 20px; }
  .form-group { margin-bottom: 16px; }
  label { font-size: 13px; font-weight: 600; display: block; margin-bottom: 6px; }
  input, select, textarea { width: 100%; padding: 10px 12px; border: 1px solid var(--border); border-radius: 8px; font-size: 13px; font-family: inherit; outline: none; transition: border-color 0.15s; }
  input:focus, select:focus, textarea:focus { border-color: var(--pinterest); }
  textarea { resize: vertical; min-height: 80px; }

  /* NICHE */
  .niche-card { background: var(--card); border-radius: 12px; border: 1px solid var(--border); padding: 16px; }
  .niche-name { font-weight: 700; font-size: 14px; margin-bottom: 8px; }
  .niche-metric { display: flex; justify-content: space-between; font-size: 12px; padding: 4px 0; border-bottom: 1px solid var(--border); }
  .niche-metric:last-child { border-bottom: none; }
  .competitor-row { display: flex; align-items: center; gap: 12px; padding: 12px 0; border-bottom: 1px solid var(--border); }
  .comp-avatar { width: 36px; height: 36px; border-radius: 50%; display: flex; align-items: center; justify-content: center; font-weight: 700; font-size: 14px; color: white; }

  /* TOAST */
  .toast { position: fixed; bottom: 24px; right: 24px; background: #111; color: white; padding: 12px 20px; border-radius: 10px; font-size: 13px; z-index: 9999; transform: translateY(80px); opacity: 0; transition: all 0.3s; pointer-events: none; }
  .toast.show { transform: translateY(0); opacity: 1; }

  /* Scrollbar */
  ::-webkit-scrollbar { width: 6px; }
  ::-webkit-scrollbar-track { background: transparent; }
  ::-webkit-scrollbar-thumb { background: #d1d5db; border-radius: 3px; }

  /* RESPONSIVE */
  @media (max-width: 900px) {
    .stats-grid { grid-template-columns: repeat(2, 1fr); }
    .grid-2, .grid-3 { grid-template-columns: 1fr; }
  }
</style>
</head>
<body>

<!-- SIDEBAR -->
<aside class="sidebar">
  <div class="sidebar-logo">
    <div class="logo-icon">M</div>
    <div><span>Mutax Home & Style</span><small>Affiliate Hub</small></div>
  </div>
  <nav class="nav">
    <div class="nav-section">Overview</div>
    <div class="nav-item active" onclick="showPage('dashboard')"><i class="fas fa-chart-pie"></i> Dashboard</div>
    <div class="nav-section">Content</div>
    <div class="nav-item" onclick="showPage('pins')"><i class="fab fa-pinterest-p"></i> My Pins</div>
    <div class="nav-item" onclick="showPage('calendar')"><i class="fas fa-calendar-alt"></i> Content Calendar</div>
    <div class="nav-section">Monetization</div>
    <div class="nav-item" onclick="showPage('links')"><i class="fas fa-link"></i> Affiliate Links</div>
    <div class="nav-item" onclick="showPage('earnings')"><i class="fas fa-dollar-sign"></i> Earnings</div>
    <div class="nav-section">Growth</div>
    <div class="nav-item" onclick="showPage('niche')"><i class="fas fa-search"></i> Niche Research</div>
    <div class="nav-item" onclick="showPage('ai')"><i class="fas fa-robot"></i> AI Captions</div>
    <div class="nav-section">Profile</div>
    <div class="nav-item" onclick="showPage('about')"><i class="fas fa-user"></i> About Me</div>
  </nav>
  <div class="sidebar-footer">
    <div style="display:flex;align-items:center;gap:10px;">
      <div class="avatar">M</div>
      <div><div style="font-weight:600;font-size:13px;color:var(--text)">@mutaxsaffiliates</div><div>Home Decor & Lifestyle</div></div>
    </div>
  </div>
</aside>

<!-- MAIN -->
<main class="main">
  <header class="topbar">
    <h1 id="page-title">Dashboard</h1>
    <div class="topbar-right">
      <div style="display:flex;flex-direction:column;line-height:1.3"><span style="font-size:14px;font-weight:800;background:linear-gradient(135deg,#2563eb,#7c3aed);-webkit-background-clip:text;-webkit-text-fill-color:transparent">Mutax Home & Style</span><span style="font-size:11px;color:var(--muted)">@mutaxsaffiliates · Home Decor & Lifestyle</span></div>
      <span style="font-size:12px;color:var(--muted)"><i class="fas fa-circle" style="color:var(--green);font-size:9px"></i> Live</span>
      <button class="btn btn-outline" onclick="showModal('add-pin-modal')"><i class="fas fa-plus"></i> Add Pin</button>
      <button class="btn btn-primary" onclick="showModal('add-link-modal')"><i class="fas fa-link"></i> Add Link</button>
    </div>
  </header>

  <!-- ============= DASHBOARD ============= -->
  <div class="content">
  <div id="page-dashboard" class="page active">
    <div class="stats-grid">
      <div class="stat-card">
        <div class="stat-icon" style="background:#ffeef0;color:var(--pinterest)"><i class="fas fa-eye"></i></div>
        <div class="stat-value">248,312</div>
        <div class="stat-label">Monthly Impressions</div>
        <div class="stat-change up"><i class="fas fa-arrow-up"></i> 18.4% vs last month</div>
      </div>
      <div class="stat-card">
        <div class="stat-icon" style="background:#d1fae5;color:var(--green)"><i class="fas fa-mouse-pointer"></i></div>
        <div class="stat-value">14,721</div>
        <div class="stat-label">Total Clicks</div>
        <div class="stat-change up"><i class="fas fa-arrow-up"></i> 9.2% vs last month</div>
      </div>
      <div class="stat-card">
        <div class="stat-icon" style="background:#dbeafe;color:var(--blue)"><i class="fas fa-bookmark"></i></div>
        <div class="stat-value">6,884</div>
        <div class="stat-label">Total Saves</div>
        <div class="stat-change up"><i class="fas fa-arrow-up"></i> 22.1% vs last month</div>
      </div>
      <div class="stat-card">
        <div class="stat-icon" style="background:#fef3c7;color:var(--orange)"><i class="fas fa-dollar-sign"></i></div>
        <div class="stat-value">$1,847</div>
        <div class="stat-label">Monthly Revenue</div>
        <div class="stat-change up"><i class="fas fa-arrow-up"></i> 31.6% vs last month</div>
      </div>
    </div>

    <div class="grid-2">
      <div class="card">
        <div class="card-title">Revenue Over Time <span style="font-size:12px;color:var(--muted)">Last 6 months</span></div>
        <canvas id="revenueChart" height="200"></canvas>
      </div>
      <div class="card">
        <div class="card-title">Traffic Sources</div>
        <canvas id="trafficChart" height="200"></canvas>
      </div>
    </div>

    <div class="grid-2">
      <div class="card">
        <div class="card-title">Top Performing Pins</div>
        <table>
          <thead><tr><th>Pin</th><th>Impressions</th><th>Clicks</th><th>Revenue</th></tr></thead>
          <tbody>
            <tr><td>🏠 Cozy Home Decor Guide</td><td>42,810</td><td>2,340</td><td><strong>$312</strong></td></tr>
            <tr><td>👗 Fall Fashion Essentials</td><td>38,100</td><td>1,980</td><td><strong>$267</strong></td></tr>
            <tr><td>🍽 Kitchen Must-Haves 2024</td><td>29,400</td><td>1,620</td><td><strong>$218</strong></td></tr>
            <tr><td>💻 Work From Home Setup</td><td>24,700</td><td>1,400</td><td><strong>$189</strong></td></tr>
            <tr><td>🌿 Natural Skincare Routine</td><td>18,200</td><td>1,100</td><td><strong>$143</strong></td></tr>
          </tbody>
        </table>
      </div>
      <div class="card">
        <div class="card-title">Upcoming Scheduled Pins</div>
        <table>
          <thead><tr><th>Pin Title</th><th>Date</th><th>Status</th></tr></thead>
          <tbody>
            <tr><td>Holiday Gift Guide 2024</td><td>May 15</td><td><span class="badge badge-orange">Scheduled</span></td></tr>
            <tr><td>Winter Wardrobe Picks</td><td>May 17</td><td><span class="badge badge-orange">Scheduled</span></td></tr>
            <tr><td>Budget Home Office Ideas</td><td>May 18</td><td><span class="badge badge-blue">Draft</span></td></tr>
            <tr><td>Top Amazon Kitchen Finds</td><td>May 20</td><td><span class="badge badge-orange">Scheduled</span></td></tr>
            <tr><td>Self-Care Gift Basket Ideas</td><td>May 22</td><td><span class="badge badge-blue">Draft</span></td></tr>
          </tbody>
        </table>
      </div>
    </div>
  </div>

  <!-- ============= PINS ============= -->
  <div id="page-pins" class="page">
    <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:20px;">
      <div style="display:flex;gap:8px;">
        <button class="btn btn-outline" onclick="filterPins('all')" id="filter-all" style="background:var(--pinterest);color:white;">All Pins</button>
        <button class="btn btn-outline" onclick="filterPins('top')">Top Performers</button>
        <button class="btn btn-outline" onclick="filterPins('scheduled')">Scheduled</button>
      </div>
      <input type="text" placeholder="🔍 Search pins..." style="width:220px;" oninput="searchPins(this.value)"/>
    </div>
    <div class="pin-grid" id="pin-grid">
      <!-- pins injected by JS -->
    </div>
  </div>

  <!-- ============= CALENDAR ============= -->
  <div id="page-calendar" class="page">
    <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:20px;">
      <div style="display:flex;align-items:center;gap:12px;">
        <button class="btn btn-outline" onclick="changeMonth(-1)"><i class="fas fa-chevron-left"></i></button>
        <h2 id="cal-month-label" style="font-size:18px;font-weight:700;min-width:160px;text-align:center"></h2>
        <button class="btn btn-outline" onclick="changeMonth(1)"><i class="fas fa-chevron-right"></i></button>
      </div>
      <button class="btn btn-primary" onclick="showModal('schedule-modal')"><i class="fas fa-plus"></i> Schedule Pin</button>
    </div>
    <div class="card" style="padding:16px;">
      <div class="calendar-grid" id="cal-grid"></div>
    </div>
    <div class="card" style="margin-top:16px;">
      <div class="card-title">Upcoming This Month</div>
      <table>
        <thead><tr><th>Date</th><th>Pin</th><th>Board</th><th>Type</th><th>Status</th></tr></thead>
        <tbody id="schedule-table"></tbody>
      </table>
    </div>
  </div>

  <!-- ============= LINKS ============= -->
  <div id="page-links" class="page">
    <div style="margin-bottom:20px;display:flex;gap:10px;flex-wrap:wrap;">
      <div class="stat-card" style="flex:1;min-width:150px;padding:16px;">
        <div class="stat-label">Active Links</div>
        <div class="stat-value" style="font-size:22px">24</div>
      </div>
      <div class="stat-card" style="flex:1;min-width:150px;padding:16px;">
        <div class="stat-label">Total Clicks</div>
        <div class="stat-value" style="font-size:22px">14,721</div>
      </div>
      <div class="stat-card" style="flex:1;min-width:150px;padding:16px;">
        <div class="stat-label">Conversion Rate</div>
        <div class="stat-value" style="font-size:22px">3.8%</div>
      </div>
      <div class="stat-card" style="flex:1;min-width:150px;padding:16px;">
        <div class="stat-label">Total Earned</div>
        <div class="stat-value" style="font-size:22px;color:var(--green)">$1,847</div>
      </div>
    </div>
    <div class="card">
      <div class="card-title">Affiliate Links Manager
        <button class="btn btn-primary btn-sm" style="font-size:12px;padding:6px 12px;" onclick="showModal('add-link-modal')"><i class="fas fa-plus"></i> Add Link</button>
      </div>
      <table id="links-table">
        <thead><tr><th>Product</th><th>Category</th><th>Affiliate Link</th><th>Clicks</th><th>Conv. %</th><th>Earned</th><th>Status</th><th></th></tr></thead>
        <tbody id="links-tbody"></tbody>
      </table>
    </div>
  </div>

  <!-- ============= EARNINGS ============= -->
  <div id="page-earnings" class="page">
    <div class="stats-grid">
      <div class="stat-card">
        <div class="stat-icon" style="background:#fef3c7;color:var(--orange)"><i class="fas fa-dollar-sign"></i></div>
        <div class="stat-value">$1,847</div>
        <div class="stat-label">This Month</div>
        <div class="stat-change up"><i class="fas fa-arrow-up"></i> 31.6%</div>
      </div>
      <div class="stat-card">
        <div class="stat-icon" style="background:#d1fae5;color:var(--green)"><i class="fas fa-chart-line"></i></div>
        <div class="stat-value">$9,412</div>
        <div class="stat-label">Year to Date</div>
        <div class="stat-change up"><i class="fas fa-arrow-up"></i> 42.3%</div>
      </div>
      <div class="stat-card">
        <div class="stat-icon" style="background:#ede9fe;color:var(--purple)"><i class="fas fa-percentage"></i></div>
        <div class="stat-value">3.8%</div>
        <div class="stat-label">Avg Commission Rate</div>
        <div class="stat-change up"><i class="fas fa-arrow-up"></i> 0.4%</div>
      </div>
      <div class="stat-card">
        <div class="stat-icon" style="background:#dbeafe;color:var(--blue)"><i class="fas fa-calendar-check"></i></div>
        <div class="stat-value">$1,404</div>
        <div class="stat-label">Pending Payment</div>
        <div class="stat-change" style="color:var(--muted)">Next payout: Jun 1</div>
      </div>
    </div>
    <div class="grid-2">
      <div class="card">
        <div class="card-title">Monthly Earnings Breakdown</div>
        <canvas id="earningsChart" height="220"></canvas>
      </div>
      <div class="card">
        <div class="card-title">Earnings by Category</div>
        <canvas id="categoryChart" height="220"></canvas>
      </div>
    </div>
    <div class="card">
      <div class="card-title">Transaction History</div>
      <table>
        <thead><tr><th>Date</th><th>Product</th><th>Category</th><th>Sale Amount</th><th>Commission</th><th>Status</th></tr></thead>
        <tbody>
          <tr><td>May 12</td><td>Instant Pot Duo 7-in-1</td><td>Kitchen</td><td>$89.99</td><td><strong>$3.60</strong></td><td><span class="badge badge-green">Paid</span></td></tr>
          <tr><td>May 11</td><td>Ring Video Doorbell</td><td>Smart Home</td><td>$99.99</td><td><strong>$4.00</strong></td><td><span class="badge badge-green">Paid</span></td></tr>
          <tr><td>May 11</td><td>Levi's Skinny Jeans</td><td>Fashion</td><td>$59.99</td><td><strong>$2.40</strong></td><td><span class="badge badge-green">Paid</span></td></tr>
          <tr><td>May 10</td><td>Echo Dot (5th Gen)</td><td>Electronics</td><td>$49.99</td><td><strong>$1.99</strong></td><td><span class="badge badge-orange">Pending</span></td></tr>
          <tr><td>May 10</td><td>Casaluna Linen Duvet</td><td>Home Decor</td><td>$119.00</td><td><strong>$5.95</strong></td><td><span class="badge badge-orange">Pending</span></td></tr>
          <tr><td>May 9</td><td>Ninja Blender</td><td>Kitchen</td><td>$79.99</td><td><strong>$3.20</strong></td><td><span class="badge badge-green">Paid</span></td></tr>
          <tr><td>May 8</td><td>Revlon Blow Dryer Brush</td><td>Beauty</td><td>$44.99</td><td><strong>$1.80</strong></td><td><span class="badge badge-green">Paid</span></td></tr>
        </tbody>
      </table>
    </div>
  </div>

  <!-- ============= NICHE RESEARCH ============= -->
  <div id="page-niche" class="page">
    <div class="card" style="margin-bottom:20px;">
      <div class="card-title">Niche & Keyword Explorer</div>
      <div style="display:flex;gap:10px;">
        <input type="text" id="niche-input" placeholder="Enter a keyword or niche (e.g. home decor, fashion, kitchen)" style="flex:1"/>
        <button class="btn btn-primary" onclick="analyzeNiche()"><i class="fas fa-search"></i> Analyze</button>
      </div>
      <div id="niche-results" style="margin-top:16px;display:none;">
        <div class="grid-3" id="niche-cards"></div>
      </div>
    </div>
    <div class="grid-2">
      <div class="card">
        <div class="card-title">🔥 Trending Pinterest Niches</div>
        <table>
          <thead><tr><th>Niche</th><th>Trend</th><th>Competition</th><th>Avg CPC</th></tr></thead>
          <tbody>
            <tr><td>🏠 Home Decor</td><td><span class="badge badge-green">↑ Hot</span></td><td><span class="badge badge-orange">Medium</span></td><td>$0.85</td></tr>
            <tr><td>👗 Fashion & Style</td><td><span class="badge badge-green">↑ Hot</span></td><td><span class="badge badge-red">High</span></td><td>$1.20</td></tr>
            <tr><td>🍽 Food & Recipes</td><td><span class="badge badge-blue">→ Stable</span></td><td><span class="badge badge-red">High</span></td><td>$0.60</td></tr>
            <tr><td>🌿 Wellness & Beauty</td><td><span class="badge badge-green">↑ Rising</span></td><td><span class="badge badge-orange">Medium</span></td><td>$1.10</td></tr>
            <tr><td>💻 Tech & Gadgets</td><td><span class="badge badge-green">↑ Rising</span></td><td><span class="badge badge-orange">Medium</span></td><td>$1.45</td></tr>
            <tr><td>🎨 DIY & Crafts</td><td><span class="badge badge-blue">→ Stable</span></td><td><span class="badge badge-green">Low</span></td><td>$0.55</td></tr>
          </tbody>
        </table>
      </div>
      <div class="card">
        <div class="card-title">👀 Competitor Tracker</div>
        <div id="competitor-list">
          <div class="competitor-row">
            <div class="comp-avatar" style="background:var(--pinterest)">A</div>
            <div style="flex:1">
              <div style="font-weight:600;font-size:13px">@affiliatequeen</div>
              <div style="font-size:11px;color:var(--muted)">1.2M followers · Home Decor</div>
              <div class="progress-bar"><div class="progress-fill" style="width:85%"></div></div>
            </div>
            <span class="badge badge-red">High</span>
          </div>
          <div class="competitor-row">
            <div class="comp-avatar" style="background:var(--blue)">S</div>
            <div style="flex:1">
              <div style="font-weight:600;font-size:13px">@stylefinds</div>
              <div style="font-size:11px;color:var(--muted)">890K followers · Fashion</div>
              <div class="progress-bar"><div class="progress-fill" style="width:72%;background:var(--blue)"></div></div>
            </div>
            <span class="badge badge-orange">Med</span>
          </div>
          <div class="competitor-row">
            <div class="comp-avatar" style="background:var(--green)">K</div>
            <div style="flex:1">
              <div style="font-weight:600;font-size:13px">@kitchenista</div>
              <div style="font-size:11px;color:var(--muted)">640K followers · Kitchen & Food</div>
              <div class="progress-bar"><div class="progress-fill" style="width:58%;background:var(--green)"></div></div>
            </div>
            <span class="badge badge-orange">Med</span>
          </div>
          <div class="competitor-row" style="border:none">
            <div class="comp-avatar" style="background:var(--purple)">T</div>
            <div style="flex:1">
              <div style="font-weight:600;font-size:13px">@techpinner</div>
              <div style="font-size:11px;color:var(--muted)">310K followers · Tech & Gadgets</div>
              <div class="progress-bar"><div class="progress-fill" style="width:35%;background:var(--purple)"></div></div>
            </div>
            <span class="badge badge-green">Low</span>
          </div>
        </div>
      </div>
    </div>
  </div>

  <!-- ============= AI CAPTIONS ============= -->
  <div id="page-ai" class="page">
    <div class="grid-2">
      <div class="card">
        <div class="card-title"><i class="fas fa-robot" style="color:#2563eb"></i> AI Caption Generator</div>
        <div class="form-group">
          <label>Product / Topic</label>
          <input type="text" id="ai-product" placeholder="e.g. Instant Pot, cozy bedroom ideas, fall fashion"/>
        </div>
        <div class="form-group">
          <label>Target Audience</label>
          <select id="ai-audience">
            <option>Women 25-34</option>
            <option>Women 35-44</option>
            <option>Men 25-34</option>
            <option>Home Decor Lovers</option>
            <option>Budget Shoppers</option>
            <option>Luxury Buyers</option>
          </select>
        </div>
        <div class="form-group">
          <label>Tone</label>
          <select id="ai-tone">
            <option>Inspiring & Aspirational</option>
            <option>Informative & Helpful</option>
            <option>Playful & Fun</option>
            <option>Urgent & FOMO</option>
            <option>Warm & Personal</option>
          </select>
        </div>
        <div class="form-group">
          <label>Include Affiliate CTA</label>
          <select id="ai-cta">
            <option>Yes — Shop the link in bio</option>
            <option>Yes — Link in description</option>
            <option>Yes — Tap to shop</option>
            <option>No CTA</option>
          </select>
        </div>
        <button class="btn btn-primary" onclick="generateCaption()" style="width:100%"><i class="fas fa-magic"></i> Generate Captions</button>
      </div>
      <div class="card">
        <div class="card-title">Generated Captions</div>
        <div id="ai-output">
          <div style="text-align:center;padding:40px;color:var(--muted)">
            <i class="fas fa-magic" style="font-size:40px;opacity:0.3;display:block;margin-bottom:12px"></i>
            Fill in the form and click Generate to get AI-powered captions and hashtags
          </div>
        </div>
      </div>
    </div>
    <div class="card" style="margin-top:0">
      <div class="card-title">Caption History</div>
      <table id="caption-history-table">
        <thead><tr><th>Product</th><th>Generated Caption</th><th>Hashtags</th><th>Date</th><th></th></tr></thead>
        <tbody id="caption-history"></tbody>
      </table>
    </div>
  </div>

  <!-- ============= ABOUT ME ============= -->
  <div id="page-about" class="page">
    <!-- Hero Banner -->
    <div style="background:linear-gradient(135deg,#2563eb 0%,#7c3aed 100%);border-radius:16px;padding:40px 32px;margin-bottom:24px;color:white;position:relative;overflow:hidden;">
      <div style="position:absolute;top:-40px;right:-40px;width:200px;height:200px;background:rgba(255,255,255,0.05);border-radius:50%"></div>
      <div style="position:absolute;bottom:-60px;right:60px;width:140px;height:140px;background:rgba(255,255,255,0.05);border-radius:50%"></div>
      <div style="display:flex;align-items:center;gap:28px;flex-wrap:wrap;position:relative">
        <div id="profile-img-wrap" style="width:100px;height:100px;border-radius:50%;border:4px solid rgba(255,255,255,0.4);overflow:hidden;background:rgba(255,255,255,0.15);display:flex;align-items:center;justify-content:center;cursor:pointer;flex-shrink:0" onclick="document.getElementById('profile-upload').click()" title="Click to upload photo">
          <img id="profile-img" src="" style="width:100%;height:100%;object-fit:cover;display:none"/>
          <div id="profile-placeholder" style="text-align:center;font-size:11px;opacity:0.8"><i class="fas fa-camera" style="font-size:22px;display:block;margin-bottom:4px"></i>Add Photo</div>
        </div>
        <input type="file" id="profile-upload" accept="image/*" style="display:none" onchange="uploadProfilePhoto(event)"/>
        <div style="flex:1">
          <div style="font-size:26px;font-weight:800;margin-bottom:4px">Mutax Home & Style</div>
          <div style="font-size:15px;opacity:0.85;margin-bottom:12px">@mutaxsaffiliates &nbsp;·&nbsp; Home Decor & Lifestyle</div>
          <div style="display:flex;gap:10px;flex-wrap:wrap">
            <a href="https://pinterest.com" target="_blank" style="background:rgba(255,255,255,0.2);color:white;text-decoration:none;padding:7px 16px;border-radius:20px;font-size:13px;font-weight:600;display:flex;align-items:center;gap:6px"><i class="fab fa-pinterest-p"></i> Pinterest</a>
            <a href="https://amazon.com" target="_blank" style="background:rgba(255,255,255,0.2);color:white;text-decoration:none;padding:7px 16px;border-radius:20px;font-size:13px;font-weight:600;display:flex;align-items:center;gap:6px"><i class="fab fa-amazon"></i> Amazon Storefront</a>
            <a href="#" onclick="showModal('share-modal');return false" style="background:rgba(255,255,255,0.2);color:white;text-decoration:none;padding:7px 16px;border-radius:20px;font-size:13px;font-weight:600;display:flex;align-items:center;gap:6px"><i class="fas fa-share-alt"></i> Share Hub</a>
          </div>
        </div>
        <div style="text-align:right;opacity:0.9">
          <div style="font-size:28px;font-weight:800">$1,847</div>
          <div style="font-size:12px">This Month</div>
          <div style="font-size:22px;font-weight:700;margin-top:8px">24</div>
          <div style="font-size:12px">Active Links</div>
        </div>
      </div>
    </div>

    <div class="grid-2">
      <!-- Bio Card -->
      <div class="card">
        <div class="card-title"><i class="fas fa-pen" style="color:#2563eb"></i> My Bio
          <button class="btn btn-outline" style="font-size:11px;padding:5px 10px" onclick="toggleBioEdit()"><i class="fas fa-edit"></i> Edit</button>
        </div>
        <div id="bio-display" style="font-size:14px;line-height:1.7;color:var(--text)">
          Hey! I'm the creator behind <strong>Mutax Home & Style</strong> 💙 I'm passionate about finding the best home decor & lifestyle products on Amazon and sharing them with my Pinterest community. Every link I share is something I genuinely love — no fluff, just real finds! Follow along for weekly picks, seasonal decorating ideas, and budget-friendly home inspiration.
        </div>
        <div id="bio-edit" style="display:none">
          <textarea id="bio-textarea" style="min-height:120px;margin-bottom:10px">Hey! I'm the creator behind Mutax Home & Style 💙 I'm passionate about finding the best home decor & lifestyle products on Amazon and sharing them with my Pinterest community. Every link I share is something I genuinely love — no fluff, just real finds! Follow along for weekly picks, seasonal decorating ideas, and budget-friendly home inspiration.</textarea>
          <div style="display:flex;gap:8px">
            <button class="btn btn-primary" style="font-size:12px" onclick="saveBio()">Save</button>
            <button class="btn btn-outline" style="font-size:12px" onclick="toggleBioEdit()">Cancel</button>
          </div>
        </div>
      </div>

      <!-- Brand Logo Card -->
      <div class="card">
        <div class="card-title"><i class="fas fa-star" style="color:#2563eb"></i> Brand Assets</div>
        <div style="text-align:center;padding:10px 0 16px">
          <img src="a_modern_clean_logo_for_mutax_home_style_1778667284.png" alt="Mutax Home & Style Logo" style="max-width:220px;max-height:120px;object-fit:contain;border-radius:12px;border:1px solid var(--border);padding:12px"/>
          <div style="font-size:12px;color:var(--muted);margin-top:8px">Brand Logo</div>
        </div>
        <div style="display:grid;grid-template-columns:1fr 1fr;gap:8px">
          <div style="background:#eff6ff;border-radius:8px;padding:12px;text-align:center">
            <div style="width:28px;height:28px;background:#2563eb;border-radius:6px;margin:0 auto 6px"></div>
            <div style="font-size:11px;font-weight:600">#2563eb</div>
            <div style="font-size:10px;color:var(--muted)">Primary Blue</div>
          </div>
          <div style="background:#f5f3ff;border-radius:8px;padding:12px;text-align:center">
            <div style="width:28px;height:28px;background:#7c3aed;border-radius:6px;margin:0 auto 6px"></div>
            <div style="font-size:11px;font-weight:600">#7c3aed</div>
            <div style="font-size:10px;color:var(--muted)">Accent Purple</div>
          </div>
        </div>
      </div>
    </div>

    <!-- Stats Row -->
    <div class="stats-grid" style="margin-bottom:24px">
      <div class="stat-card">
        <div class="stat-icon" style="background:#eff6ff;color:#2563eb"><i class="fas fa-thumbtack"></i></div>
        <div class="stat-value">8</div>
        <div class="stat-label">Total Pins</div>
        <div class="stat-change up"><i class="fas fa-arrow-up"></i> 2 this month</div>
      </div>
      <div class="stat-card">
        <div class="stat-icon" style="background:#d1fae5;color:var(--green)"><i class="fas fa-link"></i></div>
        <div class="stat-value">6</div>
        <div class="stat-label">Affiliate Links</div>
        <div class="stat-change up"><i class="fas fa-arrow-up"></i> Amazon Associates</div>
      </div>
      <div class="stat-card">
        <div class="stat-icon" style="background:#fef3c7;color:var(--orange)"><i class="fas fa-dollar-sign"></i></div>
        <div class="stat-value">$9,412</div>
        <div class="stat-label">Total Earned (YTD)</div>
        <div class="stat-change up"><i class="fas fa-arrow-up"></i> 42.3% growth</div>
      </div>
      <div class="stat-card">
        <div class="stat-icon" style="background:#ede9fe;color:#7c3aed"><i class="fas fa-eye"></i></div>
        <div class="stat-value">248K</div>
        <div class="stat-label">Monthly Impressions</div>
        <div class="stat-change up"><i class="fas fa-arrow-up"></i> 18.4% this month</div>
      </div>
    </div>

    <!-- Niche Tags & Goals -->
    <div class="grid-2">
      <div class="card">
        <div class="card-title"><i class="fas fa-tags" style="color:#2563eb"></i> My Content Niches</div>
        <div style="display:flex;flex-wrap:wrap;gap:8px">
          <span style="background:#eff6ff;color:#2563eb;padding:6px 14px;border-radius:20px;font-size:13px;font-weight:600">🏠 Home Decor</span>
          <span style="background:#eff6ff;color:#2563eb;padding:6px 14px;border-radius:20px;font-size:13px;font-weight:600">✨ Lifestyle</span>
          <span style="background:#eff6ff;color:#2563eb;padding:6px 14px;border-radius:20px;font-size:13px;font-weight:600">🛋 Interior Design</span>
          <span style="background:#eff6ff;color:#2563eb;padding:6px 14px;border-radius:20px;font-size:13px;font-weight:600">🍽 Kitchen</span>
          <span style="background:#eff6ff;color:#2563eb;padding:6px 14px;border-radius:20px;font-size:13px;font-weight:600">💙 Amazon Finds</span>
          <span style="background:#eff6ff;color:#2563eb;padding:6px 14px;border-radius:20px;font-size:13px;font-weight:600">🌿 Wellness</span>
        </div>
        <div style="margin-top:16px">
          <div style="font-size:13px;font-weight:700;margin-bottom:8px">Best Posting Times</div>
          <div style="display:flex;gap:8px;flex-wrap:wrap">
            <span style="background:#f3f4f6;padding:5px 12px;border-radius:8px;font-size:12px">📅 Sat 8–10 PM</span>
            <span style="background:#f3f4f6;padding:5px 12px;border-radius:8px;font-size:12px">📅 Sun 7–9 PM</span>
            <span style="background:#f3f4f6;padding:5px 12px;border-radius:8px;font-size:12px">📅 Fri 6–8 PM</span>
          </div>
        </div>
      </div>
      <div class="card">
        <div class="card-title"><i class="fas fa-bullseye" style="color:#2563eb"></i> Monthly Goals
          <button class="btn btn-outline" style="font-size:11px;padding:5px 10px" onclick="showModal('goals-modal')"><i class="fas fa-plus"></i> Add Goal</button>
        </div>
        <div id="goals-list">
          <div class="goal-item" style="padding:10px 0;border-bottom:1px solid var(--border)">
            <div style="display:flex;justify-content:space-between;font-size:13px;margin-bottom:6px">
              <span>💰 Revenue Target</span><span style="font-weight:700">$1,847 / $2,000</span>
            </div>
            <div class="progress-bar"><div class="progress-fill" style="width:92%"></div></div>
          </div>
          <div class="goal-item" style="padding:10px 0;border-bottom:1px solid var(--border)">
            <div style="display:flex;justify-content:space-between;font-size:13px;margin-bottom:6px">
              <span>📌 Pins Published</span><span style="font-weight:700">5 / 8</span>
            </div>
            <div class="progress-bar"><div class="progress-fill" style="width:62%"></div></div>
          </div>
          <div class="goal-item" style="padding:10px 0">
            <div style="display:flex;justify-content:space-between;font-size:13px;margin-bottom:6px">
              <span>👁 Impressions</span><span style="font-weight:700">248K / 300K</span>
            </div>
            <div class="progress-bar"><div class="progress-fill" style="width:83%"></div></div>
          </div>
        </div>
      </div>
    </div>
  </div>

  </div><!-- /content -->
</main><!-- /main -->

<!-- MODALS -->
<div class="modal-overlay" id="add-pin-modal">
  <div class="modal">
    <h2><i class="fas fa-thumbtack" style="color:#2563eb"></i> Add New Pin</h2>
    <div class="form-group"><label>Pin Title</label><input type="text" id="new-pin-title" placeholder="e.g. Best Amazon Kitchen Finds 2024"/></div>
    <div class="form-group"><label>Board</label><select id="new-pin-board"><option>Home Decor</option><option>Fashion</option><option>Kitchen</option><option>Tech Gadgets</option><option>Beauty</option></select></div>
    <div class="form-group"><label>Affiliate Link</label><input type="url" id="new-pin-link" placeholder="https://amzn.to/..."/></div>
    <div class="form-group"><label>Schedule Date</label><input type="date" id="new-pin-date"/></div>
    <div class="form-group"><label>Description</label><textarea id="new-pin-desc" placeholder="Pin description / caption..."></textarea></div>
    <div style="display:flex;gap:10px;justify-content:flex-end">
      <button class="btn btn-outline" onclick="closeModal('add-pin-modal')">Cancel</button>
      <button class="btn btn-primary" onclick="addPin()">Add Pin</button>
    </div>
  </div>
</div>

<div class="modal-overlay" id="add-link-modal">
  <div class="modal">
    <h2><i class="fas fa-link" style="color:var(--blue)"></i> Add Affiliate Link</h2>
    <div class="form-group"><label>Product Name</label><input type="text" id="new-link-name" placeholder="e.g. Instant Pot Duo 7-in-1"/></div>
    <div class="form-group"><label>Category</label><select id="new-link-cat"><option>Kitchen</option><option>Fashion</option><option>Home Decor</option><option>Electronics</option><option>Beauty</option><option>Fitness</option><option>Books</option></select></div>
    <div class="form-group"><label>Affiliate URL</label><input type="url" id="new-link-url" placeholder="https://amzn.to/..."/></div>
    <div class="form-group"><label>Commission Rate (%)</label><input type="number" id="new-link-comm" placeholder="3.5" step="0.1"/></div>
    <div style="display:flex;gap:10px;justify-content:flex-end">
      <button class="btn btn-outline" onclick="closeModal('add-link-modal')">Cancel</button>
      <button class="btn btn-primary" onclick="addLink()">Save Link</button>
    </div>
  </div>
</div>

<div class="modal-overlay" id="schedule-modal">
  <div class="modal">
    <h2><i class="fas fa-calendar-alt" style="color:var(--blue)"></i> Schedule a Pin</h2>
    <div class="form-group"><label>Pin Title</label><input type="text" id="sched-title" placeholder="Pin title..."/></div>
    <div class="form-group"><label>Board</label><select id="sched-board"><option>Home Decor</option><option>Fashion</option><option>Kitchen</option><option>Tech Gadgets</option><option>Beauty</option></select></div>
    <div class="form-group"><label>Date & Time</label><input type="datetime-local" id="sched-date"/></div>
    <div class="form-group"><label>Type</label><select id="sched-type"><option value="affiliate">Affiliate Pin</option><option value="idea">Idea Pin</option><option value="product">Product Pin</option></select></div>
    <div style="display:flex;gap:10px;justify-content:flex-end">
      <button class="btn btn-outline" onclick="closeModal('schedule-modal')">Cancel</button>
      <button class="btn btn-primary" onclick="schedulePin()">Schedule</button>
    </div>
  </div>
</div>

<!-- SHARE MODAL -->
<div class="modal-overlay" id="share-modal">
  <div class="modal">
    <h2><i class="fas fa-share-alt" style="color:#2563eb"></i> Share Your Hub</h2>
    <p style="font-size:13px;color:var(--muted);margin-bottom:16px">Share your Mutax Home & Style affiliate hub with your audience.</p>
    <div class="form-group">
      <label>Your Hub URL</label>
      <div style="display:flex;gap:8px">
        <input type="text" id="share-url" value="https://mutaxhomestyle.netlify.app" readonly style="background:#f9fafb"/>
        <button class="btn btn-primary" onclick="copyShareUrl()"><i class="fas fa-copy"></i></button>
      </div>
    </div>
    <div style="display:flex;gap:10px;flex-wrap:wrap;margin-bottom:16px">
      <a href="https://pinterest.com" target="_blank" class="btn" style="background:#E60023;color:white"><i class="fab fa-pinterest-p"></i> Pinterest</a>
      <a href="https://instagram.com" target="_blank" class="btn" style="background:linear-gradient(135deg,#f09433,#e6683c,#dc2743,#cc2366,#bc1888);color:white"><i class="fab fa-instagram"></i> Instagram</a>
      <a href="https://twitter.com" target="_blank" class="btn" style="background:#1DA1F2;color:white"><i class="fab fa-twitter"></i> Twitter/X</a>
    </div>
    <div style="display:flex;justify-content:flex-end">
      <button class="btn btn-outline" onclick="closeModal('share-modal')">Close</button>
    </div>
  </div>
</div>

<!-- GOALS MODAL -->
<div class="modal-overlay" id="goals-modal">
  <div class="modal">
    <h2><i class="fas fa-bullseye" style="color:#2563eb"></i> Add Monthly Goal</h2>
    <div class="form-group"><label>Goal Name</label><input type="text" id="goal-name" placeholder="e.g. Revenue Target"/></div>
    <div class="form-group"><label>Current Value</label><input type="text" id="goal-current" placeholder="e.g. $500 or 3"/></div>
    <div class="form-group"><label>Target Value</label><input type="text" id="goal-target" placeholder="e.g. $2000 or 10"/></div>
    <div class="form-group"><label>Progress (%)</label><input type="number" id="goal-pct" placeholder="50" min="0" max="100"/></div>
    <div style="display:flex;gap:10px;justify-content:flex-end">
      <button class="btn btn-outline" onclick="closeModal('goals-modal')">Cancel</button>
      <button class="btn btn-primary" onclick="addGoal()">Add Goal</button>
    </div>
  </div>
</div>

<div class="toast" id="toast"></div>

<script>
// ===================== DATA =====================
let pins = [
  {id:1, title:"Cozy Home Decor Guide", board:"Home Decor", emoji:"🏠", impressions:42810, clicks:2340, saves:1200, revenue:312, status:"published"},
  {id:2, title:"Fall Fashion Essentials", board:"Fashion", emoji:"👗", impressions:38100, clicks:1980, saves:980, revenue:267, status:"published"},
  {id:3, title:"Kitchen Must-Haves 2024", board:"Kitchen", emoji:"🍽", impressions:29400, clicks:1620, saves:740, revenue:218, status:"published"},
  {id:4, title:"Work From Home Setup", board:"Tech Gadgets", emoji:"💻", impressions:24700, clicks:1400, saves:620, revenue:189, status:"published"},
  {id:5, title:"Natural Skincare Routine", board:"Beauty", emoji:"🌿", impressions:18200, clicks:1100, saves:510, revenue:143, status:"published"},
  {id:6, title:"Holiday Gift Guide", board:"Home Decor", emoji:"🎁", impressions:0, clicks:0, saves:0, revenue:0, status:"scheduled"},
  {id:7, title:"Winter Wardrobe Picks", board:"Fashion", emoji:"🧥", impressions:0, clicks:0, saves:0, revenue:0, status:"scheduled"},
  {id:8, title:"Budget Home Office Ideas", board:"Tech Gadgets", emoji:"🖥", impressions:0, clicks:0, saves:0, revenue:0, status:"draft"},
];

let links = [
  {id:1, name:"Instant Pot Duo 7-in-1", category:"Kitchen", url:"https://amzn.to/abc123", clicks:2340, conv:4.2, earned:312, status:"active"},
  {id:2, name:"Revlon One-Step Dryer", category:"Beauty", url:"https://amzn.to/def456", clicks:1980, conv:3.8, earned:267, status:"active"},
  {id:3, name:"Echo Dot (5th Gen)", category:"Electronics", url:"https://amzn.to/ghi789", clicks:1620, conv:3.1, earned:218, status:"active"},
  {id:4, name:"Casaluna Duvet Set", category:"Home Decor", url:"https://amzn.to/jkl012", clicks:1400, conv:2.9, earned:189, status:"active"},
  {id:5, name:"Levi's Skinny Jeans", category:"Fashion", url:"https://amzn.to/mno345", clicks:1100, conv:2.4, earned:143, status:"active"},
  {id:6, name:"Ninja Air Fryer", category:"Kitchen", url:"https://amzn.to/pqr678", clicks:880, conv:3.5, earned:98, status:"active"},
];

let schedules = [
  {date:"May 15", title:"Holiday Gift Guide 2024", board:"Home Decor", type:"affiliate", status:"Scheduled"},
  {date:"May 17", title:"Winter Wardrobe Picks", board:"Fashion", type:"affiliate", status:"Scheduled"},
  {date:"May 18", title:"Budget Home Office Ideas", board:"Tech Gadgets", type:"idea", status:"Draft"},
  {date:"May 20", title:"Top Amazon Kitchen Finds", board:"Kitchen", type:"affiliate", status:"Scheduled"},
  {date:"May 22", title:"Self-Care Gift Basket Ideas", board:"Beauty", type:"product", status:"Scheduled"},
];

let captionHistory = [];
let currentMonth = new Date(2026, 4, 1); // May 2026

// ===================== ABOUT ME =====================
function toggleBioEdit() {
  const d = document.getElementById('bio-display');
  const e = document.getElementById('bio-edit');
  if(d.style.display==='none'){d.style.display='';e.style.display='none';}
  else{d.style.display='none';e.style.display='';}
}
function saveBio() {
  const val = document.getElementById('bio-textarea').value;
  document.getElementById('bio-display').innerHTML = val.replace(/\n/g,'<br>');
  toggleBioEdit();
  showToast('Bio updated!');
}
function uploadProfilePhoto(e) {
  const file = e.target.files[0]; if(!file) return;
  const reader = new FileReader();
  reader.onload = ev => {
    document.getElementById('profile-img').src = ev.target.result;
    document.getElementById('profile-img').style.display = 'block';
    document.getElementById('profile-placeholder').style.display = 'none';
  };
  reader.readAsDataURL(file);
  showToast('Profile photo updated!');
}
function copyShareUrl() {
  navigator.clipboard.writeText(document.getElementById('share-url').value);
  showToast('URL copied to clipboard!');
}
function addGoal() {
  const name = document.getElementById('goal-name').value.trim();
  if(!name) { showToast('Enter a goal name'); return; }
  const cur = document.getElementById('goal-current').value || '0';
  const tgt = document.getElementById('goal-target').value || '100';
  const pct = Math.min(100, parseInt(document.getElementById('goal-pct').value)||0);
  const emoji = name.toLowerCase().includes('revenue')||name.toLowerCase().includes('earn')?'💰':name.toLowerCase().includes('pin')?'📌':'🎯';
  const html = `<div class="goal-item" style="padding:10px 0;border-bottom:1px solid var(--border)">
    <div style="display:flex;justify-content:space-between;font-size:13px;margin-bottom:6px">
      <span>${emoji} ${name}</span><span style="font-weight:700">${cur} / ${tgt}</span>
    </div>
    <div class="progress-bar"><div class="progress-fill" style="width:${pct}%"></div></div>
  </div>`;
  document.getElementById('goals-list').insertAdjacentHTML('beforeend', html);
  closeModal('goals-modal');
  showToast('Goal added!');
}

// ===================== NAVIGATION =====================
function showPage(id) {
  document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
  document.querySelectorAll('.nav-item').forEach(n => n.classList.remove('active'));
  document.getElementById('page-' + id).classList.add('active');
  event.currentTarget.classList.add('active');
  const titles = {dashboard:'Dashboard',pins:'My Pins',calendar:'Content Calendar',links:'Affiliate Links',earnings:'Earnings',niche:'Niche Research',ai:'AI Captions',about:'About Me'};
  document.getElementById('page-title').textContent = titles[id] || id;
  if(id==='pins') renderPins(pins);
  if(id==='calendar') renderCalendar();
  if(id==='links') renderLinks();
  if(id==='earnings') renderEarningsCharts();
}

// ===================== CHARTS (Dashboard) =====================
window.addEventListener('DOMContentLoaded', () => {
  // Revenue Chart
  new Chart(document.getElementById('revenueChart'), {
    type:'line',
    data:{labels:['Dec','Jan','Feb','Mar','Apr','May'],
      datasets:[{label:'Revenue ($)',data:[820,940,1100,1240,1403,1847],fill:true,
        borderColor:'#2563eb',backgroundColor:'rgba(37,99,235,0.08)',tension:0.4,pointBackgroundColor:'#2563eb',pointRadius:4}]},
    options:{plugins:{legend:{display:false}},scales:{y:{beginAtZero:true,grid:{color:'#f3f4f6'}}},responsive:true}
  });
  // Traffic Sources
  new Chart(document.getElementById('trafficChart'), {
    type:'doughnut',
    data:{labels:['Organic Search','Direct','Referral','Social','Email'],
      datasets:[{data:[45,28,14,9,4],backgroundColor:['#2563eb','#7c3aed','#10b981','#f59e0b','#f43f5e']}]},
    options:{plugins:{legend:{position:'bottom'}},responsive:true}
  });
  renderLinks();
});

function renderEarningsCharts() {
  setTimeout(() => {
    const ec = document.getElementById('earningsChart');
    const cc = document.getElementById('categoryChart');
    if(ec && !ec.dataset.rendered) {
      ec.dataset.rendered = '1';
      new Chart(ec, {
        type:'bar',
        data:{labels:['Dec','Jan','Feb','Mar','Apr','May'],
          datasets:[{label:'Earnings ($)',data:[820,940,1100,1240,1403,1847],backgroundColor:'#2563eb',borderRadius:6}]},
        options:{plugins:{legend:{display:false}},scales:{y:{beginAtZero:true,grid:{color:'#f3f4f6'}}},responsive:true}
      });
    }
    if(cc && !cc.dataset.rendered) {
      cc.dataset.rendered = '1';
      new Chart(cc, {
        type:'pie',
        data:{labels:['Kitchen','Fashion','Home Decor','Electronics','Beauty'],
          datasets:[{data:[34,22,19,14,11],backgroundColor:['#2563eb','#7c3aed','#10b981','#f59e0b','#f43f5e']}]},
        options:{plugins:{legend:{position:'bottom'}},responsive:true}
      });
    }
  }, 50);
}

// ===================== PINS =====================
function renderPins(list) {
  const grid = document.getElementById('pin-grid');
  grid.innerHTML = list.map(p => `
    <div class="pin-card">
      <div class="pin-img" style="background:${p.status==='published'?'#eff6ff':'#f3f4f6'}">${p.emoji}</div>
      <div class="pin-body">
        <div class="pin-title">${p.title}</div>
        <div style="font-size:11px;color:var(--muted);margin-bottom:8px">${p.board}</div>
        <div class="pin-stats">
          <span class="pin-stat"><i class="fas fa-eye"></i> ${p.impressions>0?p.impressions.toLocaleString():'-'}</span>
          <span class="pin-stat"><i class="fas fa-mouse-pointer"></i> ${p.clicks>0?p.clicks:'-'}</span>
          <span class="pin-stat"><i class="fas fa-bookmark"></i> ${p.saves>0?p.saves:'-'}</span>
        </div>
        ${p.revenue>0?`<div style="font-weight:700;color:var(--green);font-size:13px;margin-top:6px">$${p.revenue} earned</div>`:''}
        <span class="badge ${p.status==='published'?'badge-green':p.status==='scheduled'?'badge-orange':'badge-gray'}" style="margin-top:6px">${p.status}</span>
      </div>
    </div>
  `).join('');
}
function filterPins(type) {
  document.querySelectorAll('#page-pins .btn-outline, #page-pins .btn-primary').forEach(b=>{ b.style.background=''; b.style.color=''; b.className='btn btn-outline'; });
  event.currentTarget.className='btn btn-primary';
  if(type==='all') renderPins(pins);
  else if(type==='top') renderPins([...pins].sort((a,b)=>b.revenue-a.revenue).slice(0,4));
  else renderPins(pins.filter(p=>p.status===type));
}
function searchPins(q) { renderPins(pins.filter(p=>p.title.toLowerCase().includes(q.toLowerCase()))); }

// ===================== CALENDAR =====================
function renderCalendar() {
  const year = currentMonth.getFullYear(), month = currentMonth.getMonth();
  document.getElementById('cal-month-label').textContent = currentMonth.toLocaleDateString('en-US',{month:'long',year:'numeric'});
  const days = ['Sun','Mon','Tue','Wed','Thu','Fri','Sat'];
  const firstDay = new Date(year, month, 1).getDay();
  const daysInMonth = new Date(year, month+1, 0).getDate();
  const today = new Date();
  const events = {15:[{label:'Holiday Gift Guide',type:''}],17:[{label:'Winter Wardrobe',type:'affiliate'}],18:[{label:'Home Office Ideas',type:'idea'}],20:[{label:'Amazon Kitchen Finds',type:'affiliate'}],22:[{label:'Self-Care Ideas',type:'idea'}]};
  let html = days.map(d=>`<div class="cal-header">${d}</div>`).join('');
  for(let i=0;i<firstDay;i++) html+=`<div class="cal-day" style="opacity:0.2"><div class="day-num">&nbsp;</div></div>`;
  for(let d=1;d<=daysInMonth;d++){
    const isToday = today.getDate()===d && today.getMonth()===month && today.getFullYear()===year;
    html+=`<div class="cal-day${isToday?' today':''}"><div class="day-num">${d}</div>`;
    if(events[d]) events[d].forEach(e=>{ html+=`<div class="cal-event ${e.type}">${e.label}</div>`; });
    html+=`</div>`;
  }
  document.getElementById('cal-grid').innerHTML = html;
  document.getElementById('schedule-table').innerHTML = schedules.map(s=>`
    <tr><td>${s.date}</td><td>${s.title}</td><td>${s.board}</td>
    <td><span class="badge badge-purple">${s.type}</span></td>
    <td><span class="badge ${s.status==='Scheduled'?'badge-orange':'badge-blue'}">${s.status}</span></td></tr>
  `).join('');
}
function changeMonth(dir) { currentMonth.setMonth(currentMonth.getMonth()+dir); renderCalendar(); }

// ===================== LINKS =====================
function renderLinks() {
  document.getElementById('links-tbody').innerHTML = links.map(l=>`
    <tr>
      <td><strong>${l.name}</strong></td>
      <td><span class="badge badge-blue">${l.category}</span></td>
      <td><span class="link-copy" onclick="copyLink('${l.url}')" title="Click to copy"><i class="fas fa-copy"></i> ${l.url.substring(0,28)}...</span></td>
      <td>${l.clicks.toLocaleString()}</td>
      <td>${l.conv}%</td>
      <td><strong style="color:var(--green)">$${l.earned}</strong></td>
      <td><span class="badge badge-green">${l.status}</span></td>
      <td><button class="btn btn-outline" style="padding:4px 10px;font-size:11px;" onclick="deleteLink(${l.id})"><i class="fas fa-trash"></i></button></td>
    </tr>
  `).join('');
}
function copyLink(url) { navigator.clipboard.writeText(url); showToast('Link copied to clipboard!'); }
function deleteLink(id) { links = links.filter(l=>l.id!==id); renderLinks(); showToast('Link removed'); }

// ===================== MODALS =====================
function showModal(id) { document.getElementById(id).classList.add('open'); }
function closeModal(id) { document.getElementById(id).classList.remove('open'); }
document.querySelectorAll('.modal-overlay').forEach(m => m.addEventListener('click', e => { if(e.target===m) m.classList.remove('open'); }));

function addPin() {
  const title = document.getElementById('new-pin-title').value.trim();
  if(!title) { showToast('Please enter a pin title'); return; }
  pins.unshift({id:Date.now(),title,board:document.getElementById('new-pin-board').value,emoji:'📌',impressions:0,clicks:0,saves:0,revenue:0,status:'draft'});
  closeModal('add-pin-modal');
  showToast('Pin added successfully!');
}
function addLink() {
  const name = document.getElementById('new-link-name').value.trim();
  if(!name) { showToast('Please enter a product name'); return; }
  links.unshift({id:Date.now(),name,category:document.getElementById('new-link-cat').value,url:document.getElementById('new-link-url').value||'https://amzn.to/newlink',clicks:0,conv:0,earned:0,status:'active'});
  closeModal('add-link-modal');
  renderLinks();
  showToast('Affiliate link saved!');
}
function schedulePin() {
  const title = document.getElementById('sched-title').value.trim();
  if(!title) { showToast('Please enter a pin title'); return; }
  const d = new Date(document.getElementById('sched-date').value);
  const dateStr = d ? d.toLocaleDateString('en-US',{month:'short',day:'numeric'}) : 'TBD';
  schedules.unshift({date:dateStr,title,board:document.getElementById('sched-board').value,type:document.getElementById('sched-type').value,status:'Scheduled'});
  closeModal('schedule-modal');
  renderCalendar();
  showToast('Pin scheduled!');
}

// ===================== NICHE RESEARCH =====================
function analyzeNiche() {
  const q = document.getElementById('niche-input').value.trim() || 'home decor';
  const niches = [
    {name:'Search Volume',value:'High (85K/mo)',detail:'Growing 22% MoM'},
    {name:'Competition',value:'Medium',detail:'342 active pinners'},
    {name:'Avg Commission',value:'4.2%',detail:'Amazon Associates'},
    {name:'Top Board Size',value:'1.2M followers',detail:'@homedecorqueen'},
    {name:'Best Post Time',value:'Sat 8–10 PM',detail:'Highest engagement'},
    {name:'Content Gap',value:'Budget Tips',detail:'Low competition niche'},
  ];
  document.getElementById('niche-results').style.display='block';
  document.getElementById('niche-cards').innerHTML = niches.map(n=>`
    <div class="niche-card">
      <div class="niche-name">${n.name}</div>
      <div style="font-size:18px;font-weight:800;margin-bottom:4px">${n.value}</div>
      <div style="font-size:12px;color:var(--muted)">${n.detail}</div>
    </div>
  `).join('');
  showToast(`Analysis complete for "${q}"`);
}

// ===================== AI CAPTIONS =====================
const captionTemplates = {
  "Inspiring & Aspirational": [
    "Transform your {space} with these must-have {product} finds ✨ Your dream {space} is just one click away! Shop my favorites through the link below 👇 #AmazonFinds #{hashtag1} #{hashtag2}",
    "Elevate your everyday with this gorgeous {product} 🌟 I am OBSESSED and you will be too! Tap the link to shop 💕 #HomeDecor #{hashtag1} #{hashtag2}",
  ],
  "Informative & Helpful": [
    "Everything you need to know about choosing the best {product} in 2024 🔍 I tested 12 options so you don't have to — here's my top pick! Full review + link in bio 👆 #{hashtag1} #{hashtag2} #AmazonReview",
    "SAVE THIS: The ultimate {product} guide for {audience} ✅ Budget-friendly picks that actually work. Amazon link in description! #{hashtag1} #{hashtag2}",
  ],
  "Playful & Fun": [
    "POV: You just discovered the best {product} on Amazon and your cart is FULL 🛒😂 No regrets! Shop the link 💸 #{hashtag1} #{hashtag2} #AmazonMustHaves",
    "Me: I don't need more {product}. Also me: 🛍️😅 Okay but seriously these finds are AMAZING. Link in bio! #{hashtag1} #{hashtag2}",
  ],
  "Urgent & FOMO": [
    "⚠️ These {product} deals won't last long! Prices are dropping on Amazon RIGHT NOW 🔥 Grab yours before they're gone — link in description! #{hashtag1} #{hashtag2} #AmazonDeals",
    "Last chance! The {product} I've been raving about is finally on sale 🚨 Don't sleep on this one — shop fast! #{hashtag1} #{hashtag2} #LimitedTime",
  ],
  "Warm & Personal": [
    "One of my favorite things I've bought this year is honestly this {product} 🥰 It's made such a difference in my daily routine. Sharing the link below for anyone interested 💛 #{hashtag1} #{hashtag2}",
    "I couldn't stop recommending this {product} to all my friends, so here I am recommending it to you too 😊 Amazon link in bio! #{hashtag1} #{hashtag2} #HonestReview",
  ],
};
const hashtagMap = {Kitchen:['KitchenFinds','AmazonKitchen','CookingEssentials'],Fashion:['FashionFinds','OOTDInspo','StyleTips'],
  'Home Decor':['HomeDecor','AmazonHome','InteriorDesign'],Electronics:['TechFinds','AmazonTech','GadgetReview'],
  Beauty:['BeautyFinds','SkincareTips','AmazonBeauty'],default:['AmazonFinds','PinterestFinds','AffiliateLink']};

function generateCaption() {
  const product = document.getElementById('ai-product').value.trim() || 'Amazon product';
  const tone = document.getElementById('ai-tone').value;
  const audience = document.getElementById('ai-audience').value;
  const cta = document.getElementById('ai-cta').value;
  const templates = captionTemplates[tone] || captionTemplates["Inspiring & Aspirational"];
  const space = product.toLowerCase().includes('kitchen')?'kitchen':product.toLowerCase().includes('home')||product.toLowerCase().includes('decor')?'home':'space';
  const template = templates[Math.floor(Math.random()*templates.length)];
  const caption = template.replace(/\{product\}/g, product).replace(/\{space\}/g, space).replace(/\{audience\}/g, audience).replace(/\{hashtag1\}/g,'ShopMyPicks').replace(/\{hashtag2\}/g,'AmazonAssociates');
  const tags = ['AmazonFinds','ShopMyPicks','PinterestShopping','AffiliateLink',product.replace(/\s/g,''),'2024Finds'];
  const html = `
    <div style="margin-bottom:16px">
      <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:8px">
        <strong>Caption Option 1</strong>
        <button class="btn btn-outline" style="font-size:11px;padding:4px 10px" onclick="copyCap(this)"><i class="fas fa-copy"></i> Copy</button>
      </div>
      <div class="caption-box">${caption}</div>
      <div class="caption-tags">${tags.map(t=>`<span class="tag">#${t}</span>`).join('')}</div>
    </div>
    <div style="margin-bottom:16px">
      <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:8px">
        <strong>Caption Option 2</strong>
        <button class="btn btn-outline" style="font-size:11px;padding:4px 10px" onclick="copyCap(this)"><i class="fas fa-copy"></i> Copy</button>
      </div>
      <div class="caption-box">${templates[1-templates.indexOf(template)||0].replace(/\{product\}/g,product).replace(/\{space\}/g,space).replace(/\{audience\}/g,audience).replace(/\{hashtag1\}/g,'HomeAesthetics').replace(/\{hashtag2\}/g,'ShopNow')}</div>
      <div class="caption-tags">${['PinterestMom','ShopAmazon','DailyInspo','SaveForLater','AmazonDeals'].map(t=>`<span class="tag">#${t}</span>`).join('')}</div>
    </div>
  `;
  document.getElementById('ai-output').innerHTML = html;
  captionHistory.unshift({product, caption:caption.substring(0,60)+'...', tags:tags.slice(0,3).map(t=>'#'+t).join(' '), date:'Today'});
  document.getElementById('caption-history').innerHTML = captionHistory.slice(0,5).map(h=>`
    <tr><td>${h.product}</td><td style="max-width:200px;white-space:nowrap;overflow:hidden;text-overflow:ellipsis">${h.caption}</td><td style="font-size:11px;color:var(--muted)">${h.tags}</td><td>${h.date}</td><td><button class="btn btn-outline" style="padding:3px 8px;font-size:11px">Use</button></td></tr>
  `).join('');
  showToast('Captions generated!');
}
function copyCap(btn) { const text = btn.closest('div').nextElementSibling.textContent; navigator.clipboard.writeText(text); showToast('Caption copied!'); }

// ===================== TOAST =====================
function showToast(msg) {
  const t = document.getElementById('toast'); t.textContent = msg; t.classList.add('show');
  setTimeout(() => t.classList.remove('show'), 2500);
}
</script>
</body>
</html>

