## CSV DATASET

Essentially the [CSV standard](https://tools.ietf.org/html/rfc4180) with some additional conventions (and minor limitations):

- only one example is allowed per line. A single example cannot contain newlines and cannot span multiple lines;
- columns are separated by commas. Commas inside a quoted string aren't column delimiters;
- the label (output value) of every example is stored in a single, fixed, column. User can specify the output column;
- if the value contained in the output column is a:
  - **number**, this model is a **REGRESSION** model;
  - **string**, we have a CATEGORIZATION (i.e. classification) model.

  Each column must describe the same kind of information for that example;
- the column order of features in the table does not weight the results. The first feature is not weighted any more than the last;
- **TEXT STRINGS**
    - place double quotes around all text strings;
    - text matching is case-sensitive: "wine" is different from "Wine";
    - if a string contains a double quote, the double quote must be escaped with another double quote, for example:
    "sentence with a ""double"" quote inside";
- **NUMERIC VALUES**
    - both integer and decimal values are supported;
    - numbers in quotes without whitespace will be treated as numbers, even if they are in quotation marks. Multiple numeric values within quotation marks in the same field will be treated as a string. For example:
        - Numbers: "2", "12", "236"
        - Strings: "2 12", "a 23"
- **Test set** can have an empty output value.

As a best practice, remove punctuation (other than apostrophes) from your data. This is because commas, periods and other punctuation rarely add meaning to the training data, but are treated as meaningful elements by the learning engine. For example, "end." is not matched to "end".
