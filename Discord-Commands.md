# THIS WIKI REFERS TO v5 (OUTDATED)

Refer to https://docs.discordrss.xyz for updated documentation concerning v6

***

**Each command must start with the prefix defined in config.json.**

Whatever you're trying to customize, if it is a non-URL/number field, you can use placeholders to add the feed's information. The user must have Manage Channels permission to use the commands.

#### Argument Definitions

`*` - Add anything.

`content` - Add `content` after the command.

`[content]` - Same as above, but optional.

`<content>` - Replace `content` with the information requested.



## Bot Controller Commands

Bot controllers are specified through the config `controllerIds` via user IDs. See config for details.

|Command|Arguments|Description|
|-------|----------|-----------|
|setgame|*|Change the 'game' the bot is playing. Setting it to `null` will remove the game. Rate limited by Discord.|
|setavatar|<url/file name>|Change the bot's avatar. Rate limited at 2 requests/10-15 min by Discord.|
|setusername|*|_**USE SPARINGLY!**_ Change the bot's username. Heavily rate limited at 2 requests/hour by Discord.|
|blacklist/unblacklist|<guild id>|Have the bot ignore any commands from a certain guild and remove all feeds from the guild if any exists.|
|setstatus|\<status\>|Change the bot's status. Must be `"online"`, `"idle"`, `"invisible"`, or `"dnd"` (case sensitive).|
|restore|\<guild id\>|Restore a guild's from an attached JSON file (created by the Guild Manager command rssbackup). **You must attach the guild's JSON file alongside this command. Attach the file first, then type the command in the popup box.**|
|dbbackup||`mongodump` the relevant database collections. Will only work if MongoDB is used, and is hosted locally. Exports out to settings/dbbackup.|
|dbrestore||`mongorestore` the collections in settings/dbbackup. Will only work if MongoDB is used.|
|listguilds||Attach a file listing all the guilds the bot is in, sorted by number of members.|
|showtrace|`1` or `0`|Show full error stack traces.|


## Guild Manager Commands

For anyone with "Manage Channel" permission in the guild, or in a channel.

|Command|Arguments|Description|
|-------|-----------|----|
|rsshelp||List all the commands.|
|rssbackup||Backup the server's profile into an attached JSON file. To restore it, you must be a controller and use the `restore` controller command.|
|rssadd|<link>|Add feeds for that specific channel. Can add multiple links separated by `>`.|
|rssremove||Opens a menu to remove feeds.|
|rssmessage||Opens a menu to set the custom text message of the feed that will be sent.|
|rssembed|[fields]|Opens a menu to set embed properties to be sent in addition to its regular message. Add fields as an argument to add/remove embed fields.|
|rssfilters||Opens a menu to add or remove filters for specific categories for a feed.|
|rssdate||Opens a menu for date/timezone customizations only applicable if `{date}` placeholders are used.|
|rssmention||Opens a menu to set role subscriptions - either global subscriptions that will mention a role every time a new article from a feed is posted, or filtered subscriptions where the role will only be mentioned with its role-specific filters. The role filters are done *after* the feed filters defined from `rssfilters` if they exist.|
|rsstest||Opens a menu to print out the properties for a specific RSS feed and its filter status on whether it passed (if filters exist), along with a randomly chosen feed of any age - in the defined message/embed format in config.json. This was to ease the pains of having to wait for an RSS feed to come just to see how it would look once you designed it in the config.|
|rsswebhook||Assign a webhook to send articles instead of the bot for a feed in a particular channel.|
|rssrefresh||Make a connection attempts for a feeds to be readded to their respective cycles if they reached the connection failure limit (`config.feedSettings.failLimit`)|
|rsssplit||Open a menu to customize message splitting settings for messages that exceed the character limit.|
|rssclone|\<properties\>|Clone a feed's settings to other feed(s). Use command without arguments to see available properties.|
|rssmove||Move a feed to another channel.|
|rssoptions||Opens a menu for miscellaneous RSS options. Currently only 1 option - enable/disable title checking for a specific feed.|
|rssdump||Opens a menu to send a text file showing the available raw placeholders of a feed for use.|
|rssprefix|<prefix>|Specify a server-specific prefix to use for commands.|
|rssalert|(add or remove) \<user id/mention\>|Specify users that should be notified when a feed has failed.|
|rssstats||Show performance information/general stats on the bot gathered during its lifetime.|
|rssversion||Show the current version of the bot|
|rssinvite||Show the invite links for the bot|
|forceexit||If the bot is not responding to commands in a channel because it thinks there's an active menu, use this to forcibly mark a channel as inactive.|

## User Commands

Usable by anyone in guild.

|Command|Arguments|Description|
|-------|-----------|----|
|subme|<role name/mention>|Enabled/disabled by "Manage Roles" permission. Shows a list of feeds with their roles¹ that can be added to the user. Add the role name/mention to add the role.
|unsubme|<role name/mention>|Enabled/disabled by "Manage Roles" permission. Shows a list of feeds with their respective roles² that can be removed from the user. Add the role name/mention to remove that role from the user.


¹Roles that are *beneath* the bot's role order (handled in role settings), and are subscribed to feeds.

²Roles that are *beneath* the bot's role order (handled in role settings).