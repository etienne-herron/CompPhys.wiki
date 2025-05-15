# Simple Harmonic Motion
Simple harmonic motion is a periodic motion that has a restoration period similar to the original displacement. A mass on a spring can observe this back-and-forth oscillation, as well as a spring or pendulum.

## Part 1
Taking data on the motion of a spring and visualizing the time vs. position, it looks as such: 
![image](https://github.com/user-attachments/assets/03bf702b-4b15-475b-909d-bd3a9915ab98)


***

The function to represent the motion is x(t) = A*cos(omega*t-phi), where A is the amplitude, omega represents the angular acceleration, and phi represents the phase shift. Using this function, we can calculate omega. 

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