# <center> Euler Method </center>
The Euler method is a means for solving first order differential equations giving an initial value. This approach is named after mathematician Leonhard Euler. Most commonly used to examine how a system changes with time, it is often used in cases where a system has predictable behavior. 

# Function warm-up
```Python 
def func(x): 
  mymean = np.mean(x)
  mystd = np.std(x)
  return mymean, mystd 

myvalues = np.random.normal(size=100,loc=100,scale=20)

# Feed the following array into your function
x,y = func(myvalues)

# print out the mean and standard deviation
# use a formatted print statement to print two decimal places
print(f"The standard deviation of this array is {x:.2f}")
print(f"The standard deviation of this array is {y:.2f}")
```
which will return: 
The standard deviation of this array is 101.51
The standard deviation of this array is 21.55

# Radioactive Decay
Looking at Uranium 235, we can use the predictable behavior, 

$$ dN/dt = -N/ \tau $$

After integrating, we get: 

$$ N(t) = N<sub>0</sub>*t<sup>(-t/\tau)</sub> $$
