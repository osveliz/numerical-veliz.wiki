[![Newton-Bisection Hybrid video](https://img.youtube.com/vi/FD3BPTMGJds/0.jpg "Newton-Bisection Hybrid")](https://youtu.be/FD3BPTMGJds)

The video covering the Newton Bisection Hybrid (Newt-Safe) can be found here [https://youtu.be/FD3BPTMGJds](https://youtu.be/FD3BPTMGJds). Example code is given in [NewtSafe.adb](https://github.com/osveliz/numerical-veliz/tree/master/src/rootfinding/NewtSafe.adb) file, written in Ada. You can run the program via [CodingGround]( http://tpcg.io/g7PCYV). To run the program locally have Ada installed ([MinGW.org](http://www.mingw.org/)) then type `gnatmake NewtSafe.adb` in the terminal in the directory where NewtSafe.abd is saved then type `newtsafe` to run. If you'd rather not use the terminal use an IDE instead like [Geany](https://www.geany.org/) to build and run the program.

Reference links:
* Marc Spiegelman [https://www.ldeo.columbia.edu/~mspieg/e4300/BlankPDFs/Lecture06_blank.pdf](https://www.ldeo.columbia.edu/~mspieg/e4300/BlankPDFs/Lecture06_blank.pdf)
* rtsafe from Numerical Recipes [http://numerical.recipes/](http://numerical.recipes/)
* Numerical Methods That Work by Forman S. Acton [https://books.google.com/books?id=cGnSMGSE5Y4C&lpg=PA41&pg=PA51#v=onepage&q&f=false](https://books.google.com/books?id=cGnSMGSE5Y4C&lpg=PA41&pg=PA51#v=onepage&q&f=false)

## Correction to Video
[![Video Mistakes and How to Fix Them](https://img.youtube.com/vi/4jw0cjddmB8/0.jpg "Video Mistakes and How to Fix Them")](https://youtu.be/4jw0cjddmB8)

The bracket shrinking condition used in Numerical Recipies does not match the one used in the video and example code. A discussion on the differences can be found in the Video Mistakes video.