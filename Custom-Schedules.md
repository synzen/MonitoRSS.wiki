# THIS WIKI REFERS TO v5 (OUTDATED)

Refer to https://docs.discordrss.xyz for updated documentation concerning v6

***

A custom schedule is a way to put feeds with certain specified words in their links on a separate schedule from everything else. Every schedule is defined in ./settings/schedules with whatever name you want. An example is:
```js
{
    "refreshTimeMinutes": 10,
    "keywords": [
        "firstlink.com",
        "feed43"
    ]
}
```
Keywords is an array of words that the links must include. Note that this is done with the function `<string>.includes`. This means that if you `"a"` into the keywords array, it will trigger all links that has the letter `a` in it.

Any links assigned to a custom schedule (the assignment of links to custom schedules is logged on initialization, specifying what link is assigned to what schedule) will be excluded from the default schedule. If more than one schedule's keywords matches a feed link, whichever schedule gets to it first will 'claim' it.

This was created because [feed43](http://feed43.com/) is one particular source where it heavily regulates requests to its feeds, and will ban you if you try to request more than what it allows.