# TradingView × Claude — Complete Setup Reference
**Date:** April 29, 2026  
**User:** Subhojit  
**Market:** US Stock Market

---

## Shortcuts

Type these exact words to trigger a workflow. Claude must follow the definition exactly and never deviate.

| Command | What it does |
|---------|-------------|
| `morning` | Step 1: check SPX bias. Step 2: run quote scan on USA1 — show ALL 10 stocks with price and % change. Step 3: score NVDA and AMD only. Then STOP and wait for "continue" |
| `continue` | Score the next 2 stocks in USA1 that have not been scored yet in this session. Then STOP and wait again |
| `score X` | Score a single stock X using all 12 criteria. Give grade A+/A/B+/Watch and entry recommendation |
| `score all` | Score all 10 USA1 stocks — do 2 at a time, stop after each pair and wait for "continue" |
| `snapshot X` | Switch chart to X, take screenshot, read trend + RSI + MACD + key levels + bias |
| `dashboard` | Quote scan USA1, group by sector, show top 5 gainers and top 5 losers |
| `quote scan` | Pull live quotes for all USA1 stocks, show price and % change |
| `spx` | Check SPX vs 50 EMA only — give market bias bullish/bearish/neutral |
| `eod` | End of day summary for USA1. Flag any setups for tomorrow's open |
| `save session` | Call session_save tool — save today's complete session to disk. Must include: SPX bias readings, full quote scan (all 10 stocks with price and % change), all 10 scores with grades, top setups with entry levels, and risk notes — so the PDF report always has complete data |
| `load session` | Call session_get tool — retrieve yesterday's saved session and display as a text summary of scores, grades and top setups. Does NOT re-run any prompts or tools — read-only recap only |
| `rr X Y Z` | Calculate R:R — entry $X, stop $Y, target $Z. Flag if it meets minimum R:R rules |
| `size P X Y` | Position size — portfolio $P, entry $X, stop $Y. Use 1% risk rule. Show number of shares |
| `tv_health_check` | Confirm CDP connection to TradingView is working before starting any session |

**Rules Claude must follow for ALL shortcuts:**
- Never score more than 2 stocks per response
- Always stop and wait for "continue" before scoring the next pair
- Never attempt to run the full morning brief as a single response — always break into steps
- If a tool call fails or times out on any stock, report the error for that stock and immediately move on to the next one — do not stop the whole session
- Never chain more than 5 tool calls in a single response
- When generating a PDF report, always call `load session` first to retrieve the saved data before building the PDF — never reconstruct session data from memory

---

## 1. What Was Set Up

| Component | Details |
|---|---|
| TradingView MCP Server | `tradingview-mcp-jackson` by LewisWJackson |
| Claude Desktop | Direct `.exe` installer from claude.ai/download (NOT Windows Store) |
| Node.js | `C:\Program Files\nodejs\node.exe` |
| MCP Repo Location | `C:\Users\subho\tradingview-mcp-jackson` |
| rules.json | `C:\Users\subho\tradingview-mcp-jackson\rules.json` |
| Chrome CDP Shortcut | `C:\Users\subho\Desktop\TradingView-CDP.lnk` |
| Claude Desktop Config | `%APPDATA%\Claude\claude_desktop_config.json` |

---

## 2. File Paths — Quick Reference

```
MCP Server:        C:\Users\subho\tradingview-mcp-jackson\src\server.js
rules.json:        C:\Users\subho\tradingview-mcp-jackson\rules.json
Claude Config:     C:\Users\subho\AppData\Roaming\Claude\claude_desktop_config.json
Morning Briefs:    C:\Users\subho\morning-brief-YYYY-MM-DD.txt
Trading Prompts:   C:\Users\subho\trading-prompts\PROMPTS.md (optional)
Sessions:          C:\Users\subho\.tradingview-mcp\sessions\YYYY-MM-DD.json
```

---

## 3. Claude Desktop MCP Config

Location: `%APPDATA%\Claude\claude_desktop_config.json`

```json
{
  "mcpServers": {
    "tradingview": {
      "command": "C:\\Program Files\\nodejs\\node.exe",
      "args": ["C:\\Users\\subho\\tradingview-mcp-jackson\\src\\server.js"]
    }
  }
}
```

