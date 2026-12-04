## SOFTWARE PART

## Responsibility: 
Explain the programming logic and how the ESP32 processes sensor information.

## 2.1 Software requirements

List the software and tools used:
- MicroPython
- Thonny IDE or the selected ESP32 development environment
- Wokwi simulator
- ESP32 MicroPython firmware

## 2.2 Programming overview

Explain the role of the program:
1. Initialize the ESP32.
2. Read the current sensor values.
3. Calculate the difference between supply and load current.
4. Read the GPS information.
5. Monitor the tamper sensors.
6. Update the alert indicators.
7. Display the results on the serial monitor.
2.3 Current difference calculation

The basic current difference is:
\[
I_{\text{diff}}=|I_{\text{supply}}-I_{\text{load}}|
\]

## 2.5 Code explanation

Divide the program into smaller sections:
- Sensor initialization
- ACS712 current measurement
- GPS data reading
- Reed switch monitoring
- Touch sensor monitoring
- LED and buzzer control
- Serial monitor output

## 2.6 Detection algorithm:
  
1)Start ESP32

2)Read current sensor values

3)Calculate current difference

4)Check current threshold and tamper sensors

5)Normal condition

6)Display normal status

7)Abnormal condition

8)Activate alert indicators

## Code:

## HTML:
```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>GridGuard — Smart Energy Theft & Tamper Detection Dashboard</title>

  <!-- Free Chart.js CDN for real-time current graph -->
  <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.3/dist/chart.umd.min.js"></script>

  <!-- Free Leaflet.js + OpenStreetMap CDN for live GPS map (No API key needed) -->
  <link
    rel="stylesheet"
    href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css"
    crossorigin=""
  />
  <script
    src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"
    crossorigin=""
  ></script>

  <style>
    :root {
      --bg: #0b1120;
      --panel: #111827;
      --panel-border: #1f2937;
      --text: #f3f4f6;
      --muted: #9ca3af;
      --green: #10b981;
      --green-bg: rgba(16, 185, 129, 0.14);
      --red: #ef4444;
      --red-bg: rgba(239, 68, 68, 0.16);
      --amber: #f59e0b;
      --amber-bg: rgba(245, 158, 11, 0.16);
      --blue: #3b82f6;
      --cyan: #06b6d4;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: "Segoe UI", system-ui, -apple-system, sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.45;
      padding: 20px;
    }

    .container {
      max-width: 1320px;
      margin: 0 auto;
      display: flex;
      flex-direction: column;
      gap: 18px;
    }

    /* Header & Connection Bar */
    header {
      background: var(--panel);
      border: 1px solid var(--panel-border);
      border-radius: 14px;
      padding: 16px 20px;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 14px;
    }

    .brand h1 {
      font-size: 1.35rem;
      font-weight: 700;
      letter-spacing: -0.02em;
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .brand p {
      font-size: 0.85rem;
      color: var(--muted);
      margin-top: 2px;
    }

    .controls {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 10px;
    }

    .mode-toggle {
      display: inline-flex;
      background: #0f172a;
      border: 1px solid var(--panel-border);
      border-radius: 10px;
      padding: 4px;
      gap: 4px;
    }

    .mode-btn {
      border: none;
      background: transparent;
      color: var(--muted);
      padding: 7px 13px;
      border-radius: 7px;
      font-size: 0.85rem;
      font-weight: 600;
      cursor: pointer;
      transition: 0.2s;
    }

    .mode-btn.active {
      background: var(--blue);
      color: #fff;
    }

    .ip-box {
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .ip-box input {
      background: #0f172a;
      border: 1px solid #374151;
      color: var(--text);
      padding: 8px 12px;
      border-radius: 8px;
      font-size: 0.85rem;
      width: 210px;
    }

    .btn {
      border: 1px solid #374151;
      background: #1f2937;
      color: var(--text);
      padding: 8px 14px;
      border-radius: 8px;
      font-size: 0.85rem;
      font-weight: 600;
      cursor: pointer;
      transition: 0.2s;
    }

    .btn:hover {
      background: #374151;
    }

    .btn-danger {
      background: var(--red-bg);
      border-color: var(--red);
      color: #fca5a5;
    }

    .btn-danger:hover {
      background: rgba(239, 68, 68, 0.28);
    }

    .btn-amber {
      background: var(--amber-bg);
      border-color: var(--amber);
      color: #fcd34d;
    }

    .btn-amber:hover {
      background: rgba(245, 158, 11, 0.28);
    }

    .btn-green {
      background: var(--green-bg);
      border-color: var(--green);
      color: #6ee7b7;
    }

    /* Alert Banner */
    .banner {
      border-radius: 14px;
      padding: 16px 20px;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      border: 1px solid;
      transition: 0.25s;
    }

    .banner.normal {
      background: var(--green-bg);
      border-color: rgba(16, 185, 129, 0.4);
      color: #a7f3d0;
    }

    .banner.alert {
      background: var(--red-bg);
      border-color: var(--red);
      color: #fecaca;
      animation: pulseBorder 1.2s infinite;
    }

    @keyframes pulseBorder {
      0%, 100% { box-shadow: 0 0 0 0 rgba(239, 68, 68, 0.45); }
      50% { box-shadow: 0 0 0 8px rgba(239, 68, 68, 0); }
    }

    .banner-left {
      display: flex;
      align-items: center;
      gap: 14px;
    }

    .status-dot {
      width: 14px;
      height: 14px;
      border-radius: 50%;
      flex-shrink: 0;
    }

    .banner.normal .status-dot {
      background: var(--green);
      box-shadow: 0 0 10px var(--green);
    }

    .banner.alert .status-dot {
      background: var(--red);
      box-shadow: 0 0 14px var(--red);
    }

    .banner-title {
      font-size: 1.05rem;
      font-weight: 700;
    }

    .banner-sub {
      font-size: 0.85rem;
      opacity: 0.9;
    }

    /* Simulation Toolbar */
    .sim-bar {
      background: #172033;
      border: 1px dashed #3b82f6;
      border-radius: 12px;
      padding: 12px 16px;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      font-size: 0.85rem;
    }

    .sim-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
    }

    /* KPI Cards */
    .kpi-grid {
      display: grid;
      grid-template-columns: repeat(4, minmax(0, 1fr));
      gap: 16px;
    }

    .card {
      background: var(--panel);
      border: 1px solid var(--panel-border);
      border-radius: 14px;
      padding: 18px;
    }

    .kpi-label {
      font-size: 0.82rem;
      color: var(--muted);
      text-transform: uppercase;
      letter-spacing: 0.05em;
      font-weight: 600;
    }

    .kpi-value {
      font-size: 2.05rem;
      font-weight: 700;
      margin: 8px 0 4px;
      font-variant-numeric: tabular-nums;
    }

    .kpi-note {
      font-size: 0.8rem;
      color: var(--muted);
    }

    .val-blue { color: #60a5fa; }
    .val-cyan { color: #22d3ee; }
    .val-amber { color: #fbbf24; }
    .val-red { color: #f87171; }
    .val-green { color: #34d399; }

    /* Middle Grid: Status Indicators + Chart */
    .mid-grid {
      display: grid;
      grid-template-columns: 360px 1fr;
      gap: 16px;
    }

    .status-stack {
      display: flex;
      flex-direction: column;
      gap: 16px;
    }

    .indicator-card {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 14px;
    }

    .led-badge {
      padding: 8px 14px;
      border-radius: 999px;
      font-size: 0.82rem;
      font-weight: 700;
      letter-spacing: 0.04em;
      text-transform: uppercase;
      white-space: nowrap;
      border: 1px solid;
    }

    .badge-safe {
      background: var(--green-bg);
      color: #6ee7b7;
      border-color: rgba(16, 185, 129, 0.5);
    }

    .badge-danger {
      background: var(--red-bg);
      color: #fca5a5;
      border-color: var(--red);
    }

    .badge-warn {
      background: var(--amber-bg);
      color: #fcd34d;
      border-color: var(--amber);
    }

    .chart-wrap {
      position: relative;
      height: 255px;
      width: 100%;
      margin-top: 10px;
    }

    /* Bottom Grid: GPS Map + Event Log */
    .bottom-grid {
      display: grid;
      grid-template-columns: 1.4fr 1fr;
      gap: 16px;
    }

    .card-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      margin-bottom: 12px;
    }

    .card-title {
      font-size: 1rem;
      font-weight: 700;
    }

    #map {
      height: 310px;
      width: 100%;
      border-radius: 10px;
      border: 1px solid var(--panel-border);
      z-index: 1;
    }

    .coords-bar {
      display: flex;
      flex-wrap: wrap;
      gap: 16px;
      margin-top: 10px;
      font-size: 0.85rem;
      color: var(--muted);
    }

    .coords-bar span strong {
      color: var(--text);
    }

    .log-list {
      list-style: none;
      max-height: 330px;
      overflow-y: auto;
      display: flex;
      flex-direction: column;
      gap: 8px;
    }

    .log-item {
      background: #0f172a;
      border: 1px solid var(--panel-border);
      border-left: 4px solid var(--blue);
      border-radius: 8px;
      padding: 10px 12px;
      font-size: 0.84rem;
    }

    .log-item.theft { border-left-color: var(--red); }
    .log-item.tamper { border-left-color: var(--amber); }
    .log-item.safe { border-left-color: var(--green); }

    .log-time {
      font-size: 0.75rem;
      color: var(--muted);
      margin-bottom: 2px;
    }

    .hidden {
      display: none !important;
    }

    @media (max-width: 1024px) {
      .kpi-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); }
      .mid-grid { grid-template-columns: 1fr; }
      .bottom-grid { grid-template-columns: 1fr; }
    }

    @media (max-width: 560px) {
      .kpi-grid { grid-template-columns: 1fr; }
      .ip-box input { width: 150px; }
    }
  </style>
</head>
<body>
  <div class="container">
    <!-- HEADER -->
    <header>
      <div class="brand">
        <h1>⚡ GridGuard — Energy Theft &amp; Tamper Monitor</h1>
        <p id="connSubtitle">Mode: Simulation (Built-in test data) • Last update: --</p>
      </div>

      <div class="controls">
        <div class="mode-toggle">
          <button id="btnSimMode" class="mode-btn active" onclick="setMode('sim')">Simulation Mode</button>
          <button id="btnLiveMode" class="mode-btn" onclick="setMode('live')">Live ESP32 Mode</button>
        </div>

        <div id="espIpGroup" class="ip-box hidden">
          <input
            id="espUrlInput"
            type="text"
            value="http://192.168.43.100/data"
            placeholder="http://<ESP32-IP>/data"
          />
          <button class="btn" onclick="saveEspUrl()">Connect</button>
        </div>
      </div>
    </header>

    <!-- TOP ALERT BANNER -->
    <div id="alertBanner" class="banner normal">
      <div class="banner-left">
        <div class="status-dot"></div>
        <div>
          <div id="bannerTitle" class="banner-title">SYSTEM NORMAL — POWER LINE SECURE</div>
          <div id="bannerSub" class="banner-sub">Input and output currents match within safe tolerance. Enclosure sealed.</div>
        </div>
      </div>
      <div id="ledMirror" class="led-badge badge-safe">GREEN LED ON • BUZZER OFF</div>
    </div>

    <!-- SIMULATION CONTROLS (Visible only in Simulation Mode) -->
    <div id="simBar" class="sim-bar">
      <div>
        <strong>Demo Simulator Active:</strong> Test your dashboard before wiring the ESP32, or use these buttons during testing.
      </div>
      <div class="sim-actions">
        <button class="btn btn-green" onclick="setSimScenario('normal')">Normal Load</button>
        <button class="btn btn-danger" onclick="setSimScenario('theft')">Simulate Energy Theft</button>
        <button class="btn btn-amber" onclick="setSimScenario('tamper')">Simulate Magnet Tamper</button>
        <button class="btn btn-danger" onclick="setSimScenario('both')">Simulate Both</button>
      </div>
    </div>

    <!-- 4 KPI CARDS: Current In, Current Out, Current Difference, Current Theft -->
    <section class="kpi-grid">
      <div class="card">
        <div class="kpi-label">Current Input (ACS712 #1)</div>
        <div id="valIn" class="kpi-value val-blue">0.00 A</div>
        <div class="kpi-note">Supply side entering meter</div>
      </div>

      <div class="card">
        <div class="kpi-label">Current Output (ACS712 #2)</div>
        <div id="valOut" class="kpi-value val-cyan">0.00 A</div>
        <div class="kpi-note">Authorized load (9W LED bulbs)</div>
      </div>

      <div class="card">
        <div class="kpi-label">Current Difference</div>
        <div id="valDiff" class="kpi-value val-amber">0.00 A</div>
        <div class="kpi-note">Input minus Output (|I_in − I_out|)</div>
      </div>

      <div class="card">
        <div class="kpi-label">Current Theft</div>
        <div id="valTheft" class="kpi-value val-green">0.00 A</div>
        <div id="noteTheft" class="kpi-note">No unauthorized bypass detected</div>
      </div>
    </section>

    <!-- MIDDLE ROW: Theft Indication + Physical Tampering + Live Graph -->
    <section class="mid-grid">
      <div class="status-stack">
        <!-- Theft Indication Card -->
        <div class="card indicator-card">
          <div>
            <div class="kpi-label">Theft Indication</div>
            <div id="theftStatusText" style="font-size:1.15rem;font-weight:700;margin-top:6px;">No Theft</div>
            <div class="kpi-note" style="margin-top:4px;">Hardware: Red / Green LED + Buzzer</div>
          </div>
          <span id="theftBadge" class="led-badge badge-safe">NORMAL</span>
        </div>

        <!-- Physical Tampering Card (Reed Switch + Magnet) -->
        <div class="card indicator-card">
          <div>
            <div class="kpi-label">Physical Tampering (Reed Switch)</div>
            <div id="tamperStatusText" style="font-size:1.15rem;font-weight:700;margin-top:6px;">Enclosure Sealed</div>
            <div id="tamperSubText" class="kpi-note" style="margin-top:4px;">Magnet aligned with reed switch</div>
          </div>
          <span id="tamperBadge" class="led-badge badge-safe">SAFE</span>
        </div>

        <!-- Quick Telemetry Summary -->
        <div class="card">
          <div class="kpi-label">Hardware Health</div>
          <div style="margin-top:8px;font-size:0.88rem;display:flex;flex-direction:column;gap:6px;">
            <div>MCU: <strong>ESP32 DEVKIT V1</strong></div>
            <div>Sensors: <strong>2× ACS712 + Reed Switch + GPS</strong></div>
            <div>Connection: <strong id="connHealth">Simulated (Local)</strong></div>
          </div>
        </div>
      </div>

      <!-- Live Current Chart -->
      <div class="card">
        <div class="card-header">
          <div class="card-title">Real-Time Current Comparison (Input vs Output)</div>
          <span style="font-size:0.8rem;color:var(--muted);">Updates every 1s</span>
        </div>
        <div class="chart-wrap">
          <canvas id="currentChart"></canvas>
        </div>
      </div>
    </section>

    <!-- BOTTOM ROW: GPS Map + Incident Log -->
    <section class="bottom-grid">
      <div class="card">
        <div class="card-header">
          <div class="card-title">GPS Location (Pole / Meter Unit)</div>
          <button class="btn" onclick="centerMap()">Center Map</button>
        </div>
        <div id="map"></div>
        <div class="coords-bar">
          <span>Latitude: <strong id="valLat">--</strong></span>
          <span>Longitude: <strong id="valLng">--</strong></span>
          <span>GPS Status: <strong id="gpsStatus">--</strong></span>
        </div>
      </div>

      <div class="card">
        <div class="card-header">
          <div class="card-title">Live Event &amp; Tamper Log</div>
          <button class="btn" onclick="clearLogs()">Clear</button>
        </div>
        <ul id="logList" class="log-list">
          <li class="log-item safe">
            <div class="log-time">System Started</div>
            <div>Dashboard initialized and waiting for readings.</div>
          </li>
        </ul>
      </div>
    </section>
  </div>

  <script>
    // =========================================================
    // STATE & CONFIGURATION
    // =========================================================
    let mode = "sim"; // "sim" or "live"
    let simScenario = "normal"; // "normal", "theft", "tamper", "both"
    let espUrl = localStorage.getItem("esp32_data_url") || "http://192.168.43.100/data";
    document.getElementById("espUrlInput").value = espUrl;

    let lastTheftState = false;
    let lastTamperState = false;
    let currentLat = 12.9716;
    let currentLng = 77.5946;
    let mapInitialized = false;

    // =========================================================
    // CHART.JS SETUP (Current Input vs Output)
    // =========================================================
    const ctx = document.getElementById("currentChart").getContext("2d");
    const maxPoints = 25;
    const currentChart = new Chart(ctx, {
      type: "line",
      data: {
        labels: [],
        datasets: [
          {
            label: "Current Input (A)",
            data: [],
            borderColor: "#60a5fa",
            backgroundColor: "rgba(96, 165, 250, 0.15)",
            borderWidth: 2.5,
            tension: 0.3,
            fill: true,
            pointRadius: 2
          },
          {
            label: "Current Output (A)",
            data: [],
            borderColor: "#22d3ee",
            backgroundColor: "rgba(34, 211, 238, 0.10)",
            borderWidth: 2.5,
            tension: 0.3,
            fill: true,
            pointRadius: 2
          }
        ]
      },
      options: {
        responsive: true,
        maintainAspectRatio: false,
        animation: false,
        scales: {
          x: {
            ticks: { color: "#9ca3af", maxTicksLimit: 6 },
            grid: { color: "rgba(255,255,255,0.05)" }
          },
          y: {
            beginAtZero: true,
            suggestedMax: 1.5,
            ticks: { color: "#9ca3af" },
            grid: { color: "rgba(255,255,255,0.08)" }
          }
        },
        plugins: {
          legend: {
            labels: { color: "#e5e7eb" }
          }
        }
      }
    });

    // =========================================================
    // LEAFLET.JS GPS MAP SETUP
    // =========================================================
    const map = L.map("map").setView([currentLat, currentLng], 15);
    L.tileLayer("https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png", {
      maxZoom: 19,
      attribution: "&copy; OpenStreetMap contributors"
    }).addTo(map);

    const normalIcon = L.circleMarker([currentLat, currentLng], {
      radius: 10,
      color: "#10b981",
      fillColor: "#10b981",
      fillOpacity: 0.85,
      weight: 3
    }).addTo(map).bindPopup("GridGuard Unit #1");

    function centerMap() {
      map.setView([currentLat, currentLng], 16);
    }

    // =========================================================
    // MODE & SCENARIO SWITCHING
    // =========================================================
    function setMode(newMode) {
      mode = newMode;
      document.getElementById("btnSimMode").classList.toggle("active", mode === "sim");
      document.getElementById("btnLiveMode").classList.toggle("active", mode === "live");
      document.getElementById("simBar").classList.toggle("hidden", mode !== "sim");
      document.getElementById("espIpGroup").classList.toggle("hidden", mode !== "live");

      if (mode === "sim") {
        document.getElementById("connHealth").textContent = "Simulated (Local)";
      } else {
        document.getElementById("connHealth").textContent = "Connecting to ESP32...";
      }
    }

    function saveEspUrl() {
      const input = document.getElementById("espUrlInput").value.trim();
      if (!input) return;
      espUrl = input.startsWith("http") ? input : `http://${input}/data`;
      document.getElementById("espUrlInput").value = espUrl;
      localStorage.setItem("esp32_data_url", espUrl);
      addLog("info", `Switched ESP32 endpoint to ${espUrl}`);
      fetchLiveData();
    }

    function setSimScenario(scenario) {
      simScenario = scenario;
    }

    // =========================================================
    // LOGGING HELPER
    // =========================================================
    function addLog(type, message) {
      const list = document.getElementById("logList");
      const li = document.createElement("li");
      li.className = `log-item ${type}`;
      const time = new Date().toLocaleTimeString();
      li.innerHTML = `<div class="log-time">${time}</div><div>${message}</div>`;
      list.prepend(li);
      while (list.children.length > 30) {
        list.removeChild(list.lastChild);
      }
    }

    function clearLogs() {
      document.getElementById("logList").innerHTML = "";
    }

    // =========================================================
    // UPDATE DASHBOARD UI WITH SENSOR DATA
    // =========================================================
    function updateDashboard(data) {
      const cIn = Number(data.current_in || 0);
      const cOut = Number(data.current_out || 0);
      const cDiff = Number(data.current_diff ?? Math.abs(cIn - cOut));
      const theftDetected = Boolean(data.theft_detected);
      const cTheft = Number(data.current_theft ?? (theftDetected ? cDiff : 0));
      const tamperDetected = Boolean(data.tamper_detected);
      const lat = Number(data.lat);
      const lng = Number(data.lng);
      const gpsFixed = data.gps_fixed !== undefined ? Boolean(data.gps_fixed) : true;

      // Update KPI values
      document.getElementById("valIn").textContent = `${cIn.toFixed(2)} A`;
      document.getElementById("valOut").textContent = `${cOut.toFixed(2)} A`;
      document.getElementById("valDiff").textContent = `${cDiff.toFixed(2)} A`;

      const valTheftEl = document.getElementById("valTheft");
      const noteTheftEl = document.getElementById("noteTheft");
      valTheftEl.textContent = `${cTheft.toFixed(2)} A`;
      if (theftDetected) {
        valTheftEl.className = "kpi-value val-red";
        noteTheftEl.textContent = "Unauthorized load / bypass active!";
      } else {
        valTheftEl.className = "kpi-value val-green";
        noteTheftEl.textContent = "No unauthorized bypass detected";
      }

      // Theft Indication Card
      const theftText = document.getElementById("theftStatusText");
      const theftBadge = document.getElementById("theftBadge");
      if (theftDetected) {
        theftText.textContent = "THEFT DETECTED";
        theftText.style.color = "#f87171";
        theftBadge.textContent = "ALERT";
        theftBadge.className = "led-badge badge-danger";
      } else {
        theftText.textContent = "No Theft";
        theftText.style.color = "#34d399";
        theftBadge.textContent = "NORMAL";
        theftBadge.className = "led-badge badge-safe";
      }

      // Physical Tampering Card (Reed Switch + Magnet)
      const tamperText = document.getElementById("tamperStatusText");
      const tamperSub = document.getElementById("tamperSubText");
      const tamperBadge = document.getElementById("tamperBadge");
      if (tamperDetected) {
        tamperText.textContent = "TAMPERING DETECTED!";
        tamperText.style.color = "#fbbf24";
        tamperSub.textContent = "Magnet removed — reed switch opened!";
        tamperBadge.textContent = "TAMPERED";
        tamperBadge.className = "led-badge badge-warn";
      } else {
        tamperText.textContent = "Enclosure Sealed";
        tamperText.style.color = "#34d399";
        tamperSub.textContent = "Magnet aligned with reed switch";
        tamperBadge.textContent = "SAFE";
        tamperBadge.className = "led-badge badge-safe";
      }

      // Top Alert Banner & Hardware LED Mirror
      const banner = document.getElementById("alertBanner");
      const bannerTitle = document.getElementById("bannerTitle");
      const bannerSub = document.getElementById("bannerSub");
      const ledMirror = document.getElementById("ledMirror");

      if (theftDetected || tamperDetected) {
        banner.className = "banner alert";
        ledMirror.className = "led-badge badge-danger";
        ledMirror.textContent = "RED LED ON • BUZZER ON";

        if (theftDetected && tamperDetected) {
          bannerTitle.textContent = "CRITICAL ALERT: ENERGY THEFT & PHYSICAL TAMPERING!";
          bannerSub.textContent = `Bypass current ${cTheft.toFixed(2)} A detected and meter box opened.`;
        } else if (theftDetected) {
          bannerTitle.textContent = "ALERT: ENERGY THEFT DETECTED!";
          bannerSub.textContent = `Unauthorized tap drawing ${cTheft.toFixed(2)} A between input and output sensors.`;
        } else {
          bannerTitle.textContent = "ALERT: PHYSICAL TAMPERING DETECTED!";
          bannerSub.textContent = "Reed switch triggered — magnet moved away from enclosure.";
        }
      } else {
        banner.className = "banner normal";
        ledMirror.className = "led-badge badge-safe";
        ledMirror.textContent = "GREEN LED ON • BUZZER OFF";
        bannerTitle.textContent = "SYSTEM NORMAL — POWER LINE SECURE";
        bannerSub.textContent = "Input and output currents match within safe tolerance. Enclosure sealed.";
      }

      // Log State Changes Only (avoid flooding log every second)
      if (theftDetected && !lastTheftState) {
        addLog("theft", `Energy Theft started! Difference: ${cTheft.toFixed(2)} A at (${lat.toFixed(4)}, ${lng.toFixed(4)})`);
      } else if (!theftDetected && lastTheftState) {
        addLog("safe", "Energy Theft cleared. Line current balanced.");
      }

      if (tamperDetected && !lastTamperState) {
        addLog("tamper", `Physical Tampering detected (Reed Switch opened) at (${lat.toFixed(4)}, ${lng.toFixed(4)})`);
      } else if (!tamperDetected && lastTamperState) {
        addLog("safe", "Physical enclosure re-sealed (Magnet aligned).");
      }

      lastTheftState = theftDetected;
      lastTamperState = tamperDetected;

      // Update Live Chart
      const nowLabel = new Date().toLocaleTimeString([], { hour12: false });
      currentChart.data.labels.push(nowLabel);
      currentChart.data.datasets[0].data.push(cIn);
      currentChart.data.datasets[1].data.push(cOut);

      if (currentChart.data.labels.length > maxPoints) {
        currentChart.data.labels.shift();
        currentChart.data.datasets[0].data.shift();
        currentChart.data.datasets[1].data.shift();
      }
      currentChart.update();

      // Update GPS Map
      if (!Number.isNaN(lat) && !Number.isNaN(lng) && (lat !== 0 || lng !== 0)) {
        currentLat = lat;
        currentLng = lng;
        normalIcon.setLatLng([lat, lng]);

        const isAlert = theftDetected || tamperDetected;
        normalIcon.setStyle({
          color: isAlert ? "#ef4444" : "#10b981",
          fillColor: isAlert ? "#ef4444" : "#10b981"
        });

        normalIcon.setPopupContent(
          `<b>GridGuard Unit #1</b><br>` +
          `Theft: ${theftDetected ? "YES (" + cTheft.toFixed(2) + " A)" : "No"}<br>` +
          `Tamper: ${tamperDetected ? "YES" : "No"}`
        );

        if (!mapInitialized) {
          map.setView([lat, lng], 16);
          mapInitialized = true;
        }
      }

      document.getElementById("valLat").textContent = Number.isNaN(lat) ? "--" : lat.toFixed(6);
      document.getElementById("valLng").textContent = Number.isNaN(lng) ? "--" : lng.toFixed(6);
      document.getElementById("gpsStatus").textContent = gpsFixed ? "Satellite Fix OK" : "Indoor Fallback Coords";

      const modeLabel = mode === "sim" ? "Simulation" : "Live ESP32";
      document.getElementById("connSubtitle").textContent =
        `Mode: ${modeLabel} • Last update: ${new Date().toLocaleTimeString()}`;
    }

    // =========================================================
    // DATA LOOP (SIMULATION OR LIVE ESP32 FETCH)
    // =========================================================
    function generateSimulatedData() {
      const noise1 = (Math.random() - 0.5) * 0.04;
      const noise2 = (Math.random() - 0.5) * 0.04;

      let cOut = 0.40 + noise2; // e.g., ~9W bulb load
      let cIn = cOut + noise1;
      let tamper = false;

      if (simScenario === "theft" || simScenario === "both") {
        cIn = cOut + 0.55 + (Math.random() * 0.08);
      }
      if (simScenario === "tamper" || simScenario === "both") {
        tamper = true;
      }

      const cDiff = Math.max(0, cIn - cOut);
      const theft = cDiff > 0.15;

      return {
        current_in: cIn,
        current_out: cOut,
        current_diff: cDiff,
        theft_detected: theft,
        current_theft: theft ? cDiff : 0,
        tamper_detected: tamper,
        lat: 12.9716,
        lng: 77.5946,
        gps_fixed: true
      };
    }

    async function fetchLiveData() {
      try {
        const res = await fetch(espUrl, { cache: "no-store" });
        if (!res.ok) throw new Error(`HTTP ${res.status}`);
        const data = await res.json();
        document.getElementById("connHealth").textContent = "Connected (Wi-Fi OK)";
        updateDashboard(data);
      } catch (err) {
        document.getElementById("connHealth").textContent = `Offline / Waiting (${err.message})`;
      }
    }

    setInterval(() => {
      if (mode === "sim") {
        updateDashboard(generateSimulatedData());
      } else {
        fetchLiveData();
      }
    }, 1000);

    // Run immediately on load
    updateDashboard(generateSimulatedData());
  </script>
