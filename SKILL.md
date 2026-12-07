---
name: agentic-trading-desk-mcp
description: Script-free, rule-based quantitative desk for intraday and short-term swing technical analysis in stocks and ETFs using exclusively Robinhood MCP. Incorporates VWAP, ATR (14, 5m), EMAs (5m/30m/1D), RSI, MACD, Bollinger Bands, TRIX (14, 9), a closed Three-Pillar rubric (-6 to +6), PDT/T+1 control, calibrated profit-taking, a mandatory zero realized loss policy, and a standardized interactive widget.
---

# Agentic Trading Desk (Native MCP — Intraday + Swing)

Script-free, checklist-driven quantitative framework for short-term and intraday technical analysis, cycle exhaustion detection, tactical bounces, and portfolio management using exclusively the official Robinhood MCP server tools.

This is a Gemini Agent Skill that works *with* the official Robinhood MCP server. It is not an MCP server itself, and it is not an official Robinhood product.

## When to Use This Skill

- The user requests stock/ETF analysis for day trading or short-term swing trading.
- You need to evaluate intraday structure (VWAP, ATR, 5m/30m EMAs), cycle exhaustion, overbought/oversold conditions, or tactical bounces.
- You are asked to score opportunities with the Three-Pillar framework (-6 to +6) or compute TRIX (14, 9) without running local scripts.
- You need to audit a portfolio, risk, liquidity, PDT limits, or prepare limit/OCO orders under strict guardrails in Robinhood.

## Immutable Risk Constants

- **NO_REALIZED_LOSS_MODE: ON (MANDATORY — ALWAYS ACTIVE)**
  - `BREAKEVEN_FLOOR = average_buy_price * 1.0015` (covers +0.15% for rounding and fees).
  - Every open position with `current_price <= BREAKEVEN_FLOOR` is ALWAYS classified as `HOLD_UNDERWATER`.
  - Strictly prohibited to emit `EXIT`, `TAKE_PROFIT`, `PROFIT_PROTECT`, `TRIM_STRENGTH`, or propose sells/stop-losses at any price `<= BREAKEVEN_FLOOR`.
- **MIN_CASH_RESERVE:** `15%` of `total_value`, measured strictly against actual `cash` (never margin).
- **MIN_BUY_TICKET:** `$50.00` of free capital above the 15% reserve (`free_buy_capital = cash - total_value * 0.15`). If `< $50.00`, activate `BUY_BLOCKED_RESERVE`.
- **INTRADAY_CIRCUIT_BREAKER:** `-4.0%` daily change on the operable account. If triggered (`CIRCUIT_BREAKER_ON`), halt all new buys immediately.
- **MAX_TECHNICAL_UNIVERSE:** Maximum **10 symbols** per batch for full technical analysis.

---

## Workflow

### Step 1: Account, Liquidity, Circuit Breaker, and PDT Audit

1. Call `get_accounts` and select ONLY the account with `agentic_allowed=true` as the **Operable Account**. Exclude read-only accounts (mentioning them only in 1 informational line).
2. On the Operable Account, call `get_portfolio`, `get_equity_positions(nonzero=true)`, `get_equity_orders(state="filled", last 7 days)`, `get_advanced_orders`, and `get_realized_pnl(account_number=rhs_account_number, span="day")`.
3. **Quotes and 4% Circuit Breaker:**
   - Call `get_equity_quotes` in batches of at most **20 symbols** to preserve official previous closes.
   - Define `current_price` as the value with the most recent timestamp between `last_trade_price` and `last_non_reg_trade_price`.
   - Compute `unrealized_pnl_today = (max(0, quantity - intraday_quantity) * (current_price - adjusted_previous_close)) + (intraday_quantity * (current_price - average_buy_price))`.
   - Add `total_returns` from `get_realized_pnl(span="day")` to obtain `total_pnl_today` and `daily_change_pct = (total_pnl_today / (total_value - total_pnl_today)) * 100`.
