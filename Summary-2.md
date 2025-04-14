To start, ensure we have the correct modules imported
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

