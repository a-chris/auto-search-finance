# Auto Research Finance Agent

Autonomous financial research agent powered by AI. Monitors your portfolio
for danger signals, scans a watchlist for high-conviction opportunities,
and sends Telegram alerts — **only when it truly matters**. No code, just
a skill file and a cron job.

## Architecture

```
cron job (daily/hourly)
    │
    ▼
pi -p --skill skills/financial-research/SKILL.md
    │
    ├── Reads settings.json (portfolio, watchlist, Telegram creds)
    ├── Reads state.json (previous alerts, de-duplication)
    │
    ├── Phase 1: Portfolio Quick-Scan (danger detection)
    │   └── Multi-timeframe, RSI, MACD, fundamentals, concentration
    │
    ├── Phase 2: Watchlist Pre-Screen (find interesting candidates)
    │   └── Multi-timeframe rating → rank by extremeness → top 10
    │
    ├── Phase 3: Deep Analysis (4 sub-agents)
    │   ├── Agent A: Technician (RSI, MACD, Bollinger, Stochastic, ATR)
    │   ├── Agent B: Valuator (P/E, PEG, growth, margins, health)
    │   ├── Agent C: Sentiment (news, analyst upgrades/downgrades)
    │   └── Agent D: Risk Assessor (volatility, beta, concentration)
    │
    ├── Phase 4: Arbiter (weighted cross-agent scoring)
    │
    ├── Phase 5: Alert Decision (conservative gatekeeper)
    │   └── Only ≥7.5 conviction for portfolio, ≥8.5 for everything else
    │
    └── Phase 6: Telegram Notification + State Update
```

## Setup

### 1. Telegram Bot

Create a bot and get your chat ID:

```bash
# 1. Talk to @BotFather on Telegram, create a bot, get the token
# 2. Send any message to your bot
# 3. Get your chat ID:
curl -s "https://api.telegram.org/bot<YOUR_TOKEN>/getUpdates" | python3 -m json.tool
# Look for "chat":{"id":<YOUR_CHAT_ID>}
```

### 2. Configure settings.json

```json
{
  "telegram": {
    "bot_token": "123456:ABC-DEF1234ghikl-zyx57W2v1u123ew11",
    "chat_id": "987654321"
  },
  "portfolio": [
    { "ticker": "AAPL", "shares": 100, "cost_basis": 150.00 },
    { "ticker": "MSFT", "shares": 50, "cost_basis": 380.00 }
  ],
  "watchlist": [
    "NVDA", "AMD", "GOOGL", "META", "TSLA",
    "AMZN", "BRK.B", "JPM", "V", "UNH"
  ],
  "max_deep_analysis": 10,
  "alert_thresholds": {
    "high_conviction": 7.5,
    "position_concentration_warning_pct": 20,
    "cooldown_hours": 24,
    "signal_escalation_threshold": 2.0
  },
  "market_hours_only": true,
  "models": {
    "orchestrator": null,
    "subagents": null
  },
  "portfolio_total_value": 100000
}
```

| Field | Description |
|-------|-------------|
| `telegram.bot_token` | From @BotFather |
| `telegram.chat_id` | Your Telegram user/group chat ID |
| `portfolio` | Your holdings: ticker, shares, cost basis per share |
| `watchlist` | Tickers to scan for opportunities (max 10 deep-analyzed per run) |
| `max_deep_analysis` | How many watchlist tickers get full analysis (default 10) |
| `alert_thresholds.high_conviction` | Minimum score to trigger alert (7.5 portfolio / 8.5 everything else) |
| `alert_thresholds.position_concentration_warning_pct` | Flag if any holding exceeds this % of portfolio |
| `alert_thresholds.cooldown_hours` | Don't repeat the same alert within this window |
| `alert_thresholds.signal_escalation_threshold` | Re-alert if conviction jumps by this much |
| `market_hours_only` | If true, skip run when US markets are closed |
| `models.orchestrator` | Model for the main pipeline (reads SKILL.md, coordinates, scores, sends Telegram). `null` = use default. Examples: `"claude-sonnet-4-20250514"`, `"gpt-4o"` |
| `models.subagents` | Model for individual sub-agent analysis (Technician, Valuator, Sentiment, Risk). `null` = use same as orchestrator. Can be a cheaper/faster model since each sub-agent does focused work. Examples: `"claude-haiku"`, `"gpt-4o-mini"` |
| `portfolio_total_value` | Total portfolio value in USD (used for concentration calc) |

### 3. Cron Job

```bash
# Edit crontab
crontab -e

# Daily at 9:30 AM ET (after market open) — recommended for V1:
30 13 * * 1-5 cd /home/msi/projects/auto-search-finance && pi -p --skill ./skills/financial-research/SKILL.md --no-session --approve "Run the financial research pipeline" >> /home/msi/projects/auto-search-finance/cron.log 2>&1

# Hourly during market hours (more aggressive):
0 * * * 1-5 cd /home/msi/projects/auto-search-finance && pi -p --skill ./skills/financial-research/SKILL.md --no-session --approve "Run the financial research pipeline" >> /home/msi/projects/auto-search-finance/cron.log 2>&1
```

**CLI flags explained:**
- `-p` — print mode (run non-interactively, exit when done)
- `--skill` — load the financial-research skill (added on top of any other discovered skills)
- `--no-session` — don't save session history (keeps things clean)
- `--approve` — skip project trust prompt

**Note:** The cron job runs as your user. Make sure `pi` is on the PATH
and your API key (`ANTHROPIC_API_KEY` or equivalent) is set in your
environment or shell profile.

### 4. Test Manually

```bash
cd /home/msi/projects/auto-search-finance
pi -p --skill ./skills/financial-research/SKILL.md --no-session --approve "Run the financial research pipeline"
```

The agent will:
1. Read your settings and state
2. Scan portfolio for danger
3. Pre-screen watchlist
4. Deep-analyze top candidates
5. Send Telegram alerts if warranted
6. Print a summary to stdout

## Tuning Alert Sensitivity

The agent is designed to be silent by default. If you want more/less alerts:

| Change | Effect |
|--------|--------|
| Lower `high_conviction` to 6.0 | More alerts (noisier) |
| Raise `high_conviction` to 8.0 | Fewer alerts for portfolio |
| Lower `cooldown_hours` to 6 | Same signal can re-alert sooner |
| Raise `cooldown_hours` to 72 | Longer silence between repeats |
| Lower `signal_escalation_threshold` to 1.0 | Small conviction changes trigger re-alert |

## Files

```
auto-search-finance/
├── README.md                           # This file
├── settings.json                       # Your config (edit this)
├── state.json                          # Auto-managed by the agent
├── cron.log                            # Stdout from cron runs
└── skills/
    └── financial-research/
        └── SKILL.md                    # The agent's "brain" (prompt)
```

## Cost Estimate

Each run makes approximately:
- Portfolio: ~4 tool calls per holding
- Watchlist pre-screen: ~2 tool calls per watchlist ticker
- Deep analysis: ~8 tool calls per deeply analyzed ticker

For a portfolio of 5 holdings + 30 watchlist tickers (10 deep-analyzed):
~20 + 60 + 80 = ~160 tool calls. At Anthropic/OpenAI pricing, this is
roughly **$0.30-$1.00 per run** depending on model.

Daily = $9-$30/month. Hourly (market hours only, ~7 runs/day) = $60-$210/month.

**Recommendation:** Start daily. Increase frequency only if you're an
active trader who needs intraday signals.
