***
**THIS PAGE IS OUTDATED.**
***

You may have experienced some feed links where they work fine in your browser, but the bot won't be able to connect to the feed link. This may be because the feed source requires authentication via cookies - something that can be created within a browser when connecting to the feed link. By adding a cookie to your feed, the site will be able to authenticate it is a recognized connection and will allow you to retrieve its contents.

Adding cookies is possible by adding an argument to rssadd. An example would be `~rssadd somelink.com/rss [cookieKey=cookieValue]`. The cookie key and cookie value must have `=` between them. Multiple cookies can be added by separation with semicolons (`;`). All cookies must be surrounded by brackets.

## Restricted Access

Cookie access can be restricted by setting the config value `restrictCookies` to true. Then only user IDs found in ./cookieAccessors.json may be allowed access. cookieAccessors.json is in the following format.
```js
{
    "ids": []
}
```
`"ids"` is an array of user ID strings.

Discord commands `allowcookies` and `disallowcookies` will do this automatically, with the second argument being the user ID. 

**Note that cookies can expire. It is up to you to make sure you update your cookies, otherwise the feed connection will fail once they're expired.**