</body>
</html>
```
## ESP32.ino:
```
/*
 * GridGuard — ESP32 DEVKIT V1 Firmware for Energy Theft & Physical Tamper Dashboard
 * 
 * Required Libraries (Install via Arduino IDE -> Library Manager):
 *   1. TinyGPSPlus (by Mikal Hart)
 *   Built-in ESP32 libraries: WiFi.h, WebServer.h
 *
 * IMPORTANT HARDWARE NOTES:
 *   1. Use ADC1 pins (GPIO 34 & 35) for ACS712 sensors because ADC2 pins cannot be read while Wi-Fi is ON.
 *   2. ACS712 outputs up to ~4.5V when powered at 5V. ESP32 GPIO max is 3.3V!
 *      Use a resistor voltage divider (e.g., 10k ohm + 20k ohm) on each ACS712 OUT pin -> ESP32 pin
 *      to safely scale 5V down to 3.3V.
 *   3. Set IS_AC_LOAD = true for AC mains bulbs, or false for DC breadboard bulbs.
 */

#include <WiFi.h>
#include <WebServer.h>
#include <TinyGPSPlus.h>

// ================= WIFI CREDENTIALS =================
const char* WIFI_SSID = "YOUR_PHONE_HOTSPOT_NAME";
const char* WIFI_PASS = "YOUR_HOTSPOT_PASSWORD";

