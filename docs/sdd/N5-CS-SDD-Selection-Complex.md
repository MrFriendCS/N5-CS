# Selection - Complex

Complex selection uses logical operators.

## Example 1 - AND

All comparisons must be `True`.

``` python
# Initialise variables
age: int = 16
time: str = "Night"

# Check values
if age <= 18 and time == "Day":

    # Both True: display message
    print("True!")

# Otherwise
else:

    # Either False: display message
    print("False!")
```


## Example 2 - OR

At least one comparison must be `True`.

``` python
# Initialise variables
age: int = 16
time: str = "Night"

# Check values
if age <= 18 or time == "Day":

    # Either True: display message
    print("True!")

# Otherwise
else:

    # Both False: display message
    print("False!")
```


## Example 3 - NOT

Reverses the Boolean.

``` python
# Initialise variable
age: int = 16

# Check value (brackets added for clarity)
if not (age <= 18):

    # True: display message
    print("True!")

# otherwise
else:

    # False: display message
    print("False!")
```


## Example 4 - Mixture

``` python
# Initialise variables
age: int = 21
banned: bool = False

# Check values
if age >= 18 and not banned:

    # Both True: display message
    print("You can go to the pub.")
```


## Example 5 - Within Limits

``` python
# Initialise variable
score: int = 50

# Valid score
if score >= 0 and score <= 100:

    print("Valid")
```


## Example 6 - Outwith Limits

``` python
# Initialise variable
score: int = -50

# Invalid score
if score < 0 or score > 100:

    print("Invalid")
```
