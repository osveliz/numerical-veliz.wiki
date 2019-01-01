The video covering Newton Fractals can be found here [https://youtu.be/MWD2A0Vg2V0](https://youtu.be/MWD2A0Vg2V0)

Code to generate these fractals is given in [NewtonFractal.plt](https://github.com/osveliz/numerical-veliz/blob/master/NewtonFractal.plt) written in gnuplot. To run the program have gunuplot installed [gnuplot.info](http://www.gnuplot.info/) then type `gunuplot NewtonFractal.plt` in the terminal in the directory where NewtonFractal.plt is saved. Alternatively open the gnuplot app then go to File > Open and select the NewtonFractal.plt file or cd to correct directory and then type `load 'NewtonFractal.plt'`. The fractal will be generated and stored in NewtonFractal.png and can take a while depending on the number of iterations, function complexity, and resolution.

# sin(z)
```
p(z) = sin(z)
dp(z) = cos(z)
```
![sin(z)](https://github.com/osveliz/numerical-veliz/blob/master/photos/NewtonFractal/sin3.png)
# z<sup>8</sup>-15z<sup>4</sup>+16
```
p(z) = z**8 - 15*z**4 + 16
dp(z) = 8*z**7 - 60*z**3
```
![z^8-15z^4+16](https://github.com/osveliz/numerical-veliz/blob/master/photos/NewtonFractal/z8-1.png)
# z<sup>3</sup> - 1 (a = ¼ + ¼*i)
```
a = {.25,.25}
p(z) = z**3 - 1
dp(z) = 3*z**2
```
![z^3-1,a=.25+.25i](https://github.com/osveliz/numerical-veliz/blob/master/photos/NewtonFractal/zcube6.png)

Reference links:
* Numerical Recipes [http://numerical.recipes/](http://numerical.recipes/)
* Wikipedia: Newton Fractal https://en.wikipedia.org/wiki/Newton_fractal](https://en.wikipedia.org/wiki/Newton_fractal)