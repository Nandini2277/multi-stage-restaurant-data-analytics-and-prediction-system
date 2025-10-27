# **Restaurant Data Analytics \& Prediction System**



### **Overview**



This project is a complete data-driven analytics system designed for restaurants to analyze sales trends, understand customer behavior, and predict dish preferences using machine learning.

It integrates data cleaning, visualization, clustering, and contextual prediction to enhance restaurant decision-making and menu optimization.



#### **1. Data Loading \& Enrichment**

**Objective:** To prepare and enrich restaurant order data for advanced analysis.

**Process:** Loads data from restaurant\_data.xlsx and validates required columns.

&nbsp;        Cleans column names and converts date/time formats.

&nbsp;        Derives new features:

&nbsp;		day\_of\_the\_week, month, and year

&nbsp;	 Tags dishes with metadata such as:

&nbsp;		Origin (e.g., Italian, Japanese)

&nbsp;		Ingredients (list)

&nbsp;		Seasonality (best time of year)

Output: A structured, enriched DataFrame ready for downstream analysis.



#### **2. Ingredient Trend Analysis**

**Objective:** To identify demand patterns and seasonal trends of ingredients.

**Process:** Explodes ingredient lists for individual analysis.

&nbsp;	 Groups data monthly by ingredient and calculates total demand.

&nbsp;	 Applies 3-month rolling average smoothing.

&nbsp;	 Visualizes trends using Matplotlib line plots.

**Output:** Interactive trend charts showing ingredient popularity over time.



#### **3. Customer Segmentation (Clustering)**

**Objective:** To segment customers based on order behavior and preferences.

**Process:** Aggregates customer-level metrics:

&nbsp;		Total items ordered

&nbsp;		Average spend

&nbsp;		Variety of items

&nbsp;		Number of active days

&nbsp;	 Uses K-Means clustering after feature scaling.

&nbsp;	 Evaluates cluster quality using silhouette scores.

&nbsp;	 Visualizes clusters through:

&nbsp;		Spend vs. Items

&nbsp;		Health vs. Festive preference

&nbsp;		Variety vs. Visit frequency

&nbsp;		Parallel coordinates plot

**Output:** Distinct customer segments (e.g., “Health-conscious Regulars”, “Weekend Foodies”) with descriptive statistics and visual comparisons.



#### **4. Context-Aware Dish Recommendation**

**Objective:** To predict and recommend dishes based on season, day, mood, and weather using machine learning.

**Process:** Adds contextual features:

&nbsp;	 	season, is\_weekend, mood, and weather

&nbsp;	 Encodes categorical variables.

&nbsp;	 Trains a Random Forest Classifier using GridSearchCV for optimization.

&nbsp;	 Evaluates model with:

&nbsp;		Accuracy score

&nbsp;		Classification report

&nbsp;	 Displays feature importance for interpretability.

&nbsp;	 Provides recommend\_dish() function for real-time predictions.

**Output:** An intelligent dish recommendation engine that adapts to user context.

