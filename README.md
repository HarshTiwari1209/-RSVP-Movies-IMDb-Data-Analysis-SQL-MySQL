# RSVP Movies — IMDb Data Analysis using SQL

## Project Overview

This project analyses an IMDb movie dataset for the RSVP Movies business case. It uses SQL to explore movie releases, genres, ratings, production companies, directors, actors, actresses, and audience engagement.

The objective is to translate business questions into database queries and use the resulting analysis to inform decisions about genres, talent, release timing, and production partnerships.

**Project type:** SQL-based data analysis / business case study  
**SQL dialect:** MySQL (the script uses MySQL functions such as `MONTH()`, `DATEDIFF()`, `POSITION()`, and `LIMIT`).

## Business Questions and Analysis

The SQL script contains 29 questions organised into four broad segments.

### 1. Database exploration and movie trends
- Counted records in the six core tables.
- Checked null values in the `movie` table.
- Analysed yearly and monthly movie-release counts.
- Counted movies produced in the USA or India in 2019.
- Explored available genres, genre counts, single-genre movies, average duration by genre, and genre rankings.

### 2. Ratings and production analysis
- Examined minimum and maximum rating metrics.
- Ranked movies by average IMDb rating.
- Summarised movies by median rating.
- Identified production companies with highly rated movies.
- Analysed genre-wise releases in a specified month, year, country, and vote threshold.
- Queried highly rated movies by title pattern and release date.
- Compared audience votes for German and Italian movies.

### 3. People and audience engagement
- Checked missing values in the `names` table.
- Identified directors and actors associated with highly rated movies.
- Ranked production houses by total audience votes.
- Calculated vote-weighted average ratings for actors in Indian movies and actresses in Hindi movies.
- Classified highly voted thriller movies into rating-based categories.

### 4. Advanced analysis
- Calculated genre-wise running totals and moving averages of average movie duration.
- Ranked the highest-grossing movies by year within the top three genres.
- Identified production companies associated with multilingual hit movies.
- Ranked actresses based on superhit Drama movies.
- Analysed director-level metrics, including movie counts, average time between releases, average ratings, total votes, rating range, and total movie duration.

## SQL Skills Demonstrated

- `SELECT`, `WHERE`, `ORDER BY`, `GROUP BY`, and `HAVING`
- Aggregate functions: `COUNT`, `SUM`, `AVG`, `MIN`, and `MAX`
- Joins across multiple tables
- Subqueries and Common Table Expressions (CTEs)
- Window functions: `RANK()`, `DENSE_RANK()`, and `LEAD()`
- Conditional logic with `CASE`
- Date and string functions
- Vote-weighted average calculations
- Ranking and comparative analysis

## Key Business Takeaways

The accompanying Executive Summary recommends that RSVP Movies consider:
- Drama and Thriller as important genres based on the dataset's genre volume and audience response.
- March as a release month worth evaluating based on the observed release pattern.
- Multilingual productions and internationally recognised production-house collaborations as possible ways to broaden audience reach.
- Combining experienced directors with Indian actors who perform strongly on vote-weighted ratings.

These are interpretations and recommendations drawn from the supplied analysis and dataset; they should not be treated as universal claims about the film industry.

## Repository Structure

```text
RSVP-Movies-SQL-Analysis/
├── sql/
│   └── RSVP_Movies_Analysis.sql
├── reports/
│   └── Executive_Summary.pdf
└── README.md
```

## How to Run

1. Set up a MySQL environment.
2. Obtain the IMDb dataset and create/import the required database and tables.
3. Ensure the database is named `imdb`, or update the `USE imdb;` statement in the SQL script.
4. Confirm that the tables and column names match those referenced in the queries.
5. Open `sql/RSVP_Movies_Analysis.sql` in MySQL Workbench or another MySQL client.
6. Execute the queries in sequence, reviewing the comments and result sets.

## Database Tables Referenced

The script expects these tables:
- `movie`
- `genre`
- `director_mapping`
- `role_mapping`
- `names`
- `ratings`

The dataset and database schema are not included in this repository. You will need to obtain and load the source data separately.

## Notes and Limitations

- The project contains SQL queries and a written executive summary; the source database and query-result exports were not supplied with the uploaded files.
- Results depend on the underlying dataset and its schema.
- The weighted actor/actress ratings use total votes as weights, as implemented in the submitted SQL.
- The director-level query uses a `LEAD()` window function to calculate intervals between a director's movie release dates. Review the grouping and ordering logic against the target MySQL version and SQL mode before presenting it as production-ready.
- Some business conclusions in the Executive Summary are recommendations based on observed associations, not proof of causation.

## Files

- **`sql/RSVP_Movies_Analysis.sql`** — SQL queries for all 29 business questions.
- **`reports/Executive_Summary.pdf`** — supplied executive summary of findings and recommendations.
