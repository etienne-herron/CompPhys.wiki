# Function review
To begin the lab, we reviewed using functions by modeling how semester grades are calculated, accounting for the weights on different aspects in a course. 
The function was titled "mygrades" and each weight was attached accordingly to the category as such: 

```python
# your function here
def mygrades(grades):
  course_grade = grades[0]*weights[0] + grades[1]*weights[1] + grades[2]*weights[2]+ grades[3]*weights[3]+grades[4]*weights[4]


  return course_grade
```
The function was then used to show how different grades in different categories may impact a student's final grade. 

```python
# create a list of grades
grades = [80,70,50,90,85]

# create the list of weights
weights = [.35,.15,.20,.10,.20]

# Feed the following array into your function
mygrades(grades)
# print out your course grade
# use a formatted print statement to print two decimal places

print(f'The final course grade will be {mygrades(grades):.2f}')
```
with these inputs, the print statement returned "The final course grade will be 74.50"

# Projectile Motion
2D projectile motion, the main portion of the lab, was modeled using the Euler method for changing velocities and acceleration at different points of the trajectory.

## Initial values
Before creating a function, the values of the cannonball in the hypothetical canon had to be specified as well as the angle of trajectory, initial positions, and timestep value. 

```python
# enter the mass, radius of cannon ball
m = 6 #kg # what is a good value for the mass of a cannon ball
r = 0.15 # meters#radius of cannon ball

# enter acceleration
g = 9.8 # m/s^2

# enter initial conditions
theta0_deg = 30 # degrees
theta0 = np.radians(theta0_deg)
y0 = 0.1
x0 = 0
v0 = 100

# determine the initial x and y velocities

v0x = v0*np.cos(theta0)
v0y = v0* np.sin(theta0)

# enter time step dt

dt = 0.1
```
## Air resistance 
Air resistance is another force in projectile motion that can be accounted for by using the function  $$F_drag = C*rho*A*v**2$$ where C is a constant. 

B2 is a constant that can be used to substitute C, Rho, and Area, as these values together also produce a constant. 

C for a sphere is 0.5, while air density is 1.225 and the area of the side experiencing drag can be approximated as a circle, calculated using the formula A = pi*r**2. 

X and Y acceleration functions are: 
```python 
# write your function to calculate the vertical acceleration
def accel_y(v,vy,m,b2=0):
  g = 9.8

  ay = -g - b2/m*v*vy
  return ay

def accel_x(v,vx,m,b2=0):

  ax =  - b2/m*v*vx
  return ax
```

## Calculate
Next, the euler method could be used to append positional arguments as well as velocities at specified time values. 

```python
# write your calculate function to compute the Euler solution for position and velocity
# NOTE: this function will initialize the x/y position and velocities as empty lists

def calculate(x0,y0,v0x,v0y,dt,b2,m):
  vx = [v0x]
  vy = [v0y]
  x = [x0]
  y = [y0]
  t = [0]
  i = 1

  while y[i-1]>= 0:
    y.append(y[i-1] + vy[i-1]*dt)
    x.append(x[i-1] + vx[i-1]*dt)
    v = np.sqrt(vx[i-1]**2 + vy[i-1]**2)
    vx.append(vx[i-1] + accel_x(v,vx[i-1],m,b2=b2)*dt)
    vy.append(vy[i-1] + accel_y(v,vy[i-1],m,b2=b2)*dt)
    t.append(t[i-1]+dt)


    i += 1
  return t,x,y,vx,vy
```
To call the function, variables were brought in with the line of code as follows: 
```python
# Call your function to run the calculation
t,x,y,vx,vy = calculate(x0,y0,v0x,v0y,dt,B2,m)
```
## Plots 
To plot time against x position, y position, x velocity, and y velocity, subplots were used. 
```python
#plot results
plt.figure(figsize=(10,10))
plt.subplot(2,2,1)
plt.plot(t,x)
plt.xlabel('time (s)')
plt.ylabel('distance (m)')

plt.subplot(2,2,2)
plt.plot(t,y)
plt.xlabel('time (s)')
plt.ylabel('elevation (m)')

plt.subplot(2,2,3)
plt.plot(t,vx)
plt.xlabel('x Velocity')
plt.ylabel('time (sec)')

plt.subplot(2,2,4)
plt.plot(t,vy)
plt.xlabel('y Velocity')
plt.ylabel('time (sec)')
```
![image](https://github.com/user-attachments/assets/0621c6cd-f1e5-401f-8c43-3be9cc74db25)

## Plots with Air Resistance
```python
#with air resistance
# enter the mass, radius of cannon ball
m = 13 # what is a good value for the mass of a cannon ball
r = .3 #radius of cannon ball

# enter acceleration
g = 9.8

# enter initial conditions
theta0_deg = 30
theta0 = np.radians(theta0_deg)
y0 = 100
x0 = 0
v0=700
b2 = B2

# enter time step dt
dt = .1



plt.figure()

theta0_deg = np.arange(15,90,15)
for theta in np.radians(theta0_deg):

  theta0 = np.radians(theta)
  v0x = v0*np.sin(theta)
  v0y = v0*np.cos(theta)
  t,x,y,vx,vy = calculate(x0,y0,v0x,v0y,dt,b2,m)
  plt.plot(x,y)
  plt.xlabel('x')
  plt.ylabel('y')
  plt.title(f'theta = {theta}')
```
![image](https://github.com/user-attachments/assets/0dc0d26c-eacd-4741-b7d9-c03fbaf68b21)
## Without Air Resistance
```python 
#without air resistance
# enter the mass, radius of cannon ball
m = 13 # what is a good value for the mass of a cannon ball
r = .3 #radius of cannon ball

# enter acceleration
g = 9.8

# enter initial conditions
theta0_deg = 30
theta0 = np.radians(theta0_deg)



# enter time step dt
dt = .1

v0 = 25
plt.figure()

theta0_deg = np.arange(15,90,15)
for theta in np.radians(theta0_deg):
  y0 = 100
  x0 = 0
  v0=700

  theta0 = np.radians(theta)
  v0x = v0*np.sin(theta)
  v0y = v0*np.cos(theta)
  t,x,y,vx,vy = calculate(x0,y0,v0x,v0y,dt,0,m)
  plt.plot(x,y)
  plt.xlabel('x')
  plt.ylabel('y')
  plt.title(f'theta = {theta} without air resistance')
```
![image](https://github.com/user-attachments/assets/f745d0a0-294e-4a6c-8838-870dba16e5b4)

As demonstrated, air resistance acts to slow down a projectile and provides a more accurate depiction of a sphere in motion. 