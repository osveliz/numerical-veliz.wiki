[![Bairstow's Method video](https://img.youtube.com/vi/iUGEk6kngFw/0.jpg)](https://youtu.be/iUGEk6kngFw)

The video covering Bairstows's Method can be found at [https://youtu.be/iUGEk6kngFw](https://youtu.be/iUGEk6kngFw). Example code is given in [Bairstow.py](https://github.com/osveliz/numerical-veliz/blob/master/src/rootfinding/Bairstow.py) file, written in Python. You can run the program online from [http://tpcg.io/844BYG](http://tpcg.io/844BYG) (although fractal code may timeout and may not be accessible from the server). To run the program locally have Python installed ([https://www.python.org/](https://www.python.org/)) then type `python Bairstow.py` in the terminal in the directory where it is saved.

## Special Installation Instructions

You may also need to install Python and Numpy and matplotlib which can be done by running the command `pip install numpy matplotlib` once Python is installed.

## Example Polynomials

Polynomials for are saved as lists for examle the list `[1,-1,-1]` represents the polynomial x² - x - 1 and can be solved using the function `allRoots` like `allRoots([1, 0, 0, 0, 15, 0, 0, 0, -16])`. Fractals can be created using the function `fractal` in the same way, `fractal([1, 0, 0, 0, 15, 0, 0, 0, -16])` and are saved inside the file `BairstowFractal.png`.

## Fractal Examples

### x^8+15x^4-16

![x^8+15x^4-16](https://github.com/osveliz/numerical-veliz/blob/master/photos/BairstowFractal/x8p15x4m16.png "x^8+15x^4-16")

### x^3-1

![x^3-1](https://github.com/osveliz/numerical-veliz/blob/master/photos/BairstowFractal/x3m1.png "x^3-1")

### x^4 + 1

![x^4+1](https://github.com/osveliz/numerical-veliz/blob/master/photos/BairstowFractal/x4p1.png "x^4+1")

## Reference links:

* "Applied Aerodynamics" by Bairstow [https://books.google.com/books?id=GIUQAQAAMAAJ](https://books.google.com/books?id=GIUQAQAAMAAJ)
* "Elements of Numerical Analysis" by Henrici [https://archive.org/details/elements-of-numerical-analysis-by-peter-henrici](https://archive.org/details/elements-of-numerical-analysis-by-peter-henrici)
* "A Modified Bairstow Method for Multiple Zeros of a Polynomial" by F. M. Carrano [https://doi.org/10.1090/S0025-5718-1973-0334492-5](https://doi.org/10.1090/S0025-5718-1973-0334492-5)