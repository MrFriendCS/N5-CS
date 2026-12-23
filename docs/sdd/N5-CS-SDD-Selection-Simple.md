# Selection


## Simple

Selection allows a program to choose which instructions to execute depending on whether a condition is True or False.


### Example 1 - if

Code is only run if the comparison is `True`.

``` python
# Initialise variable
age: int = 21

# Check value
if age >= 18:
    
    # True: display message
    print("You can go to the pub.")
```


### Example 2 - if, else

One section of code is always run.

``` python
# Initialise variable
age: int = 16

# check value
if age >= 18:
    
    # True: display message
    print("You can go to the pub.")

# Otherwise
else:

    # False: display message
    print("You can't go to the pub.")
```


### Example 3 - Nested if

Nested selection occurs when a selection statement is placed inside another selection statement.

In this example, only the section of code for the first comparison that is `True` is run.
There can be multiple `if` statements, and the `else` is optional.

Numerical values are compared in order: largest to smallest (_see below_), or smallest to largest.

``` python
# Initialise variable
score: int = 53

# Check value
if score >= 80:

    # True: display message
    print("Excellent score!")

else:

    # Nested if

    # Check value
    if score >= 50:

        # True: display message
        print("Well done!")

    # Otherwise
    else:
        
        # All False: display message
        print("Oh dear!")
```


### Example 4 - if, elif, else

Only the section of code for the first comparison that is `True` is run.
There can be multiple `elif` statements, and the `else` is optional.  

Numerical values are compared in order: largest to smallest, or smallest to largest (_see below_).

``` python
# Initialise variable
score: int = 53

# Check value
if score < 50:

    # True: display message
    print("Oh dear!")

# Check value
elif score < 80:

    # True: display message
    print("Well done!")

# Otherwise
else:
    
    # All False: display message
    print("Excellent score!")
```
