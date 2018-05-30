# Dev Branch Notice

If you're using the latest updates to dev branch, parts of the wiki has not been updated to include the transition from SQL to MongoDB. In the meanwhile, please use the [sql-master branch](https://github.com/synzen/Discord.RSS/tree/sql-master).


***


**Each command must start with the prefix defined in config.json.**

Whatever you're trying to customize, if it is a non-URL/number field, you can use placeholders to add the feed's information. The user must have Manage Channels permission to use the commands.

If *Input Type* is `Menu`, just typing the command is enough and it will prompt you for input. Otherwise, there is an argument that comes after the command. e.g. ~rssadd <link> with link as the input type.

## Bot Controller Commands

Bot controllers are specified through the config `controllerIds` via user IDs. See config for details.

|Command|Input Type|Description|
|-------|----------|-----------|
|setgame|Any|Change the 'game' the bot is playing. Setting it to `null` will remove the game.|
|setavatar|URL/file name|Change the bot's avatar. Limited at 2 requests/10-15 min by Discord.|
|setusername|Any|_**USE SPARINGLY!**_ Change the bot's username. Heavily limited at 2 requests/hour by Discord.|
|stats||Show current total number of users and number of guilds that the bot is in.|
|setconfig|Config Name|Change the value of certain configs, effective immediately.|
|(set/remove)override|Guild ID (enforce)|Set a specific guild's feed limit. Add `enforce` as the last argument to forcibly remove feeds according to the new limit (from oldest to newest).|
|(allow/disallow)cookies|User ID|Allow a user to use cookies as an argument to rssadd, and access to `rsscookies` command.|
|blacklist/unblacklist|Guild ID|Have the bot ignore any commands from a certain guild and remove all feeds from the guild if any exists.|
|forceremove|Link (reason)|Remove all sources from all guilds with this link with an optional reason after the link. A notification will be sent to all channels, with the reason listed if available.|


## Guild Manager Commands

For anyone with "Manage Channel" permission in the guild, or in a channel.

|Command|Input Type|Description|
|-------|-----------|----|
|rsshelp||List all the commands.|
|rssadd|Link|Add feeds for that specific channel. Can add multiple links separated by commas. Cookies are specified by enclosing them with brackets after the link and before the comma, each cookie separated by semicolons. `rssadd whatev.com [cookiekey=myvalue;something]`|
|rssremove|Menu|Remove feeds.|
|rssmessage|Menu|Set the custom text message of the feed that will be sent.|
|rssembed|Menu|Enable and set embed properties to be sent in addition to its regular message.|
|rssfilters|Menu|Add or remove filters for specific categories for a feed.|
|rssdate|Menu|Date/timezone customizations only applicable if `{date}` placeholders are used.|
|rssroles|Menu|Set role subscriptions - either global subscriptions that will mention a role every time a new article from a feed is posted, or filtered subscriptions where the role will only be mentioned with its role-specific filters. The role filters are done *after* the feed filters defined from `rssfilters` if they exist.|
|rsstest|Menu|Print out the properties for that specific RSS feed and its filter status on whether it passed (if filters exist), along with a randomly chosen feed of any age - in the defined message/embed format in config.json. This was to ease the pains of having to wait for an RSS feed to come just to see how it would look once you designed it in the config.|
|rsscookies|Menu|Set a feed's cookies when requesting links. Only usable if user has access to set cookies (either through config `"restrictCookies": false` or by adding the user ID to ./cookieAccessor.json.|
|rsswebhook|Menu|Assign a webhook to send articles instead of the bot for a feed in a particular channel.|
|rssrefresh|Menu|Make a connection attempt for a feed to be readded to its cycle after it had failed `config.feedSettings.failLimit` times.|
|rssoptions|Menu|Opens a menu for miscellaneous RSS options. Currently only 1 option - enable/disable title checking for a specific feed.|
|forceexit||If the bot is not responding to commands in a channel because it thinks there's an active menu, use this to forcibly mark a channel as inactive.|

## User Commands

Usable by anyone in guild.

|Command|Input Type|Description|
|-------|-----------|----|
|subme|Menu|Enabled/disabled by "Manage Roles" permission. Shows a list of feeds with their roles\* that can be added to the user, then add that role to the user.
|unsubme|Menu|Enabled/disabled by "Manage Roles" permission. Shows a list of feeds with their respective roles\*\* that can be removed from the user, then remove that role from the user.


\*Roles that are *beneath* the bot's role order (handled in role settings), and are subscribed to feeds.

\*\*Roles that are *beneath* the bot's role order (handled in role settings).