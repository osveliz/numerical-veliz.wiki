[![Steffensen's Method video](https://img.youtube.com/vi/BTYTj0r5PZE/0.jpg "Steffensen's Method")](https://youtu.be/BTYTj0r5PZE)

The video covering Steffensen's Method and Aitken's Δ² Method can be found here [https://youtu.be/BTYTj0r5PZE](https://youtu.be/BTYTj0r5PZE). Example code is given in [Steffensen.sml](https://github.com/osveliz/numerical-veliz/tree/master/src/rootfinding/Steffensen.sml) file, written in [SML/NJ](https://www.smlnj.org/) it has Aitken's Δ² Method and both versions of Steffensen's Method. You can run the program online from [CodingGround](http://tpcg.io/dwZ073). To run the program locally have SML/NJ installed ([smlnj.org](https://www.smlnj.org/)) then type `sml Steffensen.sml`in the terminal in the directory where Steffensen.sml is saved. If you'd rather not use the terminal use an IDE instead like [Geany](https://www.geany.org/) to run the program (change the execute option to `sml %e.sml`).

Reference links:
* Aitken's paper [https://www.cambridge.org/core/journals/proceedings-of-the-royal-society-of-edinburgh/article/xxvon-bernoullis-numerical-solution-of-algebraic-equations/64D4A7C56F1EFEC696AF68D7870DB451](https://www.cambridge.org/core/journals/proceedings-of-the-royal-society-of-edinburgh/article/xxvon-bernoullis-numerical-solution-of-algebraic-equations/64D4A7C56F1EFEC696AF68D7870DB451)
* Steffensen's paper [https://www.tandfonline.com/doi/abs/10.1080/03461238.1933.10419209](https://www.tandfonline.com/doi/abs/10.1080/03461238.1933.10419209)
* Version 2.0 [https://www.sciencedirect.com/science/article/pii/S1110256X1300028X](https://www.sciencedirect.com/science/article/pii/S1110256X1300028X)

# Generalized Aitken-Steffensen
[![Generalized Aitken-Steffensen Method video](https://img.youtube.com/vi/-x9_fSNrX3w/0.jpg "Generalized Aitken-Steffensen")](https://youtu.be/-x9_fSNrX3w)

The video showing how to derive generalized Aitken's Δ² Method and generalized Steffensen's Method can be found [here](https://youtu.be/-x9_fSNrX3w). The [code](https://github.com/osveliz/numerical-veliz/blob/master/src/systems/FixedPointAitkenSteffensen.rs) and [documentation](https://github.com/osveliz/numerical-veliz/wiki/Fixed-Point-Iteration) are given along with Fixed Point Iteration for Nonlinear Systems of Equations.

Reference Links:
* Peter Henrici "Elements of Numerical Analysis" [https://archive.org/details/ElementsOfNumericalAnalysis/page/n65](https://archive.org/details/ElementsOfNumericalAnalysis/page/n65)
* Tatsuo Noda "The Steffensen Iteration Method for Systems of Nonlinear Equations" [https://projecteuclid.org/euclid.pja/1195515278 ](https://projecteuclid.org/euclid.pja/1195515278) [https://projecteuclid.org/euclid.pja/1195513725](https://projecteuclid.org/euclid.pja/1195513725) [https://projecteuclid.org/euclid.pja/1195514312](https://projecteuclid.org/euclid.pja/1195514312)
* Yves Nievergelt "Aitken's and Steffensen's Accelerations in Several Variables" [https://link.springer.com/article/10.1007/BF01385782](https://link.springer.com/article/10.1007/BF01385782)