# Movie Database Analysis Using MySQL

## Project Overview

This project uses SQL and MySQL to analyse a relational movie database containing movie details and director information. The analysis explores movie popularity, revenue, audience ratings, release dates, and director performance.

The purpose of the project is to turn raw movie and director records into useful answers to practical questions that can support content research, movie comparisons, and data-driven decision-making.

## Problem Statement

Movie platforms and media businesses work with large volumes of movie and director information. Reviewing these records manually makes it difficult to identify popular movies, compare revenue performance, understand audience ratings, and evaluate director activity.

The challenge is to organise and query the available movie data efficiently so that users can retrieve relevant information and answer business questions accurately.

## User Pain Points

* **Difficulty finding relevant movies:** Searching a large movie list manually can take time when users need movies with the highest popularity or revenue.
* **Limited visibility into performance:** Without sorting and aggregating the data, it is difficult to compare movies using popularity, revenue, and vote-average measures.
* **Scattered information:** Movie details and director information are stored in separate tables, so users need a reliable way to connect them.
* **Time-consuming director research:** Finding a director's movies or comparing directors by the number of movies requires repeated manual checking.
* **Risk of incorrect conclusions:** Results can be misleading if filters, joins, grouping, or sorting are not applied correctly.

## How the Solution Was Made

The project was completed using MySQL and SQL in MySQL Workbench.

1. **Prepared the relational data:** The project uses two main tables, `movies` and `directors`.
2. **Connected related tables:** The `movies.director\_id` field was joined with `directors.id` to retrieve movie and director information together.
3. **Retrieved and filtered records:** `SELECT`, `WHERE`, `IN`, and `LIKE` were used to explore movie records and search for selected directors.
4. **Summarised information:** Aggregate functions such as `COUNT()` were used to count movies and analyse director activity.
5. **Ranked movie performance:** `ORDER BY` and `LIMIT` were used to identify the top movies by popularity and revenue.
6. **Analysed ratings over time:** A date condition was used to find the highest vote-average movie released from 1 January 2000 onward.
7. **Checked director performance:** `JOIN`, `GROUP BY`, and sorting were used to identify directors with the highest movie counts and examine revenue performance.
8. **Validated query logic:** Filters and sorting were reviewed to ensure that the SQL logic matched each question. For example, the project brief defines `gender = 1` as female for the female-director analysis.

## Business Outcome

The SQL analysis provides a structured way to explore movie and director performance. It can help users and media-related teams:

* Identify highly popular movies for further research or content discovery.
* Compare movies based on revenue and audience vote averages.
* Find movies associated with a selected director.
* Understand director activity by counting the movies linked to each director.
* Reduce manual searching by using reusable SQL queries.
* Support evidence-based discussions about movie performance and director portfolios.

**Outcome note:** These are the practical uses and potential business benefits of the analysis. The project is a database-querying exercise; it does not claim measured revenue growth, increased viewership, or other financial impact.

## Tools and Technologies

* **MySQL** — relational database management system.
* **MySQL Workbench** — environment used to write and execute SQL queries.
* **SQL** — language used to retrieve, filter, join, sort, and summarise data.

## Database Tables

### `movies`

Contains movie-related fields such as:

* `id`
* `original\_title`
* `title`
* `budget`
* `popularity`
* `release\_date`
* `revenue`
* `vote\_average`
* `vote\_count`
* `director\_id`

### `directors`

Contains director-related fields such as:

* `id`
* `name`
* `gender`
* `department`

The `movies.director\_id` field is joined to `directors.id` to connect movies with their directors.

## SQL Concepts Practised

* `SELECT` and `WHERE`
* `IN` and `LIKE`
* `COUNT()` and `MAX()`
* `ORDER BY` and `LIMIT`
* `JOIN` and `LEFT JOIN`
* `GROUP BY`
* Date filtering

## Questions Explored

1. How many movies are in the database?
2. Which records belong to James Cameron, Luc Besson, and John Woo?
3. Which directors have names starting with “S”?
4. How many female directors are recorded in the dataset?
5. Who is the 10th female director when records are ordered by director ID?
6. What are the three most popular movies?
7. What are the three highest-revenue movies?
8. Which movie has the highest average vote among movies released from 1 January 2000 onward?
9. Which movie or movies were directed by Brenda Chapman?
10. Which director has made the most movies?
11. Which director is associated with the single highest-revenue movie?

## Example SQL Queries

### Find the three most popular movies

```sql
SELECT original\_title, popularity
FROM movies
ORDER BY popularity DESC
LIMIT 3;
```

### Find the three highest-revenue movies

```sql
SELECT original\_title, revenue
FROM movies
ORDER BY revenue DESC
LIMIT 3;
```

### Find movies directed by Brenda Chapman

```sql
SELECT m.title
FROM movies AS m
JOIN directors AS d
  ON m.director\_id = d.id
WHERE d.name = 'Brenda Chapman';
```

### Find the director with the most movies

```sql
SELECT d.name, COUNT(\*) AS movie\_count
FROM movies AS m
JOIN directors AS d
  ON m.director\_id = d.id
GROUP BY d.id, d.name
ORDER BY movie\_count DESC
LIMIT 1;
```

### Find the director of the single highest-revenue movie

```sql
SELECT d.name, m.title, m.revenue
FROM movies AS m
JOIN directors AS d
  ON m.director\_id = d.id
ORDER BY m.revenue DESC
LIMIT 1;
```

> \*\*Note:\*\* The last query identifies the director of the single highest-revenue movie. It does not calculate each director's total revenue across all their movies.

## Key Learnings

* Practised writing SQL queries to answer data-related questions.
* Learned to combine related tables using joins.
* Used aggregate functions to summarise records.
* Sorted and filtered data to identify top results.
* Improved SQL problem-solving and data exploration skills.
* Learned to validate query logic before interpreting results.

## How to Run

1. Install or open MySQL and MySQL Workbench.
2. Load the project database and its `movies` and `directors` tables.
3. Select the database:

```sql
   USE project\_movie\_database;
   ```

4. Open the project SQL script in MySQL Workbench or another SQL client.
5. Run the queries and review the result grids.

## Repository Contents

* `README.md` — project documentation.
* `movie\_analysis.sql` — SQL query script (use the actual filename of your uploaded SQL file if it differs).
* `movies.csv` — movie dataset.
* `directors.csv` — director dataset.

## Author

**Neelam Supraja**  
Aspiring Data Analyst

## Connect

* **GitHub:**https://github.com/suprajaneelam09-del/SQL---Movies-Database-Project.git.
* **LinkedIn:** www.linkedin.com/in/supraja-neelam-b0ba81382.

