## Team Members:
* Poonam Kankariya (Class ID: 10)
* Sai Bhavani Nikita Rayapareddy (Class ID: 33)

## Introduction:
The given lab assignment is associated with programming with Python. This explores the various machine and deep learning concepts of handling data in terms of classification and/or regression using supervised and unsupervised approaches.

## Objectives:
The lab work involves a collection of tasks to be accomplished listed as below.
* Creation of dictionary using keys and their corresponding values using a list of tuples containing information of students
* Evaluation of a string to identify the longest sub-string existing within without the repetition of characters resulting in the derivation of the sub-string with new revised length
* Development of an airline booking system that enables the user to reserve an airline ticket per user needs
* Performing multiple regression of a data set and evaluating its performance (accuracy) using Root Mean Squared Error (RMSE) and R Squared (R2) methods of performance evaluation
* Using a data set containing both qualitative and quantitative data, perform an exploratory analysis to identify the most correlated features associated with the target, to remove null values associated with the features, if any, and to convert any categorical features into numerical features
* Perform classification on data set comprising of both qualitative and quantitative data using the algorithms: Naive Bayes, Support Vector Machines and K-Nearest Neighbors
* Cluster analysis on a data set of our choice, computing their performance using the silhouette score and visualizing their results, along with application of elbow method to identify the ideal number of clusters

## Concepts Incorporated:
The following concepts have been explored and utilized to work on data of different forms to accomplish different objectives.
* Dictionary, list and tuples
* String and sub-string concepts
* Class and their corresponding functions and approaches
* Multiple Regression along with RSME and R2 methods of performance evaluation
* Data Analysis
* Classification - Naive Bayes, Support Vector Machine (Linear SVM) and K-Nearest Neighbors
* K-Means Clustering along with silhouette score approach of performance evaluation and elbow method to determine optimal clusters

## Data Sets Used:
Multiple data sets have been to accomplish different objectives.
* Diabetes (Clustering)
* Boston Housing (Multiple Regression)
* Bank (Classification)

## Question 1:

### Workflow:
To accomplish the goal of creating a dictionary of keys and their corresponding values using a list of tuples containing information of students:
* Identify the list of tuples containing student information in an array form
* Evaluate if the dictionary created contains the student information
  * If student name exists in the dictionary, update their subject name and corresponding scores earned
  * If student name does not exist in the dictionary, append it to the same and then add its associated information of subject and score
* Display the updated dictionary with all the student information that is available in the list of tuples to the user

