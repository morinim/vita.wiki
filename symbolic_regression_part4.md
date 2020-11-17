# Symbolic regression - Custom evaluator and teams

Evolving multiple programs at the same time is great but my problem requires multiple variables. How should I proceed?

# Preliminary note

If you *only* need multiple variables (**without** multiple programs) `src_search` is enough. Stop reading and turn back to [wiki][part1bis] / [source][source01].

In general try to use `src_search` because it directly supports model metrics and validation strategies.

# Complex problem

The case of multiple variables **and** multiple programs cannot be supported in a unique way and the user has to customize the generic `search` class to match his requirements.

![Complex problem][equation06]

Again this is similar to the previous problem (requiring the evolution of multiple candidate solutions at the same time) but here we also have multiple variables.

# Setting up code

A painstaking extension of the [previous example][source04] is technically viable but we have a better option.

We can model the training case with a simple structure:

```C++
struct example
{
  example(const std::vector<double> &ex_a, const vita::matrix<double> &ex_b,
          const std::vector<double> &ex_x)
    : a(ex_a), b(ex_b), x()
  {
    std::copy(ex_x.begin(), ex_x.end(), std::back_inserter(x));
  }

  std::vector<double>        a;
  vita::matrix<double>       b;
  std::vector<vita::value_t> x;
};
```

Almost every iterable container could be used to store the training set, in the example we use a `std::vector`:

```C++
using training_set = std::vector<example>;
```

---

Now we can take advantage of the existing `sum_of_errors_evaluator` (see [`src/evaluator.h`][src_evaluator]) class to quickly write our evaluator.

`sum_of_errors_evaluator` is a template class that, given an error functor (`ERRF`) and a training set (`DAT`), calculates the sum of the errors of a model/program over the training set and converts the total error in a standardized fitness:

```
template<class T, class ERRF, class DAT>
class sum_of_errors_evaluator : public src_evaluator<T, DAT>
{
public:
  static_assert(std::is_class_v<ERRF>);
  static_assert(detail::is_iterable_v<DAT>);
  static_assert(detail::is_error_functor_v<ERRF, DAT>);

  explicit sum_of_errors_evaluator(DAT &);

  fitness_t operator()(const T &) override;

  // ...
};
```

The `std::vector<example>` container is iterable and can be used as `DAT` parameter.

The error functor (`ERRF`) is an object that acquires a program via its constructor and calculates the error of the program given on a specific example:

```C++
template<class PROGRAM, class EXAMPLE>
class error_functor
{
public:
  error_functor(const PROGRAM &);

  double operator()(const EXAMPLE &) const;

  // ...
};
```

We extract the appropriate code from the previous example:

```C++
class error_functor
{
public:
  error_functor(const candidate_solution &s) : s_(s) {}

  double operator()(const example &ex) const
  {
    std::vector<double> f(N);
    std::transform(s_.begin(), s_.end(), f.begin(),
                   [&ex](const auto &i)
                   {
                     const auto ret(vita::run(i, ex.x));

                     return vita::has_value(ret) ? std::get<vita::D_DOUBLE>(ret)
                                                 : 0.0;
                   });

    std::vector<double> model(N, 0.0);
    for (unsigned i(0); i < N; ++i)
      for (unsigned j(0); j < N; ++j)
        model[i] += ex.b(i, j) * f[j];

    double delta(std::inner_product(ex.a.begin(), ex.a.end(),
                                    model.begin(), 0.0,
                                    std::plus<>(),
                                    [](auto v1, auto v2)
                                    {
                                      return std::fabs(v1 - v2);
                                    }));

    return delta;
  }

private:
  candidate_solution s_;
};
```

Two imporant remarks:

- vita::run(i, ex.x)
- fitness


*(for your ease all the code is in the [examples/symbolic_regression05.cc][source05] file)*

[equation06]: img/symbolic_regression07.svg "\begin{bmatrix} a_1 \\ a_2 \\ \vdots \\ a_n \end{bmatrix} = \begin{bmatrix} b_{11} & b_{12} & \cdots & b_{1n} \\ b_{21} & b_{22} & \cdots & b_{2n} \\ \vdots & \vdots & \vdots & \vdots \\ b_{n1} & b_{n2} & \cdots & b_{nn} \end{bmatrix} \cdot \begin{bmatrix} f_1(x_1,x_2,x_3) \\ f_2(x_1,x_2,x_3) \\ \vdots \\ f_n(x_1,x_2,x_3) \end{bmatrix}"
[part1bis]: symbolic_regression_part1_bis
[source01]: https://github.com/morinim/vita/blob/master/src/examples/symbolic_regression01.cc
[source04]: https://github.com/morinim/vita/blob/master/src/examples/symbolic_regression04.cc
[source05]: https://github.com/morinim/vita/blob/master/src/examples/symbolic_regression05.cc
[src_evaluator]: https://github.com/morinim/vita/blob/master/src/kernel/src/evaluator.h
