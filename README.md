# AK Equity Income System
## Public paper-trading record

A rules-based US equity process: quality equities plus a covered-call income overlay.

Published by Tommy Oliveros.

### Important — please read

This is a **paper-trading record**: simulated results in a broker paper account. It is published for information only. It is **not** an offer, invitation or recommendation to invest or to use any service. Nothing on this page is investment advice or a personal recommendation.

---

## Performance (paper account)

| Metric | Value |
|--------|--------|
| As of | 21 December 2026 |
| Track record start | 21 April 2026 |
| Starting capital | $100,000 |
| Current NAV | $113,248.27 |
| Return since start | +13.25% |
| Peak NAV | $116,845.16 |
| Maximum drawdown (daily closes, broker history) | 7.31% |
| Strategy | Quality equities + covered-call income |

### Track record phases

| Phase | Period | Max drawdown (daily closes) |
|-------|--------|-----------------------------|
| Phase 1 — development | Apr–Aug 2026 | 7.31% (guards still being completed) |
| Phase 2 — full guards | Sep 2026 to present | 5.85% |

Phase 2 is the later period, after most risk controls and exit checks had been built. The phases are shown separately because the system was still being developed during Phase 1.

---

## How the process works (high level)

- **Selection:** defined criteria (growth, profitability, leverage, trend), applied by the operator with a screening script. Exact thresholds are not published.
- **Income:** covered calls on eligible holdings under defined rules.
- **Risk:** each holding is checked daily against defined exit rules; when a rule triggers, the operator exits the position.

This describes a published process. It is not a personal recommendation.

### Anonymised position example (optional)

| Position | Return | Status |
|----------|--------|--------|
| Stock 1–4 | positive (paper) | Active / income rules as applicable |
| Stock 5 | negative (paper) | Exited when multiple exit rules triggered |

Tickers are not published. Stock 5 illustrates process: exit rules applied as designed.

---

## Performance ledger

[strategy_performance_ledger.csv](./strategy_performance_ledger.csv)

- One row per trading day from the broker paper account history  
- No tickers, code or strategy parameters in the public file  
- Drawdown on daily closes only (not intraday)

### Limitations of paper-trading results

- Option trades have been a net cost to date (about -$5.9k realised), mainly from buying back calls after rallies; most returns come from share price gains.
No real money was at risk. Live trading can differ on fills, costs, taxes, slippage, option assignment and market impact. Results do not reflect the pressure of trading real capital. **Past performance is not a reliable indicator of future results.**

--- 

**Contact**  
- Email: ak.quantsystem@proton.me  


---

*Paper track record only. Not an offer or recommendation to invest. Not investment advice. Past performance is not a reliable guide to future results.*
