The `find` command will find a movie given the name you pass in. It will search for the movie by comparing the name to the ones in its database. It will not correct for spelling errors, but if you pass a partial title it will return all titles that contain the substring you passed in.

After passing the name of the movie you are provided the option of refining your search by the given options.

* `year [year]` - The search will restrict its search to only movies released in the given [year]. For example `year 1985` will only search for movies released in 1985.
* `director "[director]"` - The search will restrict its search to only movies directed (or co-directed) by [director]. Note that the director must be enclosed in quotation marks.
* `writer "[writer]"` - The search will restrict its search to only movies written (or co-written) by [writer]. Note that the writer must be enclosed in quotation marks.