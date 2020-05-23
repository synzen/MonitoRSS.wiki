# THIS WIKI REFERS TO v5 (OUTDATED)

See the README for updated documentation concerning the latest versions

***

1. **Why am I getting "Reason: Invalid feed. Be sure to first validate your feed online" for rssadd?**

A valid feed is a link containing a page with code:
![](http://i.imgur.com/aZLxhai.png)

You must find a valid RSS feed link to add (which can sometimes be found through the RSS icon ![](https://hips.hearstapps.com/pop.h-cdn.co/assets/cm/15/05/54c83d225efe2_-_feed-icon16x16.png)). You may then Google for online feed validators to check if it is a valid RSS feed.


2. **Why are no articles coming in for my feed?**

Make sure the all feed's contents and articles are publicly accessible (aka not in private forum sections)

Make sure the feed you're trying to add has the pubdate (published date) field filled out and has {date} in rsstest. If not, it will be marked as old and won't be sent. You may bypass this by disabling date checks for a specific feed in rssoptions #4.

3. **Why am I getting duplicate articles with the same title?**

The feed author may be improperly formatting the feed, causing two same articles to have the different unique identifiers (commonly guid) and thus classified as different articles. You may work around this by enabling title checks via rssoptions.

4. **Why is it sometimes crashing with `Unhandled "error" event` with code `ECONNRESET`?**

This is the library discord.js's problem. I could not get a clear answer on why the error happens and if there are any downsides to handling it thus allowing the bot to continue running. Thus I decided it was best to just let it crash. Using a process manager should simply reboot it after crashing however, so there should be minimal issues.

