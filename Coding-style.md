The coding style of this package follows [Hadley Wickham's R Style Guide](http://r-pkgs.had.co.nz/style.html) and is checked using the [lintr package](https://github.com/jimhester/lintr). This package covers some additions that are specific for coala.


R6 Classes
----------
Additionally, the following rules are used for R6 objects:

* class names lower case nouns separated by underscores.
* class objects are the class name followed by `_class`, e.g. `sumstat_class <- R6Class("sumstat")`.