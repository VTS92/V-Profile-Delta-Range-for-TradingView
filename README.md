# V-Profile Delta Range — Rolling Delta Profile & Institutional Cluster Detector

**Pine Script v6 | TradingView | Public Release 2026 — Open Source**

Range-based volume-profile and CVD engine combining anchored VWAP, multi-deviation bands, per-price-level delta and Z-score order-flow shock detection.

Built and used daily in live trading. Part of the V-Suite — works best combined with the [V-Profile Matrix](https://github.com/VTS92/V-Profile-Matrix-for-TradingView), the [V-Sessions](https://github.com/VTS92/V-Sessions-for-TradingView) and the [V-Cumulative Delta](https://github.com/VTS92/V-Cumulative-Delta-for-TradingView).

---

## What it does

**Rolling Profile (Volume or CVD mode)**
- Unlike a session-anchored profile, V-Profile Delta Range builds its distribution over a fixed, configurable lookback window — always showing the most recent price/volume structure regardless of session boundaries
- Two display modes: **Standard** (raw traded volume per price row) or **CVD** (net buy/sell delta per price row), each rendered as a horizontal heatmap next to the price
- Automatically marks the row-level Point of Control (POC) within the active lookback window

**VWAP & Deviation Bands**
- Anchored VWAP (Daily / Week / Month / Quarter / Year) with 3 configurable standard-deviation bands, used as the reference structure for the cluster detector below

**Institutional Z-Score & Cluster Analysis**
- Flags bars where volume is a statistical outlier (Z-score above a configurable threshold) *and* the bar's true range is expanded relative to its recent average — filtering out ordinary noisy bars
- Cross-references these outlier bars against the VWAP deviation bands and price direction to classify order-flow "shocks" into three escalating conviction levels:
  - **Level 1 — Delta Alert**: an isolated statistically significant bar
  - **Level 2 — Cluster Pressure**: a short sequence of aligned outlier bars
  - **Level 3 — Shock Order Flow**: a high-conviction cluster at a VWAP deviation extreme
- Each level is plotted with a distinct marker (diamond / small circle / large circle) directly on the chart, colour-coded by delta direction

**Heatmap Bubbles**
- Optional visual bubbles (buy/sell / absorption-iceberg) overlaid on price to make institutional clusters immediately visible without reading the dashboard

---

## Screenshots

![V-Profile Delta Range Overview](Screenshot1.png) 
![V-Profile Delta Range Detail](Screenshot2.png)

---

## Source Code

The full Pine Script v6 source is included in this repository: [`V-Profile-Delta-Range.pine`](V-Profile-Delta-Range.pine). Licensed under [MIT](LICENSE) — free to use, modify and redistribute.

---

## How to use

1. Open TradingView and go to **Pine Editor**
2. Paste the contents of `V-Profile-Delta-Range.pine`
3. Click **Add to chart**
4. Choose **Profile Mode** (Standard / CVD / Disable) and set the **Lookback Range**
5. Configure the **VWAP Anchor Period** and **Z-Score Threshold** under VWAP & Market Structure to tune cluster sensitivity

---

## Part of the V-Suite

- **[V-Profile Matrix](https://github.com/VTS92/V-Profile-Matrix-for-TradingView)** — session-anchored volume profile with ATR-filtered Fair Value Gap detection and Power Score
- **[V-Sessions](https://github.com/VTS92/V-Sessions-for-TradingView)** — multi-session mapping with per-session POC, LVN and mitigation tracking
- **[V-Cumulative Delta](https://github.com/VTS92/V-Cumulative-Delta-for-TradingView)** — cumulative volume delta with order-flow regime detection and VWAP divergence

**How they fit together:** V-Profile Delta Range gives a rolling, session-independent read of where volume and delta concentrated recently and flags institutional-size clusters as they form — complementing the session- and day-anchored views from the rest of the suite.

---

## Author

**Vito Santarsiero** — Trading Platform Operations Specialist | CISI IOC Candidate | London, UK

[LinkedIn](https://linkedin.com/in/vito-santarsiero) · [V-Profile Matrix](https://github.com/VTS92/V-Profile-Matrix-for-TradingView) · [V-Sessions](https://github.com/VTS92/V-Sessions-for-TradingView) · [V-Cumulative Delta](https://github.com/VTS92/V-Cumulative-Delta-for-TradingView)

## License

MIT — see [LICENSE](LICENSE).
