## CSV DATASET

We follow the [Google Prediction API convention](https://developers.google.com/prediction/docs/developer-guide?hl=it#data-format):

- NO HEADER ROW is allowed;
- only one example is allowed per line. A single example cannot contain newlines and cannot span multiple lines. Note than [CSV standard](http://en.wikipedia.org/wiki/Comma-separated_values) allows for the newline character `\n` to be part of a csv field if the field is surrounded by quotes;
- columns are separated by commas. Commas inside a quoted string aren't column delimiters;
- THE FIRST COLUMN REPRESENTS THE VALUE (numeric or string) for that example. If the first column is numeric, this model is a REGRESSION model; if the first column is a string, it's a CATEGORIZATION (i.e. classification) model. Each column must describe the same kind of information for that example;
- the column order of features in the table does not weight the results. The first feature is not weighted any more than the last;
- as a best practice, remove punctuation (other than apostrophes) from your data. This is because commas, periods and other punctuation rarely add meaning to the training data, but are treated as meaningful elements by the learning engine. For example, "end." is not matched to "end";
- **TEXT STRINGS**
    - place double quotes around all text strings;
    - text matching is case-sensitive: "wine" is different from "Wine.";
    - if a string contains a double quote, the double quote must be escaped with another double quote, for example:
    "sentence with a ""double"" quote inside";
- **NUMERIC VALUES**
    - both integer and decimal values are supported;
    - numbers in quotes without whitespace will be treated as numbers, even if they are in quotation marks. Multiple numeric values within quotation marks in the same field will be treated as a string. For example:
        - Numbers: "2", "12", "236"
        - Strings: "2 12", "a 23"
- **Test set** can have an empty output value.