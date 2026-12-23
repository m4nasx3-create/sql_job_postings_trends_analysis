# Business Analyst Job Market Analysis

Which skills should an aspiring Business Analyst learn first? I used SQL to compare skill demand and salary across job postings.

**Answer:** start with SQL, Excel and Tableau for demand, then add Python for higher pay.

## Key findings

- **SQL is the most requested skill** in remote Business Analyst postings (1,266), ahead of Excel (983) and Tableau (728).
- **Python postings pay more.** They average $104,277, compared with $95,292 for SQL and $87,212 for Excel.
- **Tableau combines demand and pay:** 212 postings with a listed salary, averaging $98,794.
- **The top 10 remote roles pay $134,550 to $220,000.** SQL and Python each appear in 5 of them.

## Questions and queries

| # | Question | Query |
|---|---|---|
| 1 | Which remote roles pay the most, and what skills do they need? | [1_top_paying_jobs_and_skills.sql](sql/1_top_paying_jobs_and_skills.sql) |
| 2 | Which skills are most in demand for remote roles? | [2_in_demand_remote_skills.sql](sql/2_in_demand_remote_skills.sql) |
| 3 | Which skills have the highest average salary? | [3_top_paying_skills.sql](sql/3_top_paying_skills.sql) |
| 4 | Which skills offer both demand and good pay? | [4_optimal_skills.sql](sql/4_optimal_skills.sql) |

## Results

### 1. Top-paying remote roles

![Bar chart of the 10 highest-paying remote Business Analyst roles](assets/top_paying_roles.png)

![Bar chart of the skills listed in the top-paying roles](assets/top_paying_skills.png)

Eight of the ten roles list skills.

### 2. Most in-demand skills (remote roles)

| Skill | Postings |
|---|---:|
| SQL | 1,266 |
| Excel | 983 |
| Tableau | 728 |
| Power BI | 555 |
| Python | 546 |

### 3. Highest average salary by skill

| Skill | Average salary |
|---|---:|
| Chef | $220,000 |
| NumPy | $157,500 |
| Ruby | $150,000 |
| Hadoop | $139,201 |
| Julia | $136,100 |

This list has no minimum posting count, so a rare skill can rank high on very few jobs. Use question 4 to decide what to learn.

### 4. Best balance of demand and salary

Skills with more than 10 postings that list a salary, sorted by demand:

| Skill | Postings | Average salary |
|---|---:|---:|
| SQL | 312 | $95,292 |
| Excel | 226 | $87,212 |
| Tableau | 212 | $98,794 |
| Python | 143 | $104,277 |
| Power BI | 139 | $92,059 |
| PowerPoint | 74 | $88,182 |
| R | 73 | $105,969 |

## Limitations

- Salary figures cover only postings that disclose pay.
- Higher pay alongside a skill doesn't prove the skill causes it; seniority also matters.
- The dataset stores SAS under two skill IDs, so it can appear twice in query results.

## Tools and data

SQL, PostgreSQL, VS Code and Git. The data comes from [Luke Barousse's SQL course](https://lukebarousse.com/sql). ChatGPT generated the charts from my query results.

## SQL skills used

CTEs, multi-table joins, aggregation, `HAVING` filters and sorting.
