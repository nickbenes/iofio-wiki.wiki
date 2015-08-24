##Searching for a Podcast

###Request
GET https://itunes.apple.com/search?media=podcast&term=<search_term_goes_here>, e.g. https://itunes.apple.com/search?media=podcast&term=javascript

###Response
| Result Key | Description | Returned | Return Values | Examples |
|------------|-------------|----------|---------------|----------|
| wrapperType | The name of the object returned by the search request. | Y | track, collection, artist | For example: track. |
| \*explicitness | The Recording Industry Association of America (RIAA) parental advisory for the content returned by the search request. For more information, click [here](http://itunes.apple.com/WebObjects/MZStore.woa/wa/parentalAdvisory). | Y | explicit (explicit lyrics, possibly explicit album cover), cleaned (explicit lyrics "bleeped out"), notExplicit (no explicit lyrics) | For example: "trackExplicitness":"notExplicit". |
| kind | The kind of content returned by the search request. | Y | book, album, coached-audio, feature-movie, interactive- booklet, music-video, pdf podcast, podcast-episode, software-package, song, tv- episode, artist | For example: song. |
| trackName | The name of the track, song, video, TV episode, and so on returned by the search request. | Y | <string> | For example: "Banana Pancakes". |
| artistName | The name of the artist returned by the search request. | Y | <string> | For example: "Jack Johnson". |
| collectionName | The name of the album, TV season, audiobook, and so on returned by the search request. | Y | <string> | For example: "In Between Dreams". |
| \*censoredName | The name of the album, TV season, audiobook, and so on returned by the search request, with objectionable words *'d out. Note: Artist names are never censored. | Y | <string> | For example: "S**t Happens". |
| artworkUrl100, artworkUrl60 | A URL for the artwork associated with the returned media type, sized to 100x100 pixels or 60x60 pixels. | Only returned when artwork is available | <urlString> | For example: "http:// a1.itunes.apple.com/jp/r10/Music/ y2005/m06/d03/h05/ s05.oazjtxkw.100x100-75.jpg". |
| \*viewURL | A URL for the content associated with the returned media type. You can click the URL to view the content in the iTunes Store. | Y | <urlString> | For example: "http:// itunes.apple.com/WebObjects/ MZStore.woa/wa/viewAlbum? i=68615807&id=68615813&s=1434 62". |
| previewUrl | A URL referencing the 30-second preview file for the content associated with the returned media type. . | Only returned when media type is track | <urlString> | For example: "http:// a392.itunes.apple.com/jp/r10/ Music/y2005/m06/d03/h05/s05.zdzqlufu.p.m4p". |
| trackTimeMillis | The returned track's time in milliseconds. | Only returned when media type is track | <number> | For example: 210743.