---

## 4. TradingView CDP Chrome Shortcut

Target for desktop shortcut:
```
"C:\Program Files\Google\Chrome\Application\chrome.exe" --remote-debugging-port=9222 --user-data-dir="C:\Users\subho\chrome-cdp-profile" https://www.tradingview.com
```

> **Important:** Always launch this shortcut BEFORE opening Claude Desktop

---

## 5. Daily Workflow — 3 Steps

```
1. Double-click TradingView-CDP shortcut on Desktop
2. Log into TradingView (only needed first time — session is remembered)
3. Open Claude Desktop → start talking
```

**SESSION 1 — First day only (no saved session exists):**
```
tv_health_check     ← confirm connection first
morning             ← SPX bias + quote scan (all 10 stocks) + score NVDA & AMD
continue            ← score AAPL & MSFT
continue            ← score AMZN & AVGO
continue            ← score GOOGL & MU
continue            ← score NBIS & OXY
save session        ← save everything to disk before closing
Format today's complete session output as a PDF morning brief report
```

**SESSION 2 ONWARDS — Every day after the first:**
```
tv_health_check     ← confirm connection first
load session        ← optional: text recap of yesterday's scores and top setups only
morning             ← fresh SPX bias + quote scan (all 10 stocks) + score NVDA & AMD
continue            ← score AAPL & MSFT
continue            ← score AMZN & AVGO
continue            ← score GOOGL & MU
continue            ← score NBIS & OXY
save session        ← save today's session to disk
Format today's complete session output as a PDF morning brief report
```

> ⚠️ `load session` shows a **text recap only** — it does NOT re-run any prompts or tools. You always type the full sequence fresh every day. The recap just reminds you what yesterday's top setups were before you start.

> ⚠️ Always run `save session` BEFORE requesting the PDF. Claude calls `load session` automatically when building the PDF to ensure all data is complete and accurate.

---

## 6. Key Commands in Claude Desktop Chat

### Health Check
```
tv_health_check
```
Run this first every session to confirm CDP connection is working.

### Morning Brief (chunked — use these in order)
```
morning
```
Runs SPX bias check + full quote scan (all 10 USA1 stocks with price and % change) + scores first 2 stocks (NVDA and AMD). Then type `continue` to score next 2, and so on.

### Watchlist Sync
```
Pull my USA1 watchlist from TradingView and update rules.json
```
Run this whenever you add/remove stocks from your USA1 watchlist.

### Dashboard (Gainers/Losers + Sectors)
```
dashboard
```
Or the full version:
```
Look at my USA1 watchlist in TradingView. For each stock get the live 
quote (price and % change today) and the sector it belongs to. Then show me:
- Stocks grouped by sector
- Top 5 gainers and top 5 losers today by % change
```

### Snapshot (Current Chart Analysis)
```
snapshot NVDA
```
Or the full version:
```
Take a screenshot of my current chart and tell me the trend, key levels, 
RSI reading, MACD reading and your bias
```

### Score One Stock
```
score NVDA
```

### Score All Watchlist Stocks (chunked)
```
score all
```
Then type `continue` after each pair until all 10 are done.

### Sector Analysis
```
Group all stocks in my USA1 watchlist by sector and show which sectors 
are strongest and weakest today based on average % change
```

### End of Day
```
eod
```

### Save and Load Session
```
save session
load session
```

> ⚠️ `load session` is a read-only text recap of the previous session. It does not re-run any prompts or tools. You always type the morning sequence fresh every day.

### Generate PDF Morning Brief Report
```
Format today's complete session output as a PDF morning brief report
```
> ⚠️ Always run `save session` before typing this. Claude will automatically call `load session` to retrieve the saved data before building the PDF. If `save session` has not been run first, the PDF will be incomplete.

---

## 7. PowerShell Commands — Quick Reference

### Verify MCP server starts correctly
```powershell
node "C:\Users\subho\tradingview-mcp-jackson\src\server.js"
```
Expected output: Warning message about unofficial tool — this is normal ✅

### Run morning brief from terminal (no timeout — better for large watchlists)
```powershell
cd C:\Users\subho\tradingview-mcp-jackson
npx tv brief
```

