# Symbolic regression - Custom evaluator and teams

A custom evaluator is nice but not enough. What I really need is a way to evolve multiple programs at the same time and then apply my evaluator. Can it be done?

Yes, it can. You can use a team.

# (Not so) toy problem

![Not so toy problem][equation]

Given `A`, `B` and `c` find a function `f` such that `a = b * f(c)`.

```
⎡a₁⎤
⎢a₂⎥
⎢⋮ |
⎢aₙ⎥
⎢  
⎣
a1a2⋮an⎦⎥⎥=⎡⎣⎢⎢⎢⎢b11b21⋮bn1b12b22⋮bn2⋯⋯⋮⋯b1nb2n⋮bnn⎤⎦⎥⎥⎥⎥⋅⎡⎣⎢⎢⎢⎢⎢f1(c)f2(c)⋮fn(c)⎤⎦⎥⎥⎥⎥⎥
| a_1 |   | b_11 b_12 ... b_1n | | f1(c) |
| a_2 |   | b_21 b_22 ... b_2n | | f2(c) |
| ... | = |  .    .    .   .   | |  .    |
| ... |   |  .    .    .   .   | |  .    |
| a_n |   | b_n1 b_n2 ... b_nn | | fn(c) |
```

Probably this is not of immediate interest, yet is useful illustrate a trait that may be shared by other, more complicated, problems and as a way to explain a more general problem solving techniques.

# Setting up code

```C++
const double a = vita::random::between(-10.0, 10.0);
const double b = vita::random::between(-10.0, 10.0);
```

`a` and `b` get two fixed, random values.

`c` is somewhat different: it's a **terminal**. Terminal and function sets are the alphabet of the function to be found (`f`). The terminal set consists of the variables and the constants of the *to-be-evolved-program*.

For our problem `c` is the only terminal required (in general we also add some numbers):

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

The constructor (`c() : vita::terminal("c") {}`) gets the name of the terminal (used for displaying purpose).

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

Note how the base `problem` class is used instead of the derived `src_problem`. `src_problem` has a lot of ready-to-be-used functionalities (dataframes for training and validation, evaluator functions for scoring the goodness of a candidate solution...) but `problem` is more flexible and adaptable different tasks (not only symbolic regression).

Besides the terminal `c` we use the functions `add`, `sub`, `mul` as building blocks.

---

Now what is missing is the evaluator (aka fitness function):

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

`candidate_solution` is just an alias for `i_mep`; `i_mep` ([Multi Expression Programming][mep]) is a kind of linear representation used for Genetic Programming.

A line by line description of the evaluation process follows:

```C++
const auto ret(vita::run(x));
```

Simply gets and stores the output of the candidate_solution.

`ret` is a [`std::variant`][stdvariant] (see [`vita::value_t`][value_t] for further details).

Variants allow efficent manipulation of different data types: here we are working with real numbers but Vita also supports integers and strings.

```C++
const double f(vita::has_value(ret) ? std::get<vita::D_DOUBLE>(ret)
                                    : 0.0);
```

`std::get<vita::D_DOUBLE>(ret)` extracts the real number from the variant.

The user **must** check the variant is not empty (`vita::has_value(ret)`): it's required since the evolution process generates many *nefarious* individuals that could blow up for specific input values.

```C++
const double model_output(b * f);

const double delta(std::fabs(a - model_output));
```

`delta` is a measure of the error based on the absolute value. Different norms may give better results (problem dependent).

```C++
return {-delta};
```

The last instruction can be confusing, so let's see some details:

- `-delta` instead of `delta`. Vita uses **standardized fitness** not **raw fitness** (greater is better). See the comments in [`fitness.h`][fitness];
- `{-delta}` instead of `-delta`. Fitness is a **vector type**. Here it's just a one dimension vector; in general it could have more dimensions (side note, by default evolution uses a lexicographic comparison for fitness).

![https://xkcd.com/534/](https://imgs.xkcd.com/comics/genetic_algorithms.png)

---

All that remains is to put the pieces together:

```C++
int main()
{
  // ...

  // AD HOC EVALUATOR
  vita::search<candidate_solution> s(prob);
  s.training_evaluator<my_evaluator>();

  // SEARCHING
  const auto result(s.run());

  std::cout << "\nCANDIDATE SOLUTION\n"
            << vita::out::c_language << result.best.solution
            << "\n\nFITNESS\n" << result.best.score.fitness << '\n';
}
```

The search object (`s`) is instructed to use our evaluator (`s.training_evaluator<my_evaluator>()`) before being launched (`s.run()`).

*(for your ease all the code is in the [examples/symbolic_regression04.cc][source04] file)*

[01]: img/symbolic_regression01.png "Guess the function"
[equation]: img/symbolic_regression03.svg "$\begin{bmatrix}a_1 \\ a_2 \\ \vdots \\ a_n\end{bmatrix}=\begin{bmatrix}b_{11} & b_{12} & \cdots & b_{1n} \\ b_{21} & b_{22} & \cdots & b_{2n} \\ \vdots & \vdots & \vdots & \vdots \\ b_{n1} & b_{n2} & \cdots & b_{nn} \end{bmatrix} \cdot \begin{bmatrix}f_1(c) \\ f_2(c) \\ \vdots \\ f_n(c) \end{bmatrix} $"
[source04]: https://github.com/morinim/vita/blob/master/src/examples/symbolic_regression04.cc
[team]: https://github.com/morinim/vita/blob/master/src/kernel/team.h