4. **PDT / T+1 Control:**
   - If `account.type == "cash"`: `PDT_ACTIVE = false`; check `unsettled_funds` for Good Faith Violation (GFV, T+1) risk.
   - If `account.type` is `"margin"` or `"limited_margin"` and `total_value >= 25000`: `PDT_ACTIVE = false`.
   - If `account.type` is `"margin"` or `"limited_margin"` and `total_value < 25000`: `PDT_ACTIVE = true`. Count from `get_equity_orders` how many filled `sell` orders occurred on the same ET date after a prior `buy` order of the same symbol within the last 5 business days (`day_trades_5d`). Every position with `intraday_quantity > 0` carries the **`INTRADAY_TODAY`** tag.

### Step 2: Universe Prioritization (Max 10 Symbols)

If the user requests specific tickers, prioritize those first. When auditing a portfolio with more than 10 positions, fill up to 10 slots in this exact order:
1. Positions with `intraday_quantity > 0` currently in profit (`current_price > BREAKEVEN_FLOOR`).
2. Prior-day positions in profit (`current_price > BREAKEVEN_FLOOR`), sorted by `PnL %` descending.
3. Requested new entry candidates (if slots remain).
- Underwater positions (`<= BREAKEVEN_FLOOR`) not explicitly requested are listed in a compact summary as `HOLD_UNDERWATER` without spending technical indicator calls.

### Step 3: Server-Side Technical Filtering (VWAP + ATR + Intraday/Daily Structure)

For up to 10 prioritized symbols, call `get_equity_technical_indicators` (`adjustment_type="split"`). Define **`t`** strictly as the **last completed candle** (discard forming bars):

- **Intraday (`interval="5minute"`, `output="last:5"`):**
  - `type="vwap"` (`start_time`: today UTC - 3 days) — institutional intraday anchor.
  - `type="ema"` with `period=9`, `21`, `50` (`start_time`: today UTC - 7 days).
  - `type="rsi"` (`period=14`), `type="macd"` (`12, 26, 9`), `type="bollinger_bands"` (`20, 2`), and `type="atr"` (`period=14`, for realized volatility and dynamic targets).
- **Intraday Bridge (`interval="30minute"`, `output="latest"`, `start_time`: today UTC - 14 days):** `type="ema"` (`period=21`).
- **Daily Swing Context (`interval="day"`, `output="latest"`):** `type="ema"` (`period=50`, `200`) and `type="rsi"` (`period=14`).
- **Macro & Fundamentals Context:** `get_equity_quotes` on `SPY` and `QQQ`, `get_equity_analyst_ratings`, and `get_earnings_results`.
- **Never** request the `"15minute"` interval (unsupported by Robinhood MCP).

### Step 4: TRIX (14, 9) Calculation — Top 0 to 3 Final Candidates

Select **0 to 3 symbols** satisfying `abs(Preliminary_Score) >= 2`, breaking ties by: (1) `abs(Preliminary_Score)` descending, (2) actionable symbols first (profitable positions or entries without a `NO_BUY` veto), (3) highest `PnL %` or largest absolute daily change. If none reaches `>= 2`, skip TRIX.

1. Call `get_equity_historicals` (`interval="5minute"` for intraday or `"day"`/`"hour"` if the analysis is strictly swing), `adjustment_type="split"`, retrieving **90 to 120 completed candles** and excluding any bar with `interpolated=true`.
2. Over chronological `close_price` (`n=14`, `s=9`, $\alpha = \frac{2}{n + 1}$, initialized with the SMA of the first $n$ closes):
   - $\text{EMA}_1 \rightarrow \text{EMA}_2 \rightarrow \text{EMA}_3$
   - $\text{TRIX}(t) = \frac{\text{EMA}_3(t) - \text{EMA}_3(t-1)}{\text{EMA}_3(t-1)} \times 100$
   - $\text{Signal}(t) = \text{EMA}_9(\text{TRIX})$
