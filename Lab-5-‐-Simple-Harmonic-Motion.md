# Simple Harmonic Motion
Simple harmonic motion is a periodic motion that has a restoration period similar to the original displacement. A mass on a spring can observe this back-and-forth oscillation, as well as a spring or pendulum.

## Part 1
Taking data on the motion of a spring and visualizing the time vs. position, it looks as such: 
![image](https://github.com/user-attachments/assets/03bf702b-4b15-475b-909d-bd3a9915ab98)


***

The function to represent the motion is x(t) = A*cos(ω*t-φ), where A is the amplitude, omega represents the angular acceleration, and phi represents the phase shift. Using this function, we can calculate omega. 

```python
# calculate omega
T = 1.3
omega = 2*np.pi/T
print(omega)
```
omega = 4.83321946706122

### plot analytic solution
First, the position function was written with arguments of Amplitude, omega, phi, and time. 

```python
# Function
# write a function to calculate the position of the SHO
# input = A, omega, phi, t
# return = position
phi = 0.1

def position(A,omega,phi,time):

  x = A*np.cos((omega*time)-phi)

  return x
```
To plot, parameters were input, and then the position could be represented as it changed with time.
```python
# enter your code to plot your data and analytic solution
# be sure to use your function
T = 1.28
A = 0.055
omega = 2*np.pi/T
phi = 0.95
x = position(A, omega, phi, time)
#plotting both
plt.figure(figsize=(10,7))
plt.plot(time,new_x,'bo')
plt.plot(time,x,'r')
```
![image](https://github.com/user-attachments/assets/705e5c99-83c4-42cb-9d2a-d5b483622a1c)

### Constant values
For the spring used, we could then use the mass of the weight used to determine the spring constant, initial position, and initial velocity 

```python
# calculate spring constant
m = 0.1
k = omega**2 * m # omega = (k/m)^(1/2)
print(k)
```
k = 2.409571386984707
```python
# calculate intial position here
x0 = A*np.cos(-phi)
print(x0)
```
initial position (x0) = 0.031992569920513594

```python 
# calculate the intial velocity here
vmax = A*omega
v0 = (-vmax)*np.sin(omega*T+phi)
print(v0)
```
Initial velocity (v0) = -0.21960642121707524
***

***
```

## Part 2
### Modeling Simple Harmonic Motion with the Euler Method
First, looking at a spring with specified spring constant values as well as mass a displacement, an acceleration function is created to account for the rate of change of the spring.

```python# acceleration function here
# write the multi-line comment at the beginning

k = 2.409571386984707
m = 0.1
dx = 0.5
def acceleration(k,m,dx):
  """
  description: finds the acceleration of the oscillator


  parameters:

  return:acceleration


  """
  # your code here


  a = (-k*dx)/m

  return a
```
The initial position and velocity also is accounted for in the following code: 
```python
# write your initialize function
# be sure to include your multi-line comment string

def initialize(x0,v0,tmax,dt):
  """
  description:
  parameters:
  return:
  """
  nsteps = int(tmax/dt)
  t = np.zeros(nsteps)
  x = np.zeros(nsteps)
  v = np.zeros(nsteps)
  x[0] = x0
  v[0] = v0

  return t,x,v
```
Using the Euler method, we then return time, position, and velocity with the following calculate function:
```python
# write your calculate function here
def calculate(t,x,v,k,m,dt):


  # your code here
  for i in range(1,len(t)):
    v[i] = v[i-1] + acceleration(k,m,x[i-1])*dt
    x[i] = x[i-1]+v[i-1]*dt
    t[i] = t[i-1]+ dt

  return t,x,v
```
Main function: 
```python 
# define the values for the initial position and velocity
# use the values you determined from Part 1
x0 =0.031992569920513594
v0 =-0.21960642121707524

# set the amplitude, mass and spring constant to the values from Part 1
A = 0.055
m =0.1
k =2.409571386984707

# Enter the period you determined from Part 1
T = 1.3
# set the time step to a small fraction of the period
dt = T/100

# set tmax to 5x the period
tmax = 5*T


# call initialize
t,x,v = initialize(x0,v0,tmax,dt)

#print(x)
# call calculate
t,x,v = calculate(t,x,v,k,m,dt)
#print(x)

# plot position versus time
# set the figure size to (8,6)

plt.figure(figsize = (8,6))
plt.plot(t,x, label = 'Euler method graph')
plt.xlabel('time')
plt.ylabel('x-position')



# overplot your analytic solution from Part 1
T = 1.3
omega = 2*np.pi/T
phi = 0.1

def position(A,omega,phi,t):

  xpos = A*np.cos((omega*t)-phi)

  return xpos
xpos = position(A,omega,phi,t)

plt.plot(t,xpos, label = 'Analytical solution')
plt.legend()

```
![image](https://github.com/user-attachments/assets/674503f9-783f-410f-906b-f9461746fa87)

### Conservation of Energy

We can plot energy vs time using the formula E = KE + PE, where the kinetic energy formula is 1/2*m*v^2 and the potential energy is equal to 1/2*k*x^2. 

```python
# Your plot of energy vs time here
E = (1/2)*m*v**2 + (1/2)*k*x**2
plt.plot(t,E, label = ' Euler method Energy vs. time')
plt.xlabel('Time(s)')
plt.ylabel('Energy(J)')
plt.legend()
```
![image](https://github.com/user-attachments/assets/7f878ae2-e7d5-4b47-81b8-6085b03570ee)
## Euler Cromer
Unlike the Euler method, the Euler-Cromer method uses velocity at the next time step to stabilize the motion graph and provide more accurate results. 

```python 
# your euler_cromer_calculate

def euler_cromer_calculate(t,x,v,k,m,dt):


  for i in range(1,len(t)):
    v[i] = v[i-1] + acceleration(k,m,x[i-1])*dt
    x[i] = x[i-1]+v[i]*dt
    t[i] = t[i-1]+ dt

  return t,x,v
```
Main Function 
```python 
# call euler_cromer_calculate instead of calculate

# define the values for the initial position and velocity
# use the values you determined from Part 1
x0 =0.031992569920513594
v0 =-0.21960642121707524

# set the amplitude, mass and spring constant to the values from Part 1
A = 0.055
m =0.1
k =2.409571386984707

# Enter the period you determined from Part 1
T = 1.3
# set the time step to a small fraction of the period
dt = T/100

# set tmax to 5x the period
tmax = 5*T


# call initialize
t,x,v = initialize(x0,v0,tmax,dt)

#print(x)
# call calculate
t,x,v = euler_cromer_calculate(t,x,v,k,m,dt)
#print(x)

# plot position versus time
# set the figure size to (8,6)

plt.figure(figsize = (8,6))
plt.plot(t,x,label = 'Euler-Cromer vs. Time')
plt.xlabel('time(s)')
plt.ylabel('x-position(m)')

plt.legend()
```
![image](https://github.com/user-attachments/assets/ed9904b2-4670-4382-8370-32ef4ea3c14e)

The Energy vs. time function should remain constant, as the law of conservation of energy states. 

```python
# copy your total energy vs time plot from above
# but plot the output from the Euler-Cromer solution here
E = (1/2)*m*v**2 + (1/2)*k*x**2
plt.plot(t,E, label = 'Euler-Cromer Energy vs. time')
plt.xlabel('Time(s)')
plt.ylabel('Energy(J)')
plt.ylim(-0.1,0.1)

plt.legend()

#energy is basically constant
```![image](https://github.com/user-attachments/assets/62d803eb-41d1-4cdd-a136-a3692b35ef1a)