# Run Instructions — TradingView × Claude Daily Workflow
**User:** Subhojit | **Market:** US Stock Market | **Watchlist:** USA1 (10 stocks)
**Updated:** May 4, 2026

---

## ⚠️ Before You Start Every Session

1. Double-click **TradingView-CDP** shortcut on your Desktop to open Chrome with TradingView
2. Log in to TradingView if prompted (only needed first time — session is remembered)
3. Open **Claude Desktop**
4. Start typing the prompts below

---

## SESSION 1 — First Day (or any day with no saved session)

Type these prompts **one at a time**, in this exact order:

| Step | Type This | What Happens |
|------|-----------|-------------|
| 1 | `tv_health_check` | Confirms TradingView connection is live before anything else |
| 2 | `morning` | Runs SPX bias + full quote scan (all 10 stocks) + scores NVDA & AMD. Then STOPS and waits |
| 3 | `continue` | Scores next 2 stocks (AAPL & MSFT). Then STOPS and waits |
| 4 | `continue` | Scores next 2 stocks (AMZN & AVGO). Then STOPS and waits |
| 5 | `continue` | Scores next 2 stocks (GOOGL & MU). Then STOPS and waits |
| 6 | `continue` | Scores final 2 stocks (NBIS & OXY). Session complete |
| 7 | `save session` | Saves everything to disk — SPX bias, quote scan, all 10 scores, top setups, risk notes |
| 8 | `Format today's complete session output as a PDF morning brief report` | Generates downloadable PDF report |

> ⚠️ Claude stops after every pair of stocks and waits for you to type `continue`. This is by design — it prevents timeouts. You must type `continue` 4 times to score all 10 stocks.

> ⚠️ Always run `save session` BEFORE requesting the PDF. Claude loads the saved session data to build the PDF — if nothing is saved, the PDF will be incomplete.

---

## SESSION 2 ONWARDS — Every Day After the First

Type these prompts **one at a time**, in this exact order:

| Step | Type This | What Happens |
|------|-----------|-------------|
| 1 | `tv_health_check` | Confirms TradingView connection is live |
| 2 | `load session` | Shows a **text summary** of yesterday's scores, grades and top setups — for your reference only. Does NOT re-run anything automatically |
| 3 | `morning` | Starts a **fresh live session** — new SPX bias, new quote scan, new scores for NVDA & AMD |
| 4 | `continue` | Scores next 2 stocks (AAPL & MSFT) |
| 5 | `continue` | Scores next 2 stocks (AMZN & AVGO) |
| 6 | `continue` | Scores next 2 stocks (GOOGL & MU) |
| 7 | `continue` | Scores final 2 stocks (NBIS & OXY) |
| 8 | `save session` | Saves today's complete session to disk |
| 9 | `Format today's complete session output as a PDF morning brief report` | Generates today's PDF report |

> ✅ `load session` is optional — use it if you want a quick reminder of yesterday's top setups before starting. It is a read-only recap, not a replay.

> ✅ You always type the same prompts every day. `load session` does not give you a list of prompts to run — you already know the sequence. It gives you yesterday's *data*.

---

## Quick Reference Card

```
EVERY DAY — type these in order:

tv_health_check
load session          (optional — skip on first day)
morning
continue
continue
continue
continue
save session
Format today's complete session output as a PDF morning brief report
```

---

## NOTES — What Each Command Does + MCP Tools Run in Background

---

### `tv_health_check`
**What it does:** Verifies that Claude can communicate with TradingView via Chrome CDP before the session begins. If this fails, no other commands will work.

**MCP tools called:**
| Tool | Purpose |
|------|---------|
| `tv_health_check` | Pings the TradingView CDP connection and returns chart state: symbol, timeframe, chart type, API availability |

---

### `load session`
**What it does:** Retrieves the most recently saved session file from disk and displays it as a plain text summary. Shows yesterday's SPX bias, quote scan, all scores, grades, and top setups. **Does not run any live tools. Does not re-run any prompts. Read-only.**

**MCP tools called:**
| Tool | Purpose |
|------|---------|
| `session_get` | Reads the saved JSON file from `C:\Users\subho\.tradingview-mcp\sessions\YYYY-MM-DD.json` and returns the stored brief text |

---

### `morning`
**What it does:** Runs three steps automatically — (1) checks SPX bias against 50 EMA, RSI and MACD, (2) pulls live quotes for all 10 USA1 stocks showing price and % change, (3) scores NVDA and AMD using the full 12-point system. Then stops and waits for `continue`.

