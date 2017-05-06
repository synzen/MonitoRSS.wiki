# This information pertains to an update that has not yet committed. Please ignore this for now.

You may have experienced some feed links where they work fine in your browser, but the bot won't be able to connect to the feed link. This may be because the feed source requires authentication via cookies. Adding cookies is possible by adding an argument to rssadd. An example would be `~rssadd somelink.com/rss [cookieKey: cookieValue; secondkey]`. Cookie specifications must be surrounded by brackets, with each individual cookie separated by semicolons.

Cookie access can be restricted by setting the config value `restrictCookies` to true. Then only user IDs found in ./cookieAccessors.json may be allowed access. cookieAccessors.json is in the following format.
```js
{
    "ids": []
}
```
`ids` is an array of strings.

Discord commands `allowcookies` and `disallowcookies` will do this automatically, with the second argument being the user ID. 

**Note that cookies can expire. It is up to you to make sure you update your cookies, otherwise the feed connection will fail once they're expired.**