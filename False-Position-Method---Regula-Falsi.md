The video for False Position Method (also known as _Regula Falsi_) can be found here [https://youtu.be/pg1I8AG59Ik](https://youtu.be/pg1I8AG59Ik)

Example code is given in the [FalsePosition.c](https://github.com/osveliz/numerical-veliz/tree/master/src/rootfinding/FalsePosition.c) file, written in C, which compares Bisection Method against False Position Method in the same function f(x) = x^2 - x - 1 using the interval [0,2]. If you would like to alter the interval to use [-2,0] change:
***

`double startA = 0, startB = 2;//interval`

***

to

***

`double startA = -2, startB = 0;//interval`
***
You can run the program online via [CodingGround](http://tpcg.io/ImwNxP). To run the program locally have C installed (I recommend GNU) then type `gcc FalsePosition.c -o FalsePosition.exe` and then `./FalsePosition.exe` (or `FalsePosition.exe` if using Windows) in the terminal in the directory where FalsePosition.c is saved. If you'd rather not use the terminal use an IDE like [Geany](https://www.geany.org/) to open, build, and run the program.