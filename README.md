# Exploratory-Data-Analysis-
This notebook demonstrates a simple data cleaning and preprocessing process using Python in Google Colab. It includes:  Handling missing values  Encoding categorical data  Normalizing numerical columns  Removing outliers using boxplots
Step 1: Import Libraries
Start by using essential Python libraries like Pandas (for handling data), Matplotlib and Seaborn (for static visualizations), and Plotly (for interactive visualizations)
Step 2: Load the Dataset
Load your CSV dataset into a Pandas DataFrame so it can be analyzed and visualized.
Step 3: Understand the Dataset
Check the number of rows and columns.
View the names and data types of each column.
Identify missing or null values.
Get summary statistics like mean, median, standard deviation, minimum, and maximum for numeric columns.
Step 4: Visualize Distributions
Create histograms for each numeric column to:
Understand how values are distributed (normal, skewed, etc.)
Detect patterns and outliers
Step 5: Detect Outliers
Use boxplots to:
Visualize the spread of data.
Identify any outliers (extremely high or low values).
Step 6: Analyze Correlations
Generate a correlation matrix and display it using a heatmap:
Helps you understand how strongly features are related to each other.
Useful for identifying features that may affect the target variable.
Step 7: Explore Feature Relationships
Use pairplots (scatter plots + histograms) for selected features:
Shows how features interact with each other.
Helps detect clusters, trends, or unusual patterns.
Step 8: Create Interactive Visuals (Optional)

Use Plotly to build interactive scatter plots:
Allows zooming and hovering over data points.
Makes it easier to explore complex datasets.
