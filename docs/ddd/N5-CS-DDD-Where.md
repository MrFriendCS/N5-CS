# Filter Results

To limit the number of records returned, the `WHERE` keyword is used with a comparison operator.

**Note:** In the following examples, text comparisons are case-sensitive.
Searching for "Cat" will not find "cat" or "CAT".


## Comparison operators

Comparison operators are used to compare one value with another.

| Symbol | Meaning |
| :----: | :------ |
| =      | Equality (the same as) |
| <>     | Inequality (not the same as) |
| >      | Greater than |
| >=     | Greater than or equal to |
| <      | Less than |
| <=     | Less than or equal to |


## Simple search

A simple search compares a field in a record with a value.
If the comparison is `True` then the required fields of that record are displayed.

``` sql
SELECT *
    FROM Pet
    WHERE species = "Cat";
```

``` sql
SELECT *
    FROM Vaccination
    WHERE vaxDate < "2020-01-01";
```


## Complex search

A complex search combines two or more conditions using logical operators.


#### AND

Both conditions must be 'True' for a record to be selected.

``` sql
SELECT *
    FROM Vaccination
    WHERE name = "Distemper"
      AND reaction = TRUE;
```


### OR

One or both conditions must be 'True' for a record to be selected.

``` sql
SELECT *
    FROM Vaccination
    WHERE name = "Distemper"
       OR reaction = TRUE;
```


### Combination

``` sql
SELECT *
    FROM Pet
    WHERE (species = "Cat"
        OR species = "Dog")
      AND dob > "2020-01-01";
```