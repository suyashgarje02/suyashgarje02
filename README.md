# Suyash Garje

**Machine learning · Data engineering · Analytics**

I'm a Computer Engineering graduate from the University of Mumbai, pursuing **PGCP-BDA at C-DAC Kharghar**. I work with Python and SQL to investigate data quality and build features from transaction histories.

I'm looking for a **full-time, entry-level role in India**. [Connect with me on LinkedIn](https://www.linkedin.com/in/suyash-garje/)

## Selected projects

### [PowerPulse · Predicting building energy use and peak overload](https://github.com/CDAC-TEAM-10/PowerPulse)

For this C-DAC team hackathon, I worked on the original neural network models. I used scikit-learn’s MLPRegressor to predict daily energy use and MLPClassifier to estimate the probability of peak overload. Both pipelines use feature scaling and early stopping.

On the **20% holdout set**, the original models achieved **R² of 0.9716** for energy use and **ROC-AUC of 0.7427** for overload risk.

[View the neural network code](https://github.com/CDAC-TEAM-10/PowerPulse/blob/main/src/models/ann.py) · [Compare holdout results](https://github.com/CDAC-TEAM-10/PowerPulse/blob/main/docs/ANN_COMPARISON.md)

### [Indian e-commerce · Can we trust the reported return rate?](https://github.com/suyashgarje02/indian-ecommerce-eda)

After removing 30,000 exact duplicates from **2.03 million rows**, I found that the order status and return flag disagreed on **650,413 records (32.52%)**. I kept both fields and documented why the return rate should be treated as provisional.

The Python script checks for duplicates across file chunks. It keeps distinct rows that share a transaction ID so they can be investigated separately.

[Read the one-page summary](https://github.com/suyashgarje02/indian-ecommerce-eda/blob/main/reports/executive-summary.pdf) · [Inspect the cleaning code](https://github.com/suyashgarje02/indian-ecommerce-eda/blob/main/scripts/data_cleaning.py)

### [Consumer lending · What does prior loan history tell us?](https://github.com/suyashgarje02/consumer-lending-risk-eda)

I calculated approval and refusal rates per applicant before joining loan history to applicant records. A one-to-one check on the join protects against counting a person multiple times.

Applicants with previous refusals had a higher rate of repayment difficulties in this dataset. I also examined missing credit scores and used statistical tests to compare groups.

[Explore the analysis code](https://github.com/suyashgarje02/consumer-lending-risk-eda/blob/main/Consumer_Lending_Risk_Submission_Package/Consumer_Lending_Risk_Analysis.py) · [Review the findings](https://github.com/suyashgarje02/consumer-lending-risk-eda#key-findings)

## In progress

**FraudShield · C-DAC team project**  
Our team is exploring real-time UPI fraud detection using simulated PaySim transactions. My contribution focuses on exploratory analysis and feature engineering. I've examined transaction types, account balances and the imbalance between fraudulent and legitimate payments.

## Tools and learning

- **Analysis** — Python, SQL, pandas, NumPy, scikit-learn, SciPy, statsmodels and Matplotlib
- **Software development** — Git, PostgreSQL and a [stock portfolio tracker](https://github.com/suyashgarje02/stock-portfolio-tracker) built with Spring Boot and React
- **Currently studying** — Model evaluation, ensemble methods, PySpark and Kafka
