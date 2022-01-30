There are many different Quasi-Newton Methods. Code for all of these methods covered in this repository is written in [Julia](https://julialang.org/) and can be found at [QuasiNewton.jl](https://github.com/osveliz/numerical-veliz/blob/master/src/systems/QuasiNewton.jl). This program can be run online via [repl.it](https://repl.it/@osveliz/QuasiNewton). To run locally, have Julia installed and run the command `julia QuasiNewton.jl` in the directory where the program is saved.

### Table of Contents
* [Secant Method](#secant-method-for-systems-of-nonlinear-equations)
* [Steffensen's Method](#steffensens-method-for-systems-of-nonlinear-equations)
* [Finite Difference Method](#finite-difference-method-for-systems-of-nonlinear-equations)
* [Broyden's Method](#broydens-method)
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

# Generalized Regula Falsi and Robinson's Method for Systems of Nonlinear Equations

[![Alternative Secant Method video](https://img.youtube.com/vi/c2kSfJ8of7E/0.jpg "Robinson's Method for Systems of Nonlinear Equations")](https://youtu.be/c2kSfJ8of7E)

The video covering these methods can be found [here](https://youtu.be/c2kSfJ8of7E).

Reference links:
* Brent's paper [https://doi.org/10.1137/0710031](https://doi.org/10.1137/0710031)
* Ortega and Rheinboldt [books.google.com](https://books.google.com/books/about/Iterative_Solution_of_Nonlinear_Equation.html?id=UEFRfUZBpUEC)
* Korganoff's book "Méthodes de calcul numérique: Algèbre non linéaire, Vol 1" [wordlcat](https://www.worldcat.org/title/methodes-de-calcul-numerique/oclc/848108709]
* Robinson's paper [https://epubs.siam.org/doi/abs/10.1137/0703057](https://epubs.siam.org/doi/abs/10.1137/0703057)

# Steffensen's Method for Systems of Nonlinear Equations

[![Generalized Steffensen's Method video](https://img.youtube.com/vi/ndf2vjXjXzQ/0.jpg "Steffensen's Method for Systems of Nonlinear Equations")](https://youtu.be/ndf2vjXjXzQ)

The video covering this method can be found [here](https://youtu.be/ndf2vjXjXzQ).

Reference links:
* "Iterative Methods for the Solution of Equations" by J. F. Traub [archive.org](https://archive.org/details/iterativemethods0000trau)
* Soleymani et. al. [https://doi.org/10.1155/2014/705375](https://doi.org/10.1155/2014/705375)

# Finite Difference Method for Systems of Nonlinear Equations

[![Generalized Finite Difference Method video](https://img.youtube.com/vi/G25sGOWkOuQ/0.jpg "Finite Difference Method for Systems of Nonlinear Equations")](https://youtu.be/G25sGOWkOuQ)

The video covering this method can be found [here](https://youtu.be/G25sGOWkOuQ).

# Broyden's Method

[![Broyden's Method video](https://img.youtube.com/vi/UlLGzW-KjHs/0.jpg "Broyden's Method")](https://youtu.be/UlLGzW-KjHs)

The video covering this method can be found [here](https://youtu.be/UlLGzW-KjHs).

Reference links:
* "A class of methods for solving nonlinear simultaneous equations" by Charles G. Broyden [https://doi.org/10.2307/2003941](https://doi.org/10.2307/2003941)
* "A faster Broyden method" by Kvaalen [https://doi.org/10.1007/BF01931297](https://doi.org/10.1007/BF01931297)
* "On Some Methods Based on Broyden's Secant Approximation to the Hessian" by Dennis [https://hdl.handle.net/1813/5946](https://hdl.handle.net/1813/5946)
* "On the discovery of the 'good Broyden' method" by C. G. Broyden [https://doi.org/10.1007/s101070050111](https://doi.org/10.1007/s101070050111)
* "The convergence of an algorithm for solving sparse nonlinear systems" by C. G. Broyden [https://www.ams.org/](https://www.ams.org/mcom/1971-25-114/S0025-5718-1971-0297122-5/S0025-5718-1971-0297122-5.pdf)
* "On the Local and Superlinear Convergence of Quasi-Newton Methods" by Broyden, Dennis, and Moré [https://doi.org/10.1093/imamat/12.3.223](https://doi.org/10.1093/imamat/12.3.223)
* "Some Convergence Properties of Broyden's Method" by Gay [https://doi.org/10.1137/0716047](https://doi.org/10.1137/0716047)
* "Adjustment of an Inverse Matrix Corresponding to a Change in One Element of a Given Matrix" by Sherman and Morrison [https://www.jstor.org/stable/2236561](https://www.jstor.org/stable/2236561)

---
### Other Methods for Nonlinear Systems
* [Newton's Method](Newton's-method#solving-systems-of-equations)
* [Fixed Point Iteration](Fixed-Point-Iteration#solving-systems-of-equations)
* [Generalized Aitken-Steffensen](Fixed-Point-Iteration#solving-systems-of-equations)