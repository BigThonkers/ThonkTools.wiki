Your table should look as follows:
```
a	b
c	d
```
With the spaces between columns being tabs. Columns do not have to align. If you have an Excel table you want to export, you should be able to save it as a .txt file, which would have this format.

If your input file doesn't require any special adjustments, simply do:
```py
import ThonkTools as TT

print(TT.csvtex("foo.txt"))
```
However, if you're using Excel and your .txt file is filled with "E+10" and the like, use the Excel Tractor on it:
```py
import ThonkTools as TT

print(TT.extractor(TT.csvtex("foo.txt")))
```
Both of these will output LaTeX code for a table. If you want European output, you'll want to do
```py
import ThonkTools as TT
print(TT.extractor(TT.csvtex("foo.txt", dec_comma=True), cdot=True)
```
The difference should be self-explanatory.
To print everything on one line, change line_break to False.
If you want a pre-formated scientific style table, you can use the style option:
```py
TT.csvtex("foo.txt", style="nutrition")
```
You can also set the caption with the caption option.
The index option has yet to be implemented.