We are opting for a _SQL_ database, and not a _no-SQL_ database.  SQL databases enforce data to be very structured and follow very specific rules, but this allows us to leverage properties of how the information is stored, so we can ask questions about the data very easily.

SQL database structure data into _tables_ which consist of _rows_ and _columns_.  A table might be called "students", where the columns of the table are "name", "age", "gpa" and every row is a different student, like "Jeff 26 3.8".  Columns are always different properties we want to measure and keep track of, where rows are individual observations or data points collected that we store.  SQL databases are described by their tables and all the columns of each table, and the data stored in the databases are rows in each table.

The most common SQL command you might do is a `SELECT` statement.  This allows us to fetch rows of information from the database.  While select statements can be very complex, we show a simple one here.  This statement fetches the name and gpa of all students in the database where their age is greater than 20.
```sql
SELECT name, gpa
FROM students
WHERE age > 20;
```

There are different flavors of SQL, but they all follow the same paradigm despite having slightly different syntax.  To run our query on the database, our web server sends the SQL query to the database, where it is processed.  Then the database server collects all the requested rows and send them back to the web server. The web server receives a list of rows that match the conditions we described in `SELECT` statement.