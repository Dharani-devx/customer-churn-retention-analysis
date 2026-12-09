# Customer Retention & Churn Analysis (Telco)

Future Interns – Data Science & Analytics, Task 2 (2026)

An interactive retention dashboard that answers: who leaves, when, and why.

**Live dashboard:** open `churn_dashboard.html` in any browser (no install needed).

## Key findings
- 7,043 customers, 1,869 churned (26.5%), about $139K monthly revenue lost.
- Month-to-month contracts churn at 43%, two-year contracts at 3%.
- Customers in their first 12 months churn at 47%, after 4 years only 10%.
- Fiber optic (42%) and electronic-check payers (45%) churn most.
- No tech support or online security: 42% churn, with them: 15%.
- Top stated reasons: competitor offers, support attitude, network and price.

## What is inside
- Dot view: every customer as a dot, regrouped by contract, internet, payment, tenure and more.
- Retention curves (Kaplan-Meier) by segment, with month 12 and month 36 retention.
- Churn reasons grouped into themes.
- Retention simulator: move month-to-month customers to 1-year contracts and see customers and revenue saved.
- Data-driven recommendations.

## Files
- `churn_dashboard.html` – the dashboard
- `Telco_customer_churn.xlsx` – dataset (IBM Telco customer churn)
- `README.md` – this file

## Tools
Python (pandas) for cleaning and survival curves, HTML/JavaScript for the dashboard.

## Notes
The dataset has no signup date, so cohorts are built from tenure band and contract type.
