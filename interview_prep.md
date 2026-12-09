# Data Analytics Interview Preparation

## 1. Technical Interview Questions

### Question 1: What is a LEFT JOIN in SQL?

A LEFT JOIN combines information from two tables. It returns all records from the left table and matching records from the right table. Where there is no match, the right table columns contain NULL.

I would use it when I need to keep all records from one table, even when some do not have matching information in another table.

### Question 2: What is the difference between mean and median?

The mean is the average of all values, calculated by adding them together and dividing by the number of values.

The median is the middle value when the data is arranged in order.

I would use the median when a dataset contains extreme values because it is less affected by outliers. For example, when analysing customer spending, a few unusually large purchases can increase the mean.

### Question 3: What is a p-value, and what does it mean?

A p-value helps us understand whether a result from a statistical test is likely to be a real difference or could have happened by chance.

We commonly use 0.05 as the cut-off point.

If the p-value is below 0.05, the result is statistically significant. This means there is enough evidence to say there may be a real difference.

If the p-value is above 0.05, there is not enough evidence to say there is a real difference.

For example, if I compare sales between two groups and get a p-value of 0.03, the result is statistically significant.

A p-value does not prove that one thing caused another.

### Question 4: How would you investigate a sudden drop in sales?

I would first check whether the data is complete and accurate. Then I would compare sales across different periods, products, countries and customer groups to identify where the decline is happening.

I would investigate possible reasons such as reduced customer demand, stock shortages, pricing changes or seasonal patterns.

Finally, I would present my findings using charts or a dashboard and recommend actions based on the results.

### Question 5: What is the difference between Pandas groupby() and SQL GROUP BY?

Both are used to organise data into groups and calculate totals, averages or counts.

- Pandas `groupby()` is used to group and analyse data in Python DataFrames.
- SQL `GROUP BY` is used to group records in a database and perform calculations.

I would use these operations to compare sales across products, countries or customer groups.

**Pandas example:**

```python
sales_by_country = df.groupby("Country")["Revenue"].sum()
print(sales_by_country)
```

**SQL example:**

```sql
SELECT Country, SUM(Revenue) AS total_revenue
FROM sales
GROUP BY Country;
```

## 2. Behavioural Interview Questions – STAR Method

STAR stands for:

- **Situation:** Explain the background.
- **Task:** Describe what you were responsible for.
- **Action:** Explain what you did.
- **Result:** Describe the outcome.

### Question 6: Tell me about a time you had to work with detailed information and identify an error.

**Situation:** In my Quality Assurance role, I regularly review work records and processes where accuracy is important.

**Task:** I needed to identify errors, check whether procedures were followed and ensure that issues were properly addressed.

**Action:** I carefully reviewed the information, compared it against the required standards, documented the issues I found and shared feedback for correction.

**Result:** This helped identify quality gaps and reinforced the importance of accuracy, attention to detail and proper documentation. These are also important skills when checking and analysing datasets.

### Question 7: Tell me about a time you had to learn something new to complete a task.

**Situation:** During my Data Analytics training, I needed to move beyond theoretical knowledge and gain practical experience working with datasets.

**Task:** I wanted to develop the skills needed to clean data, analyse information and communicate findings.

**Action:** I practised using Python, Pandas, NumPy and SQL through assignments and my capstone project. I also learned how to create visual reports using Looker Studio and used feedback to improve my work.

**Result:** I gained practical experience working through the data analysis process and became more confident using analytical tools to answer business questions.

## 3. Final Interview Tips

1. Start by introducing my background in Quality Assurance and explain how I became interested in Data Analytics.
2. When discussing a project, explain the business problem, the tools I used and what I discovered.
3. Give clear examples of how I have used Python, SQL and Looker Studio in my assignments.
4. Explain technical concepts in my own words and use simple examples where possible.
5. Show how my attention to detail from Quality Assurance can help me identify errors and maintain data accuracy.
6. Connect my answers to how data can help businesses understand customers and improve performance.
7. Be honest about what I know, what I am still learning and how I approach unfamiliar problems.

## 4. Career Goal


## 1. Technical Interview Questions

