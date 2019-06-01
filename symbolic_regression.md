# Symbolic regression

![https://xkcd.com/1725/](https://imgs.xkcd.com/comics/linear_regression.png)

[Symbolic regression][sr] is a type of regression analysis that searches the space of mathematical expressions to find the model that *best fits* a given dataset.

**No particular model is provided as a starting point to the algorithm**. Instead, initial expressions are formed by randomly combining mathematical building blocks such as operators, analytic functions, constants and state variables.

# Genetic programming

While Genetic Programming (GP) can be used to perform a wide variety of tasks, symbolic regression is probably one of the most frequent area of application (the term *symbolic regression* stems from earlier work by [John Koza][koza] on GP).

GP builds a population of simple random formulae to represent relationships among independent variables in order to predict new data. Successive generations of formulae (aka individuals / programs) are evolved from the previous one by selecting the fittest individuals from the population to undergo genetic operations.

The fitness function that drives the evolution can take into account not only error metrics (to ensure the models accurately predict the data), but also special complexity measures, thus ensuring that the resulting models reveal the data's underlying structure in a way that's understandable from a human perspective. This facilitates reasoning and favors the odds of getting insights about the data-generating system.

# The code

```C++

#include "kernel/vita.h"

int main()
{
  // TARGET FUNCTION
  const auto function = [](double x) { return x + std::sin(x); };

  // DATA SAMPLE
  const auto sample = [&function](double x) { return std::to_string(function(x))
                                                     + ","
                                                     + std::to_string(x)
                                                     + "\n"; };
  std::istringstream training(
    sample(-10) + sample(-8) + sample(-6) + sample(-4) + sample(-2)
    + sample(0) + sample( 2) + sample( 4) + sample( 6) + sample( 8));

  // READING INPUT DATA
  vita::src_problem prob(training);

  // SETTING UP SYMBOLS
  prob.insert<vita::real::sin>();
  prob.insert<vita::real::cos>();
  prob.insert<vita::real::add>();
  prob.insert<vita::real::sub>();
  prob.insert<vita::real::div>();
  prob.insert<vita::real::mul>();

  // SEARCH & RESULT
  vita::src_search<> s(prob);
  const auto result(s.run());

  std::cout << "\nCANDIDATE SOLUTION\n"
            << vita::out::c_language << result.best.solution
            << "\n\nFITNESS\n" << result.best.score.fitness << '\n';
}
```
*(for your ease the above code is in the [examples/symbolic_regression.cc][source] file)*

All the classes and functions are placed into the _vita_ `namespace`.

## Line by line description

```C++
#include "kernel/vita.h"
```

`vita.h` is the only header file you must include: it's enough for genetic programming (both symbolic regression and classification), genetic algorithms and differential evolution.

---

```C++
const auto function = [](double x) { return x + std::sin(x); };
```

The reconstruction of this function (the target / original function) having information about its values in some specific points, is our goal.

---

```C++
  const auto sample = [&function](double x) { return std::to_string(function(x))
                                                     + ","
                                                     + std::to_string(x)
                                                     + "\n"; };
  std::istringstream training(
    sample(-10) + sample(-8) + sample(-6) + sample(-4) + sample(-2)
    + sample(0) + sample( 2) + sample( 4) + sample( 6) + sample( 8));
```

Data points, in the `f(X), X` format, are stored in the `training` input stream (in general they're in a [CSV file][format]):

```
-9.455979,-10.000000
-8.989358,-8.000000
-5.720585,-6.000000
-3.243198,-4.000000
-2.909297,-2.000000
0.000000,0.000000
2.909297,2.000000
3.243198,4.000000
5.720585,6.000000
8.989358,8.000000
```

On a graph:

![Guess the function][01]

---

```C++
vita::src_problem prob(training);
```

The `src_problem` object contains everything needed for evolution: parameters, datasets... Here we use the constructor that initilizes almost all the sensible values and the training set.

---

...*almost all*, something remains to be done. Input variables are automatically inserted reading the input data. The remaining building blocks for individuals / formulae / programs have to be specified:

```C++
  prob.insert<vita::real::sin>();
  prob.insert<vita::real::cos>();
  prob.insert<vita::real::add>();
  prob.insert<vita::real::sub>();
  prob.insert<vita::real::div>();
  prob.insert<vita::real::mul>();
```

Vita comes with batteries included: `vita::real::sin`, `vita::real::cos`, `vita::real::add` are part of a [predefined primitive set][primitive].

---

Now all that's left is to start the search:

```C++
vita::src_search<> s(prob);
const auto result(s.run());
```

and print the results:

```C++
std::cout << "\nCANDIDATE SOLUTION\n"
          << vita::out::c_language << result.best.solution
          << "\n\nFITNESS\n" << result.best.score.fitness << '\n';
```

`vita::out::c_language` is a [manipulator][manipulators] that make it possible to control the output format. `python_language` and `mql_language` are other possibilities (see [individual.h][individual] for the full list).

---

What you get is something like:

```
[INFO] Reading dataset from input stream...
[INFO] ...dataset read. Examples: 10, categories: 1, features: 1, classes: 0
[INFO] Number of layers set to 1
[INFO] Population size set to 72
Run 0.     0 (  1%): fitness (-55.793)
Run 0.     0 (  2%): fitness (-15.4303)
Run 0.     0 ( 95%): fitness (-8.39641e-06)
Run 0.     9 (  2%): fitness (-8.39641e-06)
[INFO] Elapsed time: 0.074s          
[INFO] Training fitness: (-8.39641e-06)

CANDIDATE SOLUTION
(X1+(X1+sin(X1)))-X1

FITNESS
(-8.39641e-06)
```
Graphically this is what happen to the population:

![Population evolution][02]

(if you're curious about the animation take a look at [symbolic_regression02.cc][source02] and [symbolic_regression02.py][pyplot02])

[01]: img/symbolic_regression01.png "Guess the function"
[02]: img/symbolic_regression02.gif "Population evolution"
[format]: dataset_format
[individual]: https://github.com/morinim/vita/blob/master/src/kernel/individual.h
[koza]: https://en.wikipedia.org/wiki/John_Koza
[manipulators]: https://en.cppreference.com/w/cpp/io/manip
[primitive]: https://github.com/morinim/vita/blob/master/src/kernel/src/primitive/real.h
[pyplot02]: https://github.com/morinim/vita/blob/master/src/examples/symbolic_regression02.py
[source]: https://github.com/morinim/vita/blob/master/src/examples/symbolic_regression.cc
[source02]: https://github.com/morinim/vita/blob/master/src/examples/symbolic_regression02.cc
[sr]: https://en.wikipedia.org/wiki/Symbolic_regression

[comment]: # "On the last line, we declare an Ephemeral constant. This is a special terminal type, which does not have a fixed value. When the program appends an ephemeral constant terminal to a tree, the function it contains is executed, and its result is inserted as a constant terminal. In this case, those constant terminals can take the values -1, 0 or 1."
[comment]: # "Once fitted, one can inspect the best solution via the attribute _program. Note that there are multiple hyperparameters that enable customization of all major parts of the evolution."