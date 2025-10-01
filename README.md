# **Analysis of Trader Behavior vs. Market Sentiment**

## **Project Overview**

This project analyzes the relationship between trader performance on the Hyperliquid platform and the overall market sentiment, as measured by the Bitcoin Fear & Greed Index. The objective is to uncover actionable insights and hidden patterns in profitability, trading volume, and trader behavior that can help in developing smarter trading strategies.

---

## **Directory Structure**

The project repository is organized as follows:

```
ds_<your_name>/
│
├── notebook_1.ipynb            # Main Jupyter/Colab notebook with all the Python code for the analysis.
│
├── csv_files/
│   ├── fear_greed_index.csv      # Raw input data for the daily Fear & Greed Index.
│   ├── historical_data.csv       # Raw input data of historical trades from Hyperliquid.
│   └── merged_trader_sentiment.csv # Processed data file after merging the two datasets.
│
├── outputs/
│   ├── pnl_by_sentiment.png      # Chart: Total Closed PnL by Market Sentiment.
│   ├── volume_by_sentiment.png   # Chart: Total Trading Volume by Market Sentiment.
│   └── buy_sell_by_sentiment.png   # Chart: BUY vs. SELL Transaction Count by Sentiment.
│
├── ds_report.pdf                 # Final summarized report with insights and explanations.
│
└── README.md                     # This file.
```

---

## **How to Run the Analysis**

To replicate the analysis, follow these steps:

1.  **Prerequisites:** Ensure you have Python installed with the following libraries:
    * `pandas`
    * `matplotlib`
    * `seaborn`

    You can install them using pip:
    ```bash
    pip install pandas matplotlib seaborn
    ```

2.  **Setup:**
    * Clone this repository to your local machine.
    * Ensure the two initial datasets (`fear_greed_index.csv` and `historical_data.csv`) are present in the `csv_files` directory.

3.  **Execution:**
    * Open and run the `notebook_1.ipynb` file in a Jupyter Notebook, JupyterLab, or Google Colab environment.
    * The script will automatically process the data and save the merged CSV and all chart images to the appropriate directories.

---

## **Summary of Key Findings**

1.  **'Fear' is the Period of Peak Activity and Profitability:**
    * The 'Fear' sentiment period sees the highest trading volume and corresponds to the highest aggregate closed PnL. This suggests that volatility during fearful periods creates significant trading opportunities.

2.  **'Extreme Greed' is for Profit-Taking, Not FOMO:**
    * During periods of 'Extreme Greed', traders show a clear **sell-side bias**. This indicates that smart money is taking profits and selling into market euphoria, not buying in.

3.  **'Extreme Fear' Signals Market Paralysis:**
    * Periods of 'Extreme Fear' are characterized by the lowest trading volume and lowest profitability, suggesting market participants are hesitant to act, leading to a "freeze."