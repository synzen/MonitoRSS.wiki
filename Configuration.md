# Dev Branch Notice

If you're using the latest updates to dev branch, parts of the wiki has not been updated to include the transition from SQL to MongoDB. In the meanwhile, please use the [last commit](https://github.com/synzen/Discord.RSS/commit/83103d16637575190513449b881003135f4216a7) on the dev branch before the transition.


***


Any configs with an asterisk `*` beside it indicates that it is *required* and the bot cannot function without them. There will be a automatic check on startup for any invalid/missing configs.

#### Type Definitions:

Number - A non-negative integer (no quotes).

Boolean - Either `true` or `false` (no quotes).

String - Text that must be enclosed with quotes. Example: `"my text"`

Array[String] - Multiple strings enclosed by `[` and `]`, separated by commas. Example: `["mythinghere", "mysecondthinghere"]` or with a single item: `["myotherthing"]`

## Logging

|Config|Type|Description|
|----|----|----|
|`logDates`|Boolean|Show date on every `console.log`. Default is `false`.|
|`discordChannelLog`|String|ID of the Discord channel where guild additions/removal notifications will be sent.|
|`showLinkErrs`|Boolean|Log connection failures on requests to feed URLs. Default is `false`.|
|`showUnfiltered`|Boolean|Log article links/titles that wasn't sent due to failing to pass specified filters. Default is `false`.|

## Bot Settings

