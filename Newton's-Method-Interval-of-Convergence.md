[![Newton Convergence video](https://img.youtube.com/vi/zyXRo8Qjj0A/0.jpg)](https://youtu.be/zyXRo8Qjj0A)

The video for finding and widening the Interval of Convergence for Newton-type methods can be found here [https://youtu.be/zyXRo8Qjj0A](https://youtu.be/zyXRo8Qjj0A). Example code is given in the [IntervalConverge.r](https://github.com/osveliz/numerical-veliz/tree/master/src/rootfinding/IntervalConverge.r) file, written in [R](https://www.r-project.org/). It plots iterations of Newton's method and computes (and plots) the interval of convergence for the function f(x) = arctan(x). If you would like to alter the output image type to svg change `pdf(paste("newton", xn, "gamma", gam, "max", max, ".pdf", sep = ""))` to `svg(paste("newton", xn, "gamma", gam, "max", max, ".svg", sep = ""))`

You can run the program online via [CodingGround](http://tpcg.io/lO4XBT). To run the program locally have R installed ([R Project](https://www.r-project.org/)) then type `Rscript IntervalConverge.r`in the terminal in the directory where IntervalConverge.r is saved. The plots will be saved into external files in the same directory. If you'd rather not use the terminal use an IDE like [Geany](https://www.geany.org/) to open and run the program (you might need to change the build tools execute command to `Rscript %f"`). You can also use RGui to load the code. The easiest way is to save IntervalConverge.r in the working directory of RGui which you can see by typing `getwd()` or you can change with `setwd("path to folder")` or by going to 'File' > 'Change dir...' and using the dialog options to change it. Then type `load("IntervalConverge.r")` which will run the program and load the functions into the current session. You'll be able to then call `plotNewton()` and `computeInterval()` with whatever parameter values you want.

## Finding the Interval of Convergence

![interval](https://github.com/osveliz/numerical-veliz/blob/master/photos/NewtonInterval/basic_interval.svg)

## Converging Behavior

![converging](https://github.com/osveliz/numerical-veliz/blob/master/photos/NewtonInterval/newton_converge.svg)

## Diverging Behavior

![diverging](https://github.com/osveliz/numerical-veliz/blob/master/photos/NewtonInterval/newton_diverge.svg)

## Widening the Interval

![newton_gamma](https://github.com/osveliz/numerical-veliz/blob/master/photos/NewtonInterval/wide_newton.svg)