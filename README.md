**Black Friday Sales Analysis & Prediction**


This project focuses on performing Exploratory Data Analysis (EDA) and Feature Engineering on the Black Friday Sales dataset. The primary goal is to understand consumer purchase behavior and prepare the data for predictive modeling.


**Project Overview**
The analysis explores a dataset containing over 780,000 records of consumer transactions. By analyzing features such as age, gender, occupation, and city category, we aim to uncover patterns that influence the "Purchase" amount.


**Dataset Description**

The project utilizes train.csv and test.csv datasets, which include the following features:

•	User_ID: Unique identifier for each customer.

•	Product_ID: Unique identifier for each product.

•	Gender: Gender of the customer (Mapped: F=0, M=1).

•	Age: Age bins (Categorized and Label Encoded).

•	Occupation: Masked occupation codes.

•	City_Category: Category of the city (A, B, C).

•	Stay_In_Current_City_Years: Duration of stay in the current city.

•	Marital_Status: 0 for Unmarried, 1 for Married.

•	Product_Category_1/2/3: Categories of products purchased (contains missing values).

•	Purchase: Transaction amount (Target variable).


**Methodology**
The project follows a standard data science workflow:
1.	**Data Integration**: Concatenating training and testing sets to ensure consistent feature engineering.
2.	**Data Cleaning**:
o	Dropping unnecessary columns like User_ID.
o	Identifying and handling missing values in product categories.

   3. **Feature Engineering**:
	
o	Gender Encoding: Mapping 'F' and 'M' to binary values.
o	Age Transformation: Converting age ranges (e.g., '0-17', '55+') into numerical ranks and applying LabelEncoder for model compatibility.


**Exploratory Data Analysis (EDA)**:** Visualizing distributions and correlations using Seaborn and Matplotlib.

**Libraries Used**

•	Pandas: For data manipulation and analysis.

•	NumPy: For numerical computations.

•	Matplotlib/Seaborn: For data visualization.

•	Scikit-Learn: For preprocessing and label encoding.



**Conclusion**

The analysis successfully prepared the Black Friday Sales dataset for predictive modeling. Through extensive feature engineering, categorical variables like Gender and Age were transformed into numerical formats suitable for machine learning algorithms.

The EDA phase provided critical insights into the data's structure, revealing significant skewness in certain features and highlighting the distribution of purchase amounts across different demographics. With the data cleaned, integrated, and encoded, it is now optimized for the training of regression models to predict future consumer spending behavior








