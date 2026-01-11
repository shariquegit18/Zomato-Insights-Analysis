Zomato Insights: Restaurant Rating Prediction
📌 Project Overview
In the competitive hospitality sector, a restaurant's digital rating is a primary driver of commercial success. This project analyzes the Zomato Bangalore dataset to predict restaurant ratings based on business features such as cost for two, cuisine variety, and customer sentiment derived from text reviews.

🛠️ Technical Stack
Language: Python 3.9 (64-bit Production Environment)

Libraries: Pandas, NumPy, Matplotlib, Seaborn, Scikit-Learn

Algorithms: Linear Regression, Decision Tree, Random Forest, and Gradient Boosting Regressor

Advanced Techniques: TF-IDF Vectorization for NLP, SMOTE for Class Balancing, and RandomizedSearchCV for Hyperparameter Tuning

📊 Key Insights from EDA
Cost Distribution: Most restaurants in the dataset cluster in the ₹500–₹1000 price range, indicating a market focused on affordable dining.

Feature Correlation: Heatmap analysis revealed that Review Sentiment and Cost for Two have the highest correlation with the final rating.

Hypothesis Testing: Statistical tests confirmed that pricing strategy is a significant driver of customer satisfaction, rejecting the null hypothesis that cost has no impact on ratings.

🤖 Machine Learning Journey
Data Wrangling: Handled missing values and removed unreliable features like the 'Collections' column.

Pre-processing: Used TF-IDF to transform unstructured text reviews into mathematical features and SMOTE to balance the dataset for fair prediction across all rating levels.

Model Selection: Iterated through multiple models, ultimately choosing Gradient Boosting as the champion model due to its sequential learning capabilities.

Optimization: Tuned the model using RandomizedSearchCV, achieving an optimized learning rate of 0.01 and 200 estimators for maximum precision.

🚀 Business Impact
This project acts as a Strategic Consultant tool for Zomato. It allows:

Restaurant Owners: To simulate how changes in their price point or menu might impact their predicted rating.

Zomato Admins: To automate the quality vetting process for new restaurant partners.

✅ Deployment Readiness
This notebook is designed to be executable in one shot without errors, meeting production-grade standards for modern data science workflows.