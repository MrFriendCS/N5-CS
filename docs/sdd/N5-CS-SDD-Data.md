# Data


## Data types


### Character

A character is a single letter, digit, symbol or space.
Contained in quote marks.
Python uses the string data type for both characters and strings.

``` python
"a"
"1"
"@"
```


### String

A string is a sequence of zero or more characters.
Contained in quote marks.

``` python
""
"Hello world"
"00.1200"
",./#';"
"Pa55w0rd|"
```


### Integer

An integer is a whole number that can be positive, negative or zero.
_Not_ contained in quotes.

``` python
1234
0
-4321
```


### Real

A real number is a number that can have a fractional (decimal) part.
_Not_ contained in quotes.

``` python
3.14
0.0
-3.14
```


### Boolean

A Boolean can hold one of two values, True or False.
_Not_ contained in quotes.

``` python
True
False
```


## Data structure

An array is a data structure that stores a collection of values of the same data type under a single variable name.
Each value is called an element, and each element can be accessed using its index position.

In Python, the values are contained within square brackets ([ ]).


### Array of characters

``` python
["a", "g", "z", "d"]
```


### Array of strings

``` python
["hat", "mat", "sat"]
```


### Array of integers

``` python
[47, -6, 99, 1001]
```


### Array of real

``` python
[3.14, -89.65, 0.0]
```


### Array of Boolean

``` python
[True, True, False]
```


## Choosing a data type

| Information             | Appropriate type  | Reason |
| -----------             | ----------------  | ------ |
| Pupil's initial         | Character         | Only one character required |
| Telephone number        | String            | Leading zeros must be retained |
| Number of passengers    | Integer           | Whole numbers required |
| Journey distance        | Real              | Fractional values possible |
| Sailing cancelled       | Boolean           | Two possible states |
| Daily passenger numbers | Array of integers | Multiple related whole numbers |
