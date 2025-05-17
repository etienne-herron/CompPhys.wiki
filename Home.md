Welcome to the CompPhys wiki!











``` 
# Lines with a ticked patheffect
import matplotlib.pyplot as plt
import numpy as np

from matplotlib import patheffects

# Plot a straight diagonal line with ticked style path
fig, ax = plt.subplots(figsize=(10, 10))
ax.plot([0, 1], [0, 1], label="Line",
        path_effects=[patheffects.withTickedStroke(spacing=7, angle=135)])

# Plot a curved line with ticked style path
nx = 101
x = np.linspace(0.0, 1.0, nx)
y = 0.3*np.sin(x*8) + 0.4
ax.plot(x, y, label="Curve", path_effects=[patheffects.withTickedStroke()])

ax.legend()

plt.show()
```
``` 
# make another polar plot showing sine and cosine of theta
# let theta range from zero to 2 pi, with 200 steps

theta = np.linspace(0,2*np.pi,200)
r = np.sin(theta)

fig, ax = plt.subplots(subplot_kw={'projection': 'polar'},figsize=(6,6))

ax.plot(theta, r)

# enter code to plot cos(theta)
ax.plot(np.cos(theta),r)


ax.set_rticks([0.25, .5, .75,1])  # Less radial ticks
ax.grid(True)
```

```
# open a figure
plt.figure(figsize=(7,6))

# use the plt.plot command to plot magnitude versus temperature
# plot the points using blue stars

# set alpha=.2 so you can see the points better
plt.plot(temp,mag,"b*", alpha = .2)

# limit the x range uto (0,13000) using plt.xlim()
plt.xlim((0,13000))

# limit the x range uto (-5,20) using plt.ylim()
plt.ylim((-5,20))

# invert the x axis so that high lumonisities are on the left
ax = plt.gca()
ax.invert_xaxis()

# invert the y axis because magnitudes are weird in that
# brighter objects have lower magnitudes
ax.invert_yaxis()

# label your x and y axis
plt.xlabel('Temperature')
plt.ylabel('Magnitude')
# the sequence in the lower left is white dwarfs

# add a text label to show where the white dwarfs are
# using plt.text()  (use help(plt.text) to learn how to use it.)
plt.text(12300,12, 'White Dwarfs')


# the sequence around T=5000 and magnitude=0 are giants
# add a label to show where the giants are using plt.text()
plt.text(5000,0,"Giants")

# plot again using the scatter plot command,
# and color code by the temperature of the star
# note that c=mycolor is how you add color to the scatter plot.
mycolor = np.arange(len(temp))
plt.scatter(temp,mag,c = mycolor )
plt.xlim((0,13000))
plt.ylim((-5,20))


ax = plt.gca()
ax.invert_xaxis()

# invert the y axis because magnitudes are weird in that
# brighter objects have lower magnitudes
ax.invert_yaxis()

# label your x and y axis
plt.xlabel('Temperature')
plt.ylabel('Magnitude')
# the sequence in the lower left is white dwarfs

# add a text label to show where the white dwarfs are
# using plt.text()  (use help(plt.text) to learn how to use it.)
plt.text(12300,12, 'White Dwarfs')


# the sequence around T=5000 and magnitude=0 are giants
# add a label to show where the giants are using plt.text()
plt.text(5000,0,"Giants")
```
1. Inverting axis to have a better presenting plot with blue star markers
2. this allows you to graph with varying colors that change based on the temperature of the star
