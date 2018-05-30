**Each command must start with the prefix defined in config.json.**

Whatever you're trying to customize, if it is a non-URL/number field, you can use placeholders to add the feed's information. The user must have Manage Channels permission to use the commands.

#### Argument Definitions

`*` - Add anything.

`(content1/content2)` - Use either `content1` or `content2`.

`content` - Add `content` after the command.

`[content]` - Same as above, but optional.

`<content>` - Replace `content` with the information requested.



## Bot Controller Commands

Bot controllers are specified through the config `controllerIds` via user IDs. See config for details.

|Command|Arguments|Description|
|-------|----------|-----------|
|setgame|*|Change the 'game' the bot is playing. Setting it to `null` will remove the game.|
|setavatar|<url/file name>|Change the bot's avatar. Limited at 2 requests/10-15 min by Discord.|
|setusername|*|_**USE SPARINGLY!**_ Change the bot's username. Heavily limited at 2 requests/hour by Discord.|
|setconfig|<config name>|Change the value of certain configs, effective immediately.|
|(set/remove)override|<guild id> (enforce)|Set a specific guild's feed limit. Add `enforce` as the last argument to forcibly remove feeds according to the new limit (from oldest to newest).|
|blacklist/unblacklist|<guild id>|Have the bot ignore any commands from a certain guild and remove all feeds from the guild if any exists.|
|restore|\<guild id\>|Restore a guild's profile from an attached JSON file (created by the Guild Manager command rssbackup).|
|forceremove|<link> [\<reason\>]|Remove all sources from all guilds with this link with an optional reason after the link. A notification will be sent to all channels, with the reason listed if available.|


## Guild Manager Commands

For anyone with "Manage Channel" permission in the guild, or in a channel.

|Command|Arguments|Description|
|-------|-----------|----|
|rsshelp||List all the commands.|
|rssbackup||Backup the server's profile into an attached JSON file.|
|rssadd|<link>|Add feeds for that specific channel. Can add multiple links separated by `>`. Cookies are specified by enclosing them with brackets after the link and before `>`, each cookie separated by semicolons. `rssadd whatev.com [cookiekey=myvalue;something]`|
|rssremove||Opens a menu to remove feeds.|
|rssmessage||Opens a menu to set the custom text message of the feed that will be sent.|
|rssembed|[fields]|Opens a menu to set embed properties to be sent in addition to its regular message. Add fields as an argument to add/remove embed fields.|
|rssfilters||Opens a menu to add or remove filters for specific categories for a feed.|
|rssdate||Opens a menu for date/timezone customizations only applicable if `{date}` placeholders are used.|
|rssroles||Opens a menu to set role subscriptions - either global subscriptions that will mention a role every time a new article from a feed is posted, or filtered subscriptions where the role will only be mentioned with its role-specific filters. The role filters are done *after* the feed filters defined from `rssfilters` if they exist.|
|rsstest||Opens a menu to print out the properties for a specific RSS feed and its filter status on whether it passed (if filters exist), along with a randomly chosen feed of any age - in the defined message/embed format in config.json. This was to ease the pains of having to wait for an RSS feed to come just to see how it would look once you designed it in the config.|
|rsscookies||Opens a menu to set a feed's cookies when requesting links.|
|rsswebhook||Assign a webhook to send articles instead of the bot for a feed in a particular channel.|
|rssrefresh||Opens a menu to make a connection attempt for a feed to be readded to its cycle after it had failed `config.feedSettings.failLimit` times.|
|rsssplit||Open a menu to customize message splitting settings for messages that exceed the character limit.|
|rssclone|\<properties\>|Clone a feed's settings to other feed(s). Use command without arguments to see available properties.|
|rssoptions||Opens a menu for miscellaneous RSS options. Currently only 1 option - enable/disable title checking for a specific feed.|
|rssstats||Show performance information/general stats on the bot gathered during its lifetime.|
|forceexit||If the bot is not responding to commands in a channel because it thinks there's an active menu, use this to forcibly mark a channel as inactive.|

## User Commands

Usable by anyone in guild.

|Command|Arguments|Description|
|-------|-----------|----|
|subme|<role name/mention>|Enabled/disabled by "Manage Roles" permission. Shows a list of feeds with their roles\* that can be added to the user. Add the role name/mention to add the role.
|unsubme|<role name/mention>|Enabled/disabled by "Manage Roles" permission. Shows a list of feeds with their respective roles\*\* that can be removed from the user. Add the role name/mention to remove that role from the user.


\*Roles that are *beneath* the bot's role order (handled in role settings), and are subscribed to feeds.

\*\*Roles that are *beneath* the bot's role order (handled in role settings).