### Table of Contents
* [Halley's Method](Plotting-Newton's-Method-and-Halley's-Method)
* [Halley Fractal](#halley-fractal)
* [Correction](#correction-to-video)
* [Generalized Halley's Method](#generalized-halleys-method)

# Halley Fractal
[![Halley Fractal video](https://img.youtube.com/vi/3WiVGSy_084/0.jpg "Halley's Method")](https://youtu.be/3WiVGSy_084)

See [Newton Fractal](https://github.com/osveliz/numerical-veliz/wiki/Newton-Fractal) documentation.

The video covering Halley Fractals can be found here [https://youtu.be/3WiVGSy_084](https://youtu.be/MWD2A0Vg2V0). Code to generate these fractals is given in [HalleyFractal.plt](https://github.com/osveliz/numerical-veliz/tree/master/src/rootfinding/HalleyFractal.plt) written in gnuplot. To run the program have gnuplot installed ([gnuplot.info](http://www.gnuplot.info/)) then type `gnuplot HalleyFractal.plt` in the terminal in the directory where HalleyFractal.plt is saved. Alternatively, open the gnuplot app then go to File > Open and select the HalleyFractal.plt file, or from gnuplot `cd` to correct directory and then type `load 'HalleyFractal.plt'`. The fractal will be generated and stored in HalleyFractal.png and can take a while depending on the number of iterations, function complexity, and resolution. You can edit the .plt file using any text editor though I would recommend [VS Code](https://code.visualstudio.com/) with the gnuplot syntax highlighting extension.

The following fractals were created using the following functions and settings normally centered at 0 + 0i with r of 2 and a 16:9 ratio. 

## z<sup>3</sup> - 1
```gnuplot
p(z) = z ** 3 - 1
dp(z) = 3 * z ** 2
ddp(z) = 6*z
```
![z^3-1](https://github.com/osveliz/numerical-veliz/blob/master/photos/HalleyFractal/z3-1.png "z^3-1")
```gnuplot
a = 0.5
```
![z^3-1](https://github.com/osveliz/numerical-veliz/blob/master/photos/HalleyFractal/z3-1half.png "z^3-1 a=0.5")
```gnuplot
a = {0.5,0.5}
```
![z^3-1](https://github.com/osveliz/numerical-veliz/blob/master/photos/HalleyFractal/z3-1halfhalfi.png "z^3-1 a=0.5+0.5i")

## z<sup>8</sup>+15z<sup>4</sup>-16
```gnuplot
p(z) = z**8 + 15*z**4 - 16
dp(z) = 8*z**7 + 60*z**3
ddp(z) = 56*z**6 + 180*z**2
```
![z^8-15z^4+16](https://github.com/osveliz/numerical-veliz/blob/master/photos/HalleyFractal/z8+15z4-16.png "z^8+15z^4-16")
```gnuplot
a = 0.5
```
![z^8-15z^4+16](https://github.com/osveliz/numerical-veliz/blob/master/photos/HalleyFractal/z8+15z4-16half.png "z^8+15z^4-16 a=0.5")
```gnuplot
a = {0.5,0.5}
```
![z^8-15z^4+16](https://github.com/osveliz/numerical-veliz/blob/master/photos/HalleyFractal/z8+15z4-16halfhalfi.png "z^8+15z^4-16 a=0.5+0.5i")
```gnuplot
centerx = .62
centeri = .619
r = .1
```
![z^8-15z^4+16](https://github.com/osveliz/numerical-veliz/blob/master/photos/HalleyFractal/z8+15z4-16halfhalfizoom.png "z^8+15z^4-16 zoomed in")
## arctan(z)
```gnuplot
p(z) = atan(z)
dp(z) = 1 / (z**2 +1)
ddp(z) = (-2*z) / ((z**2+1)**2)
```
![arctan](https://github.com/osveliz/numerical-veliz/blob/master/photos/HalleyFractal/arctan.png "arctan(z)")
```gnuplot
a = 0.5
```
![arctan](https://github.com/osveliz/numerical-veliz/blob/master/photos/HalleyFractal/arctan-half.png "arctan(z) a=0.5")
```gnuplot
a = {0.5,0.5}
```
![arctan](https://github.com/osveliz/numerical-veliz/blob/master/photos/HalleyFractal/arctan-halfhalfi.png "arctan(z) a=0.5+0.5i")
## sin(z)
```gnuplot
p(z) = sin(z)
dp(z) = cos(z)
ddp(z) = -sin(z)
```
![sin](https://github.com/osveliz/numerical-veliz/blob/master/photos/HalleyFractal/sin.png "sin(z)")
```gnuplot
a = 0.5
```
![sin](https://github.com/osveliz/numerical-veliz/blob/master/photos/HalleyFractal/sin-half.png "sin(z) a=0.5")
```gnuplot
a = {0.5,0.5}
```
![sin](https://github.com/osveliz/numerical-veliz/blob/master/photos/HalleyFractal/sin-halfhalfi.png "sin(z) a=0.5+0.5i")
# Colored Roots
See [Newton Fractal](https://github.com/osveliz/numerical-veliz/wiki/Newton-Fractal) documentation for details on how to isolate the portion that converges on a single root. Then use your favorite photo editor to remove the backgrounds, recolor, and then combine.
![z3-1](https://github.com/osveliz/numerical-veliz/blob/master/photos/HalleyFractal/z3-1(color).png "z^3-1 in color")
![z8+15z4-16](https://github.com/osveliz/numerical-veliz/blob/master/photos/HalleyFractal/z8+15z4-16(color).png "z^8+15z^4-16 in color")

# Reference Links
* [On the Geometry of Halley's Method](https://www.jstor.org/stable/2975033)
* [Halley's Method (Latin)](https://royalsocietypublishing.org/doi/abs/10.1098/rstl.1694.0029)
* [Halley's Method (English)](https://biodiversitylibrary.org/page/23266907)
* [Thomas Fantet de Lagny (French)](https://nubis.univ-paris1.fr/ark%3A/15733/3415#?c=0&m=0&s=0&cv=0&xywh=-312%2C-140%2C2406%2C2799)
* [Raphson's Book](https://archive.org/details/bub_gb_4nlbAAAAQAAJ/page/n5)
* [A Synopsis of the Astronomy of Comets (English)](https://library.si.edu/digital-library/book/synopsisofastron00hall)
* [A Synopsis of the Astronomy of Comets (Latin)](https://www.jstor.org/stable/102980)
* [Principia (English)](https://openlibrary.org/books/OL7089085M/Newton%27s_Principia)
* [Principia (Latin)](https://www.loc.gov/item/28020872)
* [Brook Taylor and the method of increments](https://link.springer.com/article/10.1007/BF00329903)
* [Royal Society Charter](http://ttp.royalsociety.org/ttp/ttp.html?id=c627ecf4-22aa-4e4f-8919-c6a514f441aa&type=book)

## Correction to Video
[![Video Mistakes and How to Fix Them](https://img.youtube.com/vi/4jw0cjddmB8/0.jpg "Video Mistakes and How to Fix Them")](https://youtu.be/4jw0cjddmB8)

The example at 8:08 had an error with the programming of f'(x). The bug caused the numbers in the table and the plots for that example to be incorrect. There is a separate issue in that example where 2 was written as the input instead of -2. Also there is typo in the name Christopher Wren at 0:46.

# Generalized Halley's Method
[![Generalized Halley's Method](https://img.youtube.com/vi/vV-8ctkMAY0/0.jpg "Generalized Halley's Method")](https://youtu.be/vV-8ctkMAY0)

The video covering Generalized Halley's method can be found [here](https://youtu.be/vV-8ctkMAY0). Code is available [here](https://github.com/osveliz/numerical-veliz/blob/master/src/systems/GeneralHalley.m). The code can be run online (no installation needed) via [octave-online](https://octave-online.net/bucket~2YYiD1JAEWhBKNuy5pwkks). Similar instructions can be found [here](Newton's-Method#solving-systems-of-equations).

References:
* "Abstract Padé-approximants for the solution of a sytem of nonlinear equations" by Cuyt and van der Cruyssen [doi](https://doi.org/10.1016/0898-1221(83)90119-0)
* "Konstruktion und Durchführung von Iterationsverfabren höherer Ordnung" by Ehrmann [doi](https://doi.org/10.1007/BF00281379)
* "The Solution of Equations by Continued Fractions" by Frame [doi](https://doi.org/10.1080/00029890.1953.11988293)
* "Iterative Solution of Nonlinear Equations in Several Variables" by Ortega and Rheinboldt [books.google.com](https://books.google.com/books/about/Iterative_Solution_of_Nonlinear_Equation.html?id=UEFRfUZBpUEC)