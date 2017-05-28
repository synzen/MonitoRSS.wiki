I have implemented placeholders that can be used in custom feeds. I define placeholders as phrases in the feed's content that are replaced during feed translation from the source to your Discord, which varies from feed to feed and article to article. They are usable in custom messages/embeds wherever.

|Placeholder|Description|
|-----|-----|
|{title}|Title of the article.|
|{author}|Author of the article.|
|{description}|Definition of "Description" varies from feed to feed.|
|{summary}|Definition of "Summary" varies from feed to feed.|
|{link}|Link to the article.|
|{imageX}|X replaced with a number 1-9. Sometimes feed image(s) are available - they will be shown with rsstest.|
|{date}|The published date of the article. Timezone can be [customized](https://github.com/synzen/Discord.RSS/wiki/Timezone), as well as its format in config.|
|{empty}|A special placeholder only for custom messages. See below.|



Putting placeholders will add the article's respective information into the text. This can either be in the main message, or in the embed. 

As a side note, the placeholders are not actually the feed article's direct properties. They often contain HTML and other unsightly things unfit to be sent as human-readable feeds, thus the bot does some "translating" to clean up the content. I've done what I can with the translation to make the placeholders, particularly {summary} and {description}, reflect the actual source if you were to go the feed's link.


---


A special placeholder, `{empty}`, can be used in a feed's custom message to make it blank, but *only* if an embed is used. If there is no embed, then the message will convert back to the default message.

---