# Assignment

* Variables are used to store values.

* Initialisation gives a variable its starting value.

* Once a variable has been initialised, a different value can be assigned to it.

An assignment statement has 3 parts:

 1. **=** is the assignment operator (an equals sign in maths)
 2. The value to be assigned is to the right of the assignment operator
 3. The variable that the value will be assigned to is to the left of the assignment operator

```
variableName = valueToAssign
```

The value *might* need to be calculated first before being assigned.


## Data types

Naming convention: **singular**

``` python
# Initialise an integer value
myInteger: int = 5

# Assign an integer value
myInteger = 6
```

``` python
# Initialise a real value
myReal: float = 3.14

# Assign a real value
myReal = 6.28
```

``` python
# Initialise a character
myCharacter: str = "&"

# Assign a character
myCharacter = "1"
```

``` python
# Initialise a string
myString: str = "Hello"

# Assign a string
myString = "World"
```

``` python
# Initialise a Boolean value
myBoolean: bool = True

# Assign a Boolean value
myBoolean = False
```


## Data structures

An array allows multiple values to be stored using a single variable, instead of using multiple variables.

Naming convention: **plural**


### All values

``` python
# Initialise an array of integers
myArrayOfIntegers: list[int] = [56, 34, 2, 85, 51]
```

``` python
# Initialise an array with many values - split over lines
myLongArrayOfStrings: list[str] = ["Monday", "Tuesday", "Wednesday", "Thursday", 
                          "Friday", "Saturday", "Sunday"]
```

``` python
# Initialise an array of strings - default values
myBlankArrayOfStrings: list[str]  = ["" for index in range(4)]
```


### Individual value

In Python, the first element of an array has an index of zero.


#### Data in

Elements are accessed using the subscript operator `[ ]` and the index position of the element.

``` python
# Display the array
print(myBlankArrayOfStrings)

# Assign a value to an element
myBlankArrayOfStrings[0] = "Hello"
```


#### Data out

Elements are accessed using the subscript operator `[ ]` and the index position of the element.

``` python
# Display the array
print(myBlankArrayOfStrings)

# Access a value in an array
print(myBlankArrayOfStrings[0])
```


### Multiple arrays

A program can use more than one array, in the same way that a program can use multiple variables.


## Type Hinting

Type hinting is used to show what data type or data structure a variable should hold.
Type hinting does not force the specific data type to be used, but is useful for debugging.


### Single Data Types

| SQA       | Python |
| ---       | ------ |
| Character | str |
| String    | str |
| Integer   | int |
| Real      | float |
| Boolean   | bool |


### Data Structures

| SQA                | Python |
| ---                | ------ |
| Array of Character | list[str] |
| Array of String    | list[str] |
| Array of Integer   | list[int] |
| Array of Real      | list[float] |
| Array of Boolean   | list[bool] |
