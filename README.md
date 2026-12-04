Movie_Rating
An Oracle SQL script (Movie_Rating.sql) that builds and populates a relational database for a Movie Ratings System—complete with schema cleanup, tables, constraints, seed data, analytical queries, DML tests, and transaction demonstrations.
Database Schema
The script creates six normalized tables with primary keys, foreign keys, check constraints, and unique constraints:
·	DIRECTOR: Stores director IDs, names, and countries.
·	MOVIE: Stores movie and series details (title, description, release_date, director_id, popularity_rating on a 0–10 scale, and type restricted to 'MOVIE' or 'SERIES').
·	GENRE: Stores unique genre names (such as Action, Sci-Fi, Drama, Fantasy, Crime, Romance, War, and Animation).
·	MOVIE_GENRE: Many-to-many junction table linking movies/series to genres with cascading deletes.
·	USERS: Stores user profiles (username, email, and joined_on).
·	RATING: Stores user scores (1–10), reviews, and rating timestamps, enforcing one rating per user per movie via a unique constraint (user_id, movie_id).
What Movie_Rating.sql Includes
1.	Schema Reset & Setup: Checks the current schema, drops existing target tables with CASCADE CONSTRAINTS PURGE, and creates all tables and constraints.
2.	Sample Data: Inserts directors, genres, movies and series (including an unrated title), movie-genre mappings, users, and ratings.
3.	Identity & Rating Maintenance: Syncs identity sequence counters (START WITH LIMIT VALUE), calculates each movie's popularity_rating from average user scores, and verifies row counts across all tables.
4.	Analytical SQL Queries: Demonstrates filtering, joins, GROUP BY / HAVING, subqueries, LISTAGG, ROW_NUMBER() window functions, and FETCH FIRST 10 ROWS ONLY for tasks like:
o	Searching movies by keyword (e.g., SPACE)
o	Finding unrated movies and highest-rated movies per director
o	Listing top movies per genre and top 10 most popular titles
o	Identifying active reviewers and viewing full movie/director/genre/rating details
5.	DML & Transaction Demos: Tests INSERT, UPDATE, and DELETE operations alongside SAVEPOINT, ROLLBACK TO, and ROLLBACK.
How to Run
Run Movie_Rating.sql in an Oracle Database environment using SQLcl, SQL*Plus, Oracle SQL Developer, or SQL Worksheet:
@Movie_Rating.sql

Note: The script drops and recreates the RATING, MOVIE_GENRE, USERS, GENRE, MOVIE, and DIRECTOR tables in your current schema—run it in a dedicated development or practice schema rather than production.
