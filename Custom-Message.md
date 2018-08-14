```javascript
"feed_identifier": {
    "title": "some title",
    "link": "http://somewebsite.com/rss/",
    "channel": "12345",
    "message": "My Message here!"
}
```

The main message of the feed can be edited through Discord with the command `rssmessage`. Whatever you type into Discord will be directly copied into the guild profile "message" property. If directly editing the profile, do NOT hit go to a new line by hitting enter, use `\n` instead.

Regular [Markdown formatting](https://support.discordapp.com/hc/en-us/articles/210298617-Markdown-Text-101-Chat-Formatting-Bold-Italic-Underline-) is possible wherever Discord allows, and of course placeholder use is supported.

`"message": "{date}\nA new feed has arrived!\n\n**{title}**\n{description}"`

If you want to add links to your feed but do not want the embed that Discord creates, such as the one in the image below:
![](https://camo.githubusercontent.com/2a06814644dfa5390ff2bdffc60dbf6b3d59cc15/687474703a2f2f692e696d6775722e636f6d2f514474656b314e2e706e67)

Add `<` and `>` around your link. This applies for both direct profile editing, and through `rssmessage`.