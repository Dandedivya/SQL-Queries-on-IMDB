# 🎬 IMDb SQL Data Analysis

![SQL](https://img.shields.io/badge/SQL-Data%20Analysis-blue)
![SQLite](https://img.shields.io/badge/SQLite-Database-green)
![Python](https://img.shields.io/badge/Python-SQL%20Execution-yellow)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange)

A SQL-based data analysis project using an IMDb movie database to explore movies, actors, directors, genres, languages, and relationships within the film industry.

The project demonstrates practical SQL querying across a relational database, including joins, aggregations, filtering, subqueries, Common Table Expressions (CTEs), and multi-step analytical queries.

## 📊 Project Overview

This project uses a relational IMDb movie database to perform SQL-based analysis across movies, actors, directors, genres, languages, and other movie-related entities.

The analysis focuses on answering practical questions about the film industry, such as:

- Identifying directors of comedy movies released in leap years
- Finding actors who appeared in movies across different time periods
- Identifying directors who have directed 10 or more movies
- Analyzing movies with only female actors
- Finding movies with the largest cast sizes
- Identifying the decade with the highest number of movies
- Analyzing actor-director collaboration patterns
- Finding actors with a specific connection to Shah Rukh Khan through co-acting relationships

## 🗄️ Database Schema

The project uses a relational IMDb database containing information about movies, people, genres, languages, countries, locations, directors, and cast members.

The database includes core entities such as:

- **Movie** — Movie title, year, rating, and number of votes
- **Person** — Actor, director, and other people associated with movies
- **Genre** — Movie genre information
- **Language** — Movie language information
- **Country** — Country information
- **Location** — Filming/location information
- **M_Cast** — Relationship between movies and actors
- **M_Director** — Relationship between movies and directors
- **M_Producer** — Relationship between movies and producers
- **M_Genre** — Relationship between movies and genres
- **M_Language** — Relationship between movies and languages
- **M_Country** — Relationship between movies and countries
- **M_Location** — Relationship between movies and locations

### Schema Diagram

![IMDb Database Schema](db_schema.jpeg)

## 🧠 SQL Concepts Demonstrated

- **SELECT & Filtering** — Retrieving and filtering movie and person records
- **JOINs** — Combining data across movies, people, cast, directors, and other related tables
- **DISTINCT** — Removing duplicate records from analytical results
- **GROUP BY** — Aggregating movies, actors, and directors by different dimensions
- **Aggregate Functions** — Using `COUNT()` and `MAX()` for analysis
- **HAVING** — Filtering grouped results based on aggregate conditions
- **ORDER BY** — Sorting analytical results
- **Subqueries** — Using nested queries to solve multi-step analytical problems
- **Common Table Expressions (CTEs)** — Breaking complex queries into logical intermediate steps
- **String Functions** — Using `TRIM()` and `SUBSTR()` for data cleaning and year extraction
- **Data Type Conversion** — Using `CAST()` to process movie years
- **Conditional Logic** — Applying logical conditions for leap-year and relationship analysis

## 💡 Key Analysis Results

- Identified **232 directors and movies** matching the comedy + leap-year criteria.
- Found **17 actors** who appeared in the movie *Anand* (1971).
- Identified **300 actors** who appeared in films both before 1970 and after 1990.
- Found **58 directors** who directed at least 10 movies, with **David Dhawan** having the highest count at 39.
- Identified movies containing only female actors and analyzed their distribution across years.
- Identified *Ocean's Eight* as having the largest cast in the analyzed results, with **238 distinct actors**.
- Found **2008–2017** as the decade with the highest number of movies, with **1,023 movies**.
- Analyzed actor-director collaboration patterns, including actors who worked more frequently with **Yash Chopra** than with other directors.
- Explored co-acting relationships to identify actors with a **Shah Rukh number of 2**.

## 🛠️ Tools & Technologies

- **SQL** — Data querying, filtering, aggregation, and relational analysis
- **SQLite** — Relational database used for the IMDb dataset
- **Python** — Executing SQL queries and working with query results
- **Pandas** — Loading and displaying SQL query results
- **Jupyter Notebook** — SQL analysis and documentation

## 📁 Project Structure

```text
SQL-Queries-on-IMDB/
│
├── Db-IMDB-Assignment.db
├── SQL sample queries.ipynb
├── db_schema.jpeg
├── sql_question.pdf
├── README.md
└── LICENSE
```

### File Description

| File | Description |
|---|---|
| `Db-IMDB-Assignment.db` | SQLite database containing the IMDb dataset |
| `SQL sample queries.ipynb` | Jupyter Notebook containing SQL queries and analysis |
| `db_schema.jpeg` | Database schema diagram |
| `sql_question.pdf` | SQL analysis questions used in the project |
| `README.md` | Project documentation |
| `LICENSE` | Project license |

## 🚀 How to Run

### 1. Clone the repository

```bash
git clone https://github.com/Dandedivya/SQL-Queries-on-IMDB.git
cd SQL-Queries-on-IMDB
```

### 2. Open the Jupyter Notebook

Launch Jupyter Notebook or JupyterLab and open:

```text
SQL sample queries.ipynb
```

### 3. Run the SQL analysis

The notebook connects to the SQLite database:

```text
Db-IMDB-Assignment.db
```

and executes the SQL queries against the IMDb dataset.

## 👩‍💻 Created By

**Divya Dande**
