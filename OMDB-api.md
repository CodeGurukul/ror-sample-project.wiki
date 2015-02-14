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