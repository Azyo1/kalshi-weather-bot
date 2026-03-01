# Kalshi Weather Bot

**Work in progress** — actively being developed and refined.

Edge-based prediction market trading bot for Kalshi temperature markets. Pulls live NWS forecasts, builds a probability model, and trades YES/NO contracts when the market-implied probability diverges from the model's estimate.

---

## How It Works

1. **Discovers** open high/low temperature markets on Kalshi across configured cities
2. **Fetches** NWS forecasts and estimates the true probability of the outcome
3. **Compares** model probability vs. market-implied probability (orderbook midpoint)
4. **Trades** when edge exceeds the configured threshold and confidence is high enough
5. **Manages** positions with take-profit targets, stop losses, and cooldown periods

---

## Architecture

```
kalshi-weather-bot/
├── weather_main.py          # Entry point
├── config/
│   └── settings.py          # All configurable parameters via .env
└── src/
    ├── weather_bot.py        # Core trading loop and position management
    ├── nws_client.py         # National Weather Service API client
    ├── probability_model.py  # Temperature probability model
    ├── market_mapper.py      # Parses Kalshi market tickers into structured data
    ├── market_utils.py       # Orderbook analysis, fee calculations
    ├── kalshi_client.py      # Kalshi REST API client
    └── logger_setup.py       # Structured logging
```

---

## Risk Controls

- **Minimum edge threshold** — only trades when model has meaningful edge over market
- **Confidence threshold** — skips trades with low forecast confidence
- **4°F buffer** — won't trade markets where forecast is within 4°F of strike
- **Spread filter** — skips illiquid markets with wide bid/ask spreads
- **Depth filter** — requires minimum orderbook depth on both sides
- **Stop loss** — 10¢/contract hard stop, followed by 4-hour cooldown on that ticker
- **Take profit** — exits at 70% of expected edge or minimum 3¢ profit
- **Max trades per scan** — configurable cap on entries per cycle

---

## Stack

- **Python 3.11+**
- **Kalshi API** — prediction market execution
- **NWS API** — National Weather Service forecast data (free, no key required)
- Dry run mode supported — simulates all trades without placing live orders

---

## Setup

```bash
cp .env.example .env
# Fill in Kalshi API credentials and configure target cities
python weather_main.py
```

> Running in production mode requires explicit confirmation — the bot will warn and wait 5 seconds before placing live orders.
