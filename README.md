<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Obsidian Terminal · Crypto &amp; Forex</title>
    <link rel="icon"
        href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 16 16'%3E%3Crect width='16' height='16' rx='3' fill='%2310B981'/%3E%3C/svg%3E">
    <link rel="stylesheet" href="style.css">
</head>

<body>
    <div class="app" id="app">

        <!-- ===== Header ===== -->
        <header class="topbar">
            <button class="icon-btn" id="sidebarToggle" aria-label="Toggle sidebar">☰</button>
            <div class="brand"><span class="brand-mark"></span>OBSIDIAN<span class="muted">TERMINAL</span></div>
            <span class="badge">PAPER TRADING</span>
            <div class="spacer"></div>
            <span class="feed" id="feedStatus"><i></i><span>Connecting…</span></span>
            <div class="account">
                <div><small>Balance</small><b id="hdrBalance">—</b></div>
                <div><small>Equity</small><b id="hdrEquity">—</b></div>
                <div><small>Open PnL</small><b id="hdrPnl">—</b></div>
            </div>
        </header>

        <!-- ===== Ticker tape ===== -->
        <div class="ticker" aria-label="Live prices">
            <div class="ticker-track" id="ticker"></div>
        </div>

        <!-- ===== Left sidebar ===== -->
        <aside class="sidebar">
            <section>
                <h2>Watchlist</h2>
                <ul class="pair-list" id="watchlist"></ul>
            </section>
            <section>
                <h2>All markets</h2>
                <ul class="pair-list" id="markets"></ul>
            </section>
        </aside>

        <!-- ===== Main workspace ===== -->
        <main class="workspace">
            <section class="panel chart-panel">
                <div class="chart-head">
                    <button class="star" id="chartStar" aria-label="Toggle watchlist">☆</button>
                    <div>
                        <h1 id="chartSymbol">BTC/USDT</h1>
                        <small class="muted" id="chartSource">—</small>
                    </div>
                    <div class="quote">
                        <b id="chartPrice">—</b>
                        <span id="chartChange">—</span>
                    </div>
                    <div class="spacer"></div>
                    <div class="segmented" id="symbolTabs"></div>
                    <div class="segmented" id="timeframes">
                        <button data-tf="1H">1H</button><button data-tf="4H">4H</button>
                        <button data-tf="1D">1D</button><button data-tf="1W">1W</button>
                    </div>
                    <div class="segmented" id="chartType">
                        <button data-type="candle">Candles</button><button data-type="line">Line</button>
                    </div>
                </div>
                <div class="ohlc" id="ohlc"></div>
                <div class="chart-wrap">
                    <canvas id="chart" aria-label="Price chart"></canvas>
                    <div class="chart-loading" id="chartLoading">Loading candles…</div>
                </div>
                <small class="hint">Scroll to zoom · drag to pan · double-click to reset · <span
                        class="ema-key">━</span> EMA 20</small>
            </section>

            <section class="panel">
                <div class="tabs" id="tabs">
                    <button data-tab="positions" class="active">Positions <em id="posCount">0</em></button>
                    <button data-tab="history">History <em id="histCount">0</em></button>
                    <button data-tab="alerts">Alerts <em id="alertCount">0</em></button>
                </div>

                <div class="tab-body" data-panel="positions">
                    <div class="table-wrap">
                        <table>
                            <thead>
                                <tr>
                                    <th>Pair</th>
                                    <th>Side</th>
                                    <th>Size</th>
                                    <th>Entry</th>
                                    <th>Mark</th>
                                    <th>SL / TP</th>
                                    <th>PnL (USD)</th>
                                    <th></th>
                                </tr>
                            </thead>
                            <tbody id="positionsBody"></tbody>
                        </table>
                    </div>
                </div>

                <div class="tab-body" data-panel="history" hidden>
                    <div class="table-wrap">
                        <table>
                            <thead>
                                <tr>
                                    <th>Closed</th>
                                    <th>Pair</th>
                                    <th>Side</th>
                                    <th>Size</th>
                                    <th>Entry</th>
                                    <th>Exit</th>
                                    <th>Reason</th>
                                    <th>PnL (USD)</th>
                                </tr>
                            </thead>
                            <tbody id="historyBody"></tbody>
                        </table>
                    </div>
                </div>

                <div class="tab-body" data-panel="alerts" hidden>
                    <form id="alertForm" class="inline-form" novalidate>
                        <label>Pair <select id="alertSymbol"></select></label>
                        <label>Target price <input id="alertPrice" type="number" step="any" min="0"
                                inputmode="decimal"></label>
                        <button class="btn primary" type="submit">Add alert</button>
                    </form>
                    <ul class="alert-list" id="alertList"></ul>
                </div>
            </section>
        </main>

        <!-- ===== Right panel ===== -->
        <aside class="rightbar">
            <section class="panel">
                <h2>Order ticket · <span id="orderSymbol">BTC/USDT</span></h2>
                <form id="orderForm" novalidate>
                    <label><span>Size (<span id="orderUnit">BTC</span>)</span> <input id="orderSize" type="number"
                            step="any" min="0" inputmode="decimal"></label>
                    <label>Leverage
                        <select id="orderLeverage">
                            <option value="1">1×</option>
                            <option value="10" selected>10×</option>
                            <option value="50">50×</option>
                            <option value="100">100×</option>
                        </select>
                    </label>
                    <div class="row">
                        <label>Stop-loss <input id="orderSl" type="number" step="any" min="0" placeholder="optional"
                                inputmode="decimal"></label>
                        <label>Take-profit <input id="orderTp" type="number" step="any" min="0" placeholder="optional"
                                inputmode="decimal"></label>
                    </div>
                    <dl class="summary">
                        <dt>Notional</dt>
                        <dd id="orderNotional">—</dd>
                        <dt>Margin required</dt>
                        <dd id="orderMargin">—</dd>
                        <dt>Free margin</dt>
                        <dd id="orderFree">—</dd>
                    </dl>
                    <div class="row">
                        <button type="button" class="btn buy" id="buyBtn">Buy / Long</button>
                        <button type="button" class="btn sell" id="sellBtn">Sell / Short</button>
                    </div>
                </form>
            </section>

            <section class="panel">
                <h2>Position size &amp; R:R</h2>
                <form id="calcForm" novalidate>
                    <div class="row">
                        <label>Account balance ($) <input id="calcBalance" type="number" step="any" min="0"
                                value="10000" inputmode="decimal"></label>
                        <label>Risk % <input id="calcRisk" type="number" step="0.1" min="0" max="100" value="1"
                                inputmode="decimal"></label>
                    </div>
                    <div class="row">
                        <label>Entry price <input id="calcEntry" type="number" step="any" min="0"
                                inputmode="decimal"></label>
                        <label>Stop-loss <input id="calcStop" type="number" step="any" min="0"
                                inputmode="decimal"></label>
                    </div>
                    <button type="button" class="link" id="calcFill">Use current price (1% stop)</button>
                    <p class="error" id="calcError" hidden></p>
                    <dl class="summary">
                        <dt>Direction</dt>
                        <dd id="outSide">—</dd>
                        <dt>Position size</dt>
                        <dd id="outUnits">—</dd>
                        <dt>Lots</dt>
                        <dd id="outLots">—</dd>
                        <dt>Position value</dt>
                        <dd id="outValue">—</dd>
                        <dt>Potential loss</dt>
                        <dd id="outLoss" class="down">—</dd>
                        <dt>Take-profit 1:2</dt>
                        <dd id="outTp2" class="up">—</dd>
                        <dt>Take-profit 1:3</dt>
                        <dd id="outTp3" class="up">—</dd>
                    </dl>
                    <button type="button" class="btn ghost" id="calcApply">Send to order ticket</button>
                </form>
            </section>

            <button class="link danger" id="resetBtn">Reset demo account</button>
        </aside>
    </div>

    <div class="toasts" id="toasts" role="status" aria-live="polite"></div>
    <script src="script.js"></script>
