# House-Sale-pricing-analysis
The dataset used in this analysis, contains the house sale prices for king county USA for houses sold between may 2014 and may 2015

What the Project Does:
The project performs a comprehensive data analysis and modeling lifecycle on a dataset of king county house sales

Data Cleaning: It identifies and handles missing values, such as replacing null entries in bedrooms and bathrooms with the column mean to ensure model stability.
Exploratory Data Analysis (EDA): It uses visualization tools like boxplots to compare price distributions across categories (e.g., waterfront vs. non-waterfront) and regression plots to identify correlations between features like sqft_above and price.
Model Development: It builds and evaluates several regression models, starting from Simple Linear Regression using sqft_living and progressing to Multiple Linear Regression with 11 different features.
Refinement: It utilizes advanced techniques like Polynomial Transforms to capture non-linear relationships and Ridge Regression (L2 Regularization) to prevent the model from overfitting the training data.

Why the Project is Useful:
This analysis provides value to both data scientists and real estate stakeholders

Feature Importance: It identifies which specific house characteristics—such as square footage, grade, or location—have the strongest mathematical correlation with market price.
Predictive Accuracy: By testing different models, the project demonstrates how R^2 scores (the proportion of variance explained by the model) improve as you move from simple models to complex pipelines.
Workflow Efficiency: It teaches the use of Scikit-learn Pipelines, which streamline the process by combining data scaling, polynomial transformation, and regression into a single, reusable object.
Market Insights: Visualizations like boxplots provide immediate proof of how premium features (like a waterfront view) significantly shift the median price and outlier range of a property.
