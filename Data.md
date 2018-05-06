## Prepare Your Input Data
<img src="https://github.com/htpmod/HTPmod-shinyApp/wiki/images/input_data.png" width="100%" alt="Input Data">
HTPmod accepts the simplest tables files (with rows as individuals and columns as features; the header line is required) as the only input. In the modules of "predMod" and "htpdVis", HTPmod automatically determine the column types according their contents: columns containing non numeric values are considered as either annotation for individuals (in grey) or categorical features (in orange). Categorical class columns can be either used for color schema purpose in plots or the output feature in the classification analysis. Users need to convert numeric categorical features into non-numeric values if input files containing numeric values for categorical purposes. For example, if the categorical values are 1, 2, 3, ..., you may change these values to C1, C2, C3, ... and so on.

## Format of Input Data
Input data can be separated by comma, semicolon, or tab. Field names may contain blanks. 

## Examples
In each of the three modules, we provide several example data sets for demonstration purpose. Users may refer to these example data sets to prepare their own data files. 