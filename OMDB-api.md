```
http GET http://www.omdbapi.com t=="the terminator" plot=="full" tomatoes==true -b | underscore print --color
```

outputs

```json
{
  "Title": "The Terminator",
  "Year": "1984",
  "Rated": "R",
  "Released": "26 Oct 1984",
  "Runtime": "107 min",
  "Genre": "Action, Sci-Fi",
  "Director": "James Cameron",
  "Writer": "James Cameron, Gale Anne Hurd, William Wisher Jr. (additional dialogue)",
  "Actors": "Arnold Schwarzenegger, Michael Biehn, Linda Hamilton, Paul Winfield",
  "Plot": "A cyborg is sent from the future on a deadly mission. He has to kill Sarah Connor, a young woman whose life will have a great significance in years to come. Sarah has only one protector - Kyle Reese - also sent from the future. The Terminator uses his exceptional intelligence and strength to find Sarah, but is there any way to stop the seemingly indestructible cyborg ?",
  "Language": "English, Spanish",
  "Country": "UK, USA",
  "Awards": "5 wins & 6 nominations.",
  "Poster": "http://ia.media-imdb.com/images/M/MV5BODE1MDczNTUxOV5BMl5BanBnXkFtZTcwMTA0NDQyNA@@._V1_SX300.jpg",
  "Metascore": "84",
  "imdbRating": "8.1",
  "imdbVotes": "478,116",
  "imdbID": "tt0088247",
  "Type": "movie",
  "tomatoMeter": "100",
  "tomatoImage": "certified",
  "tomatoRating": "8.7",
  "tomatoReviews": "51",
  "tomatoFresh": "51",
  "tomatoRotten": "0",
  "tomatoConsensus": "With its impressive action sequences, taut economic direction, and relentlessly fast pace, it's clear why The Terminator continues to be an influence on sci-fi and action flicks.",
  "tomatoUserMeter": "88",
  "tomatoUserRating": "3.6",
  "tomatoUserReviews": "769,098",
  "DVD": "03 Sep 1997",
  "BoxOffice": "N/A",
  "Production": "Orion Pictures Corporation",
  "Website": "http://www.terminator1.com/",
  "Response": "True"
}
```


```
http GET http://www.omdbapi.com t=="the sopranos" -b | underscore print --color
```

outputs:

```json
{
  "Title": "The Sopranos",
  "Year": "1999–2007",
  "Rated": "TV-MA",
  "Released": "10 Jan 1999",
  "Runtime": "55 min",
  "Genre": "Crime, Drama",
  "Director": "N/A",
  "Writer": "David Chase",
  "Actors": "James Gandolfini, Lorraine Bracco, Edie Falco, Michael Imperioli",
  "Plot": "New Jersey mob boss, Tony Soprano, deals with personal and professional issues in his home and business life.",
  "Language": "English, Italian, Russian",
  "Country": "USA",
  "Awards": "Won 5 Golden Globes. Another 87 wins & 222 nominations.",
  "Poster": "http://ia.media-imdb.com/images/M/MV5BMTIxMjc4NTA2Nl5BMl5BanBnXkFtZTYwNTU2MzU5._V1_SX300.jpg",
  "Metascore": "N/A",
  "imdbRating": "9.3",
  "imdbVotes": "146,328",
  "imdbID": "tt0141842",
  "Type": "series",
  "Response": "True"
}
```