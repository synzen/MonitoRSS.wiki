# THIS WIKI REFERS TO v5 (OUTDATED)

See the README for updated documentation concerning the latest versions

***

I have implemented placeholders that can be used in custom feeds. I define placeholders as phrases in the feed's content that are replaced during feed translation from the source to your Discord, which varies from feed to feed and article to article. They are usable in custom messages/embeds wherever.

Placeholders can be found with the rsstest command.

## Placeholders
|Placeholder|Description|
|-----|-----|
|{title}|Title of the article.|
|{author}|Author of the article.|
|{description}|Definition of "Description" varies from feed to feed.|
|{summary}|Definition of "Summary" varies from feed to feed.|
|{link}|Link to the article.|
|{imageX}|X replaced with a number 1-9. Sometimes feed image(s) are available - they will be shown with rsstest. Do not literally use `{imageX}`. Can't count how many times people have done this.|
|{date}|The published date of the article. Timezone can be [customized](https://github.com/synzen/Discord.RSS/wiki/Timezone), as well as its format in config.|
|{placeholder:imageX}|X replaced with a number 1-5. These are images found within title, summary, and/or the description of its article. Replace placeholder with title, summary, or description.|
|{empty}|A special placeholder only for custom messages. See below.|

Putting placeholders will add the article's respective information into the text. This can either be in the main message, or in the embed. 

## Image Fallback

Sometimes `{imageX}` or `{<placeholder>:imageX}` may not exist for some articles. In that case, you may provide image fallbacks - images that will replace the nonexistent image. To define image fallbacks, it is in the format of `{image4||image3||image2||image1||http://whatever.com/myfallbackimg.jpg}`. Fallback images can be both placeholder imageX, regular imageX, or a direct image link. Note that *direct image links cannot be used as the main image (left most position)*.


***


As a side note, the placeholders are not actually the feed article's direct properties. They often contain HTML and other unsightly things unfit to be sent as human-readable feeds, thus the bot does some "translating" to clean up the content. I've done what I can with the translation to make the placeholders, particularly `{summary}` and `{description}`, reflect the actual source if you were to go the feed's link.


---


A special placeholder, `{empty}`, can be used in a feed's custom message to make it blank, but *only* if an embed is used. If there is no embed, then the message will revert back to the default message.

---