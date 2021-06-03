Here are some preliminary guidelines for contributors:

* All original data should be downloaded from a URI. Data that does not have a URI should be hosted somewhere. We can  host it on the [carob dataverse](https://dataverse.harvard.edu/dataverse/carob/).

* Each original datasets gets its own script. The script file should be `<uri>.R`  where <`uri`> is a normalized URI (see example scripts). 

* Carob scripts download and re-organize the data and write the clean data.

* Test your script with `carobiner::run_carob`. This function checks the variable names and controlled vocabulary used

* Note that the data are organized by large groups (to be further developed).

* You should use standard variable names if available, and express all data in standard units. See the `.csv` files in the `terms` folder. 

* R coding style: We rely as much as we can on base R, and try to keep packages dependencies low. While we may use some functions from e.g. `dplyr` and `stringr`, we otherwise avoid the tidyverse dialect. We do not use `%>%`. You can use `|>` but only sparingly, never use more than 2 in one statement.