// ================= PIN DEFINITIONS ==================
#define PIN_ACS_IN     34   // ACS712 #1 (Input current) - ADC1
#define PIN_ACS_OUT    35   // ACS712 #2 (Output current) - ADC1
#define PIN_REED       27   // Reed switch (wired between GPIO 27 and GND)
#define PIN_GREEN_LED  25   // Green LED (Normal)
#define PIN_RED_LED    26   // Red LED (Theft / Tamper Alert)
#define PIN_BUZZER     33   // Buzzer
#define GPS_RX_PIN     16   // Connect to GPS module TX
#define GPS_TX_PIN     17   // Connect to GPS module RX

// ================= CALIBRATION & THRESHOLDS =========
// Sensitivity: 0.185 V/A for ACS712-5A, 0.100 V/A for ACS712-20A, 0.066 V/A for ACS712-30A
const float ACS_SENSITIVITY = 0.185;
// If using a 10k (top) + 20k (bottom) voltage divider (5V -> 3.33V), divider ratio = 3.33 / 5.0 = 0.667
// Set to 1.0 if no divider is used (only safe if sensor output stays <= 3.3V).
const float VOLTAGE_DIVIDER_RATIO = 0.667;

const bool  IS_AC_LOAD      = true;  // true = AC RMS measurement, false = DC measurement
// Note: A 9W bulb draws ~0.75A at 12V DC, or ~0.04A at 230V AC (~0.08A at 110V AC).
// Adjust THEFT_THRESHOLD to match your bulb voltage & sensor noise (e.g., 0.15A for 12V DC, 0.03A for 230V AC).
const float THEFT_THRESHOLD = 0.15;