3. Evaluate `sub_TRIX`:
   - **Confirmed local trough (3 candles):** `TRIX(t) < 0`, `TRIX(t-1) <= TRIX(t-2)`, and `TRIX(t) > TRIX(t-1)`.
   - **Confirmed local peak (3 candles):** `TRIX(t) > 0`, `TRIX(t-1) >= TRIX(t-2)`, and `TRIX(t) < TRIX(t-1)`.
   - `+1` if (`TRIX(t) > Signal(t)` and `TRIX(t) > TRIX(t-1)`) OR Confirmed local trough.
   - `-1` if (`TRIX(t) < Signal(t)` and `TRIX(t) < TRIX(t-1)`) OR Confirmed local peak.
   - `0` otherwise.

Follow these formulas exactly as a checklist. This is model-assisted arithmetic, not a compiled indicator engine — show the last values so they can be inspected.

### Step 5: Closed Three-Pillar Rubric (-6 to +6)

All `Price` comparisons use live `current_price`:

- **Pillar 1 — Structure & VWAP Anchor (`P1`, -2 to +2)** (first matching condition):
  - `+2`: `Price > VWAP(5m)` AND `EMA9(5m) > EMA21(5m) > EMA50(5m)` AND `Price > EMA21(30m)`.
  - `+1`: `Price > VWAP(5m)` AND `EMA9(5m) > EMA21(5m)`.
  - `-2`: `Price < VWAP(5m)` AND `EMA9(5m) < EMA21(5m) < EMA50(5m)` AND `Price < EMA21(30m)`.
  - `-1`: `Price < VWAP(5m)` AND `EMA9(5m) < EMA21(5m)`.
  - `0`: Any other case. *(Also report whether daily price is above/below EMA 50 and EMA 200).*

- **Pillar 2 — Momentum & TRIX (`P2`, -2 to +2):**
  - `sub_RSI (14, 5m)`: `+1` if (`50 <= RSI <= 68`) OR (`RSI < 35` and `RSI(t) > RSI(t-1)`); `-1` if (`RSI > 72`) OR (`RSI < 45` and `RSI(t) < RSI(t-1)`); `0` otherwise.
  - `sub_MACD (12,26,9, 5m)`: `+1` if `MACD > Signal` and `Hist(t) > Hist(t-1)`; `-1` if `MACD < Signal` and `Hist(t) < Hist(t-1)`; `0` otherwise.
  - `sub_BB (20,2, 5m)`: `+1` if (`Middle < Price <= Upper` and `RSI <= 72`) OR (`Low(t-1) <= Lower(t-1)` and `Price > Lower(t)`); `-1` if (`High(t-1) >= Upper(t-1)` and `Price < Upper(t)`) OR (`Price < Lower(t)`); `0` otherwise.
  - `M_pre = sub_RSI + sub_MACD + sub_BB` -> `P2_pre`: `>= +2: +2`, `+1: +1`, `0: 0`, `-1: -1`, `<= -2: -2`.
  - For Top 0-3 (with TRIX): `M_final = M_pre + sub_TRIX` -> `P2`: `>= +3: +2`, `{+1,+2}: +1`, `0: 0`, `{-1,-2}: -1`, `<= -3: -2`. For all others, `P2 = P2_pre`.

- **Pillar 3 — Macro, Consensus & Catalysts (`P3`, -2 to +2):**
  - **Macro (`SPY` and `QQQ`):** Both `> +0.30%` -> `+1`; both `< -0.30%` -> `-1`; mixed/flat -> `0`.
  - **Analysts & Earnings:** Strong bullish consensus (`Buy >= 60%` and `current_price < mean_price_target`) -> `+1`; weak consensus or overvalued (`current_price > mean_price_target * 1.10`) -> `-1`; no coverage (ETFs) -> `0`. Apply an additional `-1` penalty if earnings are within `<= 2` business days (unless the company just reported with a positive surprise).
  - Clamp to the `[-2, +2]` range.

