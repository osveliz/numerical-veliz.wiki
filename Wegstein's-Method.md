[![Wegstein's Method video](https://img.youtube.com/vi/T_6mR6rJXQQ/0.jpg)](https://youtu.be/T_6mR6rJXQQ)

The primary video covering Wegstein's Method can be found here [https://youtu.be/T_6mR6rJXQQ](https://youtu.be/T_6mR6rJXQQ). It requires knowledge of [Fixed Point Iteration](https://youtu.be/OLqdJMjzib8) and its recommended that you watch the videos on [Steffensen's Method with Aitken's Δ²](https://youtu.be/BTYTj0r5PZE) and [Fixed Point Iteration Q&A](https://youtu.be/FyCviw2ZA2o). The code for Wegstein's method is written in [Kotlin](https://kotlinlang.org/) and can be found in [Wegstein.kt](https://github.com/osveliz/numerical-veliz/tree/master/src/rootfinding/Wegstein.kt).

You can run the program online through [CodingGround](http://tpcg.io/VUFIFi) (when the service is available) or alternatively by using [Kotlin Playground](https://pl.kotl.in/_ex9wq6b4). To run locally having Kotlin installed ([https://kotlinlang.org/](https://kotlinlang.org/)) and typing `kotlinc Wegstein.kt -include-runtime -d Wegstein.jar` and then running `java -jar Wegstein.jar`. I recommend using an IDE like [Visual Studio Code](https://code.visualstudio.com/) with the [Code Runner](https://marketplace.visualstudio.com/items?itemName=formulahendry.code-runner) extension to execute Kotlin programs.

Primary Sources:
* Wegstein's original paper: [https://dl.acm.org/citation.cfm?id=368871](https://dl.acm.org/citation.cfm?id=368871)
* Gutzler's thesis: [https://ir.library.oregonstate.edu/downloads/2r36v1962](https://ir.library.oregonstate.edu/downloads/2r36v1962)