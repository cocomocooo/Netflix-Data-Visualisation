# Netflix Data Analysis and Visualization

## Project Overview
This project performs Exploratory Data Analysis (EDA) and data visualization on a Netflix dataset containing 8,807 records. It explores content distribution, ratings, movie duration, release trends, and country-wise content availability using Python.

## Technologies Used
- Python
- Pandas
- Matplotlib
- Jupyter Notebook

## Data Cleaning
- Loaded the Netflix dataset using Pandas.
- Removed rows containing missing values in essential columns.
- Converted movie duration into numerical values.
- Grouped and aggregated data for visualization.

## Data Visualizations
- **Bar Chart:** Comparison of movies and TV shows.
- **Pie Chart:** Percentage distribution of content ratings.
- **Histogram:** Distribution of movie durations.
- **Scatter Plot:** Relationship between release year and number of titles.
- **Horizontal Bar Chart:** Top 10 countries by content count.
- **Line Charts:** Comparison of movie and TV show release trends over time.

## Key Insights
- Movies significantly outnumber TV shows in the dataset.
- TV-MA is the most common content rating, accounting for 36.8% of the cleaned dataset.
- Most movies have a duration of approximately 80–120 minutes.
- The United States has the highest content count, followed by India.
- The number of titles by release year increased significantly after 2010.

## Project Files
- `Netflix_data_visualisation.ipynb` – Data analysis and visualization code.
- `netflix_titles.csv` – Original Netflix dataset.
- Generated charts and visualizations.

## How to Run

Install the required libraries:

```bash
pip install pandas matplotlib
```

Open the Jupyter Notebook and execute all cells. Keep the CSV dataset in the same directory as the notebook.

## Conclusion
This project demonstrates practical skills in data cleaning, exploratory data analysis, data manipulation, and visualization using Python to identify meaningful patterns and trends in Netflix content.