### See all available tv CLI commands
```powershell
cd C:\Users\subho\tradingview-mcp-jackson
npx tv --help
```

### Open rules.json in Notepad
```powershell
notepad "C:\Users\subho\tradingview-mcp-jackson\rules.json"
```

### Check Claude Desktop config
```powershell
Get-Content "$env:APPDATA\Claude\claude_desktop_config.json"
```

---

## 8. Scheduled Task — Automated Morning Brief

Run this in PowerShell once to set up automated 9:00 AM weekday brief:

```powershell
$action = New-ScheduledTaskAction -Execute "powershell.exe" -Argument "-ExecutionPolicy Bypass -Command `"cd C:\Users\subho\tradingview-mcp-jackson; npx tv brief > C:\Users\subho\morning-brief-$(Get-Date -Format 'yyyy-MM-dd').txt 2>&1`""
$trigger = New-ScheduledTaskTrigger -Weekly -DaysOfWeek Monday,Tuesday,Wednesday,Thursday,Friday -At "9:00AM"
$settings = New-ScheduledTaskSettingsSet -StartWhenAvailable
Register-ScheduledTask -TaskName "TradingView Morning Brief" -Action $action -Trigger $trigger -Settings $settings -RunLevel Highest
```

Output saved to: `C:\Users\subho\morning-brief-YYYY-MM-DD.txt`

### Manage the scheduled task
```powershell
# View task
Get-ScheduledTask -TaskName "TradingView Morning Brief"

# Run manually right now
Start-ScheduledTask -TaskName "TradingView Morning Brief"

# Disable task
Disable-ScheduledTask -TaskName "TradingView Morning Brief"

