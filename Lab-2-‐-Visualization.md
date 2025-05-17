To start, ensure we have the correct modules imported
# Necessary Modules
```Python
# We will import the modules that we need in the first cell
# so we don't have to run this part repeatedly

import numpy as np
from matplotlib import pyplot as plt
from astropy.table import Table
# the following module is used to read in image files
from matplotlib import image 
%matplotlib inline
```
# Modulo Operator
the modulo operator, (%) returns the remainder after performing division. For example, after performing the operation 9 % 2, the return value should be 1, since 9 is an odd number and cannot evenly be divided by 2. 

Below is a function that utilizes this modulo to differentiate between even and odd numbers
```Python
# create your function here
def oddeven(n): 
  if type(n) != int: 
    print("please enter an integer")
  elif (n %2) == 0: 
    print("even number")
  elif (n%2) == 1: 
    print("odd number")
```
#!wget 
"!wget" allows us to read in data from a URL and "!ls"  checks out the contents of the directory

By referring to the URL, you can specify which column of the data is what.

ex: 
```Python
star_data = np.loadtxt('stars.txt')
# set the first column equal to temp in Kelvin
temp = star_data[:,0]

# set the second column equal to magnitude
mag = star_data[:,1]

# open a figure
plt.figure(figsize=(7,6))

# use the plt.plot command to plot magnitude versus temperature
# plot the points using blue stars
# set alpha=.2 so you can see the points better
plt.plot(star_data[:,0],star_data[:,1],'b*',alpha=.2)

# limit the x range uto (0,13000) using plt.xlim()
plt.xlim(0,13000)

# limit the x range uto (-5,20) using plt.ylim()
plt.ylim(-5,20)

# invert the x axis so that high lumonisities are on the left
ax = plt.gca()
ax.invert_xaxis()

# invert the y axis because magnitudes are weird in that
# brighter objects have lower magnitudes
ax.invert_yaxis()

# label your x and y axis
plt.xlabel("temperature", fontsize= 16)
plt.ylabel("magnitude", fontsize = 16)

# the sequence in the lower left is white dwarfs

# add a text label to show where the white dwarfs are
# using plt.text()  (use help(plt.text) to learn how to use it.)
plt.text(10000,10,"white dwarfs")

# the sequence around T=5000 and magnitude=0 are giants
# add a label to show where the giants are using plt.text()
plt.text(5000, 0, "giants")
```
![image](https://github.com/user-attachments/assets/68a3a13c-1b60-4fab-b297-a08fdfe8740a)

By plotting the same thing but instead with a scatter plot, the data can be represented differently. 
```Python
# plot again using the scatter plot command,
plt.scatter(temp, mag, s = 20, c = temp)
# and color code by the temperature of the star
# note that c=mycolor is how you add color to the scatter plot.
plt.title("temperature vs. magnitude")
plt.xlabel("temperature", fontsize = 16)
plt.ylabel("magnitude", fontsize =16)
```
![image](https://github.com/user-attachments/assets/64e7e98a-80d0-4dd9-abb9-937902237802)
## Plotting with polar axis
```Python
# create an array of radial values, r, that range from 0 to 2 with 200 steps
r = np.linspace(0,2,200)
# create an array of angles, theta, that is 2*np.pi*r
theta = 2*np.pi*r

# the main plotting commands are in place below
fig, ax = plt.subplots(subplot_kw={'projection': 'polar'})
ax.plot(theta, r)
ax.set_rmax(2)
ax.set_rticks([0.5, 1, 1.5, 2])  # Less radial ticks
ax.set_rlabel_position(-22.5)  # Move radial labels away from plotted line
ax.grid(True)

ax.set_title("A line plot on a polar axis", va='bottom')
plt.show()
```
![image](https://github.com/user-attachments/assets/be4023c7-2411-43f7-ac76-2c4d0e03e0d4)
```Python
# make another polar plot showing sine and cosine of theta
# let theta range from zero to 2 pi, with 200 steps

theta = np.linspace(0,2*np.pi,200)
r = np.sin(theta)

fig, ax = plt.subplots(subplot_kw={'projection': 'polar'},figsize=(6,6))

ax.plot(theta, r)

# enter code to plot cos(theta)
ax.plot(theta,np.cos(theta))
ax.set_rticks([0.25, .5, .75,1])  # Less radial ticks
ax.grid(True)
```
![image](https://github.com/user-attachments/assets/3ba29e99-effb-458c-96e7-0b325e34c4a1)

*"plt.imshow" can be used to display images obtained by using "!wget". The image must be read in after being imported by using the line of code image.imread(''), making sure to insert the proper name of the image.

# Fitting
np.polyfit allows data to be best fit to a polynomial function. The parameters are x, y, and the degree of the expected function. If the third parameter is 1, the graph should show a linear representation of the best fit line.

Example: 
$$ V = (h/e)*v - \phi $$
where V is voltage, phi is energy needed to remove electron from metal, h is Planck's constant, and e is the electron charge in Coulombs ($$ 1.6 *10^-19 $$)

in this example, V is our Y and v is our x. 



```Python 
milikan_data = np.loadtxt("millikan.txt")
v = milikan_data[:,0]
V = milikan_data[:,1]
c = np.polyfit(v,V,1)
xline = np.linspace(np.min(v),np.max(v),100)
yline = np.polyval(c,xline)

plt.figure(figsize=(7,6))
plt.plot(v,V,'r*',alpha=.8)
plt.plot(xline,yline)

```
![image](https://github.com/user-attachments/assets/9ab6a5f9-6fb5-400d-936e-2d990866a74d)

# Histograms
np.random.normal will generate random values that have a normal gaussian distribution

```Python
plt.figure(figsize=(8,6))
gauss_values = np.random.normal(size=100)
plt.hist(gauss_values)
print("average value = {:.2f}".format(np.mean(gauss_values)))
print("the STD = {:.2f}".format(np.std(gauss_values)))
avg = np.mean(gauss_values)
std = np.std(gauss_values)

# add code to plot a vertical line at the average
# use plt.axvline()
plt.axvline(color = "b")
# add code to plot dotted vertical lines at 
# average + std
plt.axvline(std, c = "r")
# average - std
plt.axvline(-std, c = "y")

# once your figure is set, try increasing the sample size
# what happens to the mean and std as the sample size increases? 
```
![image](https://github.com/user-attachments/assets/368db147-6cab-41bd-8648-632b5ab533da)

# Multi-panel plot
Using "plt.subplot", multiple graphs can be generated next to one another. 

In this example, we can show its use by plotting sin, cos, tan, and a fourth that combines the functions. 

```Python
plt.subplot(2,2,1)
x = plt.plot(theta,np.sin(theta))

plt.subplot(2,2,2)
y = plt.plot(theta, np.cos(theta))

plt.subplot(2,2,3) 
z = plt.plot(theta,np.tan(theta))

plt.subplot(2,2,4)
x = plt.plot(theta,np.sin(theta))
y = plt.plot(theta, np.cos(theta))
z = plt.plot(theta,np.tan(theta))
plt.ylim(-1.5,1.5)
```
![image](https://github.com/user-attachments/assets/8b29248a-4a44-4f1d-9728-51050b9edc13)

#3D Plots

Including time, x, and y allows for a 3D plot to be created using "ax = plt.axes(projection = '3d')"

```Python
fig = plt.figure()
 
ax = plt.axes(projection = '3d')
time = np.linspace(0,10)
x = np.cos(time)
y = np.sin(time)
plt.plot(x,y,time)

# add your title here!
plt.title("3-D Data")
```
![image](https://github.com/user-attachments/assets/b00e89d9-14fc-4968-a5c2-a688990a0935)

# Plotting white noise and frequency

```Python

np.random.seed(19680801)

dt = 0.01
t = np.arange(0, 30, dt)
nse1 = np.random.randn(len(t))                 # white noise 1
nse2 = np.random.randn(len(t))                 # white noise 2

# Two signals with a coherent part at 10 Hz and a random part
s1 = np.sin(2 * np.pi * 10 * t) + nse1
s2 = np.sin(2 * np.pi * 10 * t) + nse2

fig, axs = plt.subplots(2, 1)
axs[0].plot(t, s1, t, s2)
axs[0].set_xlim(0, 2)
axs[0].set_xlabel('Time')
axs[0].set_ylabel('s1 and s2')
axs[0].grid(True)

cxy, f = axs[1].cohere(s1, s2, 256, 1. / dt)
axs[1].set_ylabel('Coherence')

fig.tight_layout()
plt.show()
```
![image](https://github.com/user-attachments/assets/3deda5b6-c5e9-45d0-91ef-05fc3f81b6b7)




