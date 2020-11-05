[![Jarratt's Method SPI video](https://img.youtube.com/vi/3WHcQofG7B8/0.jpg "Jarratt's Method SPI")](https://youtu.be/3WHcQofG7B8)

The video covering Jarratt's Method - Successive Parabolic Interpolation can be found here [https://youtu.be/3WHcQofG7B8](https://youtu.be/3WHcQofG7B8).
Example code is given in the [BrentJarratt.fsx](https://github.com/osveliz/numerical-veliz/blob/master/src/minimization/BrentJarratt.fsx) file, written in [F#](https://fsharp.org/), it compares Jarratt's Method to Golden-section Search. You can run the program via [CodingGround]( http://tpcg.io/oha0KYUy). To run the program locally have F# installed then type `dotnet fsi BrentJarratt.fsx`in the terminal in the directory where BrentJarratt.fsx is saved. I recommend an IDE to edit the program like [VS Code](https://code.visualstudio.com/).

Reference links:
* Jarratt's paper [https://doi.org/10.1093/comjnl/10.1.82](https://doi.org/10.1093/comjnl/10.1.82)
* Brent's book [https://maths-people.anu.edu.au/~brent/pub/pub011.html](https://maths-people.anu.edu.au/~brent/pub/pub011.html)
* Code written by Richard Brent [fmin.f](http://www.netlib.org/go/)