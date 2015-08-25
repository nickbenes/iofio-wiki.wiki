##Top level
An RSS "feed" is an XML document with a certain [specification](http://cyber.law.harvard.edu/rss/rss.html). The wrapper always looks like this:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<rss version="2.0" xmlns:itunes="http://www.itunes.com/dtds/podcast-1.0.dtd">
  <channel>
    ...
    <item>
      ...
    </item>
    <item>
      ...
    </item>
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
| itunes:author | Populates the "Artist" column in iTunes. If not present, Artist defaults to \<author\> and then \<managingEditor\> | DevChat.tv |
| itunes:block | If this tag is present and populated with the "yes" value, then the podcast or episode will not appear in iTunes | yes |
| itunes:category | Used to specify browsing category. You must also define a subcategory if one is available within your category. | `<itunes:category text="Education"> <itunes:category text="Training" /> </itunes:category>` |
| itunes:image | Points to the artwork for your podcast, via the URL specified in the \<a href\> attribute. | `<itunes:image href="https:// s3.amazonaws.com/ devchat.tv/ javascript_jabber_thumb.jpg" />` |
| itunes:explicit | Indicates whether your podcast contains explicit material. The two usable values are "yes" and "clean" | explicit |
| itunes:complete | Can be included and populated with "yes" to indicate that a podcast has been completed and no further episodes will be posted. | yes |
| itunes:new-feed-url | Allows you to change the URL where the RSS podcast feed is located. After adding the tag to your old feed, you should maintain the old feed for 48 hrs before retiring it. | `<itunes:new-feed-url> http:// newlocation.com/ example.rss </itunes:new-feed-url>` |
| itunes:owner | Information for the owner of the podcast, to be used for administrative communications. | `<itunes:owner> <itunes:name> Charles Max Wood </itunes:name> <itunes:email> chuck@devchat.tv </itunes:email> </itunes:owner>` |
| itunes:subtitle | Displayed in the Description column in iTunes. Choose one that is only a few words long. | Your Prototype for Great Code |
| itunes:summary | Shown on the iTunes Store page for the podcast, and in a separate window if the information icon in the Description column is clicked. Can be up to 4000 characters. | `<itunes:summary> <![CDATA[Weekly podcast discussion about Javascript on the front and back ends. Also discuss programming practices, coding environments, and the communities related to the technology.]]> </itunes:summary>` |

##Item
###RSS 2.0 Item Elements
All item elements are optional, but at least one of title or description must be present 

| Element | Description | Example |
|---------|-------------|---------|
| title | The title of the item. | Venice Film Festival Tries to Quit Sinking |
| link | The URL of the item. | http://nytimes.com/2004/12/07FEST.html |
| description | The item synopsis. **Show notes often go here.** | Some of the most heated chatter at the Venice Film Festival this week was about the way that the arrival of the stars at the Palazzo del Cinema was being staged. |
| author | Email address of the author of the item. |  |
| category | Includes the item in one or more categories. |  | 
| comments | URL of a page for comments relating to the item. | http:// www.myblog.org/ cgi-local/mt/ mt-comments.cgi? entry_id=290 |
| enclosure | Describes a media object that is attached to the item. It has three required attributes. url says where the enclosure is located, length says how big it is in bytes, and type says what its type is, a standard MIME type. | `<enclosure url="http:// www.scripting.com/mp3s/ weatherReportSuite.mp3" length="12216320" type="audio/mpeg" />` | 
| guid | A string that uniquely identifies the item. | `<guid isPermalink="false"> 393e70df-f782-46a9-a7ea-050eda7dae4b </guid>` |
| pubDate | Indicates when the item was published. | Sun, 19 May 2002 15:21:36 GMT |
| source | The RSS channel that the item came from. It has one required attribute, url, which links to the XML version of the source. | `<source url="http:// www.tomalak.org/ links2.xml"> Tomalak's Realm </source>` | 

For `enclosure`, the following `type` values should be used:

File Type | MIME Type
----------|----------
MP3 | audio/mpeg
M4A | audio/x-m4a
MP4 | video/mp4
M4V | video/x-m4v
MOV | video/quicktime
PDF | application/pdf
EPUB | document/x-epub

###iTunes Item Elements
iTunes recommends that certain additional elements be included in the feed under the `itunes` namespace:

| Element | Description | Example |
|---------|-------------|---------|
| itunes:author | Populates the "Artist" column in iTunes. If not present, Artist defaults to \<author\> and then \<managingEditor\> |  |
| itunes:block | If this tag is present and populated with the "yes" value, then the podcast or episode will not appear in iTunes |  |
| itunes:image | Points to the artwork for your podcast, via the URL specified in the \<a href\> attribute. |  |
| itunes:duration | Shown in the Time column in List View on iTunes. Can be provided as a single number in seconds, or formatted as HH:MM:SS, H:MM:SS, MM:SS, or M:SS. | `<itunes:duration> 47:25 </itunes:duration>` |
| itunes:explicit | Indicates whether your podcast contains explicit material. The two usable values are "yes" and "clean" | clean |
| itunes:isClosedCaptioned | Should be used with a "yes" value for a video podcast episode with embedded closed captioning | yes |
| itunes:order | Can be used to override the default ordering of episodes on iTunes. Smaller order numbers come first, and pubDate will be used to sort in case of conflict. | 1 |
| itunes:subtitle | Displayed in the Description column in iTunes. Choose one that is only a few words long. |  |
| itunes:summary | Shown on the iTunes Store page for the podcast, and in a separate window if the information icon in the Description column is clicked. Can be up to 4000 characters. Show notes can go here. |  |
