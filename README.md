# CreditCardFraud

Credit Card Fraud Detection

Problem
A card issuer wants to flag fraudulent transactions for review. Fraud is very rare (492 of 284,807 transactions, about 0.17%). A missed fraud loses money, while every alert takes effort to check. The goal is to rank transactions by risk and choose an alert threshold that keeps estimated cost low.

Data
ULB credit card fraud dataset: two days of card transactions with Time, Amount, anonymised features V1 to V28 and the label Class (1 = fraud).
Approach
1.	Time-ordered split: first 60% for training, next 20% for validation, last 20% for testing, so the model is judged on later transactions.
2.	Models: logistic regression, random forest and gradient boosting.
3.	Model selection: PR-AUC (average precision) on validation, because accuracy is misleading on rare events.
4.	Threshold: chosen on validation to minimise cost, where each alert costs EUR 5 (assumed) and a missed fraud costs its amount.
5.	Final test: the chosen model and threshold are scored on the test set.
  
Results
Model	Validation PR-AUC
Logistic regression	0.651
Random forest (chosen)	0.766
Gradient boosting	0.733
Test set (56,962 transactions, 75 frauds):
PR-AUC	Precision	Recall	Estimated cost
0.786	0.52	0.79	EUR 3,008 (EUR 7,729 with no model)

Limitations
•	Only two days of data and few fraud cases, so results may not generalise.
•	Anonymised features limit interpretation.
•	The review cost is an assumption, and a review is assumed to always stop the fraud.
•	No deployment or monitoring.
