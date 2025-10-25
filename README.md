# Sf-rental-analysis
Data analysis of SF rental market (LTR vs. STR)
# San Francisco Rental Strategy Analysis: LTR vs. STR

This project analyzes the financial viability of two primary rental strategies in San Francisco:
1.  **Long-Term Rentals (LTR):** Traditional 12-month leases.
2.  **Short-Term Rentals (STR):** Airbnb-style rentals.

## Business Question
For a property owner in San Francisco, which strategy yields a higher annual revenue?

This analysis is particularly relevant given San Francisco's strict 90-day cap on unhosted short-term rentals, which is factored into the revenue calculation.

## Data Sources
* **Long-Term Rentals:** Zillow Observed Rent Index (ZORI) for SF Zip Codes. (File included in this repo).
* **Short-Term Rentals:** Inside Airbnb 'listings.csv' for San Francisco. (Due to its large size, this file is not in the repo but can be downloaded [from Inside Airbnb](http://insideairbnb.com/get-the-data/)).

## Data Engineering
The public Airbnb dataset does not contain zip codes. I used the `uszipcode` Python library to perform reverse-geocoding, converting each listing's latitude and longitude into a zip code to enable a direct comparison with the Zillow data.

## Key Findings

### 1. Annual Revenue Comparison (STR vs. LTR)
This chart compares the average annual revenue for a traditional Long-Term Rental (green) against a Short-Term Rental (red) capped at 90 days. As the chart shows, LTRs are the clear winner.

![Revenue Comparison](sf_revenue_comparison.png)

### 2. STR Revenue Premium
This chart shows the percentage difference. The analysis of 22 zip codes found that **not a single neighborhood** offered a positive return for STRs when capped at 90 days. The *best* performing zip code still underperformed LTRs by -30.6%.

![Revenue Premium](sf_revenue_premium.png)

## Conclusion
The data is clear: When factoring in San Francisco's 90-day cap on unhosted STRs, a traditional Long-Term Rental (LTR) is **always** the superior financial strategy.

The stability and consistent revenue of an LTR far outweigh the potential (and legally capped) revenue from an STR. This model also does not account for the higher operational costs of STRs (management, cleaning, utilities), which would only strengthen the case for LTRs.

This data-driven insight is critical for any SF property owner and property manager when building a portfolio strategy.

## Tools Used
* **Python:** Pandas, NumPy
* **Data Engineering:** `uszipcode` (for reverse-geocoding)
* **Visualization:** Matplotlib, Seaborn
* **Environment:** Jupyter Notebook
