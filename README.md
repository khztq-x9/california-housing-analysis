# California Housing Data Analysis

## Dataset Description

This project analyzes the California Housing dataset, obtained from the StatLib repository (originally from the 1990 U.S. Census). It contains demographic and economic information for various districts in California.

The dataset includes the following features:
- `longitude`: A measure of how far west a house is; a higher value is farther west
- `latitude`: A measure of how far north a house is; a higher value is farther north
- `housing_median_age`: Median age of a house within a block; a lower number is a newer building
- `total_rooms`: Total number of rooms within a block
- `total_bedrooms`: Total number of bedrooms within a block
- `population`: Total number of people residing within a block
- `households`: Total number of households, a group of people residing within a home unit, for a block
- `median_income`: Median income for households within a block of houses (measured in tens of thousands of U.S. Dollars)
- `median_house_value`: Median house value for households within a block (measured in U.S. Dollars)

The goal of this analysis is to explore the relationships between these features and the median house value.

## Data Visualizations and Interpretations

Several visualizations were created to understand the data distribution and relationships between variables:

### Distribution of Median House Value

![Median House Value Histogram](images/histogram_median_house_value.png)

The histogram of median house value shows a distribution skewed to the right. A large number of districts have lower median house values, with the frequency decreasing as the value increases. There is a noticeable peak at the maximum value of $500,000, suggesting that values exceeding this amount were capped.

### Median Income vs. Median House Value

![Median Income vs Median House Value Scatter Plot](images/scatterplot_median_income_median_house_value.png)

The scatter plot illustrates a strong positive linear relationship between median income and median house value. Districts with higher median incomes tend to have higher median house values. This indicates that median income is a significant factor influencing house prices. The capping of median house value at $500,000 is clearly visible as a horizontal line of points at the top of the plot.

### Correlation Matrix Heatmap

![Correlation Matrix Heatmap](images/heatmap_correlation_matrix.png)

The heatmap displays the correlation coefficients between all numerical features. Key observations include:
- A strong positive correlation (0.69) between `median_income` and `median_house_value`, confirming the scatter plot observation.
- High positive correlations between features related to property size: `total_rooms`, `total_bedrooms`, and `households` (all above 0.9).
- A strong negative correlation (-0.93) between `longitude` and `latitude`, which is expected given their geographical nature.
- Relatively weak correlations between other features and `median_house_value`, such as `total_rooms` (0.13), `housing_median_age` (0.11), `households` (0.06), and `total_bedrooms` (0.05).
- Weak or negligible correlations between `population` and most other features, including `median_house_value` (-0.03).

## Key Insights

Based on the data exploration and visualizations, the following key insights were gained:

- The distribution of median house values is right-skewed with a significant number of districts at the capped value of $500,000.
- Median income is the strongest predictor of median house value among the available features, exhibiting a clear positive linear relationship.
- Features related to the size and occupancy of housing blocks (`total_rooms`, `total_bedrooms`, `households`, `population`) are highly correlated with each other but have varying degrees of correlation with median house value.
- Geographical location, as represented by latitude and longitude, has some influence on house values, but it is less significant than median income.
- The correlation matrix provides a comprehensive overview of feature relationships, highlighting the most strongly correlated pairs and potential features for predictive modeling.

This analysis serves as a foundation for further steps, such as feature engineering, model selection, and training, to predict median house values.
