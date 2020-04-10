*Structurally* a `dataframe` is a 2D data structure with columns of potentially different types. You can think of it like a spreadsheet or a SQL table. 

*Functionally* it recalls the corresponding [pandas](https://pandas.pydata.org/) object but:

1. allows just a subset of the operations of the Python Pandas Dataframe. `vita::dataframe` covers the basic use case scenarios and isn't intended as a replacement for other tools which allows extensive data pre-processing;
2. automatically splits the examples in *features* (input) and *labels* (since it must support symbolic regression / supervised learning classification tasks);
3. adopts more fine grained data types: i.e. not just `double` but **possibly** multiple categories (`category_t`) that are subset of `double` (`domain_t`). This is required for [Strong Typed Genetic Programming](https://dl.acm.org/doi/10.1162/evco.1995.3.2.199) where `3 km/h` must not be mixed with `4 Kg`.

   In simple cases there is only one category for each domain;
4. is more *row oriented* (whereas Pandas Dataframe is quite column oriented).

## Basic functionality

### Import data (CSV)

```C++
std::istringstream dataset(R"(
   A,   B, C,    D
"a0", 0.0, 0, "d0" 
"a1", 0.1, 1, "d1"
...
)");

dataframe d;

dataframe::params p;
p.has_header = true;
p.output_index = 2;

d.read_csv(dataset, p);
```

and now:

```C++
d.columns[0].name == "C"
d.columns[1].name == "A"
d.columns[2].name == "B"
d.columns[2].name == "D"
```

The output column is shifted to the first position (column `0`). To access label (output value) / features (input values):

```C++
std::cout << "Label of the first example is: " << lexical_cast<double>(d.front().output)
          << "\nFeatures are:\n"
          << "A: " << lexical_cast<std::string>(d.front().input[0])
          << "B: " << lexical_cast<double>(     d.front().input[1])
          << "D: " << lexical_cast<std::string>(d.front().input[2]) << '\n';
```

### Columns

To access information about the column structure, use the `columns` member function:

```C++
std::cout << "Name of the first column: " << d.columns[0].name
          << "Category of the first column: " << d.columns[0].category_id << '\n';

std::cout << "There are " << d.columns.size() << " columns\n";
```