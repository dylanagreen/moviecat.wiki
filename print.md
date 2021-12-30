`print <year [year]> <director [director]> <writer [writer]> <top|bottom [num]>`
# Details
The `print` command will print your ranked movies. It accepts the same refinement parameters as `find`, that is:

* `year [year]` - The printing will be restricted to only movies released in the given [year].
* `director "[director]"` - The printing will be restricted to only movies directed (or co-directed) by [director]. Note that the director must be enclosed in quotation marks.
* `writer "[writer]"` - The printing will be restricted to only movies written (or co-written) by [writer]. Note that the writer must be enclosed in quotation marks.

as well as two additional refinements

* `top [num]` - The command will print the top 10 movies in this category.
* `bottom [num]` - The command will print the bottom 10 movies in this category.

You can only pass one of either top or bottom. Note also that these refinements are accepted as part of the command line input and not in a separate interface. 
# Example Operation
These refinements can be chained together. These are some `print` examples and what they print.
* `print top 10` - Print your top ten ranked movies.
* `print bottom 10 year 1985` - Print your bottom ten ranked movies that were released in the year 1985.
* `print year 1985 bottom 10` - Same as above, note that refinements are insensitive to order.
* `print year 1985 top 10 director "robert zemeckis"` - Will print the top ten ranked movies released in 1985 and directed by Robert Zemeckis. (There is only one movie that would ever fulfill this criteria, can you guess what it is?)