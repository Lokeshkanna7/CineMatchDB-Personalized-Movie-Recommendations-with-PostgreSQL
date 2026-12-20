# CineMatchDB — Movie Recommendations with PostgreSQL

**Relational data modeling · SQL analytics · Content-based discovery**

CineMatchDB organizes movie metadata, ratings, genres and credits for SQL-based content discovery. The project uses the [Netflix 2021 dataset](https://www.kaggle.com/datasets/syedmubarak/netflix-dataset-latest-2021).

## Try a two-row credit example

Run once against a new local database with PostgreSQL client tools. The example rolls back its records.

```bash
createdb cinematch_demo
psql -X -v ON_ERROR_STOP=1 -d cinematch_demo -f create.sql
```

```sql
BEGIN;
INSERT INTO Movies_Table (moviesID, Title) VALUES (1, 'First light'), (2, 'North');
INSERT INTO Person (personID, name) VALUES (1, 'Example actor');
INSERT INTO MovieActor VALUES (1, 1), (2, 1);
SELECT p.name, count(*) AS films
FROM Person p JOIN MovieActor a USING (personID)
GROUP BY p.personID, p.name;
ROLLBACK;
```

Expected result on an empty schema is one actor with two films. A second copy of the same movie and actor pair violates the composite key.

## Database architecture

```mermaid
erDiagram
 Movies_Table ||--o{ MovieActor : references
 Person ||--o{ MovieActor : references
 Movies_Table ||--o{ MovieWriter : references
 Person ||--o{ MovieWriter : references
 Movies_Table {
 int moviesID PK
 string Title
 string Genre
 }
 Person {
 int personID PK
 string name UK
 }
 MovieActor {
 int moviesID PK,FK
 int personID PK,FK
 }
 MovieWriter {
 int moviesID PK,FK
 int personID PK,FK
 }
 Ratings_Table {
 int moviesID PK
 float IMDb_Score
 }
 FilmCredits_Table {
 int moviesID PK
 string Actors
 }
 Genre_Table {
 int moviesID PK
 string Genre
 }
```

The diagram reflects declared foreign keys in create.sql. Ratings, film credits and genres also have movie identifiers, but no foreign key to Movies_Table is declared for those tables.

## Workflow

```mermaid
flowchart LR
 A[Netflix metadata] --> B[Data preparation]
 B --> C[PostgreSQL tables]
 C --> D[SQL joins and filters]
 D --> E[Content discovery results]
```

## Repository structure

- [create.sql](create.sql): seven table definitions, keys and foreign-key relationships.
- [Query reference](full%20queries%20%28for%20ref%29.sql): analytical SQL.
- [data](data): repository data assets.

## Setup and usage

Install PostgreSQL, create a development database, and execute the schema:

```bash
createdb cinematch
psql -d cinematch -f create.sql
```

Inspect the data files and load them into matching tables before executing queries. The import order and column mapping must be checked locally.

Example query using the defined columns:

```sql
SELECT m.title, r.imdb_score
FROM movies_table m
JOIN ratings_table r USING (moviesid)
ORDER BY r.imdb_score DESC NULLS LAST
LIMIT 10;
```

## Limitations

The actor and writer junction tables support many-to-many relationships. However, some descriptive fields remain duplicated or multi-valued, so full BCNF is not established by the schema alone. The public root contains no Streamlit application or benchmark report; runtime recommendation performance and index improvements are not independently verified. The seven table definitions were applied to a disposable PostgreSQL 16 database.

[Lokesh Kanna Rajaram](https://github.com/Lokeshkanna7) · [LinkedIn](https://www.linkedin.com/in/lokeshkannarajaram/) · [Portfolio](https://lokeshkanna7.github.io/Lokesh-kanna-rajaram/)
