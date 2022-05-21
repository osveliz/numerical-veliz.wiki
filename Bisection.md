# Root Finding

[![Bisection video](https://img.youtube.com/vi/MlP_W-obuNg/0.jpg "Bisection Method")](https://youtu.be/MlP_W-obuNg)

The video for Bisection can be [https://youtu.be/MlP_W-obuNg](https://youtu.be/MlP_W-obuNg). Example code is given in the [FalsePosition.c](../blob/master/src/rootfinding/FalsePosition.c) file, written in C, which compares Bisection Method against False Position Method. More information can be found [here](../False-Position-Method---Regula-Falsi).

# Solving Nonlinear Systems

[![Generalized Bisection video](https://img.youtube.com/vi/rMg61nfkZ3M/0.jpg "Generalized Bisection Method")](https://youtu.be/rMg61nfkZ3M)

The video for Generalized Bisection Method can be found here [https://youtu.be/rMg61nfkZ3M](https://youtu.be/rMg61nfkZ3M). You can run the program online via [repl.it](https://replit.com/@osveliz/GeneralBisection#main.py). Code can also be found [here](../blob/master/src/systems/GeneralizedBisection.py). To run the program locally have [Python](https://www.python.org/) installed (including [numpy](https://numpy.org/) and [matplotlib](https://matplotlib.org/)) then type `python3 GeneralizedBisection.py`. To create documentation use the command `python -m pydoc -w GeneralizedBisection`.

## Algorithm

```mermaid
graph TD
    A[Start] --> B["Given F(X),A,B,C,D,#10;4&plusmn;Combinations"]
     C{Given}
    B -- Yes --> C[OK]
    C --> D[Rethink]
    D --> B
    B -- No ----> E[End]
```

## Reference links

* "A two-dimensional analogue to the method of bisections for solving nonlinear equations" by Charles Harvey and Frank Stenger [https://doi.org/10.1090/S0025-5718-1979-0521286-6](https://doi.org/10.1090/S0025-5718-1979-0521286-6)
* "A three-dimensional analogue to the method of bisections for solving nonlinear equations" by Krzysztof Sikorski [https://doi.org/10.1090/S0025-5718-1979-0521286-6](https://doi.org/10.1090/S0025-5718-1979-0521286-6)
* "A bisection method for systems of nonlinear equations"  by Eiger et. al. [https://doi.org/10.1145/2701.2705](https://doi.org/10.1145/2701.2705)
* "An efficient degree-computation method for a generalized method of bisection" by Baker Kearfott [https://doi.org/10.1007/BF01404868](https://doi.org/10.1007/BF01404868)
* "Abstract generalized bisection and a cost bound" by Baker Kearfott [https://doi.org/10.1090/S0025-5718-1987-0890261-9](https://doi.org/10.1090/S0025-5718-1987-0890261-9)
* "Solving systems of nonlinear equations using the nonzero value of the topological degree" by Michael N. Vrahatis [https://doi.org/10.1145/50063.214384](https://doi.org/10.1145/50063.214384)