# Delete task
Unregister-ScheduledTask -TaskName "TradingView Morning Brief"
```

> ⚠️ **Prerequisite:** TradingView CDP Chrome window must be open and logged in at 9:00 AM for the scheduled task to work

---

## 9. Watchlist & Market Config

```json
{
  "watchlist_name": "USA1",
  "watchlist": [
    "NASDAQ:NVDA",
    "NASDAQ:AAPL",
    "NASDAQ:MSFT",
    "NASDAQ:AMZN",
    "NASDAQ:AVGO",
    "NASDAQ:AMD",
    "NASDAQ:GOOGL",
    "NASDAQ:MU",
    "NASDAQ:NBIS",
    "NYSE:OXY"
  ],
  "default_timeframe": "D",
  "market": "US",
  "index": "SPX",
  "currency": "USD",
  "market_hours": "9:30 AM - 4:00 PM ET"
}
```

---

## 10. Bias Criteria

**Bullish — all of these must be true:**
- SPX is above 50 EMA on daily chart
- Price is above 75 EMA and 75 EMA is sloping up
- RSI is between 50 and 75 (healthy momentum)

**Bearish — any of these:**
- SPX is below 50 EMA on daily chart
- Price is below 75 EMA on daily chart
- RSI is below 50 and falling

**Neutral:**
- SPX is chopping around 50 EMA
- Price is between key EMAs
- RSI is between 45 and 55

---

## 11. Scoring Criteria (12-Point System)

Score 1 point for each criterion met:

| # | Criterion | What to check |
|---|-----------|--------------|
| 1 | EMA75_up | Stock above 75 EMA and 75 EMA sloping up |
| 2 | NearHigh | Within 15% of 52-week high |
| 3 | ShallowPull | Pullback less than 7% from recent swing high |
| 4 | VolDryUp | Recent 5-bar avg volume less than 70% of 20-bar avg |
| 5 | TightCandles | Avg candle body less than 1.5% over last 10 bars |
| 6 | NoWhipsaw | No single candle range greater than 4% |
| 7 | InsideBar_NR7 | Inside bars or NR7 present in last 5 bars |
| 8 | VCP_Flag | Price range less than 5% over last 10 bars |
| 9 | SupplyGone | Dry volume, no heavy selling in base |
| 10 | RSIMomentum | RSI between 50 and 75 |
| 11 | MACD_Bull | MACD line above Signal line, both above zero, histogram positive |
| 12 | SMA_Trend | 20 SMA is above 50 SMA, AND stock price is above both |

### Criterion 11 — MACD_Bull: What It Means

**MACD (Moving Average Convergence Divergence)** measures momentum by tracking two moving averages of price — a fast one (12-day) and a slow one (26-day) — and measuring the gap between them. It has three components:

| Component | What it shows |
|-----------|--------------|
| **MACD Line** | Fast momentum (12-day EMA minus 26-day EMA) |
| **Signal Line** | Smoothed version of MACD — a 9-day EMA of the MACD line |
| **Histogram** | The gap between MACD and Signal — shown as bars above/below zero |

**Three conditions must ALL be true to score 1 point:**

1. **MACD line is above the Signal line** — fast momentum is beating slow momentum; buyers are accelerating
2. **Both lines are above zero** — the stock is in genuinely positive territory, not just recovering from a downtrend
3. **Histogram is positive** — the gap between the lines is widening, meaning momentum is still building not fading

**Plain English:** Think of MACD and Signal as two runners. When the fast runner (MACD) overtakes the slow runner (Signal), momentum has shifted upward. When both runners are above the starting line (zero), the whole trend is positive. When the gap between them is growing (histogram rising), the fast runner is pulling further ahead — the move is strengthening. If the histogram starts shrinking while price still rises, that is an early warning that momentum is running out before price turns down.

**TradingView settings:** Use the default MACD (12, 26, 9) in its own pane below RSI. Do not change the settings.

**Tool read:** Claude reads MACD automatically via `data_get_study_values` which returns `MACD`, `Signal line` and `Histogram` values for every stock scored.

---

### Criterion 12 — SMA_Trend: What It Means

**SMA_Trend** confirms that the stock is in a healthy, established uptrend at the medium-term level — not just bouncing in a downtrend. It uses two Simple Moving Averages (SMAs) applied to closing price on the daily chart.

| Component | What it shows |
|-----------|--------------|
| **20 SMA** | Average closing price over the last 20 days — short-term trend direction |
| **50 SMA** | Average closing price over the last 50 days — medium-term trend direction |

**Three conditions must ALL be true to score 1 point:**

1. **20 SMA is above 50 SMA** — the short-term average is higher than the medium-term average, confirming uptrend structure (a "golden cross" alignment)
2. **Stock price is above the 20 SMA** — price is above the near-term moving average; the stock is not in a short-term downtrend
3. **Stock price is above the 50 SMA** — price is above the medium-term moving average; the broader trend is intact

**Plain English:** Think of the 50 SMA as the "floor of the trend." If a stock is above its 50 SMA and the 20 SMA has crossed above the 50 SMA, that is the classic sign of a stock in a confirmed uptrend. If price is also above the 20 SMA, the stock hasn't even pulled back to its short-term average — it is running strong. Any stock sitting below either SMA is not in clean trend territory and does not score this point.

**Why this matters:** This criterion filters out stocks that look tight on a chart but are actually basing in a downtrend. A VCP or flag that forms below the 50 SMA is a far riskier trade than one that forms above both SMAs in open air.

**TradingView settings:** Add two separate SMA indicators to the main price pane — SMA with length 20 (suggested colour: blue) and SMA with length 50 (suggested colour: orange). Both overlaid on the price candles, not in a separate pane.

**Tool read:** Claude reads SMA values via `data_get_study_values`. Ensure the 20 SMA and 50 SMA are added to the main chart pane (Pane 0) so they are included in the study values output alongside price.

---

## 12. Grading System

Updated to reflect the 12-point scoring system:

| Grade | Score | Action |
|---|---|---|
| **A+** | 10–12/12 | High conviction — look for 15m intraday entry trigger |
| **A** | 8–9/12 | Watch closely — set alert at breakout level |
| **B+** | 6–7/12 | Setting up — keep on watchlist |
| **Watch** | 0–5/12 | Not ready — skip for now |

---

## 13. Risk Rules

- Only trade in the direction of the SPX trend
- Minimum R:R of 1:2 for A+ setups, 1:2.5 for A setups
- Maximum 3 open positions at once
- Maximum risk per trade: 1% of portfolio
- No new entries in the last 30 minutes before NYSE close (3:30 PM ET)
- Two consecutive stop-outs — stop trading for the day and review setups

### Risk Rules — Plain English

| Rule | What it means | Why it matters |
|------|--------------|----------------|
| **Trade with SPX trend** | If market is falling, do not buy anything — wait | Even great stocks struggle in a crashing market. Swim with the tide, not against it |
| **Min R:R 1:2 (A+) / 1:2.5 (A)** | For every $1 risked, target at least $2 gain (A+) or $2.50 (A) | Even winning only 40% of trades, a consistent 1:2 R:R keeps you profitable over time |
| **Max 3 open positions** | Never hold more than 3 stocks simultaneously | Limits attention risk, correlation risk, and caps max daily drawdown at ~3% |
| **Max 1% risk per trade** | Size your position so a stop-out costs no more than 1% of total portfolio | 10 consecutive losses = 10% drawdown — painful but survivable. Use the `size` command to calculate shares |
| **No entries after 3:30 PM ET** | Stop taking new trades 30 minutes before NYSE close (4:00 PM) | Last 30 minutes are the most volatile. End-of-day algorithms can stop you out of perfectly good trades |
| **Stop after 2 consecutive losses** | If stopped out twice in a row on the same day, close charts and stop trading | Two losses in a row usually means market conditions shifted or you are making emotional decisions. The third trade made in frustration is almost always the biggest loss |

---

## 14. One-Shot Setup Prompt (for Claude Code CLI)

If you ever need to reinstall everything from scratch, paste this into Claude Code (`claude` in PowerShell):

```
Please do the following steps in order:

