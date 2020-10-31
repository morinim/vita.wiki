# Symbolic regression - Custom evaluator

![https://xkcd.com/1725/](https://imgs.xkcd.com/comics/linear_regression.png)

[Symbolic regression][sr] is a type of regression analysis that searches the space of mathematical expressions to find the model that *best fits* a given dataset.

Oh yeah, this is great but my problem needs a particular evaluator / requires a unique data access technique / has a peculiar way of doing things.

No problem at all, just customize the evaluator!

# Toy problem

Given `a`, `b` and `c` find a function `f` such that `a = b * f(c)`.

Probably this is not of immediate interest, yet is useful illustrate a trait that may be shared by other, more complicated, problems and as a way to explain a more general problem solving techniques.

# Setting up code

```C++
const double a = vita::random::between(-10.0, 10.0);
const double b = vita::random::between(-10.0, 10.0);
```

`a` and `b` get two fixed, random values.

`c` is somewhat different: it's a **terminal**. Terminal and function sets are the alphabet of the function to be found (`f`). The terminal set consists of the variables and the constants of the *to-be-evolved-program*.

For our problem `c` is the only terminal (in general we also add some numbers).

```C++
class c : public vita::terminal
{
public:
  c() : vita::terminal("c") {}

  vita::value_t eval(vita::core_interpreter *) const override
  {
    static const double val(vita::random::between(-10.0, 10.0));
    return val;
  }
};
```

The constructor gets the name of the terminal (used for displaying purpose).

The `eval` function returns a fixed random value.

---

```C++
int main()
{
  vita::problem prob;

  // SETTING UP SYMBOLS
  prob.sset.insert<c>();
  prob.insert<vita::real::add>();
  prob.insert<vita::real::sub>();
  prob.insert<vita::real::mul>();

  // ...
}
```

Note how the base `problem` class is used insted of the derived `src_problem`. `src_problem` has a lot of ready-to-be-used elements/functionalities (dataframes for training and validation, evaluator functions for scoring the goodness of a candidate solution...) but `problem` is more flexible and adaptable to a lot of different tasks.

Besides the terminal `c` we use the functions `add`, `sub`, `mul` as building blocks.

---

Now what is missing is the evaluation function:

```C++
using candidate_solution = vita::i_mep;

// Given an individual (i.e. a candidate solution of the problem), returns an
// score measuring how good it is.
class my_evaluator : public vita::evaluator<candidate_solution>
{
public:
  vita::fitness_t operator()(const candidate_solution &x) override
  {
    const auto ret(vita::run(x));

    const double f(vita::has_value(ret) ? std::get<vita::D_DOUBLE>(ret)
                                        : 0.0);

    const double model_output(b * f);

    const double delta(std::fabs(a - model_output));

    return {-delta};
  }
};
```

`candidate_solution` is just an alias for `i_mep`; `i_mep` (Multi Expression Programming) is a kind of (linear) representation for Genetic Programming individuals.

A line by line description of the evaluation process follows:

```C++
const auto ret(vita::run(x));
```

Simply gets and stores the output of the candidate_solution.

`ret` is a [`std::variant`][variant] (see [`value_t`][value_t] for further details).

Variants allow efficent manipulation of different data types: here we are working with real numbers but Vita also supports integers and strings.

```C++
const double f(vita::has_value(ret) ? std::get<vita::D_DOUBLE>(ret)
                                    : 0.0);
```

`std::get<vita::D_DOUBLE>(ret)` extracts the real number from the variant but extraction is not enough.

The user **must** check the value (`vita::has_value(ret)`): it's required since the evolution process generates many *nefarious* individuals that could blow up for specific input values.

```C++
const double model_output(b * f);

const double delta(std::fabs(a - model_output));
```

`delta` a measure of the error based on the absolute value. Different norms may give better results (problem dependent).

```C++
return {-delta};
```



*(for your ease the above code is in the [examples/symbolic_regression03.cc][source03] file)*


[01]: img/symbolic_regression01.png "Guess the function"
[stdvariant]: https://en.cppreference.com/w/cpp/utility/variant
[source03]: https://github.com/morinim/vita/blob/master/src/examples/symbolic_regression03.cc
[value_t]: https://github.com/morinim/vita/blob/master/src/kernel/value.h