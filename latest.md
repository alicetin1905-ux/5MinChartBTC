# BTC perpetual – 5m analyse (2026-12-05 20:25 UTC)

**Prijs:** 43 264.2 USDT  |  5m -0.25%  ·  1u +0.11%  ·  4u +1.97%  ·  24u -9.36%

**Technische bias:** bearish (score -5)  |  trend 5m: sterk dalend  |  volatiliteit: normaal

## Indicatoren
- EMA9 / 21 / 50 / 200: 43 276.3 / 43 319.9 / 43 336.0 / 44 016.9
- RSI14: 47.6  ·  MACD-hist: +30.94  ·  Bollinger %B: 0.52 (breedte 1.92%)
- ATR14: 320.2 (0.740% · percentiel 46%)  ·  dag-VWAP: 43 572.5  ·  volume z-score: -0.67
- Hogere tijdframes: 15min: sterk dalend, 1h: sterk dalend
- Scorekaart: -1 EMA9 onder EMA21; -1 prijs onder EMA50; -1 prijs onder EMA200; +1 MACD-histogram positief; -1 prijs onder dag-VWAP; -1 15min-trend sterk dalend; -1 1h-trend sterk dalend

## Niveaus (laatste 24 uur)
- Weerstand: 43 716.3 (1×), 43 890.0 (1×), 44 301.2 (4×)  (24u-high 48 949.1)
- Steun: 43 151.6 (3×), 42 723.1 (2×), 42 306.8 (1×)  (24u-low 40 762.0)

## Futures-context
- Funding rate: +0.0035% per 8u (volgende: 2026-12-06T00:00)
- Premium t.o.v. index: -0.0398%
- Open interest: 31 679 BTC (≈ $1.37 mld)

## Kansverdeling komende candles (Monte Carlo, drift-neutraal)
Verwachte 5m-volatiliteit nu: 0.386% per candle (seizoensfactor dit uur ×0.89); bandkalibratie 50% ×1.17, 90% ×1.26.

| Horizon | 5% | 25% | mediaan | 75% | 95% | gem. beweging |
|---|---|---|---|---|---|---|
| 5m | 42 964.4 | 43 158.8 | 43 262.6 | 43 366.0 | 43 568.8 | ±0.34% |
| 15m | 42 735.6 | 43 081.4 | 43 263.6 | 43 441.3 | 43 785.6 | ±0.57% |
| 30m | 42 517.9 | 43 008.4 | 43 259.9 | 43 516.8 | 44 004.9 | ±0.81% |
| 60m | 42 178.4 | 42 888.3 | 43 257.9 | 43 623.2 | 44 329.6 | ±1.17% |

Kans om binnen 60m te raken: +0.25%: 69%, -0.25%: 70%, +0.5%: 56%, -0.5%: 56%, +1.0%: 34%, -1.0%: 35%, resistance@43716.3: 32%, support@43151.6: 70%

## Richtingsmodel (15 min vooruit)
- Kans op hogere close over 15 min: **49.4%** (ruw model 48.8%, na kalibratie; basisratio 47.9%, n=3000)
- Zwaarste features: r1 (-0.07), bbw (-0.06), volz (-0.06), pctb (+0.05), d_vwap (-0.04)
- Walk-forward backtest (5587 out-of-sample voorspellingen): trefzekerheid 51.6% vs. beste constante gok 52.9%; Brier 0.2498 (muntworp 0.25)
- Bij kans ≥55%/≤45% (33% van de tijd): trefzekerheid 54.8%
- Gem. netto rendement per trade na 0.05% kosten: -0.048% (1863 trades)
- **Oordeel:** geen aantoonbare voorsprong op toeval – richtingskans niet zwaar laten wegen

## Zelflerend: eigen track record & kalibratie
- Eigen richtingsvoorspellingen (sinds 2026-11-13 10:35, 779 live + 1344 teruggespeeld): 2123 getoetst, trefzekerheid 52.0% (aandeel stijgingen 47.7%); Brier ruw 0.2505 → gekalibreerd 0.2497 (muntworp 0.25)
- Bandbreedte 60m getoetst op 2120 voorspellingen: 90%-band raak in 88% (doel 90%), 50%-band 52% (doel 50%)
- Geleerde bandafstanden (in σ): 50% 0.62, 90% 1.82 (candles 0.55/1.71, eigen track record 0.64/1.85 op n=771) → correctie 50%-band ×1.17, 90%-band ×1.26
- Vertrouwen in richtingsmodel: 0.48 (0 = negeren, 1 = ruwe kans klopt)
- Scorebord (laatste 7 dagen, 649 voorspellingen): -0.1% beter dan een naïeve band (WIS 0.532% vs 0.531%); dekking 50% 45%, 90% 89%
- Orderflow-test (8.7 dagen): trefzekerheid 53.5% → 52.3%, Brier 0.2486 → 0.2492: orderflow voegt (nog) niets aantoonbaars toe

_Data: 8640 candles, 2026-11-05T20:30 → 2026-12-05T20:25 UTC. Dit is een statistische analyse, geen financieel advies. 5-minuten bewegingen van BTC zijn grotendeels ruis; gebruik de kansen als bandbreedte, niet als zekerheid._