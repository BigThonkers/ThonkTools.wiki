## TT.linreg

In this case, we aren't using ufloat or pandas.
Ufloat is unumpy's uarray but for floats instead of arrays.
Pandas is a slick way to import and view tables, csv files etc. However, if you e.g. want to use every other value,
```py
data = pd.read_csv('measurements', delimiter='\t', index_col=None)

print(data.Column[0::2])
```
It won't work as intended with ThonkTools.

Import packages:
``` py
import ThonkTools as TT
import numpy as np
from uncertainties import ufloat
import pandas as pd
from uncertainties import unumpy as unp
import matplotlib.pylab as plt
```
Input nominal values. Here, we're opening a CSV file.

``` py
with open('my_values', 'r') as myfile:
    data = myfile.read().replace(',', '.').replace('\n', ',').replace('	', ',')

datarray = data.split(',')
array = np.array([float(i) for i in datarraya[:-1]])
```
Combining our values with uncertainties.

``` py
uncertainty = 0.5
values = unp.uarray(array, uncertainty)
```
Since the above values represent our y-axis, we need to specify the x-axis now.

``` py
x = np.linspace(start=0, stop=5, num=6)
```
Create our subplot and give it a nice grid..

``` py
fig = plt.figure()
ax = fig.add_subplot(1, 1, 1)
ax.minorticks_on()

# Customize the major grid
ax.grid(which='major', linestyle='-', linewidth='1', color='black')
# Customize the minor grid
ax.grid(which='minor', linestyle=':', color='blue')
```
Add our errorbars and linear regression.

``` py
ax.errorbar(x, unp.nominal_values(values), yerr=unp.std_devs(values), fmt='x', color='purple')
TT.linreg(x, unp.nominal_values(values), color='blue', subplot=ax)
```
Customize end results size, label it, plot and save.

``` py
fig_size = plt.rcParams["figure.figsize"]
fig_size[0] = 10
fig_size[1] = 7.5
plt.rcParams["figure.figsize"] = fig_size
plt.xlabel(r'$x\,[\mathrm{unit}]$')
plt.ylabel(r'$y\,[\mathrm{unit}]$')
plt.title('My beautiful graph')
plt.savefig(fname='graph.png', dpi=300)

plt.show()
```