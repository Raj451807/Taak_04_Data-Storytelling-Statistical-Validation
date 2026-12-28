# Task 4 – Sales Data Analysis & Hypothesis Testing

**ApexPlanet Data Analytics Internship**  
**Presented by:** Raj Bipin Sonawane

## Project Overview
This task brings together data preparation, exploratory data analysis, SQL analysis, Power BI dashboard development, and statistical hypothesis testing to generate meaningful business insights from sales data.

## Objectives
- Analyse overall sales performance and business KPIs.
- Identify top-performing products, categories, cities, and customer age groups.
- Develop an interactive Power BI dashboard.
- Test whether average sales differ significantly between male and female customers.

## Tools & Technologies
- Python
- Pandas and SciPy
- SQL
- Power BI
- Microsoft Excel
- Jupyter Notebook / Google Colab

## Hypothesis Testing

**Research Question:**  
Is there a statistically significant difference in average sales between male and female customers?

**Null Hypothesis (H₀):** There is no difference in average sales between male and female customers.

**Alternative Hypothesis (H₁):** Average sales differ between male and female customers.

**Method:** Welch independent two-sample t-test  
**Significance Level:** 0.05

### Results

| Metric | Male | Female |
|---|---:|---:|
| Sample size | 504 | 487 |
| Average sales | ₹1,41,626.67 | ₹1,36,441.39 |

- t-statistic: 0.71593
- p-value: 0.474203
- 95% Confidence Interval: −₹9,027.57 to ₹19,398.14

### Conclusion
Since the p-value is greater than 0.05 and the confidence interval includes zero, we fail to reject the null hypothesis.

The analysis did not find a statistically significant difference in average sales between male and female customers.

## Business Recommendations
- Focus on customer spending patterns rather than gender alone.
- Prioritise retention of high-value customers.
- Monitor high-performing product categories.
- Investigate city-wise and age-group revenue patterns.
- Consider RFM analysis and sales forecasting for future improvements.

## Project Deliverables
- Sales data analysis presentation (PPTX)
- Hypothesis testing summary
- Exploratory data analysis and visualisations
- Power BI dashboard and project report

## Author
**Raj Bipin Sonawane**  
ApexPlanet Data Analytics Intern
