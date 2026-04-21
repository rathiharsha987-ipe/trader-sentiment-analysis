## Key Highlight
This project analyzes 200,000+ trading records to understand how market sentiment influences trader behavior, risk-taking, and profitability.

## Objective
Analyze how market sentiment (Fear/Greed) relates to trader behavior and performance on Hyperliquid. Your goal is to uncover patterns that could inform smarter trading strategies.

---

## Methodology
- Cleaned and validated datasets
- Converted timestamps and aligned data at daily level
- Merged trading data with sentiment data
- Created key metrics:
  - Daily PnL
  - Win rate
  - Trade size (risk proxy)
  - Trade frequency
- Performed segmentation:
  - High vs Low risk traders
  - Frequent vs Casual traders
  - Top performers vs others

---

## Key Insights
- Win rates are highest during Extreme Greed (~46%) and lowest during Extreme Fear (~37%)
- Traders take larger positions during Fear but achieve lower performance
- Profitability is driven more by position size than win rate
- Casual traders outperform frequent traders, indicating overtrading reduces profitability
- A small group of traders contributes most of the profits

---

## Strategy Recommendations
- Reduce trade size during Fear periods to manage risk
- Focus on high-quality trades instead of increasing trade frequency
- Use larger positions selectively based on confidence

---

## How to Run

1. Install dependencies: pip install pandas numpy matplotlib seaborn
2. Open the notebook: analysis.ipynb
3. Run all cells

---

## Files Included
- `analysis.ipynb` → Complete analysis
- `outputs/` → Charts and visualizations
- `README.md` → Summary and instructions