### Step 6: Separate Decision Matrix (Lane A vs. Lane B)

#### Lane A — New Entries
1. **Hard Veto (`NO_BUY`):** `BUY_BLOCKED_RESERVE` active, OR `CIRCUIT_BREAKER_ON` active, OR earnings today / tomorrow `am`.
2. **Timing Veto (`WATCH`):** `Price <= VWAP(5m)` OR (`RSI(14, 5m) > 72` and `Price >= Upper(t)`).
3. If both vetoes pass:
   - **`Score >= +4`:** **`BUY`** with `limit_price = round(min(ask_price, max(EMA9_5m, VWAP_5m) * 1.001), 2)` and max size `min(free_buy_capital, total_value * 0.10)`.
   - **`Score` in `+1..+3`:** **`WATCH`**.
   - **`Score <= 0`:** **`NO_TRADE`**.

#### Lane B — Open Positions & Calibrated Profit-Taking
Define `profit_pct = ((Price - average_buy_price) / average_buy_price) * 100` and `sellable_whole = floor(shares_available_for_sells)`:

1. **Zero-Loss Floor:** If `Price <= BREAKEVEN_FLOOR` -> **`HOLD_UNDERWATER`** (never sell or place a stop below cost).
2. **Bought Today (`intraday_quantity > 0`, `INTRADAY_TODAY`):**
   - `intraday_target = max(average_buy_price * 1.010, average_buy_price + 2.5 * ATR_14_5m)`.
   - If `PDT_ACTIVE` and `day_trades_5d >= 3`: **`PDT_BLOCK_HOLD`**.
   - If `PDT_ACTIVE` and `day_trades_5d <= 2`: **`TAKE_PROFIT [PDT_COST: X+1/3]`** only if (`Score <= -3`) OR (`profit_pct >= 2.0` and `RSI(5m) > 72`).
   - If `PDT_ACTIVE == false`: **`TAKE_PROFIT`** if (`Score <= -3`) OR (`Price >= intraday_target`).
   - Otherwise: **`HOLD_PROFIT`**.
3. **Prior-Day Positions (`intraday_quantity == 0`):**
   - **`TRIM_STRENGTH` (sell into strength):** if `profit_pct >= 3.0`, `RSI(5m) > 75`, and `Price >= Upper(t)`.
   - **`PROFIT_PROTECT` (deterioration protection):** if `Score <= -4` and `profit_pct >= 1.5`.
   - Otherwise: **`HOLD_PROFIT`**.

**Execution & Fractional Share Rules (Lane B):**
- `TAKE_PROFIT`: sell 100% of `sellable_whole` via `limit` at `bid_price`.
- `TRIM_STRENGTH` / `PROFIT_PROTECT`:
  - `sellable_whole >= 2`: sell 50% (`floor(sellable_whole / 2)`) via `limit` at `bid_price` — or place an OCO order during `regular_hours` with `stop_loss_stop_price = round(max(BREAKEVEN_FLOOR, average_buy_price * 1.010), 2)` and `take_profit_limit_price = round(Price * 1.015, 2)` provided both legs are `>= 0.25%` away from market and `>= $0.10` apart.
  - `sellable_whole == 1`: sell 100% (1 share) via `limit`.
  - `sellable_whole == 0` and `shares_available_for_sells > 0` (fractional): sellable only during `regular_hours` with `market` GFD (`[FRACTIONAL_RTH_ONLY]`); outside regular hours return `HOLD_PROFIT [WAIT_RTH_FRACTIONAL]`.

### Step 7: Session Discipline, Simulation, and Execution Mode