1. Clone https://github.com/LewisWJackson/tradingview-mcp-jackson.git to 
   C:\Users\subho\tradingview-mcp-jackson (skip if folder already exists)

2. Run npm install inside C:\Users\subho\tradingview-mcp-jackson

3. Copy rules.example.json to rules.json inside 
   C:\Users\subho\tradingview-mcp-jackson (skip if rules.json already exists)

4. Read the existing file at %APPDATA%\Claude\claude_desktop_config.json 
   and merge in the following mcpServers block, preserving any existing content:
   {
     "mcpServers": {
       "tradingview": {
         "command": "C:\\Program Files\\nodejs\\node.exe",
         "args": ["C:\\Users\\subho\\tradingview-mcp-jackson\\src\\server.js"]
       }
     }
   }

5. Verify the final contents of %APPDATA%\Claude\claude_desktop_config.json 
   and confirm the tradingview entry is present.

6. Create a desktop shortcut at C:\Users\subho\Desktop\TradingView-CDP.lnk that launches:
   "C:\Program Files\Google\Chrome\Application\chrome.exe" 
   --remote-debugging-port=9222 
   --user-data-dir="C:\Users\subho\chrome-cdp-profile" 
   https://www.tradingview.com

7. Confirm all steps completed successfully.
```

---

## 15. Troubleshooting

| Problem | Fix |
|---|---|
| `tv_health_check` fails | Make sure TradingView CDP Chrome is open first |
| MCP not showing in Settings | Use direct `.exe` installer NOT Windows Store version |
| Morning brief times out | Use chunked approach: type `morning`, then `continue` for each pair — never score all at once |
| MCP server won't start | Run `node C:\Users\subho\tradingview-mcp-jackson\src\server.js` to see errors |
| Node not found | Verify with `where.exe node` — should be `C:\Program Files\nodejs\node.exe` |
| Config gets wiped | You have Windows Store version — uninstall and use direct `.exe` from claude.ai/download |
| Score stops mid-way | Type `continue` — Claude is waiting for your signal before scoring next pair |
| Session not found on load | Run `save session` at end of day before closing Claude |
| MACD not reading | Make sure MACD is in its own pane below RSI — not overlaid on price chart |
| SMA values not reading | Make sure 20 SMA and 50 SMA are added to the main price pane (Pane 0), not a separate pane |
| PDF missing quote scan data | Always run `save session` before requesting PDF — Claude loads session data to build the report |
| PDF has incomplete data | Check that `save session` confirmed a file path — if not, run `save session` again then request PDF |
| Typed `load session` expecting prompts to re-run | `load session` is a read-only text recap — you must always type the morning sequence fresh yourself |

---

## 16. Important Notes

- Always use **direct `.exe` installer** from claude.ai/download — NOT the Windows Store version
- Windows Store version overwrites `claude_desktop_config.json` on every restart
- TradingView MCP uses **Chrome CDP** — NOT the TradingView Desktop app
- The TradingView Desktop app is **not used** by this MCP setup
- Chrome CDP shortcut must be launched **before** Claude Desktop every session
- `rules.json` is your **central config** — update it whenever your watchlist or rules change
- Re-sync watchlist to `rules.json` whenever you add/remove stocks from USA1
- **Morning brief will always time out if run as one command** — always use the chunked approach: `morning` → `continue` × 4
- **Chart indicator order matters** — keep indicators in separate panes in this order: Price + EMA + SMA 20 + SMA 50 + Volume (main pane) → RSI (pane 2) → MACD (pane 3). This ensures `data_get_study_values` reads all indicators correctly
- **`load session` is a read-only recap** — it shows yesterday's saved data as text only. It does not re-run any prompts or tools. You type the full sequence fresh every single day
- **Always run `save session` before requesting a PDF** — Claude calls `load session` automatically when generating the PDF report to ensure all data is complete and accurate

---

## 17. Chart Indicator Setup — Required Configuration

For the MCP tools to read all indicators correctly, your TradingView chart must have exactly this layout:

| Pane | Indicators | Notes |
|------|-----------|-------|
| **Main (Pane 0)** | Candlesticks + EMA 75 + SMA 20 + SMA 50 + Volume | All overlaid on price; Volume as histogram below candles |
| **Pane 1** | RSI 14 | In its own separate pane — do NOT overlay on price |
| **Pane 2** | MACD (12, 26, 9) | In its own separate pane below RSI — default settings |

> ⚠️ If any indicator is moved to the wrong pane, `data_get_study_values` will stop reading it correctly. If scores seem wrong, check the pane layout first.

### How to Add SMA 20 and SMA 50 in TradingView

Follow these steps exactly to add both SMAs to your chart so they appear in Pane 0 (main price pane) and are readable by Claude:

**Step 1 — Add SMA 20:**
1. Open your TradingView chart in the CDP Chrome window
2. Click the **Indicators** button at the top of the chart (or press `/` to search)
3. Type `Moving Average` in the search box
4. Select **"Moving Average"** (the plain one — not Exponential, not Weighted)
5. The SMA will appear on your chart. Click the **Settings cog** next to it in the indicator list
6. Set **Length** to `20`
7. Set **Source** to `Close`
8. Under **Style**, set the line colour to **Blue** (to distinguish from the 50 SMA)
9. Click **OK**

**Step 2 — Add SMA 50:**
1. Click **Indicators** again and search `Moving Average` again
2. Select **"Moving Average"** again (adding a second instance)
3. Click the **Settings cog** next to the new instance
4. Set **Length** to `50`
5. Set **Source** to `Close`
6. Under **Style**, set the line colour to **Orange** (to distinguish from the 20 SMA)
7. Click **OK**

**Step 3 — Confirm both are in Pane 0:**
- Both SMAs should appear overlaid on the price candles in the main chart area — NOT in a separate pane below
- If either SMA opens in a new pane by default, click and drag it up into the main price pane
- Your indicator list on the left should show: `EMA 75` · `MA 20` · `MA 50` all in the same pane as the candles

**Step 4 — Verify Claude can read them:**
- Type `score NVDA` in Claude Desktop
- In the SMA_Trend section of the score output, Claude should report specific numeric values for the 20 SMA, 50 SMA, and current price
- If Claude reports "unable to read SMA values", check that both indicators are in Pane 0 and not in a sub-pane

> ⚠️ **Important:** TradingView remembers your chart layout per symbol by default. After setting up SMAs on one chart, switch to each of your other USA1 stocks and confirm the SMAs carry over. If they don't, you may need to save a chart template and apply it across symbols.

---

*Generated: April 29, 2026 | Updated: May 4, 2026 | Setup by Claude Sonnet 4.6*
