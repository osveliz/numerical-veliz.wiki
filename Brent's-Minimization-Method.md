For Brent's Rootfinding Method visit [here](Brent's-Method).

[![Brent's Minimization Method video](https://img.youtube.com/vi/BQm7uTYC0sg/0.jpg "Brent's Method")](https://youtu.be/BQm7uTYC0sg)

The video covering Brent's Minimization Method which combines Golden-section Search and Successive Parabolic Interpolation can be found here [https://youtu.be/BQm7uTYC0sg](https://youtu.be/BQm7uTYC0sg).
Example code is given in the [BrentJarratt.fsx](https://github.com/osveliz/numerical-veliz/blob/master/src/minimization/BrentJarratt.fsx) file, written in [F#](https://fsharp.org/), it also includes Jarratt's Method and Golden-section Search for comparison. You can run the program via [CodingGround]( http://tpcg.io/oha0KYUy). To run the program locally have F# installed then type `dotnet fsi BrentJarratt.fsx`in the terminal in the directory where `BrentJarratt.fsx` is saved. I recommend an IDE to edit the program like [VS Code](https://code.visualstudio.com/).

Reference links:
* Brent's book [https://maths-people.anu.edu.au/~brent/pub/pub011.html](https://maths-people.anu.edu.au/~brent/pub/pub011.html)
* Code written by Richard Brent [fmin.f](http://www.netlib.org/go/)
* MATLAB `fminbnd` docmuentation [Mathworks](https://www.mathworks.com/help/matlab/ref/fminbnd.html)
* SciPy's `minimize_scalar` documentation [docs.scipy.org](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.minimize_scalar.html)
* GNU Octave fminbnd documentation [https://octave.org/doc/v4.0.1/Minimizers.html](https://octave.org/doc/v4.0.1/Minimizers.html)