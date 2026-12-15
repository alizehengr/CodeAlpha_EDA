# CodeAlpha_EDA

Exploratory Data Analysis of 1,000 books scraped from books.toscrape.com.
Built for the CodeAlpha Data Analytics Internship, Task 2.

Dataset

+---------+--------------------------------------------------+
| Item    | Detail                                           |
+---------+--------------------------------------------------+
| Source  | My web scraping project (CodeAlpha_webscraping)  |
| File    | books.csv                                        |
| Size    | 1,000 rows x 5 columns                           |
| Columns | title, price_gbp, rating, stock, link            |
+---------+--------------------------------------------------+

Questions I asked

1. How are book prices distributed?
2. How are star ratings distributed? Are they balanced?
3. Is price related to rating?
4. Are there unusually priced books (outliers)?
5. Are there data quality problems?

Tools

Python, Pandas, NumPy, Matplotlib, Seaborn, SciPy

Key findings

Data quality

• No missing values in any column.
• No duplicate links. One title appears twice ("The Star-Touched Queen"), but the two rows have different prices and links, so they are different editions and I kept both.
• stock is "In stock" for all 1,000 books, so it carries no information and was not used in the analysis.
• Ratings were converted from words ("One" to "Five") to numbers 1 to 5.

Price

+--------------------+---------+
| Statistic          | Value   |
+--------------------+---------+
| Mean               | £35.07  |
| Median             | £35.98  |
| Standard deviation | £14.45  |
| Minimum            | £10.00  |
| 25th percentile    | £22.11  |
| 75th percentile    | £47.46  |
| Maximum            | £59.99  |
| Skewness           | -0.04   |
| Outliers (IQR)     | 0       |
+--------------------+---------+

Prices are almost symmetric and spread fairly evenly across the £10 to £60 range. The IQR fences were -£15.92 and £85.48, and no book falls outside them.

Ratings

+-------+-------+--------+
| Stars | Books | Share  |
+-------+-------+--------+
|   1   |  226  | 22.6%  |
|   2   |  196  | 19.6%  |
|   3   |  203  | 20.3%  |
|   4   |  179  | 17.9%  |
|   5   |  196  | 19.6%  |
+-------+-------+--------+

A chi-square test for equal shares gave p = 0.215, so the ratings are statistically evenly spread.

Price vs rating

+-------+-------+------------+--------------+---------+
| Stars | Books | Mean price | Median price | Std dev |
+-------+-------+------------+--------------+---------+
|   1   |  226  |   £34.56   |    £34.77    |  13.95  |
|   2   |  196  |   £34.81   |    £36.22    |  13.61  |
|   3   |  203  |   £34.69   |    £33.78    |  14.70  |
|   4   |  179  |   £36.09   |    £37.80    |  15.08  |
|   5   |  196  |   £35.37   |    £36.90    |  15.05  |
+-------+-------+------------+--------------+---------+

Statistical tests

+-----------------------+-------------------------+-----------------------------------+
| Test                  | Result                  | Meaning                           |
+-----------------------+-------------------------+-----------------------------------+
| Pearson correlation   | r = 0.028, p = 0.374    | No linear relationship            |
| Spearman correlation  | rho = 0.029, p = 0.356  | No rank relationship              |
| One-way ANOVA         | F = 0.366, p = 0.833    | Mean price same for all ratings   |
| Kruskal-Wallis        | H = 1.564, p = 0.815    | Price spread same for all ratings |
| Chi-square (ratings)  | chi2 = 5.79, p = 0.215  | Ratings are evenly spread         |
+-----------------------+-------------------------+-----------------------------------+

Every p-value is well above 0.05, so I could not reject the hypothesis that mean price is the same for every rating. Price does not predict rating in this dataset.

Conclusion

The books are priced almost uniformly between £10 and £60, ratings are evenly distributed, and a book's price tells you nothing about its star rating. The catalogue has no outliers and very clean data. This is a practice site, so these patterns likely reflect how its sample data was generated rather than real customer behaviour.

Methods used

• Data cleaning and type conversion with Pandas
• Descriptive statistics and skewness
• Chi-square goodness-of-fit test (rating balance)
• Pearson and Spearman correlation
• One-way ANOVA and Kruskal-Wallis test (price across ratings)
• IQR rule for outlier detection
• Histogram, count plot and box plots (Seaborn/Matplotlib), saved as eda_plots.png

Repository contents

• Exploratory_Data_Analysis.ipynb: full analysis with outputs
• books.csv: scraped dataset
• eda_plots.png: summary plots

How to run

1. Click the Open in Colab badge above.
2. Make sure books.csv is available in the Colab session (upload it, or use the scraping cell).
3. Run all cells.

Author
Alizeh Asif

Completed as part of the CodeAlpha Data Analytics Internship.

