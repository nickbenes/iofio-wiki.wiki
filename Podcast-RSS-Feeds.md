##Searching for a Podcast

###Request
GET https://itunes.apple.com/search?media=podcast&term=<search_term_goes_here>, e.g. https://itunes.apple.com/search?media=podcast&term=javascript

###Response
JSON object with two properties:

| Property | Description |
|----------|-------------|
| resultCount | Number; Count of results returned |
| results | Array of result objects |

Each result object has the following format. Note that iTunes treats a podcast series as both a "collection" and a "track".

| Result Key | Description | Return Values and Examples |
|------------|-------------|----------------------------|
| wrapperType | The name of the object returned by the search request. | "track" |
| kind | The kind of content returned by the search request. | "podcast" |
| artistId | UID for artist | Number, e.g. 825701899 |
| collectionId | UID for podcast | Number, e.g. 496893300 |
| trackId | UID for "track" representing podcast | Number, e.g. 496893300 |
| artistName | Readable name of artist | String, e.g. "DevChat.tv" |
| collectionName | Readable name of collection | String, e.g. "JavaScript Jabber" |
| trackName | Readable name of track | String, e.g. "JavaScript Jabber" |
| collectionCensoredName | Censored version of collectionName | String, e.g. "JavaScript Jabber" |
| trackCensoredName | Censored version of trackName | String, e.g. "JavaScript Jabber" |
| artistViewUrl | Link to artist page on iTunes | URL String, e.g. "https:// itunes.apple.com/us/artist/ devchat.tv/id825701899?mt=2&uo=4" |
| collectionViewUrl | Link to podcast series page on iTunes | URL String, e.g. "https:// itunes.apple.com/us/podcast/ javascript-jabber/id496893300?mt=2&uo=4" |
| trackViewUrl | Same as collectionViewUrl | URL String, same as collectionViewUrl |
| feedUrl | Link to actual podcast RSS feed | URL String, e.g. "http:// feeds.feedwrench.com/ JavaScriptJabber.rss" |
| artworkUrl30, 60, 100, 600 | Link to podcast artwork for various sizes | URL String, e.g. "http:// is3.mzstatic.com/image /pf/us/r30/Podcasts3/v4/f1/d4/2f/ f1d42f22-afc2-8794-0270-09f410a90fe0/ mza_4652472766743930922.30x30-50.jpg" |
| releaseDate | Date of latest podcast episode release | Date String, e.g. "2015-08-13T00:00:00Z" |
| collectionExplicitness | Explicitness of the podcast | "explicit" (explicit lyrics, possibly explicit album cover), "cleaned" (explicit lyrics "bleeped out"), "notExplicit" (no explicit lyrics); For example: "trackExplicitness":"notExplicit". |
| trackExplicitness | Same as collectionExplicitness | Same as collectionExplicitness |
| trackCount | Number of tracks available on iTunes | Number, e.g. 25 |
| country | Country of origin? | String, e.g. "USA" |
| primaryGenreName | Name of primary genre | String, e.g. "Tech News" |
| radioStationUrl | Link to iTunes Radio station | URL String, e.g. "https:// itunes.apple.com/station/idra.775261328" |
| genreIds | UIDs for podcast genres | Array of number strings, e.g. \["1448","26","1318"\] |
| genres | Names of podcast genres | Array of strings, e.g. \["Tech News","Podcasts","Technology"\] |

##Description from [iTunes](https://www.apple.com/itunes/affiliates/resources/documentation/itunes-store-web-service-search-api.html#understand)
| Result Key | Description | Returned | Return Values and Examples |
|------------|-------------|----------|-------------------------|
| wrapperType | The name of the object returned by the search request. | Y | track, collection, artist; For example: track. |
| kind | The kind of content returned by the search request. | Y | book, album, coached-audio, feature-movie, interactive- booklet, music-video, pdf, podcast, podcast-episode, software-package, song, tv- episode, artist; For example: song. |
| trackName | The name of the track, song, video, TV episode, and so on returned by the search request. | Y | \<string\>; For example: "Banana Pancakes". |
| artistName | The name of the artist returned by the search request. | Y | \<string\>; For example: "Jack Johnson". |
| collectionName | The name of the album, TV season, audiobook, and so on returned by the search request. | Y | \<string\>; For example: "In Between Dreams". |
| explicitness | The Recording Industry Association of America (RIAA) parental advisory for the content returned by the search request. For more information, click [here](http://itunes.apple.com/WebObjects/MZStore.woa/wa/parentalAdvisory). | Y | explicit (explicit lyrics, possibly explicit album cover), cleaned (explicit lyrics "bleeped out"), notExplicit (no explicit lyrics); For example: "trackExplicitness":"notExplicit". |
| censoredName | The name of the album, TV season, audiobook, and so on returned by the search request, with objectionable words *'d out. Note: Artist names are never censored. | Y | \<string\>; For example: "S**t Happens". |
| artworkUrl100, artworkUrl60 | A URL for the artwork associated with the returned media type, sized to 100x100 pixels or 60x60 pixels. | Only returned when artwork is available | \<urlString\>; For example: "http:// a1.itunes.apple.com/jp/r10/Music/ y2005/m06/d03/h05/s05.oazjtxkw.100x100-75.jpg". |
| viewURL | A URL for the content associated with the returned media type. You can click the URL to view the content in the iTunes Store. | Y | \<urlString\>; For example: "http:// itunes.apple.com/WebObjects/ MZStore.woa/wa/viewAlbum?i=68615807&id=68615813&s=1434 62". |
| previewUrl | A URL referencing the 30-second preview file for the content associated with the returned media type. . | Only returned when media type is track | \<urlString\>; For example: "http:// a392.itunes.apple.com/jp/r10/Music/ y2005/m06/d03/h05/s05.zdzqlufu.p.m4p". |
| trackTimeMillis | The returned track's time in milliseconds. | Only returned when media type is track | \<number\>; For example: 210743.
