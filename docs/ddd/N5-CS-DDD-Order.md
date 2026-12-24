# Sort Results

It is possible to sort the output of a search using `ORDER BY` and stating the field, or fields.
Fields are sorted ascending, smallest to largest, by default.

To change the sort order of a field to descending the keyword `DESC` is used.
The keyword `ASC` is not needed but can be used to explicitly sort ascending.


## Single Sort

``` sql
SELECT *
    FROM Pet
    ORDER BY species ASC;
```

``` sql
SELECT *
    FROM Vaccination
    WHERE vaxDate > "2020-01-01"
    ORDER BY vaxDate DESC;
```


## Multiple Sort

The records are first sorted by `species` in descending alphabetical order.
Records containing the same `species` are then sorted by `name` in ascending alphabetical order.

``` sql
SELECT *
    FROM Pet
    ORDER BY species DESC, 
             name ASC;
```
