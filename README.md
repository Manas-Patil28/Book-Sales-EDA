# Book-Sales-EDA
📚 Book Sales EDA
🔎 Project Overview
This project performs Exploratory Data Analysis (EDA) on a cleaned dataset of book sales. The analysis explores publishing trends, genres, ratings, sales performance, and language distribution to identify insights about the book market.
🎯 Objectives
Clean and preprocess book sales data
Explore publishing year trends and genre distributions
Analyze author performance and book ratings
Visualize relationships between ratings, sales, and prices
Identify top authors by gross sales
📂 Dataset
File Used: Books_Data_Clean.csv

Key Columns:

Book Name – Title of the book

Author – Author of the book

Publishing Year – Year the book was published

Genre – Book category

Language_code – Language of the book

Sale Price – Price of the book

Units Sold – Number of copies sold

Gross Sales – Total revenue

Book_average_rating – Average reader rating

Book_ratings_count – Number of ratings

Author_Rating – Average rating of the author

🛠️ Tools & Libraries

Python

Pandas & NumPy – Data cleaning & manipulation

Matplotlib & Seaborn – Data visualization

Jupyter Notebook

📊 EDA Steps

Data Cleaning

Removed books published before 1900

Dropped missing values in Book Name

Checked duplicates and unique values

Exploratory Analysis & Visualizations

Publishing Trends: Histogram of publishing years

Genre Distribution: Bar chart of number of books by genre

Author Ratings: Mean ratings by author (sorted)

Ratings Distribution: Boxplots of rating counts per genre

Sales vs. Price: Scatter plot of sale price vs. units sold

Language Distribution: Pie chart of book languages

Ratings Insights: Scatter plot of average rating vs. rating count

Top Authors: Bar chart of top 10 authors by gross sales

Units Sold Over Time: Line plot of total units sold per year

Advanced Analysis

Boxplot of units sold by author rating

Minimum rating count per author rating group

📈 Key Insights

Most books were published after 1900, with notable growth in later years.

Fiction-related genres dominate the dataset.

Some authors achieve high average ratings, while others excel in sales despite lower ratings.

Higher sale price does not always lead to fewer units sold — some premium books still sell well.

English dominates language distribution, with a few other languages present.

Only a handful of authors account for the majority of gross sales.

Total units sold show fluctuating trends across years.