// Fallback coordinates when GPS has no satellite fix indoors (update to your hackathon venue)
const double FALLBACK_LAT = 12.971600;
const double FALLBACK_LNG = 77.594600;

WebServer server(80);
TinyGPSPlus gps;
HardwareSerial gpsSerial(2);

float zeroVoltageIn  = 1.65;
float zeroVoltageOut = 1.65;

float currentIn    = 0.0;
float currentOut   = 0.0;
float currentDiff  = 0.0;
bool  theftActive  = false;
bool  tamperActive = false;

double currentLat = FALLBACK_LAT;
double currentLng = FALLBACK_LNG;
bool   gpsFixed   = false;

// Read average ADC voltage at ESP32 pin
float readPinVoltage(int pin) {
  int raw = analogRead(pin);
  return (raw / 4095.0) * 3.3;
}

// Auto-calibrate zero-current midpoint voltage on startup (keep load OFF for 2 seconds at boot)
float calibrateZeroPoint(int pin) {
  double sum = 0;
  for (int i = 0; i < 500; i++) {
    sum += readPinVoltage(pin);
    delay(2);
  }
  return sum / 500.0;
}

// Measure current (Amps)
float measureCurrent(int pin, float zeroV) {
  if (IS_AC_LOAD) {
    // Sample ~100ms (covers 5-6 cycles of 50Hz/60Hz AC) and compute RMS
    unsigned long start = millis();
    double sqSum = 0;
    int count = 0;
    while (millis() - start < 100) {
      float v = readPinVoltage(pin) - zeroV;
      sqSum += (v * v);
      count++;
    }
    float vRms = sqrt(sqSum / max(1, count));
    float realSensorVrms = vRms / VOLTAGE_DIVIDER_RATIO;
    float amps = realSensorVrms / ACS_SENSITIVITY;
    return (amps < 0.04) ? 0.0 : amps; // Small deadband for ADC noise
  } else {
    double sum = 0;
    for (int i = 0; i < 100; i++) {
      sum += readPinVoltage(pin);
      delay(1);
    }
    float avgV = (sum / 100.0) - zeroV;
    float realDeltaV = fabs(avgV) / VOLTAGE_DIVIDER_RATIO;
    float amps = realDeltaV / ACS_SENSITIVITY;
    return (amps < 0.04) ? 0.0 : amps;
  }
}

