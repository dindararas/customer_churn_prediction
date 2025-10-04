# 👥 Customer Churn Prediction
## 💹 PROJECT OVERVIEW
Customer churn is defined as the proportion of customers that chooses to discontinue using a company's products or services— or in other words, they are no longer a customer. Customer churn is a common problem across businesses in many sectors, including financial institutions. Thus, its prediction becomes important to minimize risk of losses. This project aims to understand factors influencing customer churn, make prediction model, and give business recommendations based on the prediction model with bank dataset

## 📊 DATASET OVERVIEW
Dataset can be found in this repository. Dataset contains information about customer demographic, financial condition, and transaction activities. Here is the detailed information about each feature in the dataset

**Customer Information**
* `user_id`: customer account number.
* `attrition_flag`: customer status (Existing and Attrited).
* `customer_age` : age of the customer.
* `gender`: gender of customer (M for male and F for female).
* `dependent_count`: number of dependents of customers.
* `education_level`: customer education level (Uneducated, High School, Graduate, College, Post-Graduate, Doctorate, and Unknown).
* `marital_status`: customer's marital status (Single, Married, Divorced, and Unknown).
* `income_category`: customer income interval category (Less than 40K USD, 40K-60k USD, 60K-80K USD, 80K-120K USD, 120K + USD, and Unknown).
* `card_category`: type of card used (Blue, Silver, Gold, and Platinum).
months_on_book: period of being a customer (in months).

**Customer's Activity**
* `months_on_book`: how many months they've been a customer.
* `total_relationship_count`: the number of products used by customers in the bank.
* `months_inactive_12_mon`: period of inactivity for the last 12 months.
* `contacts_count_12_mon`: the number of interactions between the bank and the customer in the last 12 months.
* `credit_limit`: credit card transaction nominal limit in one period.
* `total_revolving_bal`: total funds used in one period.
* `avg_open_to_buy`: the difference between the credit limit set for the cardholder's account and the current balance.
* `total_amt_chng_q4_q1`: increase in customer transaction nominal between quarter 4 and quarter 1.
* `total_trans_amt`: total nominal transaction in the last 12 months.
* `total_trans_ct`: the number of transactions in the last 12 months.
* `total_ct_chng_q4_q1`: the number of customer transactions increased between quarter 4 and quarter 1.
* `avg_utilization_ratio`: percentage of credit card usage.

## 🤖 PREDICTION MODEL
### Model Comparison
<img width="319" height="148" alt="image" src="https://github.com/user-attachments/assets/d63eefc8-de86-4145-9e0c-4af999cc7c91" />

**Insight** : It can be seen that XGBoost performs the best among all the models.

### Hyperparameter Tuning
<img width="167" height="149" alt="image" src="https://github.com/user-attachments/assets/61fcd9f6-8c4e-4379-b999-8b56def81bb8" />

**Insight** : XGBoost has a slight worse performance on testing data after hyperparameter tuning. This suggests that defaults parameters is better in model generalization

### Model Interpretability
<img width="889" height="568" alt="image" src="https://github.com/user-attachments/assets/66760a41-3a27-46c6-b748-715d49e659f1" />

Here are the features importance from XGBoost model's prediction :
* `total_trans_ct` : **this feature has the highest importance (+3.27) in XGBoost model for predicting customer churn.** This suggests that the bank needs to pay attention on the number of transactions in the last 12 months where a higher number of transactions is associated with a higher probability of churn. **This could be related to customer dissatisfaction, so the bank can improve their customer services**
* `log_total_trans_amt` : logaritmic version of `total_trans_amt` ranked second for the highest importance (+2.29). This indicates that both transaction frequency and transaction amounts over the last 12 months highly influence customer churn
* `total_revolving_bal` : total funds used in one period is also an important predictor
* `log_total_amt_chng_q4_q1`, `log_total_ct_chng_q4_q1`, `total_relationship_count`, `months_inactive_12_mon`, `customer_age`, `contacts_count_12_mon` : these features have importances of below +1.00. This indicates that these features are weak predictors
* remaining features : other features have very small importance. Even when combined, their total contribution only adds up to +1.24

## ✍ BUSINESS RECOMMENDATIONS
To minimize the risk of churned customers, the bank needs to take actions on the interventions. Here are some recommendations that can be done :
1. Improve the quality of bank services by collecting customers' feedbacks. This way can help the bank identifying main churn reasons of their customers, then the bank can implement better strategis in improving their services

2. Identify and analyze at-risk customers by leveraging prediction model. By using the model, the bank can implement intervention strategies on customers who are at risk of leaving the bank

3. Develop tailored offers and incentives for at-risk customers to address their specific needs and prevent churn

4. Implement loyalty programs for long-term and loyal customers

5. Engage actively with customers to make customers feel valued and appreciated by the bank