</body>

</html>



/* ========== Tokens ========== */
:root {
    --bg: #0B0E14;
    --panel: #151A23;
    --panel-2: #1B212D;
    --line: #252C3A;
    --text: #F5F7FA;
    --muted: #8A94A6;
    --up: #10B981;
    --down: #EF4444;
    --accent: #3B82F6;
    --gold: #F5B942;
    --sidebar: 230px;
    color-scheme: dark;
}

/* ========== Base ========== */
* {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
}

[hidden] {
    display: none !important;
}

body {
    background: var(--bg);
    color: var(--text);
    font: 13px/1.45 Inter, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
    font-variant-numeric: tabular-nums;
}

button,
input,
select {
    font: inherit;
    color: inherit;
}

button {
    cursor: pointer;
    background: none;
    border: 0;
}

button:focus-visible,
input:focus-visible,
select:focus-visible,
li:focus-visible {
    outline: 2px solid var(--accent);
    outline-offset: 1px;
}

h1 {
    font-size: 17px;
}

h2 {
    font-size: 11px;
    text-transform: uppercase;
    letter-spacing: .09em;
    color: var(--muted);
    margin-bottom: 10px;
}

.muted {
    color: var(--muted);
}

.up {
    color: var(--up);
}

.down {
    color: var(--down);
}

.spacer {
    flex: 1;
}

/* ========== Grid layout ========== */
.app {
    display: grid;
    grid-template-columns: var(--sidebar) minmax(0, 1fr) 320px;
    grid-template-rows: 52px 36px 1fr;
    grid-template-areas: "top top top" "tick tick tick" "side main right";
    height: 100vh;
    height: 100dvh;
}

.app.collapsed {
    grid-template-columns: 0 minmax(0, 1fr) 320px;
}

.app.collapsed .sidebar {
    visibility: hidden;
    padding: 0;
    border: 0;
}

.topbar {
    grid-area: top;
    display: flex;
    align-items: center;
    gap: 12px;
    padding: 0 14px;
    background: var(--panel);
    border-bottom: 1px solid var(--line);
}

.icon-btn {
    font-size: 18px;
    padding: 4px 8px;
    border-radius: 4px;
}

.icon-btn:hover {
    background: var(--panel-2);
}

.brand {
    font-weight: 800;
    letter-spacing: .08em;
    display: flex;
    align-items: center;
    gap: 6px;
    white-space: nowrap;
}

.brand-mark {
    width: 10px;
    height: 10px;
    background: var(--up);
    transform: rotate(45deg);
    margin-right: 4px;
}

.badge {
    font-size: 10px;
    border: 1px solid var(--gold);
    color: var(--gold);
    border-radius: 3px;
    padding: 1px 6px;
    white-space: nowrap;
}

.feed {
    display: flex;
    align-items: center;
    gap: 6px;
    color: var(--muted);
    font-size: 12px;
}

.feed i {
    width: 7px;
    height: 7px;
    border-radius: 50%;
    background: var(--muted);
}

.feed.live i {
    background: var(--up);
}

.feed.sim i {
    background: var(--gold);
}

.account {
    display: flex;
    gap: 18px;
    text-align: right;
}

.account small {
    display: block;
    color: var(--muted);
    font-size: 10px;
    text-transform: uppercase;
}

/* ========== Ticker tape ========== */
.ticker {
    grid-area: tick;
    overflow: hidden;
    border-bottom: 1px solid var(--line);
    background: var(--bg);
}

.ticker-track {
    display: flex;
    width: max-content;
    animation: scroll 45s linear infinite;
}

.ticker:hover .ticker-track,
.ticker:focus-within .ticker-track {
    animation-play-state: paused;
}

.tick {
    display: flex;
    gap: 8px;
    padding: 0 20px;
    height: 35px;
    align-items: center;
    border-right: 1px solid var(--line);
    white-space: nowrap;
}

@keyframes scroll {
    to {
        transform: translateX(-50%);
    }
}

/* ========== Sidebar ========== */
.sidebar {
    grid-area: side;
    overflow-y: auto;
    padding: 14px 8px;
    background: var(--panel);
    border-right: 1px solid var(--line);
}

.sidebar h2 {
    padding: 0 8px;
}

.sidebar section {
    margin-bottom: 20px;
}

.pair-list {
    list-style: none;
}

.pair {
    display: grid;
    grid-template-columns: 22px 1fr auto;
    align-items: center;
    gap: 4px;
    padding: 6px;
    border-radius: 5px;
    cursor: pointer;
}

.pair:hover,
.pair.active {
    background: var(--panel-2);
}

.pair .px {
    text-align: right;
}

.pair small {
    display: block;
    font-size: 11px;
}

.pair-list .empty {
    color: var(--muted);
    padding: 4px 8px;
}

.star {
    color: var(--muted);
    font-size: 16px;
    line-height: 1;
}

.star.on {
    color: var(--gold);
}

/* ========== Flash animations ========== */
.flash-up {
    animation: flashUp .9s ease-out;
}

.flash-down {
    animation: flashDown .9s ease-out;
}

@keyframes flashUp {
    from {
        background: rgba(16, 185, 129, .35);
        color: var(--up);
    }
}

@keyframes flashDown {
    from {
        background: rgba(239, 68, 68, .35);
        color: var(--down);
    }
}

/* ========== Panels ========== */
.workspace,
.rightbar {
    overflow-y: auto;
    padding: 8px;
    display: flex;
    flex-direction: column;
    gap: 8px;
    min-width: 0;
}

.workspace {
    grid-area: main;
}

.rightbar {
    grid-area: right;
    border-left: 1px solid var(--line);
}

.panel {
    background: var(--panel);
    border: 1px solid var(--line);
    border-radius: 8px;
    padding: 12px;
    flex-shrink: 0;
}

/* ========== Chart ========== */
.chart-head {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 10px;
}

.quote b {
    font-size: 20px;
    margin-right: 8px;
    border-radius: 3px;
    padding: 0 3px;
}

.segmented {
    display: flex;
    background: var(--bg);
    border-radius: 6px;
    padding: 2px;
}

.segmented button {
    padding: 4px 9px;
    border-radius: 4px;
    color: var(--muted);
    font-size: 12px;
}

.segmented button.active {
    background: var(--panel-2);
    color: var(--text);
}

.ohlc {
    min-height: 20px;
    margin-top: 8px;
    font-size: 12px;
    color: var(--muted);
    display: flex;
    flex-wrap: wrap;
    gap: 0 12px;
}

.chart-wrap {
    position: relative;
    height: clamp(300px, 48vh, 560px);
}

#chart {
    display: block;
    width: 100%;
    height: 100%;
    cursor: crosshair;
    touch-action: pan-y;
}

.chart-loading {
    position: absolute;
    inset: 0;
    display: grid;
    place-items: center;
    background: rgba(21, 26, 35, .75);
    color: var(--muted);
}

.hint {
    color: var(--muted);
    font-size: 11px;
}

.ema-key {
    color: var(--accent);
}

/* ========== Tabs and tables ========== */
.tabs {
    display: flex;
    gap: 4px;
    border-bottom: 1px solid var(--line);
    margin-bottom: 10px;
}

.tabs button {
    padding: 6px 12px;
    color: var(--muted);
    border-bottom: 2px solid transparent;
}

.tabs button.active {
    color: var(--text);
    border-color: var(--accent);
}

.tabs em {
    font-style: normal;
    font-size: 11px;
    background: var(--panel-2);
    border-radius: 8px;
    padding: 0 6px;
}

