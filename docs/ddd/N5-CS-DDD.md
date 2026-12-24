# Database Design and Development


## Notes

All the database code examples use SQLite.
They will work with [DB Browser for SQLite](https://sqlitebrowser.org/).

These notes are focused on N5 Computing Science so some terms might be used differently.

SQL keywords are not case-sensitive.
In these notes, keywords are written in uppercase to make statements easier to read.

SQL statements can be written on a single line or split over multiple lines.
Indentation and line breaks can make statements easier to read.

The statements are terminated with a semicolon, **`;`**.
An individual statement will run without a semicolon but multiple statements will not.


## Terms

| Term                | Definition |
| ----                | ---------- |
| Database            | An organised collection of related data |
| Relational database | A database that stores data in tables linked using keys |
| Table               | A collection of records about one type of entity |
| Record              | A collection of related fields describing one instance of an entity |
| Field               | An individual item of data within a record |
| Primary key         | A field that uniquely identifies each record in a table |
| Foreign key         | A field that references a primary key in another table |
| Query               | A request to retrieve or manipulate data in a database |


## Attribute types (Data types)

SQLite has fewer data types than SQL.
However, SQL data types can be used and SQLite will match these to its own data types.

| N5 CS   | Data type | Example data |
| -----   | --------- | ------------ |
| Text    | VARCHAR   | "Cat", "01871 810100" |
| Number  | INTEGER   | -99, 0, 99 |
| Number  | FLOAT     | -99.0, 0.0, 99.0 |
| Date    | DATE      | "2024-02-29" |
| Time    | TIME      | "13:15:00" |
| Boolean | BOOL      | TRUE, FALSE |


## Example Data

The example [database](https://mrfriendcs.github.io/n5-cs/ddd/assets/N5-CS-Database.db) contains the tables and records that the SQL examples will work with.
The file can be opened with [DB Browser for SQLite](https://sqlitebrowser.org/).

The first 4 records of the data used in the examples are shown in the following tables:


### Table: Pet

| petID | name    | species | dob |
| :---: | ----    | ------- | --- |
| 1     | Hans    | Cat     | 2018-09-21 |
| 2     | Minnie  | Gerbil  | 2024-05-23 |
| 3     | Bo      | Rabbit  | 2014-10-12 |
| 4     | Jocelyn | Gerbil  | 2025-02-18 |


### Table: Vaccination

| vaxID | petID | vaxDate    | name             | reaction | price |
| :---: | :---: | -------    | ----             | -------- | ----- |
| 1     | 13    | 2019-09-03 | Distemper        | TRUE     | 34.75 |
| 2     | 5     | 2020-06-23 | Canine hepatitis | FALSE    | 27.55 |
| 3     | 1     | 2015-12-17 | Cat Flu          | FALSE    | 19.30 |
| 4     | 17    | 2015-10-05 | Cat Flu          | FALSE    | 19.30 |


## ER Diagram

![N5 DDD Entity Relationship Diagram](N5-CS-DDD.png "ER Diagram")


### View tables

To view all the tables in the database the `name` field of the `sqlite_schema` table is displayed.

``` sql
SELECT name
    FROM sqlite_schema
    WHERE type = "table";
```


## Information


### Comments

Single line comment.

``` sql
-- This comment is not displayed
```


Multiline comment.

``` sql
/*
This comment is not displayed
This comment is not displayed
*/
```


### Display information
It is possible to display simple messages (DB Browser for SQLite).

``` sql
SELECT "Hello World!";
```
