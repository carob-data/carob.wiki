Here are some preliminary guidelines for contributors:

* Anyone is welcome to contribute via a pull request. Before creating a pull request, make sure that your forked is synced, and that there are no conflicts.

* To contribute to Carob you need to install the carobiner R package. You can do that with `remotes::install_github("reagro/carobiner")`

* All original data should be downloaded from a URI. Data that does not have a URI should be hosted somewhere. We can host it on the [carob dataverse](https://dataverse.harvard.edu/dataverse/carob/). We can make exceptions for especially valuable datasets that cannot be (easily) downloaded directly.

* Each original dataset gets its own script. The script file should be `<uri>.R`  where <`uri`> is a normalized URI. 

* Scripts and data are grouped by domain. Current groups are "fertilizer", "crop_cuts", "maize_trials", "rice_trials" and "wheat_trials", with more to follow.

* Carob scripts download and re-organize the data and save the cleaned data. See [template.R](https://github.com/reagro/carob/blob/master/template.R) for the minimal structure.

* Test your script. The last line in a script should always be `carobiner::write_files`. This function checks whether you are using the controlled vocabulary, among other things. Fix any errors or warnings to the extent possible (without guessing things you do not know or suppressing warnings). It is OK to leave some warnings if you believe they cannot be fixed by you (perhaps because the controlled vocabulary needs to be expanded).

* Apart from the standard variable names you also need to express all data in standard units. See the `.csv` files in the [terms](https://github.com/reagro/carob/tree/master/terms) folder; especially [records.csv](https://github.com/reagro/carob/blob/master/terms/records.csv). 

* R coding style: 
   - We rely as much as we can on base R to keep code simple and dependencies low. 
   - While we may use some functions from e.g. `dplyr` and `stringr`, we otherwise avoid the tidyverse dialect.
   - To make it easy to read and debug code, avoid or sparingly use `|>`. Never use more than 2 in one statement.
   - Avoid nesting function calls. Do not nest more than 2 function calls.
   - For example, instead of nested `ifelse` calls, use `match` or `merge`
   - When using `ifelse` do not use a default last condition for a known case (unless it is obvious). Instead, use `NA` as the default for all other, unexpected, conditions)
   - Comment your code. Comments start on the line above the code that is commented on (not on the same line)

* check character variables for spelling variations (use `unique` and `table`) and standardize. You can use `carobiner::fix_name` in some cases.

* make sure that variables that should be numeric are not stored as text

* some variables such as `crop` and `fertilizer_type` have controlled vocabularies that you need to use (or suggest adding additional terms). If there are multiple values (e.g. two crops or fertilizer types), separate these with a semi-colon and a space (`; `). 

* store dates as text after first creating dates (`as.character(as.Date(x))`) so that they are in a standard format. You can also store years (e.g., "2023" or year-months such as "2023-06" if that is all the information that is available.

* It is expected that there is variation between data sets; they do not all have the same variables. But all records should have 
   - crop name 
   - crop yield
   - location coordinates 

* Do not guess values to make things work (e.g. because a value is required, or because it needs to match a vocabulary). Instead, submit the script with warnings/errors so that we can discuss the best way to handle these.

* If you get values from e.g. a related publication, or because of your reasoning, document that by commenting in the script.

* This project is under active development. To stay current, you should frequently pull this repo and update the `carobiner` package.
