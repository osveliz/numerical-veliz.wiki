The video for False Position Method (also known as _Regula Falsi_) can be found here [https://youtu.be/pg1I8AG59Ik](https://youtu.be/pg1I8AG59Ik)

Example code is given in the [falsePosition.c](https://github.com/osveliz/numerical-veliz/blob/master/falsePosition.c) file written in C compares Bisection Method against False Position Method in the same function f(x) = x^2 - x - 1 using the interval [0,2]. If you would like to alter the interval to use [-2,0] change:
***

`double startA = 0, startB = 2;//interval`

***

to

***

`double startA = -2, startB = 0;//interval`