**MCP tools called:**
| Tool | Purpose |
|------|---------|
| `chart_set_symbol` | Switches chart to SPX |
| `data_get_study_values` | Reads EMA 75, SMA 20, SMA 50, RSI, MACD, Volume for SPX |
| `quote_get` | Gets live SPX price (open, high, low, close) |
| `watchlist_get` | Pulls all USA1 symbols with last price and % change for quote scan |
| `chart_set_symbol` | Switches chart to NVDA |
| `data_get_study_values` | Reads all indicators for NVDA (EMA, SMA 20, SMA 50, RSI, MACD, Volume) |
| `quote_get` | Gets live NVDA price and OHLC data |
| `chart_set_symbol` | Switches chart to AMD |
| `data_get_study_values` | Reads all indicators for AMD |
| `quote_get` | Gets live AMD price and OHLC data |

---

### `continue` (×4)
**What it does:** Each time you type `continue`, Claude scores the next 2 unscored stocks using the full 12-point system, then stops and waits again. You type `continue` 4 times to score all remaining 8 stocks (after NVDA and AMD are scored in `morning`).

| continue # | Stocks Scored |
|-----------|--------------|
| 1st | AAPL & MSFT |
| 2nd | AMZN & AVGO |
| 3rd | GOOGL & MU |
| 4th | NBIS & OXY |

**MCP tools called per `continue` (×2 per stock, so ×4 total per continue):**
| Tool | Purpose |
|------|---------|
| `chart_set_symbol` | Switches chart to the stock being scored |
| `data_get_study_values` | Reads EMA 75, SMA 20, SMA 50, RSI, MACD, Volume for that stock |
| `quote_get` | Gets live price and OHLC for that stock |

---

### `save session`
**What it does:** Compiles the complete session output — SPX bias readings, full quote scan (all 10 stocks with price and % change), all 10 stock scores with grades, top setups with entry alert levels, and risk notes — and saves it as a JSON file on disk. This file is what the PDF report reads from.

**MCP tools called:**
| Tool | Purpose |
|------|---------|
| `session_save` | Writes the compiled brief text to `C:\Users\subho\.tradingview-mcp\sessions\YYYY-MM-DD.json` |

---

### `Format today's complete session output as a PDF morning brief report`
**What it does:** Calls `load session` to retrieve the saved session data, then generates a professionally formatted dark-themed PDF report containing all 7 sections: SPX bias, quote scan, full scoreboard, scoring detail for top stocks, top setups with entry levels, risk rules, and market caution flags. Produces a downloadable PDF file.

**MCP tools called:**
| Tool | Purpose |
|------|---------|
| `session_get` | Retrieves today's saved session data from disk to build the PDF from accurate data |

> ⚠️ `save session` must be run before this command. If no session is saved, the PDF will be built from incomplete data.

---

### Other Commands (not part of daily sequence but available)

| Command | What it does | MCP Tools |
|---------|-------------|-----------|
| `score NVDA` | Scores a single stock using all 12 criteria | `chart_set_symbol`, `data_get_study_values`, `quote_get` |
| `snapshot NVDA` | Takes a screenshot and analyses the current chart | `chart_set_symbol`, `capture_screenshot`, `data_get_study_values`, `quote_get` |
| `quote scan` | Pulls live prices for all 10 USA1 stocks | `watchlist_get` |
| `spx` | Checks SPX vs 50 EMA only for quick bias | `chart_set_symbol`, `data_get_study_values`, `quote_get` |
| `dashboard` | Quote scan grouped by sector, top 5 gainers/losers | `watchlist_get`, `quote_get` (per stock) |
| `eod` | End of day summary and flags setups for tomorrow | `watchlist_get`, `data_get_study_values` (per stock) |
| `rr X Y Z` | Calculates Risk:Reward for entry/stop/target | No MCP tools — pure calculation |
| `size P X Y` | Calculates position size using 1% risk rule | No MCP tools — pure calculation |

---

## Common Mistakes to Avoid

| Mistake | What to do instead |
|---------|-------------------|
| Typing `morning` and expecting all 10 stocks scored at once | Type `continue` 4 times after `morning` |
| Requesting PDF before `save session` | Always `save session` first, then request PDF |
| Thinking `load session` re-runs yesterday's prompts | It shows a text recap only — you always type the prompts fresh |
| Skipping `tv_health_check` | Always run it first — if connection is broken nothing else works |
| Typing `session save` | Correct command is `save session` |

---

*Generated: May 4, 2026 | TradingView × Claude Setup | For personal use only*
