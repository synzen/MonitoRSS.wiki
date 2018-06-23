***
**THIS FEATURE IS NOT FINALIZED. BEHAVIOR MAY BE UNEXPECTED**
***


Custom comparisons can be used to compare other article properties that are not normally used to determine whether an article is marked "new" or "old". This check is done *only* if it's been determined by all other checks that it is an old article that won't be sent. If it passes all custom comparisons that you define, then it will pass. To add custom comparisons:


```json
"name" : "guild name", 
"id" : "987654321", 
"sources" : {
    "feed_identifier" : {
        "title" : "some title", 
        "link" : "https://somefeed.com/feed.xml", 
        "channel" : "12345", 
        "message" : "📰  |  **{title}**\n\n{description}\n\n{subscriptions}"
        "customComparisons" : [
            "description"
        ], 
    }
}, 
```

This will mean that it will also compare the description of the article, if it exists, to see if it should be marked as new only if all the other default comparison checks have marked it as old.