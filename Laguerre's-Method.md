[![Laguerre's Method video](https://img.youtube.com/vi/blOARV4lnIM/0.jpg "Laguerre's Method")](https://youtu.be/blOARV4lnIM)

The video covering Laguerre's Method can be found here [https://youtu.be/blOARV4lnIM](https://youtu.be/blOARV4lnIM). Example code is provided written in [Perl](https://www.perl.org/) and can be found at [Laguerre.pl](https://github.com/osveliz/numerical-veliz/blob/master/src/rootfinding/Laguerre.pl). You can run the program locally by typing `perl Laguerre.pl` or run the program online using [CodingGround](http://tpcg.io/b5pGau).

Reference links:
* "Racines d'une Équation Algébrique" by Laguerre [Hathi Trust Digital Library](https://babel.hathitrust.org/cgi/pt?id=miun.aan9493.0001.001&view=1up&seq=103)
* "On Laguerre's Method" by K. A. Redish [Taylor & Francis Online](https://www.tandfonline.com/doi/abs/10.1080/0020739740050112)
* "Numerical Methods That Work" by Forman S. Acton [https://books.google.com](https://books.google.com/books?id=cGnSMGSE5Y4C&lpg=PP1&pg=PA187#v=onepage&q&f=false)


# Laguerre's Fractals
Code to generate these fractals is given in [LaguerreFractal.plt](https://github.com/osveliz/numerical-veliz/tree/master/src/rootfinding/LaguerreFractal.plt) written in gnuplot. To run the program have gnuplot installed ([gnuplot.info](http://www.gnuplot.info/)) then type `gnuplot LaguerreFractal.plt` in the terminal in the directory where LaguerreFractal.plt is saved. Alternatively, open the gnuplot app then go to File > Open and select the LaguerreFractal.plt file, or from gnuplot `cd` to correct directory and then type `load 'LaguerreFractal.plt'`. The fractal will be generated and stored in LaguerreFractal.png and can take a while depending on the resolution. You can edit the .plt file using any text editor though I would recommend [VS Code](https://code.visualstudio.com/) with the gnuplot syntax highlighting extension.

The following fractals were created using the following functions and settings normally centered at 0 + 0i with r of 2 and a 16:9 ratio. 

## z<sup>3</sup>-1
```
a = {1,0} #1+0*i
p(z) = z**3-1
dp(z) = 3*z**2
ddp(z) = 6*z
deg = 3
```
![z^3-1](https://github.com/osveliz/numerical-veliz/blob/master/photos/LaguerreFractal/z3-1.png "z^3-1")
```
a = {.5,0}
```
![z^3-1half](https://github.com/osveliz/numerical-veliz/blob/master/photos/LaguerreFractal/z3-1half.png "z^3-1 a=0.5")
```
a = {.5,.5}
```
![z^3-1halfhalfi](https://github.com/osveliz/numerical-veliz/blob/master/photos/LaguerreFractal/z3-1halfhalfi.png "z^3-1 a=0.5+0.5i")
## z<sup>8</sup>+15z<sup>4</sup>-16
```
a = {1,0} #1+0*i
p(z) = z**8 + 15*z**4 - 16
dp(z) = 8*z**7 + 60*z**3
ddp(z) = 56*z**6 + 180*z**2
deg = 8
```
![z^8+15z^4-16](https://github.com/osveliz/numerical-veliz/blob/master/photos/LaguerreFractal/z8+15z4-16.png "z^8+15z^4-16")
```
a = {.5,0}
```
![z^8+15z^4-16half](https://github.com/osveliz/numerical-veliz/blob/master/photos/LaguerreFractal/z8+15z4-16half.png "z^8+15z^4-16 a=0.5")
```
a = {.5,.5}
```
![z^8+15z^4-16halfhalfi](https://github.com/osveliz/numerical-veliz/blob/master/photos/LaguerreFractal/z8+15z4-16halfhalfi.png "z^8+15z^4-16 a=0.5+0.5i")
```
r = .15
```
![z^8+15z^4-16halfhalfizoom](https://github.com/osveliz/numerical-veliz/blob/master/photos/LaguerreFractal/z8+15z4-16(zoom).png "z^8+15z^4-16 zoom")
# Coloring by Root
See documentation for [Newton Fractal](https://github.com/osveliz/numerical-veliz/wiki/Newton-Fractal) and apply the same approach.
## z<sup>3</sup>-1
![z^3-1](https://github.com/osveliz/numerical-veliz/blob/master/photos/LaguerreFractal/z3-1(color).png  "z^3-1 in color")
## z<sup>8</sup>+15z<sup>4</sup>-16
![z^8+15z^4-16halfhalficolor](https://github.com/osveliz/numerical-veliz/blob/master/photos/LaguerreFractal/z8+15z4-16(colored).png "z^8+15z^4-16 in color")
