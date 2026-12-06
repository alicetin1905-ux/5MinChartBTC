# BTC perpetual – 5m analyse (2026-12-06 16:25 UTC)

**Prijs:** 46 730.0 USDT  |  5m -0.13%  ·  1u -0.01%  ·  4u +2.11%  ·  24u +10.14%

**Technische bias:** bullish (score +8)  |  trend 5m: sterk stijgend  |  volatiliteit: normaal

## Indicatoren
- EMA9 / 21 / 50 / 200: 46 615.6 / 46 469.2 / 46 149.7 / 44 997.3
- RSI14: 60.0  ·  MACD-hist: +15.18  ·  Bollinger %B: 0.75 (breedte 2.65%)
- ATR14: 261.9 (0.560% · percentiel 25%)  ·  dag-VWAP: 45 245.3  ·  volume z-score: -0.55
- Hogere tijdframes: 15min: sterk stijgend, 1h: stijgend
- Scorekaart: +1 EMA9 boven EMA21; +1 prijs boven EMA50; +1 prijs boven EMA200; +1 MACD-histogram positief; +1 prijs boven dag-VWAP; +1 RSI bullish zone; +1 15min-trend sterk stijgend; +1 1h-trend stijgend

## Niveaus (laatste 24 uur)
- Weerstand: 46 946.8 (1×), 47 288.0 (1×)  (24u-high 47 288.0)
- Steun: 46 486.7 (1×), 45 708.6 (2×), 45 379.9 (1×)  (24u-low 42 170.5)

## Futures-context
- Funding rate: -0.0053% per 8u (volgende: 2026-12-07T00:00)
- Premium t.o.v. index: -0.0786%
- Open interest: 30 674 BTC (≈ $1.44 mld)

## Kansverdeling komende candles (Monte Carlo, drift-neutraal)
Verwachte 5m-volatiliteit nu: 0.340% per candle (seizoensfactor dit uur ×0.93); bandkalibratie 50% ×1.18, 90% ×1.27.

| Horizon | 5% | 25% | mediaan | 75% | 95% | gem. beweging |
|---|---|---|---|---|---|---|
| 5m | 46 446.0 | 46 629.5 | 46 728.9 | 46 827.8 | 47 015.2 | ±0.29% |
| 15m | 46 240.4 | 46 555.3 | 46 727.5 | 46 898.2 | 47 226.6 | ±0.50% |
| 30m | 46 032.1 | 46 482.5 | 46 726.6 | 46 968.6 | 47 428.1 | ±0.70% |
| 60m | 45 634.3 | 46 335.4 | 46 719.1 | 47 096.7 | 47 819.0 | ±1.10% |

Kans om binnen 60m te raken: +0.25%: 69%, -0.25%: 70%, +0.5%: 54%, -0.5%: 56%, +1.0%: 32%, -1.0%: 33%, resistance@46946.8: 56%, support@46486.7: 55%

## Richtingsmodel (15 min vooruit)
- Kans op hogere close over 15 min: **48.1%** (ruw model 45.4%, na kalibratie; basisratio 48.3%, n=3000)
- Zwaarste features: r1 (-0.08), pctb (+0.06), bbw (-0.06), d_vwap (-0.05), volz (-0.04)
- Walk-forward backtest (5587 out-of-sample voorspellingen): trefzekerheid 51.3% vs. beste constante gok 52.5%; Brier 0.2501 (muntworp 0.25)
- Bij kans ≥55%/≤45% (33% van de tijd): trefzekerheid 53.7%
- Gem. netto rendement per trade na 0.05% kosten: -0.055% (1863 trades)
- **Oordeel:** geen aantoonbare voorsprong op toeval – richtingskans niet zwaar laten wegen

## Zelflerend: eigen track record & kalibratie
- Eigen richtingsvoorspellingen (sinds 2026-11-13 10:35, 859 live + 1344 teruggespeeld): 2203 getoetst, trefzekerheid 51.5% (aandeel stijgingen 48.2%); Brier ruw 0.2509 → gekalibreerd 0.2499 (muntworp 0.25)
- Bandbreedte 60m getoetst op 2200 voorspellingen: 90%-band raak in 88% (doel 90%), 50%-band 52% (doel 50%)
- Geleerde bandafstanden (in σ): 50% 0.62, 90% 1.79 (candles 0.56/1.71, eigen track record 0.64/1.81 op n=851) → correctie 50%-band ×1.18, 90%-band ×1.27
- Vertrouwen in richtingsmodel: 0.41 (0 = negeren, 1 = ruwe kans klopt)
- Scorebord (laatste 7 dagen, 672 voorspellingen): +0.6% beter dan een naïeve band (WIS 0.566% vs 0.569%); dekking 50% 45%, 90% 90%
- Orderflow-test (9.5 dagen): trefzekerheid 51.7% → 51.1%, Brier 0.2514 → 0.2522: orderflow voegt (nog) niets aantoonbaars toe

_Data: 8640 candles, 2026-11-06T16:30 → 2026-12-06T16:25 UTC. Dit is een statistische analyse, geen financieel advies. 5-minuten bewegingen van BTC zijn grotendeels ruis; gebruik de kansen als bandbreedte, niet als zekerheid._