# Credit Risk: Approval Cutoff

English | [Bahasa Indonesia](README.id.md)

Which loan applications should a lender approve, and what does each score cutoff do to the approval rate, the default rate and profit?

**Tools:** Python (pandas, scikit-learn, matplotlib), Jupyter  
**Data:** [Home Credit Default Risk](https://www.kaggle.com/competitions/home-credit-default-risk), Kaggle, 307,511 loan applications (real, anonymised)

## Findings

On the test set (61,503 applications), approving everyone gives a default rate of 8.1%.

| Cutoff | Approved | Default rate of approved | Defaults turned away | Good clients turned away |
|---|---|---|---|---|
| None | 100% | 8.1% | 0% | 0% |
| 520 | 95.9% | 7.0% | 17.3% | 3.0% |
| **530** | **91.4%** | **6.3%** | **29.0%** | **6.8%** |
| 540 | 84.3% | 5.5% | 42.9% | 13.3% |
| 550 | 74.2% | 4.7% | 57.2% | 23.0% |

- With my profit assumptions (a good loan earns 15% of the amount, a default loses 60%), **530 gives the highest profit, 4.4% more than approving everyone**.
- The best cutoff moves with the loss rate: 520 if a default loses 40%, 540 if it loses 80%.
- The three external scores separate risk best: 16% default in the lowest fifth of score 3, 3% in the highest.
- Younger clients and loans larger than the price of the goods are riskier.
- By income type, working clients default the most (9.6%), pensioners the least (5.4%).

![Default drivers](images/default-drivers.png)

![Cutoff](images/cutoff.png)

## Approach

1. **Data checks:** missing values, a placeholder of 365,243 days employed (55,374 rows, almost all pensioners), 4 rows with gender `XNA`, one income of 117 million.
2. **Features:** 15 features such as external scores, age, years employed, loan to goods price and installment to income. Gender and family status are left out on purpose.
3. **Model:** logistic regression (AUC 0.743, Gini 0.49). Gradient boosting is only slightly better (AUC 0.749), so the simpler model is kept because each weight can be explained.
4. **Score:** 600 points = odds of 50 good to 1 bad, every 20 points doubles the odds.
5. **Cutoff:** approval rate, default rate and profit for cutoffs from 490 to 600.

## Limitations

- Only the application table is used, not credit bureau history or previous applications.
- The data only has approved loans, so the model has never seen clients who were rejected before.
- No application date, so the test set is a random 20% and not a later period.
- Margin and loss rates are assumptions.

## Files

| Path | Content |
|---|---|
| `credit_risk.ipynb` | Full analysis |
| `output/cutoff_table.csv` | Results per cutoff |
| `images/` | Charts |

## How to run

The data is not included in this repo (Kaggle competition rules). Download `application_train.csv` from the competition page and put the zip in `Dataset/`.

```
pip install -r requirements.txt
jupyter notebook credit_risk.ipynb
```

## Author

Reza Luthfi Akbar, [rezaluthfi.space](https://rezaluthfi.space)
