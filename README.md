# Predicting Customer Churn in the Australian Electricity Market

**Author:** Furqan Ur Rehman Mohammed · Master of Data Science, Deakin University · [LinkedIn](https://www.linkedin.com/in/furqan-ur-rehman) · [GitHub](https://github.com/furqan3004)
**Tools:** Python · pandas · matplotlib · scikit-learn · XGBoost · Google Colab

---

## The problem

Around **1 in 5** Australian households switch electricity retailer every year. Winning a new customer costs far more than keeping an existing one, so retailers want to know:

> **Which customers are about to leave, why, and who is worth spending money on to keep?**

This project answers that in two parts:

- **Part A: Real market analysis.** Uses official **Australian Energy Regulator (AER)** retail performance data to measure how much churn happens, where, when and why.
- **Part B: Churn prediction.** Builds a customer-level model, **calibrated to the Part A findings**, to predict which customers will leave and pick the most profitable retention strategy.

---

## Key findings

### Part A: Real AER data (2017–2026)

| # | Finding |
|---|---|
| 1 | About **5% of households switch retailer every quarter** (~1 in 5 per year). **Victoria** switches the most (6.4% per quarter), **ACT** the least (3.3%). |
| 2 | Switching **spikes in Jul–Sep**, after the annual 1 July price reset: **+22% in Victoria**, +9% in NSW, but no clear effect in QLD or the ACT. |
| 3 | In competitive markets, **7.6% of households (~470,000)** are still on standard (default) contracts, usually the most expensive option. They are concentrated among **incumbent retailers** (ActewAGL 20.3%, Alinta 16.4%, AGL 9.5%), while challengers have almost none (<2%). |
| 4 | Discount expiries peak in **Apr–Jun**, just **before** the Jul–Sep switching spike, which suggests the chain *discount ends → bill rises → customer switches*. |

### Part B: Prediction model

| # | Finding |
|---|---|
| 5 | **Logistic Regression** caught **59% of churners**, more than **3× the best rule-based baseline** (18%). It matched or beat Random Forest and XGBoost while being far easier to explain. |
| 6 | **"Accuracy" is misleading for churn.** Predicting "nobody leaves" scores 80% accuracy but catches zero churners. |
| 7 | **Maximising profit ≠ catching every churner.** Contacting only the riskiest ~27% of customers earned the most (**+$30k per 5,000 customers**), while contacting everyone **lost $41k**. |
| 8 | The top churn drivers are **short tenure, bill increases and expired discounts**. Retailer type has almost no direct effect. |

---

## Project structure

```
├── AER_Customer_churn_prediction.ipynb   # Full analysis (Steps 0–11)
├── aer_schedule2_q4_2025_26.xlsx         # Real AER retail performance data (Part A)
├── simulated_energy_customers.csv        # Simulated customer dataset (Part B)
└── README.md
```

---

## Method

### Part A: Real market data (AER)

| Step | What I did | Skills |
|---|---|---|
| 0–2 | Loaded and cleaned the AER *Schedule 2* Excel file (19 sheets, messy headers, side-by-side tables) | Data wrangling |
| 3 | Charted quarterly switching rates by state, 2017–2026 | Visualisation |
| 4 | Tested whether switching peaks after the 1 July price reset | Hypothesis testing |
| 5 | Analysed contract types and expired discounts by retailer, excluding non-competitive regions (regional QLD, Tasmania) to isolate the true "loyalty tax" group | Domain analysis, controlling for confounders |

### Part B: Churn prediction

| Step | What I did | Skills |
|---|---|---|
| 6 | Simulated 20,000 customers calibrated to the AER findings | Simulation, domain knowledge |
| 7 | Built "lazy" baselines to set a score to beat | Critical thinking |
| 8–9 | Trained and compared Logistic Regression, Random Forest and XGBoost | Machine learning |
| 10 | Chose the decision cut-off that **maximises profit**, not accuracy | Business value |
| 11 | Explained the model with permutation importance | Explainable AI |

---

## Model results (test set: 5,000 customers)

| Model | Recall | Precision | Accuracy | ROC-AUC |
|---|---|---|---|---|
| Baseline: predict nobody leaves | 0.0% | 0.0% | 80.1% | – |
| Baseline: discount expired = will leave | 18.3% | 53.2% | 80.6% | – |
| **Logistic Regression** | **59.2%** | 31.0% | 65.8% | **0.683** |
| Random Forest | 50.8% | 33.1% | 69.8% | 0.674 |
| XGBoost | 56.0% | 31.3% | 66.8% | 0.677 |

**Profit-based cut-off** (assumptions: customer worth $600, offer costs $50, 35% of contacted churners are saved):

| Strategy | Customers contacted | Churners caught | Profit |
|---|---|---|---|
| Contact everyone | 5,000 | 100% | −$41,260 |
| Cut-off 35% | 3,788 | 88.5% | −$4,600 |
| **Cut-off 55% (best)** | **1,332** | **46.5%** | **+$30,420** |

---

## Business recommendations

1. **Target newer customers whose discount has just expired or whose bill has risen.** These are the strongest churn signals.
2. **Act before 1 July.** Discounts expire in Apr–Jun and switching spikes in Jul–Sep, so retention offers should go out before the price reset.
3. **Focus on Victoria and NSW**, where the July spike is strongest.
4. **Don't contact everyone.** Contacting only the highest-risk ~27% of customers returns the most value.

---

## Data notes and limitations

- **Part A uses real public data** from the AER *Retail energy market performance update, Q4 2025–26* (Schedule 2), published 30 November 2026. A copy is included in this repo (`aer_schedule2_q4_2025_26.xlsx`), and the original is on the [AER website](https://www.aer.gov.au/publications/reports/performance/retail-energy-market-performance-update-april-june-2026-quarter-4-2025-26).
  *Source: AER © Commonwealth of Australia, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Charts and tables in this project are based on AER data.*
- **Part B uses simulated customer data.** Real customer records are private. The simulated data is calibrated to the real AER findings (overall churn rate, state differences, contract mix, expired discounts), but the effect sizes of bill, tenure and complaints are **assumptions**. Model results show the **method**, not real-world performance.
- The AER contract data covers NECF jurisdictions (NSW, QLD, SA, ACT, Tasmania). **Victoria, WA and the NT are not included.** A "customer" means an electricity account (usually one household).
- Expired-benefit data covers only **5 quarters** (Apr 2025 – Jun 2026), so it is treated as a snapshot, not a trend.
- Profit figures rely on **illustrative assumptions**. A real retailer would use its own customer values and offer costs.
- `has_solar` was deliberately simulated with **no effect** on churn, as a check that the model doesn't find patterns that aren't there. It passed (importance ≈ 0).

---

## How to run

1. Open `AER_Customer_churn_prediction.ipynb` in **Google Colab**.
2. Download `aer_schedule2_q4_2025_26.xlsx` from this repo.
3. Run all cells. Step 0 will ask you to upload the Excel file.

---

## Contact

**Furqan Ur Rehman Mohammed**

- LinkedIn: [linkedin.com/in/furqan-ur-rehman](https://www.linkedin.com/in/furqan-ur-rehman)
- GitHub: [furqan3004](https://github.com/furqan3004)
- Email: [mdfurqanjobs@gmail.com](mailto:mdfurqanjobs@gmail.com)
