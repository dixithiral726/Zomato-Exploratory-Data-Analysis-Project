# 🍽️ Zomato Restaurant Data Analysis
### Exploratory Data Analysis using Python

## 📌 Project Overview

This project focuses on exploring and analyzing Zomato restaurant data to understand restaurant categories, customer engagement, ratings, online ordering patterns, table booking availability, and approximate dining costs.

The analysis uses Python libraries to clean, explore, summarize, and visualize restaurant data.

## 🎯 Project Objectives

- Understand the structure of the restaurant dataset.
- Clean and prepare data for analysis.
- Analyze restaurant categories and customer votes.
- Explore restaurant ratings and customer engagement.
- Compare online ordering and table booking availability.
- Identify patterns in approximate dining costs.

## 🛠️ Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab / Jupyter Notebook

## 📂 Dataset Overview

The dataset contains **148 restaurant records and 7 columns**.

| Column | Description |
|---|---|
| Restaurant Name | Name of the restaurant |
| Online_Order | Online ordering availability |
| Book_Table | Table booking availability |
| Rate | Restaurant rating |
| Votes | Number of customer votes |
| Approx_Cost | Approximate cost for two people |
| Listed_In(Type) | Restaurant category |

## 🧹 Data Cleaning

The following data-cleaning steps were performed:

- Loaded the dataset using Pandas.
- Inspected the dataset using `head()`, `info()`, and `describe()`.
- Converted restaurant ratings from text format (e.g. 4.1/5) into numeric values.
- Converted column names into lowercase.
- Renamed the approximate cost column to `approx_cost`.
- Checked missing values and duplicate records.

**Data Cleaning Results:**
- Missing values: 0
- Duplicate records: 0
- Rating column converted into numeric format.

## 📊 Exploratory Data Analysis (EDA)

The following questions were explored during the analysis:

1. Which restaurant type received the most customer votes?
2. Which restaurant type is most common?
3. Which five restaurants have the highest number of votes?
4. Do ratings and votes move together?
5. Which restaurant type has the highest average rating?
6. Which category has the highest average cost for two people?
7. How common is table booking?
8. What rating appears most often?
9. Do records with online ordering have higher ratings?
10. Which categories have the most records without online ordering?

## 🔍 Key Findings

1. **Most Common Category:** Dining is the most common category, with 110 records (74.3%).
2. **Customer Votes:** Dining received the highest total votes, with 20,363.
3. **Most Voted Restaurant:** Empire Restaurant received the highest number of votes (4,884).
4. **Ratings and Votes:** Ratings and votes have a moderate positive correlation of approximately 0.49.
5. **Highest Average Rating:** The "other" category has the highest average rating of approximately 3.91.
6. **Highest Average Cost:** Buffet restaurants have the highest average cost for two people (671.43).
7. **Table Booking:** Only 8 records (5.4%) offer table booking.
8. **Most Common Rating:** 3.8 is the most frequently occurring rating.
9. **Online Ordering:** Restaurants offering online ordering have a higher average rating (3.86) compared to those without online ordering (3.49).
10. **Online Ordering by Category:** Dining has the highest number of records without online ordering (77).

## 📝 Conclusion

The analysis shows that Dining is the largest restaurant category and receives the highest total customer votes. Buffet restaurants have the highest average cost for two people, while the "other" category has the highest average rating.

Table booking is uncommon in the dataset, and restaurants offering online ordering have higher average ratings.

This project helped explore restaurant data using Python, perform data cleaning, apply grouping and aggregation, and create visualizations to identify meaningful patterns.

**Note:** All findings are based on the 148 supplied restaurant records and should not be generalized to all Zomato restaurants.

---

⭐ **Project:** Zomato Restaurant Data Analysis  
📊 **Type:** Exploratory Data Analysis (EDA)  
🐍 **Language:** Python
