Filters can be added to control what feeds get sent to Discord. There are four categories for which filters can be applied to: Title, Description, Summary, Author and Tag (AKA categories, set by feed author). 

I repeat - categories are things set by the feed author, and not by you. Setting a filter to a category that does not exist/is not identified by rsstest will cause all articles of the feed to fail the filter.

```javascript
"myFeedTableName": {
    "link": "http://somewebsite.com/rss/",
    "channel": "12345",
    "message": "My Message here!",
    "filters": {
        "Title": ["Title Filter Here!", "another one~"],
        "Description": ["Description Filter!"],
        "Summary": ["Summary Filter Here!"],
        "Author": ["Author Filter!"]
    }
}
```

The filters are essentially "OR" filters, and are *case insensitive*. This meaning that if *any* of the words defined in the filters are found in the feed in their respective categories, then it will pass the filter and be sent to Discord.

## Modifiers

Add modifiers in front of words to change their behavior.

`~` - Broad modifier where if the word is found *anywhere* in the property it will pass (including inside words). Use `\~` to escape the tilde.

`!` - NOT modifier to negate what it normally does, and is essentially a blacklist. This will take priority over everything. Like the broad search, you may escape it by `\!` to interpret it as a normal exclamation mark.

`!~` - The negation of the broad modifier.

## Examples

Example filter words and their respective example contents to be searched for the filters are found below. BLOCKED means the article won't be sent with that content for that filter.

#### Filter: `test`

"Testing here" - BLOCKED

"Protest" - BLOCKED

"Test Me" - PASSED

#### Filter: `~test`

"Testing here" - PASSED

"Protest" - PASSED

"Test Me" - PASSED


#### Filter: `!test`

"Testing here" - PASSED

"Protest" - PASSED

"Test Me" - BLOCKED

#### Filter: `!~test`

"Testing here" - BLOCKED

"Protest" - BLOCKED

"Test Me" - BLOCKED

#### Filter: `test` `another`

"Testing here" - BLOCKED

"Protest Another" - PASSED

"Test Me" - PASSED

#### Filters: `!test`, `~her`

"Her Message" - PASSED

"Her Test" - BLOCKED

"Test Her" - BLOCKED

"Test Me" - BLOCKED