// HTTP GET /data -> Returns JSON with CORS header for dashboard.html
void handleData() {
  server.sendHeader("Access-Control-Allow-Origin", "*");
  server.sendHeader("Access-Control-Allow-Methods", "GET, OPTIONS");
  server.sendHeader("Access-Control-Allow-Headers", "Content-Type");

  float theftCurrent = theftActive ? currentDiff : 0.0;

  String json = "{";
  json += "\"current_in\":" + String(currentIn, 3) + ",";
  json += "\"current_out\":" + String(currentOut, 3) + ",";
  json += "\"current_diff\":" + String(currentDiff, 3) + ",";
  json += "\"theft_detected\":" + String(theftActive ? "true" : "false") + ",";
  json += "\"current_theft\":" + String(theftCurrent, 3) + ",";
  json += "\"tamper_detected\":" + String(tamperActive ? "true" : "false") + ",";
  json += "\"lat\":" + String(currentLat, 6) + ",";
  json += "\"lng\":" + String(currentLng, 6) + ",";
  json += "\"gps_fixed\":" + String(gpsFixed ? "true" : "false");
  json += "}";

  server.send(200, "application/json", json);
}

void handleRoot() {
  server.send(200, "text/plain", "ESP32 Energy Theft Detector Online. Open /data for JSON telemetry.");
}

