# Goal
The goal of this lab is to review and refresh basic skills in coding such as loops, conditionals, plotting, python syntax, etc. 

At the start of the lab, we focused on using formatted print statements, correcting lines of code that had errors, as such: 


```python
song = "Believer"
artist = "Imagine Dragons"

print(f"{song} is sung by \n\t {artist}")
```

The 'math' package can be imported and used for trigonometric functions such as cosine and sin as well as irrational numbers ie. pi, etc. It can also be used for factorials and exponential functions. 

```python
from math import factorial
factorial(4)

from math import pi,cos
angle = pi/4.0

print(cos(angle))
```
# Text
Using text boxes in Python, you can change the font to be bolded, or italicized, and also write in-line functions or bulleted lists as follows: 

```python

$$ V = V_0 + at $$
$$ d = V_it + 1/2at^2 $$
$$  V_f^2 = V_i^2 + 2ad $$

**LOL this is bold**
*Italicst*
***This is both***

1. Make a bullet list.
* bullet one
* bullet two
```
To print a value to a specified number of decimal places, you can use the print format: 
```python
print(f'pi = {pi:.5f}')
```
To return a value from a list, you may use a print statement that specifies its order. In a list, the first value is returned by specifying [0], and therefore the second value would be list[1], and so on. 
```python
fib = [1,2,3,5,8,13,21,34,55,84]
print(fib[1]) ## returns the second value in the list
```
append functions can be used to add to a list of values as well as strings
```python 
# Make an empty list and use the append function to add to it the following numbers.
numbers = []
# 16
numbers.append(16)
# 25
numbers.append(25)
# 121
numbers.append(25)
# 169
numbers.append(169)
# 225
numbers.append(225)

list2 = []
list2.append('one')
list2.append('two')
list2.append('three')


print(numbers)
print(list2)
```

Both while loops and for loops can be used in similar contexts, for example returning even numbers

```python
# Use a while loop to print out the even numbers from 0-10 (inclusive)
num = 0

while num <= 10:
  print(num)
  num += 2

#Use for loop to print even numbers from 0-10
num = 0
for num in range(0,11,2):
 print(num)
```
More complex ways that loops can be implemented are across wider ranges and using strings instead of integer values
```python
# Use a for loop to add up the multiples of 3 that are less than 100.
sum = 0

for i in range(1, 100):
    if i % 3 == 0:
        sum += i

print("Sum of multiples of 3 less than 100:", sum)

# Use a while loop to add up the multiples of 3 (starting at 0), while the total is less than 100.
sum_of_multiples = 0
current_number = 0

while sum_of_multiples < 100:
    sum_of_multiples += current_number
    print(sum_of_multiples)
    current_number += 3

print("Sum of multiples of 3 while total is less than 100:", sum_of_multiples)

# Put all the entries in the following list into a single string and print that string, using a for loop.
words = ['Once upon a ','midnight dreary ','while I pondered ','weak and weary']
allstrings = words[0]+ words[1] + words[2]+ words[3]
print(allstrings)

for word in allstrings:
  word += allstrings
```
# Conditionals
Using the 'assert' function, a user can verify relationships such as which product is greater. Under the *condition* that the statement is false, the python code should return an error. This can be used to identify outliers or false conditions. 

```python
# Test to see what is larger (without printing the answers to the
# multiplication to the screen)
#
a = 25*32
# or
b =17*49

assert b>a
#
# Print which product is larger to the screen.

print(b)

# Test whether or not 18/2 is the same as 36/4
assert (18/2 == 36/4)

# Are these two strings equal? If not write some code to figure out what is different.
x = "00000000000000000000000000000000000000000000000000"
y = "00000000000000000000000000000000000000000000O00000"
for i in range(len(x)):
  if x[i] == y[i]:
    continue
  else:
    print(f'The index that they differ is index {i}') 
```

# Functions
```python
# Your code here
def feet2miles(feet):
  m = 5280/feet
  return m



# This part is for testing the above.

m = feet2miles(5280)
print(m) # Should be 1

m = feet2miles(1)
print(m)

m = feet2miles(1000)
print(m)

# Make an array of values in feet, ranging from 1000 to 20000, in steps of 1000
import numpy as np
# using the np.arange function
myfeet = np.arange(1000,20000,1000)
#print(myfeet)
print(myfeet)

# Use your feet2miles function to create a second array, which is the equivalent of myfeet but is instead mymiles
mymiles = feet2miles(myfeet)
print(mymiles)
```

# Plotting 
Using matplotlib, relationships can be graphed; for example: 

$$ y = yi + vyi * t + (1/2)* at^2 $$
$$ v = vyi + ay * t $$

![image](https://github.com/user-attachments/assets/55ab9cb7-cdbe-4038-8af5-246243f1dc41)

