# Analyzing the Mexico City Earthquake of 1985
First use !wget to import csv
```python 
!wget https://facultyweb.siena.edu/~rfinn/teaching/phys250/earthquakes-1984-1986.csv
```
Read in table 
```python 
equakes = Table.read('earthquakes-1984-1986.csv')
```
### Plot
```python 
import plotly.express as px
equakes = Table.read('earthquakes-1984-1986.csv')
fig = px.scatter_geo(equakes.to_pandas(),lat='latitude',lon='longitude', hover_name="mag", scope='world')
fig.show()
```
```python 
plt.figure(figsize=(12,6))
plt.scatter(equakes['longitude'],equakes['latitude'],s=equakes['mag'],alpha=.5)
plt.xlabel("Longitude (degrees)")
plt.ylabel("Latitude (degrees)")
```
![image](https://github.com/user-attachments/assets/74255114-f712-4818-9f18-2d72c2ac29ce)

### Histogram of magnitudes

```python 
plt.figure()
mybins = np.arange(2,9,.5)
t = plt.hist(equakes['mag'],bins=mybins)
plt.yscale('log')
plt.xlabel("Earthquake Magnitude",fontsize=14)
plt.ylabel("Number of Earthquakes, 1984-1986",fontsize=14)
```
![image](https://github.com/user-attachments/assets/a3ab2ea3-3653-41d7-a9ba-325e5e640a3c)

Fraction of large magnitude earthquakes
```python 
# fraction of large mag earthquakes

m8 = np.sum(equakes['mag'] > 7.9)
Ntot = len(equakes)
print(m8,'/',Ntot)
print(f"percent of earthquakes with mag > 7.9 = {m8/Ntot*100:.4f}")
```
2 / 19685
percent of earthquakes with mag > 7.9 = 0.0102

## Seismic Waves

```python
!wget https://facultyweb.siena.edu/~rfinn/teaching/phys250/mex1985_waveform.csv
```
Read in files

```python
sdat = Table.read('mex1985_waveform.csv')
```
Plot

```python
plt.figure()
plt.subplots_adjust(hspace=.4)
yvars = ['accel','vel','displ']
for i in range(len(yvars)):
  plt.subplot(3,1,i+1)
  plt.plot(sdat['time'],sdat[yvars[i]])
  plt.ylabel(yvars[i])
  plt.axhline(y=0,ls=':',color='k')
plt.xlabel("Time (sec)")
```
![image](https://github.com/user-attachments/assets/dfa0af1f-0063-4f07-bfb4-a19ed3ac32ce)

