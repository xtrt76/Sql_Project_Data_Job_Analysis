# Introduction
📊 Dive into the data job market! Focusing on data analyst roles, this project explores 💰 top-paying jobs, 🔥 in-demand skills, and 📈 where high demand meets high salary in data analytics.

🔍 SQL queries? Check them out here: [project_sql folder](/project_sql/)

# Background
Driven by a quest to navigate the data analyst job market more effectively, this project was born from a desire to pinpoint top-paid and in-demand skills, streamlining others work to find optimal jobs. 

Data hails from my [SQL Course](https://www.lukebarousse.com/sql). It's packed with insights on job titles, salaries, locations, and essential skills.

### The questions I wanted to answer through my SQL queries were:
1. What are the top-paying data analyst jobs?
2. What skills are required for these top-paying jobs?
3. What skills are most in demand for data analysts?
4. Which skills are associated with higher salaries?
5. What are the most optimal skills to learn?
# Tools used
For my deep dive into the data analyst job market, I harnessed the power of several key tools:
- **SQL:** The backbone of my analysis, allowing me to query the database and unearth critical insights.
- **PostgreSQL:** The chosen database management system, ideal for handling the job posting data.
- **Visual Studio Code:** My go-to for database management and executing SQL queries.
- **Git & GitHub:** Essential for version control and sharing my SQL scripts and analysis, ensuring collaboration and project tracking.
# Analysis
Each query in this project was aimed at investigating specific aspects of the data analyst job market. Here is how I approached each question:

### 1. Top Paying Data Analyst Jobs
To identify the highest-paying roles, I filtered data analyst positions by average yearly salary and location, focusing on remote jobs. This query highlights the high paying opportunities in the field.

```sql
SELECT	
	job_id,
	job_title,
	job_location,
	job_schedule_type,
	salary_year_avg,
	job_posted_date,
    name AS company_name
FROM
    job_postings_fact
LEFT JOIN company_dim ON job_postings_fact.company_id = company_dim.company_id
WHERE
    job_title_short = 'Data Analyst' AND 
    job_location = 'Anywhere' AND 
    salary_year_avg IS NOT NULL
ORDER BY
    salary_year_avg DESC
LIMIT 10;
```
#### Key Insights:

**Wide salary range for top roles** : extending up to hundreds of thousands annually.

**High representation of remote roles**: allowing flexibility in work locations.

**Title diversity spanning Data Analyst**: Data Scientist, and Analytics Lead roles.

### 2. Skills for Top Paying Jobs
To understand what skills are needed for the highest-paying roles, I joined the top 10 jobs with the skills dim table to identify the specific skills required.

```sql
WITH top_paying_jobs AS (
SELECT
    job_id,
    job_title,
    salary_year_avg,
    name AS company_name
FROM
    job_postings_fact
LEFT JOIN company_dim ON job_postings_fact.company_id = company_dim.company_id    
WHERE
    job_title_short = 'Data Analyst' AND 
    job_location = 'Anywhere' AND
    salary_year_avg IS NOT NULL 
ORDER BY
    salary_year_avg DESC
LIMIT 10
)
SELECT 
    top_paying_jobs.*,
    skills
FROM top_paying_jobs
INNER JOIN skills_job_dim ON top_paying_jobs.job_id = skills_job_dim.job_id
INNER JOIN skills_dim ON skills_job_dim.skill_id = skills_dim.skill_id
ORDER BY
salary_year_avg DESC
```
#### Key Insights:

- **SQL** is the most frequently requested skill among top-paying jobs.

- **Python** follows closely as a critical skill for advanced data analysis and automation.

- **Tableau** and other visualization tools are highly demanded to communicate insights.

### 3. In-Demand Skills for Data Analysts
I analyzed the most frequently requested skills across all Data Analyst job postings to determine what employers look for most.

```sql
SELECT
    skills,
    COUNT(skills_job_dim.job_id) AS demand_count
FROM job_postings_fact
INNER JOIN skills_job_dim
    ON job_postings_fact.job_id = skills_job_dim.job_id
INNER JOIN skills_dim
    ON skills_job_dim.skill_id = skills_dim.skill_id
WHERE
    job_title_short = 'Data Analyst' AND 
    job_location = 'Anywhere'
GROUP BY skills
ORDER BY demand_count DESC
LIMIT 5;
```
#### key Insights :

- **Core foundation skills like SQL and Excel** dominate the total volume of job postings.

- **Python and Tableau** remain essential requirements for remote data roles.

| Skills | Demand Count |
| :--- | :--- |
| SQL | 7,291 |
| Excel | 4,611 |
| Python | 4,330 |
| Tableau | 3,745 |
| Power BI | 2,609 |

### 4. Skills Based on Salary
To see which skills command the highest pay, I calculated the average salary associated with each skill.

```sql
SELECT
    skills,
    ROUND(AVG(salary_year_avg), 0) AS avg_salary
FROM job_postings_fact
INNER JOIN skills_job_dim
    ON job_postings_fact.job_id = skills_job_dim.job_id
INNER JOIN skills_dim
    ON skills_job_dim.skill_id = skills_dim.skill_id
WHERE
    job_title_short = 'Data Analyst' 
    AND salary_year_avg IS NOT NULL
    AND job_location = 'Anywhere'
GROUP BY skills
ORDER BY avg_salary DESC
LIMIT 25;
```
#### Key Insights :

- Specialized big data technologies and cloud/machine learning skills command the highest salaries.

- Niche tools often yield higher average pay compared to widespread baseline tools.

| Skills | Average Salary ($) |
| :--- | :--- |
| PySpark | 208,172 |
| Bitbucket | 189,155 |
| Couchbase | 160,515 |
| Watson | 160,515 |
| DataRobot | 155,486 |
| GitLab | 154,500 |
| Swift | 153,750 |
| Jupyter | 152,777 |
| Pandas | 151,821 |
| Elasticsearch | 145,000 |

### 5. Most Optimal Skills to Learn
Combining demand and salary data allowed me to target high-demand, high-paying skills that yield the best return on investment for learning.

```sql
SELECT 
    skills_dim.skill_id,
    skills_dim.skills,
    COUNT(skills_job_dim.job_id) AS demand_count,
    ROUND(AVG(job_postings_fact.salary_year_avg), 0) AS avg_salary
FROM job_postings_fact
INNER JOIN skills_job_dim ON job_postings_fact.job_id = skills_job_dim.job_id
INNER JOIN skills_dim ON skills_job_dim.skill_id = skills_dim.skill_id
WHERE
    job_title_short = 'Data Analyst'
    AND salary_year_avg IS NOT NULL
    AND job_work_from_home = TRUE
GROUP BY
    skills_dim.skill_id
HAVING
    COUNT(skills_job_dim.job_id) > 10
ORDER BY
    avg_salary DESC,
    demand_count DESC
LIMIT 25;
```
#### Key Insights:

- **High-demand programming languages like Python and SQL balance high volume with strong salaries.**

- Cloud platforms **(Snowflake, AWS)** offer high pay with steady demand.

| Skill ID | Skills | Demand Count | Average Salary ($) |
| :--- | :--- | :--- | :--- |
| 8 | Go | 27 | 115,320 |
| 234 | Confluence | 11 | 114,210 |
| 97 | Hadoop | 22 | 113,193 |
| 80 | Snowflake | 37 | 112,948 |
| 74 | Azure | 34 | 111,225 |
| 77 | BigQuery | 13 | 109,654 |
| 76 | AWS | 32 | 108,317 |
| 4 | Java | 17 | 106,906 |
| 194 | SSIS | 12 | 106,683 |
| 233 | Jira | 20 | 104,918 |

# What I learned
**Through this project, I've enhanced my SQL skillset significantly:**

- **Complex Query Building** : Mastered CTEs, subqueries, and table joins to aggregate large datasets efficiently.

- **Data-Driven Analysis**: Learned how to turn raw database records into clear business insights.

- **Optimization**: Filtered and cleaned messy job posting data to focus strictly on relevant roles and salary metrics.
# Conclusions
### Insights
1. **Core Skills** : SQL and Excel remain mandatory building blocks for almost any data analyst position.

2. **High-Value Skills** : Specialized cloud tools and machine learning libraries carry the highest premium in compensation.

3. **Remote Market** : Remote analyst jobs offer competitive salaries while requiring strong self-sufficiency in core technical stacks.

### Closing Thoughts
This project provided a clear roadmap of where to focus effort when preparing for a career in data analysis, highlighting the sweet spot between market demand and financial return.In addition to sharpening my technical skills & query writing & logical thinking.