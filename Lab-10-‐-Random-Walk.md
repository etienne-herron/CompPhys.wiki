## Random numbers
np.random.random generates random numbers between zero and 1. The low and high parameters of randomization can be altered with additional input e.g. np.random.ranit( low = 1, high = 25)
## Normal die

```python 
# your function rolldie here
def rolldie():
  num = np.random.randint(low = 1 , high = 7)
  return num

# call your function and make your plot here

plt.subplot(1,3,1)
num = []
for n in range(10):
  y = rolldie()
  num.append(y)
print(num)
plt.hist(num, bins = 6)

plt.subplot(1,3,2)
for n in range(100):
  y = rolldie()
  num.append(y)
print(num)
plt.hist(num, bins = 6)

plt.subplot(1,3,3)
num = []
for n in range(1000):
  y = rolldie()
  num.append(y)
print(num)
plt.hist(num, bins = 6)
```
![image](https://github.com/user-attachments/assets/6a38e450-91d8-4306-90b2-8af3ac639dcc)

## One-Dimensional Walker
To start, a walker, taking steps of length 1 in either a negative or positive direction, is equally likely to move in either direction.

```python
# Your randomwalker function here
def randomwalker(Nsteps = 100, stepsize =1 ):
  x = np.zeros(Nsteps)
  for i in range(1,len(x)):
    rand = np.random.random()
    if rand > 0.5:
      direction = 1*stepsize
    else:
      direction = -1*stepsize

    x[i] = x[i-1]+ direction

  return x
```
### Two Random Walkers

```python 
# your code and graph here
x = randomwalker(Nsteps = 100, stepsize =1)
x2 = randomwalker(Nsteps = 100, stepsize =1)

Nsteps = 100

plt.plot(x, 'r:')
plt.plot(x2)
plt.xlabel('time')
plt.ylabel('position')
```
![image](https://github.com/user-attachments/assets/16b5d114-2266-421a-8c0f-21102e0b3591)
 ### Mean Square Distance for Large Ensemble of Walkers

```python
Nwalkers = 500
Nsteps = 100

# create an array xsq_sum to store 100 values of the x^2
xsq_sum = np.zeros(Nsteps)

# create a loop to call your function 500 times (or Nwalkers times)
# after each call, square the x values that are returned and add them to xsum

for i in range(Nwalkers):
  xsq = randomwalker()**2
  xsq_sum = xsq_sum + xsq

xsq_ave = xsq_sum/Nwalkers

# once the loop is over, divide xsum by the number of walkers to get xsq_ave

# create a plot of xsq_ave versus the number of steps.
plt.figure()
xvar = np.arange(Nsteps)
plt.plot(xvar,xsq_ave)

# fit a polynomial to your data
# plot the best-fit polynomial with the data
c = np.polyfit(xvar, xsq_ave,1)
yfit = np.polyval(c,xvar)
plt.plot(xvar,yfit)
print(f"slope = {c[0]:.2f}")
```
![image](https://github.com/user-attachments/assets/0f0719e6-f490-45fe-96ab-664b756ee83b)


## 2D Random Walk

2D motion is *diffusive* in that r^2 is related to t

```python
# write a function randomwalker2d here
def randomwalker2d(Nsteps = 100, stepsize = 1):
  x = np.zeros(Nsteps)
  y = np.zeros(Nsteps)
  for i in range(1,Nsteps):
    theta = np.random.random()*2*np.pi
    x[i] = x[i-1]+stepsize*np.cos(theta)
    y[i] = y[i-1]+stepsize*np.sin(theta)

  return x,y
```
```python
# create a test for your randomwalker2d function and plot the resulting (x,y) positions
x,y = randomwalker2d(Nsteps = 100, stepsize = 1)
plt.plot(x,y)
```
![image](https://github.com/user-attachments/assets/04c90084-3a94-49d1-9b48-f47f3fad341e)
```python 
# determine how <r^2> scales with the number of steps, as we did in Part 1
Nwalkers = 500
Nsteps = 100
rsq_sum = np.zeros(Nsteps)

for i in range(Nwalkers):
  x, y =  randomwalker2d(Nsteps = 100, stepsize = 1)
  rsq = y**2 + x**2
  rsq_sum = rsq_sum + rsq
rsq_ave = rsq_sum/Nwalkers

steps = np.arange(Nsteps)
plt.plot(steps,rsq_ave)

c = np.polyfit(steps,rsq_ave,deg = 1)
yfit = np.polyval(c,steps)
plt.plot(steps,yfit)
print(c)
```
![image](https://github.com/user-attachments/assets/55fb7fd3-aa78-418f-ace8-c6b02ebc2ad6)
## Brownian Motion 
Brownian motion is the erratic motion observed for small particles such as gas as it collides with other gas particles and surfaces. 

In a box of length 10, this motion can be modeled using randomized steps

```python 
# Your code here
L = 10
def Brownian(Nsteps = 100, stepsize = 1, L=10):
  x = np.zeros(Nsteps)
  y = np.zeros(Nsteps)
  x[0] = L/2
  y[0]= L/2
  for i in range(1,Nsteps):
    theta = np.random.random()*2*np.pi
    xnew = x[i-1]+stepsize*np.cos(theta)
    ynew = y[i-1]+stepsize*np.sin(theta)

    while xnew < 0 or xnew > L or ynew < 0 or ynew > L:
      theta = np.random.random()*2*np.pi
      xnew = x[i-1]+stepsize*np.cos(theta)
      ynew = y[i-1]+stepsize*np.sin(theta)
    x[i]=xnew
    y[i]=ynew
  return x, y

xnew,ynew = Brownian(Nsteps = 100, stepsize = 1)
```
Plot 
```python 
# plot the (x,y) position of the particle using 100 steps
plt.figure()
plt.plot(xnew,ynew)
```
![image](https://github.com/user-attachments/assets/0af815f2-fe46-4572-93ef-b313b8a44ee7)

With a greater number of steps, we can visualize how much more complicated the movement looks.

```python 
# plot the (x,y) position of the particle using 1000 steps
xnew,ynew = Brownian(Nsteps = 1000, stepsize = 1)
plt.plot(xnew,ynew)
```
![image](https://github.com/user-attachments/assets/cc2eb73c-1169-48b2-a6de-c44436c8dc2c)