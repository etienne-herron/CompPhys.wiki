Welcome to the CompPhys wiki!

```python 
# code to make plot here

##x = np.arange(10) - commented out

# print(x)

# another way to do a range from 0 to 10 is linspace ( the third value is the amount of steps that you desire)

# define x using np.linspace
x = np.linspace(0,10,100)
# define y
y = 2*x**2

# open a figure
plt.figure(figsize = (10,4))
plt.subplot(1,2,1)
# plot y vs x using plt.plot
plt.plot(x,y,'cs', markersize= 4, label = "$y = 2x^2$" )
plt.xlabel("x")
plt.ylabel("y")
plt.title("A Beautiful Plot", fontsize = 20)
plt.legend()

# make another figure, but use plt.scatter instead of plt.plot
plt.subplot(1,2,2)
mycolor = np.arange(len(x))
plt.scatter(x,y,s = 2, c=mycolor,label = "$y = 2x^2$" )
plt.xlabel("x")
plt.ylabel("y")
plt.title("A Beautiful Plot", fontsize = 20)
plt.legend()
```


