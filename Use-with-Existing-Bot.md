# THIS WIKI REFERS TO v5 (OUTDATED)

See the README for updated documentation concerning the latest versions

***

# Simple Way

[Setup](https://github.com/synzen/Discord.RSS/wiki/Setup) and use the same bot token.

# Programmatically

Install with just `discord.rss`:
```
npm install discord.rss
```
or directly from dev branch for the latest updates via the format `npm install author/repo#branch`:
```
npm install synzen/discord.rss#dev
```

For the most efficient use, follow the below formats for whether the client is defined or not.
### Regular (<2500 guilds)

```js
// If the client is not predefined
const override = {bot:{prefix:'~'}, database: {uri: './sources'}} // Replace the uri with a mongodb one to use mongoDB for full features
const DiscordRSS = require('discord.rss')
const drss = new DiscordRSS.Client(override) // Optional config overrides
drss.login('token')
```
OR

```js
// If the client is predefined
const Discord = require('discord.js')
const DiscordRSS = require('discord.rss')
const client = new Discord.Client()
const drss = new DiscordRSS.Client()
drss.login(client) // Can be done before or after the client is 'ready'
client.login('token')
```

### Sharding (>2500 guilds)

#### ShardingManager
```js
// If it's not predefined. Shards will automatically be created if necessary.
const DiscordRSS = require('discord.rss')
const drss = new DiscordRSS.Client()
drss.login('token')
```
OR
```js
// If the ShardingManager is predefined (manager.js)
const Discord = require('discord.js')
const DiscordRSS = require('discord.rss')
const manager = new Discord.ClientManager('./myShardFile.js', {respawn: false}) // Respawn must be false!
const drss = new DiscordRSS.Client(manager)
drss.login(manager)
```

**If it's predefined, you must log in `DiscordRSS.Client` with the `ClientManager`!** Its role is vital to the proper functioning of the shards! 

If you use your token for `DiscordRSS.Client` instead, it will create and login its own `ClientManager` instead of using your predefined one.

#### Shard
```js
// (myShardFile.js)
// Use the code for either case of Regular (<2500 guilds) above
```
If you use your token for `DiscordRSS.Client` instead, it will create and login its own client instead of using your predefined one.

**If it's predefined, you must log in `DiscordRSS.Client` with the client!** Otherwise nothing will happen!

## DiscordRSS.Client Parameters

#### First Parameter

The configuration object is passed in as the first parameter of `DiscordRSS.Client`, following the exact same format as config.json in the main directory. An additional config can be passed in that is not listed in config.json:

|Config|Type|Description|
|----|----|----|
|`suppressLogLevels`|Array[String]|Log levels that should be hidden. valid levels are `"error"`, `"success"`, `"warning"` and `"info"`.|

#### Second Parameter

[Custom schedules](https://github.com/synzen/Discord.RSS/wiki/Custom-Schedules) is passed in here as an array of objects in the format of 

```js
[
    {
        name: "feed43",
        refreshTimeMinutes: 60,
        keywords: ["feed43"]
    },
    {
        name: "some other schedule name",
        refreshTimeMinutes: 30,
        keywords: ["other", "words"]
    }
]
```