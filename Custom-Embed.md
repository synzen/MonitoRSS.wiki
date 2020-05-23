# THIS WIKI REFERS TO v5 (OUTDATED)

See the README for updated documentation concerning the latest versions

***

In case you don't know what an Embed is, its those fancy Discord messages with a box and text inside it - something that can't be sent via regular messaging. Discord automatically creates an embed for links, such as the one below:

![](http://i.imgur.com/QDtek1N.png)

and bots can create their own:

![](http://i.imgur.com/svtnnBl.png)

An embed can normally contain [many items](https://cdn.discordapp.com/attachments/84319995256905728/252292324967710721/embed.png), however for the sake of simplicity I have left out several embed options simply because it is most likely too confusing/has no need for so many options. The embed properties that can be customized for a feed are:


|Property|Description|
|-----|-----|
|Color|Sidebar color. Must be in [integer format](https://www.shodor.org/stella2java/rgbint.html).|
|Author Title|Title at the top.|
|Author URL|Clicking on the Author Title will lead to this URL.|
|Author Avatar URL|Avatar icon to the left of Author Title. This will only be shown if Author Title is set.|
|Title|Title under Author Title.|
|Thumbnail Image URL|Image on the right side.|
|URL|Clicking on the Title/Thumbnail will lead to this URL.|
|Image URL| Image on the bottom.|
|Message|Main message.|
|Footer Text|Bottom-most text.|
|Footer Icon URL|Icon to the left of Footer Text.|
|Timestamp|Date that is visually localized to every user.|


**Adding an embed will override the embed that Discord normally sends with links (see first image)**

Examples for how the embed is formatted in JSON can be found under Examples in the Table of Contents.

## Fields

![](https://i.imgur.com/6oC5W7h.png)

To add embed fields, add `fields` after the command rssembed. For example, `~rssembed fields`. All placeholders are valid in fields as well.