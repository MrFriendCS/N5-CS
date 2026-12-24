# Equi-join

An equi-join links records from two tables where the values in the specified fields are equal.
In these examples, the primary key of one table is matched with the foreign key of another table.


## Generic

``` sql
SELECT *
    FROM table1,
         table2
    WHERE table1.primaryKey = table2.foreignKey;
```


## Example

**Note:** In this example both tables have a field with the same name.
So that the database can distinguish between the fields they must be qualified with the table name.
Just using the field name would be _ambiguous_.

``` sql
SELECT *
    FROM Pet,
         Vaccination
    WHERE pet.petID = vaccination.petID;
```

``` sql
SELECT Pet.name,
       species,
       Vaccination.name,
       vaxDate
    FROM Pet,
         Vaccination
    WHERE Pet.petID = Vaccination.petID;
```
