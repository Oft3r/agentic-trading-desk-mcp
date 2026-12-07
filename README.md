# Agentic Trading Desk MCP (`agentic-trading-desk-mcp`)

> **A script-free, rule-based quantitative trading desk skill for intraday and short-term swing analysis in stocks and ETFs, used with the official Robinhood MCP server.**

[![Works with](https://img.shields.io/badge/Works%20with-Robinhood%20MCP-00C805?style=flat-square)](#connecting-the-robinhood-mcp-server-in-gemini)
[![Recommended Model](https://img.shields.io/badge/Recommended%20Model-Gemini%204%20Neon%20(Neo)-4285F4?style=flat-square)](#recommended-model-gemini-4-neon-neo)
[![Automation](https://img.shields.io/badge/Automation-Gemini%20Tasks%20(Mon--Fri%209%3A30--16%3A00%20ET)-8E44AD?style=flat-square)](#recommended-automation-gemini-tasks)
[![Risk Policy](https://img.shields.io/badge/NO__REALIZED__LOSS__MODE-ON-E74C3C?style=flat-square)](#immutable-risk-constants)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](./LICENSE)

> **Not an official Robinhood product.** This repository is a third-party Gemini **Agent Skill** (`SKILL.md`) that works *with* Robinhood's official MCP server. It is not an MCP server itself, and it is not affiliated with, endorsed by, or maintained by Robinhood.

---

## Overview

**Agentic Trading Desk MCP** is an *Agent Skill* (`SKILL.md`) designed for **Gemini**. It turns the model into a checklist-driven quantitative trading desk for stocks and ETFs without executing local code or external scripts.

Every step — from account liquidity auditing, **PDT / T+1** compliance, and intraday drawdown protection to computing **VWAP, ATR (14, 5m), EMAs (5m / 30m / 1D), RSI, MACD, Bollinger Bands, and TRIX (14, 9)** — is instructed to run over the official **Robinhood Model Context Protocol (MCP)** server. Results feed into a closed **Three-Pillar rubric (`-6` to `+6`)**, mandatory pre-trade order simulation, and a **standardized interactive widget**.

The skill is rule-based (fixed thresholds, vetoes, and formulas in `SKILL.md`). Indicator math and scores are computed by the model from MCP data, not by a compiled engine, so always inspect the numbers.

---

## Recommended Model: Gemini 4 Neon (Neo)

> **Current Recommendation:** Use **Gemini 4 Neon** (commonly referred to as Gemini's **Neo / Neon** model) when running this skill, both in interactive chat and in scheduled **Gemini Tasks**.

**Why Gemini 4 Neon (Neo)?**
- **Long context and tool use:** Better suited to chaining official Robinhood MCP calls and working through this skill's checklist, including **TRIX (14, 9)** over 90–120 completed candles and Three-Pillar scores from the formulas in `SKILL.md`.
- **Guardrail follow-through:** Instructed to enforce `NO_REALIZED_LOSS_MODE: ON`, the 15% real cash reserve, the `-4.0%` intraday circuit breaker, and PDT day-trade limits. Compliance still depends on the model following the checklist and on your Robinhood account settings.
- **Multi-tool MCP orchestration:** Efficiently chains parallel and sequential calls to the Robinhood MCP server across its 1M-token context window.
- **Speed-to-reasoning balance:** Aimed at auditing up to 10 symbols during market hours and rendering the interactive dashboard without cutting the report short.

---

## How It Works

### Immutable Risk Constants

Before evaluating any buy or sell decision, the skill enforces five hard guardrails that can **never** be overridden (including in autonomous mode):

| Guardrail | Rule / Threshold | Operational Effect |
| :--- | :--- | :--- |
| **`NO_REALIZED_LOSS_MODE`** | **Always `ON`** (`BREAKEVEN_FLOOR = average_buy_price * 1.0015`) | Any open position with `current_price <= BREAKEVEN_FLOOR` is classified as `HOLD_UNDERWATER`. Selling or placing a stop-loss at a realized loss is strictly forbidden (the `+0.15%` buffer covers rounding and fees). |
| **Minimum Cash Reserve** | **`15%` of `total_value`** (measured on actual `cash`, never margin) | Preserves structural liquidity and prevents over-allocation. |
| **Minimum Buy Ticket** | **`$50.00`** free capital above reserve (`cash - total_value * 0.15`) | If free capital is `< $50.00`, `BUY_BLOCKED_RESERVE` activates and blocks all new buy entries. |
| **Intraday Circuit Breaker** | **`-4.0%`** daily account drawdown on the operable account | When triggered (`CIRCUIT_BREAKER_ON`), immediately halts all new buys for the session. |
| **Technical Universe Cap** | **Max `10` symbols** per batch | Optimizes MCP calls by prioritizing profitable positions (`INTRADAY_TODAY` first, then prior-day gainers by `PnL %`) and requested candidates. |

### 7-Step Pipeline

```mermaid
flowchart TD
    A["1. Account Audit (agentic_allowed=true)<br/>Liquidity, -4% Circuit Breaker, PDT / T+1 Check"] --> B["2. Universe Prioritization (Max 10 Symbols)<br/>Profitable First; Below Cost -> HOLD_UNDERWATER"]
    B --> C["3. Server-Side Technical Filter (Robinhood MCP)<br/>5m VWAP/EMA/RSI/MACD/BB/ATR · 30m EMA21 · 1D EMA50/200 · SPY/QQQ"]
    C --> D["4. TRIX (14, 9) Checklist<br/>Top 0-3 Candidates with abs(Preliminary_Score) >= 2 (90-120 Candles)"]
    D --> E["5. Closed Three-Pillar Rubric (-6 to +6)<br/>P1 Structure/VWAP · P2 Momentum/TRIX · P3 Macro/Analysts"]
    E --> F{"6. Split Decision Matrix"}
    F -->|"Lane A: New Entries"| G["Vetoes (Reserve / -4% / Earnings / Timing)<br/>Score >= +4 -> BUY limit · +1..+3 -> WATCH"]
    F -->|"Lane B: Open Positions"| H["Zero-Loss Floor -> HOLD_UNDERWATER<br/>INTRADAY_TODAY (PDT/ATR) -> TAKE_PROFIT<br/>Prior-Day -> TRIM_STRENGTH / PROFIT_PROTECT"]
    G --> I["7. Mandatory Pre-Trade Simulation (review_equity_order / review_advanced_order)<br/>Default: Trade Approvals ON · Auto-exec is opt-in only"]
    H --> I
    I --> J["Standardized Report + Interactive Widget<br/>4 KPI Cards + 4 Tabs (Three Pillars, 10-Asset Table, Underwater, News & Plan)"]
```

### Closed Three-Pillar Rubric (`-6` to `+6`)

- **Pillar 1 — Structure & VWAP Anchor (`P1`, `-2` to `+2`):** Scores live price relative to `VWAP(5m)`, `EMA 9 / 21 / 50 (5m)` stack alignment, and the `EMA 21 (30m)` bridge (while also reporting daily `EMA 50 / 200` context).
- **Pillar 2 — Momentum & TRIX (`P2`, `-2` to `+2`):** Combines `RSI (14, 5m)`, `MACD (12, 26, 9, 5m)`, `Bollinger Bands (20, 2, 5m)`, and — for the Top 0–3 highest-conviction candidates — a **`TRIX (14, 9)`** calculation with 3-candle confirmed local trough/peak detection.
- **Pillar 3 — Macro, Consensus & Catalysts (`P3`, `-2` to `+2`):** Evaluates intraday tape bias via `SPY` and `QQQ` (`±0.30%`), analyst consensus (`Buy >= 60%` vs. `mean_price_target`), and applies an earnings proximity penalty (`<= 2` business days).

> **Important Technical Note:** This skill never requests the `"15minute"` interval (not supported by Robinhood MCP) and strictly excludes forming candles or any bar flagged with `interpolated=true`.

### Decision Signal Matrix

| Lane | Possible Signals | Core Logic |
| :--- | :--- | :--- |
| **Lane A (New Entries)** | `BUY`, `WATCH`, `NO_TRADE`, `NO_BUY` | Must clear hard vetoes (`BUY_BLOCKED_RESERVE`, `CIRCUIT_BREAKER_ON`, imminent earnings) and timing veto (`Price > VWAP(5m)` and not overextended). Only emits `BUY` at `Score >= +4` with a capped `limit` price and max size `min(free_buy_capital, total_value * 0.10)`. |
| **Lane B (Open Positions)** | `HOLD_UNDERWATER`, `HOLD_PROFIT`, `PDT_BLOCK_HOLD`, `TAKE_PROFIT`, `TRIM_STRENGTH`, `PROFIT_PROTECT` | Always enforces `BREAKEVEN_FLOOR`. For same-day buys (`INTRADAY_TODAY`), uses dynamic `2.5 * ATR_14_5m` targets and enforces the `day_trades_5d/3` cap whenever `PDT_ACTIVE = true`. For prior-day winners, supports 50% trims or **OCO** orders during `regular_hours`. |

### Standardized Interactive Widget

Whenever you request a visual summary or run a scheduled task, the skill renders an inline interactive widget containing:
1. **Top strip of 4 KPI cards:** Operable Account (`••••XXXX`) + Daily PnL, Cash vs. 15% Reserve, Guardrails / PDT / Zero-Loss status, and Automated Execution status.
2. **4 interactive tabs:**
   - **Three Pillars:** Stacked horizontal bar chart (`P1`, `P2`, `P3`) + clickable asset inspector panel directly below.
   - **10-Asset Table:** Compact 4-column grid (`Asset / Price`, `Cost / PnL`, `VWAP / RSI / ATR`, `Pillars / Signal`).
   - **Underwater (N):** Complete grid of all `HOLD_UNDERWATER` holdings confirming `NO_REALIZED_LOSS_MODE: ON`.
   - **News & Plan:** Macro/catalyst headlines (`SPY`/`QQQ`) paired with the automated action plan, profit targets, buy cash threshold, and Top 3 TRIX summary.

The widget language follows your prompt (English by default). You can request it in Spanish or another language.

### Robinhood MCP Tools Used

| Category | MCP Tools |
| :--- | :--- |
| **Account & Portfolio** | `get_accounts`, `get_portfolio`, `get_equity_positions`, `get_equity_orders`, `get_advanced_orders`, `get_realized_pnl` |
| **Market Data & Technicals** | `get_equity_quotes`, `get_equity_technical_indicators`, `get_equity_historicals` |
| **Fundamentals & Events** | `get_equity_analyst_ratings`, `get_earnings_results` |
| **Simulation & Execution** | `review_equity_order`, `review_advanced_order` (mandatory prior to any order submission) |

---

## How the Robinhood Flow Works

Robinhood's official **Agentic Trading MCP** architecture isolates AI-driven execution inside a dedicated boundary so an agent can analyze your full portfolio context without ever risking your main investment account:

```mermaid
sequenceDiagram
    autonumber
    participant T as Gemini Tasks<br/>(Gemini 4 Neon + SKILL.md)
    participant MCP as Official Robinhood MCP<br/>(agent.robinhood.com/mcp/trading)
    participant AG as Agentic Account<br/>(agentic_allowed=true)
    participant APP as Robinhood Mobile App<br/>(User)

    T->>MCP: Audit (get_accounts, portfolio, quotes, technicals, historicals)
    MCP-->>T: Live data (read-only main portfolio + tradable Agentic account)
    T->>T: Scores Three Pillars (-6..+6), TRIX (14,9), enforces Guardrails
    alt Actionable Signal (BUY / TAKE_PROFIT / TRIM / PROTECT)
        T->>MCP: Mandatory dry run (review_equity_order / review_advanced_order)
        MCP-->>T: market_data_disclosure + order_checks + approval flag
        alt Trade Approvals: ON (Supervised Mode - Default)
            T->>MCP: Submits order proposal (customer_approval_required=true)
            MCP->>APP: Push notification for manual confirmation in Robinhood
            APP->>AG: User approves and order executes in Agentic Account
        else Trade Approvals: OFF (Autonomous Mode - opt-in only)
            T->>MCP: Submits limit/OCO order within skill guardrails
            MCP->>AG: Automatic execution inside Agentic Account
            MCP->>APP: Real-time push notification + live activity feed entry
        end
    else No Signal or Blocked by Guardrails
        T-->>APP: Audit report + Interactive Widget (no orders placed)
    end
```

### Key Robinhood Safety Controls

1. **Isolated Agentic Account (`agentic_allowed=true`):** Robinhood sandboxes AI trading into a separate sub-account that you fund manually. The agent **cannot** touch or liquidate positions in your primary brokerage account (which remains read-only).
2. **OAuth 2.1 with PKCE:** You authenticate directly on Robinhood's official login page with MFA — never pasting passwords or raw API keys into prompts.
3. **Configurable Trade Approvals:**
   - **ON by default (Supervised Mode):** The skill always simulates first (`review_equity_order` / `review_advanced_order`), then queues orders for your manual confirmation in the Robinhood app (`customer_approval_required=true`). This is the default and the recommended starting point.
   - **OFF (Autonomous Mode, opt-in only):** Auto-execution happens only if you explicitly enable it *and* turn Trade Approvals **OFF** in your Robinhood Agentic account settings. Every immutable risk rule in `SKILL.md` still applies. Autonomous mode never bypasses the 15% reserve, the `-4%` circuit breaker, PDT/T+1 limits, or `NO_REALIZED_LOSS_MODE`.
4. **Instant Kill Switch:** Pause or disconnect the AI agent with a single tap directly inside the Robinhood mobile app at any time, backed by real-time push notifications for every fill.

---

## Connecting the Robinhood MCP Server in Gemini

Follow these steps to connect Robinhood's official MCP server, install `SKILL.md`, and select the recommended model in the Gemini app:

### Step 1: Set Up & Fund Your Robinhood Agentic Account

1. Open the **Robinhood** app and verify your primary account is active and in good standing.
2. Enable your dedicated **Agentic Trading** sub-account (Robinhood will also guide you through creating/linking it during the initial OAuth handshake if you haven't set it up yet).
3. Deposit only the capital you want managed by this desk (keep in mind the skill maintains a **15% cash reserve** and requires at least **`$50.00`** of free capital above that reserve for new buys).
4. Review **Trade Approvals** in your Agentic account settings: keep it **ON** (the default this skill expects) to validate live behavior. Only toggle it **OFF** if you have explicitly decided to allow autonomous execution.

### Step 2: Add the Official Robinhood MCP Server in Gemini

> **Prerequisite:** Make sure **Gemini Activity** is turned **ON** in your personal Google account (both Custom MCP Apps and Scheduled Tasks require Gemini Activity to be enabled).

1. Open **[gemini.google.com](https://gemini.google.com)** in a desktop browser (your connected custom app syncs automatically to the Gemini mobile app).
2. Navigate to **Settings → Connected Apps**.
3. Under **Custom apps**, click **Add a custom app**.
4. Paste Robinhood's official trading MCP endpoint URL:
   ```text
   https://agent.robinhood.com/mcp/trading
   ```
5. Click **Next** and complete the **OAuth** sign-in flow on Robinhood's secure login page (including 2FA/MFA).
6. Link your **Agentic Trading Account**, review the requested scopes, and grant access.
7. Verify inside the Robinhood mobile app that Gemini appears as an active connected integration under your Agentic account.

<details>
<summary><strong>Optional: Connecting via Gemini CLI (for developers)</strong></summary>

If you also want to test or run the skill from your terminal with **Gemini CLI**:

```bash
gemini mcp add --transport http --scope user robinhood https://agent.robinhood.com/mcp/trading
```

Start Gemini CLI, run `/mcp` to confirm the server is listed, and complete the browser OAuth prompt.

</details>

### Step 3: Upload the Skill (`SKILL.md`) to Gemini Skills

1. Download [`SKILL.md`](./SKILL.md) from this repository (or download the repository as a `.zip` archive).
2. On **[gemini.google.com](https://gemini.google.com)**, open the menu and go to **Customize → Skills** (or **Settings → Skills**).
3. Click **Create → Upload file** and upload `SKILL.md` (alternatively, choose **Create manually** and paste the full contents of `SKILL.md`).
4. Confirm that the skill name (`agentic-trading-desk-mcp`), description, and instructions populate properly, then click **Save**.

### Step 4: Select Gemini 4 Neon (Neo)

Before running a manual audit or creating your scheduled task, select **Gemini 4 Neon** (*Neo*) in Gemini's model picker.

---

## Recommended Automation: Gemini Tasks

The recommended way to operate this skill is inside the **Tasks** section (**Task** mode + recurring schedules under **Scheduled**) in the **Gemini app**, running automatically **Monday through Friday from 9:30 AM to 4:00 PM ET** (regular US stock market hours — NYSE / NASDAQ).

### Why Use Gemini Tasks?

- **Cloud background execution:** Tasks run asynchronously in the cloud even when your phone is locked or your browser is closed, pushing results and the interactive widget straight to your notifications.
- **Aligned with Regular Trading Hours (`regular_hours`):** Between **9:30 AM and 4:00 PM ET**, every order type used by the skill (`limit`, fractional `market`, and advanced **OCO** brackets) is active.
- **Checklist-driven runs:** Every scheduled run follows the same 7-step audit, enforces the `-4.0%` circuit breaker, checks **PDT** counts, and never violates `NO_REALIZED_LOSS_MODE: ON`.

### How to Schedule the Task (Monday–Friday, 9:30 AM – 4:00 PM ET)

1. Open the Gemini app (web at [gemini.google.com](https://gemini.google.com) or mobile) and select **Gemini 4 Neon** (*Neo*).
2. Switch the prompt toggle from **Chat** to **Task** (or open the **Scheduled** tab / `gemini.google.com/scheduled` in the sidebar and click **Create new schedule**).
3. Configure the recurring schedule for **Monday through Friday during 9:30 AM – 4:00 PM ET**:
   - **Option A (Recurring intraday window):** Set a weekday recurring schedule Monday–Friday between **9:30 AM and 4:00 PM ET** (for example, every 30 or 60 minutes).
   - **Option B (Strategic intraday checkpoints — fits Gemini's concurrent schedule cap):** If your plan limits concurrent active schedules (typically up to 10), schedule recurring Monday–Friday checkpoints in Eastern Time (`ET`), such as:
     - `09:35 ET` (post-open stabilization, avoiding opening 5-minute spread spikes)
     - `10:30 ET` (end of the first institutional trading hour)
     - `12:00 ET` (midday liquidity check)
     - `14:00 ET` (afternoon session transition)
     - `15:30 ET` (pre-close profit management and OCO setup before 16:00 ET)
4. Paste the [example prompt](#example-prompt) below and confirm the schedule.

> **Rollout Best Practice:** Keep **Trade Approvals: ON** in the Robinhood app so you can inspect and approve every proposed trade. Only switch approvals **OFF** if you have explicitly chosen autonomous execution, and keep Robinhood's **Kill Switch** readily available.

---

## Example prompt

Use this English prompt in **Gemini Tasks** (or in chat) with **Gemini 4 Neon** selected and the official **Robinhood MCP** connected. It is a checklist, not a performance claim. The widget can be requested in English or Spanish (this example is in English).

Default execution is supervised: simulate first, then send qualifying orders for approval in the Robinhood app. Auto-execution is opt-in only (you must explicitly enable it *and* turn Trade Approvals OFF in Robinhood). Every skill guardrail still applies.

```text
Review my Robinhood Trading account with @agentic-trading-desk-mcp, following this plan step by step:

1. Audit my operable account (agentic_allowed=true), portfolio, open positions, recent orders, realized PnL for the day, available liquidity (always maintaining the 15% minimum cash reserve), the -4% intraday circuit breaker, and PDT/T+1 status.

2. Prioritize up to 10 symbols (profitable positions first, then candidates from my watchlist or the market). Exclude underwater positions from the technical batch and classify them as HOLD_UNDERWATER.

3. Analyze intraday technical indicators (VWAP, ATR 14, EMAs 9/21/50 on 5m, EMA 21 on 30m, RSI, MACD, Bollinger Bands) and daily indicators (EMA 50/200, RSI), compute TRIX (14, 9) for the top 0 to 3 candidates, and review SPY, QQQ, analyst ratings, earnings dates, and relevant news of the day to assess the most likely entry and exit behavior.

4. Apply the Three Pillars rubric (-6 to +6) and the decision matrix (Lane A for new entries and Lane B for profit-taking). Strict, unbreakable rule: NEVER sell any position at a loss or in the red (price <= average cost * 1.0015).

5. If you identify a viable entry or a profitable sell opportunity that meets every risk rule and market-hours constraint, simulate the order first (review_equity_order or review_advanced_order). Default: if Trade Approvals is ON (recommended), submit it for approval in the Robinhood app. Auto-execute without a confirmation prompt only if I have explicitly enabled autonomous mode and Trade Approvals is OFF in Robinhood. Every skill guardrail still applies.

6. Finish with a clear summary plus the standardized interactive widget (inline) with this exact structure:
   - Top strip of 4 KPI cards: (1) Operable account (••••XXXX), total value, equities, daily change % and realized PnL today; (2) Cash vs 15% Reserve (amount, %, target, and BUY_BLOCKED or free capital status); (3) Guardrails and PDT (day trades/3, -4% circuit breaker status, and Zero Loss: ON); (4) Automated execution (orders executed, profitable vs underwater counts, and scheduled task status).
   - 4 interactive tabs: (1) "Three Pillars" with a stacked horizontal bar chart (P1 Structure/VWAP, P2 Momentum/TRIX, P3 Macro/Analysts) plus an interactive inspector panel when clicking any bar (Price/Cost, PnL/Day, VWAP/ATR 5m, RSI 5m/1D, Pillars, TRIX 14,9, daily EMA 50/200, and Signal); (2) "10-Asset Table" with a compact 4-column table of the full batch; (3) "Underwater (N)" with the grid of all HOLD_UNDERWATER positions and their PnL %; (4) "News & Plan" in 2 columns with key macro/news (SPY, QQQ, catalysts) and the automated plan with executed trades or key levels and TRIX Top 3.

Render the widget in English (you may request Spanish or another language instead).
```

### Shorter scheduled-task wrapper

If you already use the example prompt above as the task body, you do not need this wrapper. If you want a shorter recurring instruction, use:

```text
Run the /agentic-trading-desk-mcp skill connected to @Robinhood every weekday (Monday through Friday) between 9:30 AM and 4:00 PM ET (US regular market hours). Follow the 6-step example prompt in the repository README.

Execution instructions:
1. Verify that US equity markets are open in regular_hours; if it is a market holiday or outside regular trading hours, run an informational audit only without placing RTH-only orders.
2. Execute all steps of the skill strictly on the account with agentic_allowed=true, always enforcing NO_REALIZED_LOSS_MODE: ON, the 15% real cash reserve, $50 minimum buy ticket, -4.0% intraday circuit breaker, and PDT/T+1 limits.
3. Before any actionable order (BUY, TAKE_PROFIT, TRIM_STRENGTH, or PROFIT_PROTECT), run review_equity_order or review_advanced_order and display market_data_disclosure and any order_checks warnings.
4. After a passing simulation, default to supervised mode: submit the order for approval in the Robinhood app when Trade Approvals is ON (recommended). Auto-execute only if I have explicitly enabled autonomous mode and Trade Approvals is OFF in my Agentic account. Every skill guardrail still applies. If Robinhood requires manual approval (customer_approval_required=true), state it clearly so I can approve it in the Robinhood app.
5. Always deliver the complete audit report along with the standardized interactive widget in the language of this prompt (English here; request Spanish or another language if you want it) — 4 KPI cards + 4 interactive tabs.
```

---

## Manual Usage in Chat

You can also invoke the skill on demand in any Gemini chat (with **Gemini 4 Neon** selected) by typing `/agentic-trading-desk-mcp` or `@agentic-trading-desk-mcp`:

- **Full portfolio audit with visual dashboard:**
  > `/agentic-trading-desk-mcp Audit my operable account on @Robinhood, run the Three-Pillar rubric + TRIX (14, 9), and render the standardized interactive widget.`
- **Evaluate specific tickers for intraday or swing entry:**
  > `/agentic-trading-desk-mcp Analyze NVDA, AAPL, MSFT, and QQQ on @Robinhood, verify liquidity and PDT status, and tell me which qualify as BUY, WATCH, or NO_TRADE with exact limit prices.`
- **Profit-taking and OCO dry run:**
  > `/agentic-trading-desk-mcp Review my profitable open positions on @Robinhood, flag any TAKE_PROFIT, TRIM_STRENGTH, or PROFIT_PROTECT signals, and simulate orders via review_equity_order without submitting them yet.`

---

## Repository Structure

```text
agentic-trading-desk-mcp/
├── SKILL.md      # Full Agent Skill definition (ready to upload to Gemini Skills)
├── README.md     # Documentation, architecture, Robinhood MCP setup, example prompt, and Gemini Tasks guide
├── LICENSE       # MIT License
└── .gitignore    # Basic repository exclusions
```

---

## Disclaimer

This repository is provided strictly for **technical and educational purposes**. Nothing here constitutes financial advice, an investment recommendation, or a guarantee of performance. Automated and AI-assisted trading carries real risk of capital loss. Always use Robinhood's isolated **Agentic Trading** sub-account funded only with risk capital you can afford to lose, start in supervised mode (`Trade Approvals: ON`), and review Robinhood's official disclosures before enabling autonomous order execution.
