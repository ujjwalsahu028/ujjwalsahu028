![Ujjwal Sahu — Data Science, Machine Learning and Decision Intelligence](assets/hero-banner.svg)

# Aspiring Data Scientist

I’m **Ujjwal Sahu**. I build models and dashboards around decisions teams have to make with limited time and money. If an analyst can review only 200 payments, how many fraud cases will the queue catch? What will it miss?

[Portfolio](https://ujjwalsahu028.github.io/) · [Featured projects](#featured-projects) · [All repositories](https://github.com/ujjwalsahu028?tab=repositories) · [LinkedIn](https://www.linkedin.com/in/ujjwal-sahu-139041124/)

## About me

My **M.Sc. in Mathematics** shapes how I approach data science. I start by defining the outcome, checking what was knowable at the time of a decision and choosing a baseline. I use Python and SQL to take projects from data validation through statistical analysis, model evaluation and a working interface.

I’m seeking **Data Scientist, Data Analyst, Junior ML Engineer and Risk Analyst** opportunities in Singapore and with international teams.

## Featured projects

These projects use **synthetic data**. The results below describe test sets, sample transactions or hypothetical scenarios. Each project links to its underlying evidence.

### 01 · FraudLens — Payment risk

> **Which 200 payments should an analyst investigate first?**
>
> I compared classifiers on a chronological split and used histogram gradient boosting to rank a holdout of 20,000 payments. The first 200 contained **50 of 467 fraud cases**. That’s **25% precision** but only **10.71% recall**. The remaining 417 cases show the cost of a tight review limit.
>
> `Python` `scikit-learn` `SQLite` `Streamlit`
>
> [Repository](https://github.com/ujjwalsahu028/FraudLens) · [Model card](https://github.com/ujjwalsahu028/FraudLens/blob/main/docs/model_card.md) · [Run locally](https://github.com/ujjwalsahu028/FraudLens#run-locally)

### 02 · SupplyChain — Delivery reliability

> **How long will delivery take, and which shipments might miss their deadline?**
>
> I built dispatch-time features from completed deliveries and evaluated Ridge and logistic regression on November–December shipments. Ridge reduced mean absolute error by **15.5%** against route history, to **8.96 hours**. Of the 100 highest-risk shipments, **58 arrived late**.
>
> `Python` `SQLite` `scikit-learn` `FastAPI` `Streamlit`
>
> [Repository](https://github.com/ujjwalsahu028/SupplyChain) · [Independent audit](https://github.com/ujjwalsahu028/SupplyChain/blob/main/docs/Audit.md) · [Dashboard preview](https://github.com/ujjwalsahu028/SupplyChain/blob/main/docs/dashboard.png)

### 03 · AdSpend Optimizer — Marketing allocation

> **How should a team divide SGD 100,000 across five channels as returns diminish?**
>
> I combined SQL campaign analysis with a constrained allocation model. At the same budget, the optimized mix produced **SGD 13,920 more modeled contribution** than historical shares. The difference depends on assumed response curves and a 40% margin.
>
> `Python` `SQL` `SciPy` `Plotly` `Streamlit`
>
> [Repository](https://github.com/ujjwalsahu028/AdSpend-Optimizer) · [Allocation logic](https://github.com/ujjwalsahu028/AdSpend-Optimizer/blob/main/src/optimization.py) · [Run locally](https://github.com/ujjwalsahu028/AdSpend-Optimizer#run-locally)

### 04 · RetailMind AI — Retail analytics

> **Which products need a stock review, and which customers merit outreach?**
>
> I built a sales dashboard with SQL revenue checks and recency, frequency and monetary value (RFM) segmentation. In a sample of **625 orders**, one keyboard accounted for **25.1% of sales**. That concentration makes it a candidate for a stock coverage review.
>
> `Pandas` `SQLAlchemy` `SQLite` `Plotly` `Streamlit`
>
> [Repository](https://github.com/ujjwalsahu028/RetailMind-AI) · [SQL examples](https://github.com/ujjwalsahu028/RetailMind-AI#sql-examples) · [Live demo](https://retailmind-ai-myja7y7stgymng2bfzlszn.streamlit.app/)

**More work** · [RetentionIQ AI](https://github.com/ujjwalsahu028/RetentionIQ-AI) explores 30-day churn and retention budgets. [FinGuard AI](https://github.com/ujjwalsahu028/FinGuard-AI) combines payment reporting, simulated A/B testing and a read-only analytics assistant.

## Technical skills

| Area | Methods and tools |
|---|---|
| Programming and databases | Python, SQL, SQLite, SQLAlchemy, window functions |
| Analysis and statistics | Pandas, NumPy, cohort analysis, RFM, hypothesis testing |
| Machine learning | scikit-learn, Ridge and logistic regression, random forests, histogram gradient boosting |
| Evaluation and explainability | Temporal validation, precision@K, calibration, permutation importance, drift analysis |
| APIs and deployment | FastAPI, Pydantic, Streamlit, pytest, Ruff, GitHub Actions |
| Visualization and BI | Plotly, Matplotlib, interactive dashboards, KPI reporting |

## My data science workflow

```mermaid
flowchart TB
  subgraph A["01 · Frame the question"]
    direction LR
    P["Business problem"] --> D["Data collection"] --> E["SQL & EDA"]
  end
  subgraph B["02 · Test the model"]
    direction LR
    F["Feature engineering"] --> M["Modeling"] --> V["Validation"]
  end
  subgraph C["03 · Support the decision"]
    direction LR
    I["Decision intelligence"] --> S["Deployment"] --> T["Monitoring"]
  end
  A --> B --> C
  style A fill:#eaf3ff,stroke:#6496ce,color:#102442
  style B fill:#eaf3ff,stroke:#6496ce,color:#102442
  style C fill:#eaf3ff,stroke:#6496ce,color:#102442
  classDef step fill:#ffffff,stroke:#3973b8,color:#102442
  class D,E,F,M,S,T step
  classDef focus fill:#12386a,stroke:#529fff,color:#ffffff
  class P,V,I focus
  linkStyle default stroke:#4382ca,stroke-width:2px
```

## Current learning and projects

I’m studying how to calibrate risk scores when event rates change, evaluate decisions under capacity limits and deploy tested Python models through APIs.

**Planned · CreditIQ** — a credit risk project exploring probability estimates and decision thresholds.

## GitHub activity

Follow my [public repositories by recent updates](https://github.com/ujjwalsahu028?tab=repositories&sort=updated) or inspect the latest checks for [FraudLens](https://github.com/ujjwalsahu028/FraudLens/actions), [SupplyChain](https://github.com/ujjwalsahu028/SupplyChain/actions) and [RetentionIQ AI](https://github.com/ujjwalsahu028/RetentionIQ-AI/actions).

## Contact

[Portfolio](https://ujjwalsahu028.github.io/) · [LinkedIn](https://www.linkedin.com/in/ujjwal-sahu-139041124/) · [GitHub](https://github.com/ujjwalsahu028)
