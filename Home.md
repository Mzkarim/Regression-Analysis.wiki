
# Regression-Analysis

###Dataset Used : "Cars" from SAS

### Problem Statement:
###Part One- Simple Regression Model
* Choose a dependent variable (Y) and an independent variable (X)from the “Cars” dataset.
* Explain about the relationship between X and Y in form of equation by using SAS software
* Plot the regression line
* Interpret the R-squar

****Simple Regression Model :

In statistics, linear regression is an approach for modeling the relationship between a scalar dependent variable y and one or more explanatory variables denoted X. The case of one explanatory variable is called simple linear regression. For more than one explanatory variable, the process is called multiple linear regression. 

Linear regression was the first type of regression analysis to be studied rigorously, and to be used extensively in practical applications. This is because models which depend linearly on their unknown parameters are easier to fit than models which are non-linearly related to their parameters and because the statistical properties of the resulting estimators are easier to determine.

For our assignment we consider a dataset named "cars" . To work with this dataset first we include it  in SAS  work folder. The data set WORK.CARS has 428 observations and 15 variables.

![Car data set](https://github.com/Mzkarim/Regression-Output/blob/master/Car%20Table.jpg?raw=true)

### Regression Analysis : 
1. Choose a dependent variable (Y) and an independent variable (X) from the “Cars” dataset
* Dependent variable (Y) “MSRP” and independent variable(X) “Cylinders” are selected from “Cars” dataset.

2. Explain about the relationship between X and Y in form of equation by using SAS software
* In the relationship between dependent variable "MSRP" (Y) and independent variable "Cylinders" (X) we  find that the result holds two( 2) missing values. So we use the following equation to remove these missing values 
![](https://github.com/Mzkarim/Regression-Output/blob/master/2.PNG?raw=true)

* Now we find the relationship between X and Y in form of equation:
![](https://github.com/Mzkarim/Regression-Output/blob/master/3.PNG?raw=true)
![](https://github.com/Mzkarim/Regression-Output/blob/master/4.PNG?raw=true)
![](https://github.com/Mzkarim/Regression-Output/blob/master/5.PNG?raw=true)
![](https://github.com/Mzkarim/Regression-Output/blob/master/6.PNG?raw=true)

3. Plot the regression line : 
* To plot the regression line we use the following equation : 
![](https://github.com/Mzkarim/Regression-Output/blob/master/7.PNG?raw=true)
![](https://github.com/Mzkarim/Regression-Output/blob/master/8.PNG?raw=true)

4. Interpret the R-Squared :
In statistics, the coefficient of determination, denoted R2 or r2 and pronounced R squared, is a number that indicates how well data fit a statistical model – sometimes simply a line or curve. It is a statistic used in the context of statistical models whose main purpose is either the prediction of future outcomes or the testing of hypotheses, on the basis of other related information. It provides a measure of how well observed outcomes are replicated by the model, as the proportion of total variation of outcomes explained by the model.

****Our Result : 
* F value of 287.76 (with an associated p-value that is less than 0.0001) of ANOVA table  indicates a significant relationship between the dependent variable(DV) ”MSRP” and Independent  variable (IV) “Cylinders”. 

* R- Squared is the proportion of variance in the DV and IV. It also reflects the nature and the strength of the linear association between two variables.  Here, MSRP is dependent variable which denotes by X and Cylinders is Independent variable, denotes by Y. Here, 

R-squared of .4032 of “Cars” dataset means that there is a positive relationship and approximately 40% of the variance of MSRP is accounted for by the model “Cylinders”. It means strength of the linear association between these two variables is not very strong. Besides, Adjusted R-square value is less than but close to R-square value and shows the same above mentioned situation. Therefore, it indicates that this is not a very reliable model for future forecasts.

* The "Parameter Estimates" table lists the degrees of freedom, the parameter estimates, and the standard error of the estimates. The final two columns of the table provide the calculated t values and associated probabilities (p-values) of obtaining a larger absolute t value. Here, p-value is less than 0.05; thus, all parameter estimates are significant at the 5% level. The fitted equation for this model is as follows:
	         
                          MSRP=-11673+7689.43xCylinders
 It depicts the relationship between these two variable is positive.

* The plot of the “MSRP” Residuals versus the Predicted Value ”Cylinders” displaying in Fig. 1, shows a random pattern which indicates a good fit for a linear model. And this type of residual plot exhibits no marked pattern or trend. Fig. 1 exhibits no such trend, indicating an adequate fit. 


## Part Two- Multiple Regression Model
### Problem Statement:
* Choose a number of independent variables (not more than 5) and a dependent variable from the dataset. 
 These independent variables will be used to predict the dependent variable.
* Find the relationship between the variables using multiple regression modeling and SAS
* Check the model in term of correlation between the independent variables
* Interpret the standard errors
* Interpret the R-squired of the model
* Check the overall confidence by testing and using p-value. Explain it.

## Solution : 
### Multiple Regression Model
1. Choose a number of independent variables (n more than 5) and a dependent variable from the dataset. These independent variables will be used to predict the dependent variable.

* Here, 1(One)Dependent variable “MSRP” and 6(Six) independent variables- “Engine Size(L)”, “Cylinders”, Horsepower, “Weight(LBS)”, “Wheelbase(IN)”, “Length(IN)” are  selected from “Cars” dataset.

* Cleaning and replacing with mean value, in the “Cylinders” variable before running Regression procedure as there were some missing values in variable, by using following procedures:
![](https://github.com/Mzkarim/Regression-Output/blob/master/9.PNG?raw=true)

2. Find the relationship between the variables using multiple regression modeling and SAS

![Multiple Regression Model, Formula](https://github.com/Mzkarim/Regression-Output/blob/master/10.PNG?raw=true)

![Multiple Regression Model output](https://github.com/Mzkarim/Regression-Output/blob/master/11.PNG?raw=true)

* The interaction term (Length) is not significant (t=0.65,p =0.5142) as because absolute t value of 0.65 is less than 1.96, p<0.05.So, it means nothing as becomes equal to zero. Hence, this term should be removed and the model refitted, as shown in the following statements using below procedure:
 ![](https://github.com/Mzkarim/Regression-Output/blob/master/12.PNG?raw=true)
![](https://github.com/Mzkarim/Regression-Output/blob/master/13.PNG?raw=true)

* After removing Length variable, the overall   statistic is still significant ( =227.98,  <0.0001). The intercept and the coefficients associated with size and type are significantly different from zero. Notice that the   changed marginally with the omission of the interaction term which is insignificant.
![](https://github.com/Mzkarim/Regression-Output/blob/master/14.PNG?raw=true)
![](https://github.com/Mzkarim/Regression-Output/blob/master/15.PNG?raw=true)

3. Check the model in term of correlation between the independent variables
Correlation (co-relation) refers to the degree of relationship (or dependency) between two variables. Linear correlation refers to straight-line relationships between two variables. A correlation can range between -1 (perfect negative relationship) and +1 (perfect positive relationship), with 0 indicating no straight-line relationship.
* As part of doing a multiple regression analysis you might be interested in seeing the correlations among the variables in the regression model.  I have done this with proc corr as shown below.
![Matrix of correlation among variables](https://github.com/Mzkarim/Regression-Output/blob/master/16.PNG?raw=true)
![](https://github.com/Mzkarim/Regression-Output/blob/master/17.PNG?raw=true)

Here, it depicts, from ANOVA table, that the strongest correlation with Cylinders is EngineSize with a correlation in excess of 0.9. The variables Horsepower- Cylinders and Weight- EngineSize are also strongly correlated in excess of 0.8. All three of these correlations are positive, meaning that as the value of one variable goes up, the value of the other variable tends to go up. Knowing that these variables are strongly associated with “MSRP”, we might predict that they would be statistically significant predictor variables in the regression model. 

****Interpretation:
First, p-value of the F-test should be considered to see if the overall model is significant or not. Here, with a p-value of zero to four decimal places, the model is statistically significant. It means that we can reject the null hypothesis. i.e. the parameter coefficient are not zero and they have effective in Multiple Regression model. Also, we know the coefficients for each of the variables indicates the amount of change one could expect in “MSRP” given a one-unit change in the value of that variable, given that all other variables in the model are held constant. For example, consider the variable “EngineSize”. We would expect decrease of4458.60 in the “MSRP” for every one unit decrease in “EngineSize”, assuming that all other variables in the model are held constant.

4. Interpret the standard errors

* First we know Standard error is the square root of the residual mean square. It is an estimate of the standard deviation of the error term. In this case you can check the standard error with the size of the coefficient estimate. The interval ±2% is an approximation of the accuracy in predicting Y based on a specific set of independent variables. In this study Root MSE is too high and shows that using some transformation maybe we can reduce the prediction errors. 

* Coefficient of variation (CV): The ratio of the estimated standard deviation of error to the sample mean of the y variable. Models with CV values of 10% or smaller usually lead to accurate predictions. In this study the value is more than 30% and shows high error in prediction.

5. Interpret the R-squared of the model
We know that , R-squared gets all of the attention when it comes to determining how well a linear model fits the data. Standard error denoted by S represents the average distance that the observed values fall from the regression line. Conveniently, it tells  how wrong the regression model is on average using the units of the response variable. Smaller values are better because it indicates that the observations are closer to the fitted line.

The unit-less R-squared doesn’t provide an intuitive feel for how close the predicted values are to the observed values. Further, R-squared is relevant mainly when we need precise predictions. However, we can’t use R-squared to assess the precision, which ultimately leaves it unhelpful.

**Our Interpretation : **
* The   is 0.7298, meaning that approximately 73% of the variability of “MSRP” is accounted for by the variables in the model. In Multiple Regression Adj.   is better to check. In this case, the adjusted   indicates that about 0.7266 of the variability of “MSRP” is accounted for by the model, even after taking into account the number of predictor variables in the model. It reflects that linear association among variables is strong. And it shows that this is a reliable model. Also, Coefficient Variable is approximately 31% generally it is better to be less than 30%. It shows the extent of variability in relation to mean of the population.

6. Check the overall confidence by testing and using p-value. Explain it.

* The "Parameter Estimates" table lists the degrees of freedom, the parameter estimates, and the standard error of the estimates. The final two columns of the table provide the calculated t values and associated probabilities (p-values) of obtaining a larger absolute t value. Here, p-value is less than 0.05; thus, all parameter estimates are significant at the 5% level. The fitted equation for these model are as follows:

Fitted model for Cylinders
 * MSRP=28998+2558.03xCylinders
Fitted model for EngineSize
 * MSRP=28998-4458.60xEngineSize
Fitted model for Horsepower
 * MSRP=28998+234.82xHorsepower
Fitted model for Weight
 * MSRP=28998+3.45xWeight
Fitted model for Wheelbase
 * MSRP=28998-553.57xWheelbase

* Each parameter coefficient represents the mean change in the response variable for every 1-unit increase in the corresponding x variable when all the other x’s are held fixed.
 All t values now show that the parameters have significant effect on y prediction.

* The plot of the “MSRP” Residuals versus the Predicted Value of all Regressions displaying in Fig. 5, shows a random pattern which indicates a good fit for a linear model with some outliers. 
