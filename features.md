## General features

* A way of changing every parameter of the system without recompilation.
* GP / GA / Differential Evolution support.
* Loading and saving of populations and genetic programs (checkpoint and restoring mechanism).
* Parameterless (no mandatory parameters).
* User programmable instruction set / termination criteria.
* Constraint handling.
* CSV / [Weka XRFF](http://weka.wikispaces.com/XRFF) dataset file format compatibility.

## Algorithms

* ALPS ([Steady-State ALPS for Real-Valued Problems](http://citeseerx.ist.psu.edu/viewdoc/summary?doi=10.1.1.210.850) - Gregory S. Hornby - 2009).
* ARL (Adaptive Representation through Learning - Justinian P. Rosca, Dana H. Ballard - 1996).
* Brood recombination (Greedy recombination and genetic search on the space of computer programs - Walter Alden Tackett - 1995).
* Cache for improving performance.
* Constraint Handling ([An Efficient Constraint Handling Method for Genetic Algorithms](http://citeseerx.ist.psu.edu/viewdoc/summary?doi=10.1.1.33.7291) - Kalyanmoy Deb - 1999).
* Demetic grouping ([Trivial Geography in Genetic Programming](http://citeseerx.ist.psu.edu/viewdoc/summary?doi=10.1.1.67.9636) - Lee Spector, Jon Klein - 2005).
* Differential evolution ("Differential Evolution - A Practical Approach to Global Optimization" - Ken Price, Rainer Storn, Jouni Lampinen).
* Dynamic subset selection ([Dynamic Training Subset Selection for Supervised Learning in Genetic Programming](http://citeseerx.ist.psu.edu/viewdoc/summary?doi=10.1.1.55.1161) - Chris Gathercole, Peter Ross - 1994).
* FUSS ([Fitness Uniform Optimization](http://citeseerx.ist.psu.edu/viewdoc/summary?doi=10.1.1.137.2999) - Marcus Hutter, Shane Legg - 2006).
* Gaussian Distribution for Multiclass Object Classification ("Using Gaussian Distribution to Construct Fitnesss Functions in Genetic Programming for Multiclass Object Classification" - Mengjie Zhang, Will Smart - 2005).
* [MEP](http://www.mepx.org/about.html)-like genotype. [[1](https://github.com/morinim/vita/wiki/bibliography#1)]
* Self-adaptive crossover operator ([Adapting Crossover in Evolutionary Algorithms](https://www.semanticscholar.org/paper/Adapting-Crossover-in-Evolutionary-Algorithms-Spears/140f17b71477b733bda7f3fdf2cfc4c56a5a8b94) - William M. Spears - 1995).
* Slotted Dynamic Class Boundary Determination ([Multiclass Object Classification Using Genetic Programming](http://citeseerx.ist.psu.edu/viewdoc/summary?doi=10.1.1.153.738) - Mengjie Zhang, Will Smart).
* Steady state kernel.
* STGP ([Strongly Typed Genetic Programming](http://citeseerx.ist.psu.edu/viewdoc/summary?doi=10.1.1.38.4986) - David J. Montana - 1995).
* Team support ([Evolving Teams of Predictors with Linear Genetic Programming](http://citeseerx.ist.psu.edu/viewdoc/summary?doi=10.1.1.16.7410) - Markus Brameier, Wolfgang Banzhaf - 2007).
* Tournament proportionate selection.

## Source

* Completely ISO C++14 compliant.
* Structured object oriented architecture.
* Strict const-correctness.
* Limited use of 3rd party libraries.
* Comprehensive, [searchable API documentation](https://morinim.github.io/vita/api/) generated from the source (Doxygen).