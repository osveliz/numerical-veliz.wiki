[![Horner's Method video](https://img.youtube.com/vi/zEvfkSuPqWk/0.jpg "Horner's Method")](https://youtu.be/zEvfkSuPqWk)

The video covering Horner's Method with Ruffini's Rule can be found at [https://youtu.be/zEvfkSuPqWk](https://youtu.be/zEvfkSuPqWk). Example code is given in [Horner.jl](https://github.com/osveliz/numerical-veliz/tree/master/src/rootfinding/Horner.jl) file, written in Julia it has Horner's Method and Ruffini's Rule with derivatives for finding roots of polynomials. You can run the program online from [CodingGround](http://tpcg.io/C6DGh4). To run the program locally have Julia installed ([julialang.org/](https://julialang.org/)) then type `julia Horner.jl`in the terminal in the directory where Horner.jl is saved. If you'd rather not use the terminal, use an IDE instead like [Geany](https://www.geany.org/) to run the program (change the execute option to `Julia %e.jl`). This method is also used in [Durand-Kerner](https://youtu.be/5JcpOj2KtWc) and [Aberth-Ehrlich](https://youtu.be/XIzCzfMDSzk) documented [here](https://github.com/osveliz/numerical-veliz/wiki/Simultaneous-Polynomial-Rootfinding).

To change the polynomial being solved update the coefficients stored here `p = [-2310, 727, 382, -72, -8, 1]` meaning x<sup>5</sup> - 8x<sup>4</sup> - 72x<sup>3</sup> + 382x<sup>2</sup> + 727x - 2310.

Reference links:
* Horner's paper [https://www.jstor.org/stable/107508](https://www.jstor.org/stable/107508)
* Ruffini [https://doi.org/10.1090/S0002-9904-1911-02072-9](https://doi.org/10.1090/S0002-9904-1911-02072-9)
* Chemla's paper [https://doi.org/10.1017/S0957423900001235](https://doi.org/10.1017/S0957423900001235)
* Qin Jiushao [http://citeseerx.ist.psu.edu/](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.454.4986&rep=rep1&type=pdf#page=169)
* Sharaf al-Dīn al-Tūsī [https://doi.org/10.1016/0315-0860(89)90099-2](https://doi.org/10.1016/0315-0860(89)90099-2)
* Jia Xian [https://www.math.vt.edu/people/brown/doc/fibo_number.pdf](https://www.math.vt.edu/people/brown/doc/fibo_number.pdf)
* Yong's paper [https://sms.math.nus.edu.sg]( https://sms.math.nus.edu.sg/smsmedley/Vol-14-1/The%20development%20of%20polynomial%20equations%20in%20traditional%20China(Lam%20Lay%20Yong).pdf)