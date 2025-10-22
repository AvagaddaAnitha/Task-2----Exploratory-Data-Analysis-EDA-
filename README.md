**Exploratory Data Analysis (EDA) on Titanic Dataset**

**Project Overview:**
This project performs Exploratory Data Analysis (EDA) on the Titanic dataset downloaded from Kaggle. The goal is to understand the dataset using descriptive statistics, data visualization, and pattern recognition. Through this process, we aim to extract meaningful insights, identify trends, handle missing values, and detect correlations among features that may influence survival.

**Objectives:**
• Understand the dataset and its structure.
• Generate summary statistics to analyze distributions and variability.
• Identify and visualize missing values.
• Create visualizations to study relationships between features.
• Detect patterns, correlations, and outliers.
• Draw insights for future machine learning model building.

**Tools and Libraries Used:**
Python, Pandas, NumPy, Matplotlib, Seaborn, and Plotly.

**Dataset:**
The dataset used is the Titanic Dataset, available on Kaggle under “Titanic: Machine Learning from Disaster.” It contains passenger details such as age, sex, class, fare, and survival status.

**Steps Performed:**

1. Data Loading and Inspection:
   The dataset was loaded into a pandas DataFrame, and its structure, shape, and column details were explored using df.info(), df.head(), and df.shape.

2. Descriptive Statistics:
   Summary statistics were generated using df.describe() to understand the mean, median, standard deviation, and quartiles of numerical features. Missing values were checked using df.isnull().sum(). Skewness and correlation values were calculated to identify the distribution and strength of relationships among features.

3. Data Visualization:
   Various plots were created to visualize data distribution and relationships:
   • Histograms to study feature distributions.
   • Boxplots to identify outliers.
   • Heatmaps to visualize correlations between numeric features.
   • Pairplots to analyze relationships between multiple variables.
   • Interactive scatter plots using Plotly to explore patterns dynamically.

4. Pattern Recognition and Insights:
   Relationships among features were analyzed through visual and statistical methods. Outliers and correlated features were identified. Patterns related to passenger survival were examined by class, gender, and age.

**Key Insights:**
• Female passengers had a higher survival rate than males.
• Passengers in first class had significantly higher chances of survival compared to other classes.
• Younger passengers were more likely to survive.
• Fare and passenger class showed strong correlation with survival.

**How to Run:**

1. Open the notebook in Google Colab or Jupyter Notebook.
2. Upload the Titanic dataset CSV file.
3. Install required libraries using the command:
   pip install pandas numpy matplotlib seaborn plotly
4. Execute all cells in order to generate descriptive statistics and visualizations.

**Requirements:**
pandas
numpy
matplotlib
seaborn
plotly

**Conclusion:**
This project demonstrates how Exploratory Data Analysis helps in understanding data before applying machine learning algorithms. It provides insights into data quality, relationships, and patterns that influence survival outcomes on the Titanic. EDA forms the foundation for building accurate and interpretable predictive models.