![Dictionary Code](https://github.com/pkankariya/Python-and-Deep-Learning-Programming/blob/master/Lab_Python/Question_1/Images/D.PNG)

### Parameters:
List of tuples containing student information is:
[("akash",('Physics',90)), ("gaurav",('Arts', 92)), (("anand", 14)),
        ("suraj",('History',20)), ("akhil",('Chemistry',25)),("akash",('Chemistry',95)), ("ashish",('Maths',30))]

### Evaluation:
The dictionary displayed to the user is:
{'akash': [('Physics', 90), ('Chemistry', 95)], 'gaurav': [('Arts', 92)], 'anand': [14], 'suraj': [('History', 20)], 'akhil': [('Chemistry', 25)], 'ashish': [('Maths', 30)]}

![Dictionary Output](https://github.com/pkankariya/Python-and-Deep-Learning-Programming/blob/master/Lab_Python/Question_1/Images/Output.PNG)

## Question 2:

### Workflow:
To accomplish the evaluation of sub-string and its length derived from the string made available to the user:
* Obtain a string as an input from the user

![Requesting user for string input](https://github.com/pkankariya/Python-and-Deep-Learning-Programming/blob/master/Lab_Python/Question_2/Images/User_Input.PNG)

* Assign placeholders to hold characters of the string made available and the sub-string derived by identifying the non-repetitive characters

![Placeholders for sub-string derived](https://github.com/pkankariya/Python-and-Deep-Learning-Programming/blob/master/Lab_Python/Question_2/Images/String_Placeholders.PNG)

* Using a set established, identify if the character is present in the set
  * If yes, update the sub-string derived be the longest 
  * If no, add the character to the sub-string and update its length

![Create a set to store each character read](https://github.com/pkankariya/Python-and-Deep-Learning-Programming/blob/master/Lab_Python/Question_2/Images/Char_Set_Creation.PNG)

![Analyze the string for longest sub-string derivation](https://github.com/pkankariya/Python-and-Deep-Learning-Programming/blob/master/Lab_Python/Question_2/Images/Input_Analysis.PNG)

* Once all the characters of the original string are compared, display the resulting longest sub-string derived

![Display the sub-string derived along with its length](https://github.com/pkankariya/Python-and-Deep-Learning-Programming/blob/master/Lab_Python/Question_2/Images/Display_Result.PNG)

### Parameters:
The string provided by the user is 'poonam' of length 6.

![User input requested](https://github.com/pkankariya/Python-and-Deep-Learning-Programming/blob/master/Lab_Python/Question_2/Images/Request_User_Input.PNG)

![User providing string input](https://github.com/pkankariya/Python-and-Deep-Learning-Programming/blob/master/Lab_Python/Question_2/Images/Input_String.PNG)

### Evaluation:
The longest sub-string obtained from the string is 'onam' of length 4.

![Resulting sub-string and its length](https://github.com/pkankariya/Python-and-Deep-Learning-Programming/blob/master/Lab_Python/Question_2/Images/Substring_Result.PNG)

## Question 3:

### Workflow:
To accomplish the task of creating an airline booking reservation system:
* Create multiple super and sub-classes pertaining to Person, Airline, Flight, Passenger, Employee etc.
* Define variables and functions within each of the class and identify them as public or private based on them belonging to a super-class or within the same class
* Create a main function that calls for this airline booking reservation system to present the desired output to the customer

![Class 1](https://github.com/pkankariya/Python-and-Deep-Learning-Programming/blob/master/Lab_Python/Question_3/Images/Class_1.PNG)

![Class 2](https://github.com/pkankariya/Python-and-Deep-Learning-Programming/blob/master/Lab_Python/Question_3/Images/Class_2.PNG)

![Class 3](https://github.com/pkankariya/Python-and-Deep-Learning-Programming/blob/master/Lab_Python/Question_3/Images/Class_3.PNG)

![Class 4](https://github.com/pkankariya/Python-and-Deep-Learning-Programming/blob/master/Lab_Python/Question_3/Images/Class_4.PNG)

![Class 5](https://github.com/pkankariya/Python-and-Deep-Learning-Programming/blob/master/Lab_Python/Question_3/Images/Class_5.PNG)

![Functions and variables](https://github.com/pkankariya/Python-and-Deep-Learning-Programming/blob/master/Lab_Python/Question_3/Images/Functions_Instances.PNG)

### Evaluation:

![Displaying flight information of passenger](https://github.com/pkankariya/Python-and-Deep-Learning-Programming/blob/master/Lab_Python/Question_3/Images/booking.PNG)

## Question 4:

### Workflow:
To accomplish the goal of multiple regression:
* Import appropriate libraries required to perform the task of multiple regression

![Importing libraries needed](https://github.com/pkankariya/Python-and-Deep-Learning-Programming/blob/master/Lab_Python/Question_4/Images/Code%20Snippets/Import_Libraries.PNG)

* Identify a data set and read the same in an appropriate format

![Input read](https://github.com/pkankariya/Python-and-Deep-Learning-Programming/blob/master/Lab_Python/Question_4/Images/Code%20Snippets/Read_Input.PNG)

* Compute the skewness of the original distribution of the data and normalize the same

![Skewed distribution of data identified and normalized](https://github.com/pkankariya/Python-and-Deep-Learning-Programming/blob/master/Lab_Python/Question_4/Images/Code%20Snippets/Skewness_Normalized.PNG)

![Skewed distribution of data](https://github.com/pkankariya/Python-and-Deep-Learning-Programming/blob/master/Lab_Python/Question_4/Graphs/Skewed_Distribution.png)

![Normalized distribution of data](https://github.com/pkankariya/Python-and-Deep-Learning-Programming/blob/master/Lab_Python/Question_4/Graphs/Normalized_Distribution.png)

* Identify the features that are positively and negatively correlated to the target variable, leading to elimination of any features that may not be correlated or useful for the process, if needed

![Feature correlation performed](https://github.com/pkankariya/Python-and-Deep-Learning-Programming/blob/master/Lab_Python/Question_4/Images/Code%20Snippets/Correlated_Features.PNG)

* Identify the pivotal feature associated with the target variable, the one with correlation rate exceeding 50% (0.5)

![Pivot features associated with the target](https://github.com/pkankariya/Python-and-Deep-Learning-Programming/blob/master/Lab_Python/Question_4/Images/Code%20Snippets/Pivot_Feature.PNG)

* Identify any null values associated with the features and either assign a specific value (for instance, 0) or remove them from the data set as considered appropriate

![Null value evaluation](https://github.com/pkankariya/Python-and-Deep-Learning-Programming/blob/master/Lab_Python/Question_4/Images/Code%20Snippets/Null_Values.PNG)

* Split the data set into training and testing sets to be used appropriately

![Split data into training and test sets](https://github.com/pkankariya/Python-and-Deep-Learning-Programming/blob/master/Lab_Python/Question_4/Images/Code%20Snippets/Train_Test_Data.PNG)

* Build the linear regression model involving multiple predictor features

![Regression model fit](https://github.com/pkankariya/Python-and-Deep-Learning-Programming/blob/master/Lab_Python/Question_4/Images/Code%20Snippets/Model_Fit.PNG)

* Compute the R2 and RMSE scores to evaluate the performance of the model obtained

![Evaluation of model's performance](https://github.com/pkankariya/Python-and-Deep-Learning-Programming/blob/master/Lab_Python/Question_4/Images/Code%20Snippets/Scores_Evaluation.PNG)

* Display the model obtained in a graphical format for simple visual interpretation

![Results presented in graphical form](https://github.com/pkankariya/Python-and-Deep-Learning-Programming/blob/master/Lab_Python/Question_4/Images/Code%20Snippets/Evaluation_Graphs.PNG)

### Parameters:
Boston housing data set has the following predictor features used to determine the median valuation of owner-occupied homes.
* crim
* zn
* indus
* chas
* nox
* rm
* age
* dis
* rad
* tax
* ptratio
* black
* lstat

### Evaluation:
Target variable 'medv' (median valuation) of the owner-occupied homes is spread well using the multiple regression with an acceptable level of performance based on the scores obtained as follows.
* R2 = 0.83 (closer to 1 results in a good performing model)
* RMSE = 0.02 (closer to 0 results in a good performing model)

![Correlated features, positively and negatively](https://github.com/pkankariya/Python-and-Deep-Learning-Programming/blob/master/Lab_Python/Question_4/Images/Results/Features_Correlation.PNG)

![Pivot feature associated to the target](https://github.com/pkankariya/Python-and-Deep-Learning-Programming/blob/master/Lab_Python/Question_4/Graphs/Pivot_Feature.png)

![Null value association with features](https://github.com/pkankariya/Python-and-Deep-Learning-Programming/blob/master/Lab_Python/Question_4/Images/Results/Null_Values_Count.PNG)

### Discussion:
The model fit using linear regression involving multiple features is a good fit with very low margin of error ensuring an optimum performance of the same on test data set. This model neither under fits nor over fits the data set making it ideal for further use on newer data set.

![Regression ](https://github.com/pkankariya/Python-and-Deep-Learning-Programming/blob/master/Lab_Python/Question_4/Graphs/Regression.png)

![Regression model's performance](https://github.com/pkankariya/Python-and-Deep-Learning-Programming/blob/master/Lab_Python/Question_4/Images/Results/Regression.PNG)

## Question 5:

### Workflow:
To accomplish the tasks of exploratory data analysis and classification:
* Import appropriate libraries required to perform the task of data analysis and classification

![Importing libraries](https://github.com/pkankariya/Python-and-Deep-Learning-Programming/blob/master/Lab_Python/Question_5/Images/Code%20Snippets/Import_Libraries.PNG)

* Identify a data set containing both quantitative and qualitative features, and read the same in an appropriate format

![Read data set](https://github.com/pkankariya/Python-and-Deep-Learning-Programming/blob/master/Lab_Python/Question_5/Images/Code%20Snippets/Read_Data.PNG)

* Identify any null values associated with the features and either assign a specific value (for instance, 0) or remove them from the data set as considered appropriate

![Null value associated with features](https://github.com/pkankariya/Python-and-Deep-Learning-Programming/blob/master/Lab_Python/Question_5/Images/Code%20Snippets/Null_Values.PNG)

* Convert the non-numerical (categorical) features into numerical features

![Converting categorical data to numerical form](https://github.com/pkankariya/Python-and-Deep-Learning-Programming/blob/master/Lab_Python/Question_5/Images/Code%20Snippets/Categorical_To_Numeric.PNG)

* Identify the features that are positively and negatively correlated to the target variable 

![Features correlation identified](https://github.com/pkankariya/Python-and-Deep-Learning-Programming/blob/master/Lab_Python/Question_5/Images/Code%20Snippets/Correlated_Features.PNG)

* Identify the predictor features (x) and target variables from the update data containing all numerical values
* Remove any of the features that may not be correlated or useful for the process of classification, as considered appropriate
*  Split the data set into training and testing sets to be used appropriately

![Separating data into training and test set after removing non-correlated features](https://github.com/pkankariya/Python-and-Deep-Learning-Programming/blob/master/Lab_Python/Question_5/Images/Code%20Snippets/Train_Test_Data.PNG)

* Fit the model using Naive Bayes algorithm, predict its result using the test data set and evaluate the performance (accuracy) of the same using score metrics

![Naive Bayes algorithm](https://github.com/pkankariya/Python-and-Deep-Learning-Programming/blob/master/Lab_Python/Question_5/Images/Code%20Snippets/Naive_Bayes.PNG)

* Fit the model using Linear SVM algorithm, predict its result using the test data set and evaluate the performance (accuracy) of the same using score metrics

![Linear SVM algorithm](https://github.com/pkankariya/Python-and-Deep-Learning-Programming/blob/master/Lab_Python/Question_5/Images/Code%20Snippets/SVM.PNG)

* Fit the model using K-nearest neighbor algorithm, predict its result using the test data set and evaluate the performance (accuracy) of the same using score metrics

![K-Nearest Neighbors algorithm](https://github.com/pkankariya/Python-and-Deep-Learning-Programming/blob/master/Lab_Python/Question_5/Images/Code%20Snippets/KNN.PNG)

### Parameters:
The parameters used for exploratory data analysis and classification from the bank data set are:
* Age of the client/customer
* Job
* Marital status
* Education qualification
* Default on credit status
* Balance on an yearly average
* Housing loan
* Loan of personal nature
* Contact mode
* Day of the month last contacted
* Month of the year last contacted
* Duration  of last contact
* Campaign
* pdays - days passed since last contact
* previous - number of contacts before the campaign

![Correlated features, both positively and negatively](https://github.com/pkankariya/Python-and-Deep-Learning-Programming/blob/master/Lab_Python/Question_5/Images/Results/Features_Correlation.PNG)

![Null values associated with the features](https://github.com/pkankariya/Python-and-Deep-Learning-Programming/blob/master/Lab_Python/Question_5/Images/Results/Null_Value_Count.PNG)

### Evaluation:
The client's (customer's) subscription towards a term deposit is identified using the model with the performance of the same evaluated using score metrics resulting in the following.
* Naive Bayes: 1.0
* Linear SVM: 100.0
* K-Nearest Neighbor: 0.875

![Models fit using different classification algorithms](https://github.com/pkankariya/Python-and-Deep-Learning-Programming/blob/master/Lab_Python/Question_5/Images/Results/Models_Fit.PNG)

### Discussion:
Based on the various algorithms used for the classification, we have identified that Naive Bayes and Lienar SVM seem to be perfect fit for our data set, while their is minor error involved when using K-Nearest Neighbor algorithm.

## Question 6:

### Workflow:
To accomplish the goal of perform K-means clustering:
* Import appropriate libraries required to perform clustering of data

![Importing libraries](https://github.com/pkankariya/Python-and-Deep-Learning-Programming/blob/master/Lab_Python/Question_6/Images/Code%20Snippets/Import_Libraries.PNG)

* Identify a data set and read the same in appropriate format

![Read input](https://github.com/pkankariya/Python-and-Deep-Learning-Programming/blob/master/Lab_Python/Question_6/Images/Code%20Snippets/Read_Input.PNG)

* Identify the features that are positively and negatively correlated to the target variable, leading to elimination of any features that may not be correlated or useful for the process, if needed

![Correlation of features identified](https://github.com/pkankariya/Python-and-Deep-Learning-Programming/blob/master/Lab_Python/Question_6/Images/Code%20Snippets/Correlated_Features.PNG)

* Identify any null values associated with the features and either assign a specific value (for instance, 0) or remove them from the data set as considered appropriate

![Null values evaluated](https://github.com/pkankariya/Python-and-Deep-Learning-Programming/blob/master/Lab_Python/Question_6/Images/Code%20Snippets/Null_Values.PNG)

* Determine the clusters using graphical plots with the help of the correlated features identified

![Cluster identification](https://github.com/pkankariya/Python-and-Deep-Learning-Programming/blob/master/Lab_Python/Question_6/Images/Code%20Snippets/Cluster_Identification.PNG)

* Compute the optimal number of clusters to derive best performance of the model using Elbow method and present the same in a graphical form

![Elbow method to identify optimal clusters](https://github.com/pkankariya/Python-and-Deep-Learning-Programming/blob/master/Lab_Python/Question_6/Images/Code%20Snippets/Elbow_Method.PNG)

* Pre-process the data set used to standardize (normalize) its distribution

![Pre-processing of daata to standardize its distribution](https://github.com/pkankariya/Python-and-Deep-Learning-Programming/blob/master/Lab_Python/Question_6/Images/Code%20Snippets/Data_Preprocessing.PNG)

* Perform K-means clustering using a set value of clusters and evaluate its performance (accuracy) using silhouette score

![Cluster analysis performed and visualized](https://github.com/pkankariya/Python-and-Deep-Learning-Programming/blob/master/Lab_Python/Question_6/Images/Code%20Snippets/Cluster_Analysis.PNG)

### Parameters:
The key features used to build the clusters are:
* Pregnancies
* Glucose
* Blood Pressure
* Skin Thickness
* Insulin
* BMI
* Diabetes Pedigree Function
* Age

![Pair plots of features ](https://github.com/pkankariya/Python-and-Deep-Learning-Programming/blob/master/Lab_Python/Question_6/Graphs/Pair_Plots.png)

![Features correlated, both positively and negatively](https://github.com/pkankariya/Python-and-Deep-Learning-Programming/blob/master/Lab_Python/Question_6/Images/Results/Features_Correlation.PNG)

![Cluster 1](https://github.com/pkankariya/Python-and-Deep-Learning-Programming/blob/master/Lab_Python/Question_6/Graphs/Cluster_1.png)

![Cluster 2](https://github.com/pkankariya/Python-and-Deep-Learning-Programming/blob/master/Lab_Python/Question_6/Graphs/Cluster_2.png)

![Cluster 3](https://github.com/pkankariya/Python-and-Deep-Learning-Programming/blob/master/Lab_Python/Question_6/Graphs/Cluster_3.png)

![Cluster 4](https://github.com/pkankariya/Python-and-Deep-Learning-Programming/blob/master/Lab_Python/Question_6/Graphs/Cluster_4.png)

![Null values associated with the features](https://github.com/pkankariya/Python-and-Deep-Learning-Programming/blob/master/Lab_Python/Question_6/Images/Results/Null_Value_Count.PNG)

### Evaluation:
The elbow method identified that 3 is the ideal number of clusters to be used to derive a model that performs the best. The performance of K-means clustering provides a score of 0.538 with a sample size of 40 is at its best to identify if the patient has diabetes or not.

![Silhouette score of cluster analysis](https://github.com/pkankariya/Python-and-Deep-Learning-Programming/blob/master/Lab_Python/Question_6/Images/Results/Cluster_Score.PNG)

### Discussion:
When no more than 3 clusters are involved with a size of the data set being 40 provides the best result for the diabetes data set used.

![Elbow method identifying optimal cluster size](https://github.com/pkankariya/Python-and-Deep-Learning-Programming/blob/master/Lab_Python/Question_6/Graphs/Elbow.png)

## Code Execution Video:

[Code explained by Poonam](https://youtu.be/abBVJy_B57U)

[Code explained by Nikita Reddy](https://www.youtube.com/watch?v=OXDIfRMbV0k&feature=youtu.be)

## Conclusion:
The lab provided an excellent means to learn and master the basics of data analysis through classification and regression using both supervised and unsupervised approaches, along with the learning associated with several features such as dictionary, list and tuples associated with strings.
