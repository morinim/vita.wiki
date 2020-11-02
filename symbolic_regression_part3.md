# Symbolic regression - Custom evaluator and teams

A custom evaluator is nice but not enough. What I really need is a way to evolve multiple programs at the same time and then apply my evaluator. Can it be done?

Yes, it can. You can use a team.

# (Not so) toy problem

![Not so toy problem][equation]

This is similar to the previous problem but requires the evolution of multiple candidate solutions at the same time.

# Setting up code

```C++
const auto a = get_vector();  // DIM-dimensional vector
const auto b = get_matrix();  // DIMxDIM matrix
```

This time `a` and `b` aren't scalar. We use two support functions to generate a random vector and a random matrix of the appropriate dimensions.

`c` doesn't change

---

Once again the the evaluator requires various remarks:

```C++
using candidate_solution = vita::team<vita::i_mep>;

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