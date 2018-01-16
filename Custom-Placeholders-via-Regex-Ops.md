**If you're updated past [this commit](https://github.com/synzen/Discord.RSS/commit/e45e56d8a7988fd1cd019ef44431e9dd88c79ccd) on dev branch, see [here](https://github.com/synzen/Discord.RSS/wiki/%5Bdev-branch%5D-Custom-Placeholders-via-Regex-Ops-(Improved)) for updated documentation.**

## Intro

Regular Expressions (regex) is an extremely powerful and versatile tool used to find, modify, and replace content. I have implemented the use of regex to further customize how you want your descriptions, summaries, and titles to look where you can specify your own parameters for each of the aforementioned placeholders for a specific feed.

Suppose you want to grab a specific header image link that shows up in every article, but ignore everything else in the description. Or you want to remove/modify specific text. Or you want to remove some copyright text or whatever. Regex can do this.

All regex is applied *after* the text is internally sanitized and filtered. So basically, the content you see through a test message (with [Filters Passed]: Yes) is what your regex will be working on.

## Recommendation

Before applying any regexOps, I highly recommend you test your expressions and simulate your replacements first at https://regex101.com/. Brute-testing regex can be quite frustrating without trying it first, especially if you don't know the match number.


## Usage/Syntax
Regex cannot be specified via Discord commands - you will have to modify your guild JSON profile to do so. Each regexOp is assigned a `name` key, where you will then refer to it in the profile as {placeholder:myName} where myName would be the value of the key. Placeholder is either title, summmary, or description. Ex: {title:SpecialName}.

The object "regexOps" is added to a _feed object_, and the outline is this:

```javascript
"myFeedTableName": {
    "link": "whatever.com",
    "channel": "1234",
    "regexOps": {
      "placeholder": [{
        "name": "whatever",
        "flags": "gi",
        "search": "(?:\r\n|\r|\n)",
        "replacement": {
          "type": "regex",
          "content": "",
          "matchNumber": 0
        }
      }]
    }
}
```
`"placeholder"` - Replace `placeholder` with either `summary`, `description`, or `title`.

`"name"` - Reference to what the custom placeholder will be named. If there is no name, the regexOp in question will be ignored. In this case, it would be referred to as {placeholder:whatever}.

`"search"` - The value should be your regex expression.

`"replacement"` - The value should be an object of the following keys:

* `"type"` - Must be either `"string"` or `"regex"`.
* `"content"` - For regex type, this will hold your regex expression. If string type, it will just hold your replacement string.
* `"matchNumber"` - Only required for regex type. This is the match number from your regex expression.

`"flags"` - Javascript [regex flags](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_Expressions#Advanced_searching_with_flags).


**All the keys above are necessary** (except `matchNumber` if `replacement.type` is `"string"`). The replacement content will replace *all* instances from the search.

## Chained Regex

More than one regexOp can be added for a placeholder by simply adding another regexOp object:
```javascript
"regexOps": {
    "placeholder": [{
        "name": "whatever",
        "flags": "gi",
        "search": "(?:\r\n|\r|\n)",
        "replacement": {
            "type": "string",
            "content": "\n(This will replace all new lines)",
            "matchNumber": 0
        }
    },{
        "name": "whatever",
        "flags": "gi",
        "search": "^.*",
        "replacement": {
            "type": "string",
            "content": "This sentence will replace everything in the description because of the ^.* search term! Nothing from the previous regex will remain.",
        }
    }]
}
```

**The order matters!** For each name, each regexOp is executed from top to bottom. 

## Disabling

You can temporarily disable all regexOps, add the `"disabled"` key:
```javascript
"regexOps": {
    "disabled": true,
    "flags": "gi",
    "title": [{
        "name": "whatever",
        "flags": "gi",
        "search": "(?:\r\n|\r|\n)",
        "replacement": {
            "type": "regex",
            "content": "",
            "matchNumber": 0
        }
    }],
    "description": [{
        "name": "whatever",
        "flags": "gi",
        "search": "(?:\r\n|\r|\n)",
        "replacement": {
            "type": "regex",
            "content": "",
            "matchNumber": 0
        }
    },{
        "disabled": true,
        "name": "whatever",
        "flags": "gi",
        "search": "(?:\r\n|\r|\n)",
        "replacement": {
            "type": "regex",
            "content": "",
            "matchNumber": 0
        }
    }]
}
```

To disable only one placeholder, replace `"disabled"` boolean value with an array of whatever placeholders you want disabled: `"disabled": ["description", "title"]` or `"disabled": ["title"]`

You can also disable a specific regexOp by adding `"disabled": true` as well.