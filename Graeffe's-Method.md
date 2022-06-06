[![Graeffe's Method video](https://img.youtube.com/vi/92oh5gYUP7Y/0.jpg)](https://youtu.be/92oh5gYUP7Y)

The video covering Graeffe's Method (also called Graeffe-Dandelin-Lobachevskiĭ or Dandelin–Lobachesky–Graeffe method) can be found at [https://youtu.be/92oh5gYUP7Y](https://youtu.be/92oh5gYUP7Y). Example code is given in [Graeffe.m](https://github.com/osveliz/numerical-veliz/blob/master/src/rootfinding/Graeffe.m) file, written in GNU Octave. You can run the program online from [Octave-Online](https://octav.onl/knlvy869) (although it might time out). To run the program locally have Octave installed ([https://www.gnu.org/software/octave/](https://www.gnu.org/software/octave/)) then type `octave Graeffe.m` in the terminal in the directory where Graeffe.m is saved or run it from within the Octave application by typing the command `source("Graeffe.m")`.

To change the polynomial being solved update the instruction `f = x^3 - 13*x^2 + 32*x - 20` to any desired polynomial.

## Special Installation Instructions

You may also need to install Python and SymPy which can be done by running the command `pip install sympy` once Python is installed. Then from within Octave install the symbolic package using the command `pkg install -forge symbolic`. To check that it installed correctly run the command `pkg load symbolic`. You should only need to install SymPy and the symbolic package once.

## Example Polynomials

You can replace the given polynomial `f = x^3 - 13*x^2 + 32*x - 20` with your desired polynomial. Here are some additional examples:

Graeffe's example polynomial
```octave
f = x^4 - 14*x^3 + 59*x^2 - 94*x + 48
```

Dandelin's example polynomial
```octave
f = expand((x-100)*(x-1)*(x-1/100))
```

Lobachevskiĭ's example polynomial
```octave
f = x^5 - 3*x^4 - 7*x^3 - 5*x^2 + 1
```

Wilkinson Polynomial (x-1)(x-2)...(x-20), considering lowering stopping epsilon otherwise it will take some time
```octave
f = wilkinson()
```

## Reference links:

* Graeffe's Version [https://publikationsserver.tu-braunschweig.de/receive/dbbs_mods_00051359](https://publikationsserver.tu-braunschweig.de/receive/dbbs_mods_00051359)
* Dandelin's Version [https://eudml.org/doc/180464](https://eudml.org/doc/180464)
* Lobachevskiĭ's Version [https://catalog.lindahall.org/permalink/01LINDAHALL_INST/19lda7s/alma999251234705961](https://catalog.lindahall.org/permalink/01LINDAHALL_INST/19lda7s/alma999251234705961)
* Householder's Article [https://doi.org/10.2307/2310626](https://doi.org/10.2307/2310626)
* Brodetsky and Smeal 1924 [https://doi.org/10.1017/S0305004100002802](https://doi.org/10.1017/S0305004100002802)
* Whittaker and Robinson [https://books.google.com/books?id=0mUGAQAAIAAJ&ots=lFy0VTVeAd&dq=Whittaker%2C%20Edmund%20Taylor%2C%20and%20George%20Robinson.%C2%A0The%20calculus%20of%20observations%3A%20a%20treatise%20on%20numerical%20mathematics.%20Blackie%2C%201924.&lr&pg=PR3#v=onepage&q&f=false](https://books.google.com/books?id=0mUGAQAAIAAJ&ots=lFy0VTVeAd&dq=Whittaker%2C%20Edmund%20Taylor%2C%20and%20George%20Robinson.%C2%A0The%20calculus%20of%20observations%3A%20a%20treatise%20on%20numerical%20mathematics.%20Blackie%2C%201924.&lr&pg=PR3#v=onepage&q&f=false)
* Best's Paper [https://doi.org/10.2307/2306166](https://doi.org/10.2307/2306166)