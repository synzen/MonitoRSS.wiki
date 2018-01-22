In case you don't know what an Embed is, its those fancy Discord messages with a box and text inside it - something that can't be sent via regular messaging. Discord automatically creates an embed for links, such as the one below:

![](http://i.imgur.com/QDtek1N.png)

and bots can create their own:

![](http://i.imgur.com/svtnnBl.png)

An embed can normally contain [many items](https://cdn.discordapp.com/attachments/84319995256905728/252292324967710721/embed.png), however for the sake of simplicity I have left out several embed options simply because it is most likely too confusing/has no need for so many options. The embed properties that can be customized for a feed are:


|Property|Description|
|-----|-----|
|Color|Must be in [integer format](https://www.shodor.org/stella2java/rgbint.html).|
|Author Title|The text at the top of the embed.|
|Author URL|Clicking on the Author will lead to this URL.|
|Author Avatar URL|The small icon to the left of the Author Title. This will only be shown if Author Title is set.|
|Title|Subtitle of the embed under Author Title.|
|Title URL|Clicking on the Title will lead to this URL.|
|Message|The main message of the embed.|
|Footer Text|The small text at the bottom of the embed.|
|Thumbnail URL|A picture to be shown on the right side of the embed.|
|Image URL|A picture at the bottom of the embed.|


**Adding an embed will override the embed that Discord normally sends with links (see first image)**

Examples for how the embed is formatted in JSON can be found under Examples in the Table of Contents.