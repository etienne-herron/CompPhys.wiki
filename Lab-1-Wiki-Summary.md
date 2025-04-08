Goal: The goal of this lab is to review and refresh basic skills in coding such as loops, conditionals, plotting, python syntax, etc. 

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

Using text boxes in Python, you can change the font to be bolded, or italicized, and also write in-line functions or bulleted lists as follows: 

```python

$$ V = V_0 + at $$
$$ d = V_it + 1/2at^2 $$
$$  V_f**2 = V_i**2 + 2ad $$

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
