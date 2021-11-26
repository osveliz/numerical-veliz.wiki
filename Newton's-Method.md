A playlist of all videos related to Newton's Method can be found [here](https://www.youtube.com/watch?v=E24zUEKqgwQ&list=PLb0Tx2oJWuYIntLguKpVZh7cAsN99Kha3).

# Roots of a Function
[![Newton's Method video](https://img.youtube.com/vi/E24zUEKqgwQ/0.jpg "Newton's Method")](https://youtu.be/E24zUEKqgwQ)
[![Video Mistakes](https://img.youtube.com/vi/4jw0cjddmB8/0.jpg "Video Mistakes")](https://youtu.be/4jw0cjddmB8)
[![Interval of Convergence](https://img.youtube.com/vi/zyXRo8Qjj0A/0.jpg "Interval of Convergence")](https://youtu.be/zyXRo8Qjj0A)
[![Newton-Bisection Hybrid](https://img.youtube.com/vi/FD3BPTMGJds/0.jpg "Newton-Bisection Hybrid Method")](https://youtu.be/FD3BPTMGJds)
[![Newton Fractal](https://img.youtube.com/vi/MWD2A0Vg2V0/0.jpg "Newton Fractals")](https://youtu.be/MWD2A0Vg2V0)

There are multiple videos related to Newton's Method for finding the root of a single equation. The [Original](https://youtu.be/E24zUEKqgwQ) and the [Video Mistakes](https://youtu.be/4jw0cjddmB8). The topic is also expanded upon in [Newton's Method Convergence Interval](https://youtu.be/zyXRo8Qjj0A) (code: [here](https://github.com/osveliz/numerical-veliz/blob/master/src/rootfinding/PlotNewtonHalley.r) documentation: [here](Plotting-Newton's-Method-and-Halley's-Method)) and [Newton-Bisection Hybrid](https://youtu.be/FD3BPTMGJds) (code: [here](https://github.com/osveliz/numerical-veliz/blob/master/src/rootfinding/NewtSafe.adb) documentation: [here](NewtSafe)) as well as [Newton Fractals](https://youtu.be/MWD2A0Vg2V0) (code: [here](https://github.com/osveliz/numerical-veliz/blob/master/src/rootfinding/NewtonFractal.plt) documentation: [here](Newton-Fractal)).


# Solving Systems of Equations
[![Generalized Newton's Method video](https://img.youtube.com/vi/p0SBubUfwiI/0.jpg "Generalized Newton's Method")](https://youtu.be/p0SBubUfwiI)

Solving nonlinear systems with Generalized Newton's Method is discussed in [this video](https://youtu.be/p0SBubUfwiI) with code located in [Generalized Newton's Method](https://github.com/osveliz/numerical-veliz/blob/master/src/systems/GeneralNewton.m). It is written in [GNU Octave](https://www.gnu.org/software/octave/index) but should work in [MATLAB](https://www.mathworks.com/products/matlab.html). To run locally use the command `octave GeneralNewton.m`. The code can be run online through [octave-online](https://octave-online.net/bucket~4Zb53ftB5TeXSaLNXai7zG). If locally using GNU Octave, be sure that the symbolic package has been installed. In case it isn't use the command `pkg install -forge symbolic` which only has to be run once. Documentation for the symbolic package can be found [here](https://wiki.octave.org/Symbolic_package). Multivariable Fractal information can be found [here](Newton-Fractal).

### References
* "Historical Development of the Newton–Raphson Method" by Ypma [https://doi.org/10.1137/1037125](https://doi.org/10.1137/1037125)
* "Thomas Simpson and ‘Newton's method of approximation’: an enduring myth" by Kollerstrom [https://doi.org/10.1017/S0007087400029150](https://doi.org/10.1017/S0007087400029150)
* "Essays on Several Curious and Useful Subjects, in Speculative and Mix'd Mathematicks" by Simpson [https://books.google.com/books?id=3HpYAAAAcAAJ&dq](https://books.google.com/books?id=3HpYAAAAcAAJ&dq)
* "A New Treatise of Fluxions" by Simpson [https://books.google.com/books?id=GGZbUevBqskC](https://books.google.com/books?id=GGZbUevBqskC)

# Global Newton's Method
[![Global Newton's Method video](https://img.youtube.com/vi/BGZfHxzZ-7c/0.jpg "Newton's Method")](https://youtu.be/BGZfHxzZ-7c)

Globally convergent newton's method for a single equation, as well as nonlinear systems, to always find a solution (although the solution might be a minimum). Video can be found [here](https://youtu.be/BGZfHxzZ-7c) with single equation fractal code [here](https://github.com/osveliz/numerical-veliz/blob/master/src/rootfinding/GlobalNewtonFractal.plt) and nonlinear system fractal code [here](https://github.com/osveliz/numerical-veliz/blob/master/src/systems/GlobalNewtonFractal.jl). Visit [Newton Fractal page](Newton-Fractal) for additional documentation.


### References
* "Fractal Basins of Attraction Associated with a Damped Newton's Method" by Bogdan et al [https://www.jstor.org/stable/2653002](https://www.jstor.org/stable/2653002)
* "Numerical methods for unconstrained optimization and nonlinear equations" by Dennis Jr and Schnabel [https://books.google.com/books?hl=en&lr=&id=ksvJTtJCx9cC&oi=fnd&pg=PR1&ots=BKlQGS9IGt&sig=BPKkOIGmU2it_rNqEDYY2Vtvh6k#v=onepage&q&f=false](https://books.google.com/books?hl=en&lr=&id=ksvJTtJCx9cC&oi=fnd&pg=PR1&ots=BKlQGS9IGt&sig=BPKkOIGmU2it_rNqEDYY2Vtvh6k#v=onepage&q&f=false)
* "Applied numerical linear algebra" by Hager [https://openlibrary.org/books/OL2378827M/Applied_numerical_linear_algebra](https://openlibrary.org/books/OL2378827M/Applied_numerical_linear_algebra)
* "Minimization of functions having Lipschitz continuous first partial derivatives" by Armijo [https://msp.org/pjm/1966/16-1/p01.xhtml](https://msp.org/pjm/1966/16-1/p01.xhtml)
* "Iterative methods for the solution of equations" by J. F. Traub [https://openlibrary.org/works/OL1923690W/Iterative_methods_for_the_solution_of_equations?edition=ia%3Aiterativemethods0000trau](https://openlibrary.org/works/OL1923690W/Iterative_methods_for_the_solution_of_equations?edition=ia%3Aiterativemethods0000trau)