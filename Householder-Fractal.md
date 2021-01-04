[![Householder's Method video](https://img.youtube.com/vi/F9DFewL0mho/0.jpg "Householder's Method")](https://youtu.be/F9DFewL0mho)

For Householder's Method documentation visit [here](https://github.com/osveliz/numerical-veliz/wiki/Householder's-Method). See [Newton Fractal](https://github.com/osveliz/numerical-veliz/wiki/Newton-Fractal) for additional fractal information.

The video covering Householder Fractals can be found here [https://youtu.be/F9DFewL0mho](https://youtu.be/F9DFewL0mho). Code to generate these fractals is given in [HouseholderFractal.plt](https://github.com/osveliz/numerical-veliz/tree/master/src/rootfinding/HouseholderFractal.plt) written in gnuplot. To run the program have gnuplot installed ([gnuplot.info](http://www.gnuplot.info/)) then type `gnuplot HouseholderFractal.plt` in the terminal in the directory where HouseholderFractal.plt is saved. Alternatively, open the gnuplot app then go to File > Open and select the HouseholderFractal.plt file, or from gnuplot `cd` to correct directory and then type `load 'HouseholderFractal.plt'`. The fractal will be generated and stored in HouseholderFractal.png and can take a while depending on the number of iterations, function complexity, and resolution. You can edit the .plt file using any text editor though I would recommend [VS Code](https://code.visualstudio.com/) with the gnuplot syntax highlighting extension.

The following fractals were created using the following functions and settings normally centered at 0 + 0i with r of 2 and a 16:9 ratio. 

## z<sup>3</sup> - 1
```gnuplot
p(z) = z ** 3 - 1
dp(z) = 3 * z ** 2
ddp(z) = 6*z
dddp(z) = 6
```
![z^3-1](https://github.com/osveliz/numerical-veliz/blob/master/photos/HouseholderFractal/z3-1.png "z^3-1")
```gnuplot
a = 0.5
```
![z^3-1](https://github.com/osveliz/numerical-veliz/blob/master/photos/HouseholderFractal/z3-1half.png "z^3-1 a=0.5")
```gnuplot
a = complex(0.5,0.5)
```
![z^3-1](https://github.com/osveliz/numerical-veliz/blob/master/photos/HouseholderFractal/z3-1halfhalfi.png "z^3-1 a=0.5+0.5i")

## z<sup>8</sup>+15z<sup>4</sup>-16
```gnuplot
p(z) = z**8 + 15*z**4 - 16
dp(z) = 8*z**7 + 60*z**3
ddp(z) = 56*z**6 + 180*z**2
dddp(z) = 336*z**5 + 360*z
```
![z^8-15z^4+16](https://github.com/osveliz/numerical-veliz/blob/master/photos/HouseholderFractal/z8+15z4-16.png "z^8+15z^4-16")
```gnuplot
a = 0.5
```
![z^8-15z^4+16](https://github.com/osveliz/numerical-veliz/blob/master/photos/HouseholderFractal/z8+15z4-16half.png "z^8+15z^4-16 a=0.5")
```gnuplot
a = complex(0.5,0.5)
```
![z^8-15z^4+16](https://github.com/osveliz/numerical-veliz/blob/master/photos/HouseholderFractal/z8+15z4-16halfhalfi.png "z^8+15z^4-16 a=0.5+0.5i")
```gnuplot
r = .1
```
![z^8-15z^4+16](https://github.com/osveliz/numerical-veliz/blob/master/photos/HouseholderFractal/z8+15z4-16zoom1.png "z^8+15z^4-16 zoom1")
```gnuplot
r = .01
```
![z^8-15z^4+16](https://github.com/osveliz/numerical-veliz/blob/master/photos/HouseholderFractal/z8+15z4-16zoom01.png "z^8+15z^4-16 zoom2")
```gnuplot
r = .001
```
![z^8-15z^4+16](https://github.com/osveliz/numerical-veliz/blob/master/photos/HouseholderFractal/z8+15z4-16zoom001.png "z^8+15z^4-16 zoom3")
```gnuplot
r = .0001
```
![z^8-15z^4+16](https://github.com/osveliz/numerical-veliz/blob/master/photos/HouseholderFractal/z8+15z4-16zoom0001.png "z^8+15z^4-16 zoom4")
```gnuplot
r = .0001
```
![z^8-15z^4+16](https://github.com/osveliz/numerical-veliz/blob/master/photos/HouseholderFractal/z8+15z4-16zoom0001.png "z^8+15z^4-16 zoom5")

## arctan(z)
```gnuplot
p(z) = atan(z)
dp(z) = 1 / (z**2 +1)
ddp(z) = (-2*z) / ((z**2+1)**2)
dddp(z) = (8*z**2)/((z**2+1)**3) - 2/((z**2+1)**2)
```
![arctan](https://github.com/osveliz/numerical-veliz/blob/master/photos/HouseholderFractal/arctan.png "arctan(z)")
```gnuplot
a = 0.5
```
![arctan](https://github.com/osveliz/numerical-veliz/blob/master/photos/HouseholderFractal/arctanhalf.png "arctan(z) a=0.5")
```gnuplot
a = complex(0.5,0.5)
```
![arctan](https://github.com/osveliz/numerical-veliz/blob/master/photos/HouseholderFractal/arctanhalfhalfi.png "arctan(z) a=0.5+0.5i")
## sin(z)
```gnuplot
p(z) = sin(z)
dp(z) = cos(z)
ddp(z) = -sin(z)
dddp(z) = -cos(z)
```
![sin](https://github.com/osveliz/numerical-veliz/blob/master/photos/HouseholderFractal/sinz.png "sin(z)")
```gnuplot
a = 0.5
```
![sin](https://github.com/osveliz/numerical-veliz/blob/master/photos/HouseholderFractal/sinzhalf.png "sin(z) a=0.5")
```gnuplot
a = complex(0.5,0.5)
```
![sin](https://github.com/osveliz/numerical-veliz/blob/master/photos/HouseholderFractal/sinzhalfhalfi.png "sin(z) a=0.5+0.5i")
# Colored Roots
See [Newton Fractal](https://github.com/osveliz/numerical-veliz/wiki/Newton-Fractal) documentation for details on how to isolate the portion that converges on a single root. Then use your favorite photo editor to remove the backgrounds, recolor, and then combine.
![z3-1](https://github.com/osveliz/numerical-veliz/blob/master/photos/HouseholderFractal/z3-1color.png "z^3-1 in color")
![z8+15z4-16](https://github.com/osveliz/numerical-veliz/blob/master/photos/HouseholderFractal/z8+15z4-16color.png "z^8+15z^4-16 in color")