# CodeAlpha_EDA
CodeAlpha_EDA

Task

Exploratory Data Analysis (EDA) for the CodeAlpha Data Analytics Internship (Task 2).

Objective

Explore the scraped books dataset to understand its structure, identify patterns, test a statistical hypothesis, and detect anomalies before building visualizations.

Dataset

• File: books.csv
• Size: 100 rows × 5 columns (a sample from the first 5 pages of books.toscrape.com)
• Columns:
  ◦ title: book title
  ◦ price_gbp: price in British pounds (£)
  ◦ rating: star rating as text (One to Five)
  ◦ stock: availability status
  ◦ link: URL of the book page
• Added during analysis: rating_num, the star rating converted to a number (1 to 5)

Questions Asked

1. What is the structure and data quality of the dataset?
2. What is the distribution of book prices?
3. How are star ratings distributed across the sample?
4. Is there a relationship between a book's price and its star rating?
5. Are there any price outliers or data anomalies?

Key Findings

• Data quality: 100 rows, 0 missing values and 0 duplicate titles. Ratings were mapped from text to numbers for analysis.
• Price distribution: Prices vary across the sample, with most books priced around the middle of the range.
• Ratings: Books are spread across all five star categories.
• Price vs. rating: The correlation between price and rating is very weak, close to zero.
• Hypothesis test (ANOVA): A one-way ANOVA returned a p-value of 0.436 (p > 0.05). We fail to reject the null hypothesis, so there is no statistically significant difference in average price across star ratings.
• Anomalies: The IQR method found minimal to no extreme price outliers.

Tools Used

• Python (Google Colab)
• pandas and NumPy: data manipulation
• Matplotlib and Seaborn: EDA visualizations
• SciPy: statistical hypothesis testing (ANOVA)

Repository Contents

• CodeAlpha_EDA.ipynb: notebook with the full EDA code and outputs
• books.csv: dataset used for the analysis
• README.md: project documentation

How to Run

1. Open CodeAlpha_EDA.ipynb in Google Colab or Jupyter.
2. Upload books.csv to the same environment.
3. Run all cells in order.

Author

Alizeh Asif, CodeAlpha Data Analytics Intern

• Instagram: @al1xeh
• LinkedIn: Alizeh Asif
