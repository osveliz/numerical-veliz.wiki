[![Taylor Series video](https://img.youtube.com/vi/KJYauVgXA4E/0.jpg "Origins of Taylor Series")](https://youtu.be/KJYauVgXA4E)

The video covering Taylor Series can be found at [https://youtu.be/KJYauVgXA4E](https://youtu.be/KJYauVgXA4E). Example code is given in [Taylor.m](https://github.com/osveliz/numerical-veliz/tree/master/src/series/Taylor.m) file, written in GNU Octave. The code can be run online via [Octave-Online](https://octave-online.net/bucket~L56Ryun6AqthnEMCf22R32) or [CodingGround](http://tpcg.io/82N8hxAm) (the latter does not always work). To run the program locally have Octave installed ([https://www.gnu.org/software/octave/](https://www.gnu.org/software/octave/)) then type `octave --no-gui Taylor.m` in the terminal in the directory where Taylor.m is saved or run it from within the Octave application by typing the command `source("Taylor.m")` or just `Taylor`. If running locally you will also need to install the symbolic package (refer to [Householder](https://github.com/osveliz/numerical-veliz/wiki/Householder's-Method)'s documentation page for instructions).

You can alter the values of `a` and `n` by changing the second and parameter in the `plotTaylor` function call. To change the function being approximated update the instruction `func = "atan(x)"` to any desired function (represented as a string). Other examples used in the video include `"tan(x)"`, `"sec(x)"`, `"log(sec(x))"`, `"log(tan(x/2+pi/4))"`, `"asec(sqrt(2)*exp(x))"`, and `"2*atan(tanh(x/2)"`. If the plot area is giving you difficulty then it is recommended that you change the numbers in `limits` which represent `[-x,+x,-y,+y]`. 

Reference links:
* [Methodus incrementorum directa & inversa](https://archive.org/details/UFIE003454_TO0324_PNI-2529_000000/page/6/mode/2up)
* [Methodus (English translation by Ian Bruce)](http://www.17centurymaths.com/contents/taylorscontents.html)
* [An account of a book entituled Methodus Incrementorum](https://royalsocietypublishing.org/doi/10.1098/rstl.1714.0039) or [https://books.google.com](https://books.google.com/books?id=W_RbAAAAcAAJ&lpg=PA189&ots=HTEgOwY1dH&dq=%22an%20account%20of%20a%20book%20entitled%20methodus%22&pg=PA189#v=onepage&q=%22an%20account%20of%20a%20book%20entitled%20methodus%22&f=false)
* [A Treatise of Fluxions](https://books.google.com/books?id=NUw7AQAAIAAJ&vq=taylor&pg=PA199#v=onepage&q&f=false)
* [Halley's Method](https://www.biodiversitylibrary.org/page/23266907#page/660/mode/1up)
* [Thomas Fantet de Lagny (French)](https://nubis.univ-paris1.fr/ark%3A/15733/3415#?c=&m=&s=&cv=&xywh=-56%2C-26%2C1895%2C2570)
* [Brook Taylor and the method of increments](https://link.springer.com/article/10.1007/BF00329903)
* [Certain Mathematical Achievements of James Gregory](https://www.tandfonline.com/doi/abs/10.1080/00029890.1943.11991343)
* [Colin Maclaurin](https://www.tandfonline.com/doi/abs/10.1080/00029890.1947.11991846)
* [The Discovery of the Series Formula for π by Leibniz, Gregory and Nilakantha](https://www.tandfonline.com/doi/pdf/10.1080/0025570X.1990.11977541)
* [James Gregory Tercentary Memorial Volume](https://catalog.hathitrust.org/Record/000438471)