  [kamala-fx.html](https://github.com/user-attachments/files/27278722/kamala-fx.html)<!DOCTYPE html>
  <html lang="en">
  <head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>KAMALA FX — Institutional Intelligence</title>
  <style>
  @import url('https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@300;400;500;600;700&family=JetBrains+Mono:wght@300;400;600;700&family=Syne:wght@700;800&display=swap');
  
  :root {
    --void: #04060a;
    --deep: #080d14;
    --base: #0c1420;
    --surface: #111c2d;
    --raised: #162236;
    --border: rgba(255,255,255,0.06);
    --border2: rgba(255,255,255,0.1);
    --ice: #e8f4ff;
    --ice2: #b8d4f0;
    --dim: #4a6480;
    --dim2: #2a3d55;
    --gold: #f0c040;
    --gold2: #e8a820;
    --emerald: #00e5a0;
    --ruby: #ff3355;
    --sapphire: #0090ff;
    --amber: #ff9500;
    --violet: #9060ff;
    --pulse: 0 0 0 rgba(0,229,160,0.4);
  }
  
  *, *::before, *::after { margin:0; padding:0; box-sizing:border-box; }
  
  html, body {
    height: 100%;
    background: var(--void);
    color: var(--ice);
    font-family: 'Space Grotesk', sans-serif;
    font-size: 13px;
    overflow: hidden;
  }
  
  .mono { font-family: 'JetBrains Mono', monospace; }
  .syne { font-family: 'Syne', sans-serif; }
  
  /* ─── GRID LAYOUT ─── */
  #app {
    display: grid;
    grid-template-rows: 48px 1fr 36px;
    grid-template-columns: 220px 1fr 260px;
    height: 100vh;
    gap: 0;
  }
  
  /* ─── TOPBAR ─── */
  #topbar {
    grid-column: 1 / -1;
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 0 16px;
    background: var(--deep);
    border-bottom: 1px solid var(--border);
    z-index: 50;
  }
  
  .brand {
    font-family: 'Syne', sans-serif;
    font-size: 15px;
    font-weight: 800;
    letter-spacing: 0.1em;
    color: var(--gold);
    text-transform: uppercase;
  }
  .brand span { color: var(--ice); opacity: 0.5; }
  
  #live-status {
    display: flex;
    align-items: center;
    gap: 8px;
    font-family: 'JetBrains Mono', monospace;
    font-size: 10px;
    color: var(--dim);
  }
  .pulse-dot {
    width: 6px; height: 6px;
    border-radius: 50%;
    background: var(--emerald);
    box-shadow: 0 0 8px var(--emerald);
    animation: blink 1.4s ease-in-out infinite;
  }
  @keyframes blink { 0%,100%{opacity:1} 50%{opacity:0.3} }
  
  #session-clock {
    display: flex;
    align-items: center;
    gap: 16px;
    font-family: 'JetBrains Mono', monospace;
    font-size: 10px;
  }
  .sess-tag {
    padding: 2px 8px;
    border-radius: 2px;
    font-size: 9px;
    font-weight: 700;
    letter-spacing: 0.1em;
    border: 1px solid;
  }
  .sess-asia   { color: #60a0ff; border-color: rgba(96,160,255,0.3); background: rgba(96,160,255,0.06); }
  .sess-london { color: #ffa020; border-color: rgba(255,160,32,0.3); background: rgba(255,160,32,0.06); }
  .sess-ny     { color: var(--emerald); border-color: rgba(0,229,160,0.3); background: rgba(0,229,160,0.06); }
  .sess-dead   { color: var(--dim); border-color: var(--dim2); background: transparent; }
  
  /* ─── LEFT PANEL ─── */
  #left-panel {
    grid-row: 2;
    background: var(--deep);
    border-right: 1px solid var(--border);
    display: flex;
    flex-direction: column;
    overflow: hidden;
  }
  
  .panel-label {
    padding: 10px 12px 8px;
    font-family: 'JetBrains Mono', monospace;
    font-size: 9px;
    font-weight: 700;
    letter-spacing: 0.15em;
    color: var(--dim);
    text-transform: uppercase;
    border-bottom: 1px solid var(--border);
    background: var(--void);
  }
  
  #symbol-list { overflow-y: auto; flex: 1; }
  #symbol-list::-webkit-scrollbar { width: 2px; }
  #symbol-list::-webkit-scrollbar-thumb { background: var(--dim2); }
  
  .sym-row {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 9px 12px;
    cursor: pointer;
    border-bottom: 1px solid rgba(255,255,255,0.03);
    transition: background 0.15s;
    position: relative;
  }
  .sym-row:hover { background: rgba(255,255,255,0.03); }
  .sym-row.active {
    background: rgba(0,229,160,0.06);
    border-left: 2px solid var(--emerald);
  }
  .sym-row.active::after {
    content: '';
    position: absolute;
    right: 0; top: 0; bottom: 0;
    width: 1px;
    background: var(--emerald);
    opacity: 0.3;
  }
  
  .sym-left { display: flex; flex-direction: column; gap: 2px; }
  .sym-name { font-size: 12px; font-weight: 600; color: var(--ice); letter-spacing: 0.02em; }
  .sym-type { font-size: 9px; color: var(--dim); letter-spacing: 0.08em; font-family: 'JetBrains Mono', monospace; }
  .sym-right { text-align: right; }
  .sym-price { font-family: 'JetBrains Mono', monospace; font-size: 11px; color: var(--ice); }
  .sym-chg { font-family: 'JetBrains Mono', monospace; font-size: 10px; font-weight: 600; }
  .up { color: var(--emerald); }
  .dn { color: var(--ruby); }
  
  .group-hdr {
    padding: 6px 12px 4px;
    font-size: 8px;
    font-family: 'JetBrains Mono', monospace;
    letter-spacing: 0.15em;
    color: var(--dim2);
    text-transform: uppercase;
    background: rgba(0,0,0,0.2);
  }
  
  /* ─── CENTER PANEL ─── */
  #center-panel {
    grid-row: 2;
    display: flex;
    flex-direction: column;
    background: var(--base);
    overflow: hidden;
  }
  
  #chart-topbar {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 6px 14px;
    background: var(--deep);
    border-bottom: 1px solid var(--border);
    flex-shrink: 0;
  }
  
  #chart-sym { font-family: 'Syne', sans-serif; font-size: 14px; font-weight: 800; color: var(--gold); letter-spacing: 0.05em; }
  #chart-price { font-family: 'JetBrains Mono', monospace; font-size: 16px; font-weight: 700; color: var(--ice); }
  #chart-chg { font-family: 'JetBrains Mono', monospace; font-size: 11px; }
  
  .tf-row { display: flex; gap: 2px; }
  .tf-btn {
    padding: 3px 10px;
    background: none;
    border: 1px solid var(--border);
    border-radius: 2px;
    color: var(--dim);
    font-family: 'JetBrains Mono', monospace;
    font-size: 9px;
    font-weight: 700;
    cursor: pointer;
    letter-spacing: 0.05em;
    transition: all 0.15s;
  }
  .tf-btn:hover { color: var(--ice2); border-color: var(--border2); }
  .tf-btn.on { background: rgba(0,229,160,0.1); border-color: rgba(0,229,160,0.4); color: var(--emerald); }
  
  #canvas-wrap {
    position: relative;
    flex: 1;
    min-height: 0;
  }
  #mainCanvas { display: block; width: 100%; height: 100%; }
  
  #canvas-legend {
    position: absolute;
    top: 8px; left: 10px;
    font-family: 'JetBrains Mono', monospace;
    font-size: 9px;
    display: flex;
    gap: 14px;
    pointer-events: none;
  }
  .leg-item { display: flex; align-items: center; gap: 4px; }
  .leg-dot { width: 8px; height: 2px; border-radius: 1px; }
  
  /* Bottom info strip */
  #strip {
    display: grid;
    grid-template-columns: repeat(6, 1fr);
    border-top: 1px solid var(--border);
    flex-shrink: 0;
  }
  .strip-cell {
    padding: 6px 10px;
    border-right: 1px solid var(--border);
    display: flex;
    flex-direction: column;
    gap: 2px;
  }
  .strip-cell:last-child { border-right: none; }
  .strip-label { font-size: 8px; font-family: 'JetBrains Mono', monospace; color: var(--dim); letter-spacing: 0.1em; }
  .strip-val { font-family: 'JetBrains Mono', monospace; font-size: 11px; font-weight: 600; }
  
  /* ─── RIGHT PANEL ─── */
  #right-panel {
    grid-row: 2;
    background: var(--deep);
    border-left: 1px solid var(--border);
    display: flex;
    flex-direction: column;
    overflow: hidden;
  }
  
  /* Tabs */
  .r-tabs { display: flex; border-bottom: 1px solid var(--border); flex-shrink: 0; }
  .r-tab {
    flex: 1;
    padding: 8px 4px;
    text-align: center;
    font-size: 8px;
    font-family: 'JetBrains Mono', monospace;
    font-weight: 700;
    letter-spacing: 0.1em;
    color: var(--dim);
    cursor: pointer;
    border-bottom: 2px solid transparent;
    transition: all 0.15s;
    background: none;
    border-top: none;
    border-left: none;
    border-right: none;
  }
  .r-tab:hover { color: var(--ice2); }
  .r-tab.on { color: var(--emerald); border-bottom-color: var(--emerald); }
  
  .r-tab-content { display: none; flex: 1; overflow-y: auto; }
  .r-tab-content.on { display: block; }
  .r-tab-content::-webkit-scrollbar { width: 2px; }
  .r-tab-content::-webkit-scrollbar-thumb { background: var(--dim2); }
  
  /* Verdict box */
  .verdict-box {
    margin: 10px;
    padding: 12px;
    border-radius: 4px;
    border: 1px solid;
    text-align: center;
  }
  .verdict-long  { border-color: rgba(0,229,160,0.4); background: rgba(0,229,160,0.06); }
  .verdict-short { border-color: rgba(255,51,85,0.4); background: rgba(255,51,85,0.06); }
  .verdict-flat  { border-color: rgba(255,149,0,0.4); background: rgba(255,149,0,0.05); }
  
  .verdict-dir {
    font-family: 'Syne', sans-serif;
    font-size: 20px;
    font-weight: 800;
    letter-spacing: 0.1em;
    margin-bottom: 4px;
  }
  .vd-long  { color: var(--emerald); }
  .vd-short { color: var(--ruby); }
  .vd-flat  { color: var(--amber); }
  
  .verdict-sub { font-size: 10px; color: var(--dim); font-family: 'JetBrains Mono', monospace; }
  
  /* Conviction meter */
  .conv-wrap { padding: 0 10px 8px; }
  .conv-label { display: flex; justify-content: space-between; font-size: 9px; font-family: 'JetBrains Mono', monospace; color: var(--dim); margin-bottom: 4px; }
  .conv-bar { height: 4px; background: var(--base); border-radius: 2px; overflow: hidden; }
  .conv-fill { height: 100%; border-radius: 2px; transition: width 0.6s cubic-bezier(0.4,0,0.2,1); }
  
  /* Section headers */
  .s-hdr {
    padding: 6px 10px 4px;
    font-size: 8px;
    font-family: 'JetBrains Mono', monospace;
    font-weight: 700;
    letter-spacing: 0.15em;
    color: var(--dim);
    text-transform: uppercase;
    border-top: 1px solid var(--border);
    margin-top: 4px;
    display: flex;
    align-items: center;
    gap: 6px;
  }
  .s-hdr-dot { width: 4px; height: 4px; border-radius: 50%; }
  
  /* Data rows */
  .d-row {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 5px 10px;
    border-bottom: 1px solid rgba(255,255,255,0.025);
  }
  .d-key { font-size: 10px; color: var(--dim); }
  .d-val { font-family: 'JetBrains Mono', monospace; font-size: 10px; font-weight: 600; }
  
  /* Signal badge */
  .sig {
    display: inline-flex;
    align-items: center;
    gap: 3px;
    padding: 1px 6px;
    border-radius: 2px;
    font-size: 9px;
    font-family: 'JetBrains Mono', monospace;
    font-weight: 700;
    letter-spacing: 0.05em;
  }
  .sig-bull { background: rgba(0,229,160,0.12); color: var(--emerald); }
  .sig-bear { background: rgba(255,51,85,0.12); color: var(--ruby); }
  .sig-neut { background: rgba(255,149,0,0.1); color: var(--amber); }
  .sig-hot  { background: rgba(144,96,255,0.12); color: var(--violet); }
  
  /* Alert items */
  .alert-item {
    margin: 6px 10px;
    padding: 7px 10px;
    border-radius: 3px;
    border-left: 2px solid;
    font-size: 10px;
    line-height: 1.5;
  }
  .a-crit  { border-color: var(--ruby);    background: rgba(255,51,85,0.06); color: var(--ruby); }
  .a-warn  { border-color: var(--amber);   background: rgba(255,149,0,0.05); color: var(--amber); }
  .a-info  { border-color: var(--sapphire);background: rgba(0,144,255,0.05); color: var(--sapphire); }
  .a-good  { border-color: var(--emerald); background: rgba(0,229,160,0.05); color: var(--emerald); }
  
  /* TF grid */
  .tf-grid {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr 1fr;
    gap: 4px;
    padding: 8px 10px;
  }
  .tf-cell {
    text-align: center;
    padding: 6px 4px;
    border: 1px solid var(--border);
    border-radius: 3px;
    background: var(--base);
  }
  .tf-cell-tf  { font-size: 8px; font-family: 'JetBrains Mono', monospace; color: var(--dim); margin-bottom: 3px; }
  .tf-cell-dir { font-size: 11px; font-weight: 700; font-family: 'JetBrains Mono', monospace; }
  
  /* Level rows */
  .lvl-row {
    display: flex;
    align-items: center;
    gap: 8px;
    padding: 4px 10px;
    border-bottom: 1px solid rgba(255,255,255,0.025);
  }
  .lvl-type { font-size: 9px; color: var(--dim); width: 28px; }
  .lvl-bar-wrap { flex: 1; height: 3px; background: var(--base); border-radius: 2px; }
  .lvl-bar-fill { height: 100%; border-radius: 2px; }
  .lvl-price { font-family: 'JetBrains Mono', monospace; font-size: 10px; font-weight: 600; width: 80px; text-align: right; }
  .lvl-label { font-size: 9px; color: var(--dim); width: 60px; text-align: right; }
  
  /* ─── BOTTOM BAR ─── */
  #bottombar {
    grid-column: 1 / -1;
    display: flex;
    align-items: center;
    gap: 0;
    background: var(--void);
    border-top: 1px solid var(--border);
    overflow: hidden;
    padding: 0 12px;
  }
  #ticker-scroll { flex: 1; overflow: hidden; position: relative; }
  #ticker-inner { display: flex; gap: 0; white-space: nowrap; animation: tickScroll 50s linear infinite; }
  @keyframes tickScroll { from{transform:translateX(0)} to{transform:translateX(-50%)} }
  .tick-item {
    display: inline-flex;
    align-items: center;
    gap: 6px;
    padding: 0 16px;
    border-right: 1px solid var(--border);
    font-family: 'JetBrains Mono', monospace;
    font-size: 10px;
  }
  .tick-sym { color: var(--dim); font-weight: 700; }
  #bottom-time { font-family: 'JetBrains Mono', monospace; font-size: 10px; color: var(--dim); flex-shrink: 0; padding-left: 12px; border-left: 1px solid var(--border); }
  
  /* ─── LOADING ─── */
  #loader {
    position: fixed;
    inset: 0;
    background: var(--void);
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    gap: 24px;
    z-index: 999;
  }
  .loader-brand { font-family: 'Syne', sans-serif; font-size: 28px; font-weight: 800; color: var(--gold); letter-spacing: 0.2em; }
  .loader-brand span { color: rgba(255,255,255,0.25); }
  .loader-track { width: 280px; height: 1px; background: var(--dim2); position: relative; }
  .loader-fill { height: 100%; background: linear-gradient(90deg, var(--gold), var(--emerald)); width: 0; animation: ldr 2.8s ease-out forwards; }
  @keyframes ldr { to { width: 100%; } }
  .loader-txt { font-family: 'JetBrains Mono', monospace; font-size: 10px; color: var(--dim); letter-spacing: 0.1em; }
  
  /* Scrollbars */
  ::-webkit-scrollbar { width: 3px; height: 3px; }
  ::-webkit-scrollbar-track { background: transparent; }
  ::-webkit-scrollbar-thumb { background: var(--dim2); border-radius: 2px; }
  </style>
  </head>
  <body>
  
  <!-- LOADER -->
  <div id="loader">
    <div class="loader-brand">KAMALA <span>FX</span></div>
    <div class="loader-track"><div class="loader-fill"></div></div>
    <div class="loader-txt" id="loader-msg">INITIALIZING INTELLIGENCE ENGINE...</div>
  </div>
  
  <div id="app">
  
    <!-- ═══ TOPBAR ═══ -->
    <div id="topbar">
      <div class="brand">KAMALA <span>FX</span> <span style="font-size:9px;font-family:'JetBrains Mono',monospace;color:var(--dim);letter-spacing:0.05em;font-weight:400">INSTITUTIONAL ANALYSIS</span></div>
      <div id="session-clock">
        <span id="sess-asia"   class="sess-tag sess-dead">ASIA</span>
        <span id="sess-london" class="sess-tag sess-dead">LONDON</span>
        <span id="sess-ny"     class="sess-tag sess-dead">NEW YORK</span>
        <span id="clk" style="color:var(--dim);font-size:10px">--:--:-- UTC</span>
      </div>
      <div id="live-status">
        <div class="pulse-dot" id="ws-dot" style="background:var(--amber);box-shadow:0 0 8px var(--amber)"></div>
        <span id="ws-label">CONNECTING</span>
        <span style="color:var(--dim2)">|</span>
        <span id="fetch-time" style="color:var(--dim)">—</span>
      </div>
    </div>
  
    <!-- ═══ LEFT PANEL ═══ -->
    <div id="left-panel">
      <div class="panel-label">Markets</div>
      <div id="symbol-list">
        <div class="group-hdr">Crypto</div>
        <!-- populated by JS -->
      </div>
    </div>
  
    <!-- ═══ CENTER ═══ -->
    <div id="center-panel">
      <div id="chart-topbar">
        <div style="display:flex;align-items:center;gap:14px">
          <span id="chart-sym">—</span>
          <span id="chart-price">—</span>
          <span id="chart-chg">—</span>
        </div>
        <div class="tf-row">
          <button class="tf-btn" onclick="changeTF('1m')">1M</button>
          <button class="tf-btn" onclick="changeTF('5m')">5M</button>
          <button class="tf-btn" onclick="changeTF('15m')">15M</button>
          <button class="tf-btn on" onclick="changeTF('1h')">1H</button>
          <button class="tf-btn" onclick="changeTF('4h')">4H</button>
          <button class="tf-btn" onclick="changeTF('1d')">1D</button>
        </div>
      </div>
  
      <div id="canvas-wrap">
        <canvas id="mainCanvas"></canvas>
        <div id="canvas-legend">
          <div class="leg-item"><div class="leg-dot" style="background:#0090ff;height:1px"></div><span style="color:#4a6480;font-size:8px;font-family:'JetBrains Mono',monospace">EMA 21</span></div>
          <div class="leg-item"><div class="leg-dot" style="background:#ff9500;height:1px"></div><span style="color:#4a6480;font-size:8px;font-family:'JetBrains Mono',monospace">EMA 55</span></div>
          <div class="leg-item"><div class="leg-dot" style="background:#9060ff;height:1px"></div><span style="color:#4a6480;font-size:8px;font-family:'JetBrains Mono',monospace">EMA 200</span></div>
          <div class="leg-item"><div class="leg-dot" style="background:rgba(255,255,255,0.2)"></div><span style="color:#4a6480;font-size:8px;font-family:'JetBrains Mono',monospace">VWAP</span></div>
        </div>
      </div>
  
      <div id="strip">
        <div class="strip-cell">
          <span class="strip-label">OPEN</span>
          <span class="strip-val" id="s-open">—</span>
        </div>
        <div class="strip-cell">
          <span class="strip-label">HIGH 24H</span>
          <span class="strip-val up" id="s-high">—</span>
        </div>
        <div class="strip-cell">
          <span class="strip-label">LOW 24H</span>
          <span class="strip-val dn" id="s-low">—</span>
        </div>
        <div class="strip-cell">
          <span class="strip-label">VOLUME</span>
          <span class="strip-val" id="s-vol">—</span>
        </div>
        <div class="strip-cell">
          <span class="strip-label">ATR (14)</span>
          <span class="strip-val" id="s-atr">—</span>
        </div>
        <div class="strip-cell">
          <span class="strip-label">SPREAD</span>
          <span class="strip-val" id="s-spread">—</span>
        </div>
      </div>
    </div>
  
    <!-- ═══ RIGHT PANEL ═══ -->
    <div id="right-panel">
      <div class="r-tabs">
        <button class="r-tab on"  onclick="rTab('signal')">SIGNAL</button>
        <button class="r-tab"     onclick="rTab('smc')">SMC</button>
        <button class="r-tab"     onclick="rTab('flow')">FLOW</button>
        <button class="r-tab"     onclick="rTab('levels')">LEVELS</button>
      </div>
  
      <!-- SIGNAL TAB -->
      <div class="r-tab-content on" id="tab-signal">
  
        <div class="verdict-box verdict-flat" id="verdict-box">
          <div class="verdict-dir vd-flat" id="verdict-dir">SCANNING</div>
          <div class="verdict-sub" id="verdict-conf">Waiting for data...</div>
        </div>
  
        <div class="conv-wrap">
          <div class="conv-label">
            <span>BEAR</span>
            <span id="conv-pct">—</span>
            <span>BULL</span>
          </div>
          <div class="conv-bar" style="background:linear-gradient(to right, rgba(255,51,85,0.15), var(--base), rgba(0,229,160,0.15))">
            <div class="conv-fill" id="conv-fill" style="width:50%;background:var(--amber)"></div>
          </div>
        </div>
  
        <div class="s-hdr"><div class="s-hdr-dot" style="background:var(--gold)"></div>MULTI-TF BIAS</div>
        <div class="tf-grid" id="tf-grid">
          <div class="tf-cell"><div class="tf-cell-tf">15M</div><div class="tf-cell-dir" id="b15m">—</div></div>
          <div class="tf-cell"><div class="tf-cell-tf">1H</div> <div class="tf-cell-dir" id="b1h">—</div></div>
          <div class="tf-cell"><div class="tf-cell-tf">4H</div> <div class="tf-cell-dir" id="b4h">—</div></div>
          <div class="tf-cell"><div class="tf-cell-tf">1D</div> <div class="tf-cell-dir" id="b1d">—</div></div>
        </div>
  
        <div class="s-hdr"><div class="s-hdr-dot" style="background:var(--emerald)"></div>ENTRY PARAMETERS</div>
        <div class="d-row"><span class="d-key">Entry Zone</span>  <span class="d-val" id="e-entry">—</span></div>
        <div class="d-row"><span class="d-key">Stop Loss</span>   <span class="d-val dn" id="e-sl">—</span></div>
        <div class="d-row"><span class="d-key">Target 1</span>   <span class="d-val up" id="e-tp1">—</span></div>
        <div class="d-row"><span class="d-key">Target 2</span>   <span class="d-val up" id="e-tp2">—</span></div>
        <div class="d-row"><span class="d-key">R:R Ratio</span>  <span class="d-val" id="e-rr">—</span></div>
        <div class="d-row"><span class="d-key">Position Size</span><span class="d-val" id="e-size">—</span></div>
  
        <div class="s-hdr"><div class="s-hdr-dot" style="background:var(--ruby)"></div>KILL ZONES</div>
        <div class="d-row"><span class="d-key">Active Session</span><span class="d-val" id="kz-sess">—</span></div>
        <div class="d-row"><span class="d-key">Kill Zone</span>     <span class="d-val" id="kz-active">—</span></div>
        <div class="d-row"><span class="d-key">Next KZ</span>       <span class="d-val" id="kz-next">—</span></div>
  
        <div class="s-hdr"><div class="s-hdr-dot" style="background:var(--amber)"></div>ALERTS</div>
        <div id="alerts-wrap"></div>
  
      </div>
  
      <!-- SMC TAB -->
      <div class="r-tab-content" id="tab-smc">
        <div class="s-hdr" style="margin-top:0;border-top:none"><div class="s-hdr-dot" style="background:var(--sapphire)"></div>SMART MONEY CONCEPT</div>
        <div class="d-row"><span class="d-key">Market Structure</span><span class="d-val" id="smc-ms">—</span></div>
        <div class="d-row"><span class="d-key">Last BOS</span>         <span class="d-val" id="smc-bos">—</span></div>
        <div class="d-row"><span class="d-key">Last CHoCH</span>       <span class="d-val" id="smc-choch">—</span></div>
        <div class="d-row"><span class="d-key">Demand OB</span>        <span class="d-val up" id="smc-dob">—</span></div>
        <div class="d-row"><span class="d-key">Supply OB</span>        <span class="d-val dn" id="smc-sob">—</span></div>
        <div class="d-row"><span class="d-key">FVG (Bull)</span>       <span class="d-val up" id="smc-bfvg">—</span></div>
        <div class="d-row"><span class="d-key">FVG (Bear)</span>       <span class="d-val dn" id="smc-sfvg">—</span></div>
        <div class="d-row"><span class="d-key">Mitigation Block</span><span class="d-val" id="smc-mit">—</span></div>
        <div class="d-row"><span class="d-key">Premium/Discount</span><span class="d-val" id="smc-pd">—</span></div>
  
        <div class="s-hdr"><div class="s-hdr-dot" style="background:var(--gold)"></div>WYCKOFF PHASE</div>
        <div class="d-row"><span class="d-key">Current Phase</span>   <span class="d-val" id="wy-phase">—</span></div>
        <div class="d-row"><span class="d-key">Composite Man</span>   <span class="d-val" id="wy-cm">—</span></div>
        <div class="d-row"><span class="d-key">Acc/Dist</span>        <span class="d-val" id="wy-ad">—</span></div>
        <div class="d-row"><span class="d-key">Spring/Upthrust</span><span class="d-val" id="wy-su">—</span></div>
  
        <div class="s-hdr"><div class="s-hdr-dot" style="background:var(--violet)"></div>ICT FRAMEWORK</div>
        <div class="d-row"><span class="d-key">Power of 3</span>      <span class="d-val" id="ict-po3">—</span></div>
        <div class="d-row"><span class="d-key">OTE Zone</span>        <span class="d-val" id="ict-ote">—</span></div>
        <div class="d-row"><span class="d-key">Judas Swing</span>     <span class="d-val" id="ict-judas">—</span></div>
        <div class="d-row"><span class="d-key">Turtle Soup</span>     <span class="d-val" id="ict-turtle">—</span></div>
        <div class="d-row"><span class="d-key">Silver Bullet</span>   <span class="d-val" id="ict-sb">—</span></div>
        <div class="d-row"><span class="d-key">NWOG/NDOG</span>       <span class="d-val" id="ict-gap">—</span></div>
      </div>
  
      <!-- FLOW TAB -->
      <div class="r-tab-content" id="tab-flow">
        <div class="s-hdr" style="margin-top:0;border-top:none"><div class="s-hdr-dot" style="background:var(--ruby)"></div>MANIPULATION RADAR</div>
        <div class="d-row"><span class="d-key">Real Direction</span>  <span class="d-val" id="fl-real">—</span></div>
        <div class="d-row"><span class="d-key">Apparent Move</span>   <span class="d-val" id="fl-apparent">—</span></div>
        <div class="d-row"><span class="d-key">Stop Hunt Risk</span>  <span class="d-val" id="fl-sh">—</span></div>
        <div class="d-row"><span class="d-key">Whale Absorption</span><span class="d-val" id="fl-whale">—</span></div>
        <div class="d-row"><span class="d-key">Liquidity Sweep</span> <span class="d-val" id="fl-sweep">—</span></div>
        <div class="d-row"><span class="d-key">OBV Divergence</span>  <span class="d-val" id="fl-obvdiv">—</span></div>
        <div class="d-row"><span class="d-key">Vol Divergence</span>  <span class="d-val" id="fl-voldiv">—</span></div>
  
        <div class="s-hdr"><div class="s-hdr-dot" style="background:var(--emerald)"></div>PRICE ACTION</div>
        <div class="d-row"><span class="d-key">Pattern</span>         <span class="d-val" id="pa-pattern">—</span></div>
        <div class="d-row"><span class="d-key">Candle Type</span>     <span class="d-val" id="pa-candle">—</span></div>
        <div class="d-row"><span class="d-key">Momentum</span>        <span class="d-val" id="pa-mom">—</span></div>
        <div class="d-row"><span class="d-key">Rejection</span>       <span class="d-val" id="pa-rej">—</span></div>
        <div class="d-row"><span class="d-key">Range Pos%</span>      <span class="d-val" id="pa-rng">—</span></div>
  
        <div class="s-hdr"><div class="s-hdr-dot" style="background:var(--sapphire)"></div>VOLUME ANALYSIS</div>
        <div class="d-row"><span class="d-key">Vol Ratio</span>       <span class="d-val" id="vol-ratio">—</span></div>
        <div class="d-row"><span class="d-key">OBV Trend</span>       <span class="d-val" id="vol-obv">—</span></div>
        <div class="d-row"><span class="d-key">VWAP Position</span>   <span class="d-val" id="vol-vwap">—</span></div>
        <div class="d-row"><span class="d-key">Buying Pressure</span> <span class="d-val" id="vol-bp">—</span></div>
        <div class="d-row"><span class="d-key">Delta</span>           <span class="d-val" id="vol-delta">—</span></div>
  
        <div class="s-hdr"><div class="s-hdr-dot" style="background:var(--gold)"></div>HIDDEN DIVERGENCE</div>
        <div class="d-row"><span class="d-key">Price vs OBV</span>    <span class="d-val" id="div-pobv">—</span></div>
        <div class="d-row"><span class="d-key">Price vs Vol</span>    <span class="d-val" id="div-pvol">—</span></div>
        <div class="d-row"><span class="d-key">Momentum Div</span>    <span class="d-val" id="div-mom">—</span></div>
        <div class="d-row"><span class="d-key">Smart Money Div</span> <span class="d-val" id="div-sm">—</span></div>
      </div>
  
      <!-- LEVELS TAB -->
      <div class="r-tab-content" id="tab-levels">
        <div class="s-hdr" style="margin-top:0;border-top:none"><div class="s-hdr-dot" style="background:var(--ruby)"></div>RESISTANCE LEVELS</div>
        <div id="levels-res">—</div>
        <div class="s-hdr"><div class="s-hdr-dot" style="background:var(--emerald)"></div>SUPPORT LEVELS</div>
        <div id="levels-sup">—</div>
        <div class="s-hdr"><div class="s-hdr-dot" style="background:var(--gold)"></div>LIQUIDITY POOLS</div>
        <div class="d-row"><span class="d-key">Buy-side BSL</span>    <span class="d-val up" id="lp-bsl">—</span></div>
        <div class="d-row"><span class="d-key">Sell-side SSL</span>   <span class="d-val dn" id="lp-ssl">—</span></div>
        <div class="d-row"><span class="d-key">Equal Highs</span>     <span class="d-val" id="lp-eqh">—</span></div>
        <div class="d-row"><span class="d-key">Equal Lows</span>      <span class="d-val" id="lp-eql">—</span></div>
        <div class="d-row"><span class="d-key">Prev Day H</span>      <span class="d-val" id="lp-pdh">—</span></div>
        <div class="d-row"><span class="d-key">Prev Day L</span>      <span class="d-val" id="lp-pdl">—</span></div>
        <div class="s-hdr"><div class="s-hdr-dot" style="background:var(--violet)"></div>FIBONACCI LEVELS</div>
        <div id="fib-levels">—</div>
      </div>
  
    </div>
  
    <!-- ═══ BOTTOM BAR ═══ -->
    <div id="bottombar">
      <div id="ticker-scroll">
        <div id="ticker-inner">
          <span style="color:var(--dim);font-family:'JetBrains Mono',monospace;font-size:10px">Loading live feed...</span>
        </div>
      </div>
      <div id="bottom-time">—</div>
    </div>
  
  </div>
  
  <script>
  'use strict';
  // ══════════════════════════════════════════════════════════════════════
  // KAMALA FX — INSTITUTIONAL INTELLIGENCE ENGINE v4.0
  // Pure price action + smart money + hidden flow strategies
  // No lagging retail indicators. No simulation. Real Binance public API.
  // ══════════════════════════════════════════════════════════════════════
  
  // ─── MARKETS CONFIG ───────────────────────────────────────────────────
  const MARKETS = [
    // Crypto
    { id:'BTCUSDT',  name:'BTC/USD',  grp:'crypto', dp:2  },
    { id:'ETHUSDT',  name:'ETH/USD',  grp:'crypto', dp:2  },
    { id:'SOLUSDT',  name:'SOL/USD',  grp:'crypto', dp:2  },
    { id:'BNBUSDT',  name:'BNB/USD',  grp:'crypto', dp:2  },
    { id:'XRPUSDT',  name:'XRP/USD',  grp:'crypto', dp:4  },
    { id:'ADAUSDT',  name:'ADA/USD',  grp:'crypto', dp:4  },
    { id:'AVAXUSDT', name:'AVAX/USD', grp:'crypto', dp:2  },
    { id:'LINKUSDT', name:'LINK/USD', grp:'crypto', dp:3  },
    { id:'LTCUSDT',  name:'LTC/USD',  grp:'crypto', dp:2  },
    { id:'DOTUSDT',  name:'DOT/USD',  grp:'crypto', dp:3  },
    // Tokenized Gold
    { id:'PAXGUSDT', name:'GOLD/USD', grp:'gold',   dp:2  },
    { id:'XAUTUSDT', name:'XAUT/USD', grp:'gold',   dp:2  },
    // Forex (Binance)
    { id:'EURUSDT',  name:'EUR/USD',  grp:'forex',  dp:5  },
  ];
  
  const GRP_LABEL = { crypto:'Crypto', gold:'Tokenized Gold', forex:'Forex' };
  
  // ─── STATE ────────────────────────────────────────────────────────────
  const S = {
    sym:    'BTCUSDT',
    tf:     '1h',
    tickers:{},
    klines: [],
    ws:     null,
    wsOk:   false,
    analysis: {},
    wsRetry: 0,
    wsTimer: null,
    uiPending: false,
    analysisThrottle: 0,
  };
  
  // ─── UTILS ────────────────────────────────────────────────────────────
  const $ = id => document.getElementById(id);
  function txt(id, v, col) {
    const e = $(id); if (!e) return;
    e.textContent = v;
    if (col !== undefined) e.style.color = col;
  }
  function cls(id, ...classes) {
    const e = $(id); if (!e) return;
    e.className = classes.join(' ');
  }
  
  function fmtP(n, dp) {
    if (n === null || n === undefined || isNaN(n)) return '—';
    if (dp !== undefined) return parseFloat(n).toFixed(dp);
    if (n >= 1e6) return (n/1e6).toFixed(2)+'M';
    if (n >= 1e3) return n.toLocaleString('en',{maximumFractionDigits:2});
    if (n >= 10)  return n.toFixed(2);
    if (n >= 1)   return n.toFixed(4);
    return n.toFixed(6);
  }
  
  function mktDP(sym) {
    return (MARKETS.find(m=>m.id===sym)||{dp:2}).dp;
  }
  
  function fmtMkt(n, sym) {
    return fmtP(n, mktDP(sym));
  }
  
  function fmtVol(v) {
    if (!v || isNaN(v)) return '—';
    if (v >= 1e9) return (v/1e9).toFixed(2)+'B';
    if (v >= 1e6) return (v/1e6).toFixed(2)+'M';
    if (v >= 1e3) return (v/1e3).toFixed(1)+'K';
    return v.toFixed(2);
  }
  
  // ─── BINANCE FETCH — timeout + retry ─────────────────────────────────
  async function fetchB(url, ms=9000) {
    const ctrl = new AbortController();
    const t = setTimeout(()=>ctrl.abort(), ms);
    try {
      const r = await fetch(url, { signal: ctrl.signal });
      clearTimeout(t);
      if (!r.ok) throw new Error('HTTP '+r.status);
      return r.json();
    } catch(e) {
      clearTimeout(t);
      throw e;
    }
  }
  
  // ─── TICKER FETCH — batch all + filter (reference pattern) ───────────
  async function fetchAllTickers() {
    const ids = MARKETS.map(m=>m.id);
    let list = [];
  
    // Primary: single bulk request — no API key needed, CORS open
    const [bulk] = await Promise.allSettled([
      fetchB('https://api.binance.com/api/v3/ticker/24hr')
    ]);
  
    if (bulk.status === 'fulfilled' && Array.isArray(bulk.value)) {
      list = bulk.value.filter(t => ids.includes(t.symbol));
    } else {
      // Fallback: individual requests with allSettled so partial data is ok
      const results = await Promise.allSettled(
        ids.map(s => fetchB(`https://api.binance.com/api/v3/ticker/24hr?symbol=${s}`))
      );
      list = results.filter(r=>r.status==='fulfilled'&&r.value).map(r=>r.value);
    }
  
    let updated = 0;
    for (const t of list) {
      if (!ids.includes(t.symbol)) continue;
      S.tickers[t.symbol] = {
        price:    +t.lastPrice,
        change:   +t.priceChangePercent,
        vol:      +t.volume,
        qvol:     +t.quoteVolume,
        high:     +t.highPrice,
        low:      +t.lowPrice,
        open:     +t.openPrice,
      };
      updated++;
    }
    if (updated) {
      $('fetch-time').textContent = new Date().toLocaleTimeString();
      renderSymbols();
      buildTicker();
    }
  }
  
  // ─── KLINES FETCH with retry ──────────────────────────────────────────
  async function fetchKlines(sym, tf, attempt=0) {
    try {
      $('chart-sym').textContent = sym.replace('USDT','/USD');
      const data = await fetchB(
        `https://api.binance.com/api/v3/klines?symbol=${sym}&interval=${tf}&limit=300`
      );
      if (!Array.isArray(data) || data.length < 10) throw new Error('Insufficient klines');
      S.klines = data.map(k => ({
        t: +k[0], o: +k[1], h: +k[2], l: +k[3], c: +k[4],
        v: +k[5], qv: +k[7], n: +k[8]   // n = number of trades
      }));
      drawChart();
      analyse();
    } catch(e) {
      if (attempt < 3) {
        setTimeout(()=>fetchKlines(sym,tf,attempt+1), (attempt+1)*1200);
      } else {
        console.warn('Klines failed:', e.message);
      }
    }
  }
  
  // ─── WEBSOCKET — self-healing, port 443 (browser-friendly) ───────────
  function connectWS() {
    if (S.ws) { try { S.ws.close(); } catch(_){} S.ws = null; }
    const streams = MARKETS.map(m=>m.id.toLowerCase()+'@miniTicker').join('/');
    const url = `wss://stream.binance.com:443/stream?streams=${streams}`;
  
    try {
      const ws = new WebSocket(url);
  
      ws.onopen = () => {
        S.wsOk = true; S.wsRetry = 0;
        setWSDot(true);
      };
  
      ws.onmessage = ev => {
        try {
          const { data: d } = JSON.parse(ev.data);
          if (!d?.s) return;
          const sym = d.s;
          if (!MARKETS.find(m=>m.id===sym)) return;
          const np = +d.c;
          if (S.tickers[sym]) {
            S.tickers[sym].price  = np;
            S.tickers[sym].change = +d.P;
            S.tickers[sym].vol    = +d.v;
            S.tickers[sym].qvol   = +d.q;
            if (+d.h > S.tickers[sym].high) S.tickers[sym].high = +d.h;
            if (+d.l < S.tickers[sym].low)  S.tickers[sym].low  = +d.l;
          }
          if (sym === S.sym && S.klines.length) {
            const last = S.klines[S.klines.length-1];
            last.c = np;
            last.h = Math.max(last.h, +d.h||np);
            last.l = Math.min(last.l, +d.l||np);
            last.v = +d.v || last.v;
          }
          schedUI();
        } catch(_){}
      };
  
      ws.onclose = () => { S.wsOk=false; setWSDot(false); schedWS(); };
      ws.onerror = ()  => { S.wsOk=false; setWSDot(false); };
      S.ws = ws;
    } catch(e) { schedWS(); }
  }
  
  function schedWS() {
    if (S.wsTimer) return;
    S.wsRetry++;
    const d = Math.min(32000, Math.pow(2,S.wsRetry)*1000);
    S.wsTimer = setTimeout(()=>{ S.wsTimer=null; connectWS(); }, d);
  }
  
  function setWSDot(ok) {
    const dot = $('ws-dot');
    dot.style.background = ok ? 'var(--emerald)' : 'var(--amber)';
    dot.style.boxShadow  = ok ? '0 0 8px var(--emerald)' : '0 0 8px var(--amber)';
    $('ws-label').textContent = ok ? 'LIVE' : 'POLLING';
  }
  
  // ─── THROTTLED UI SCHEDULER ───────────────────────────────────────────
  function schedUI() {
    if (S.uiPending) return;
    S.uiPending = true;
    requestAnimationFrame(() => {
      S.uiPending = false;
      renderSymbols();
      buildTicker();
      updateStrip();
      if (S.klines.length) drawChart();
    });
  }
  
  // ─── SYMBOL LIST ──────────────────────────────────────────────────────
  function renderSymbols() {
    const container = $('symbol-list');
    let html = '';
    let lastGrp = '';
    for (const m of MARKETS) {
      if (m.grp !== lastGrp) {
        html += `<div class="group-hdr">${GRP_LABEL[m.grp]||m.grp}</div>`;
        lastGrp = m.grp;
      }
      const t = S.tickers[m.id];
      const p   = t ? fmtMkt(t.price, m.id) : '···';
      const chg = t ? t.change : 0;
      const cs  = chg >= 0 ? 'up' : 'dn';
      const cs2 = chg >= 0 ? '+' : '';
      const act = S.sym === m.id ? ' active' : '';
      html += `<div class="sym-row${act}" onclick="selectSym('${m.id}')">
        <div class="sym-left">
          <div class="sym-name">${m.name}</div>
          <div class="sym-type">${m.grp.toUpperCase()}</div>
        </div>
        <div class="sym-right">
          <div class="sym-price">${p}</div>
          <div class="sym-chg ${cs}">${cs2}${chg.toFixed(2)}%</div>
        </div>
      </div>`;
    }
    container.innerHTML = html;
  }
  
  function selectSym(sym) {
    S.sym = sym;
    renderSymbols();
    fetchKlines(sym, S.tf);
  }
  
  function changeTF(tf) {
    S.tf = tf;
    document.querySelectorAll('.tf-btn').forEach(b => {
      b.classList.toggle('on', b.textContent.toLowerCase() === tf.toLowerCase());
    });
    if (S.sym) fetchKlines(S.sym, tf);
  }
  
  // ─── STRIP UPDATE ─────────────────────────────────────────────────────
  function updateStrip() {
    const t = S.tickers[S.sym];
    if (!t) return;
    const dp = mktDP(S.sym);
    txt('s-open',   fmtP(t.open,dp));
    txt('s-high',   fmtP(t.high,dp));
    txt('s-low',    fmtP(t.low,dp));
    txt('s-vol',    fmtVol(t.qvol));
    const atr = S.analysis.atr;
    txt('s-atr',    atr ? fmtP(atr,dp) : '—');
    const spread = t.high - t.low;
    txt('s-spread', spread ? fmtP(spread/t.price*100,3)+'%' : '—');
    // Chart header
    txt('chart-price', fmtP(t.price,dp), t.change>=0?'var(--emerald)':'var(--ruby)');
    const chgsign = t.change>=0?'+':'';
    txt('chart-chg', `${chgsign}${t.change.toFixed(2)}%`, t.change>=0?'var(--emerald)':'var(--ruby)');
  }
  
  // ─── RIGHT PANEL TABS ─────────────────────────────────────────────────
  function rTab(name) {
    document.querySelectorAll('.r-tab').forEach((b,i)=>{
      const names = ['signal','smc','flow','levels'];
      b.classList.toggle('on', names[i]===name);
    });
    document.querySelectorAll('.r-tab-content').forEach(c=>{
      c.classList.toggle('on', c.id==='tab-'+name);
    });
  }
  
  // ─── SESSION & CLOCK ──────────────────────────────────────────────────
  function updateClock() {
    const now = new Date();
    const h = now.getUTCHours(), m = now.getUTCMinutes(), s = now.getUTCSeconds();
    const pad = n => String(n).padStart(2,'0');
    $('clk').textContent = `${pad(h)}:${pad(m)}:${pad(s)} UTC`;
    $('bottom-time').textContent = `UTC ${pad(h)}:${pad(m)}:${pad(s)}`;
  
    // Sessions
    const isAsia   = h>=0  && h<8;
    const isLondon = h>=7  && h<12;
    const isNY     = h>=12 && h<21;
  
    $('sess-asia').className   = 'sess-tag ' + (isAsia  ?'sess-asia':'sess-dead');
    $('sess-london').className = 'sess-tag ' + (isLondon?'sess-london':'sess-dead');
    $('sess-ny').className     = 'sess-tag ' + (isNY    ?'sess-ny':'sess-dead');
  
    // Kill zones
    let kz='NONE', kzActive='No active kill zone';
    if (h>=1  && h<4)  { kz='ASIA KZ';    kzActive='02:00–04:00 UTC (ACTIVE)'; }
    if (h>=6  && h<8)  { kz='ASIA CLOSE'; kzActive='06:00–08:00 UTC (ACTIVE)'; }
    if (h>=7  && h<9)  { kz='LONDON OPEN';kzActive='07:00–09:00 UTC (ACTIVE)'; }
    if (h>=9  && h<11) { kz='LONDON MID'; kzActive='09:00–11:00 UTC (ACTIVE)'; }
    if (h>=12 && h<13) { kz='NY OPEN';    kzActive='12:00–13:00 UTC (ACTIVE)'; }
    if (h>=15 && h<16) { kz='NY LUNCH';   kzActive='15:00–16:00 UTC (ACTIVE)'; }
    if (h>=19 && h<21) { kz='LONDON CLOSE';kzActive='19:00–21:00 UTC (ACTIVE)'; }
  
    let nextKZ = '';
    if (h<2)  nextKZ='Asia KZ in '+(2-h)+'h';
    else if (h<7)  nextKZ='London Open in '+(7-h)+'h';
    else if (h<12) nextKZ='NY Open in '+(12-h)+'h';
    else if (h<19) nextKZ='London Close in '+(19-h)+'h';
    else nextKZ='Asia KZ in '+(26-h)+'h';
  
    txt('kz-sess',   isAsia?'ASIAN':isLondon?'LONDON':isNY?'NEW YORK':'OFF-HOURS');
    txt('kz-active', kzActive, kz!=='NONE'?'var(--gold)':'var(--dim)');
    txt('kz-next',   nextKZ);
  }
  setInterval(updateClock, 1000);
  updateClock();
  
  // ══════════════════════════════════════════════════════════════════════
  // INDICATOR CALCULATIONS — all from raw klines, no lagging retail junk
  // Using: VWAP, OBV, CVD, ATR, true S/R, WMA for smoothing where needed
  // ══════════════════════════════════════════════════════════════════════
  
  function calcEMA(src, p) {
    const k = 2/(p+1), out = [src[0]];
    for (let i=1;i<src.length;i++) out.push(src[i]*k+out[i-1]*(1-k));
    return out;
  }
  
  function calcWMA(src, p) {
    const out = [];
    for (let i=0;i<src.length;i++) {
      if (i<p-1) { out.push(src[i]); continue; }
      let sum=0, wsum=0;
      for (let j=0;j<p;j++) { sum+=src[i-j]*(p-j); wsum+=(p-j); }
      out.push(sum/wsum);
    }
    return out;
  }
  
  function calcATR(K, p=14) {
    const tr=[]; let atr=[];
    for (let i=1;i<K.length;i++)
      tr.push(Math.max(K[i].h-K[i].l, Math.abs(K[i].h-K[i-1].c), Math.abs(K[i].l-K[i-1].c)));
    if (tr.length<p) return new Array(K.length).fill(0);
    let a = tr.slice(0,p).reduce((x,y)=>x+y,0)/p;
    atr.push(a);
    for (let i=p;i<tr.length;i++) { a=(a*(p-1)+tr[i])/p; atr.push(a); }
    return [...new Array(K.length-atr.length).fill(atr[0]||0), ...atr];
  }
  
  function calcOBV(K) {
    const obv=[0];
    for (let i=1;i<K.length;i++) {
      if (K[i].c>K[i-1].c)      obv.push(obv[i-1]+K[i].v);
      else if (K[i].c<K[i-1].c) obv.push(obv[i-1]-K[i].v);
      else                       obv.push(obv[i-1]);
    }
    return obv;
  }
  
  // Cumulative Volume Delta — buying vs selling pressure each bar
  function calcCVD(K) {
    const cvd=[0];
    for (let i=1;i<K.length;i++) {
      const range = K[i].h-K[i].l||0.0001;
      const bullFrac = (K[i].c-K[i].l)/range; // % of bar that was bullish
      const buyV  = K[i].v*bullFrac;
      const sellV = K[i].v*(1-bullFrac);
      const delta = buyV-sellV;
      cvd.push(cvd[i-1]+delta);
    }
    return cvd;
  }
  
  // Session VWAP — resets daily
  function calcVWAP(K) {
    const vwap=[];
    let cumPV=0, cumV=0;
    for (let i=0;i<K.length;i++) {
      const d = new Date(K[i].t);
      // Reset at UTC midnight
      if (i>0) {
        const pd = new Date(K[i-1].t);
        if (d.getUTCDate()!==pd.getUTCDate()) { cumPV=0; cumV=0; }
      }
      const tp=(K[i].h+K[i].l+K[i].c)/3;
      cumPV += tp*K[i].v;
      cumV  += K[i].v;
      vwap.push(cumV?cumPV/cumV:tp);
    }
    return vwap;
  }
  
  // True swing high/low S/R (not pivot formula — actual price structure)
  function calcSwings(K, lookback=5) {
    const highs=[], lows=[];
    for (let i=lookback;i<K.length-lookback;i++) {
      let isHH=true, isLL=true;
      for (let j=i-lookback;j<=i+lookback;j++) {
        if (j===i) continue;
        if (K[j].h>=K[i].h) isHH=false;
        if (K[j].l<=K[i].l) isLL=false;
      }
      if (isHH) highs.push({idx:i, price:K[i].h, t:K[i].t});
      if (isLL)  lows.push({idx:i, price:K[i].l, t:K[i].t});
    }
    return { highs, lows };
  }
  
  // Market structure: HH-HL (bullish) / LH-LL (bearish)
  function calcStructure(K) {
    const { highs, lows } = calcSwings(K.slice(-60), 3);
    if (highs.length<2||lows.length<2) return 'UNDEFINED';
    const h1=highs[highs.length-1].price, h2=highs[highs.length-2].price;
    const l1=lows[lows.length-1].price,   l2=lows[lows.length-2].price;
    if (h1>h2 && l1>l2) return 'HH-HL';  // bullish
    if (h1<h2 && l1<l2) return 'LH-LL';  // bearish
    if (h1>h2 && l1<l2) return 'HH-LL';  // expansion
    return 'RANGING';
  }
  
  // Fair Value Gaps (FVG) — 3-candle imbalance
  function findFVGs(K) {
    const bull=[], bear=[];
    for (let i=2;i<K.length;i++) {
      // Bullish FVG: c0.low > c2.high (gap up)
      if (K[i].l > K[i-2].h) bull.push({top:K[i].l, bot:K[i-2].h, idx:i});
      // Bearish FVG: c0.high < c2.low (gap down)
      if (K[i].h < K[i-2].l) bear.push({top:K[i-2].l, bot:K[i].h, idx:i});
    }
    return { bull: bull.slice(-3), bear: bear.slice(-3) };
  }
  
  // Order blocks — last bearish candle before bullish impulse (demand OB)
  //               last bullish candle before bearish impulse (supply OB)
  function findOrderBlocks(K) {
    let demandOB=null, supplyOB=null;
    for (let i=3;i<K.length-1;i++) {
      // Demand: bearish candle followed by 2+ bullish candles breaking up
      const bear = K[i].c < K[i].o;
      const impulse = K[i+1].c > K[i].h && K[i+1].o > K[i].c;
      if (bear && impulse) demandOB = {top:K[i].o, bot:K[i].l, idx:i};
      // Supply: bullish candle followed by 2+ bearish candles breaking down
      const bull = K[i].c > K[i].o;
      const sellOff = K[i+1].c < K[i].l && K[i+1].o < K[i].c;
      if (bull && sellOff) supplyOB = {top:K[i].h, bot:K[i].o, idx:i};
    }
    return { demandOB, supplyOB };
  }
  
  // Breaker Blocks (failed OBs that flip)
  function findBreakerBlock(K, ob) {
    if (!ob) return null;
    // If price has traded through the OB, it becomes a breaker
    const last = K[K.length-1];
    if (ob.bot > last.h || ob.top < last.l) return ob; // fully violated
    return null;
  }
  
  // Mitigation Block — OB that has been partially touched
  function findMitigationBlock(K, ob) {
    if (!ob) return null;
    const last = K[K.length-1];
    if (last.l <= ob.top && last.h >= ob.bot) return ob; // currently touching
    return null;
  }
  
  // Premium/Discount Zone (ICT concept)
  function premDiscZone(K) {
    const recent = K.slice(-50);
    const hi = Math.max(...recent.map(k=>k.h));
    const lo = Math.min(...recent.map(k=>k.l));
    const cur = K[K.length-1].c;
    const pct = ((cur-lo)/(hi-lo))*100;
    if (pct > 70) return `PREMIUM ${pct.toFixed(0)}% (sell zone)`;
    if (pct < 30) return `DISCOUNT ${pct.toFixed(0)}% (buy zone)`;
    return `EQUILIBRIUM ${pct.toFixed(0)}%`;
  }
  
  // Fibonacci levels from recent swing
  function calcFibs(K) {
    const { highs, lows } = calcSwings(K.slice(-80), 3);
    if (!highs.length || !lows.length) return [];
    const lastH = highs[highs.length-1];
    const lastL = lows[lows.length-1];
    const up = lastH.idx > lastL.idx; // last swing was up
    const swH = up ? lastH.price : lows[lows.length-1].price;
    const swL = up ? lows[lows.length-2]?.price||lastL.price : lastH.price;
    const range = swH - swL;
    const fibs = [0, 0.236, 0.382, 0.5, 0.618, 0.705, 0.786, 1.0];
    return fibs.map(f => ({
      level: f,
      price: up ? swH - range*f : swL + range*f,
      label: (f*100).toFixed(1)+'%'
    }));
  }
  
  // Candle analysis (price action)
  function analyseCandlePA(K) {
    const n = K.length;
    const c=K[n-1], p=K[n-2], p2=K[n-3];
    const body    = Math.abs(c.c-c.o);
    const range   = c.h-c.l||0.0001;
    const wickUp  = c.h - Math.max(c.c,c.o);
    const wickDn  = Math.min(c.c,c.o) - c.l;
    const bullish = c.c > c.o;
  
    let candleType = 'NORMAL';
    if (body < range*0.1) candleType = 'DOJI';
    else if (wickDn > body*2 && wickUp < body*0.5) candleType = bullish?'HAMMER':'HAMMER';
    else if (wickUp > body*2 && wickDn < body*0.5) candleType = 'SHOOTING STAR';
    else if (body > range*0.75) candleType = bullish?'MARUBOZU BULL':'MARUBOZU BEAR';
    else if (wickUp > body*1.5 && wickDn > body*1.5) candleType = 'SPINNING TOP';
  
    let pattern = 'No pattern';
    const pbull = p.c>p.o, pb2 = p2.c>p2.o;
    const pbody = Math.abs(p.c-p.o);
    const p2body = Math.abs(p2.c-p2.o);
  
    // Engulfing
    if (bullish && !pbull && c.c>p.o && c.o<p.c && body>pbody*1.2)
      pattern = 'BULLISH ENGULFING ▲';
    else if (!bullish && pbull && c.c<p.o && c.o>p.c && body>pbody*1.2)
      pattern = 'BEARISH ENGULFING ▼';
    // Pinbar
    else if (wickDn>range*0.65 && body<range*0.25)
      pattern = 'BULL PINBAR ▲';
    else if (wickUp>range*0.65 && body<range*0.25)
      pattern = 'BEAR PINBAR ▼';
    // Three candles
    else if (bullish && pbull && pb2 && c.c>p.c && p.c>p2.c)
      pattern = 'THREE WHITE SOLDIERS ▲▲▲';
    else if (!bullish && !pbull && !pb2 && c.c<p.c && p.c<p2.c)
      pattern = 'THREE BLACK CROWS ▼▼▼';
    // Morning/Evening star
    else if (bullish && pbull && Math.abs(p.c-p.o)<Math.abs(p2.c-p2.o)*0.3 && !pb2)
      pattern = 'MORNING STAR ▲';
    else if (!bullish && !pbull && Math.abs(p.c-p.o)<Math.abs(p2.c-p2.o)*0.3 && pb2)
      pattern = 'EVENING STAR ▼';
    // Inside bar (consolidation before move)
    else if (c.h<p.h && c.l>p.l)
      pattern = 'INSIDE BAR (compression)';
    // Outside bar
    else if (c.h>p.h && c.l<p.l)
      pattern = 'OUTSIDE BAR (expansion)';
  
    // Momentum
    const m3 = K.slice(-4,-1).reduce((a,k)=>a+(k.c-k.o),0);
    const momentum = m3 > 0 ? 'BULLISH' : 'BEARISH';
  
    // Rejection strength
    const rejection = wickUp > wickDn*1.5 ? 'UPPER REJECTION' :
                      wickDn > wickUp*1.5 ? 'LOWER REJECTION' : 'BALANCED';
  
    // Range position %
    const rangePct = ((c.c - c.l) / range * 100).toFixed(0) + '%';
  
    return { candleType, pattern, momentum, rejection, rangePct, bullish };
  }
  
  // Hidden divergence detection (no RSI — using price vs OBV and CVD)
  function calcDivergence(K, obv, cvd) {
    const n = K.length;
    if (n < 20) return { pobv:'—', pvol:'—', mom:'—', sm:'—' };
    const lookback = 20;
    const priceUp  = K[n-1].c > K[n-lookback].c;
    const obvUp    = obv[n-1] > obv[n-lookback];
    const cvdUp    = cvd[n-1] > cvd[n-lookback];
  
    // Volume trend
    const recentVol = K.slice(-10).reduce((a,k)=>a+k.v,0)/10;
    const olderVol  = K.slice(-30,-10).reduce((a,k)=>a+k.v,0)/20;
    const volUp     = recentVol > olderVol;
  
    const pobv = priceUp === obvUp ? 'ALIGNED' :
                 priceUp && !obvUp ? 'BEARISH DIV (price up, OBV down)' :
                                      'BULLISH DIV (price down, OBV up)';
    const pvol = priceUp === volUp ? 'ALIGNED' :
                 priceUp && !volUp ? 'BEARISH DIV (price up, vol falling)' :
                                      'BULLISH DIV (price down, vol rising)';
    const mom  = priceUp === cvdUp ? 'CONFIRMED' :
                 priceUp ? 'HIDDEN BEAR (CVD not confirming rally)' :
                           'HIDDEN BULL (CVD not confirming drop)';
    const sm   = (priceUp && !obvUp && !cvdUp) ? '🚨 SMART MONEY SELLING INTO HIGHS' :
                 (!priceUp && obvUp && cvdUp)  ? '🚨 SMART MONEY BUYING INTO LOWS' :
                                                  'Normal flow';
    return { pobv, pvol, mom, sm };
  }
  
  // Manipulation detection
  function detectManipulation(K, obv, atr) {
    const n = K.length;
    const last = K[n-1];
    const atrV = atr[n-1];
    const signals = [];
  
    // Stop hunt: long wick into structure then reversal
    const wickUp = last.h - Math.max(last.c,last.o);
    const wickDn = Math.min(last.c,last.o) - last.l;
    if (wickUp > atrV*0.6 && last.c < last.o)
      signals.push({sev:'crit', txt:'⚡ STOP HUNT ABOVE — upper wick swept buy-side liquidity then reversed'});
    if (wickDn > atrV*0.6 && last.c > last.o)
      signals.push({sev:'warn', txt:'⚡ STOP HUNT BELOW — lower wick swept sell-side liquidity then reversed'});
  
    // Absorption: volume spike + tiny body
    const body = Math.abs(last.c-last.o);
    const range = last.h-last.l||0.0001;
    const recentVolAvg = K.slice(-20).reduce((a,k)=>a+k.v,0)/20;
    if (last.v > recentVolAvg*2.5 && body < range*0.25)
      signals.push({sev:'crit', txt:'🐋 WHALE ABSORPTION — massive volume, tiny body = institutional accumulation/distribution'});
  
    // OBV divergence
    const obvTrend = obv[n-1]>obv[n-10]?'up':'down';
    const priceTrend = last.c > K[n-10].c?'up':'down';
    if (obvTrend !== priceTrend)
      signals.push({sev:'warn', txt:`📊 OBV DIVERGENCE — price going ${priceTrend} but volume flow going ${obvTrend} → real direction is ${obvTrend.toUpperCase()}`});
  
    // Thin market fake move (low volume, big candle)
    if (last.v < recentVolAvg*0.5 && body > atrV*0.7)
      signals.push({sev:'warn', txt:'⚠️ THIN MARKET MOVE — big candle on low volume, easily reversed'});
  
    // Kill zone false move
    const h = new Date().getUTCHours();
    if ((h>=7&&h<9) || (h>=12&&h<13))
      signals.push({sev:'info', txt:`🔔 KILL ZONE ACTIVE — high probability of Judas swing before real direction`});
  
    return signals;
  }
  
  // ══════════════════════════════════════════════════════════════════════
  // MAIN ANALYSIS ENGINE
  // ══════════════════════════════════════════════════════════════════════
  function analyse() {
    const K = S.klines;
    if (!K || K.length < 60) return;
  
    const n   = K.length;
    const sym = S.sym;
    const dp  = mktDP(sym);
    const cur = K[n-1].c;
    const t   = S.tickers[sym] || {};
  
    // ── Core calculations ──────────────────────────────────────────────
    const closes = K.map(k=>k.c);
    const highs  = K.map(k=>k.h);
    const lows   = K.map(k=>k.l);
    const vols   = K.map(k=>k.v);
  
    const ema21  = calcEMA(closes, 21);
    const ema55  = calcEMA(closes, 55);
    const ema200 = calcEMA(closes, 200);
    const atr    = calcATR(K, 14);
    const obv    = calcOBV(K);
    const cvd    = calcCVD(K);
    const vwap   = calcVWAP(K);
  
    const e21=ema21[n-1], e55=ema55[n-1], e200=ema200[n-1];
    const atrV = atr[n-1];
  
    // ── Structure & context ────────────────────────────────────────────
    const structure = calcStructure(K);
    const { highs: swH, lows: swL } = calcSwings(K.slice(-100), 4);
    const fvgs      = findFVGs(K);
    const obs       = findOrderBlocks(K);
    const fibs      = calcFibs(K);
    const pdZone    = premDiscZone(K);
    const pa        = analyseCandlePA(K);
    const divs      = calcDivergence(K, obv, cvd);
    const manipSigs = detectManipulation(K, obv, atr);
  
    // ── Volume analysis ────────────────────────────────────────────────
    const avgVol20 = vols.slice(-20).reduce((a,b)=>a+b,0)/20;
    const avgVol5  = vols.slice(-5).reduce((a,b)=>a+b,0)/5;
    const volRatio = avgVol5/avgVol20;
    const vwapPos  = cur > vwap[n-1] ? 'ABOVE VWAP (bullish)' : 'BELOW VWAP (bearish)';
    const obvTrend = obv[n-1]>obv[n-20]?'UP':'DOWN';
    const cvdTrend = cvd[n-1]>cvd[n-10]?'POSITIVE':'NEGATIVE';
  
    // Buying pressure from candle shapes
    const buyPressure = K.slice(-10).reduce((a,k)=>{
      const body=Math.abs(k.c-k.o), range=k.h-k.l||0.0001;
      const bp = k.c>k.o ? body/range : -(body/range);
      return a+bp;
    },0)/10;
    const bpPct = ((buyPressure+1)/2*100).toFixed(0)+'%';
  
    // Delta (net CVD change over last 5 bars)
    const delta = cvd[n-1]-cvd[n-6];
    const deltaStr = (delta>=0?'+':'')+fmtVol(Math.abs(delta))+(delta>=0?' (buying)':' (selling)');
  
    // ── Support / Resistance from true swings ─────────────────────────
    const resLevels = swH.slice(-5).reverse().filter(s=>s.price>cur);
    const supLevels = swL.slice(-5).reverse().filter(s=>s.price<cur);
  
    // ── Scoring engine ─────────────────────────────────────────────────
    // Pure price action + smart money — no lagging RSI/MACD noise
    let bull=0, bear=0;
  
    // 1. EMA alignment (EMAs are trend filters, not signals by themselves)
    const aboveAll = cur>e21 && cur>e55 && cur>e200;
    const belowAll = cur<e21 && cur<e55 && cur<e200;
    if (aboveAll) bull+=20; else if (belowAll) bear+=20;
    else if (cur>e55) bull+=10; else if (cur<e55) bear+=10;
  
    // 2. EMA slope
    const e21slope = e21 - ema21[n-5];
    if (e21slope>0) bull+=8; else bear+=8;
  
    // 3. Market structure
    if (structure==='HH-HL') bull+=25;
    else if (structure==='LH-LL') bear+=25;
    else if (structure==='RANGING') { bull+=5; bear+=5; }
  
    // 4. OBV trend (smart money accumulation/distribution)
    if (obvTrend==='UP') bull+=20; else bear+=20;
  
    // 5. CVD (real buying vs selling pressure)
    if (cvdTrend==='POSITIVE') bull+=15; else bear+=15;
  
    // 6. VWAP position
    if (cur>vwap[n-1]) bull+=10; else bear+=10;
  
    // 7. Candle PA
    if (pa.bullish) bull+=8; else bear+=8;
    if (pa.pattern.includes('▲')||pa.pattern.includes('BULL')) bull+=12;
    if (pa.pattern.includes('▼')||pa.pattern.includes('BEAR')) bear+=12;
  
    // 8. Volume confirmation
    if (volRatio>1.5 && pa.bullish) bull+=10;
    if (volRatio>1.5 && !pa.bullish) bear+=10;
  
    // 9. FVG position (is price in a FVG?)
    const inBullFVG = fvgs.bull.some(f=>cur>=f.bot && cur<=f.top);
    const inBearFVG = fvgs.bear.some(f=>cur>=f.bot && cur<=f.top);
    if (inBullFVG) bull+=8;
    if (inBearFVG) bear+=8;
  
    // 10. Order block — is price at a key OB?
    if (obs.demandOB && cur>=obs.demandOB.bot && cur<=obs.demandOB.top*1.01) bull+=12;
    if (obs.supplyOB && cur<=obs.supplyOB.top && cur>=obs.supplyOB.bot*0.99) bear+=12;
  
    // 11. Premium/discount
    if (pdZone.includes('DISCOUNT')) bull+=10;
    if (pdZone.includes('PREMIUM')) bear+=10;
  
    // 12. Divergence penalties/bonuses
    if (divs.sm.includes('SELLING')) bear+=15;
    if (divs.sm.includes('BUYING'))  bull+=15;
    if (divs.pobv.includes('BEARISH DIV')) bear+=10;
    if (divs.pobv.includes('BULLISH DIV')) bull+=10;
  
    const total = bull+bear||1;
    const bullPct = (bull/total*100);
    const bearPct = (bear/total*100);
  
    // ── Direction & Confidence ─────────────────────────────────────────
    let dir, dirClass, conf, confStr, regime;
    if      (bullPct>72) { dir='▲ LONG';  dirClass='vd-long';  conf='STRONG BUY';  regime='TRENDING BULL'; }
    else if (bullPct>58) { dir='▲ LONG';  dirClass='vd-long';  conf='BUY';         regime='BULLISH BIAS'; }
    else if (bearPct>72) { dir='▼ SHORT'; dirClass='vd-short'; conf='STRONG SELL'; regime='TRENDING BEAR'; }
    else if (bearPct>58) { dir='▼ SHORT'; dirClass='vd-short'; conf='SELL';        regime='BEARISH BIAS'; }
    else                 { dir='◆ WAIT';  dirClass='vd-flat';  conf='NEUTRAL';     regime='NO EDGE'; }
  
    confStr = `${conf} — ${bullPct.toFixed(0)}% BULL / ${bearPct.toFixed(0)}% BEAR`;
  
    // ── Entry setup ────────────────────────────────────────────────────
    const isLong  = dir.includes('LONG');
    const isShort = dir.includes('SHORT');
    const slBuffer = atrV * 1.2;
    const tp1Mult = 2, tp2Mult = 3.5;
  
    let entry = cur;
    let sl    = isLong ? entry-slBuffer : isShort ? entry+slBuffer : 0;
    let tp1   = isLong ? entry+slBuffer*tp1Mult : isShort ? entry-slBuffer*tp1Mult : 0;
    let tp2   = isLong ? entry+slBuffer*tp2Mult : isShort ? entry-slBuffer*tp2Mult : 0;
    const rr  = slBuffer ? ((tp1-entry)/(entry-sl||0.0001)).toFixed(2) : '—';
  
    // Refine entry to nearest OB/FVG/S/R
    if (isLong && obs.demandOB) entry = Math.max(obs.demandOB.bot, entry*0.998);
    if (isShort && obs.supplyOB) entry = Math.min(obs.supplyOB.top, entry*1.002);
  
    // ── Multi-TF bias (derived from EMA/structure on current data) ─────
    // We estimate HTF bias from where price is vs EMAs
    const htf15 = cur>e21 ? '▲' : '▼';
    const htf1h  = cur>e55 ? '▲' : '▼';
    const htf4h  = cur>e200 ? '▲' : '▼';
    const htf1d  = structure==='HH-HL'?'▲':structure==='LH-LL'?'▼':'◆';
  
    // ── Wyckoff phase ──────────────────────────────────────────────────
    const loBound = Math.min(...lows.slice(-50));
    const hiBound = Math.max(...highs.slice(-50));
    const rangePos = (cur-loBound)/(hiBound-loBound||1);
    let wyPhase = 'PHASE B — Consolidation';
    let wyCM    = 'Composite Man watching';
    let wyAD    = 'Accumulation in progress';
    let wySU    = 'No spring/upthrust visible';
  
    if (rangePos<0.2 && obvTrend==='UP') {
      wyPhase='PHASE C — Spring (reversal likely)'; wyCM='CM absorbing sell-side';
      wyAD='Accumulation complete'; wySU=`Spring near ${fmtMkt(loBound,sym)}`;
    } else if (rangePos>0.8 && obvTrend==='DOWN') {
      wyPhase='PHASE D — Distribution'; wyCM='CM unloading to retail';
      wyAD='Distribution active'; wySU=`Upthrust near ${fmtMkt(hiBound,sym)}`;
    } else if (bullPct>65) {
      wyPhase='PHASE D/E — Markup'; wyCM='CM driving price up';
    } else if (bearPct>65) {
      wyPhase='PHASE D/E — Markdown'; wyCM='CM driving price down';
    }
  
    // ── ICT concepts ───────────────────────────────────────────────────
    const h = new Date().getUTCHours();
    const po3 = h<8?'Accumulation (Asia manipulating)':h<12?'Manipulation (Judas swing forming)':'Distribution (NY delivery)';
    const oteZone = isLong
      ? `${fmtMkt(entry*0.9618,sym)} — ${fmtMkt(entry*0.9786,sym)} (61.8%–78.6%)`
      : `${fmtMkt(entry*1.0214,sym)} — ${fmtMkt(entry*1.0382,sym)} (61.8%–78.6%)`;
    const judas = (h>=7&&h<9)||(h>=12&&h<13)
      ? `ACTIVE — false ${isLong?'bearish':'bullish'} move expected before real direction`
      : 'Not active (monitor at session opens)';
    const turtleSoup = `Watch for false break of ${isLong?fmtMkt(supLevels[0]?.price,sym)||'—':fmtMkt(resLevels[0]?.price,sym)||'—'} then reversal`;
    const silverBullet = h>=9&&h<11?'ACTIVE WINDOW (09:00–11:00 UTC)':h>=14&&h<16?'ACTIVE WINDOW (14:00–16:00 UTC)':'Not in window';
    const nwog = fvgs.bull.length ? `NDOG at ${fmtMkt(fvgs.bull[fvgs.bull.length-1].bot,sym)}–${fmtMkt(fvgs.bull[fvgs.bull.length-1].top,sym)}` : 'No NWOG/NDOG currently';
  
    // ── Store ──────────────────────────────────────────────────────────
    S.analysis = {
      dir, dirClass, conf, confStr, bullPct, bearPct, regime,
      ema21:e21, ema55:e55, ema200:e200, ema21arr:ema21, ema55arr:ema55, ema200arr:ema200,
      atr:atrV, vwap, structure, fvgs, obs, fibs, pa, divs, manipSigs, swH, swL,
      resLevels, supLevels, obvTrend, cvdTrend, volRatio, vwapPos, bpPct, delta:deltaStr,
      pdZone, entry, sl, tp1, tp2, rr, isLong, isShort,
      htf15, htf1h, htf4h, htf1d, wyPhase, wyCM, wyAD, wySU,
      po3, oteZone, judas, turtleSoup, silverBullet, nwog,
      cur, sym, dp, t, atrArr:atr, vwapArr:vwap
    };
  
    updateUI();
    drawChart();
  }
  
  // ══════════════════════════════════════════════════════════════════════
  // UI UPDATE
  // ══════════════════════════════════════════════════════════════════════
  function updateUI() {
    const a = S.analysis;
    if (!a.cur) return;
    const dp = a.dp;
    const fp = v => fmtMkt(v, a.sym);
  
    // ── VERDICT ─────────────────────────────────────────────────────────
    const vb = $('verdict-box');
    vb.className = 'verdict-box ' + (a.isLong?'verdict-long':a.isShort?'verdict-short':'verdict-flat');
    txt('verdict-dir', a.dir);
    $('verdict-dir').className = 'verdict-dir ' + a.dirClass;
    txt('verdict-conf', a.confStr);
  
    // Conviction bar
    const pct = a.isLong ? a.bullPct : a.isShort ? a.bearPct : 50;
    const cf = $('conv-fill');
    cf.style.width = pct+'%';
    cf.style.background = a.isLong?'var(--emerald)':a.isShort?'var(--ruby)':'var(--amber)';
    txt('conv-pct', pct.toFixed(0)+'%', a.isLong?'var(--emerald)':a.isShort?'var(--ruby)':'var(--amber)');
  
    // ── MULTI-TF ────────────────────────────────────────────────────────
    const biasColor = v => v==='▲'?'var(--emerald)':v==='▼'?'var(--ruby)':'var(--amber)';
    txt('b15m', a.htf15, biasColor(a.htf15));
    txt('b1h',  a.htf1h, biasColor(a.htf1h));
    txt('b4h',  a.htf4h, biasColor(a.htf4h));
    txt('b1d',  a.htf1d, biasColor(a.htf1d));
  
    // ── ENTRY PARAMS ────────────────────────────────────────────────────
    txt('e-entry', a.isLong||a.isShort ? fp(a.entry) : '—');
    txt('e-sl',    a.sl ? fp(a.sl) : '—');
    txt('e-tp1',   a.tp1 ? fp(a.tp1) : '—');
    txt('e-tp2',   a.tp2 ? fp(a.tp2) : '—');
    txt('e-rr',    a.rr!=='—' ? `1 : ${a.rr}` : '—', a.rr>2?'var(--emerald)':a.rr>1?'var(--amber)':'var(--ruby)');
    txt('e-size',  a.isLong||a.isShort ? `Risk 1% account per trade` : '—');
  
    // ── ALERTS ──────────────────────────────────────────────────────────
    const aw = $('alerts-wrap');
    const sevMap = {crit:'a-crit', warn:'a-warn', info:'a-info', good:'a-good'};
    let alertHtml = '';
    if (a.manipSigs.length) {
      a.manipSigs.forEach(s => {
        alertHtml += `<div class="alert-item ${sevMap[s.sev]||'a-info'}">${s.txt}</div>`;
      });
    }
    // Add regime alert
    alertHtml += `<div class="alert-item a-info">📐 Regime: <strong>${a.regime}</strong> | Structure: ${a.structure}</div>`;
    if (a.divs.sm !== 'Normal flow') {
      alertHtml += `<div class="alert-item a-crit">${a.divs.sm}</div>`;
    }
    aw.innerHTML = alertHtml || '<div class="alert-item a-good">✅ No manipulation signals detected</div>';
  
    // ── SMC TAB ─────────────────────────────────────────────────────────
    txt('smc-ms',   a.structure, a.structure==='HH-HL'?'var(--emerald)':a.structure==='LH-LL'?'var(--ruby)':'var(--amber)');
    txt('smc-bos',  a.isLong?`Bullish BOS above ${fp(a.resLevels[0]?.price||a.cur)}`:`Bearish BOS below ${fp(a.supLevels[0]?.price||a.cur)}`);
    txt('smc-choch',a.structure==='RANGING'?`CHoCH watch: break of ${fp(a.resLevels[0]?.price||0)}/${fp(a.supLevels[0]?.price||0)}`:`Last CHoCH: ${a.isLong?'Bullish':'Bearish'}`);
    txt('smc-dob',  a.obs.demandOB?`${fp(a.obs.demandOB.bot)} — ${fp(a.obs.demandOB.top)}`:'None identified');
    txt('smc-sob',  a.obs.supplyOB?`${fp(a.obs.supplyOB.bot)} — ${fp(a.obs.supplyOB.top)}`:'None identified');
    txt('smc-bfvg', a.fvgs.bull.length?`${fp(a.fvgs.bull[a.fvgs.bull.length-1].bot)}–${fp(a.fvgs.bull[a.fvgs.bull.length-1].top)}`:'None');
    txt('smc-sfvg', a.fvgs.bear.length?`${fp(a.fvgs.bear[a.fvgs.bear.length-1].bot)}–${fp(a.fvgs.bear[a.fvgs.bear.length-1].top)}`:'None');
    const breaker = findBreakerBlock(S.klines, a.isLong?a.obs.supplyOB:a.obs.demandOB);
    txt('smc-mit',  breaker?`Mitigation at ${fp(breaker.bot)}–${fp(breaker.top)}`:'No active mitigation block');
    txt('smc-pd',   a.pdZone, a.pdZone.includes('PREMIUM')?'var(--ruby)':a.pdZone.includes('DISCOUNT')?'var(--emerald)':'var(--amber)');
  
    txt('wy-phase', a.wyPhase);
    txt('wy-cm',    a.wyCM);
    txt('wy-ad',    a.wyAD);
    txt('wy-su',    a.wySU);
  
    txt('ict-po3',    a.po3);
    txt('ict-ote',    a.oteZone);
    txt('ict-judas',  a.judas, a.judas.includes('ACTIVE')?'var(--ruby)':'var(--dim)');
    txt('ict-turtle', a.turtleSoup);
    txt('ict-sb',     a.silverBullet, a.silverBullet.includes('ACTIVE')?'var(--gold)':'var(--dim)');
    txt('ict-gap',    a.nwog);
  
    // ── FLOW TAB ────────────────────────────────────────────────────────
    txt('fl-real',     a.dir.includes('LONG')?'UP — Bullish accumulation':a.dir.includes('SHORT')?'DOWN — Bearish distribution':'UNDETERMINED', a.isLong?'var(--emerald)':a.isShort?'var(--ruby)':'var(--amber)');
    txt('fl-apparent', `${a.t.change>=0?'UP':'DOWN'} (${Math.abs(a.t.change||0).toFixed(2)}% move)`);
    const shRisk = a.manipSigs.some(s=>s.txt.includes('STOP HUNT'))?'HIGH':'LOW';
    txt('fl-sh',       shRisk, shRisk==='HIGH'?'var(--ruby)':'var(--emerald)');
    const whale = a.manipSigs.some(s=>s.txt.includes('WHALE'))?'DETECTED':'Not detected';
    txt('fl-whale',    whale, whale==='DETECTED'?'var(--ruby)':'var(--dim)');
    txt('fl-sweep',    a.manipSigs.some(s=>s.txt.includes('STOP HUNT'))?'SWEEP DETECTED':'No sweep signal', a.manipSigs.some(s=>s.txt.includes('STOP HUNT'))?'var(--ruby)':'var(--dim)');
    txt('fl-obvdiv',   a.divs.pobv.includes('DIV')?a.divs.pobv:'Aligned ✓', a.divs.pobv.includes('DIV')?'var(--ruby)':'var(--emerald)');
    txt('fl-voldiv',   a.divs.pvol.includes('DIV')?a.divs.pvol:'Aligned ✓', a.divs.pvol.includes('DIV')?'var(--amber)':'var(--emerald)');
  
    txt('pa-pattern',  a.pa.pattern, a.pa.pattern.includes('▲')||a.pa.pattern.includes('BULL')?'var(--emerald)':a.pa.pattern.includes('▼')||a.pa.pattern.includes('BEAR')?'var(--ruby)':'var(--ice2)');
    txt('pa-candle',   a.pa.candleType);
    txt('pa-mom',      a.pa.momentum, a.pa.momentum==='BULLISH'?'var(--emerald)':'var(--ruby)');
    txt('pa-rej',      a.pa.rejection);
    txt('pa-rng',      `${a.pa.rangePct} (${+a.pa.rangePct>50?'buyers in control':'sellers in control'})`);
  
    txt('vol-ratio',   `${a.volRatio.toFixed(2)}x avg — ${a.volRatio>1.5?'HIGH':a.volRatio<0.7?'LOW':'NORMAL'}`, a.volRatio>1.5?'var(--emerald)':'var(--ice2)');
    txt('vol-obv',     a.obvTrend, a.obvTrend==='UP'?'var(--emerald)':'var(--ruby)');
    txt('vol-vwap',    a.vwapPos, a.vwapPos.includes('bullish')?'var(--emerald)':'var(--ruby)');
    txt('vol-bp',      a.bpPct + ' buying pressure');
    txt('vol-delta',   a.delta, a.delta.includes('buying')?'var(--emerald)':'var(--ruby)');
  
    txt('div-pobv',    a.divs.pobv, a.divs.pobv.includes('DIV')?'var(--amber)':'var(--dim)');
    txt('div-pvol',    a.divs.pvol, a.divs.pvol.includes('DIV')?'var(--amber)':'var(--dim)');
    txt('div-mom',     a.divs.mom,  a.divs.mom.includes('HIDDEN')?'var(--ruby)':'var(--dim)');
    txt('div-sm',      a.divs.sm,   a.divs.sm!=='Normal flow'?'var(--ruby)':'var(--dim)');
  
    // ── LEVELS TAB ──────────────────────────────────────────────────────
    const cur2 = a.cur;
    let resHtml = '', supHtml = '';
    a.resLevels.slice(0,4).forEach(r => {
      const dist = ((r.price-cur2)/cur2*100).toFixed(2);
      resHtml += `<div class="lvl-row">
        <span class="lvl-type" style="color:var(--ruby)">R</span>
        <div class="lvl-bar-wrap"><div class="lvl-bar-fill" style="width:${Math.min(100,parseFloat(dist)*20)}%;background:var(--ruby)"></div></div>
        <span class="lvl-price dn">${fp(r.price)}</span>
        <span class="lvl-label">+${dist}%</span>
      </div>`;
    });
    a.supLevels.slice(0,4).forEach(s => {
      const dist = ((cur2-s.price)/cur2*100).toFixed(2);
      supHtml += `<div class="lvl-row">
        <span class="lvl-type" style="color:var(--emerald)">S</span>
        <div class="lvl-bar-wrap"><div class="lvl-bar-fill" style="width:${Math.min(100,parseFloat(dist)*20)}%;background:var(--emerald)"></div></div>
        <span class="lvl-price up">${fp(s.price)}</span>
        <span class="lvl-label">-${dist}%</span>
      </div>`;
    });
    $('levels-res').innerHTML = resHtml || '<div class="d-row"><span class="d-key">No resistance levels above</span></div>';
    $('levels-sup').innerHTML = supHtml || '<div class="d-row"><span class="d-key">No support levels below</span></div>';
  
    txt('lp-bsl', a.resLevels[0] ? fp(a.resLevels[0].price) : '—');
    txt('lp-ssl', a.supLevels[0] ? fp(a.supLevels[0].price) : '—');
    // Equal highs/lows approximation
    const eqH = a.resLevels.filter((r,i,arr)=>arr.some((r2,j)=>i!==j&&Math.abs(r.price-r2.price)<r.price*0.003));
    const eqL = a.supLevels.filter((s,i,arr)=>arr.some((s2,j)=>i!==j&&Math.abs(s.price-s2.price)<s.price*0.003));
    txt('lp-eqh', eqH.length ? fp(eqH[0].price) : 'None detected');
    txt('lp-eql', eqL.length ? fp(eqL[0].price) : 'None detected');
    txt('lp-pdh', a.t.high ? fp(a.t.high) : '—');
    txt('lp-pdl', a.t.low  ? fp(a.t.low)  : '—');
  
    // Fibonacci
    let fibHtml = '';
    a.fibs.forEach(f => {
      const active = Math.abs(f.price-cur2)/cur2 < 0.005;
      fibHtml += `<div class="d-row" style="${active?'background:rgba(240,192,64,0.06)':''}">
        <span class="d-key" style="${active?'color:var(--gold)':''}">${f.label}</span>
        <span class="d-val" style="${active?'color:var(--gold)':''}">${fp(f.price)}</span>
      </div>`;
    });
    $('fib-levels').innerHTML = fibHtml || '<div class="d-row"><span class="d-key">Calculating...</span></div>';
  
    updateStrip();
  }
  
  // ══════════════════════════════════════════════════════════════════════
  // CHART — Candlestick + EMA21 + EMA55 + EMA200 + VWAP + S/R + FVG + OBs
  // ══════════════════════════════════════════════════════════════════════
  function drawChart() {
    const canvas = $('mainCanvas');
    const wrap   = $('canvas-wrap');
    const W = wrap.clientWidth;
    const H = wrap.clientHeight;
    if (!W || !H) return;
    canvas.width  = W;
    canvas.height = H;
  
    const ctx = canvas.getContext('2d');
    const K = S.klines;
    if (!K || K.length < 10) return;
  
    const a   = S.analysis;
    const dp  = mktDP(S.sym);
    const pad = { l:62, r:4, t:10, b:36 };
    const cW  = W - pad.l - pad.r;
    const cH  = H - pad.t - pad.b;
  
    // Show last N candles that fit
    const maxBars = Math.floor(cW / 5);
    const visible = K.slice(-Math.min(maxBars, K.length));
    const nV = visible.length;
  
    const allH = visible.map(k=>k.h);
    const allL = visible.map(k=>k.l);
    let hi = Math.max(...allH), lo = Math.min(...allL);
    const rng = hi-lo;
    hi += rng*0.06; lo -= rng*0.06;
  
    const toX = i => pad.l + (i+0.5)*(cW/nV);
    const toY = v => pad.t + cH - ((v-lo)/(hi-lo))*cH;
    const barW = Math.max(1, cW/nV - 1.5);
  
    ctx.clearRect(0, 0, W, H);
  
    // Background
    ctx.fillStyle = '#080d14';
    ctx.fillRect(0, 0, W, H);
  
    // Grid
    ctx.strokeStyle = 'rgba(255,255,255,0.035)';
    ctx.lineWidth = 1;
    for (let i=0;i<=6;i++) {
      const y = pad.t + cH/6*i;
      ctx.beginPath(); ctx.moveTo(pad.l,y); ctx.lineTo(W-pad.r,y); ctx.stroke();
      const val = hi-(hi-lo)/6*i;
      ctx.fillStyle = '#2a3d55';
      ctx.font = '9px JetBrains Mono';
      ctx.textAlign = 'right';
      ctx.fillText(fmtP(val,dp), pad.l-4, y+3);
    }
  
    // ── FVG zones (behind candles) ──────────────────────────────────────
    if (a.fvgs) {
      a.fvgs.bull.slice(-2).forEach(f => {
        if (f.top > lo && f.bot < hi) {
          ctx.fillStyle = 'rgba(0,229,160,0.06)';
          ctx.fillRect(pad.l, toY(f.top), cW, toY(f.bot)-toY(f.top));
          ctx.strokeStyle = 'rgba(0,229,160,0.15)';
          ctx.lineWidth = 1;
          ctx.strokeRect(pad.l, toY(f.top), cW, toY(f.bot)-toY(f.top));
        }
      });
      a.fvgs.bear.slice(-2).forEach(f => {
        if (f.top > lo && f.bot < hi) {
          ctx.fillStyle = 'rgba(255,51,85,0.06)';
          ctx.fillRect(pad.l, toY(f.top), cW, toY(f.bot)-toY(f.top));
          ctx.strokeStyle = 'rgba(255,51,85,0.15)';
          ctx.lineWidth = 1;
          ctx.strokeRect(pad.l, toY(f.top), cW, toY(f.bot)-toY(f.top));
        }
      });
    }
  
    // ── Order block zones ───────────────────────────────────────────────
    if (a.obs) {
      const { demandOB, supplyOB } = a.obs;
      if (demandOB && demandOB.top>lo && demandOB.bot<hi) {
        ctx.fillStyle = 'rgba(0,229,160,0.08)';
        ctx.fillRect(pad.l, toY(demandOB.top), cW, toY(demandOB.bot)-toY(demandOB.top));
        ctx.strokeStyle = 'rgba(0,229,160,0.3)';
        ctx.lineWidth = 1; ctx.setLineDash([3,3]);
        ctx.strokeRect(pad.l, toY(demandOB.top), cW, toY(demandOB.bot)-toY(demandOB.top));
        ctx.setLineDash([]);
        ctx.fillStyle = 'rgba(0,229,160,0.7)';
        ctx.font = '9px JetBrains Mono'; ctx.textAlign = 'left';
        ctx.fillText('DEMAND OB', pad.l+3, toY(demandOB.top)-3);
      }
      if (supplyOB && supplyOB.top>lo && supplyOB.bot<hi) {
        ctx.fillStyle = 'rgba(255,51,85,0.08)';
        ctx.fillRect(pad.l, toY(supplyOB.top), cW, toY(supplyOB.bot)-toY(supplyOB.top));
        ctx.strokeStyle = 'rgba(255,51,85,0.3)';
        ctx.lineWidth = 1; ctx.setLineDash([3,3]);
        ctx.strokeRect(pad.l, toY(supplyOB.top), cW, toY(supplyOB.bot)-toY(supplyOB.top));
        ctx.setLineDash([]);
        ctx.fillStyle = 'rgba(255,51,85,0.7)';
        ctx.font = '9px JetBrains Mono'; ctx.textAlign = 'left';
        ctx.fillText('SUPPLY OB', pad.l+3, toY(supplyOB.top)-3);
      }
    }
  
    // ── EMA lines ───────────────────────────────────────────────────────
    const drawLine = (arr, color, lw=1, dash=[]) => {
      if (!arr || arr.length < nV) return;
      const slice = arr.slice(-nV);
      ctx.beginPath();
      ctx.strokeStyle = color;
      ctx.lineWidth = lw;
      ctx.setLineDash(dash);
      slice.forEach((v,i) => {
        if (v<lo||v>hi) return;
        i===0 ? ctx.moveTo(toX(i),toY(v)) : ctx.lineTo(toX(i),toY(v));
      });
      ctx.stroke();
      ctx.setLineDash([]);
    };
  
    drawLine(a.ema21arr,  'rgba(0,144,255,0.7)',   1);
    drawLine(a.ema55arr,  'rgba(255,149,0,0.7)',    1);
    drawLine(a.ema200arr, 'rgba(144,96,255,0.6)',   1.5);
    drawLine(a.vwapArr,   'rgba(255,255,255,0.25)', 1, [4,4]);
  
    // ── Candles ─────────────────────────────────────────────────────────
    visible.forEach((k, i) => {
      const x    = toX(i);
      const bull = k.c >= k.o;
      const col  = bull ? '#00e5a0' : '#ff3355';
      const colD = bull ? 'rgba(0,229,160,0.5)' : 'rgba(255,51,85,0.5)';
  
      // Wick
      ctx.strokeStyle = col;
      ctx.lineWidth = 1;
      ctx.beginPath();
      ctx.moveTo(x, toY(k.h));
      ctx.lineTo(x, toY(k.l));
      ctx.stroke();
  
      // Body
      const y1 = toY(Math.max(k.o,k.c));
      const y2 = toY(Math.min(k.o,k.c));
      const bh = Math.max(1, y2-y1);
      ctx.fillStyle = bull ? 'rgba(0,229,160,0.65)' : 'rgba(255,51,85,0.65)';
      ctx.strokeStyle = col;
      ctx.lineWidth = 0.5;
      ctx.fillRect(x-barW/2, y1, barW, bh);
      ctx.strokeRect(x-barW/2, y1, barW, bh);
    });
  
    // ── Support / Resistance horizontal lines ───────────────────────────
    if (a.resLevels) {
      a.resLevels.slice(0,3).forEach(r => {
        if (r.price>lo && r.price<hi) {
          ctx.strokeStyle = 'rgba(255,51,85,0.35)';
          ctx.lineWidth = 1;
          ctx.setLineDash([6,6]);
          ctx.beginPath(); ctx.moveTo(pad.l,toY(r.price)); ctx.lineTo(W-pad.r,toY(r.price)); ctx.stroke();
          ctx.setLineDash([]);
          ctx.fillStyle = 'rgba(255,51,85,0.6)';
          ctx.font = '8px JetBrains Mono'; ctx.textAlign = 'right';
          ctx.fillText(fmtP(r.price,dp), pad.l-4, toY(r.price)-2);
        }
      });
    }
    if (a.supLevels) {
      a.supLevels.slice(0,3).forEach(s => {
        if (s.price>lo && s.price<hi) {
          ctx.strokeStyle = 'rgba(0,229,160,0.35)';
          ctx.lineWidth = 1;
          ctx.setLineDash([6,6]);
          ctx.beginPath(); ctx.moveTo(pad.l,toY(s.price)); ctx.lineTo(W-pad.r,toY(s.price)); ctx.stroke();
          ctx.setLineDash([]);
          ctx.fillStyle = 'rgba(0,229,160,0.6)';
          ctx.font = '8px JetBrains Mono'; ctx.textAlign = 'right';
          ctx.fillText(fmtP(s.price,dp), pad.l-4, toY(s.price)+9);
        }
      });
    }
  
    // ── Current price line ───────────────────────────────────────────────
    const cp = visible[nV-1].c;
    const cpY = toY(cp);
    const bull = visible[nV-1].c >= visible[nV-1].o;
    ctx.strokeStyle = bull ? 'rgba(0,229,160,0.8)' : 'rgba(255,51,85,0.8)';
    ctx.lineWidth = 1;
    ctx.setLineDash([2,4]);
    ctx.beginPath(); ctx.moveTo(pad.l,cpY); ctx.lineTo(W-pad.r,cpY); ctx.stroke();
    ctx.setLineDash([]);
    // Price tag
    ctx.fillStyle = bull ? 'rgba(0,229,160,0.9)' : 'rgba(255,51,85,0.9)';
    ctx.fillRect(0, cpY-9, pad.l-2, 18);
    ctx.fillStyle = '#04060a';
    ctx.font = 'bold 9px JetBrains Mono'; ctx.textAlign = 'right';
    ctx.fillText(fmtP(cp,dp), pad.l-5, cpY+3);
  
    // ── X-axis ───────────────────────────────────────────────────────────
    ctx.fillStyle = '#2a3d55';
    ctx.font = '8px JetBrains Mono'; ctx.textAlign = 'center';
    const xStep = Math.max(1, Math.floor(nV/6));
    for (let i=0;i<nV;i+=xStep) {
      const d = new Date(visible[i].t);
      const lbl = (d.getMonth()+1)+'/'+d.getDate()+' '+String(d.getHours()).padStart(2,'0')+':00';
      ctx.fillText(lbl, toX(i), H-pad.b+14);
    }
  
    // ── Verdict watermark ────────────────────────────────────────────────
    if (a.dir) {
      ctx.globalAlpha = 0.04;
      ctx.font = 'bold 80px Syne, sans-serif';
      ctx.fillStyle = a.isLong?'#00e5a0':a.isShort?'#ff3355':'#ff9500';
      ctx.textAlign = 'center';
      ctx.fillText(a.isLong?'LONG':a.isShort?'SHORT':'WAIT', W/2, H/2+20);
      ctx.globalAlpha = 1;
    }
  }
  
  // ─── TICKER TAPE ──────────────────────────────────────────────────────
  function buildTicker() {
    const items = MARKETS.map(m => {
      const t = S.tickers[m.id];
      if (!t) return '';
      const chg = t.change>=0?'+':'';
      const col = t.change>=0?'var(--emerald)':'var(--ruby)';
      return `<span class="tick-item">
        <span class="tick-sym">${m.name}</span>
        <span style="font-family:'JetBrains Mono',monospace;font-size:10px">${fmtMkt(t.price,m.id)}</span>
        <span style="color:${col};font-family:'JetBrains Mono',monospace;font-size:9px">${chg}${t.change.toFixed(2)}%</span>
      </span>`;
    }).filter(Boolean);
  
    const content = items.join('')+items.join('');
    $('ticker-inner').innerHTML = content;
  }
  
  // ─── POLLING LOOP — 5s heartbeat ─────────────────────────────────────
  setInterval(async () => {
    await fetchAllTickers().catch(()=>{});
    const now = Date.now();
    if (now - S.analysisThrottle > 25000 && S.klines.length) {
      S.analysisThrottle = now;
      fetchKlines(S.sym, S.tf).catch(()=>{});
    }
  }, 5000);
  
  // ─── RESIZE ───────────────────────────────────────────────────────────
  window.addEventListener('resize', ()=>{ if(S.klines.length) drawChart(); });
  
  // ──────────────────────────────────────────────────────────────────────
  // INIT
  // ──────────────────────────────────────────────────────────────────────
  async function init() {
    const setMsg = m => { $('loader-msg').textContent = m; };
  
    setMsg('CONNECTING TO BINANCE...');
    await fetchAllTickers().catch(e=>console.warn('Initial ticker fail:',e));
  
    setMsg('LOADING BTC/USD CHART DATA...');
    await fetchKlines('BTCUSDT', '1h').catch(e=>console.warn('Initial klines fail:',e));
  
    setMsg('STARTING LIVE FEED...');
    connectWS();
  
    setMsg('CALIBRATING INTELLIGENCE ENGINE...');
    if (S.klines.length) { analyse(); }
  
    renderSymbols();
    buildTicker();
    updateStrip();
  
    // Dismiss loader
    setTimeout(()=>{
      const l = $('loader');
      l.style.transition = 'opacity 0.6s';
      l.style.opacity = '0';
      setTimeout(()=>l.style.display='none', 600);
    }, 400);
  }
  
  init().catch(e=>{
    console.error('Init failed:', e);
    $('loader-msg').textContent = 'CONNECTION ERROR — RETRYING...';
    setTimeout(init, 3000);
  });
  </script>
  </body>
  </html>
