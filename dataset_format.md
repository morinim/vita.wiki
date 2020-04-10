<img align="left" src="img/csv_format.png">

## CSV DATASET

CSV dataset are [CSV standard files](https://tools.ietf.org/html/rfc4180) with some additional conventions (and minor limitations):

- only one example is allowed per line. A single example cannot contain newlines and cannot span multiple lines;
- columns are separated by commas. Commas inside a quoted string aren't column delimiters;
- when available, the label (output value) of every example is stored in a single, fixed, column. User can specify the output column (or its absence);
- if the value contained in the output column is a:

  - **number**, the model is a **REGRESSION** model;
  - **string**, we have a **CLASSIFICATION** model.

- each column must describe the same kind of information;
- the column order of features in the table does not weight the results. The first feature is not weighted any more than the last;
- **TEXT STRINGS**
    - text matching is case-sensitive: `wine` is different from `Wine`;
    - if a string contains a comma or a double quote, then the string must be enclosed in double quotes; a double quote must be escaped with another double quote, for example:
      `"sentence with a ""double"" quote inside"`;
- **NUMERIC VALUES**
    - both integer and decimal values are supported;
    - numbers in quotes without white-space will be treated as numbers, even if they are in quotation marks. Multiple numeric values within quotation marks in the same field will be treated as a string. For example:
        - Numbers: "2", " 12", "2.36"
        - Strings: "2 12", "a 23"
- **Test set** can have an empty output value.

As a best practice, remove punctuation (other than apostrophes) from your data. This is because commas, periods and other punctuation rarely add meaning to the training data, but are treated as meaningful elements by the learning engine. For example, `end.` is not matched to `end`.

<img align="left" src="img/xml_format.png">

## XRFF DATASET

The XRFF (*eXtensible attribute-Relation File Format*) is an XML-based file format used in [Weka][Weka]. The format is described in the [Weka Wiki][WekaWiki].

We extend it with the additional (non-standard) attribute `category`:

```XML
<attribute name="vehicle length" type="numeric" category="length" />
<attribute name="vehicle width" type="numeric" category="length" />
<attribute name="vehicle weight" type="numeric" category="weight" />
```

This feature is used to constrain the search (Strongly Typed Genetic Programming).

### Warning
To date we don't support compressed and sparse format XRFF files.

## References

- [dataframe](dataframe)



[Weka]: https://www.cs.waikato.ac.nz/ml/weka/
[WekaWiki]: https://waikato.github.io/weka-wiki/formats_and_processing/xrff/