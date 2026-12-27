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

## RN-2: Cross-sectional FX momentum (2026-12-27)

**Rule fixed before data.** 7 majors (EUR, GBP, JPY, AUD, CHF, CAD, NZD vs USD), 20d
momentum rank, long top-2 / short bottom-2 (equal weight, gross 1.0), weekly Monday
rebalance, 1 pip/side turnover cost, USD-investor returns (USD-base pairs inverted).
Bar: PSR >= 0.95 net of costs, one config, one shot.

**Data.** Yahoo daily closes, 5y, common calendar, n=1298 trading days (~262 weeks).

**Result.** SR = -0.15, PSR = 0.366, maxDD = 10.2%. **FAIL.**
At daily granularity, net of realistic retail costs, cross-sectional FX momentum among
the majors has no edge in this window. Consistent with the November validation (14
single-asset configs, max DSR 0.84): FX majors at daily frequency do not yield a
harvestable trend edge for us. No re-tuning was attempted, by rule.

## RN-3: Volatility regime gating on EURUSD momentum (2026-12-27)

**Rule fixed before data.** Same SMA20/50 long/flat signal; gated variant holds only
when 20d realized vol < its rolling 252d median. Bar: gated PSR >= 0.95 AND gated SR >
plain SR. One shot.

**Result.** Plain: SR = +0.15, PSR = 0.631. Gated: SR = -0.37, PSR = 0.202. **FAIL —
gating made it actively worse.** Filtering to "calm" regimes removed the profitable
trend periods along with the noise. No evidence that vol-gating rescues single-pair
FX momentum.

## RN-4: Ensemble claim — "weak uncorrelated FX can improve a crypto portfolio" (2026-12-27)

**Rule fixed before data.** Reconstruct a proxy crypto-3 momentum series (SMA20/50
long/short, BTC/ETH/SOL equal weight, 10bps/side; rough proxy of the validated
strategy, not the production sizing) and pair it 50/50 with the RN-2 FX series.
Bar: corr < 0.3 AND combined SR > 1.2x crypto-3 SR. One shot.

**Result.** corr = +0.094 (bar passed — FX is genuinely near-uncorrelated with crypto),
SR crypto = +0.53, SR FX = -0.15, SR 50/50 = +0.51 (PSR = 0.878). **FAIL on the
improvement condition.** The diversification property is real, but diversification
dilutes; it cannot manufacture returns from a sleeve that has none. A zero-edge
uncorrelated strategy is still a zero-edge strategy.

## Summary of the 2026-12-27 FX block

Three pre-registered one-shots, three clean failures, zero re-tuning. The FX bench is
not "undertrained" — it is empty because nothing has earned a seat. Crypto-3 remains
the only validated strategy. Next legitimate step for FX, if ever: none identified at
daily granularity; anything further would be trial-spending unless a structurally
different mechanism (not a parameter variant) is proposed first.