void setup() {
  Serial.begin(115200);
  gpsSerial.begin(9600, SERIAL_8N1, GPS_RX_PIN, GPS_TX_PIN);

  pinMode(PIN_REED, INPUT_PULLUP);
  pinMode(PIN_GREEN_LED, OUTPUT);
  pinMode(PIN_RED_LED, OUTPUT);
  pinMode(PIN_BUZZER, OUTPUT);

  analogReadResolution(12);

  Serial.println("Calibrating ACS712 zero points (keep load off)...");
  zeroVoltageIn  = calibrateZeroPoint(PIN_ACS_IN);
  zeroVoltageOut = calibrateZeroPoint(PIN_ACS_OUT);
  Serial.printf("Zero V In: %.3fV, Zero V Out: %.3fV\n", zeroVoltageIn, zeroVoltageOut);

  WiFi.begin(WIFI_SSID, WIFI_PASS);
  Serial.print("Connecting to WiFi");
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  Serial.println("\nConnected! ESP32 IP Address: " + WiFi.localIP().toString());
  Serial.println("Enter this URL in your dashboard: http://" + WiFi.localIP().toString() + "/data");

  server.on("/", handleRoot);
  server.on("/data", handleData);
  server.begin();
}

void feedGPS() {
  while (gpsSerial.available() > 0) {
    gps.encode(gpsSerial.read());
  }
  if (gps.location.isValid()) {
    currentLat = gps.location.lat();
    currentLng = gps.location.lng();
    gpsFixed   = true;
  }
}

