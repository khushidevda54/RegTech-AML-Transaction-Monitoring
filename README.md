# RegTech-AML-Transaction-Monitoring
AML transaction monitoring using rule-based alerts and Logistic Regression on synthetic data.

Flags suspicious transactions using compliance rules and a Logistic Regression risk score.

**Data:** 1,000 synthetic transactions generated in the notebook, not real customer data.

| Method | Precision | Recall | Evaluated on |
|---|---|---|---|
| Rule-based alerts | 39.1% | 63.4% | All 1,000 transactions |
| Logistic Regression | 39.3% | 71.7% | 300 test transactions |

The rules raised 248 alerts. A person should make the final decision on each alert.

## Tools
Python, NumPy, pandas, scikit-learn, Matplotlib, Seaborn
