[![Jarratt's Method video](https://img.youtube.com/vi/3WHcQofG7B8/0.jpg "Jarratt's Method")](https://youtu.be/3WHcQofG7B8)

For Jarratt's Method / SPI documentation visit [here](https://github.com/osveliz/numerical-veliz/wiki/Successive-Parabolic-Interpolation). See [Newton Fractal](https://github.com/osveliz/numerical-veliz/wiki/Newton-Fractal) for additional fractal information.

The video covering Jarrat SPI Fractals can be found here [https://youtu.be/KClFSnX-RGM](https://youtu.be/KClFSnX-RGM). Code to generate these fractals is given in [JarrattFractal.plt](https://github.com/osveliz/numerical-veliz/tree/master/src/minimization/JarrattFractal.plt) written in gnuplot. To run the program have gnuplot installed ([gnuplot.info](http://www.gnuplot.info/)) then type `gnuplot JarrattFractal.plt` in the terminal in the directory where JarrattFractal.plt is saved. Alternatively, open the gnuplot app then go to File > Open and select the JarrattFractal.plt file, or from gnuplot `cd` to correct directory and then type `load 'JarrattFractal.plt'`. The fractal will be generated and stored in JarrattFractal.png and can take a while depending on the number of iterations, function complexity, and resolution. You can edit the .plt file using any text editor though I would recommend [VS Code](https://code.visualstudio.com/) with the gnuplot syntax highlighting extension.

The following fractals were created using the following functions and settings normally centered at 0 + 0i with r of 2 and a 16:9 ratio. 

## z<sup>4</sup>/4 - z
```gnuplot
f(z) = z ** 4 / 4 - z
```
![z^4/4-z](https://github.com/osveliz/numerical-veliz/blob/master/photos/JarrattSPIFractal/z4o4-z.png "z^4/4-z")
```gnuplot
a = complex(0.5,0.5)
```
![z^4/4-z](https://github.com/osveliz/numerical-veliz/blob/master/photos/JarrattSPIFractal/z4o4-zhalf%2Bhalfi.png "z^4/4-z a=0.5+0.5i")
```gnuplot
r = .5
```
![z^4/4-z](https://github.com/osveliz/numerical-veliz/blob/master/photos/JarrattSPIFractal/z4o4-zhalf%2Bhalfizoom.png "z^4/4-z a=0.5+0.5i r=.5")

## z<sup>9</sup>/9+3z<sup>5</sup>-16z
```gnuplot
f(z) = z**9 / 9 + 3*z**5 - 16z
```
![z^8-15z^4+16](https://github.com/osveliz/numerical-veliz/blob/master/photos/JarrattSPIFractal/z9o9%2B3z5-16z.png "z^9/9+3z^5-16z")
```gnuplot
a = complex(0.5,0.5)
```
![z^8-15z^4+16](https://github.com/osveliz/numerical-veliz/blob/master/photos/JarrattSPIFractal/z9o9%2B3z5-16zhalfhalfi.png "z^9/9+3z^5-16z a=0.5+0.5i")
```gnuplot
r = .52
```
![z^8-15z^4+16](https://github.com/osveliz/numerical-veliz/blob/master/photos/JarrattSPIFractal/z9o9%2B3z5-16zhalfhalfizoom52.png "z^9/9+3z^5-16z a=0.5+0.5i r=0.52")

## arctan(z)
```gnuplot
f(z) = atan(z)
```
![arctan](https://github.com/osveliz/numerical-veliz/blob/master/photos/JarrattSPIFractal/arctan.png "arctan(z)")

## -cos(z)
```gnuplot
f(z) = -cos(z)
```
![-cos](https://github.com/osveliz/numerical-veliz/blob/master/photos/JarrattSPIFractal/-cos.png "-cos(z)")
```gnuplot
centerx = pi/2
r = 0.14
```
![-cos](https://github.com/osveliz/numerical-veliz/blob/master/photos/JarrattSPIFractal/-cos_zoom14.png "-cos(z) centerx=pi/2 r =0.14")

# Colored Roots
See [Newton Fractal](https://github.com/osveliz/numerical-veliz/wiki/Newton-Fractal) documentation for details on how to isolate the portion that converges on a single root. Then use your favorite photo editor to remove the backgrounds, recolor, and then combine.

![z4/4-z](https://github.com/osveliz/numerical-veliz/blob/master/photos/JarrattSPIFractal/z4o4-zcolor.png "z^4/4-z in color")
![z9/9+3z5-16z](https://github.com/osveliz/numerical-veliz/blob/master/photos/JarrattSPIFractal/z9o9%2B3z5-16z-full.png "z^9/9+3z^5-16z in color")