|Config|Type|Description|
|----|----|----|
|`token`*|String|Bot token to login.|
|`enableCommands`|Boolean|Start the command server process after initialization. Disable this to prevent conserve memory/prevent memory buildup when unnecessary. Default is `true`.|
|`prefix`*|String|Prefix for [Discord commands](https://github.com/synzen/Discord.RSS/wiki/Discord-Commands)|
|`defaultGame`|String|The game that the bot will show as playing on startup.|
|`controllerIds`|Array[String]|User IDs who have access to Bot Controller commands.|
|`menuColor`|String|The color of the Discord embed menu commands, between 0 and 16777215. Must be an [*integer* color](https://www.shodor.org/stella2java/rgbint.html). Default is `7833753`.|
|`deleteMenus`|Boolean|Automatically delete all messages sent within a series of menus after the series has completed. *This requires the Manage Channel permission.* Default is `false`.|

## Feed Management

|Config|Type|Description|
|----|----|----|
|`sqlType`|String|See [Database Selection](#database-selection).|
|`databaseName`|String|Name of database that will be created and used. Default is `"rss"`.|
|`enableBackups`|Boolean|See [Backup System](#automatic-backup-system). Default is `true`.|
|`enableRestores`|Boolean|See [Backup System](#automatic-backup-system). Default is `false`.|
|`cleanDatabase`|Boolean|Clean the database of any articles that are not in the current feed lists for all feeds. This will increase performance when dealing with a massive number of feeds. Default is `false`.|
|`entryMaxAge`|Number|Only applies if `cleanDatabase` is `true`. This is an additional check for any articles not in current feed list, where it must be older than `entryMaxAge` for it to be eligible for cleanup. Age refers to the date the article was inserted into the database.|

### Database Selection
It can be set to `sqlite3` or `mysql`. sqlite3 should be easier to work with since it doesn't require any credentials, and the database is created in the same directory as server.js. If you are working with a large number of feeds, `mysql` may be the more ideal choice as you may encounter a "database is busy/closed" error while using sqlite3 (see warning below).

Should you wish to try and use MySQL, it is quite simple. If you already have it installed on your system, `npm install mysql` in the server.js directory, set up your credentials in mysqlCred.json, change the `sqltype` to `mysql` in config.json, and you're done!

If you don't already have MySQL installed on your system, [install it](https://dev.mysql.com/downloads/mysql/) and set up the root account password. Then follow the same steps as above. The bot will handle everything else.

SQLite on the otherhand requires no setup. It will create the database in the same directory as server.js on first startup.

**Warning!** When using SQLite and setting the refresh time too low, trying to add/remove feeds *will* cause an error that will crash the bot, logging `Error: SQLITE_MISUSE: Database is closed` or something similar. This is because a SQLite database cannot handle simultaneous connections, and you are trying interact with the database via commands while the RSS module is also trying to interact with the database on its cycle. Thus, *use higher refresh times or use MySQL* to prevent this from happening.

### Backup System
The backup system will handle the creation of backups of guild profiles whenever a change is made, as well as their restoration if corruption occurs in the sources folder with the backups found in in sources/backups folder. Manually adding a backup file will also work, given that the file name is the guild's ID. If you manually edit your sources and for some reason do not check your the validity of your JSON configuration through something like JSONLint, do not enable this as it will overwrite your invalid file.

If `enableBackups`, backups will be automatic on every file change for guild profiles.

If `enableRestores`, restoration will be automatic on detection of a corrupted guild profile. This only works if backups exist in ./backups. If disabled, only warnings will show when there is an invalid guild profile and will not grab any feeds for that particular guild.

## Feed Settings

Config|Type|Description|
|----|----|----|
|`refreshTimeMinutes`|Number|Check for new feeds regularly at every interval specified in minutes. Default is `15`.|
|`checkTitles`|Boolean|Add title checking to articles to ensure no article with the same title is sent. Only enable this if necessary. Default is `false`.|
|`timezone`|String|This is for the {date} tag customization. To add your own timezone, use a timezone from [this list](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones) under the TZ column. Default is `"America/New_York"`.|
|`timeFormat`|String|Format how {date} is shown. See [details here](http://momentjs.com/docs/#/displaying/format/). Whatever is here, will be inside `.format(<timeFormat>)` Default is `"ddd, D MMMM YYYY, h:mm A z"`.
|`dateFallback`|Boolean|Use the current date and time if there was no published date found for an article.|
|`timeFallback`|Boolean|Use the current date and time if there was no time found for an article (regardless of whether a date was found).|
|`maxFeeds`|Number|The maximum amount of feeds each server is allowed to have. Default is `0` (unlimited).|
|`failLimit`|Number|The maximum amount of consecutive connection failures a link can have before it is ignored on subsequent cycles. Default is `0` (Unlimited).|
|`notifyFail`|Boolean|Notify when the `failLimit` has been reached for a link in all Discord channels that it is active in. Default is `false`.|
|`sendOldMessages`|Boolean|Send unseen messages that were not caught during bot downtime after it has restarted - this may result in message spam. Default is `false`.|
|`defaultMaxAge`|Number|The max age (in days) that an article the bot will send to Discord during initialization if `sendOldMessages` is `true`. Default is `1`.|
|`cycleMaxAge`|Number|Same as `defaultMaxAge` except instead of initialization, it applies to articles on every cycle. Usually not necessary to change unless feeds are incorrectly formatted that puts old articles as "new". Default is `1`.|
|`defaultMessage`*|String|If no custom message is defined for a specific feed, this will be the message the feed will fallback to.|
|`showRegexErrs`|Boolean|Log when a regex operation fails for a feed. Default is `true`.|

## Advanced

Config|Type|Description|
|----|----|----|
|`shards`|Number|Number of shards to spawn.|
|`batchSize`|Number|Number of requests that must finish before proceeding to the next batch per retrieval cycle. Default is `400`.|
|`restrictCookies`|Boolean|Restrict cookie use to only certain user IDs specified in ./settings/cookieAccessors.json. Default is `false`.|
|`processorMethod`|String|Define the [processing method](#processor-method) of feeds. Default is `"single"`.|

### Processor Method

`"single"` - Default method to handle feeds in sequential batches all in a single process. Best for small amount of feeds.

`"isolated"` - Similar to single, except it will spawn a separate process for each batch. Best for large amount of feeds that often inhibits timely responses for commands from bot.

`"parallel"` - Handle ALL batches at once, spawning a separate process for each batch. This is the quickest way to handle massive amount of feeds, but also very power hungry - a multi-core processor is practically necessary for high number of feeds. You'll know it won't work if you see mass connection failures with `showFeedErrs` config set to `true`. Through personal experimentation, it can reduce the fetch time by at least ~50% with >=2 batches of batch size 400. *Only available if database type `mysql` is used.*

Parallel is not the best choice for smaller amount of feeds because it needs time to spawn separate processes, and it's not worth to spawn a separate process just to handle a low amount of feeds.