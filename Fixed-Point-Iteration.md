[![Fixed Point Iteration video](https://img.youtube.com/vi/OLqdJMjzib8/0.jpg "Fixed Point Iteration Method")](https://youtu.be/OLqdJMjzib8)
[![Fixed Point Iteration QA video](https://img.youtube.com/vi/FyCviw2ZA2o/0.jpg "Fixed Point Iteration Q&A")](https://youtu.be/FyCviw2ZA2o)

A playlist of all videos related to Fixed Point Iteration can be found [here](https://www.youtube.com/watch?v=OLqdJMjzib8&list=PLb0Tx2oJWuYJJ0iS9W5xROWE1maHCZJr0)

# Roots of a Function
[![Steffensen's Method video](https://img.youtube.com/vi/BTYTj0r5PZE/0.jpg "Steffensen's Method")](https://youtu.be/BTYTj0r5PZE)
[![Wegstein's Method video](https://img.youtube.com/vi/T_6mR6rJXQQ/0.jpg "Wegstein's Method")](https://youtu.be/T_6mR6rJXQQ)

There are two videos covering Fixed Point Iteration for finding the root of a single equation. The [Original](https://youtu.be/OLqdJMjzib8) and the [Q&A](https://youtu.be/FyCviw2ZA2o). The topic is also expanded upon in [Steffensen's Method with Aitken's Δ²](https://youtu.be/BTYTj0r5PZE) (code: [here](https://github.com/osveliz/numerical-veliz/tree/master/src/rootfinding/Steffensen.sml) documentation: [here](https://github.com/osveliz/numerical-veliz/wiki/Steffensen's-Method)) and [Wegstein's Method](https://youtu.be/T_6mR6rJXQQ) (code: [here](https://github.com/osveliz/numerical-veliz/tree/master/src/rootfinding/Wegstein.kt) documentation: [here](https://github.com/osveliz/numerical-veliz/wiki/Wegstein's-Method)).

# Solving Systems of Equations
[![Fixed Point Iteration System of Equations video](https://img.youtube.com/vi/xa2vUsYJD-c/0.jpg "Fixed Point Iteration for Systems of Equations")](https://youtu.be/xa2vUsYJD-c)
[![Generalized Aitken-Steffensen video](https://img.youtube.com/vi/-x9_fSNrX3w/0.jpg "Generalized Aitken-Steffensen Method")](https://youtu.be/-x9_fSNrX3w)

Solving linear and nonlinear systems with Fixed Point Iteration is discussed in [this video](https://youtu.be/xa2vUsYJD-c) with code located in [FixedPointAitkenSteffensen.rs](https://github.com/osveliz/numerical-veliz/tree/master/src/systems/FixedPointAitkenSteffensen.rs). For reference see "[Elements of Numerical Analysis](https://archive.org/details/ElementsOfNumericalAnalysis/page/n57)" by Peter Henrici. The video covering [Generalized Aitken-Steffensen](https://youtu.be/-x9_fSNrX3w) also uses the same code. This program is written in [Rust](https://www.rust-lang.org/) and can be run online via [CodingGround](http://tpcg.io/hYu5gV). To compile and run locally have Rust installed and in your Path setup then using the command line in the same directory where you've saved the program type `rustc FixedPointAitkenSteffensen.rs` and then `./FixedPointAitkenSteffensen`.