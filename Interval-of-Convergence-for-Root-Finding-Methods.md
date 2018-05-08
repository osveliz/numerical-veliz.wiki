The video for finding and widening the Interval of Convergence for Newton-type methods can be found here [https://youtu.be/zyXRo8Qjj0A](https://youtu.be/zyXRo8Qjj0A)

Example code is given in the [IntervalConvergence.r](https://github.com/osveliz/numerical-veliz/blob/master/IntervalConvergence.r) file, written in R, plots iterations of Newton's method as well as computes and plots the interval of convergence for the function f(x) = arctan(x). If you would like to alter the output image type to svg change:
***

`pdf(paste("newton", xn, "gamma", gam, "max", max, ".pdf", sep = ""))`

***

to

***

`svg(paste("newton", xn, "gamma", gam, "max", max, ".svg", sep = ""))`

***
To run the program have R installed ([R Project](https://www.r-project.org/)) then type `Rscript IntervalConverge.r`in the terminal in the directory where IntervalConverge.r is saved. The plots will be saved into external files in the same directory. If you'd rather not use the terminal use an IDE like [Geany](https://www.geany.org/) to open and run the program (you might need to change the build tools execute command to `Rscript %f"`).