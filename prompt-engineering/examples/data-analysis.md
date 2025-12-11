# Data Analysis Prompts

Practical prompts for data analysis and insights generation.

## Data Summarization

### Dataset Overview

```
Analyze this dataset and provide a comprehensive overview:

Data description: {description}
Sample data:
"""
{sample_data}
"""

Provide:
1. Data structure summary (columns, types, relationships)
2. Key statistics for numerical fields
3. Distribution insights for categorical fields
4. Data quality observations (missing values, outliers, inconsistencies)
5. Initial hypotheses or patterns noticed
6. Recommended next steps for analysis

Format as a structured report.
```

### Executive Summary

```
Create an executive summary from this data analysis:

Analysis results:
"""
{analysis_results}
"""

Target audience: {audience} (executives / technical team / stakeholders)

Include:
- Key findings (3-5 bullet points)
- Business implications
- Recommended actions
- Risks or caveats

Keep under 300 words. Lead with the most important insight.
```

## Trend Analysis

### Identify Trends

```
Analyze this time series data for trends:

Data:
"""
{time_series_data}
"""

Identify:
1. Overall trend direction (increasing/decreasing/stable)
2. Seasonality patterns
3. Notable anomalies or outliers
4. Inflection points
5. Rate of change

Provide insights in plain language with specific data points as evidence.
```

### Compare Periods

```
Compare these two time periods:

Period 1 ({period1_name}):
"""
{period1_data}
"""

Period 2 ({period2_name}):
"""
{period2_data}
"""

Analyze:
1. Key metrics comparison (with % change)
2. What improved
3. What declined
4. Possible explanations for changes
5. Recommendations based on comparison
```

## Report Generation

### Weekly Report

```
Generate a weekly report from this data:

Week: {week_dates}
Metrics:
"""
{metrics_data}
"""

Previous week for comparison:
"""
{previous_week_data}
"""

Report structure:
1. Executive Summary (2-3 sentences)
2. Key Metrics Table (this week vs last week vs target)
3. Highlights (what went well)
4. Areas of Concern (what needs attention)
5. Action Items for Next Week

Format as a professional report.
```

### Anomaly Report

```
Analyze this data for anomalies and generate a report:

Data:
"""
{data}
"""

Normal ranges/baselines:
{baselines}

For each anomaly found, provide:
1. What: Description of the anomaly
2. When: Time/date of occurrence
3. Magnitude: How far from normal
4. Potential causes: Hypotheses
5. Recommended action: What to investigate or do

Format as an actionable anomaly report.
```

## SQL Query Generation

### Generate SQL from Question

```
Generate a SQL query to answer this question:

Question: {question}

Database schema:
"""
{schema}
"""

Requirements:
- Use standard SQL syntax
- Include comments explaining the logic
- Optimize for readability
- Handle potential NULL values appropriately

SQL query:
```

**Example Input**:
```
question: What are the top 10 customers by total order value in the last 30 days?

schema:
customers (id, name, email, created_at)
orders (id, customer_id, total_amount, status, created_at)
order_items (id, order_id, product_id, quantity, price)
```

**Example Output**:
```sql
-- Top 10 customers by total order value in last 30 days
SELECT 
    c.id AS customer_id,
    c.name AS customer_name,
    c.email,
    SUM(o.total_amount) AS total_order_value,
    COUNT(o.id) AS order_count
FROM customers c
INNER JOIN orders o ON c.id = o.customer_id
WHERE 
    o.created_at >= CURRENT_DATE - INTERVAL '30 days'
    AND o.status = 'completed'  -- Only count completed orders
GROUP BY c.id, c.name, c.email
ORDER BY total_order_value DESC
LIMIT 10;
```

### Explain SQL Query

```
Explain what this SQL query does in plain language:

"""
{sql_query}
"""

Provide:
1. Plain language explanation (for non-technical audience)
2. Step-by-step breakdown of the query logic
3. What the output will look like
4. Any potential issues or optimizations
```

## Data Interpretation

### Interpret Results

```
Interpret these analysis results for a business audience:

Analysis type: {analysis_type}
Results:
"""
{results}
"""

Context: {business_context}

Provide:
1. What the numbers mean in business terms
2. Key takeaways (3-5 points)
3. Implications for the business
4. Recommended actions
5. Caveats or limitations

Avoid technical jargon. Focus on actionable insights.
```

### Statistical Significance

```
Evaluate the statistical significance of these results:

Test type: {test_type}
Results:
"""
{results}
"""

Sample sizes: {sample_sizes}
Confidence level required: {confidence_level}

Provide:
1. Is the result statistically significant? (Yes/No)
2. Explanation of what this means
3. Confidence in the conclusion
4. Recommendations for decision-making
5. Suggestions if more data is needed
```

## Data Cleaning Suggestions

### Identify Data Quality Issues

```
Review this data sample for quality issues:

"""
{data_sample}
"""

Expected format/rules:
{expected_format}

Identify:
1. Missing values (which fields, what %)
2. Invalid formats
3. Outliers or suspicious values
4. Inconsistencies
5. Duplicate indicators

For each issue, suggest:
- How to detect it programmatically
- Recommended handling approach
- Impact if not addressed
```

### Generate Cleaning Code

```
Generate Python code to clean this data:

Data issues identified:
{issues}

Sample data:
"""
{sample}
"""

Generate pandas code that:
1. Handles each identified issue
2. Includes comments explaining each step
3. Logs what was changed
4. Preserves original data for comparison

Python code:
```

## Visualization Recommendations

### Suggest Visualizations

```
Recommend visualizations for this data and analysis goal:

Data description:
"""
{data_description}
"""

Analysis goal: {goal}
Audience: {audience}

For each recommendation, provide:
1. Chart type
2. What to put on each axis/dimension
3. Why this visualization works for the goal
4. Key insights it will highlight
5. Caveats or when not to use it

Recommend 3-5 visualizations in order of priority.
```
