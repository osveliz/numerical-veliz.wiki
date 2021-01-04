[![Newton Convergence video](https://img.youtube.com/vi/zyXRo8Qjj0A/0.jpg "Newton's Method Interval Video")](https://youtu.be/zyXRo8Qjj0A)
[![Halley's Method video](https://img.youtube.com/vi/3WiVGSy_084/0.jpg "Halley's Method")](https://youtu.be/3WiVGSy_084)

The video for finding and Convergence for Newton-type methods can be found here [https://youtu.be/zyXRo8Qjj0A](https://youtu.be/zyXRo8Qjj0A). The video for Halley's Method can be found here [https://youtu.be/3WiVGSy_084](https://youtu.be/3WiVGSy_084). Example code is given in the [PlotNewtonHalley.r](https://github.com/osveliz/numerical-veliz/tree/master/src/rootfinding/PlotNewtonHalley.r) file, written in [R](https://www.r-project.org/). It computes and plots iterations of Newton's and Halley's Method and finds the convergence interval.

You can run the program online via [CodingGround]( http://tpcg.io/tUbDAdlj). To run the program locally have R installed ([R Project](https://www.r-project.org/)) then type `Rscript PlotNewtonHalley.r` in the terminal in the directory where PlotNewtonHalley.r is saved. The plots will be saved into external files in the same directory. If you'd rather not use the terminal use an IDE like [Geany](https://www.geany.org/) to open and run the program (you might need to change the build tools execute command to `Rscript %f"`). You can also use RGui to load the code. The easiest way is to save PlotNewtonHalley.r in the working directory of RGui which you can see by typing `getwd()` or you can change with `setwd("path to folder")` or by going to 'File' > 'Change dir...' and using the dialog options to change it. Then type `load("PlotNewtonHalley.r")` which will run the program and load the functions into the current session. You'll be able to then call `plotNewton()` and `computeInterval()` with whatever parameter values you want.

To plot a different function edit the following variables and functions:
### arctan
```r
name <- "arctan(x)"
f <- function(x) atan(x)
fp <- function(x) 1.0 / (x^2 + 1)
fp2 <- function(x) (-2*x) / ((x^2+1)^2)
```
### x<sup>2</sup>-x-1
```r
name <- "x^2-x-1"
f <- function(x) x^2-x-1
fp <- function(x) 2*x-1
fp2 <- function(x) 2
```
### x<sup>3</sup>-x<sup>2</sup>-x-1
```r
name <- "x^3-x^2-x-1"
f <- function(x) x^3-x^2-x-1
fp <- function(x) 3*x^2-2*x-1
fp2 <- function(x) 6*x-2
```
![converging](https://github.com/osveliz/numerical-veliz/blob/master/photos/NewtonInterval/newton_converge.svg "Converging")
![diverging](https://github.com/osveliz/numerical-veliz/blob/master/photos/NewtonInterval/newton_diverge.svg "Diverging")
![newton_gamma](https://github.com/osveliz/numerical-veliz/blob/master/photos/NewtonInterval/wide_newton.svg "Using Gamma")
![halley](https://github.com/osveliz/numerical-veliz/blob/master/photos/HalleyPlot/arctan.svg "Halley arctan(x)")
![halley](https://github.com/osveliz/numerical-veliz/blob/master/photos/HalleyPlot/x^2-x-1.svg "Halley x^2-x-1")
![halley](https://github.com/osveliz/numerical-veliz/blob/master/photos/HalleyPlot/x^3-x^2-x-1.svg "Halley x^3-x^2-x-1")
![interval](https://github.com/osveliz/numerical-veliz/blob/master/photos/NewtonInterval/basic_interval.svg "Newton Interval arctan(x)")
![halley](https://github.com/osveliz/numerical-veliz/blob/master/photos/HalleyPlot/arctan_interval.svg "Halley Interval arctan(x)")

## Correction to Video
[![Video Mistakes and How to Fix Them](https://img.youtube.com/vi/4jw0cjddmB8/0.jpg "Corrections")](https://youtu.be/4jw0cjddmB8)

There was an error in one example used in the Halley's Method video. This has been fixed.