### Question 1: What is a LEFT JOIN in SQL?

A LEFT JOIN combines information from two tables. It returns all records from the left table and matching records from the right table. Where there is no match, the right table columns contain NULL.

I would use it when I need to keep all records from one table, even when some do not have matching information in another table.

### Question 2: What is the difference between mean and median?

The mean is the average of all values, calculated by adding them together and dividing by the number of values.

The median is the middle value when the data is arranged in order.

I would use the median when a dataset contains extreme values because it is less affected by outliers. For example, when analysing customer spending, a few unusually large purchases can increase the mean.

### Question 3: What is a p-value, and what does it mean?

A p-value helps determine whether there is enough statistical evidence against the null hypothesis.

A common significance level is 0.05.

- If the p-value is below 0.05, the result is statistically significant, and I reject the null hypothesis.
- If the p-value is above 0.05, I do not have enough evidence to reject the null hypothesis.

A p-value does not measure the size or business importance of an effect, and it does not prove causation.

### Question 4: How would you investigate a sudden drop in sales?

I would first check whether the data is complete and accurate. Then I would compare sales across different periods, products, countries and customer groups to identify where the decline is happening.

I would investigate possible reasons such as reduced customer demand, stock shortages, pricing changes or seasonal patterns.

Finally, I would present my findings using charts or a dashboard and recommend actions based on the results.

### Question 5: What is the difference between Pandas groupby() and SQL GROUP BY?

Both are used to organise data into groups and calculate totals, averages or counts.

- Pandas `groupby()` is used to group and analyse data in Python DataFrames.
- SQL `GROUP BY` is used to group records in a database and perform calculations.

I would use these operations to compare sales across products, countries or customer groups.

**Pandas example:**

```python
sales_by_country = df.groupby("Country")["Revenue"].sum()
print(sales_by_country)
```

**SQL example:**

```sql
SELECT Country, SUM(Revenue) AS total_revenue
FROM sales
GROUP BY Country;
```

## 2. Behavioural Interview Questions – STAR Method

STAR stands for:

- **Situation:** Explain the background.
- **Task:** Describe what you were responsible for.
- **Action:** Explain what you did.
- **Result:** Describe the outcome.

### Question 6: Tell me about a time you had to work with detailed information and identify an error.

**Situation:** In my Quality Assurance role, I regularly review work records and processes where accuracy is important.

**Task:** I needed to identify errors, check whether procedures were followed and ensure that issues were properly addressed.

**Action:** I carefully reviewed the information, compared it against the required standards, documented the issues I found and shared feedback for correction.

**Result:** This helped identify quality gaps and reinforced the importance of accuracy, attention to detail and proper documentation. These are also important skills when checking and analysing datasets.

### Question 7: Tell me about a time you had to learn something new to complete a task.

**Situation:** During my Data Analytics training, I needed to move beyond theoretical knowledge and gain practical experience working with datasets.

**Task:** I wanted to develop the skills needed to clean data, analyse information and communicate findings.

**Action:** I practised using Python, Pandas, NumPy and SQL through assignments and my capstone project. I also learned how to create visual reports using Looker Studio and used feedback to improve my work.

**Result:** I gained practical experience working through the data analysis process and became more confident using analytical tools to answer business questions.

## 3. Final Interview Tips

1. Start by introducing my background in Quality Assurance and explain how I became interested in Data Analytics.
2. When discussing a project, explain the business problem, the tools I used and what I discovered.
3. Give clear examples of how I have used Python, SQL and Looker Studio in my assignments.
4. Explain technical concepts in my own words and use simple examples where possible.
5. Show how my attention to detail from Quality Assurance can help me identify errors and maintain data accuracy.
6. Connect my answers to how data can help businesses understand customers and improve performance.
7. Be honest about what I know, what I am still learning and how I approach unfamiliar problems.

## 4. Career Goal

My career goal is to become a skilled Data Analyst who can turn raw data into meaningful business insights. I want to continue developing my skills in Python, SQL, data analysis and visualisation while gaining practical experience solving business problems. In the long term, I hope to contribute to better decision-making by helping organisations understand their customers, measure performance and identify opportunities for growth.
