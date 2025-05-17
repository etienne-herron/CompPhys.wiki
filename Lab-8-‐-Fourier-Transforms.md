# Overview
Essentially, all functions can be written as a sum of cosine and sine functions. 



## Summing Cosine Functions

f(t) = A*cos(ωt + φ) 
Within the range of 0 and 4, we can set the angular frequencies, amplitudes, and phase shifts

```python
# use linspace to set up time array called t
t = np.linspace(0,4,100)
# Set up the three cosine curves
A = [0.5,1,0.75]
phi = [np.pi/2,np.pi,(3/2)*np.pi]
omega = [np.pi,2*np.pi,4*np.pi]


f1 = A[0] * np.cos(omega[0]*t + phi[0])
f2 = A[1] * np.cos(omega[1]*t + phi[1])
f3 = A[2] * np.cos(omega[2]*t + phi[2])
sum = f1 + f2 + f3

# create your graph here
plt.figure()
plt.plot(t,f1,label= 'Curve 1')
plt.plot(t,f2, label = 'Curve 2')
plt.plot(t,f3, label = 'Curve 3')
plt.xlabel('Time')
plt.ylabel('f(t)')
plt.title('Cosine curves 1,2, and 3')
plt.legend()
```
![image](https://github.com/user-attachments/assets/934c03c4-dc1b-4946-ae34-eff5cd51f9b7)

```python 
plt.figure()
plt.plot(t,sum)
plt.xlabel('Time')
plt.ylabel('f(t)')
plt.title('Sum of cosine functions')
```
![image](https://github.com/user-attachments/assets/f81dc040-bece-4864-a786-132408981cb0)

## Fourier Transform of Summed Wave

```python 
from numpy.fft import fft

# get the FFT of the summed wave
# save the output into the variable Y

Y = fft(sum)

#######################################################
## the following code will help convert the output from
## fft into a result we can interpret
#######################################################

n=len(t)

power = np.abs(Y[1:int(n/2)])/(n/2+1)# the power

# the following code converts the time array to a frequency array
TMAX = (t[1]-t[0])*(n-1)
df = 1/TMAX # this is the lowest frequency we can sample
frequency=np.arange(int(n/2))*df


# create a figure showing power versus frequency
plt.figure()
plt.plot(frequency[0:-1],power)
# label the axes
plt.xlabel('Frequency (Hz)')
plt.ylabel('Power')
# add a grid using plt.grid()
plt.grid()
```
![image](https://github.com/user-attachments/assets/488ace15-0181-49c9-86c5-962820089dc6)
This shows the amplitudes of the cosine curves. This relates directly to the summation of the waves.

## Analyzing Sunspots
```python 
# wget command here
!wget http://www-personal.umich.edu/~mejn/cp/data/sunspots.txt
```
Read in the file
```python 
# code to read in file

# save the month as month and the number of sunspots as nspots
months, nspots = np.loadtxt('sunspots.txt', unpack = True)
```
### Plot graph

```python 
# make your graph here
plt.figure()
plt.plot(months, nspots)
plt.xlabel('Time (months)')
plt.ylabel('Nspots')
```
![image](https://github.com/user-attachments/assets/769176c0-655a-4830-930e-ba57670b1788)
 
### Number of Sunspots

```python 
# run fft on nspots
Y = fft(nspots)

# copy code from part 2 to convert the output of fft
t = months

n=len(t)

power = np.abs(Y[1:int(n/2)])/(n/2+1)# the power

# the following code converts the time array to a frequency array
TMAX = (t[1]-t[0])*(n-1)
df = 1/TMAX # this is the lowest frequency we can sample
frequency=np.arange(int(n/2))*df

# convert the frequency to period: period = 1/frequency
period = 1/frequency



# plot the power versus period, rather than versus frequency

# create a figure showing power versus period
plt.figure()
plt.plot(period[0:-1],power)
# label the axes
plt.xlabel('Period')
plt.ylabel('Power')
# add a grid using plt.grid()
plt.grid()
```

![image](https://github.com/user-attachments/assets/77d4e84c-2bf4-4774-9f46-856c3acab5d8)

## Build Square from Cosine Functions 

This shows that successive waves can be used in a specific decreasing pattern to create squares. 

```python 
T = 1# Period is 1 sec
a0 = 1 # no DC offset
w0 = 2*np.pi/T
t = np.linspace(0,4*T, 100)

# try adding 50 sine functions together
sumwave = np.zeros(len(t))
for i in range(1,100,2):

  # compute a new sine function
  A = a0/(i)

  sumwave += A*np.sin(i*w0*t)

  # plot the sine versus time

  # add the new function to the sum


# plot the sumwave vs time
  plt.plot(t,sumwave)
  plt.xlabel('Time')
  plt.ylabel('Sine Function')
```
![image](https://github.com/user-attachments/assets/a3fb0779-e78d-49d0-8700-aa165be38830) 

## Musical Instruments

Fourier transforms can also be used to analyze the frequencies of musical instruments such as a piano and trumpet. 

```python 
# wget files
!wget http://www-personal.umich.edu/~mejn/cp/data/piano.txt
!wget http://www-personal.umich.edu/~mejn/cp/data/trumpet.txt

# load files
trumpet = np.loadtxt('trumpet.txt',unpack = True)
piano = np.loadtxt('piano.txt', unpack = True)
```
```python
# plot the waveforms
plt.subplot(2,1,1)
plt.plot(piano, label = 'Piano')
plt.xlabel('Time')
plt.ylabel('Amplitude')
plt.legend()

plt.subplot(2,1,2)
plt.plot(trumpet,'r', label = 'Trumpet')
plt.xlabel('Time')
plt.ylabel('Amplitude')
plt.legend()
```
![image](https://github.com/user-attachments/assets/8c5deafa-d712-4d60-a9d9-fc0dbbbcfa63)

### Analyzing Frequncies

```python 
# compute the Fourier transform
Y = fft(piano)

Tmax = len(piano)/44100 # Tmax in seconds
n=len(piano)
power = abs(Y)
TMAX = (len(piano))/44100 # max time in sec
df = 1/TMAX
freq=np.arange(int(n/2))*df
```
Plot 
```python
plt.figure()
plt.plot(freq,power[0:n//2])
plt.xlabel('Frequency')
plt.ylabel('Power')
plt.title('Piano')
```
![image](https://github.com/user-attachments/assets/57c0a20a-7225-48cf-97f1-74140fcef80c)

```python 
# compute the Fourier transform
Y2 = fft(trumpet)

Tmax = len(trumpet)/44100 # Tmax in seconds
n=len(piano)
power = abs(Y2)
TMAX = (len(trumpet))/44100 # max time in sec
df = 1/TMAX
freq2=np.arange(int(n/2))*df

plt.figure()
plt.plot(freq,power[0:n//2], "r")
plt.xlabel('Frequency')
plt.ylabel('Power')
plt.title('Trumpet')
```
![image](https://github.com/user-attachments/assets/f071a6e6-28df-4937-9795-52547e8bc3af)