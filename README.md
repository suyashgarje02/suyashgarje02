# Suyash Garje

**Machine learning · Data engineering · Analytics**

Computer Engineering graduate from the University of Mumbai, pursuing **PGCP-BDA at C-DAC Kharghar**. Open to full-time, entry-level roles in Mumbai, Pune and remotely across India.

**[View my project portfolio (PDF)](https://github.com/suyashgarje02/suyashgarje02/blob/main/Suyash-Garje-ML-Data-Portfolio.pdf)** · [Connect on LinkedIn](https://www.linkedin.com/in/suyash-garje/)

## [PowerPulse](https://github.com/CDAC-TEAM-10/PowerPulse) · Predicting energy use and peak overload

For this C-DAC team hackathon, I built the original neural networks in scikit-learn. The team compared them with a variant that used shared preprocessing on the same 20% holdout set.

| Prediction | Metric | My original models | Shared variant |
| --- | --- | ---: | ---: |
| Daily energy use | R² | 0.9716 | **0.9872** |
| Peak overload risk | ROC-AUC | **0.7427** | 0.7344 |

The shared variant predicted energy use more accurately. My original classifier ranked overload risk slightly better on this split. I'd check whether that small advantage holds across folds before choosing a model for alerts.

[Inspect the neural networks](https://github.com/CDAC-TEAM-10/PowerPulse/blob/main/src/models/ann.py#L112-L163) · [Review the experiment and limitations](https://github.com/CDAC-TEAM-10/PowerPulse/blob/main/docs/ANN_COMPARISON.md)

## Data analysis

### [Consumer lending](https://github.com/suyashgarje02/consumer-lending-risk-eda) · How do you avoid counting one applicant several times?

I aggregated previous applications by applicant ID before joining them to the current applications. A one-to-one check guarded against duplicates, and a left join kept people with no prior applications. Previous refusals were associated with more repayment difficulties in this dataset.

[Check the join](https://github.com/suyashgarje02/consumer-lending-risk-eda/blob/main/Consumer_Lending_Risk_Submission_Package/Consumer_Lending_Risk_Analysis.py#L359-L364) · [Read the findings](https://github.com/suyashgarje02/consumer-lending-risk-eda#key-findings)

### [Indian e-commerce](https://github.com/suyashgarje02/indian-ecommerce-eda) · Can we trust the return rate?

I processed **2.03 million rows** in chunks and removed 30,000 exact duplicates. Order status and the return flag conflicted on **32.52%** of the remaining records. I preserved both fields and flagged the return rate as provisional.

[Inspect the duplicate checks](https://github.com/suyashgarje02/indian-ecommerce-eda/blob/main/scripts/data_cleaning.py#L171-L189) · [Read the one-page summary](https://github.com/suyashgarje02/indian-ecommerce-eda/blob/main/reports/executive-summary.pdf)

## In progress

**FraudShield · C-DAC team project**  
My work focuses on exploratory analysis and feature engineering for fraud detection. I've examined transaction types, account balances and class imbalance in simulated PaySim transactions. The team's goal is to detect suspicious UPI payments in real time.

## Tools and learning

- **Analysis** — Python, SQL, pandas, NumPy, scikit-learn, SciPy, statsmodels and Matplotlib
- **Software development** — Git, PostgreSQL and a [stock portfolio tracker](https://github.com/suyashgarje02/stock-portfolio-tracker) built with Spring Boot and React
- **Currently studying** — Model evaluation, ensemble methods, PySpark and Kafka