.table-wrap {
    overflow-x: auto;
    max-height: 260px;
}

table {
    width: 100%;
    border-collapse: collapse;
    white-space: nowrap;
}

th,
td {
    text-align: right;
    padding: 6px 8px;
    border-bottom: 1px solid var(--line);
}

th {
    color: var(--muted);
    font-weight: 500;
    font-size: 11px;
}

th:first-child,
td:first-child {
    text-align: left;
}

td.empty {
    text-align: center;
    color: var(--muted);
    padding: 22px;
}

/* ========== Forms ========== */
form {
    display: flex;
    flex-direction: column;
    gap: 9px;
}

label {
    display: flex;
    flex-direction: column;
    gap: 3px;
    color: var(--muted);
    font-size: 11px;
    min-width: 0;
    flex: 1;
}

input,
select {
    width: 100%;
    background: var(--bg);
    border: 1px solid var(--line);
    border-radius: 5px;
    padding: 7px 8px;
    color: var(--text);
    font-size: 13px;
}

.row {
    display: flex;
    gap: 8px;
    align-items: flex-end;
}

.summary {
    display: grid;
    grid-template-columns: auto 1fr;
    gap: 3px 10px;
    background: var(--bg);
    border-radius: 6px;
    padding: 10px;
}

.summary dt {
    color: var(--muted);
}

.summary dd {
    text-align: right;
    font-weight: 600;
}

.btn {
    flex: 1;
    padding: 9px 12px;
    border-radius: 6px;
    font-weight: 700;
}

.btn:hover {
    filter: brightness(1.12);
}

.btn:disabled {
    opacity: .45;
    cursor: not-allowed;
}

.buy {
    background: var(--up);
    color: #04150F;
}

.sell {
    background: var(--down);
    color: #1A0505;
}

.primary {
    background: var(--accent);
    flex: 0;
    white-space: nowrap;
}

.ghost {
    border: 1px solid var(--line);
}

.small {
    padding: 3px 9px;
    font-size: 11px;
    border: 1px solid var(--line);
    border-radius: 4px;
}

.small:hover {
    background: var(--panel-2);
}

.link {
    color: var(--accent);
    font-size: 12px;
    align-self: flex-start;
}

.link.danger {
    color: var(--muted);
    align-self: center;
    padding: 6px;
}

.error {
    color: var(--down);
    font-size: 12px;
}

/* ========== Alerts and toasts ========== */
.inline-form {
    flex-direction: row;
    align-items: flex-end;
    flex-wrap: wrap;
    margin-bottom: 8px;
}

.inline-form label {
    min-width: 130px;
}

.alert-list {
    list-style: none;
}

.alert-list li {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 8px;
    padding: 7px 4px;
    border-bottom: 1px solid var(--line);
}

.alert-list .done {
    color: var(--muted);
}

.toasts {
    position: fixed;
    right: 14px;
    bottom: 14px;
    display: flex;
    flex-direction: column;
    gap: 8px;
    z-index: 50;
    max-width: min(340px, calc(100vw - 28px));
}

.toast {
    background: var(--panel-2);
    border: 1px solid var(--line);
    border-left: 3px solid var(--accent);
    border-radius: 6px;
    padding: 10px 14px;
    box-shadow: 0 8px 24px #0008;
}

.toast.success {
    border-left-color: var(--up);
}

.toast.error {
    border-left-color: var(--down);
}

.toast.alert {
    border-left-color: var(--gold);
}

/* ========== Responsive ========== */
@media (max-width: 1150px) {
    .app {
        grid-template-columns: var(--sidebar) minmax(0, 1fr);
        grid-template-rows: 52px 36px auto auto;
        grid-template-areas: "top top" "tick tick" "side main" "side right";
        height: auto;
        min-height: 100dvh;
    }

    .app.collapsed {
        grid-template-columns: 0 minmax(0, 1fr);
    }

    .workspace,
    .rightbar {
        overflow: visible;
    }

    .rightbar {
        border-left: 0;
    }
}

@media (max-width: 760px) {

    .app,
    .app.collapsed {
        grid-template-columns: minmax(0, 1fr);
        grid-template-areas: "top" "tick" "main" "right";
        grid-template-rows: auto 36px auto auto;
    }

    .topbar {
        flex-wrap: wrap;
        padding: 8px 12px;
        row-gap: 6px;
    }

    .badge,
    .brand .muted {
        display: none;
    }

    .account {
        width: 100%;
        justify-content: space-between;
        text-align: left;
    }

    /* On phones the sidebar is a drawer, closed unless .drawer is set */
    .sidebar,
    .app.collapsed .sidebar {
        position: fixed;
        z-index: 40;
        top: 0;
        bottom: 0;
        left: 0;
        width: 260px;
        padding: 14px 8px;
        visibility: hidden;
        transform: translateX(-100%);
        transition: .2s;
    }

    .app.drawer .sidebar {
        visibility: visible;
        transform: none;
        box-shadow: 0 0 0 100vmax #0009;
    }
}

@media (prefers-reduced-motion: reduce) {
    .ticker {
        overflow-x: auto;
    }

    .ticker-track,
    .flash-up,
    .flash-down {
        animation: none;
    }
}


