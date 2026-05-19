# Customer Churn & Survival Analysis

A complete end-to-end survival analysis pipeline built on 7,000+ telecom customers to predict churn risk, compute hazard ratios, and identify actionable retention drivers — using statistically rigorous methods from clinical survival analysis applied to a business context.

---

## What This Project Does

Most churn models treat churn as a binary yes/no classification problem. This project takes a different approach — it asks **when** a customer is likely to churn, not just **if**. That distinction matters for businesses that want to intervene early, before a customer is already gone.

Using Kaplan–Meier survival estimators and Cox Proportional Hazards regression, this project:
- Estimates survival probability curves for different customer segments
- Quantifies how specific factors (fiber optic usage, tech support, online security) affect churn hazard
- Validates model assumptions and corrects for violations
- Translates statistical findings into concrete retention recommendations

---

## Key Results

| Finding | Detail |
|---|---|
| Fiber Optic users | 17% higher churn hazard than DSL users |
| Tech Support subscription | Reduces churn hazard by up to 31% |
| Online Security subscription | Comparable hazard reduction to Tech Support |
| Model validation | Proportional Hazards violations addressed via stratification |

---

## Tech Stack

| Tool | Purpose |
|---|---|
| Python | Core language |
| Pandas | Data loading, cleaning, feature engineering |
| NumPy | Numerical operations |
| Lifelines | Kaplan–Meier estimator, Cox PH model, log-rank tests |
| Matplotlib | Survival curve plotting |
| Seaborn | Distribution and correlation visualizations |
| Jupyter Notebook | Analysis and documentation |

---

## Project Structure

```
customer-survival-analysis/
│
├── data/
│   └── telco_customers.csv          # Raw dataset (7,043 customers)
│
├── notebooks/
│   └── survival_analysis.ipynb      # Full analysis with commentary
│
├── outputs/
│   ├── survival_curves.png          # KM curves by segment
│   ├── hazard_ratios.png            # Cox PH hazard ratio forest plot
│   └── retention_insights.md        # Business recommendations
│
├── requirements.txt
└── README.md
```

---

## How to Run

```bash
# Clone the repo
git clone https://github.com/govindsinghtanwar/customer-survival-analysis
cd customer-survival-analysis

# Install dependencies
pip install -r requirements.txt

# Launch notebook
jupyter notebook notebooks/survival_analysis.ipynb
```

---

## Methodology

### 1. Data Preparation
The dataset contains right-censored data — customers who did not churn by the observation end date are not failures, they are censored. Standard classification models ignore this distinction. Survival analysis handles it correctly.

Features engineered:
- `tenure_months` — time each customer has been active (the survival time variable)
- `churned` — binary event indicator (1 = churned, 0 = censored)
- Billing and contract-type features used as covariates in Cox model

### 2. Kaplan–Meier Estimation
Non-parametric survival curves computed for key segments:
- By internet service type (Fiber Optic vs DSL vs No service)
- By contract type (Month-to-month vs One year vs Two year)
- Log-rank tests used to assess whether segment differences are statistically significant

### 3. Cox Proportional Hazards Model
Semi-parametric regression model that estimates the effect of multiple covariates on hazard simultaneously. Key outputs:
- Hazard Ratios (HR > 1 = higher risk, HR < 1 = protective)
- 95% confidence intervals for each covariate
- p-values for significance testing

### 4. Assumption Validation
The Proportional Hazards assumption (hazard ratio between groups is constant over time) was tested using Schoenfeld residuals. Variables violating the assumption were handled via stratification — keeping the model valid.

---

## Business Interpretation

The model answers a practical question a retention team would ask: **which customers should we target first, and with what intervention?**

- Fiber Optic customers are your highest-risk segment — proactive outreach at month 6–12 of tenure is the optimal intervention window
- Tech Support and Online Security add-ons are protective — bundling these early in the customer lifecycle reduces long-term churn hazard
- Month-to-month contract customers show sharp early drop-off in survival — incentivising annual contracts at onboarding has measurable churn impact

---

## What I Learned

- How to handle right-censored data correctly — a common mistake in standard ML churn models
- The difference between classification-based churn prediction and time-to-event modelling
- How to validate and fix statistical model assumptions before drawing conclusions
- Translating hazard ratios into plain-language business recommendations

---

