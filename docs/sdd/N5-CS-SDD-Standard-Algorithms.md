# Standard Algorithms

An algorithm is a sequence of steps used to solve a problem.

A standard algorithm is a commonly used solution to a particular type of problem.


## Input validation

User input can be checked using a conditional loop.
If the value entered is not acceptable an error message is displayed and the value re-entered until it is.

It can be done two different ways, initial input before the loop or within the loop.


### Input before loop

This approach can be easier to use when the input validation is within another loop.

The conditional loop is only entered if the value entered, an integer, is invalid.

``` python
# Initialise variable
dice: int = 0

# Get value from user and cast
dice = int(input("Enter dice value: "))

# Check values
while dice < 1 or dice > 6:

    # Display meaningful error message
    print("Value must be from 1 to 6.")
    
    # Get value from user and cast
    dice = int(input("Enter dice value: "))

# Display value - info only
print("You entered: " + str(dice))
```


### Input within loop

The variable is assigned a value that will cause the loop condition to be true.

``` python
# Initialise variable - not valid
answer: str = ""

# Check value
while answer != "up" and answer != "down":

    # Get value from user
    answer = input("Enter a direction: ")
    
    # Check value
    if answer != "up" and answer != "down":

        # Display meaningful error message
        print("Direction must be up or down.")

# Display value - info only
print("You entered: " + answer)
```


## Running total

A running total is used to add up values as a loop is executed.

1. Initialise the total to zero before the loop.

2. Obtain a value.

3. Add the value to the total.

4. Repeat steps 2 and 3 as required.


### Fixed loop

``` python
# Initialise variables
age: int = 0
total: int = 0

# Loop required number of times
for counter in range(4):

    # Get value from user and cast
    age = int(input("Enter an age: "))

    # Add value to total
    total = total + age

# Display result
print("The combined age is " + str(total) + ".")
```


### Conditional loop

``` python
# Initialise variables
answer: str = ""
age: int = 0
total: int = 0

# Check answer - loop until False
while answer != "no":

    # Get value from user and cast
    age = int(input("Enter an age: "))
    
    # Add value to total
    total = total + age
    
    # Get answer from user
    answer = input("Enter another age? ")

# Display result
print("The combined age is " + str(total) + ".")
```


## Traversing a 1-D array

Traversing an array means accessing each element of the array in turn, usually using a loop.

Arrays store more than one value, called elements.
Each element has a position.
Python starts counting from zero.

Often, the loop variable is called **`index`**.


#### Putting values in

``` python
# Initialise variables
height: float = 0.0
heights: list[float] = [0.0 for index in range(5)]

# Display array
print(heights)

# Loop for each element in array
for index in range(len(heights)):

    # Get value to assign to array
    height = float(input("Enter a height: "))

    # Assign value to array
    heights[index] = height

# Display array
print(heights)
```


### Getting values out


#### Method 1

The loop variable `index` is assigned each value in turn from the `range()` function.

``` python
# Initialise variables
score: int = 0
scores: list[int] = [56, 34, 2, 85, 51]

# Loop for each element in array
for index in range(len(scores)):

    # Get value from array
    score = scores[index]
    
    # Display current value
    print(score)
```


#### Method 2

The loop variable `score` is assigned each value in turn from the `scores` array.

``` python
# Initialise variables
score: int = 0
scores: list[int] = [56, 34, 2, 85, 51]

# Loop for each element in array
for score in scores:

    # Display current value
    print(score)
```

This is known as a `for each` loop.


## Multiple arrays

A program can use more than one array, in the same way that a program can use multiple variables.
