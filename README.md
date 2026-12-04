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
How to Open and Run Movie_Rating.sql
Warning: At the start of execution, Movie_Rating.sql drops and recreates RATING, MOVIE_GENRE, USERS, GENRE, MOVIE, and DIRECTOR in your current schema using CASCADE CONSTRAINTS PURGE. Run it in a dedicated development or course lab schema rather than production.
Option 1: Oracle SQL Developer (GUI)
1.	Download or clone this repository so you have Movie_Rating.sql locally.
2.	Open Oracle SQL Developer and connect to your target Oracle database schema.
3.	Open the file by pressing Ctrl+O (or clicking File > Open), selecting Movie_Rating.sql, and clicking Open.
4.	Run the entire script by pressing F5 (or clicking the Run Script icon—do not press Ctrl+Enter, which only runs a single statement).
5.	Check the Script Output panel to verify that tables were created, rows were inserted, commit; completed, record counts were displayed, and queries ran without ORA- errors.
Option 2: SQLcl or SQL*Plus (Command Line)
1.	Open a terminal or command prompt and navigate to the folder containing Movie_Rating.sql.
2.	Connect to your Oracle schema using sql (SQLcl) or sqlplus (SQL*Plus).
3.	Execute the script:
4.	@Movie_Rating.sql

5.	(If you are running from a different directory, provide the full or relative path, such as @/path/to/Movie_Rating.sql.)
6.	Review the terminal output to confirm that all DDL, DML, identity sequence adjustments, and queries executed cleanly.
Option 3: Oracle APEX SQL Workshop
1.	Log in to your Oracle APEX workspace and navigate to SQL Workshop > SQL Scripts.
2.	Click Upload, select Movie_Rating.sql, and give the script a name.
3.	Click the script name in the list and select Run to execute it against your workspace's parsing schema.
