[![Ternary Search video](https://img.youtube.com/vi/7h86n97naH4/0.jpg "Ternary Search")](https://youtu.be/7h86n97naH4)
[![Dichotomous Search video](https://img.youtube.com/vi/n_zefNBfhSM/0.jpg "Dichotomous Search")](https://youtu.be/n_zefNBfhSM)
[![Fibonacci Search video](https://img.youtube.com/vi/GAafWFRGP7k/0.jpg "Fibonacci Search")](https://youtu.be/GAafWFRGP7k)
[![Golden-section Search video](https://img.youtube.com/vi/wpGN2xus75w/0.jpg "Golden-section Search")](https://youtu.be/wpGN2xus75w)

The video for Ternary Search can be found [here](https://youtu.be/7h86n97naH4), Dichotomous Search [here](https://youtu.be/n_zefNBfhSM), and Fibonacci Search [here](https://youtu.be/GAafWFRGP7k). The [code](https://github.com/osveliz/numerical-veliz/blob/master/src/minimization/TernDichFibGold.pas) is written in [Free Pascal](https://www.freepascal.org/) and can be run online via [CodingGround](http://tpcg.io/gcAwOdJT). To install locally using the command `sudo apt install fp-compiler` or `sudo apt install fp-compiler-3.0.0`. To compile the program navigate to the directory where TernDichFibGold.pas is saved then use the command `fpc TernDichFibGold.pas`, then type `./TernDichFibGold` to run.

The function being solved is found inside the function `f`. The search interval is given in the input parameters to each search method function. For example, `ternary(1,2)` searches between 1 and 2. To change the function being minimized simply change `f` and to change the search space simply alter the input parameters.


Reference links:
* [Algorithms for Minimization without Derivatives](https://maths-people.anu.edu.au/~brent/pub/pub011.html) by Richard P. Brent
* [Optimum Seeking Methods](https://archive.org/details/optimumseekingme00wild) by Douglass Wilde
* [Sequential Minimax Search for a Maximum](www.jstor.org/stable/2032161) by J. Kiefer
* [Best Exploration for Maximum is Fibonaccian](https://apps.dtic.mil/dtic/tr/fulltext/u2/224385.pdf) by S. M. Johnson