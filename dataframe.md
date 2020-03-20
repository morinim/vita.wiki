*Structurally* a `dataframe` is a 2D data structure with columns of potentially different types. You can think of it like a spreadsheet or a SQL table. 

*Functionally* it recalls the corresponding [pandas](https://pandas.pydata.org/) object but:

1. allows just a subset of the operations of the Python Pandas Dataframe. `vita::dataframe` covers the typical use case scenarios and is not intended as a replacement for other tools which allows extensive data preprocessing;
2. since it must support symbolic regression / supervised learning classification tasks, it automatically splits the examples in *features* (input) and *labels* (output);
3. adopts more fine grained data types: i.e. not just `double` but **possibly** multiple categories (`category_t`) that are subset of `double` (`domain_t`). This is required for Strong Typed Genetic Programming where `3 km/h` must not be mixed with `4 Kg`.

   In simple cases there is only one category for each domain.

## Essential basic functionality

### Columns

To access information about the column structure, use the `columns()` member function:

```C++
std::cout << "Name of the first column: " << d.columns()[0].name
          << "Category of the first column: " << d.columns()[0].category_id << '\n';
```