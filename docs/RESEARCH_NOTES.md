# Research Notes

Pre-registered one-shot studies. Rules fixed before data. Zero authority — a note here is a measurement, not a strategy.

## RN-1: "Weekend crypto leads Monday ETF/FX opens" (2026-12-27)

**Origin.** Hypothesis read by the operator: crypto moves over the weekend while ETFs and
forex are closed; when those markets reopen Monday, they "catch up" in the same direction.
Question: is the relationship real, and is any of it tradeable?

**Rule fixed before any data was fetched.** Weekend BTC return (Friday close -> Sunday
close, UTC) vs Monday legs of SPY and EURUSD. Bar: n >= 100 Mondays AND |t| >= 2.
Verdict options fixed in advance: pass -> design a shadow experiment; fail -> file as
no-edge. No re-designs after seeing results.

**Data.** SPY and EURUSD=X daily OHLC, Yahoo (5y). BTC daily close: Kraken XBTUSD
(720d, round 1, n=94 — below bar, no verdict issued) then BTC-USD Yahoo 5y (round 2,
data completion of the same test, disclosed). Scripts were throwaway; method documented here.

**Results (round 2, n=233 Mondays):**

| Leg | r | t | n |
|---|---|---|---|
| SPY Monday open gap vs Friday close | +0.308 | **+4.92** | 233 |
| SPY Monday open -> close | -0.060 | -0.92 | 233 |
| EURUSD Monday open -> close | -0.066 | -1.00 | 233 |
| EURUSD Monday gap | +0.046 | +0.69 | 233 |

Round 1 (n=94, Kraken-only window) had shown SPY open->close t=-2.58; with the full
sample this did not survive (t=-0.92). Reported for honesty: small samples manufacture
signals.

**Verdict.**
- The relationship the operator described is REAL: weekend BTC return strongly predicts
  the SPY Monday open gap (t=+4.92, n=233). Crypto does lead the reopen.
- The relationship is NOT tradeable at daily granularity: the entire effect is inside
  the opening gap, i.e. it is the price already catching up before any order can be
  placed. Both post-open (tradeable) legs are null. EURUSD shows nothing on either leg.
- No strategy is proposed. Filed as: real information flow, zero residual edge for us.

**Reading.** This is the cleanest local example of "the market knows what you know":
a strong, statistically robust cross-asset relationship whose existence is precisely
why nothing is left over to harvest from it.
