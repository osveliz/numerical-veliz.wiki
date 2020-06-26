[![Newton Fractal video](https://img.youtube.com/vi/MWD2A0Vg2V0/0.jpg "Newton Fractals")](https://youtu.be/MWD2A0Vg2V0)

The video covering Newton Fractals can be found here [https://youtu.be/MWD2A0Vg2V0](https://youtu.be/MWD2A0Vg2V0). Code to generate these fractals is given in [NewtonFractal.plt](https://github.com/osveliz/numerical-veliz/tree/master/src/rootfinding/NewtonFractal.plt) written in gnuplot. To run the program have gnuplot installed ([gnuplot.info](http://www.gnuplot.info/)) then type `gnuplot NewtonFractal.plt` in the terminal in the directory where NewtonFractal.plt is saved. Alternatively, open the gnuplot app then go to File > Open and select the NewtonFractal.plt file, or from gnuplot `cd` to correct directory and then type `load 'NewtonFractal.plt'`. The fractal will be generated and stored in NewtonFractal.png and can take a while depending on the number of iterations, function complexity, and resolution. You can edit the .plt file using any text editor though I would recommend [VS Code](https://code.visualstudio.com/) with the gnuplot syntax highlighting extension.

The following fractals were created using the following functions and settings normally centered at 0 + 0i with r of 2 and a 16:9 ratio. 

## z<sup>3</sup> - 1
```
a = {1,0} #1+0*i
p(z) = z**3 - 1
dp(z) = 3*z**2
```
![z^3-1](https://github.com/osveliz/numerical-veliz/blob/master/photos/NewtonFractal/zcube1.png "z^3-1")

```
a = {.25,.25} #1/4+i/4
```
![z^3-1,a=.25+.25i](https://github.com/osveliz/numerical-veliz/blob/master/photos/NewtonFractal/zcube6.png "z^3-1 a=1/4+i/4")

## z<sup>8</sup>+15z<sup>4</sup>-16
```
a = {1,0} #1+0*i
p(z) = z**8 + 15*z**4 - 16
dp(z) = 8*z**7 + 60*z**3
```
![z^8-15z^4+16](https://github.com/osveliz/numerical-veliz/blob/master/photos/NewtonFractal/z8-1.png "z^8+15z^4-16")
```
a = {.5,.5}
```
![z^8-15z^4+16halfhalfi](https://github.com/osveliz/numerical-veliz/blob/master/photos/NewtonFractal/z8+15z4-16halfhalfi.png "z^8+15z^4-16 a=0.5+0.5i")

## sin(z)
```
a = {1,0} #1+0*i
p(z) = sin(z)
dp(z) = cos(z)
```
![sin(z)](https://github.com/osveliz/numerical-veliz/blob/master/photos/NewtonFractal/sin1.png "sin(z)")

```
centerx = pi / 2
centeri = 0
r = .05
```
![sin(z)-zoom](https://github.com/osveliz/numerical-veliz/blob/master/photos/NewtonFractal/sin3.png "sin(z) zoomed in")

Complex numbers like 0 + i are defined in gnuplot like `{0,1}` and can be used in normal operations such as multiplication and addition as well as in functions like sin and abs. Examples of and documentation on color palettes can be found at [pm3dcolors](http://gnuplot.sourceforge.net/demo/pm3dcolors.html). The complete gnuplot documentation can be found at [gnuplot.info/documentation.html](http://www.gnuplot.info/documentation.html) or by typing `help` from inside gnuplot.

Reference links:
* Numerical Recipes [http://numerical.recipes/](http://numerical.recipes/)
* Wikipedia: Newton Fractal [https://en.wikipedia.org/wiki/Newton_fractal](https://en.wikipedia.org/wiki/Newton_fractal)

# Coloring by Roots
Of the two contrasting images below the first is created using the provided code but you can create the second image with additional work.

## z<sup>3</sup> - 1
![z^3-1](https://github.com/osveliz/numerical-veliz/blob/master/photos/NewtonFractal/zcube1.png "z^3-1")
![Colored Roots](https://github.com/osveliz/numerical-veliz/blob/master/photos/NewtonFractal/z3/RGB.png "z^3-1 in color")

## z<sup>8</sup>+15z<sup>4</sup>-16
![z^8-15z^4+16](https://github.com/osveliz/numerical-veliz/blob/master/photos/NewtonFractal/z8-1.png "z^8+15z^4-16")
![Colored Roots](https://github.com/osveliz/numerical-veliz/blob/master/photos/NewtonFractal/z8/z8.png "z^8+15z^4-16 in color")

## Instructions
Change the palette to gray using `set palette gray`. Then alter the ending condition of `abs(p(z)) < 0.0000001` to `abs(z - solution) < 0.0000001` where `solution` is a root of the polynomial such as `solution = {-0.5,0} - sqrt(3)/2*{0,1}` which would create the following images:
![-halfsqrtthreeover2](https://github.com/osveliz/numerical-veliz/blob/master/photos/NewtonFractal/z3/-p5s3o2.png "1st root")
![equalone](https://github.com/osveliz/numerical-veliz/blob/master/photos/NewtonFractal/z3/1.png "2nd root")
![-half-sqrtthreeover2](https://github.com/osveliz/numerical-veliz/blob/master/photos/NewtonFractal/z3/-p5-s3o2.png "3rd root")
Then remove the background, recolor, and combine using your favorite photo editor such as [Paint.NET](https://www.getpaint.net/).

## Correction to Video
[![Video Mistakes and How to Fix Them](https://img.youtube.com/vi/4jw0cjddmB8/0.jpg "Video Correction")](https://youtu.be/4jw0cjddmB8)

The derivative of the arctangent in the Newton Fractal video is incorrect however this error is only in the slides not in the numerical examples and fractal images.