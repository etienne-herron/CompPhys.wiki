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

$$ N(t) = N_0*t*e^{-t/\tau} $$

Considering: 
* N0 = initial number of nuclei
*tau = decay half-life of the nuclei
*tmax = how long to calculate N and time
*dt = the time step to use for advancing the system

The function will: 
*calculate nsteps (this is tmax/dt)
*define arrays for time t and the number of surviving nuclei n_nuclei. These array should initially be set to zero, and they should have be nsteps long.
*set the first element of n_nuclei to N0

return: t, n_nuclei arrays
## Initialize
```Python
# write function initialize here
def initialize(N0,tau,tmax,dt): 
  nsteps = int(tmax/dt)
  t = np.zeros(nsteps)
  n_nuclei = np.zeros(nsteps)
  n_nuclei[0]=N0
  return t, n_nuclei
```
## Calculate
```Python
def calculate(t,n_nuclei,dt,tau): 
  for i in range(1,len(t)):
    n_nuclei[i] = n_nuclei[i-1] - n_nuclei[i-1]/tau * dt
    t[i] = t[i-1] + dt
  return t,n_nuclei
```

## Plugging in Values and plotting
```Python
# define initial values
N0 = 100 # initial value
tau = 1 # halflife
tmax = 5 # maximum time
dt = 0.05 # in seconds 
# call initialize function

t,n_nuclei = initialize(N0,tau,tmax,dt)
# call your calculate function
 
t,n_nuclei= calculate(t,n_nuclei,dt,tau)

# plot the number of nuclei versus time using black squares
plt.figure(figsize=(10,8))
plt.plot(t,n_nuclei,"ks")

# plot the analytic solution using a solid black line
n = N0*np.exp(-(t/tau))
plt.plot(t,n,"k-")
```
![image](https://github.com/user-attachments/assets/ef21dda9-7bad-460b-a4c3-e06099126dcf)

## timesteps
By using different timestep values, we can change the accuracy of our graph
Choosing different dt values, we see a change in the plots

```Python 
# code to get number of nuclei and time for dt = 0.05 s
t,n_nuclei= initialize(N0,tau,tmax,dt)
t,n_nuclei= calculate(t,n_nuclei,dt,tau)
# code to get number of nuclei and time for dt = 0.2 s
t2,n_nuclei2= initialize(N0,tau,tmax,0.2)
t2,n_nuclei2= calculate(t2,n_nuclei2,0.2,tau)

# code to get number of nuclei and time for dt = 0.5 s
t3,n_nuclei3= initialize(N0,tau,tmax,0.5)
t3,n_nuclei3= calculate(t3,n_nuclei3,0.5,tau)

# code to plot the 3 different results with the analytic solution

plt.figure(figsize=(10,8))
plt.plot(t,n_nuclei,"ks", label = "dt1")
plt.plot(t,n,"k-")
plt.plot(t2,n_nuclei2,"r", label = "dt2")
plt.plot(t3,n_nuclei3,"b", label = "dt3" )

plt.legend()
```
![image](https://github.com/user-attachments/assets/61533392-bf81-46f6-b5e1-d5d54571cc37)


