With filtered formats, you're able to set specific message/embed formats to specially specified filters. For example, if you have a feed that tracks all the replies in a forum thread, you're able to set filters that can select certain replies and set a separate message format for them. The format to specify filtered formats is as follows (in a guild profile):


```json
"sources" : {
    "feed_identifier" : {
        "title" : "some forum thread", 
        "link" : "https://someforum.com/somethread.xml", 
        "channel" : "123456789", 
        "message": "A casual person has replied on this thread",
        "filteredFormats" : [
            {
                "filters" : {
                    "author" : [
                        "SomeImportantPersonsName"
                    ]
                }, 
                "message" : "Begone casuals! A very important person has replied!",
                "embedMessage": {
                    "properties": {
                        "title": "Alert!"
                    } 
                }
            }
        ]
    }
}
```

In the above example, a forum post will normally use the format set for that feed (that is, "A casual person has replied on this thread"). But if SomeImportantPersonsName suddenly replies, the `message` and `embedMessage` for that filteredFormat will replace the aforementioned format.

  * If no `embedMessage` is defined in a filtered format, there will be no embed for the articles that passes that filtered format's filters. To copy the original embed, simply set `"embedMessage": true`.
  * If no `message` is defined in a filtered format, it will use the feed's custom message. If a custom message for the feed doesn't exist, it will use `config.feeds.defaultMessage`.

### Multiple Filtered Formats

Simply add another object to the array like so:

```json
        "filteredFormats" : [
            {
                "priority": 3,
                "filters" : {
                    "Author" : [
                        "SomeImportantPersonsName"
                    ]
                }, 
                "message" : "Begone casuals! A very important person has replied!",
                "embedMessage": {
                    "properties": {
                        "title": "Alert!"
                    } 
                }
            },
            {
                "priority": 2,
                "filters" : {
                    "Author" : [
                        "~ImportantPersonsName"
                    ]
                }, 
                "message" : "Another important person has replied!"
            }
        ]
```

#### Resolving Multiple Filter Matches with Priorities

Note that the second filtered format may conflict with the first one, resulting in the filters for both filtered formats passing. To resolve this, you should set a `priority` number greater or equal to 0. In this case, since the first format has a higher priority, the first format will be selected.

Note that if no priorities are set and more than one filtered format is matched, it will use none of the filtered formats and instead fall back to either feed's message if it exists or `config.feeds.defaultMessage`.