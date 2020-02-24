# Introduction
In Telecommunication Industry, the cost of attracting new customers may be substantially higher than that of keeping the existing one. It is crucial to build a system to predict the probability of customer churn. It’s also important to find which customer segments have high value and therefore develop marketing strategy targeting those segments of customers. 

# Objectives
My approach to this project is to use different machine learning algorithms to predict customers' monthly revenue and possibility of churn. Then select features which matter the most to analyze to find way to minimize churn risk. 

# Data Set Structure
The database provides the following information: 
Call related features:
MonthlyMinutes, RoamingCalls, OverageMinutes, DroppedCalls …

Account information:
MonthlyRevenue, TotalRecurringCharge, MonthInService …

Demography information:
AgeHH1, AgeHH2, IncomeGroup… 

The dataset consists a total of 71,047 records and 58 attributes. 

![](https://github.com/louislau66/Telecom_Customer_Churn_SAS/blob/master/image/Picture1.png)
![](https://github.com/louislau66/Telecom_Customer_Churn_SAS/blob/master/image/Picture2.png)

# Data Preparation
Only a small percentage (<0.7%) of values are missing from MonthlyRevenue, MonthlyMinutes, TotalRecurringCharge, DirectorAssistedCalls, OverageMinutes, RoamingCalls, PercChangeMinutes and PercChangeRevenues, I will  delete corresponding records. 
There are 20000 unknown values in Churn status. I will use 'Where' condition to filter out these unknown values.
After data cleaning. Dataset has been divided into Train and Test sets at 70:30 ratio. Both data sets are standarlized (0,1) for logistic regression.  SAS automatically converts all categorical variables into dummy variables. 

![](https://github.com/louislau66/Telecom_Customer_Churn_SAS/blob/master/image/Picture3.png)
![](https://github.com/louislau66/Telecom_Customer_Churn_SAS/blob/master/image/Picture4.png)

# Study Framework:  Step 1– Set Targets
Phase I: 
Build a Linear Regression model with train dataset to predict Monthly Revenue of  customers. Then evaluate model accuracy with test dataset. 
Phase II:
Build a Logistic Regression model to predict customer churn.  

# Hypotheses
* Customers with higher credit rating can afford higher monthly fee. And consequently were more valuable than customer with lower credit rating.
* Customers with professional job contributed more to our revenue
* There was an association between Monthly Revenue, Roaming minutes and Overage minutes

# Linear Regression - Correlation
MonthlyRevenue is linearly correlated with OverageMinutes, RoamingCalls, TotalREcurringCharge and MonthlyMinutes. 
![](https://github.com/louislau66/Telecom_Customer_Churn_SAS/blob/master/image/Picture5.png)

# Linear Regression -Model
From the R-square and Adjusted R-Square diagrams, we can see OverageMinutes, TotalRecurringCharge and Roaming Calls can predict target with a R score of 0.9132. When we add more features, the R square does not increase too much. I will use these 3 features to build prediction model.
Predict=3.89336+0.83487*TotalRecurringCharge+0.30791*OverageMinutes+1.00814* RoamingCalls

![](https://github.com/louislau66/Telecom_Customer_Churn_SAS/blob/master/image/Picture6.png)
![](https://github.com/louislau66/Telecom_Customer_Churn_SAS/blob/master/image/Picture7.png)
![](https://github.com/louislau66/Telecom_Customer_Churn_SAS/blob/master/image/Picture8.png)

# Linear Regression – Model Performance
When test with test data, the prediction is pretty good.  (Correlation between prediction and test is 0.93767)
![](https://github.com/louislau66/Telecom_Customer_Churn_SAS/blob/master/image/Picture9.png)
![](https://github.com/louislau66/Telecom_Customer_Churn_SAS/blob/master/image/Picture10.png)

# Study Framework: Step 2 – Monthly Revenue related features
The study framework has been updated accordingly. Now we will run logistic regression see top features affecting customer churn. 

![](https://github.com/louislau66/Telecom_Customer_Churn_SAS/blob/master/image/Picture11.png)

# Logistic Regression – Model
According the result of logistic regression, these features affected the customer churn.
![](https://github.com/louislau66/Telecom_Customer_Churn_SAS/blob/master/image/Picture12.png)

We choose features with high Odds ratio for further analysis to see the impact to churn:
* MonthsInService
* AgeHH1 / AgeHH2
* CurrentEquipmentDays
* HandsetRefurbished
* MadeCallToRetentionTeam
* CreditRating Low vs Lowest
![](https://github.com/louislau66/Telecom_Customer_Churn_SAS/blob/master/image/Picture13.png)

# Study Framework – Step 3: Churn related features
This is final study framework updated with Logistic Regression result:
[](https://github.com/louislau66/Telecom_Customer_Churn_SAS/blob/master/image/Picture14.png)

# Churn Ratio
From the pie chart of churn ratio, we can observe almost 1/3 of customers left us.
![](https://github.com/louislau66/Telecom_Customer_Churn_SAS/blob/master/image/Picture15.png)

# The role of Retention Call
The feature of MadeCAllToRetentionTeam has a high Odds ratio of 2.00. We can observe there was a 15% percent drop of churn ratio if customers choose to call Retention Team. 
![](https://github.com/louislau66/Telecom_Customer_Churn_SAS/blob/master/image/Picture16.png)

We can also observe a huge churn ratio drop when Retention team called customers to provide retentions offers. Retention call is a very efficient way to reduce the churn risk. But it's not feasible to call every customers to provide retention offers. Questions remain to be answered：
* When to call?
* Who to call?
* What to offer?
![](https://github.com/louislau66/Telecom_Customer_Churn_SAS/blob/master/image/Picture17.png)

# When to call – Months In Service
Month 11 and 12 have highest churn ratio among the months in service. We should start retention effort proximately 10.5 in service month to achieve the best result.
![](https://github.com/louislau66/Telecom_Customer_Churn_SAS/blob/master/image/Picture18.png)

# Who to call – Credit Rating
* Customers in low credit rating segment represent 12.7% of our customers. This segment has the lowest churn rate and the highest average Monthly revenue. 
* Customers in Highest & High credit rating segment contributed lower than average Monthly revenue. 
![](https://github.com/louislau66/Telecom_Customer_Churn_SAS/blob/master/image/Picture19.png)
![](https://github.com/louislau66/Telecom_Customer_Churn_SAS/blob/master/image/Picture20.png)

# Who to call – Occupation
We need better customer segmentation to understand customers behaviour because 73.32% of customers the occupation have been marked as 'other'.  
![](https://github.com/louislau66/Telecom_Customer_Churn_SAS/blob/master/image/Picture24.png)

* High Priority: Homemaker & Student (High Churn rate)
![](https://github.com/louislau66/Telecom_Customer_Churn_SAS/blob/master/image/Picture22.png)
* Low Priority: Retired (low Monthly Revenue)
![](https://github.com/louislau66/Telecom_Customer_Churn_SAS/blob/master/image/Picture23.png)

# Who to call – Customer with Refurbished Handsets
Customers using refurbished handsets are more likely to churn
![](https://github.com/louislau66/Telecom_Customer_Churn_SAS/blob/master/image/Picture25.png)

# What to offer – CurrentEquipmentDays vs. Age
According the below diagram, Younger people tend to change devices more frequently. We can provide different retention offers for different age groups, for example:
* Youth: discount towards a new phone
* Senior: discount on monthly bill
![](https://github.com/louislau66/Telecom_Customer_Churn_SAS/blob/master/image/Picture26.png)

# What to offer - Age distribution
Most of customers have age between 30 to 55. 
![](https://github.com/louislau66/Telecom_Customer_Churn_SAS/blob/master/image/Picture27.png)

The primary account holder and second account holder are likely to be couples (within 5 years age difference) or parents and kids. We can provide family discount to attract customers to include their family members. Also make them less likely to churn. 
![](https://github.com/louislau66/Telecom_Customer_Churn_SAS/blob/master/image/Picture29.png)

# Recommendations
* Instead of cold-calling a random set of customers, target customer with one or more the following attributes – use refurbish devices, have low credit score, in service for 10.5 months to 1 year, belongs to Student or Homemaker group
* Start retention effort proximately 1.5 months before customers are one year in service.
* Provide different retention offers to different customer segments to achieve the best result, ex: Device discount for younger customers, Month  fee deduction for older customers
* Provide family plan discount to stimulate customers to include their family members and also make them less willing to leave
* Simplify the process for customer to reach out to our retention team to check retention offers

