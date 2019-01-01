Configs are set in the config.json file, or if you're using the bot programmatically via npm, pass in the config object to override defaults as the first parameter to the constructor (see [here](https://github.com/synzen/Discord.RSS/wiki/Use-with-Existing-Bot) for more info on programmatically).


Any configs with an asterisk `*` beside it indicates that it is *required* and the bot cannot function without them. There will be a automatic check on startup for any invalid/missing configs.

#### Type Definitions:

Number - A non-negative integer (no quotes).

Boolean - Either `true` or `false` (no quotes).

String - Text that must be enclosed with quotes. Example: `"my text"`

Array[String] - Multiple strings enclosed by `[` and `]`, separated by commas. Example: `["mythinghere", "mysecondthinghere"]` or with a single item: `["myotherthing"]`

Object - A [JSON](https://www.w3schools.com/js/js_json_syntax.asp) object.

## log

|Config|Type|Description|
|----|----|----|
|`dates`|Boolean|Show date on every log. Default is `false`.|
|`linkErrs`|Boolean|Log connection failures on requests to feed URLs. Default is `true`.|
|`unfiltered`|Boolean|Log article links/titles that wasn't sent due to failing to pass specified filters. Default is `true`.|
|`failedFeeds`|Boolean|Log article won't be fetched sent due to exceeding the fail limit. Default is `true`.|

## bot

|Config|Type|Description|
|----|----|----|
|`token`*|String|Bot token to login.|
|`enableCommands`|Boolean|Start the command server process after initialization. Disable this to prevent conserve memory/prevent memory buildup when unnecessary. Default is `true`.|
|`prefix`*|String|Prefix for [Discord commands](https://github.com/synzen/Discord.RSS/wiki/Discord-Commands)|
|`status`|String|Must be `"online"`, `"idle"`, `"dnd"` or `"invisible"`. Default is `"online"`.|
|`activityType`|String|Must be `"PLAYING"`, `"WATCHING"`, `"LISTENING"`, `"STREAMING"` or an empty string. Default is `""`. Rate limited by Discord.|
|`activityName`|String|Displayed next to the activity type. Default is `""`. Rate limited by Discord.|
|`streamActivity`|String|Stream URL for `"STREAMING"` activityType. only YouTube and Twitch links will be accepted by Discord. Default is `""`. Rate limited by Discord.|
|`controllerIds`|Array[String]|User IDs who have access to Bot Controller commands. Default is `[]`.|
|`menuColor`|String|Sidebar color of the Discord embed menu commands, between 0 and 16777215. Must be an [*integer* color](https://www.shodor.org/stella2java/rgbint.html). Default is `7833753`.|
|`deleteMenus`|Boolean|Automatically delete all messages sent within a series of menus after the series has completed. *This requires the Manage Channel permission.* Default is `false`.|
|`exitOnSocketIssues`|Boolean|Force the bot to stop if it encounters websocket issues. Default is `true`.|
|`commandAliases`|Object|Keys should be the aliases and values should be what command the aliases are for. For example: `{ "add": "rssadd", "remove": "rssremove" }`.|

## database

|Config|Type|Description|
|----|----|----|
|`uri`*|String|[MongoDB connection string](https://docs.mongodb.com/manual/reference/connection-string/) *or* a directory for a databaseless configuration (both relative and absolute paths work). See [here](https://github.com/synzen/Discord.RSS/wiki/MongoDB-vs-Databaseless) for differences. Default is `"mongodb://localhost/rss"`.|
|`connection`|Object|The [connection options object](http://mongoosejs.com/docs/connections.html#options) options passed through Mongoose. This can be used for other types of authentication. Irrelevant for [databaseless](https://github.com/synzen/Discord.RSS/wiki/MongoDB-vs-Databaseless).|
|`clean`|Boolean|Drops all unused feed collections at the end of initialization. See the database cleaning section [below](https://github.com/synzen/Discord.RSS/wiki/Configuration#database-cleaning). Irrelevant for [databaseless](https://github.com/synzen/Discord.RSS/wiki/MongoDB-vs-Databaseless). Default is `false`.|
|`articlesExpire`|Number|Number of days before articles are removed from the database. This affects how the bot decides what is new or not. Set to `0` to never expire. Irrelevant for [databaseless](https://github.com/synzen/Discord.RSS/wiki/MongoDB-vs-Databaseless). Default is `14`.|
|`guildBackupsExpire`|Number|Number of days before guild backups are removed in the guild_backups collection. These backups are used whenever a a guild adds the bot again and restores its backup if it exists. Irrelevant for [databaseless](https://github.com/synzen/Discord.RSS/wiki/MongoDB-vs-Databaseless). Default is `7`.|

#### Database Cleaning

With database cleaning on, **all unused collections with numbers in them will be dropped.** If you have your own collections in this database, remove all numbers in their names to exempt them from cleansing.

## feeds

Config|Type|Description|
|----|----|----|
|`refreshTimeMinutes`|Number|Check for new feeds regularly at every interval specified in minutes. Default is `15`.|
|`checkTitles`|Boolean|Add title checking to articles to ensure no article with the same title is sent. Only enable this if necessary. Default is `false`.|
|`timezone`|String|This is for the {date} tag customization. To add your own timezone, use a timezone from [this list](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones) under the TZ column. Default is `"America/New_York"`.|
|`timeFormat`|String|Format how {date} is shown. See [details here](http://momentjs.com/docs/#/displaying/format/). Whatever is here, will be inside `.format(<timeFormat>)` Default is `"ddd, D MMMM YYYY, h:mm A z"`.
|`dateFallback`|Boolean|Use the current date and time if there was no published date found for an article. Default is `false`.|
|`timeFallback`|Boolean|Use the current date and time if there was no time found for an article (regardless of whether a date was found). Default is `false`.|
|`failLimit`|Number|The maximum amount of consecutive connection failures a link can have before it is ignored on subsequent cycles. Default is `0` (Unlimited).|
|`notifyFail`|Boolean|Notify when the `failLimit` has been reached for a link in all Discord channels that it is active in. Default is `false`.|
|`sendOldOnFirstCycle`|Boolean|Send unseen messages on the first feed cycle that were not caught during bot downtime after it has restarted. This may result in message spam after a long downtime. Default is `true`.|
|`cycleMaxAge`|Number|Same as `defaultMaxAge` except instead of initialization, it applies to articles on every cycle. Usually not necessary to change unless feeds are incorrectly formatted that puts old articles as "new". Default is `1`.|
|`defaultMessage`*|String|If no custom message is defined for a specific feed, this will be the message the feed will fallback to.|
|`showRegexErrs`|Boolean|Log when a regex operation fails for a feed. Default is `true`.|
|`imgPreviews`|Boolean|Toggle automatic Discord image link embedded previews for image links found inside placeholders such as {description}. Default is `true`.|
|`imgLinksExistence`|Boolean|Remove image links found inside placeholders such as {description}. If disabled, all image src links in such placeholders will be removed. Default is `true`.|
|`checkDates`|Boolean|Date checking ensures that articles that are 1 day(s) old or has invalid/no pubdates are't sent. Default is `true`.|
|`formatTables`|Boolean|If table formatting is enabled, they should be enclosed in code blocks to ensure uniform spacing. Default is `false`.|
|`toggleRoleMentions`|Boolean|Turns on role mentionability for any subscribed roles to a feed when articles are about to send, then immediately turns their mentionability off after the article has been sent. Only applies if roles are below the bot's highest role. Default is `false`.|
|`decode`|Object|Specify what encoding a particular feed has to decode it (for feeds with messed up characters). The feed URLs are the keys, and the encoding is the value.|

## advanced

***

**Only change these if you *know* what you're doing. The defaults already provide the best performance in most cases.**

***

Config|Type|Description|
|----|----|----|
|`shards`|Number|Number of shards to spawn.|
|`batchSize`|Number|Number of requests that must finish before proceeding to the next batch per retrieval cycle. Default is `400`.|
|`processorMethod`|String|Define the [processing method](#processor-method) of feeds. Default is `"single"`.|
|`parallel`|Number|Define the maximum number of parallel processors that will be forked during a cycle. Only applicable if `processorMethod` is `"parallel"`.|
### Processor Method

`"single"` - Default method to handle feeds in sequential batches all in a single process. Best for small amount of feeds.

`"isolated"` - Similar to single, except it will spawn a separate process for each batch in sequential order. After a batch is done, the process is killed and another one is forked. Best for large amount of feeds that often inhibits timely responses for commands from bot.

`"parallel"` - Handle multiple batches at once, spawning a separate process for each batch. A multi-core processor is practically necessary for high number of feeds using this method. You'll know it won't work if you see mass connection failures with `log.linkErrs` config set to `true`. Performance can increase **immensely** when handling an extremely large number of feeds using this.

Parallel is not the best choice for smaller amount of feeds because it needs time to spawn separate processes, and it's not worth to spawn a separate process just to handle a small number of feeds.