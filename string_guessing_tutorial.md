# String guessing with Genetic Algorithms

<img align="left" width="100" src="img/weasel.png" alt="String guessing with Genetic Algorithms" />

We want to guess a secret phrase by evolving a random set of initial guesses.

---

The problem is somewhat similar to:

- [Hangman](https://en.wikipedia.org/wiki/Hangman_(game)): you pass a letter sequence to the person who knows the target word and the only feedback you get is how many of your letters are correct
- [Mastermind](https://en.wikipedia.org/wiki/Mastermind_(board_game)) / [Bulls and Cows](https://en.wikipedia.org/wiki/Bulls_and_cows) using only the white key pegs

and is related to the [Dawkins' weasel](https://en.wikipedia.org/wiki/Weasel_program) thought experiment.

So it's a good starting point for experimenting with GAs.

---

The ingredients of a genetic algorithm are:
- a population of individuals (aka chromosomes);
- a fitness function;
- the evolution strategy.

So let's see how to specify them in Vita.

The size of population, as well as many other parameters, is controlled via the `environment` structure (part of the `problem` class). `300` individuals are probably enough:

```C++
problem prob;
prob.env.individuals = 300;
```

An individual encodes a possible solution, a fixed-length string of characters:

```C++
const std::string target = "Hello World";
prob.chromosome<letter>(target.length());
```

Each `letter` is codified as an integer index in a set of genes (`GENESET`):

```C++
const std::string GENESET = " abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ!";

class letter : public vita::ga::integer
{
public:
  letter() : vita::ga::integer({0, GENESET.length()})  {}
};
```

The important thing to remember is that the building blocks of an individual must be terminal symbols ([`vita::terminal`](https://github.com/morinim/vita/blob/master/src/kernel/terminal.h)). Here we use a predefined specialization for integers ([`vita::ga::integer`](https://github.com/morinim/vita/blob/master/src/kernel/ga/primitive.h)).

Last but not least the fitness function:

```C++
auto f = [&target](const i_ga &x) -> fitness_t
{
  double found(0);

  for (std::size_t i = 0; i < target.length(); ++i)
    if (target[i] == GENESET[x[i].as<int>()])
      ++found;

  return {found};
};
```

It takes an individual (`i_ga`), whose essential part is the sequence of `letter` previously defined, and calculates its fitness (the number of matching characters).

Now just start the evolution:

```C++
ga_search<i_ga, std_es, decltype(f)> search(prob, f);
auto result = search.run();
```

`std_es` is the standard evolution strategy (Vita supports more advanced schemes).

As you can see running the code, a small population can find, in a few generations, the correct solution.

---

The full source for this example is contained in the [examples/string_guess.cc](https://github.com/morinim/vita/blob/master/src/examples/string_guess.cc) file.

---

Further readings:

- the Hacker News [discussion](https://news.ycombinator.com/item?id=3047046)
- [string guessing doesn't work](https://github.com/morinim/documents/blob/master/ga_string_guessing/article.md) (in Python)