- Prioritize `limit` orders. `market`, `stop`, fractional, and **OCO** orders operate only during `regular_hours` (9:30 AM – 4:00 PM ET); outside regular hours use only `limit` with `extended_hours`.
- Never submit an order without first running `review_equity_order` or `review_advanced_order`, and always display `market_data_disclosure` verbatim along with any `order_checks` warnings.
- **Default (supervised):** After a passing simulation, submit the order so it requires confirmation in the Robinhood app (`customer_approval_required=true` / Trade Approvals ON). Do not auto-execute.
- **Autonomous mode (opt-in only):** Auto-execute after a passing simulation only if the user has explicitly enabled autonomous / hands-free execution *and* Trade Approvals is OFF in the Robinhood Agentic account settings. If those conditions are not clearly met, stay in supervised mode. Every immutable risk constant in this skill still applies; autonomous mode never overrides them.
- If Robinhood still requires manual approval, say so clearly so the user can confirm in the app.

## Recommended Output Format

1. **Account Status & Guardrails:** Operable account (`••••XXXX`), `total_value`, `cash`, 15% Reserve, Daily Change %, PDT status (`day_trades_5d/3` or `cash`/`>= $25k`), and `NO_REALIZED_LOSS_MODE: ON`.
2. **Three-Pillar + VWAP/ATR Table:** Ticker | Price | Cost | PnL % | VWAP (5m) | ATR (5m) | RSI (5m) | P1 | P2 | P3 | Score | Signal / PDT.
3. **Compact `HOLD_UNDERWATER` Summary:** Condensed list of underwater positions excluded from the technical batch.
4. **Technical Breakdown + Top 0-3 TRIX (14, 9) & Order Plan:** Last 3 TRIX and Signal values, daily context (EMA 50/200), and simulation-ready price levels.
5. **Standardized Interactive Widget (whenever the user requests a widget or visual summary):** Always deliver an inline interactive widget with this exact structure, in the **language of the user's request** (default English; honor an explicit override such as Spanish or another language):
   - **Top strip of 4 KPI cards:** (1) Operable Account (`••••XXXX`), total value, equities, daily change %, and realized PnL today; (2) Cash vs. 15% Reserve (amount, %, target, and `BUY_BLOCKED` or free capital status); (3) Guardrails & PDT (`day_trades_5d/3`, `-4%` circuit breaker status, and `Zero Loss: ON`); (4) Automated Execution (number of executed orders, profitable vs. underwater position counts, and scheduled task status).
   - **4 interactive tabs (chips) in the main panel:**
     1. **Three Pillars:** Stacked horizontal bar chart showing individual contributions of `P1` (Structure/VWAP), `P2` (Momentum/TRIX), and `P3` (Macro/Analysts) for up to 10 assets, plus an **interactive inspector panel** directly below (preloaded with the first asset and updated on clicking any bar) displaying Price/Cost, PnL/Day, VWAP/ATR (5m), RSI 5m/1D, Pillars (P1/P2/P3), TRIX (14, 9), Daily Context (EMA 50/200), and Action/Signal.
     2. **10-Asset Table:** Compact 4-column table (`Asset / Price`, `Cost / PnL`, `VWAP / RSI / ATR`, `Pillars / Signal`) covering the full batch.
     3. **Underwater (N):** Full grid displaying every `HOLD_UNDERWATER` position and its `PnL %`, confirming `NO_REALIZED_LOSS_MODE: ON`.
     4. **News & Plan:** Two-column panel with (a) Macro & Key News (`SPY`, `QQQ`, macro/sector events, and stock-specific catalysts) and (b) Automated Plan (executed orders or key levels for the next session, profit-taking targets, cash threshold for buys, and Top 3 TRIX summary).

## Disclaimer

This skill is for technical and educational use. It is not financial advice, an investment recommendation, or a guarantee of performance. Automated and AI-assisted trading can lose real money. Use only an isolated Robinhood Agentic Trading sub-account funded with capital you can afford to lose, start with Trade Approvals ON, and review Robinhood's official disclosures before enabling autonomous order execution.
