
# Economic Recessions Prediction

Economic recessions can have huge impacts on jobs, businesses, and entire countries. Predicting them in advance is incredibly valuable for governments, investors, and policymakers.

This project uses historical economic indicators (like GDP growth, unemployment, inflation, and interest rates) to analyze trends and predict recession periods with machine learning.

The notebook walks through exploration, visualization, and prediction modeling to better understand the drivers of recessions.



## What I Did

Explored the data – 

    Looked at key indicators such as GDP Growth, Inflation Rate, Unemployment Rate, Interest Rate, and Industrial Production Index.

Visualized trends –

    Correlation heatmap between indicators

    Line plots showing changes in unemployment, inflation, and interest rates over time

    GDP growth distribution and its relation to recessions

Prepared the dataset – 

    Cleaned and structured economic data for modeling.

Built ML models – 

    Applied classification models to predict whether a given year indicates recession or not.

Evaluated performance – 

    Used accuracy, confusion matrix, and classification report to measure how well the model performed.
## Machine Learning Approach

Data Preprocessing

    Dropped unnecessary columns (like Year for correlation checks).

    Encoded the target variable (Recession = Yes/No).

    Split data into training and testing sets for fair evaluation.

Modeling Techniques

    Random Forest Classifier was chosen as the main model.

    It combines multiple decision trees to improve prediction accuracy and reduce overfitting.

    Hyperparameters like number of trees (n_estimators) and depth were tuned for better performance.

Evaluation Metrics

    Accuracy Score → Overall correctness of the model.

    Confusion Matrix → To analyze recession vs. non-recession predictions.

    Classification Report → Precision, recall, and F1-score.

    Feature Importance → Ranked which economic indicators (GDP, inflation, unemployment, etc.) had the most influence.
## Key Insights

GDP Growth, Unemployment, and Inflation were the most important predictors of recessions.

Random Forest outperformed simpler models (like Logistic Regression or Decision Tree).

The model achieved high accuracy in identifying recession years while keeping false predictions low.

Random Forest’s feature importance plot provided economic insights into which variables drive downturns.
## Tech Stack

-> Python

-> Pandas, NumPy 

    Data wrangling and analysis

->Matplotlib, Seaborn 

    Trend and correlation visualization

-> Scikit-learn 

    Random Forest Classifier, train/test split, evaluation metrics
## How to Run It

Clone the repo

    git clone https://github.com/Beldona-Anirudh/Stock-Price-Movement-Prediction
    


Install the Streamlit

    pip install Streamlit.

Change the Directory

    Switch the cmd directory to the directory where your file is located.

Run 

    Now run the app file with the extension .py .
## Results & Conclusion

Random Forest successfully predicted recession periods with strong accuracy.

Feature importance confirmed that GDP Growth is the strongest signal, followed by Unemployment and Inflation.

The model was able to capture complex, non-linear relationships better than baseline models.

Future improvements: Experiment with ensemble methods (XGBoost, Gradient Boosting) or time-series models (ARIMA, LSTM) for longer-term forecasting.
