# Agentic Trading Desk MCP (`agentic-trading-desk-mcp`)

> **A script-free, deterministic quantitative trading desk skill for intraday and short-term swing analysis in stocks and ETFs, powered exclusively by the official Robinhood MCP server.**

[![Protocol](https://img.shields.io/badge/MCP-Robinhood%20Official-00C805?style=flat-square)](#connecting-the-robinhood-mcp-server-in-gemini)
[![Recommended Model](https://img.shields.io/badge/Recommended%20Model-Gemini%204%20Neon%20(Neo)-4285F4?style=flat-square)](#recommended-model-gemini-4-neon-neo)
[![Automation](https://img.shields.io/badge/Automation-Gemini%20Tasks%20(Mon--Fri%209%3A30--16%3A00%20ET)-8E44AD?style=flat-square)](#recommended-automation-gemini-tasks)
[![Risk Policy](https://img.shields.io/badge/NO__REALIZED__LOSS__MODE-ON-E74C3C?style=flat-square)](#immutable-risk-constants)

---

## Overview

**Agentic Trading Desk MCP** is an *Agent Skill* (`SKILL.md`) designed for **Gemini** that turns the model into a deterministic quantitative trading desk for stocks and ETFs without executing local code or external scripts.

Every step — from account liquidity auditing, **PDT / T+1** compliance, and intraday drawdown protection to computing **VWAP, ATR (14, 5m), EMAs (5m / 30m / 1D), RSI, MACD, Bollinger Bands, and TRIX (14, 9)** — runs natively over the official **Robinhood Model Context Protocol (MCP)** server. Results feed into a closed **Three-Pillar rubric (`-6` to `+6`)**, mandatory pre-trade order simulation, and a **standardized interactive widget**.

---

## Recommended Model: Gemini 4 Neon (Neo)

> **Current Recommendation:** Use **Gemini 4 Neon** (commonly referred to as Gemini's **Neo / Neon** model) when running this skill, both in interactive chat and in scheduled **Gemini Tasks**.

**Why Gemini 4 Neon (Neo)?**
- **Deterministic math without scripts:** Accurately computes **TRIX (14, 9)** (triple exponential smoothing across 90–120 completed candles) and exact Three-Pillar scores strictly from formula without drifting.
- **Strict guardrail compliance:** Consistently enforces non-negotiable constraints such as `NO_REALIZED_LOSS_MODE: ON`, the 15% real cash reserve, the `-4.0%` intraday circuit breaker, and PDT day-trade limits.
- **Fast multi-tool MCP orchestration:** Efficiently chains parallel and sequential calls to the Robinhood MCP server with low latency across its 1M-token context window.
- **Optimal speed-to-reasoning balance:** Audits up to 10 symbols live during market hours and renders the full interactive dashboard cleanly without verbosity or truncation.

---

## How It Works

### Immutable Risk Constants

Before evaluating any buy or sell decision, the skill enforces five hard guardrails that can **never** be overridden:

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
    C --> D["4. Deterministic TRIX (14, 9)<br/>Top 0-3 Candidates with abs(Preliminary_Score) >= 2 (90-120 Candles)"]
    D --> E["5. Closed Three-Pillar Rubric (-6 to +6)<br/>P1 Structure/VWAP · P2 Momentum/TRIX · P3 Macro/Analysts"]
    E --> F{"6. Split Decision Matrix"}
    F -->|"Lane A: New Entries"| G["Vetoes (Reserve / -4% / Earnings / Timing)<br/>Score >= +4 -> BUY limit · +1..+3 -> WATCH"]
    F -->|"Lane B: Open Positions"| H["Zero-Loss Floor -> HOLD_UNDERWATER<br/>INTRADAY_TODAY (PDT/ATR) -> TAKE_PROFIT<br/>Prior-Day -> TRIM_STRENGTH / PROFIT_PROTECT"]
    G --> I["7. Mandatory Pre-Trade Simulation (review_equity_order / review_advanced_order)<br/>market_data_disclosure + order_checks + Approval / Execution"]
    H --> I
    I --> J["Standardized Report + Interactive Widget<br/>4 KPI Cards + 4 Tabs (Three Pillars, 10-Asset Table, Underwater, News & Plan)"]
```

### Closed Three-Pillar Rubric (`-6` to `+6`)

- **Pillar 1 — Structure & VWAP Anchor (`P1`, `-2` to `+2`):** Scores live price relative to `VWAP(5m)`, `EMA 9 / 21 / 50 (5m)` stack alignment, and the `EMA 21 (30m)` bridge (while also reporting daily `EMA 50 / 200` context).
- **Pillar 2 — Momentum & TRIX (`P2`, `-2` to `+2`):** Combines `RSI (14, 5m)`, `MACD (12, 26, 9, 5m)`, `Bollinger Bands (20, 2, 5m)`, and — for the Top 0–3 highest-conviction candidates — a deterministic **`TRIX (14, 9)`** calculation with 3-candle confirmed local trough/peak detection.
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
        else Trade Approvals: OFF (Autonomous Mode)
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
   - **ON by default (Supervised Mode):** The agent audits, simulates, and queues orders, requiring your manual confirmation in the Robinhood app before execution (`customer_approval_required=true`). Ideal when testing your setup for the first time.
   - **OFF (Autonomous Mode):** Enabled in your Robinhood Agentic account settings so **Gemini Tasks** can execute qualifying trades automatically during market hours, strictly bounded by your Agentic sub-account funds and the immutable rules in `SKILL.md`.
4. **Instant Kill Switch:** Pause or disconnect the AI agent with a single tap directly inside the Robinhood mobile app at any time, backed by real-time push notifications for every fill.

---

## Connecting the Robinhood MCP Server in Gemini

Follow these steps to connect Robinhood's official MCP server, install `SKILL.md`, and select the recommended model in the Gemini app:

### Step 1: Set Up & Fund Your Robinhood Agentic Account

1. Open the **Robinhood** app and verify your primary account is active and in good standing.
2. Enable your dedicated **Agentic Trading** sub-account (Robinhood will also guide you through creating/linking it during the initial OAuth handshake if you haven't set it up yet).
3. Deposit only the capital you want managed by this desk (keep in mind the skill maintains a **15% cash reserve** and requires at least **`$50.00`** of free capital above that reserve for new buys).
4. Review **Trade Approvals** in your Agentic account settings: keep it **ON** initially to validate live behavior, or toggle it **OFF** once you are ready for fully automated execution.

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
- **Emotion-free mechanical execution:** Every scheduled run follows the exact same 7-step audit, enforces the `-4.0%` circuit breaker, checks **PDT** counts, and never violates `NO_REALIZED_LOSS_MODE: ON`.

### How to Schedule the Task (Monday–Friday, 9:30 AM – 4:00 PM ET)

1. Open the Gemini app (web at [gemini.google.com](https://gemini.google.com) or mobile) and select **Gemini 4 Neon (Neo)**.
2. Switch the prompt toggle from **Chat** to **Task** (or open the **Scheduled** tab / `gemini.google.com/scheduled` in the sidebar and click **Create new schedule**).
3. Configure the recurring schedule for **Monday through Friday during 9:30 AM – 4:00 PM ET**:
   - **Option A (Recurring intraday window):** Set a weekday recurring schedule Monday–Friday between **9:30 AM and 4:00 PM ET** (for example, every 30 or 60 minutes).
   - **Option B (Strategic intraday checkpoints — fits Gemini's concurrent schedule cap):** If your plan limits concurrent active schedules (typically up to 10), schedule recurring Monday–Friday checkpoints in Eastern Time (`ET`), such as:
     - `09:35 ET` (post-open stabilization, avoiding opening 5-minute spread spikes)
     - `10:30 ET` (end of the first institutional trading hour)
     - `12:00 ET` (midday liquidity check)
     - `14:00 ET` (afternoon session transition)
     - `15:30 ET` (pre-close profit management and OCO setup before 16:00 ET)
4. Paste the task prompt below and confirm the schedule.

### Ready-to-Use Gemini Tasks Prompt (Automated Mode — Mon–Fri, 9:30 AM – 4:00 PM ET)

```text
Run the /agentic-trading-desk-mcp skill connected to @Robinhood every weekday (Monday through Friday) between 9:30 AM and 4:00 PM ET (US regular market hours).

Execution instructions:
1. Verify that US equity markets are open in regular_hours; if it is a market holiday or outside regular trading hours, run an informational audit only without placing RTH-only orders.
2. Execute all 7 steps of the skill strictly on the account with agentic_allowed=true, always enforcing NO_REALIZED_LOSS_MODE: ON, the 15% real cash reserve, $50 minimum buy ticket, -4.0% intraday circuit breaker, and PDT/T+1 limits.
3. Before any actionable order (BUY, TAKE_PROFIT, TRIM_STRENGTH, or PROFIT_PROTECT), run review_equity_order or review_advanced_order and display market_data_disclosure and any order_checks warnings.
4. If a signal passes 100% of the skill rules with no blocking order_checks alerts, submit the limit order (or OCO order in regular_hours per Lane B rules). If Robinhood requires manual approval (customer_approval_required=true), state it clearly so I can approve it in the Robinhood app.
5. Always deliver the complete audit report along with the standardized interactive widget in English (4 KPI cards + 4 interactive tabs).
```

> **Rollout Best Practice:** Keep **Trade Approvals: ON** in the Robinhood app during your first week so you can inspect and approve every proposed trade live. Once you are confident in the workflow, you can switch approvals **OFF** in your Agentic account for full hands-free automation while keeping Robinhood's **Kill Switch** readily available.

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
├── README.md     # Documentation, architecture, Robinhood MCP setup, and Gemini Tasks guide
└── .gitignore    # Basic repository exclusions
```

---

## Disclaimer

This repository is provided strictly for **technical and educational purposes**. Nothing here constitutes financial advice, an investment recommendation, or a guarantee of performance. Automated and AI-assisted trading carries real risk of capital loss. Always use Robinhood's isolated **Agentic Trading** sub-account funded only with risk capital you can afford to lose, start in supervised mode (`Trade Approvals: ON`), and review Robinhood's official disclosures before enabling autonomous order execution.
