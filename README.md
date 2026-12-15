# Universal Plus: E-mail Targeting (IB9BW0 Analytics in Practice, Group 7)

This project decides which of Universal Plus's customers should get the **men's e-mail**, the **women's e-mail** or **no e-mail** in the next campaign, so that profit after e-mail costs is as high as possible.

Each e-mail costs £3.50 and each visit is worth about £28 (£93 average spend × 30% margin). An e-mail is only worth sending if it raises a customer's chance of visiting by more than **12.5 percentage points** (£3.50 ÷ £28). We therefore model **uplift**: the extra chance of a visit that each e-mail causes, compared with sending nothing.

## How to run it

Run the notebooks **in this order**, from this folder. Each one reads files the earlier ones create.

| Order | Notebook | Reads | Writes |
|---|---|---|---|
| 1 | `Data cleaning and preparation.ipynb` | `campaign_data.csv` | `X_train.csv`, `X_test.csv`, `y_train.csv`, `y_test.csv` |
| 2 | `Logistic_Regression.ipynb` | the four prepared CSVs | nothing (results shown in the notebook) |
| 2 | `Decision_Tree.ipynb` | the four prepared CSVs | nothing |
| 2 | `Random_Forest.ipynb` | the four prepared CSVs | nothing |
| 3 | `Final_Model_Comparison_and_Next_Campaign.ipynb` | the four prepared CSVs, `campaign_data.csv`, `next_campaign.csv` | `next_campaign_targeting.csv` |

The three model notebooks (step 2) are independent of each other and can run in any order. Use **Kernel → Restart & Run All** in each.

**Requirements:** Python 3 with `pandas`, `numpy`, `matplotlib` and `scikit-learn`. All random steps use `random_state=123`, so results are reproducible.

## The data files

| File | What it is |
|---|---|
| `campaign_data.csv` | The test campaign: 52,000 customers who were sent the men's, women's or no e-mail at random, with whether they visited (`visit`). This is the raw input. |
| `next_campaign.csv` | The 12,000 customers in the next campaign. Same columns, but no `visit` (the outcome is not known yet). |
| `X_train.csv`, `y_train.csv` | Prepared features and outcome for the 70% of customers the models learn from (36,400). |
| `X_test.csv`, `y_test.csv` | Prepared features and outcome for the 30% held back to test the models (15,600). |
| `next_campaign_targeting.csv` | **The final output:** for each next-campaign customer, `Customer_ID`, the recommended e-mail, and the predicted chance of visiting under each option (`p_none`, `p_mens`, `p_womens`). |

## What happens where

### 1. `Data cleaning and preparation.ipynb`
Turns the raw campaign data into clean model inputs (25 features, no missing values).
- **§1 Load and inspect:** structure, duplicates, distributions, and consistency checks (for example that `purchase_segment` exactly matches the `purchase` bands, and that nobody has `spend` above 0 without visiting).
- **§2 Remove columns:** drops `spend` (recorded after the campaign, so it would leak the answer), `purchase_segment` (a copy of `purchase`), `account` (always 1), `employed` (1 for 99.83%) and `Customer_ID`.
- **§3 Missing values:** shows that customers with missing values behave differently, which is why they are kept and flagged rather than dropped.
- **§4 Partitioning:** 70/30 train/test split, stratified by visit and e-mail group together.
- **§5 Imputation:** numeric gaps (`recency`, `age`, `satisfaction_score`) filled with training-set medians plus a 0/1 "was missing" flag; `zip_area` and `channel` get a "Missing" category.
- **§6 Encoding:** `delivery` and `marriage` codes turned into labels, then one-hot encoded with one reference group dropped (No E-Mail, Suburban, Web, home, single); `phone` renamed `phone_registered`.
- **§7 Transformation:** `purchase` log-transformed to reduce its skew.
- **§8 Save:** writes the four prepared CSVs.

### 2. The three model notebooks
`Logistic_Regression.ipynb`, `Decision_Tree.ipynb` and `Random_Forest.ipynb` follow the **same structure**, so they are easy to compare:
1. **Setup and data:** libraries, load the prepared CSVs, and how the model is judged (ROC-AUC, Brier score and profit, not accuracy, because 83.6% of customers do not visit).
2. **Baseline model:** a simple logistic regression, or a tree/forest without limits, to show the starting point and the overfitting problem.
3. **Tuning with 5-fold cross-validation** on the training set only:
   - logistic regression: adds e-mail × customer interaction terms (so the e-mail's effect can differ by customer) and chooses the penalty `C`;
   - decision tree: chooses depth and minimum customers per leaf;
   - random forest: chooses leaf size, depth, features per split, number of trees and split criterion.
4. **The final model:** test-set performance, feature importance, and model-specific reading (coefficients, first splits, tree depth, confusion matrix).
5. **Uplift:** scores every test customer three times (no e-mail, men's, women's), picks the e-mail with the larger uplift if it is above 12.5 points, and checks the predicted uplift against the real lift.
6. **Profit:** profit per customer compared with simple strategies (e-mail nobody, everyone, at random), and the profile of who gets each e-mail.
7. **Summary.**

### 3. `Final_Model_Comparison_and_Next_Campaign.ipynb`
Compares the three models side by side, picks one, and applies it to the next campaign.
- **§2** Rebuilds the three final models with the settings chosen in step 2.
- **§3** Compares them on the test set: ROC curves, calibration, e-mail decisions, profit with 95% bootstrap confidence intervals (1,000 resamples), whether the differences are real, and profit by share of customers e-mailed. **§3.7** chooses the final model (random forest: highest test profit, ROC-AUC as tie-breaker).
- **§4** Prepares `next_campaign.csv` with exactly the same cleaning steps (training medians and columns, `spend` dropped), recommends an e-mail for each of the 12,000 customers, projects the profit, and saves `next_campaign_targeting.csv`.
- **§5** How to measure success in the real campaign (a 10% no-e-mail control group).

## Key results

| | Logistic regression | Decision tree | Random forest |
|---|---|---|---|
| Test ROC-AUC | 0.824 | 0.848 | **0.856** |
| Profit per test customer (95% CI) | £6.29 (5.94–6.62) | £6.35 (6.01–6.67) | **£6.47 (6.15–6.79)** |
| Share of customers e-mailed | 70% | 58% | **53%** |

Random e-mails earn £2.26 per customer. For the next campaign, the random forest recommends 3,664 men's e-mails, 2,661 women's e-mails and no e-mail for 5,675 customers, with a projected profit of about **£77,540**.

Numbers come from the notebooks' saved outputs; re-running them reproduces the same figures.
