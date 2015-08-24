##Top level
An RSS "feed" is an XML document with a certain [specification](http://cyber.law.harvard.edu/rss/rss.html). The wrapper always looks like this:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<rss version="2.0" xmlns:itunes="http://www.itunes.com/dtds/podcast-1.0.dtd">
  <channel>
    ...
  </channel>
</rss>
```
##Channel
###Required Channel Elements
The following are required: 

| Element | Description | Example |
|---------|-------------|---------|
| title | The name of the channel. It's how people refer to your service. If you have an HTML website that contains the same information as your RSS file, the title of your channel should be the same as the title of your website. | GoUpstate.com News Headlines |
| link | The URL to the HTML website corresponding to the channel. | http://www.goupstate.com/ |
| description | Phrase or sentence describing the channel. | The latest news from GoUpstate.com, a Spartanburg Herald-Journal Web site. |

Note that "description" may also be in a `CDATA` tag, e.g.
```xml
<description>
  <![CDATA[Weekly podcast discussion about Javascript on the front and back ends. Also discuss programming practices, coding environments, and the communities related to the technology.]]>
</description>
```

###Optional Channel Elements
The following are optional channel elements for the RSS 2.0 spec that commonly show up in podcast feeds

| Element | Description | Example |
|---------|-------------|---------|
| language | The language the channel is written in. This allows aggregators to group all Italian language sites, for example, on a single page. A list of allowable values for this element, as provided by Netscape, is here. You may also use values defined by the W3C. | en-us |
| copyright | Copyright notice for content in the channel. | Copyright 2002, Spartanburg Herald-Journal |
| managingEditor | Email address for person responsible for editorial content. | geo@herald.com (George Matesky) |
| webMaster | Email address for person responsible for technical issues relating to channel. | betty@herald.com (Betty Guernsey) |
| pubDate | The publication date for the content in the channel. For example, the New York Times publishes on a daily basis, the publication date flips once every 24 hours. That's when the pubDate of the channel changes. All date-times in RSS conform to the Date and Time Specification of RFC 822, with the exception that the year may be expressed with two characters or four characters (four preferred). | Sat, 07 Sep 2002 00:00:01 GMT |
| lastBuildDate | The last time the content of the channel changed. | Sat, 07 Sep 2002 09:42:31 GMT |
| category | Specify one or more categories that the channel belongs to. Follows the same rules as the <item>-level category element. [More info](http://cyber.law.harvard.edu/rss/rss.html#syndic8). | <category>Newspapers</category> | 
| generator | A string indicating the program used to generate the channel. | MightyInHouse Content System v2.3 |
| image | Specifies a GIF, JPEG or PNG image that can be displayed with the channel. | See "\<image\> sub-element" below. |
| item | Specifies an individual podcast episode. | See "Elements of \<item\>" below. |

###\<image\> Sub-element
The \<image\> tag has the following sub-elements:

| Element | Description | Example |
|---------|-------------|---------|
| url | The URL of a GIF, JPEG or PNG image that represents the channel. |  |
| title | Describes the image, it's used in the ALT attribute of the HTML \<img\> tag when the channel is rendered in HTML. |  |
| link | The URL of the site, when the channel is rendered, the image is a link to the site. (Note, in practice the image \<title\> and \<link\> should have the same value as the channel's \<title\> and \<link\>. |  |
| width | (OPTIONAL) Number indicating the width of the image in pixels. Max value is 144, default value is 88. | 88 |
| height | (OPTIONAL) Number indicating the height of the image in pixels. Max value is 400, default value is 31. | 31 |
| description | (OPTIONAL) Text that is included in the TITLE attribute of the link formed around the image in the HTML rendering. |  |

###iTunes Channel Elements
iTunes recommends that certain additional elements be included in the feed under the `itunes` namespace:

| Element | Description | Example |
|---------|-------------|---------|
| itunes:author | Populates the "Artist" column in iTunes. If not present, Artist defaults to \<author\> and then \<managingEditor\> |  |
| itunes:block | If this tag is present and populated with the "yes" value, then the podcast or episode will not appear in iTunes |  |
| itunes:category | Used to specify browsing category. You must also define a subcategory if one is available within your category. |  |
| itunes:image | Points to the artwork for your podcast, via the URL specified in the \<a href\> attribute. |  |
| itunes:duration | Shown in the Time column in List View on iTunes. Can be provided as a single number in seconds, or formatted as HH:MM:SS, H:MM:SS, MM:SS, or M:SS. |  |
| itunes:explicit | Indicates whether your podcast contains explicit material. The two usable values are "yes" and "clean" |  |
| itunes:isClosedCaptioned | Should be used with a "yes" value for a video podcast episode with embedded closed captioning |  |
| itunes:order | Can be used to override the default ordering of episodes on iTunes. Smaller order numbers come first, and pubDate will be used to sort in case of conflict. | "1" |
| itunes:complete | Can be included and populated with "yes" to indicate that a podcast has been completed and no further episodes will be posted. |  |
| itunes:new-feed-url | Allows you to change the URL where the RSS podcast feed is located. After adding the tag to your old feed, you should maintain the old feed for 48 hrs before retiring it. | `<itunes:new-feed-url> http:// newlocation.com/ example.rss </itunes:new-feed-url>` |
| itunes:owner | Information for the owner of the podcast, to be used for administrative communications. |  |
| itunes:subtitle | Displayed in the Description column in iTunes. Choose one that is only a few words long. |  |
| itunes:summary | Shown on the iTunes Store page for the podcast, and in a separate window if the information icon in the Description column is clicked. Can be up to 4000 characters. |  |

