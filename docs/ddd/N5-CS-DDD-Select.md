# Display Data

To search a database, a basic statement with two keywords `SELECT` and `FROM` is used.

The `SELECT` keyword lists the required field(s).
The `FROM` keyword states the table(s) that the fields are in.


## All Fields

To display all the fields the **`*`** symbol is used.

``` sql
SELECT *
    FROM Pet;
```


## Selected Fields

To select one or more fields, their names are listed after the `SELECT` keyword.
The fields are displayed in the order in which they are listed.

``` sql
SELECT species,
       name       
    FROM Pet;
```