void loop() {
  feedGPS();

  // 2. Measure currents & detect theft
  currentIn = measureCurrent(PIN_ACS_IN, zeroVoltageIn);
  feedGPS();
  currentOut = measureCurrent(PIN_ACS_OUT, zeroVoltageOut);
  feedGPS();

  currentDiff = fabs(currentIn - currentOut);
  theftActive = (currentDiff > THEFT_THRESHOLD);

  // 3. Read Reed Switch (With magnet close = LOW = Safe; Magnet removed = HIGH = Tamper)
  tamperActive = (digitalRead(PIN_REED) == HIGH);

  // 4. Drive Green/Red LEDs and Buzzer
  bool anyAlert = theftActive || tamperActive;
  digitalWrite(PIN_RED_LED, anyAlert ? HIGH : LOW);
  digitalWrite(PIN_GREEN_LED, anyAlert ? LOW : HIGH);
  digitalWrite(PIN_BUZZER, anyAlert ? HIGH : LOW);

  // 5. Handle dashboard HTTP requests
  server.handleClient();
}
```


## 2.7 Sample serial monitor output

## THEFT DETECTION WITHOUT PHYSICAL TAMPERING:
<img width="1600" height="761" alt="Without tampering" src="https://github.com/user-attachments/assets/13c30263-d3a2-4b5b-9ef3-d147df6a329b" />
## THEFT DETECTION WITH PHYSICAL TAMPERING:
<img width="1847" height="862" alt="With tampering" src="https://github.com/user-attachments/assets/7444546c-519c-45b5-b4fd-cb0057f1b46b" />



## 2.8 Important implementation notes

Mention which features are implemented in the supplied code and which are not. In particular, the ZMPT101B is listed in the hardware requirements but is not read by the supplied program. The GPS information is displayed locally; the supplied code does not implement Wi-Fi dashboard transmission. If the code uses a timed demonstration alert, clearly label it as simulation behavior rather than actual theft detection.

Expected contribution: Complete source code, algorithm, and explanation of the software operation.
