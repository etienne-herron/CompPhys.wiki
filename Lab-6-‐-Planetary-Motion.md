# Modeling Planetary Motion 
## Initial positions
The time, x, y, x velocity, y velocity, and number of timesteps are all initialized to set the foundation for the distance, calculate, and main functions.
```python 
# write your initialize function here
def initialize(x0,y0,v0x,v0y,tmax,dt):
  nsteps = int(tmax/dt)
  t = np.zeros(nsteps)
  x = np.zeros(nsteps)
  y = np.zeros(nsteps)
  vx = np.zeros(nsteps)
  vy = np.zeros(nsteps)
  vy[0] = v0y
  vx[0]=v0x
  x[0]= x0
  y[0]= y0

  return t,x,y,vx,vy
```
## Distance
The distance can be represented with the function r = sqrt(x^2 + y^2) 
```python 

def distance(x,y):
  r = np.sqrt(x**2+y**2)
  return r
```
## Calculate Function 
The calculate function (with optional Cromer input), should return the time, x, y, vx, and vy arrays. 

```python
# write your calculate function
def calculate(t,x,y,vx,vy,dt,cromer = True):
  for i in range(1,len(t)):
    rse = distance(x[i-1],y[i-1])
    ax = ((-4*np.pi**2)*x[i-1])/rse**3
    ay = ((-4*np.pi**2)*y[i-1])/rse**3
    vx[i]= vx[i-1] + ax*dt
    vy[i]= vy[i-1] + ay*dt
    t[i] = t[i-1] + dt
    if cromer:
      x[i]= x[i-1] + vx[i]*dt
      y[i] = y[i-1] + vy[i]*dt
    else:
      x[i] = x[i-1] + vx[i-1]*dt
      y[i] = y[i-1] + vy[i-1]*dt
  return t,x,y,vx,vy
```
## Plotting

To plot the functions, several subplots are used to display time vs. x, time vs. y, as well as time vs. distance to show what happens as a function of time. The function itself does not return anything but will be used later. 

```python
# write your make_plots function here
def make_plots(t,x,y,vx,vy):
  plt.figure(figsize=(15,4))
  plt.subplots_adjust(wspace=.35)


  plt.subplot(1,3,1)
  plt.scatter(x,y,c=t,s=10)
  plt.plot(0,0,'r*', label = "SUN")
  plt.colorbar(label="Time (yr)")
  plt.axis('equal')
  plt.legend()


  plt.subplot(1,3,2)
  plt.plot(t,x, label = "Time vs. x-pos")
  plt.plot(t,y, label = "Time vs. y-pos")
  r = np.sqrt(x**2 + y**2)
  plt.plot(t,r, label = "Time vs. R (distance)")
  plt.legend()

  plt.subplot(1,3,3)
  plt.plot(t,vx,label = "Time vs. x-vel")
  plt.plot(t,vy,label = "Time vs. y-vel")
  v = np.sqrt(vx**2 + vy**2)
  plt.plot(t,v,label = "Time vs. total velocity")
  plt.legend()
```
## Main Function 
This function will use the previous functions to take in all initial values and produce plots based on the arrays returned in the calculate function. 

```python 
# write your main function here
def main(x0,y0,v0x,v0y,tmax,dt,cromer = True):
  t,x,y,vx,vy = initialize(x0,y0,v0x,v0y,tmax,dt)
  t,x,y,vx,vy = calculate(t,x,y,vx,vy,dt,cromer = cromer)
  make_plots(t,x,y,vx,vy)

  return t,x,y,vx,vy
```
Running the program: 
```python 
x0 = 1 # initial x position in AU
y0 = 0 # initial y position in AU
v0x = 0 # initial x velocity in AU/yr
v0y = 2*np.pi # initial y velocity in AU/yr
tmax = 1 # time in years
dt = 0.001 # time step in years


# call main
t,x,y,vx,vy = main(x0,y0,v0x,v0y,tmax,dt,cromer = True)
```
![image](https://github.com/user-attachments/assets/3d4b0d08-0dc1-4396-bff2-6a9ed48cece0)

## Orbit Analysis
Using the functions created, we can adjust values to see what would happen with different values than our real world. We see that different velocity values would cause the sun to be shifted and therefore much closer to the Earth for half of the year. At this position, we would probably not have the ecological systems that we have, and hypothetically die from heat. 

We also see that the orbit remains relatively stable regardless of how much time passes.

Using the Euler method instead of Euler-Cromer shows a changing orbit, where the Earth strays from the Sun, which is not accurate. This supports Euler-Cromer as being more reliable. 

### Increased Initial velocity
We see that the 
```python 
# write code to decrease initial velocity by one
x0 = 1 # initial x position in AU
y0 = 0 # initial y position in AU
v0x =0  # initial x velocity in AU/yr
v0y = v0y = 2*np.pi - 1 # initial y velocity in AU/yr
tmax =0.7 # time in years
dt = 0.001# time step in years


# call main
t,x,y,vx,vy = main(x0,y0,v0x,v0y,tmax,dt,cromer = True)
```
![image](https://github.com/user-attachments/assets/ad11da2c-c029-462f-b5f2-12c29d6f2fd6)

### Decreased Initial Velocity 
```python 
# write code to decrease initial velocity by one
x0 = 1 # initial x position in AU
y0 = 0 # initial y position in AU
v0x =0  # initial x velocity in AU/yr
v0y = v0y = 2*np.pi - 1 # initial y velocity in AU/yr
tmax =0.7 # time in years
dt = 0.001# time step in years


# call main
t,x,y,vx,vy = main(x0,y0,v0x,v0y,tmax,dt,cromer = True)
```
![image](https://github.com/user-attachments/assets/95505a49-9faf-41ae-9bda-148aa242ebe5)

### Venus's Orbit

Using the orbital radius of Venus, 0.72 AU, we can model what its orbit looks like.  

```python 
x0 = 1 # initial x position in AU
y0 = 0 # initial y position in AU
v0x = 0 # initial x velocity in AU/yr
v0y = (2*np.pi*0.72)/(225/365)# initial y velocity in AU/yr
tmax = 2 # time in years
dt = 0.01# time step in years


# call main
t,x,y,vx,vy = main(x0,y0,v0x,v0y,tmax,dt,cromer = True)
```
![image](https://github.com/user-attachments/assets/eaf946a1-39a3-4754-b9ce-3cea1b9573b7)