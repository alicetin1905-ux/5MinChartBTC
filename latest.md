# BTC perpetual – 5m analyse (2026-12-12 03:30 UTC)

**Prijs:** 47 437.9 USDT  |  5m +0.06%  ·  1u +0.05%  ·  4u +1.17%  ·  24u +1.51%

**Technische bias:** bullish (score +6)  |  trend 5m: sterk stijgend  |  volatiliteit: laag

## Indicatoren
- EMA9 / 21 / 50 / 200: 47 409.2 / 47 388.8 / 47 263.1 / 46 961.5
- RSI14: 56.9  ·  MACD-hist: -10.96  ·  Bollinger %B: 0.63 (breedte 0.39%)
- ATR14: 87.8 (0.185% · percentiel 0%)  ·  dag-VWAP: 47 326.2  ·  volume z-score: -0.69
- Hogere tijdframes: 15min: sterk stijgend, 1h: stijgend
- Scorekaart: +1 EMA9 boven EMA21; +1 prijs boven EMA50; +1 prijs boven EMA200; -1 MACD-histogram negatief; +1 prijs boven dag-VWAP; +1 RSI bullish zone; +1 15min-trend sterk stijgend; +1 1h-trend stijgend

## Niveaus (laatste 24 uur)
- Weerstand: 47 497.2 (1×), 47 612.4 (2×)  (24u-high 47 630.0)
- Steun: 47 331.8 (2×), 47 059.7 (7×), 46 904.1 (7×)  (24u-low 45 610.7)

## Futures-context
- Funding rate: -0.0044% per 8u (volgende: 2026-12-12T08:00)
- Premium t.o.v. index: -0.0495%
- Open interest: 31 812 BTC (≈ $1.51 mld)

## Kansverdeling komende candles (Monte Carlo, drift-neutraal)
Verwachte 5m-volatiliteit nu: 0.123% per candle (seizoensfactor dit uur ×1.09); bandkalibratie 50% ×1.08, 90% ×1.15.

| Horizon | 5% | 25% | mediaan | 75% | 95% | gem. beweging |
|---|---|---|---|---|---|---|
| 5m | 47 336.2 | 47 401.1 | 47 438.0 | 47 474.5 | 47 544.3 | ±0.10% |
| 15m | 47 257.4 | 47 374.4 | 47 437.0 | 47 501.2 | 47 620.7 | ±0.18% |
| 30m | 47 187.0 | 47 349.3 | 47 437.9 | 47 526.8 | 47 694.4 | ±0.25% |
| 60m | 47 097.3 | 47 317.0 | 47 438.0 | 47 561.0 | 47 795.7 | ±0.34% |

Kans om binnen 60m te raken: +0.25%: 41%, -0.25%: 41%, +0.5%: 18%, -0.5%: 17%, +1.0%: 3%, -1.0%: 2%, resistance@47497.2: 61%, support@47331.8: 45%

## Richtingsmodel (15 min vooruit)
- Kans op hogere close over 15 min: **49.5%** (ruw model 48.8%, na kalibratie; basisratio 47.0%, n=3000)
- Zwaarste features: r1 (-0.06), bbw (-0.06), r6 (-0.06), volz (-0.05), pctb (+0.03)
- Walk-forward backtest (5587 out-of-sample voorspellingen): trefzekerheid 51.0% vs. beste constante gok 51.8%; Brier 0.2501 (muntworp 0.25)
- Bij kans ≥55%/≤45% (25% van de tijd): trefzekerheid 54.2%
- Gem. netto rendement per trade na 0.05% kosten: -0.062% (1863 trades)
- **Oordeel:** geen aantoonbare voorsprong op toeval – richtingskans niet zwaar laten wegen

## Zelflerend: eigen track record & kalibratie
- Eigen richtingsvoorspellingen (sinds 2026-11-13 10:35, 973 live + 1344 teruggespeeld): 2317 getoetst, trefzekerheid 51.7% (aandeel stijgingen 48.3%); Brier ruw 0.2507 → gekalibreerd 0.2498 (muntworp 0.25)
- Bandbreedte 60m getoetst op 2317 voorspellingen: 90%-band raak in 88% (doel 90%), 50%-band 52% (doel 50%)
- Geleerde bandafstanden (in σ): 50% 0.63, 90% 1.79 (candles 0.55/1.75, eigen track record 0.64/1.80 op n=968) → correctie 50%-band ×1.08, 90%-band ×1.15
- Vertrouwen in richtingsmodel: 0.41 (0 = negeren, 1 = ruwe kans klopt)
- Scorebord (laatste 7 dagen, 330 voorspellingen): +0.9% beter dan een naïeve band (WIS 0.692% vs 0.698%); dekking 50% 50%, 90% 91%
- Orderflow-test (13.2 dagen): trefzekerheid 51.3% → 51.7%, Brier 0.2502 → 0.2496: orderflow verbetert het model out-of-sample

_Data: 8640 candles, 2026-11-12T03:35 → 2026-12-12T03:30 UTC. Dit is een statistische analyse, geen financieel advies. 5-minuten bewegingen van BTC zijn grotendeels ruis; gebruik de kansen als bandbreedte, niet als zekerheid._