(() => {
'use strict';


const ASSETS = {
  'BTC/USDT': { unit: 'BTC', dp: 2, vol: 0.00045, seed: 90000, cg: 'bitcoin',     bn: 'BTCUSDT',  lot: 1 },
  'ETH/USDT': { unit: 'ETH', dp: 2, vol: 0.0006,  seed: 3000,  cg: 'ethereum',    bn: 'ETHUSDT',  lot: 1 },
  'XAU/USD':  { unit: 'oz',  dp: 2, vol: 0.00018, seed: 4200,  fx: 'xau',         bn: 'PAXGUSDT', lot: 100 },
  'EUR/USD':  { unit: 'EUR', dp: 5, vol: 0.00006, seed: 1.16,  fx: 'eur',         bn: 'EURUSDT',  lot: 100000 },
  'GBP/USD':  { unit: 'GBP', dp: 5, vol: 0.00007, seed: 1.33,  fx: 'gbp',         bn: null,       lot: 100000 },
  'SOL/USDT': { unit: 'SOL', dp: 2, vol: 0.0009,  seed: 135,   cg: 'solana',      bn: 'SOLUSDT',  lot: 1 },
  'BNB/USDT': { unit: 'BNB', dp: 2, vol: 0.0006,  seed: 890,   cg: 'binancecoin', bn: 'BNBUSDT',  lot: 1 },
  'XRP/USDT': { unit: 'XRP', dp: 4, vol: 0.0008,  seed: 2.0,   cg: 'ripple',      bn: 'XRPUSDT',  lot: 1 }
};
const SYMBOLS = Object.keys(ASSETS);
const CHART_TABS = ['BTC/USDT', 'ETH/USDT', 'XAU/USD', 'EUR/USD'];
const TIMEFRAMES = { '1H': 36e5, '4H': 144e5, '1D': 864e5, '1W': 6048e5 };
const CG = 'https://api.coingecko.com/api/v3';
const BINANCE = 'https://data-api.binance.vision/api/v3/klines';
const START_BALANCE = 10000;
const TICK_MS = 2000;
const POLL_MS = 60000;           
const STORE_KEY = 'obsidian-terminal-v1';

/* ---------- 2. State & persistence ---------- */
const defaults = () => ({
  balance: START_BALANCE, positions: [], history: [], alerts: [],
  watchlist: ['BTC/USDT', 'XAU/USD'], lastPrices: {},
  symbol: 'BTC/USDT', timeframe: '1H', chartType: 'candle', collapsed: false
});

/** Load saved state, discarding anything malformed. */
function loadState() {
  const s = defaults();
  try {
    const raw = JSON.parse(localStorage.getItem(STORE_KEY)) || {};
    const num = Number.isFinite;
    const okTrade = t => t && ASSETS[t.symbol] && ['long', 'short'].includes(t.side) &&
      [t.id, t.size, t.entry].every(num);
    if (num(raw.balance)) s.balance = raw.balance;
    if (Array.isArray(raw.positions)) s.positions = raw.positions.filter(p => okTrade(p) && num(p.margin));
    if (Array.isArray(raw.history)) s.history = raw.history.filter(t => okTrade(t) && num(t.exit) && num(t.pnl) && num(t.closedAt));
    if (Array.isArray(raw.alerts)) s.alerts = raw.alerts.filter(a => a && ASSETS[a.symbol] && num(a.id) && num(a.price) && ['above', 'below'].includes(a.dir));
    if (Array.isArray(raw.watchlist)) s.watchlist = raw.watchlist.filter(x => ASSETS[x]);
    if (raw.lastPrices) SYMBOLS.forEach(k => { if (raw.lastPrices[k] > 0) s.lastPrices[k] = raw.lastPrices[k]; });
    if (ASSETS[raw.symbol]) s.symbol = raw.symbol;
    if (TIMEFRAMES[raw.timeframe]) s.timeframe = raw.timeframe;
    if (raw.chartType === 'line') s.chartType = 'line';
    s.collapsed = raw.collapsed === true;
  } catch { /* storage blocked or corrupt: start fresh */ }
  return s;
}

let state = loadState();
function save() {
  try { localStorage.setItem(STORE_KEY, JSON.stringify(state)); } catch { /* private mode / quota */ }
}

/** Runtime market data (not persisted except lastPrices). */
const market = {};
SYMBOLS.forEach(s => {
  const p = state.lastPrices[s] || ASSETS[s].seed;
  market[s] = { price: p, anchor: p, open24: p, live: false };
});
let ready = false;   // trading and alerts wait until the first API attempt settles

/* ---------- 3. Utilities ---------- */
const $ = id => document.getElementById(id);
const fmt = (v, dp = 2) => v.toLocaleString('en-US', { minimumFractionDigits: dp, maximumFractionDigits: dp });
const px = (s, v) => fmt(v, ASSETS[s].dp);
const money = v => (v < 0 ? '-$' : '$') + fmt(Math.abs(v));
const signed = v => (v >= 0 ? '+' : '') + fmt(v);
const tone = v => (v >= 0 ? 'up' : 'down');
const change = s => (market[s].price / market[s].open24 - 1) * 100;
const num = id => { const v = $(id).value.trim(); return v === '' ? null : Number(v); };
let lastId = 0;
const uid = () => (lastId = Math.max(Date.now(), lastId + 1));

function toast(message, type = 'info') {
  const el = document.createElement('div');
  el.className = `toast ${type}`;
  el.textContent = message;
  $('toasts').append(el);
  setTimeout(() => el.remove(), type === 'alert' ? 10000 : 4000);
}

/** Set text and flash green/red according to direction. */
function flash(el, text, dir) {
  if (el.textContent === text) return;
  el.textContent = text;
  if (!dir) return;
  el.classList.remove('flash-up', 'flash-down');
  void el.offsetWidth; // restart the CSS animation
  el.classList.add(dir > 0 ? 'flash-up' : 'flash-down');
}

async function getJSON(url) {
  const ctrl = new AbortController();
  const timer = setTimeout(() => ctrl.abort(), 7000);
  try {
    const res = await fetch(url, { signal: ctrl.signal });
    if (!res.ok) throw new Error(`HTTP ${res.status}`);
    return await res.json();
  } finally { clearTimeout(timer); }
}

/* ---------- 4. Market feed: CoinGecko + tick simulator ---------- */
let failures = 0;

/** Move a symbol to a real quote, rescaling its cached candles to match. */
function setAnchor(symbol, price, changePct) {
  const m = market[symbol];
  if (!(price > 0)) return;
  // Don't jump from simulated to real prices under an open trade or pending alert
  if (ready && !m.live && (state.positions.some(p => p.symbol === symbol) ||
      state.alerts.some(a => a.symbol === symbol && !a.hitAt))) return;
  if (!m.live) { m.price = price; rescaleCandles(symbol, price); }
  m.anchor = price;
  m.live = true;
  if (Number.isFinite(changePct)) m.open24 = price / (1 + changePct / 100);
  else if (!m.hasRef) m.open24 = price;   // FX has no 24h field: measure from first quote
  m.hasRef = true;
}

async function pollCoinGecko() {
  const ids = SYMBOLS.map(s => ASSETS[s].cg).filter(Boolean).join(',');
  let ok = false;
  if (navigator.onLine !== false) {
    const [coins, rates] = await Promise.allSettled([
      getJSON(`${CG}/simple/price?ids=${ids}&vs_currencies=usd&include_24hr_change=true`),
      getJSON(`${CG}/exchange_rates`)
    ]);
    if (coins.status === 'fulfilled') {
      SYMBOLS.forEach(s => {
        const d = coins.value?.[ASSETS[s].cg];
        if (d) { setAnchor(s, d.usd, d.usd_24h_change); ok = true; }
      });
    }
    if (rates.status === 'fulfilled') {
      // Rates are quoted per 1 BTC, so USD-per-unit = usd / unit
      const r = rates.value?.rates;
      SYMBOLS.forEach(s => {
        const k = ASSETS[s].fx;
        if (k && r?.usd?.value && r?.[k]?.value) { setAnchor(s, r.usd.value / r[k].value); ok = true; }
      });
    }
  }
  failures = ok ? 0 : failures + 1;
  updateFeedStatus(ok);
  // Back off (max 5 min) so a rate-limited or offline client stops hammering the API
  setTimeout(pollCoinGecko, Math.min(POLL_MS * 2 ** Math.max(0, failures - 1), 300000));
}

function updateFeedStatus(ok) {
  const el = $('feedStatus');
  const anyLive = SYMBOLS.some(s => market[s].live);
  el.className = `feed ${ok ? 'live' : 'sim'}`;
  el.lastElementChild.textContent = ok ? 'CoinGecko + sim ticks'
    : anyLive ? 'API unavailable · simulating' : 'Offline · simulated prices';
}

/** Random walk with a gentle pull back to the last real quote. */
function tick() {
  SYMBOLS.forEach(s => {
    const m = market[s], a = ASSETS[s];
    m.prev = m.price;
    const noise = (Math.random() - 0.5) * 2 * a.vol;
    const pull = m.live ? (m.anchor - m.price) / m.price * 0.15 : 0;
    m.price = Number((m.price * (1 + noise + pull)).toFixed(a.dp));
    updateLiveCandle(s);
    state.lastPrices[s] = m.price;
  });
  if (ready) { checkStops(); checkAlerts(); }
  refreshPrices();
  save();
}

/* ---------- 5. Candle history ---------- */
const candleCache = new Map();   // "SYMBOL|TF" -> { data, source }
const keyOf = (s, tf) => `${s}|${tf}`;

/** Synthetic history that ends exactly at the current price. */
function simulateCandles(symbol, tf, count = 200) {
  const a = ASSETS[symbol], step = TIMEFRAMES[tf];
  const vol = a.vol * Math.sqrt(step / 36e5) * 8;
  const bucket = Math.floor(Date.now() / step) * step;
  const out = [];
  let close = market[symbol].price;
  for (let i = 0; i < count; i++) {
    const open = close * (1 + (Math.random() - 0.5) * 2 * vol);
    out.unshift({
      t: bucket - i * step, o: open, c: close,
      h: Math.max(open, close) * (1 + Math.random() * vol * 0.6),
      l: Math.min(open, close) * (1 - Math.random() * vol * 0.6)
    });
    close = open;
  }
  return out;
}

async function loadCandles(symbol, tf) {
  const key = keyOf(symbol, tf);
  const cached = candleCache.get(key);
  if (cached && Date.now() - cached.at < 5 * 60000) return cached;

  let data = null, source = 'sim';
  const bn = ASSETS[symbol].bn;
  if (bn && navigator.onLine !== false) {
    try {
      const rows = await getJSON(`${BINANCE}?symbol=${bn}&interval=${tf.toLowerCase()}&limit=200`);
      const parsed = rows.map(r => ({ t: r[0], o: +r[1], h: +r[2], l: +r[3], c: +r[4] }));
      if (parsed.length > 1) { data = parsed; source = bn; }
    } catch { /* fall through to simulator */ }
  }
  const entry = { data: data || simulateCandles(symbol, tf), source, at: Date.now() };
  candleCache.set(key, entry);
  rescale(entry.data, market[symbol].price);
  return entry;
}

/** Shift history proportionally so its last close equals `price`. */
function rescale(data, price) {
  const k = price / data[data.length - 1].c;
  data.forEach(c => { c.o *= k; c.h *= k; c.l *= k; c.c *= k; });
}
function rescaleCandles(symbol, price) {
  candleCache.forEach((entry, key) => { if (key.startsWith(symbol + '|')) rescale(entry.data, price); });
}

/** Fold the latest tick into the newest candle, or open a new one. */
function updateLiveCandle(symbol) {
  const price = market[symbol].price;
  Object.entries(TIMEFRAMES).forEach(([tf, step]) => {
    const entry = candleCache.get(keyOf(symbol, tf));
    if (!entry) return;
    const last = entry.data[entry.data.length - 1];
    if (Date.now() >= last.t + step) {
      const t = last.t + Math.floor((Date.now() - last.t) / step) * step;
      entry.data.push({ t, o: last.c, h: Math.max(last.c, price), l: Math.min(last.c, price), c: price });
      if (entry.data.length > 300) entry.data.shift();
    } else {
      last.c = price; last.h = Math.max(last.h, price); last.l = Math.min(last.l, price);
    }
  });
}

/* ---------- 6. Canvas chart ---------- */
const canvas = $('chart');
const ctx = canvas.getContext('2d');
const view = { count: 90, offset: 0, hover: null, drag: null };
let series = null, loadSeq = 0;

async function showChart() {
  const seq = ++loadSeq, { symbol, timeframe } = state;
  series = null;
  $('chartLoading').hidden = false;
  drawChart();
  const entry = await loadCandles(symbol, timeframe);
  if (seq !== loadSeq) return;        // user switched again while loading
  series = entry;
  $('chartLoading').hidden = true;
  renderChartHeader();
  drawChart();
}

function emaSeries(data, n) {
  const k = 2 / (n + 1);
  let e = data[0].c;
  return data.map(c => (e = c.c * k + e * (1 - k)));
}

function drawChart() {
  const { width: w, height: h } = canvas.getBoundingClientRect();
  if (!w || !h) return;
  const dpr = window.devicePixelRatio || 1;
  if (canvas.width !== Math.round(w * dpr) || canvas.height !== Math.round(h * dpr)) {
    canvas.width = Math.round(w * dpr); canvas.height = Math.round(h * dpr);
  }
  ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
  ctx.clearRect(0, 0, w, h);
  if (!series) { $('ohlc').textContent = ''; return; }

  const all = series.data, symbol = state.symbol;
  const count = Math.min(view.count, all.length);
  view.offset = Math.max(0, Math.min(view.offset, all.length - count));
  const end = all.length - view.offset, start = end - count;
  const data = all.slice(start, end);
  const ema = emaSeries(all, 20).slice(start, end);

  const right = 74, bottom = 22, pw = w - right, ph = h - bottom;
  let min = Math.min(...data.map(c => c.l)), max = Math.max(...data.map(c => c.h));
  const pad = (max - min) * 0.08 || max * 0.001;
  min -= pad; max += pad;
  const slot = pw / count;
  const X = i => i * slot + slot / 2;
  const Y = v => ph - (v - min) / (max - min) * ph;

  // Grid and axes
  ctx.font = '11px sans-serif';
  ctx.lineWidth = 1;
  ctx.strokeStyle = '#222938';
  ctx.fillStyle = '#8A94A6';
  ctx.textBaseline = 'middle';
  ctx.textAlign = 'left';
  for (let i = 0; i <= 5; i++) {
    const v = min + (max - min) * i / 5, y = Math.round(Y(v)) + 0.5;
    line(0, y, pw, y);
    ctx.fillText(px(symbol, v), pw + 6, Math.max(7, Math.min(ph - 7, y)));
  }
  ctx.textAlign = 'center';
  const every = Math.max(1, Math.ceil(90 / slot));
  for (let i = Math.floor(every / 2); i < count; i += every) {
    line(Math.round(X(i)) + 0.5, 0, Math.round(X(i)) + 0.5, ph);
    ctx.fillText(timeLabel(data[i].t), X(i), ph + 12);
  }

  // Price series
  if (state.chartType === 'candle') {
    const bw = Math.max(1, slot * 0.65);
    data.forEach((c, i) => {
      ctx.strokeStyle = ctx.fillStyle = c.c >= c.o ? '#10B981' : '#EF4444';
      line(X(i), Y(c.h), X(i), Y(c.l));
      ctx.fillRect(X(i) - bw / 2, Y(Math.max(c.o, c.c)), bw, Math.max(1, Math.abs(Y(c.o) - Y(c.c))));
    });
  } else {
    path(data.map(c => c.c), X, Y);
    ctx.strokeStyle = '#10B981'; ctx.lineWidth = 2; ctx.stroke();
    ctx.lineTo(X(count - 1), ph); ctx.lineTo(X(0), ph); ctx.closePath();
    const g = ctx.createLinearGradient(0, 0, 0, ph);
    g.addColorStop(0, 'rgba(16,185,129,.25)'); g.addColorStop(1, 'rgba(16,185,129,0)');
    ctx.fillStyle = g; ctx.fill();
  }
  path(ema, X, Y);
  ctx.strokeStyle = '#3B82F6'; ctx.lineWidth = 1.3; ctx.stroke();
  ctx.lineWidth = 1;

  // Horizontal markers: positions, alerts, current price
  const marker = (value, color, label, dashed = true) => {
    if (value < min || value > max) return;
    const y = Y(value);
    ctx.setLineDash(dashed ? [4, 4] : []);
    ctx.strokeStyle = color; line(0, y, pw, y); ctx.setLineDash([]);
    ctx.textAlign = 'left';
    if (label) { ctx.fillStyle = color; ctx.fillText(label, 4, y - 7); }
    ctx.fillStyle = color; ctx.fillRect(pw, y - 8, right, 16);
    ctx.fillStyle = '#0B0E14'; ctx.fillText(px(symbol, value), pw + 6, y);
  };
  state.positions.filter(p => p.symbol === symbol).forEach(p => {
    marker(p.entry, '#8AB4FF', `${p.side.toUpperCase()} ${p.size} @ entry`);
    if (p.sl) marker(p.sl, '#EF4444', 'SL');
    if (p.tp) marker(p.tp, '#10B981', 'TP');
  });
  state.alerts.filter(a => a.symbol === symbol && !a.hitAt).forEach(a => marker(a.price, '#F5B942', 'Alert'));
  const last = all[all.length - 1];
  marker(market[symbol].price, last.c >= last.o ? '#10B981' : '#EF4444', '');

  // Crosshair + OHLC readout
  let shown = data[data.length - 1];
  if (view.hover && view.hover.x < pw && view.hover.y < ph) {
    const i = Math.min(count - 1, Math.floor(view.hover.x / slot));
    shown = data[i];
    ctx.setLineDash([3, 3]); ctx.strokeStyle = '#8A94A6';
    line(X(i), 0, X(i), ph); line(0, view.hover.y, pw, view.hover.y); ctx.setLineDash([]);
    ctx.fillStyle = '#F5F7FA'; ctx.fillRect(pw, view.hover.y - 8, right, 16);
    ctx.fillStyle = '#0B0E14'; ctx.textAlign = 'left';
    ctx.fillText(px(symbol, max - view.hover.y / ph * (max - min)), pw + 6, view.hover.y);
  }
  $('ohlc').innerHTML = `<span>${new Date(shown.t).toLocaleString('en-GB', { day: '2-digit', month: 'short', hour: '2-digit', minute: '2-digit' })}</span>` +
    ['o', 'h', 'l', 'c'].map(k => `<span>${k.toUpperCase()} <b class="${tone(shown.c - shown.o)}">${px(symbol, shown[k])}</b></span>`).join('');
}

function line(x1, y1, x2, y2) { ctx.beginPath(); ctx.moveTo(x1, y1); ctx.lineTo(x2, y2); ctx.stroke(); }
function path(values, X, Y) {
  ctx.beginPath();
  values.forEach((v, i) => (i ? ctx.lineTo(X(i), Y(v)) : ctx.moveTo(X(i), Y(v))));
}
function timeLabel(t) {
  const d = new Date(t), tf = state.timeframe;
  if (tf === '1H') return d.toLocaleString('en-GB', { day: '2-digit', hour: '2-digit', minute: '2-digit' });
  if (tf === '1W') return d.toLocaleDateString('en-GB', { month: 'short', year: 'numeric' });
  return d.toLocaleDateString('en-GB', { day: '2-digit', month: 'short' });
}

function bindChartEvents() {
  const pos = e => { const r = canvas.getBoundingClientRect(); return { x: e.clientX - r.left, y: e.clientY - r.top }; };
  canvas.addEventListener('pointerdown', e => {
    view.drag = { x: e.clientX, offset: view.offset };
    canvas.setPointerCapture(e.pointerId);
  });
  canvas.addEventListener('pointermove', e => {
    view.hover = pos(e);
    if (view.drag) {
      const slot = (canvas.clientWidth - 74) / view.count;
      view.offset = Math.max(0, view.drag.offset + Math.round((e.clientX - view.drag.x) / slot));
    }
    drawChart();
  });
  const release = () => { view.drag = null; };
  canvas.addEventListener('pointerup', release);
  canvas.addEventListener('pointercancel', release);
  canvas.addEventListener('pointerleave', () => { view.hover = null; drawChart(); });
  canvas.addEventListener('wheel', e => {
    e.preventDefault();
    view.count = Math.max(25, Math.min(200, view.count + (e.deltaY > 0 ? 8 : -8)));
    drawChart();
  }, { passive: false });
  canvas.addEventListener('dblclick', () => { view.count = 90; view.offset = 0; drawChart(); });
  new ResizeObserver(() => drawChart()).observe(canvas);
}

/* ---------- 7. Ticker, watchlist, chart header ---------- */
function buildTicker() {
  const item = s => `<button class="tick" data-symbol="${s}"><b>${s}</b><span data-px="${s}"></span><span data-chg="${s}"></span></button>`;
  // Duplicated once so the CSS marquee loops seamlessly
  $('ticker').innerHTML = SYMBOLS.map(item).join('') + SYMBOLS.map(item).join('');
}

function pairRow(s) {
  const on = state.watchlist.includes(s);
  return `<li class="pair ${s === state.symbol ? 'active' : ''}" data-symbol="${s}" tabindex="0">
    <button class="star ${on ? 'on' : ''}" data-star="${s}" aria-label="Watch ${s}">${on ? '★' : '☆'}</button>
    <b>${s}</b>
    <span class="px"><span data-px="${s}"></span><small data-chg="${s}"></small></span>
  </li>`;
}

function renderLists() {
  $('watchlist').innerHTML = state.watchlist.map(pairRow).join('') || '<li class="empty">Star a pair to pin it here.</li>';
  $('markets').innerHTML = SYMBOLS.map(pairRow).join('');
  paintQuotes(false);
}

function paintQuotes(animate = true) {
  document.querySelectorAll('[data-px]').forEach(el => {
    const s = el.dataset.px, m = market[s];
    flash(el, px(s, m.price), animate ? Math.sign(m.price - m.prev) : 0);
  });
  document.querySelectorAll('[data-chg]').forEach(el => {
    const c = change(el.dataset.chg);
    el.textContent = `${signed(c)}%`;
    el.className = tone(c);
  });
}

function renderChartHeader() {
  const s = state.symbol, m = market[s], c = change(s);
  const on = state.watchlist.includes(s);
  $('chartSymbol').textContent = s;
  $('chartStar').textContent = on ? '★' : '☆';
  $('chartStar').classList.toggle('on', on);
  flash($('chartPrice'), px(s, m.price), Math.sign(m.price - m.prev));
  $('chartChange').textContent = `${signed(c)}%`;
  $('chartChange').className = tone(c);
  const src = !series ? 'loading' : series.source === 'sim' ? 'simulated history'
    : `Binance ${series.source} candles${s === 'XAU/USD' || s === 'EUR/USD' ? ' (proxy)' : ''}`;
  $('chartSource').textContent = `${m.live ? 'CoinGecko quote' : 'Simulated quote'} · ${src}`;
}

function selectSymbol(symbol) {
  state.symbol = symbol;
  view.offset = 0;
  $('app').classList.remove('drawer');
  $('orderSize').value = ({ 'BTC/USDT': 0.01, 'ETH/USDT': 0.2, 'XAU/USD': 1, 'EUR/USD': 1000, 'GBP/USD': 1000, 'SOL/USDT': 5, 'BNB/USDT': 1, 'XRP/USDT': 300 })[symbol];
  $('orderSl').value = $('orderTp').value = '';
  $('orderSymbol').textContent = symbol;
  $('orderUnit').textContent = ASSETS[symbol].unit;
  $('alertSymbol').value = symbol;
  $('alertPrice').value = '';
  fillCalculator();
  save();
  syncControls();
  renderLists();
  renderChartHeader();
  updateOrderSummary();
  showChart();
}

function toggleWatch(symbol) {
  const i = state.watchlist.indexOf(symbol);
  i < 0 ? state.watchlist.push(symbol) : state.watchlist.splice(i, 1);
  save(); renderLists(); renderChartHeader();
}

function syncControls() {
  const mark = (sel, attr, value) => document.querySelectorAll(sel).forEach(b => b.classList.toggle('active', b.dataset[attr] === value));
  mark('#symbolTabs button', 'symbol', state.symbol);
  mark('#timeframes button', 'tf', state.timeframe);
  mark('#chartType button', 'type', state.chartType);
}

/* ---------- 8. Position size & R:R calculator ---------- */
let calc = null;

function fillCalculator() {
  const s = state.symbol, p = market[s].price;
  $('calcEntry').value = p.toFixed(ASSETS[s].dp);
  $('calcStop').value = (p * 0.99).toFixed(ASSETS[s].dp);
  calculate();
}

function calculate() {
  const s = state.symbol, a = ASSETS[s];
  const balance = num('calcBalance'), risk = num('calcRisk'), entry = num('calcEntry'), stop = num('calcStop');
  let error = '';
  if (!(balance > 0)) error = 'Enter a balance above zero.';
  else if (!(risk > 0 && risk <= 100)) error = 'Risk must be between 0 and 100%.';
  else if (!(entry > 0 && stop > 0)) error = 'Enter entry and stop-loss prices.';
  else if (entry === stop) error = 'Stop-loss must differ from entry.';

  calc = null;
  if (!error) {
    const distance = Math.abs(entry - stop);
    const side = stop < entry ? 'long' : 'short';
    const dir = side === 'long' ? 1 : -1;
    const loss = balance * risk / 100;
    const units = loss / distance;
    calc = { side, entry, stop, loss, units, tp2: entry + dir * 2 * distance, tp3: entry + dir * 3 * distance };
    if (calc.tp3 <= 0) error = 'Stop is too wide: the short target would be below zero.';
    if (error) calc = null;
  }
  $('calcError').hidden = !error;
  $('calcError').textContent = error;
  $('calcApply').disabled = !calc;
  const out = (id, text) => { $(id).textContent = calc ? text() : '—'; };
  out('outSide', () => calc.side === 'long' ? 'Long' : 'Short');
  out('outUnits', () => `${fmt(calc.units, calc.units < 10 ? 4 : 2)} ${a.unit}`);
  out('outLots', () => `${fmt(calc.units / a.lot, 4)} (1 lot = ${a.lot.toLocaleString('en-US')} ${a.unit})`);
  out('outValue', () => `${money(calc.units * calc.entry)} · ${fmt(calc.units * calc.entry / balance, 1)}× balance`);
  out('outLoss', () => `-${money(calc.loss)}`);
  out('outTp2', () => `${px(s, calc.tp2)} (+${money(calc.loss * 2)})`);
  out('outTp3', () => `${px(s, calc.tp3)} (+${money(calc.loss * 3)})`);
}

function applyCalculator() {
  if (!calc) return;
  const dp = ASSETS[state.symbol].dp;
  // Round size down so the order never risks more than requested
  $('orderSize').value = Math.floor(calc.units * 1e4) / 1e4;
  $('orderSl').value = calc.stop.toFixed(dp);
  $('orderTp').value = calc.tp2.toFixed(dp);
  updateOrderSummary();
  toast(`Ticket filled. Press ${calc.side === 'long' ? 'Buy / Long' : 'Sell / Short'} to place it (fills at market, not at your entry).`);
}

/* ---------- 9. Paper-trading engine ---------- */
const pnlOf = p => (market[p.symbol].price - p.entry) * p.size * (p.side === 'long' ? 1 : -1);
const openPnl = () => state.positions.reduce((sum, p) => sum + pnlOf(p), 0);
const usedMargin = () => state.positions.reduce((sum, p) => sum + p.margin, 0);
const freeMargin = () => state.balance + openPnl() - usedMargin();

function updateOrderSummary() {
  const size = num('orderSize'), lev = Number($('orderLeverage').value);
  const notional = size > 0 ? size * market[state.symbol].price : 0;
  $('orderNotional').textContent = money(notional);
  $('orderMargin').textContent = money(notional / lev);
  $('orderFree').textContent = money(freeMargin());
  $('buyBtn').disabled = $('sellBtn').disabled = !ready;
}

function openTrade(side) {
  if (!ready) return;
  const symbol = state.symbol, entry = market[symbol].price;
  const size = num('orderSize'), lev = Number($('orderLeverage').value);
  const sl = num('orderSl'), tp = num('orderTp'), dir = side === 'long' ? 1 : -1;

  if (!(size > 0) || !Number.isFinite(size)) return toast('Enter a size above zero.', 'error');
  if (sl !== null && !(sl > 0 && (entry - sl) * dir > 0))
    return toast(`Stop-loss must be ${side === 'long' ? 'below' : 'above'} the market price for a ${side}.`, 'error');
  if (tp !== null && !(tp > 0 && (tp - entry) * dir > 0))
    return toast(`Take-profit must be ${side === 'long' ? 'above' : 'below'} the market price for a ${side}.`, 'error');
  const margin = size * entry / lev;
  if (margin > freeMargin()) return toast(`Not enough free margin: need ${money(margin)}.`, 'error');

  state.positions.push({ id: uid(), symbol, side, size, entry, margin, sl, tp, openedAt: Date.now() });
  save(); renderPositions(); refreshAccount(); drawChart();
  toast(`${side === 'long' ? 'Bought' : 'Sold'} ${size} ${ASSETS[symbol].unit} @ ${px(symbol, entry)}`, 'success');
}

function closeTrade(id, reason = 'Manual') {
  const i = state.positions.findIndex(p => p.id === id);
  if (i < 0 || !ready) return;
  const [p] = state.positions.splice(i, 1);
  const pnl = pnlOf(p);
  state.balance += pnl;
  state.history.unshift({ ...p, exit: market[p.symbol].price, pnl, reason, closedAt: Date.now() });
  state.history.length = Math.min(state.history.length, 100);
  save(); renderPositions(); renderHistory(); refreshAccount(); drawChart();
  toast(`${reason}: closed ${p.symbol} ${p.side} for ${signed(pnl)} USD`, pnl >= 0 ? 'success' : 'error');
}

/** Trigger SL/TP, and close everything if equity is exhausted. */
function checkStops() {
  [...state.positions].forEach(p => {
    const price = market[p.symbol].price, dir = p.side === 'long' ? 1 : -1;
    if (p.sl && (price - p.sl) * dir <= 0) closeTrade(p.id, 'Stop-loss');
    else if (p.tp && (price - p.tp) * dir >= 0) closeTrade(p.id, 'Take-profit');
  });
  if (state.positions.length && state.balance + openPnl() <= 0)
    [...state.positions].forEach(p => closeTrade(p.id, 'Stop-out'));
}

const emptyRow = (cols, text) => `<tr><td class="empty" colspan="${cols}">${text}</td></tr>`;
const sideCell = side => `<td class="${side === 'long' ? 'up' : 'down'}">${side.toUpperCase()}</td>`;

/** Rows are rebuilt only when trades change; ticks update cells in place. */
function renderPositions() {
  $('posCount').textContent = state.positions.length;
  $('positionsBody').innerHTML = state.positions.map(p => `<tr data-id="${p.id}">
    <td><b>${p.symbol}</b></td>${sideCell(p.side)}<td>${p.size}</td><td>${px(p.symbol, p.entry)}</td>
    <td class="mark"></td><td>${p.sl ? px(p.symbol, p.sl) : '—'} / ${p.tp ? px(p.symbol, p.tp) : '—'}</td>
    <td class="pnl"></td><td><button class="small" data-close="${p.id}">Close Trade</button></td></tr>`).join('')
    || emptyRow(8, 'No open positions. Place a simulated trade from the order ticket.');
  refreshPositions();
}

function refreshPositions() {
  state.positions.forEach(p => {
    const row = document.querySelector(`#positionsBody tr[data-id="${p.id}"]`);
    if (!row) return;
    const pnl = pnlOf(p);
    row.querySelector('.mark').textContent = px(p.symbol, market[p.symbol].price);
    const cell = row.querySelector('.pnl');
    cell.textContent = `${signed(pnl)} (${signed(pnl / p.margin * 100)}%)`;
    cell.className = `pnl ${tone(pnl)}`;
  });
}

function renderHistory() {
  $('histCount').textContent = state.history.length;
  $('historyBody').innerHTML = state.history.map(t => `<tr>
    <td>${new Date(t.closedAt).toLocaleString('en-GB', { day: '2-digit', month: 'short', hour: '2-digit', minute: '2-digit' })}</td>
    <td>${t.symbol}</td>${sideCell(t.side)}<td>${t.size}</td><td>${px(t.symbol, t.entry)}</td><td>${px(t.symbol, t.exit)}</td>
    <td>${['Manual', 'Stop-loss', 'Take-profit', 'Stop-out'].includes(t.reason) ? t.reason : '—'}</td>
    <td class="${tone(t.pnl)}">${signed(t.pnl)}</td></tr>`).join('') || emptyRow(8, 'Closed trades appear here.');
}

function refreshAccount() {
  const pnl = openPnl();
  $('hdrBalance').textContent = money(state.balance);
  $('hdrEquity').textContent = money(state.balance + pnl);
  $('hdrPnl').textContent = signed(pnl);
  $('hdrPnl').className = tone(pnl);
  updateOrderSummary();
}

/* ---------- 10. Price alerts ---------- */
let audio = null;

/** Browsers only allow sound after a user gesture, so call this from a click. */
function unlockAudio() {
  const AC = window.AudioContext || window.webkitAudioContext;
  if (!AC) return;
  audio = audio || new AC();
  if (audio.state === 'suspended') audio.resume().catch(() => {});
}

function beep() {
  if (!audio || audio.state !== 'running') return;
  [0, 0.22, 0.44].forEach(delay => {
    const osc = audio.createOscillator(), gain = audio.createGain();
    const t = audio.currentTime + delay;
    osc.frequency.value = 880;
    gain.gain.setValueAtTime(0.15, t);
    gain.gain.exponentialRampToValueAtTime(0.001, t + 0.18);
    osc.connect(gain).connect(audio.destination);
    osc.start(t); osc.stop(t + 0.18);
  });
}

function addAlert(e) {
  e.preventDefault();
  unlockAudio();
  const symbol = $('alertSymbol').value, price = num('alertPrice'), now = market[symbol].price;
  if (!ready) return toast('Still connecting, try again in a moment.');
  if (!(price > 0) || price === now) return toast('Enter a target different from the current price.', 'error');
  state.alerts.push({ id: uid(), symbol, price, dir: price > now ? 'above' : 'below', hitAt: null });
  if ('Notification' in window && Notification.permission === 'default') {
    try { Notification.requestPermission()?.catch(() => {}); } catch { /* unsupported context */ }
  }
  $('alertPrice').value = '';
  save(); renderAlerts(); drawChart();
  toast(`Alert set: ${symbol} ${price > now ? 'above' : 'below'} ${px(symbol, price)}`, 'success');
}

function checkAlerts() {
  let fired = false;
  state.alerts.forEach(a => {
    if (a.hitAt) return;
    const price = market[a.symbol].price;
    if (a.dir === 'above' ? price < a.price : price > a.price) return;
    a.hitAt = Date.now();
    fired = true;
    const msg = `${a.symbol} crossed ${a.dir} ${px(a.symbol, a.price)} (now ${px(a.symbol, price)})`;
    toast(`🔔 ${msg}`, 'alert');
    beep();
    if ('Notification' in window && Notification.permission === 'granted') {
      try { new Notification('Price alert', { body: msg }); } catch { /* e.g. Android Chrome */ }
    }
  });
  if (fired) { save(); renderAlerts(); }
}

function renderAlerts() {
  $('alertCount').textContent = state.alerts.filter(a => !a.hitAt).length;
  $('alertList').innerHTML = state.alerts.map(a => `<li class="${a.hitAt ? 'done' : ''}">
    <span><b>${a.symbol}</b> ${a.dir} ${px(a.symbol, a.price)} ${a.hitAt ? '· ✓ triggered' : ''}</span>
    <button class="small" data-remove="${a.id}">Remove</button></li>`).join('')
    || '<li class="muted">No alerts yet.</li>';
}

/* ---------- 11. Events & init ---------- */
function refreshPrices() {
  paintQuotes();
  renderChartHeader();
  refreshPositions();
  refreshAccount();
  drawChart();
}

function bindEvents() {
  // One delegated listener covers ticker, lists, tabs and table buttons
  document.addEventListener('click', e => {
    const hit = sel => e.target.closest(sel);
    let el;
    if ((el = hit('[data-star]'))) toggleWatch(el.dataset.star);
    else if ((el = hit('[data-symbol]'))) selectSymbol(el.dataset.symbol);
    else if ((el = hit('[data-tf]'))) { state.timeframe = el.dataset.tf; view.offset = 0; save(); syncControls(); showChart(); }
    else if ((el = hit('[data-type]'))) { state.chartType = el.dataset.type; save(); syncControls(); drawChart(); }
    else if ((el = hit('[data-close]'))) closeTrade(Number(el.dataset.close));
    else if ((el = hit('[data-remove]'))) {
      state.alerts = state.alerts.filter(a => a.id !== Number(el.dataset.remove));
      save(); renderAlerts(); drawChart();
    } else if ((el = hit('[data-tab]'))) {
      document.querySelectorAll('[data-tab]').forEach(b => b.classList.toggle('active', b === el));
      document.querySelectorAll('[data-panel]').forEach(p => { p.hidden = p.dataset.panel !== el.dataset.tab; });
    } else if (!hit('.sidebar, #sidebarToggle')) $('app').classList.remove('drawer');
  });
  document.addEventListener('keydown', e => {
    if (e.key === 'Escape') $('app').classList.remove('drawer');
    if (e.key === 'Enter' && e.target.matches('li.pair')) selectSymbol(e.target.dataset.symbol);
  });
  document.addEventListener('pointerdown', unlockAudio, { once: true });

  $('sidebarToggle').addEventListener('click', () => {
    if (matchMedia('(max-width: 760px)').matches) return $('app').classList.toggle('drawer');
    state.collapsed = $('app').classList.toggle('collapsed');
    save();
  });
  $('chartStar').addEventListener('click', () => toggleWatch(state.symbol));
  $('buyBtn').addEventListener('click', () => openTrade('long'));
  $('sellBtn').addEventListener('click', () => openTrade('short'));
  $('orderForm').addEventListener('input', updateOrderSummary);
  $('orderForm').addEventListener('submit', e => e.preventDefault());
  $('calcForm').addEventListener('input', calculate);
  $('calcForm').addEventListener('submit', e => e.preventDefault());
  $('calcFill').addEventListener('click', fillCalculator);
  $('calcApply').addEventListener('click', applyCalculator);
  $('alertForm').addEventListener('submit', addAlert);
  $('resetBtn').addEventListener('click', () => {
    if (!confirm('Reset balance to $10,000 and delete all positions, history and alerts?')) return;
    Object.assign(state, { balance: START_BALANCE, positions: [], history: [], alerts: [] });
    save(); renderPositions(); renderHistory(); renderAlerts(); refreshAccount(); drawChart();
  });
  // Keep multiple open tabs from overwriting each other's account
  window.addEventListener('storage', e => {
    if (e.key !== STORE_KEY) return;
    const fresh = loadState();
    const { balance, positions, history, alerts, watchlist } = fresh;
    const changed = JSON.stringify([balance, positions, history, alerts, watchlist]) !==
      JSON.stringify([state.balance, state.positions, state.history, state.alerts, state.watchlist]);
    if (!changed) return;
    Object.assign(state, { balance, positions, history, alerts, watchlist });
    renderLists(); renderPositions(); renderHistory(); renderAlerts(); refreshAccount();
  });
}

async function init() {
  $('symbolTabs').innerHTML = CHART_TABS.map(s => `<button data-symbol="${s}">${s}</button>`).join('');
  $('alertSymbol').innerHTML = SYMBOLS.map(s => `<option>${s}</option>`).join('');
  $('app').classList.toggle('collapsed', state.collapsed);
  buildTicker();
  renderPositions(); renderHistory(); renderAlerts();
  bindEvents();
  bindChartEvents();
  selectSymbol(state.symbol);
  refreshAccount();

  await pollCoinGecko();     // never rejects; on failure we stay on the simulator
  ready = true;
  fillCalculator();
  refreshPrices();
  setInterval(tick, TICK_MS);
}

init();
})();
