# Trader Performance vs Market Sentiment Analysis

## Setup

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

## How to Run

```bash
jupyter notebook analysis.ipynb
# Run all cells (Cell > Run All)
```

## Project Structure

```
.
├── analysis.ipynb              # Main notebook with all analysis
├── fear_greed_index.csv        # Bitcoin Fear/Greed Index (2018-2025)
├── historical_data.csv         # Hyperliquid trader data (32 accounts, 211K trades)
├── fig1_performance_by_sentiment.png
├── fig2_behavior_by_sentiment.png
├── fig3_segments_by_sentiment.png
├── fig4_insight1_sentiment_vs_pnl.png
├── fig5_insight2_volume_by_sentiment.png
├── fig6_insight3_transitions.png
├── fig7_elbow.png
├── fig8_clusters_pca.png
├── fig9_feature_importance.png
└── README.md
```

## Methodology

1. **Data Preparation**: Merged 2,644 days of Bitcoin sentiment data with 211,218 Hyperliquid trades. Aligned on daily timestamps with 99.99% match rate. Created per-trader daily metrics: PnL, win rate, volume, trade count, long/short ratio, and drawdown.

2. **Analysis**: Compared performance and behavior across Fear/Greed sentiment regimes. Segmented 32 traders by frequency, consistency, and position size. Analyzed sentiment transitions.

3. **Modeling**: KMeans clustering (k=3) for trader archetypes. Random Forest classifier (67.5% CV accuracy) for next-day profitability prediction.

## Key Insights

- Fear days produce higher average PnL ($5,185) than Greed days ($4,144)
- Traders shift to 62.9% long bias during Fear, but only 44.2% during Greed
- High-size traders earn $9,540/day during Fear vs $3,347 during Greed
- Sentiment transitions from Fear to Fear/Neutral yield the best outcomes

## Strategy Recommendations

1. **Contrarian Long Bias During Fear**: Maintain/increase long positions during Fear days with larger sizes
2. **Stay Active During Fear, Selective During Greed**: Increase frequency during Fear to capture dislocations; reduce during Greed
