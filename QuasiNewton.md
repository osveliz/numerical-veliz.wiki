There are many different Quasi-Newton Methods. Code for all of these methods covered in this repository is written in [Julia](https://julialang.org/) and can be found at [QuasiNewton.jl](https://github.com/osveliz/numerical-veliz/blob/master/src/systems/QuasiNewton.jl). This program can be run online via [repl.it](https://repl.it/@osveliz/QuasiNewton). To run locally, have Julia installed and run the command `julia QuasiNewton.jl` in the directory where the program is saved.

### Table of Contents
* [Secant Method](#secant-method-for-systems-of-nonlinear-equations)
* [Steffensen's Method](#steffensen-s-method-for-systems-of-nonlinear-equations)
* [Finite Difference Method](#finite-difference-method-for-systems-of-nonlinear-equations)
---
# Secant Method for Systems of Nonlinear Equations

[![Generalized Secant Method video](https://img.youtube.com/vi/p2OPlnHJPNI/0.jpg "Secant Method for Systems of Nonlinear Equations")](https://youtu.be/p2OPlnHJPNI)

The video covering this method can be found [here](https://youtu.be/p2OPlnHJPNI).

Reference links:
* Wolfe's paper [https://doi.org/10.1145/368518.368542](https://doi.org/10.1145/368518.368542)
* Bittner's paper - [Technische Universität Dresden](https://katalog.slub-dresden.de/en/id/0-129089192/)
* Tornheim's paper [https://doi.org/10.1145/321217.321224](https://doi.org/10.1145/321217.321224)
* Barnes's paper [https://doi.org/10.1093/comjnl/8.1.66](https://doi.org/10.1093/comjnl/8.1.66)
* Brent's papers [https://doi.org/10.1137/0710031](https://doi.org/10.1137/0710031) and [https://doi.org/10.1007/978-1-4684-2001-2_7](https://doi.org/10.1007/978-1-4684-2001-2_7)

# Steffensen's Method for Systems of Nonlinear Equations

[![Generalized Steffensen's Method video](https://img.youtube.com/vi/ndf2vjXjXzQ/0.jpg "Steffensen's Method for Systems of Nonlinear Equations")](https://youtu.be/ndf2vjXjXzQ)

The video covering this method can be found [here](https://youtu.be/ndf2vjXjXzQ).

Reference links:
* "Iterative Methods for the Solution of Equations" by J. F. Traub [archive.org](https://archive.org/details/iterativemethods0000trau)
* Soleymani et. al. [https://doi.org/10.1155/2014/705375](https://doi.org/10.1155/2014/705375)

# Finite Difference Method for Systems of Nonlinear Equations

[![Generalized Finite Difference Method video](https://img.youtube.com/vi/G25sGOWkOuQ/0.jpg "Finite Difference Method for Systems of Nonlinear Equations")](https://youtu.be/G25sGOWkOuQ)

The video covering this method can be found [here](https://youtu.be/G25sGOWkOuQ).

---
### Other Methods for Nonlinear Systems
* [Newton's Method](Newton's-method#solving-systems-of-equations)
* [Fixed Point Iteration](Fixed-Point-Iteration#solving-systems-of-equations)
* [Generalized Aitken-Steffensen](Fixed-Point-Iteration#solving-systems-of-equations)