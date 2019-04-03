First, import the necessary packages:
```py
from sympy import symbols, diff, latex
import sympy as sp
```
Now, establish the symbols to be used:
```py
x, y, z = symbols('x, y, z')
```
If you'd like one of these values to have an index, change the string according to how it'd be written in LaTeX:
```py
x, y, z = symbols('x_a, y_b, z_c')
```
To derive and print the LaTeX code, use the symbols above and whatever function you want to use. In this example, we'll use ```a * b * c```:
```py
derivation = diff(a * b * c, a)
latex_code = latex(derivation)
print(latex_code)
```
Rinse and repeat for every variable you want to derive for.