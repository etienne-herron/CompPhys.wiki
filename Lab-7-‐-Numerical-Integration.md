## Trapezoid
This method integrates by adding the values within trapezoidal sections
```python 
# write your function here
def trap(x,y):
  sum = 0
  for i in range(1,len(x)):
    sum += (1/2)*(y[i-1]+ y[i]) * (x[i]-x[i-1])
  return sum
```
The area of a half circle, using the formula r^2 = x^2 + y^2, can be used to find y coordinates if reworked algebraically. 

y = sqrt( 2^2 - x^2) for a circle with a radius of 2.

```python 
# Write your function mycircle here
def mycircle(x,r = 2):
  y = np.sqrt(r**2-x**2)
  return y
```
For x values between -2 and 2 with 100 divisions, we can approximate the area using the trapezoidal summation as follows: 

```python 
x = np.linspace(-2,2,100)
y = mycircle(x,r=2)

sum = trap(x,y)

print(f"The area of the semi-circle is {sum:.2f}")
```
The print statement returns: 
The area of the semi-circle is 6.28

### Error of Trapezoid Method
```python 
r = 2
A = 1/2*np.pi * r**2
PE = (A - sum)/A * 100
print(A)
print(f"The percent error of the function is {PE:.2f} percent")
```
The area is found to be 6.283185307179586
The percent error of the function is 0.11 percent

With increased steps, the area becomes more accurate

rounding to 2 fractional digits, we find the area to be 6.28 using
```python 
x = np.linspace(-2,2,1000)
y = mycircle(x,r=2)

sum = trap(x,y)

print(f"The area of the semi-circle is {sum:.2f}")
```
### Error 

```python 
r = 2
A = 1/2*np.pi * r**2
PE = (A - sum)/A * 100
print(A)
print(f"The percent error of the function is {PE:.5f} percent")
```
Area = 6.283185307179586
The percent error of the function is 0.00335 percent

## Integral of Gaussian Distribution
𝑓(𝑥)=12𝜋‾‾‾√𝜎𝑒−12(𝑥−𝑥¯𝜎)2

The Gaussian distribution, or normal distribution, is a distinctly shaped curve that peaks naturally at the mean of values under the curve.

```python 
def mygauss(x,mean,sigma):
  f = 1/(np.sqrt(2*np.pi*sigma))*np.exp(-0.5*((x-mean)/sigma)**2)
  return f
```
Integrating between -σ and σ, we can compare answers

```python
sigma = 1
mean = 0
x = np.linspace(-sigma,sigma,100)
y = mygauss(x,mean,sigma)
sum = trap(x,y)

print(f"The area under the gaussian curve is {sum:.4f}")

PE = (1-sum)*100
print(f"The percent error for the gaussian curve is {PE:.3f} percent")
```
The area under the gaussian curve is 0.6827
The percent error for the gaussian curve is 31.733 percent

### Integral between -2σ and 2σ 
```python 
x = np.linspace(-2*sigma, 2*sigma, 1000)
y = mygauss(x,mean,sigma)

sum = trap(x,y)

print(f"The area under the gaussian curve is {sum:.4f}")
PE = (1-sum)*100
print(f"The percent error for the gaussian curve is {PE:.3f} percent")
```
The area under the gaussian curve is 0.9545
The percent error for the gaussian curve is 4.550 percent

### Integral between -3σ and 3σ 

```python 
x = np.linspace(-3*sigma,3*sigma,1000)
y = mygauss(x,mean,sigma)

sum = trap(x,y)

print(f"The area under the gaussian curve is {sum:.4f}")
PE = (1-sum)*100
print(f"The percent error for the gaussian curve is {PE:.3f} percent")
```
The area under the gaussian curve is 0.9973
The percent error for the gaussian curve is 0.270 percent

## Python Built-In Functions

```python 
# import scipy.integrate.trapezoid
from scipy.integrate import trapezoid

# set up x and y arrays for the half circle
x = np.linspace(-2,2,1000)
y = mycircle(x,r)

# call scipy.integrate.trapezoid to perform the integrational
Atrap = trapezoid(y,x)

# print your result and the expected answer in a formatted print statement
print(f" The returned value for the integratioonal is {Atrap:.4f} while the expected result is 6.283185307179586")
```
 The returned value for the integratioonal is 6.2830 while the expected result is 6.283185307179586

```python 
# import scipy.integrate.trapezoid
from scipy.integrate import trapezoid

# set up x and y arrays for the gaussian
sigma = 1
mean = 0
xg = np.linspace(-2*sigma,2*sigma,1000)
yg = mygauss(x,mean,sigma)

# call scipy.integrate.trapezoid to perform the integration between $-1\sigma \le x \le 1\sigma$.
Agauss = trapezoid(yg,xg)

# print your result and the expected answer in a formatted print statement
print(f" The returned value for the integration is {Agauss:.4f} while the expected result is 1")
```
 The returned value for the integration is 0.9545, while the expected result is 1

## Monte Carlo 
This method works by generating random points within given bounds and counting points to find an area. The ratio of points under the curve to total points gives the exact area.
```python 
# your monte carlo function here
#np.random.random() returns a random number between 0 and 1
#np.random.random(size = 10) returns an array with 10 random numbers

def mcintegrate(visualize = False,N=100):
  xrandom = np.random.uniform(low = -2, high = 2, size = N)
  yrandom = np.random.uniform(low = 0, high = 2, size = N)
  keepflag = yrandom < np.sqrt(4-xrandom**2)
  badflag = ~keepflag
  Ngood = np.sum(keepflag)
  #Area of rectangle
  h = 2
  w = 4
  Area = Ngood/N * h * w
  r = 2
  x = np.linspace(-2,2,100)
  y = np.sqrt(4-x**2)

  if visualize == True:
    plt.plot(xrandom[keepflag],yrandom[keepflag],'bo') # random points that fall under the curve (Ngood)
    plt.plot(xrandom[badflag],yrandom[badflag],'ro')  #Area not under the curve
    plt.plot(x,y,'k-', lw= 4) #function as black line


# your code to calculate the area of a half circle using monte carlo
mcintegrate(visualize = True, N = 10000)

```
![image](https://github.com/user-attachments/assets/4aa9d5a0-4d58-4fa9-b096-0b546438f17d)
