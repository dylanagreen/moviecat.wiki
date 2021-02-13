Welcome to the moviecat wiki!
This wiki is where I will detail the operation of moviecat and how the UI works and operates. Basically, this will be your tutorial.

## Startup

moviecat requires a few database files from imdb in order to populate the movie database. The following three files are required to be in the same directory as the moviecat binary. My hope is that in future versions of moviecat the program will download these on its own, but before then you must download them manually from here: https://datasets.imdbws.com/. You will need the following three files:
1. `title.basics.tsv.gz` - Contains the release dates and titles of movies.
2. `title.crew.tsv.gz` - Contains the crew members that contributed to each movies.
3. `name.basics.tsv.gz` - Contains the details on each crew member in the database, namely, their names. 


# Commands
* [`print`](https://github.com/dylanagreen/moviecat/wiki/print) - Print your ranked movies.
* [`find`](https://github.com/dylanagreen/moviecat/wiki/find) - Find a movie in the database.
* [`rank`](https://github.com/dylanagreen/moviecat/wiki/rank) - Rank a movie.