# Sort Results

It is possible to sort the output of a search using `ORDER BY` and stating the field, or fields.
Fields are sorted ascending, smallest to largest, by default.

To change the sort order of a field to descending the keyword `DESC` used.
The keyword `ASC` is not needed but can be used to explicitly sort ascending.


## Single Sort

``` sql
SELECT *
    FROM Pet
    ORDER BY species ASC;
```


## Multiple Sort

The output can be sorted using multiple fields.
In this example, first by `species` then by `name`.

``` sql
SELECT *
    FROM Pet
    ORDER BY species DESC, 
             name ASC;
```
