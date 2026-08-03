# Polymarket TWAP Liquidity Momentum Bot

<img width="1168" height="784" alt="image" src="https://github.com/user-attachments/assets/fe31058a-dd3e-4f8b-8bdb-4bd0b99c5edc" />

Automated trading bot for Polymarket’s BTC (and multi-crypto) **5-minute** and **15-minute** Up/Down markets.  
Fully updated for the new **Chainlink TWAP resolution** that goes live on **August 7, 2026**.

---

## What This Bot Does

The bot continuously monitors Polymarket order books and calculates **liquidity momentum** (buying pressure vs selling pressure).  
It only enters a trade when the momentum signal is strong **and** confirmed by the live Chainlink TWAP price versus the market strike.

This design makes the bot compatible with the new settlement rules and reduces the risk of last-second price manipulation.

---

## Key Features

- Real-time order book liquidity analysis
- Native support for Chainlink 30s / 60s TWAP feeds
- Dual-leg (buy both sides) or single-direction modes
- Automatic detection of the current live market
- Continuous loop that rolls over to the next market every 5 or 15 minutes
- Paper-trading mode for safe testing
- Configurable risk limits and position sizing
- Multi-asset support (BTC, ETH, SOL, XRP…)

---

## How the Strategy Works

<img width="1168" height="784" alt="image" src="https://github.com/user-attachments/assets/80d55248-9817-4cd2-8312-17fa39edaf76" />

1. Detect the current active Up/Down market
2. Download the live order book
3. Calculate Liquidity Momentum Score (Buy liquidity − Sell liquidity)
4. Confirm direction using Chainlink TWAP vs Strike price
5. Execute the trade (directional or dual-leg)
6. Hold until TWAP settlement and redeem winning shares

---

## TWAP Resolution Rules (Official)

<img width="1168" height="784" alt="image" src="https://github.com/user-attachments/assets/8e2dfbf5-14f5-4ab5-a16c-9faf0c7f5d56" />

- **Start date**: August 7, 2026 at 00:00 UTC  
- **Data source**: Chainlink Data Streams + Polymarket RTDS

---

## Dev Support

If you want this kind of bot, please contact to developer via telegram. https://t.me/zenuspmm

## Contribution

We are always welcome to contribute to this trading bot, contact us at any time.
