# 1 Introduction
In the Telecommunication Industry, the cost of attracting new customers may be substantially higher than that of keeping the existing one. It is crucial to predict the risk of churn and retain those high-value customers.
 

# 2 Objectives
My approach to this project is to use different machine learning algorithms to predict customers' monthly revenue and the possibility of churn. Select features that affect the possibility of churn then analyze them to find ways to minimize the churn risk.

# 3 Data Set Structure
The database consists of the following information: 

_**Call related features:**_
MonthlyMinutes, RoamingCalls, OverageMinutes, DroppedCalls …

_**Account information:**_
MonthlyRevenue, TotalRecurringCharge, MonthInService …

_**Demography information:**_
AgeHH1, AgeHH2, IncomeGroup… 

The dataset consists of a total of 71,047 records and 58 attributes. 

![](https://github.com/louislau66/Telecom_Customer_Churn_SAS/blob/master/image/Picture1.png)
![](https://github.com/louislau66/Telecom_Customer_Churn_SAS/blob/master/image/Picture2.png)

# 4 Data Preparation
Only a small percentage (<0.7%) of data are missing from MonthlyRevenue, MonthlyMinutes, TotalRecurringCharge, DirectorAssistedCalls, OverageMinutes, RoamingCalls, PercChangeMinutes, and PercChangeRevenues. I deleted the corresponding records to avoid analytics bias. There are 20000 ‘NA’ values in Churn. By simply delete all of them we will lose a huge chunk of data in other columns. So, I just used 'Where' condition to filter out unknown values. After data cleaning, the dataset had been divided into Train and Test sets at 70:30 ratio. Both data sets were standardized (0,1) for logistic regression. SAS had automatically converted all categorical variables into dummy variables.

![](https://github.com/louislau66/Telecom_Customer_Churn_SAS/blob/master/image/Picture3.png)
![](https://github.com/louislau66/Telecom_Customer_Churn_SAS/blob/master/image/Picture4.png)

# 5 Study Framework
I first run a Linear Regression with all call features as independent variables to predict the Monthly Revenue. Then I used Logistic Regression to predict the target variable churn. Below is the study framework consisting of all features that had the most impact on Churn. 
![](https://github.com/louislau66/Telecom_Customer_Churn_SAS/blob/master/image/Picture14.png)

# 6 Linear Regression 
## 6.1 Correlation
MonthlyRevenue is linearly correlated with OverageMinutes, RoamingCalls, TotalREcurringCharge and MonthlyMinutes. 
![](https://github.com/louislau66/Telecom_Customer_Churn_SAS/blob/master/image/Picture5.png)

## 6.2 Linear Regression  Model
From the R-square and Adjusted R-Square diagrams, we can see OverageMinutes, TotalRecurringCharge and Roaming Calls predicted target variable Churn with an R-score of 0.9132. The rest features contributed very little to the R square. I will only include the first 3 features in linear model to avoid overfitting issues. 

Predict=3.89336+0.83487*TotalRecurringCharge+0.30791*OverageMinutes+1.00814* RoamingCalls

![](https://github.com/louislau66/Telecom_Customer_Churn_SAS/blob/master/image/Picture6.png)
![](https://github.com/louislau66/Telecom_Customer_Churn_SAS/blob/master/image/Picture7.png)
![](https://github.com/louislau66/Telecom_Customer_Churn_SAS/blob/master/image/Picture8.png)

## 6.3 Linear Regression – Model Performance
When applied the model to the test data set, we observed a correlation score of 0.93767 between actual values and predicted values. The prediction was pretty accurate. 

![](https://github.com/louislau66/Telecom_Customer_Churn_SAS/blob/master/image/Picture9.png)
![](https://github.com/louislau66/Telecom_Customer_Churn_SAS/blob/master/image/Picture10.png)

# 7 Logistic Regression
## 7.1 Logistic Regression Model
According to the result of logistic regression, these features affected the customer churn.
![](https://github.com/louislau66/Telecom_Customer_Churn_SAS/blob/master/image/Picture12.png)

## 7.2 Logistic Regression – Features Selection
The following features have high Odds ratio (or inverse Odds ratio). I will choose them for further analysis:

* MonthsInService
* AgeHH1 / AgeHH2
* CurrentEquipmentDays
* HandsetRefurbished
* MadeCallToRetentionTeam
* CreditRating Low vs Lowest
![](https://github.com/louislau66/Telecom_Customer_Churn_SAS/blob/master/image/Picture13.png)

# 8 Descriptive Analysis
## 8.1 Churn Ratio
![](https://github.com/louislau66/Telecom_Customer_Churn_SAS/blob/master/image/Picture15.png)

## 8.2 The role of Retention Call
The feature of MadeCAllToRetentionTeam has a high Odds ratio of 2.00. We can observe there was indeed a big difference (15% percent) between customers chose to call Retention Team or not.
![](https://github.com/louislau66/Telecom_Customer_Churn_SAS/blob/master/image/Picture16.png)

We can also observe a huge churn ratio drop when the Retention team calls customers to provide retention offers. It appears that retention call is a very efficient way to retain customers. But it's not feasible to call every customer to provide a retention offer. Questions remain to be answered：
* When to call?
* Who to call?
* What to offer?
![](https://github.com/louislau66/Telecom_Customer_Churn_SAS/blob/master/image/Picture17.png)

## 8.3 When to call – Months In Service
Month 11 and 12 have the highest churn ratio among the months in service. We should start retention effort proximately 10.5 in service month to achieve the best result.
![](https://github.com/louislau66/Telecom_Customer_Churn_SAS/blob/master/image/Picture18.png)

## 8.4 Who to call – Credit Rating
* Customers in the low credit rating segment represent 12.7% of our customers. This segment has the lowest churn rate and the highest average monthly revenue. 
* Customers in Highest & High credit rating segment contributed lower than average Monthly revenue. 
![](https://github.com/louislau66/Telecom_Customer_Churn_SAS/blob/master/image/Picture19.png)
![](https://github.com/louislau66/Telecom_Customer_Churn_SAS/blob/master/image/Picture20.png)

## 8.5 Who to call – Occupation
We need a better customer occupation segmentation to study customers’ behavior because 73.32% of customers have been marked as 'other'.
![](https://github.com/louislau66/Telecom_Customer_Churn_SAS/blob/master/image/Picture24.png)

* High Priority: Homemaker & Student (High Churn rate)
![](https://github.com/louislau66/Telecom_Customer_Churn_SAS/blob/master/image/Picture22.png)
* Low Priority: Retired (low Monthly Revenue)
![](https://github.com/louislau66/Telecom_Customer_Churn_SAS/blob/master/image/Picture23.png)

## 8.6 Who to call – Customer with Refurbished Handsets
Customers using refurbished handsets are more likely to churn
![](https://github.com/louislau66/Telecom_Customer_Churn_SAS/blob/master/image/Picture25.png)

## 8.7 What to offer – CurrentEquipmentDays vs. Age
According to the below diagram, young people tend to change their devices more frequently. We can consider to provide different retention offers to different age groups, for example:
* Youth: discount towards a new phone
* Senior: discount on the monthly bill
![](https://github.com/louislau66/Telecom_Customer_Churn_SAS/blob/master/image/Picture26.png)

## 8.8 What to offer - Age distribution
Most customers’ age are between 30 to 55. The primary account holder and second account holder are likely to be couples (within 5 years’ age difference) or parents and kids. We can consider providing family discounts to attract customers to include their family members. Also, this will make them less likely to churn.

![](https://github.com/louislau66/Telecom_Customer_Churn_SAS/blob/master/image/Picture27.png)
![](https://github.com/louislau66/Telecom_Customer_Churn_SAS/blob/master/image/Picture29.png)

# 9 Recommendations
* Instead of cold-calling a random set of customers, target customer with one or more the following attributes – use refurbish devices, have a low credit score, in service for 10.5 months to 1 year, belongs to Student or Homemaker group
* Start retention effort proximately 1.5 months before customers are one year in service.
* Provide different retention offers to different customer segments to achieve the best result, ex: Device discount for younger customers, Month  fee deduction for older customers
* Provide family plan discount to stimulate customers to include their family members and also make them less willing to leave


