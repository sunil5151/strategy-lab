# `strategy-lab` — Pure NSE Intraday Strategy Vault (Zero Infrastructure)

> **Only strategies and real NSE cost math. Zero servers, zero AWS, zero OpenAlgo, zero clutter.**

## Goal

Instead of building and maintaining a live paper-trading server (EC2, WebSockets, broker tokens, UI, S3 archiving), this repo stores **only the strategy logic** (`strategies/`) and the **real NSE `MIS` cost model** (`cost_model.py`).

All live data, backtesting, forward paper trading, P&L tracking, and journaling are **outsourced to third-party platforms**.

---

## What's Inside (`8` Files, `~132 KB`)

| File | Purpose |
|---|---|
| `strategies/orb_breakout.py` | Opening Range Breakout (ORB) intraday strategy |
| `strategies/pdh_breakout.py` | Previous Day High (PDH) Breakout strategy (v1) |
| `strategies/pdh_breakout_v1.002.py` | Previous Day High (PDH) Breakout strategy (v1.002) |
| `strategies/vwap_fade.py` | VWAP Mean-Reversion Fade strategy |
| `cost_model.py` | Real NSE `MIS` brokerage, STT, GST, stamp duty & charges model |
| `LICENSE-openalgo-execution-skills` | MIT License for `cost_model.py` (© Rajandran R / Marketcalls) |

---

## Third-Party Testing Workflow (No Infrastructure Needed)

| Need | Recommended Platform | Typical Monthly Cost (INR) |
|---|---|---|
| **Manual live paper trading & journaling** | **FrontPage** *(TradeLab)* | `₹0` basic / promo packs (~`₹149`) |
| **Automated backtest + forward paper test** | **AlgoTest** | `~₹50/mo` per forward-tested strategy *(Starter: `₹499` = 500 credits, no expiry)* |
| **Visual chart backtesting (Pine Script)** | **TradingView** | `₹0` Basic / `₹1,295` Essential (`₹995`/mo yearly) |
| **Fast intraday stock scanner** | **Chartink** | `₹0` (5m delay) / `₹780`/mo real-time |

### How To Use This Repo
1. Pick a strategy from `strategies/` (e.g. `pdh_breakout_v1.002.py`).
2. Translate or configure its exact entry, stop-loss, and target rules in your chosen testing platform (**AlgoTest**, **TradingView**, or **FrontPage**).
3. Subtract realistic Indian intraday charges using `cost_model.py` before trusting any backtest P&L.
4. Keep refining only the **strategy rules** — never rebuild the plumbing.

---

## Note
- Original full engine (`intraday-engine`) is safely archived in a local backup outside this repo.
- No API keys, `.env`, or external runtime services are required to store or inspect this repository.
