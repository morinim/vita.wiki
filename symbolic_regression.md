# Symbolic regression

[Symbolic regression][2] is a type of regression analysis that searches the space of mathematical expressions to find the model that *best fits* a given dataset.

**No particular model is provided as a starting point to the algorithm**. Instead, initial expressions are formed by randomly combining mathematical building blocks such as operators, analytic functions, constants and state variables.

# Genetic programming

While Genetic Programming (GP) can be used to perform a wide variety of tasks, symbolic regression is probably one of the most frequent area of application.

GP builds a population of simple random formulae to represent relationships among independent variables in order to predict new data. Successive generations of formulae (aka individuals / programs) are evolved from the previous one by selecting the fittest individuals from the population to undergo genetic operations.

The fitness function that drives the evolution can take into account not only error metrics (to ensure the models accurately predict the data), but also special complexity measures, thus ensuring that the resulting models reveal the data's underlying structure in a way that's understandable from a human perspective. This facilitates reasoning and favors the odds of getting insights about the data-generating system. 

# The code

```C++

#include "kernel/vita.h"

int main()
{
  // TARGET FUNCTION
  const auto function([](double x) { return x + std::sin(x); });


  // DATA SAMPLE
  const auto sample([&function](double x) { return std::to_string(function(x))
                                                   + ","
                                                   + std::to_string(x)
                                                   + "\n"; });
  std::istringstream training(
    sample(-10) + sample(-8) + sample(-6) + sample(-4) + sample(-2)
    + sample(0) + sample( 2) + sample( 4) + sample( 6) + sample( 8));


  vita::src_problem prob;

  // SETTING REFERENCE DATA
  prob.data().read_csv(training);

  // SETTING SYMBOLS
  prob.sset.insert<vita::real::sin>();
  prob.sset.insert<vita::real::cos>();
  prob.sset.insert<vita::real::add>();
  prob.sset.insert<vita::real::sub>();
  prob.sset.insert<vita::real::div>();
  prob.sset.insert<vita::real::mul>();
  prob.setup_terminals();

  // SEARCH & RESULT
  vita::src_search<> s(prob);
  const auto result(s.run());

  std::cout << "\nCANDIDATE SOLUTION\n"
            << vita::out::c_language << result.best.solution
            << "\n\nFITNESS\n" << result.best.score.fitness << '\n';
}
```
*(for your ease the above code is in the [examples/symbolic_regression.cc][4] file)*

All the classes and functions are placed into the _vita_ `namespace`.

## Line by line description

```C++
#include "kernel/vita.h"
```

`vita.h` is the only header file you must include: it's enough for genetic programming (both symbolic regression and classification), genetic algorithms and differential evolution.

---

```C++
const auto function([](double x) { return x + std::sin(x); });
```

The reconstruction of this function (the target / original function) having information about its values in some specific points:

```C++
  const auto sample([&function](double x) { return std::to_string(function(x))
                                                   + ","
                                                   + std::to_string(x)
                                                   + "\n"; });
  std::istringstream training(
    sample(-10) + sample(-8) + sample(-6) + sample(-4) + sample(-2)
    + sample(0) + sample( 2) + sample( 4) + sample( 6) + sample( 8));
```

is our goal.

Here data points, in the `f(X), X` format, are stored in the `training` input stream:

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

In general they're in a [generic CSV file][3].

---

```C++
vita::src_problem prob;
```

The `src_problem` object contains everything needed during evolution: parameters, dataset... Here we use the default constructor which initilizes almost all we sensible values.

---

...almost all... but something remains to be done:

```C++
prob.data().read_csv(training);
```

`data()` gives access to the active `dataframe` and `dataframe::read_csv` imports the data.

---

```C++
  prob.sset.insert<vita::real::sin>();
  prob.sset.insert<vita::real::cos>();
  prob.sset.insert<vita::real::add>();
  prob.sset.insert<vita::real::sub>();
  prob.sset.insert<vita::real::div>();
  prob.sset.insert<vita::real::mul>();
  prob.setup_terminals();
```

`sset` contains the building blocks for individuals / formulae / programs.

Vita comes with batteries included: `vita::real::sin`, `vita::real::cos`, `vita::real::add` are part of a [predefined primitive set][6].

Here we:

- choose some primitives among the ones available;
- insert them in the used symbol set (e.g. `prob.sset.insert<vita::real::sin>();`).

[1]: #
[2]: https://en.wikipedia.org/wiki/Symbolic_regression
[3]: dataset_format
[4]: https://github.com/morinim/vita/blob/master/src/examples/symbolic_regression.cc
[5]: https://github.com/morinim/vita/blob/master/src/kernel/src/dataframe.h
[6]: https://github.com/morinim/vita/blob/master/src/kernel/src/primitive/real.h

[comment]: # "On the last line, we declare an Ephemeral constant. This is a special terminal type, which does not have a fixed value. When the program appends an ephemeral constant terminal to a tree, the function it contains is executed, and its result is inserted as a constant terminal. In this case, those constant terminals can take the values -1, 0 or 1."
[comment]: # "Once fitted, one can inspect the best solution via the attribute _program. Note that there are multiple hyperparameters that enable customization of all major parts of the evolution."