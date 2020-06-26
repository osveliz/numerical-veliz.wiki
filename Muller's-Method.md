[![Muller's Method video](https://img.youtube.com/vi/XIIEjwtkONc/0.jpg "Muller's Method")](https://youtu.be/XIIEjwtkONc)

The video for Muller's Method can be found here [https://youtu.be/XIIEjwtkONc](https://youtu.be/XIIEjwtkONc). Example code is given in the [Muller.py](https://github.com/osveliz/numerical-veliz/tree/master/src/rootfinding/Muller.py) file, written in Python, which finds the roots of the function f(x) = x^3 - x^2 - x - 1 using the starting points 0, 1, and 2. If you would like to alter the starting points change:
***
~~~~
xnm2 = 0  
xnm1 = 1  
xn = 2  
#xnm2 = -2  
#xnm1 = -1  
#xn = 0  
~~~~

***
to

***

~~~~
#xnm2 = 0  
#xnm1 = 1  
#xn = 2  
xnm2 = -2  
xnm1 = -1  
xn = 0  
~~~~
***
You can execute the program online via [CodingGround](http://tpcg.io/06R9ae). To run the program locally have [Python](https://www.python.org/) installed then type `python Muller.py` in the terminal in the directory where Muller.py is saved. If you'd rather not use the terminal use an IDE like [Geany](https://www.geany.org/) to open and run the program.

References:
* Original Muller's Method Paper: [http://www.jstor.org/stable/2001916](http://www.jstor.org/stable/2001916)  
* Find out more about ILLIAC: [https://music.illinois.edu/ems-history-illiac-i](https://music.illinois.edu/ems-history-illiac-i)  
* Muller's Method on Wolfram: [http://mathworld.wolfram.com/MullersMethod.html](http://mathworld.wolfram.com/MullersMethod.html)
