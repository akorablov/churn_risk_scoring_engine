A small project to predict which telecom customers are about to cancel. The data has 3,333 customers and only about 14% of them left, which ends up shaping most of what the notebook does.

Because of that imbalance I mostly ignored accuracy. A model that says "nobody leaves" is already right 85% of the time and is completely useless. So I looked at how many of the leavers each model actually caught and how often it raised a false alarm. I tried plain logistic regression, a weighted version of it and a random forest. The forest did best: of the 145 customers in the test set who left, it found 110. It also flagged 50 people who stayed and missed 35.

![](figures\04_evaluation.png)

The reasons behind the predictions aren't surprising. Customers who keep calling support are the biggest red flag, then heavy daytime usage and a high monthly bill.

![](figures\06_feature_importance.png)

The data is a lot tidier than anything a real billing system can give and I picked the model using the same test set I report on, so the results are a bit flattering. I also left the cut-off at 0.5 without thinking about what a retention call really costs.

To run it, drop `customer_churn.csv` in the same folder as `predicting_customer_churn.ipynb` and run everything. The charts end up in `figures`.