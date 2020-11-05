For Brent's Minimization Method visit [here](Brent's-Minimization-Method).

[![Brent's Method video](https://img.youtube.com/vi/-bLSRiokgFk/0.jpg "Brent's Method")](https://youtu.be/-bLSRiokgFk)

The video covering the Brent-Dekker Method can be found here [https://youtu.be/-bLSRiokgFk](https://youtu.be/-bLSRiokgFk).
Example code is given in the [BrentDekker.hs](https://github.com/osveliz/numerical-veliz/tree/master/src/rootfinding/BrentDekker.hs) file, written in [Haskell](https://www.haskell.org/), it compares Bisection, Secant Method, Dekker's Method, Inverse Quadratic Interpolation, and Brent's Method. You can run the program via [CodingGround]( http://tpcg.io/BBMjdfEN). To run the program locally have Haskell installed ([Haskell.org](https://www.haskell.org/)) then type `ghci BrentDekker.hs`in the terminal in the directory where BrentDekker.hs is saved then type `main` to run. If you'd rather not use the terminal use an IDE instead like [Haskell Platform](https://www.haskell.org/platform/windows.html) or [Geany](https://www.geany.org/) to open, compile, and run the program.

Reference links:
* Cleve’s Corner MATLAB fzero [https://blogs.mathworks.com/cleve/2015/10/12/zeroin-part-1-dekkers-algorithm/](https://blogs.mathworks.com/cleve/2015/10/12/zeroin-part-1-dekkers-algorithm/)
* Dekker’s paper [https://dl.acm.org/citation.cfm?id=355659](https://dl.acm.org/citation.cfm?id=355659)
* Brent’s paper [https://academic.oup.com/comjnl/article/14/4/422/325237](https://academic.oup.com/comjnl/article/14/4/422/325237)
* Knuth’s paper [https://dl.acm.org/citation.cfm?doid=361532.361538](https://dl.acm.org/citation.cfm?doid=361532.361538)
* Cleve’s Corner George Forsythe [https://blogs.mathworks.com/cleve/2013/01/07/george-forsythe/](https://blogs.mathworks.com/cleve/2013/01/07/george-forsythe/)
* Code written by Richard Brent [zeroin.f](http://www.netlib.org/go/)