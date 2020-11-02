# Symbolic regression - Custom evaluator and teams

A custom evaluator is nice but not enough. What I really need is a way to evolve multiple programs at the same time and then apply my evaluator. Can it be done?

Yes, it can. You can use a team.

# (Not so) toy problem

![Not so toy problem][equation01]

This is similar to the previous problem but requires the evolution of multiple candidate solutions at the same time.

# Setting up code

```C++
const auto a = get_vector();  // N-dimensional vector
const auto b = get_matrix();  // NxN matrix
```

This time `a` and `b` aren't scalar. We use two support functions to generate a random vector and a random matrix of the appropriate dimensions.

---

Once again the the evaluator needs various remarks:

```C++
using candidate_solution = vita::team<vita::i_mep>;

class my_evaluator : public vita::evaluator<candidate_solution>
{
public:
  vita::fitness_t operator()(const candidate_solution &x) override
  {
    std::vector<double> f(N);
    std::transform(x.begin(), x.end(), f.begin(),
                   [](const auto &prg)
                   {
                     const auto ret(vita::run(prg));

                     return vita::has_value(ret) ? std::get<vita::D_DOUBLE>(ret)
                                                 : 0.0;
                   });

    std::vector<double> model(N, 0.0);
    for (unsigned i(0); i < N; ++i)
      for (unsigned j(0); j < N; ++j)
        model[i] += b(i, j) * f[j];

    double delta(std::inner_product(phi.begin(), phi.end(), model.begin(), 0.0,
                                    std::plus<>(),
                                    [](auto v1, auto v2)
                                    {
                                      return std::fabs(v1 - v2);
                                    }));

    return {-delta};
  }
};
```

The `candidate_solution` is a [team][team] of individuals/programs. The members of a team undergo a coevolutionary process because they are always selected, evaluated and varied simultaneously.

A line by line description of the evaluation process follows:

```C++
std::vector<double> f(N);
std::transform(x.begin(), x.end(), f.begin(),
               [](const auto &prg)
               {
                 const auto ret(vita::run(prg));

                 return vita::has_value(ret) ? std::get<vita::D_DOUBLE>(ret)
                                             : 0.0;
               });
```

This time `f` is a vector (where we store the results of the components of the team/candidate_solution).

```C++
std::vector<double> model(N, 0.0);
for (unsigned i(0); i < N; ++i)
  for (unsigned j(0); j < N; ++j)
    model[i] += b(i, j) * f[j];
```

Mathematically this is equivalent to:

![Model i][equation02]

```C++
double delta(std::inner_product(phi.begin(), phi.end(), model.begin(), 0.0,
                                std::plus<>(),
                                [](auto v1, auto v2)
                                {
                                  return std::fabs(v1 - v2);
                                }));
```

As before `delta` is a measure of the error based on the absolute value. Mathematically:

![delta][equation03]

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

[equation01]: img/symbolic_regression03.svg "\begin{bmatrix}a_1 \\ a_2 \\ \vdots \\ a_n\end{bmatrix}=\begin{bmatrix}b_{11} & b_{12} & \cdots & b_{1n} \\ b_{21} & b_{22} & \cdots & b_{2n} \\ \vdots & \vdots & \vdots & \vdots \\ b_{n1} & b_{n2} & \cdots & b_{nn} \end{bmatrix} \cdot \begin{bmatrix}f_1(c) \\ f_2(c) \\ \vdots \\ f_n(c) \end{bmatrix}"
[equation02]: img/symbolic_regression04.svg "model[i] = \sum^{N}_{j=0} b_{ij} \cdot f_j(c)"
[equation03]: img/symbolic_regression05.svg "delta = \sum^{N}_{i=0} \left\lvert a_i - model[i] \right\rvert"
[source04]: https://github.com/morinim/vita/blob/master/src/examples/symbolic_regression04.cc
[team]: https://github.com/morinim/vita/blob/master/src/kernel/team.h