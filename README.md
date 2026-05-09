# AutoSwingTrader 📈

Automated NSE swing trading system — Chartink dual-scanner intersection with rule-based exits.

## Strategy rules

| Rule | Value |
|------|-------|
| Signal | Stock must appear in **both** Chartink scanners |
| Target | Exit at **+5%** above entry price |
| Stop loss | Exit at **−2%** below entry price |
| Time exit | Exit after **10 calendar days** at current price |

**Scanners used**
1. [Top Scanner Combo](https://chartink.com/screener/top-scanner-combo)
2. [Monthly RSI Above 50](https://chartink.com/screener/copy-monthly-rsi-above-50-3672)

---

## Project structure

```
autoswingtrader/
├── backend/
│   └── app/
│       ├── main.py           # FastAPI entry point
│       ├── config.py         # Settings from .env
│       ├── database.py       # SQLAlchemy engine + session
│       ├── models.py         # Trade + ScanLog ORM models
│       ├── schemas.py        # Pydantic request/response schemas
│       ├── chartink.py       # Chartink scraper (requests + Selenium fallback)
│       ├── broker.py         # PaperBroker + KiteBroker (Zerodha)
│       ├── trade_manager.py  # Open/close/exit-rule logic
│       ├── scheduler.py      # APScheduler daily job (09:20 IST)
│       └── routes/
│           ├── trades.py     # /trades  — CRUD + price updates
│           ├── scanner.py    # /scanner — scan + run-and-trade
│           └── dashboard.py  # /dashboard — summary stats
├── frontend.py               # Streamlit dashboard
├── kite_login.py             # Zerodha access token helper
├── requirements.txt
├── .env.example
└── README.md
```

---

## Quick start

### 1. Clone and install

```bash
git clone https://github.com/Shiv1204/autoswingtrader
cd autoswingtrader
pip install -r requirements.txt
```

### 2. Configure

```bash
cp .env.example .env
# Edit .env — defaults work for paper trading, no changes needed
```

### 3. Start the backend

```bash
uvicorn backend.app.main:app --reload --port 8000
```

Visit **http://localhost:8000/docs** for the interactive API explorer.

### 4. Start the frontend

```bash
streamlit run frontend.py
```

Open **http://localhost:8501** in your browser.

---

## Usage

### Paper trading (default — no broker account needed)

1. Open the Streamlit dashboard
2. Go to **Scanner** tab → click **Scan + open trades**
3. The system fetches both Chartink scanners, finds common stocks, and opens paper trades
4. Go to **Active trades** tab to track positions
5. Click **Refresh prices** to fetch live LTP from NSE and auto-apply exit rules
6. The **daily job** runs automatically at 09:20 IST on weekdays

### Live trading (Zerodha Kite)

1. Set `PAPER_TRADE=false` in `.env`
2. Add `KITE_API_KEY` and `KITE_API_SECRET` to `.env`
3. Each morning before market open, run:
   ```bash
   python kite_login.py
   ```
   This generates a fresh access token and saves it to `.env`
4. Start the backend — all orders will be placed as real CNC orders on NSE

---

## API reference

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET`  | `/` | Health check |
| `GET`  | `/docs` | Interactive API docs |
| `POST` | `/scanner/run` | Fetch both scanners (no trades) |
| `POST` | `/scanner/run-and-trade` | Scan + open trades for new signals |
| `POST` | `/scanner/trigger-now` | Run full daily job immediately |
| `GET`  | `/scanner/logs` | Last 30 scan run records |
| `GET`  | `/trades` | All trades (optional `?status=ACTIVE`) |
| `GET`  | `/trades/active` | Active positions only |
| `POST` | `/trades` | Manually open a trade |
| `PUT`  | `/trades/{id}/price` | Update price + trigger exit rules |
| `DELETE` | `/trades/{id}` | Force-close at current price |
| `POST` | `/trades/check-exits` | Refresh all LTPs + apply exit rules |
| `GET`  | `/dashboard/summary` | Aggregate stats (win rate, avg P&L …) |
| `GET`  | `/dashboard/history` | All closed trades for charting |

---

## Chartink scraping notes

The scraper works in two modes:

1. **requests + BeautifulSoup** (primary) — extracts CSRF token and `scan_clause` from the page, then POSTs to `/screener/process`
2. **Selenium headless Chrome** (automatic fallback) — used when Cloudflare blocks the plain HTTP approach

If scraping fails consistently, wait a few minutes (rate limiting) or check that the screener URLs are still public.

---

## Exit rule logic

Every call to `PUT /trades/{id}/price` or `POST /trades/check-exits` runs:

```
if current_price >= entry × 1.05  →  close at TARGET  (₹ = target_price)
if current_price <= entry × 0.98  →  close at SL       (₹ = sl_price)
if days_held     >= 10            →  close at TIME      (₹ = current_price)
```

Rules are checked **in that order**. The first condition that fires wins.

---

## Disclaimer

This software is for educational and research purposes only.  
Always test thoroughly in paper mode before enabling live trading.  
Past scanner performance does not guarantee future results.
"# autobot_trader" 
