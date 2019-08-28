[![Halley Fractal video](https://img.youtube.com/vi/3WiVGSy_084/0.jpg)](https://youtu.be/3WiVGSy_084)

See [Newton Fractal](https://github.com/osveliz/numerical-veliz/wiki/Newton-Fractal) documentation.

The video covering Halley Fractals can be found here [https://youtu.be/3WiVGSy_084](https://youtu.be/MWD2A0Vg2V0). Code to generate these fractals is given in [HalleyFractal.plt](https://github.com/osveliz/numerical-veliz/tree/master/src/rootfinding/HalleyFractal.plt) written in gnuplot. To run the program have gnuplot installed ([gnuplot.info](http://www.gnuplot.info/)) then type `gnuplot HalleyFractal.plt` in the terminal in the directory where HalleyFractal.plt is saved. Alternatively, open the gnuplot app then go to File > Open and select the HalleyFractal.plt file, or from gnuplot `cd` to correct directory and then type `load 'HalleyFractal.plt'`. The fractal will be generated and stored in HalleyFractal.png and can take a while depending on the number of iterations, function complexity, and resolution. You can edit the .plt file using any text editor though I would recommend [VS Code](https://code.visualstudio.com/) with the gnuplot syntax highlighting extension.

The following fractals were created using the following functions and settings normally centered at 0 + 0i with r of 2 and a 16:9 ratio. 

## z<sup>3</sup> - 1
```
p(z) = z ** 3 - 1
dp(z) = 3 * z ** 2
ddp(z) = 6*z
```
![z^3-1](https://github.com/osveliz/numerical-veliz/blob/master/photos/HalleyFractal/z3-1.png)
`a = 0.5`
![z^3-1](https://github.com/osveliz/numerical-veliz/blob/master/photos/HalleyFractal/z3-1half.png)
`a = {0.5,0.5}`
![z^3-1](https://github.com/osveliz/numerical-veliz/blob/master/photos/HalleyFractal/z3-1halfhalfi.png)

## z<sup>8</sup>+15z<sup>4</sup>-16
```
p(z) = z**8 + 15*z**4 - 16
dp(z) = 8*z**7 + 60*z**3
ddp(z) = 56*z**6 + 180*z**2
```
![z^8-15z^4+16](https://github.com/osveliz/numerical-veliz/blob/master/photos/HalleyFractal/z8+15z4-16.png)
`a = 0.5`
![z^8-15z^4+16](https://github.com/osveliz/numerical-veliz/blob/master/photos/HalleyFractal/z8+15z4-16half.png)
`a = {0.5,0.5}`
![z^8-15z^4+16](https://github.com/osveliz/numerical-veliz/blob/master/photos/HalleyFractal/z8+15z4-16halfhalfi.png)
```
centerx = .62
centeri = .619
r = .1
```
![z^8-15z^4+16](https://github.com/osveliz/numerical-veliz/blob/master/photos/HalleyFractal/z8+15z4-16halfhalfizoom.png)
## arctan(z)
```
p(z) = atan(z)
dp(z) = 1 / (z**2 +1)
ddp(z) = (-2*z) / ((z**2+1)**2)
```
![arctan](https://github.com/osveliz/numerical-veliz/blob/master/photos/HalleyFractal/arctan.png)
`a = 0.5`
![arctan](https://github.com/osveliz/numerical-veliz/blob/master/photos/HalleyFractal/arctan-half.png)
`a = {0.5,0.5}`
![arctan](https://github.com/osveliz/numerical-veliz/blob/master/photos/HalleyFractal/arctan-halfhalfi.png)
## sin(z)
```
p(z) = sin(z)
dp(z) = cos(z)
ddp(z) = -sin(z)
```
![sin](https://github.com/osveliz/numerical-veliz/blob/master/photos/HalleyFractal/sin.png)
`a = 0.5`
![sin](https://github.com/osveliz/numerical-veliz/blob/master/photos/HalleyFractal/sin-half.png)
`a = {0.5,0.5}`
![sin](https://github.com/osveliz/numerical-veliz/blob/master/photos/HalleyFractal/sin-halfhalfi.png)
# Colored Roots
See [Newton Fractal](https://github.com/osveliz/numerical-veliz/wiki/Newton-Fractal) documentation for details on how to isolate the portion that converges on a single root. Then use your favorite photo editor to remove the backgrounds, recolor, and then combine.
![z3-1](https://github.com/osveliz/numerical-veliz/blob/master/photos/HalleyFractal/z3-1(color).png)
![z8+15z4-16](https://github.com/osveliz/numerical-veliz/blob/master/photos/HalleyFractal/z8+15z4-16(color).png)