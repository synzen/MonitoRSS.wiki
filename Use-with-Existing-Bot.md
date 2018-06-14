# Simple Way

[Setup](https://github.com/synzen/Discord.RSS/wiki/Setup) and use the same bot token

# Programmatically

```
npm install discord.rss
```

For the most efficient use, follow the below formats for cases when the client is or isn't defined.

### Regular (<2500 guilds)

```js
// If the client is not predefined
const DiscordRSS = require('discord.rss')
const drss = new DiscordRSS.Client({bot:{prefix:'~'}}) // Override default config values here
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
const manager = new Discord.ShardingManager('./myShardFile.js', {respawn: false}) // Respawn must be false!
const drss = new DiscordRSS.Client(manager)
drss.login(manager)
```

**If it's predefined, you must log in `DiscordRSS.Client` with the `ShardingManager`!** Its role is vital to the proper functioning of the shards! 

If you use your token for `DiscordRSS.Client` instead, it will create and login its own `ShardingManager` instead of using your predefined one.

#### Shard
```js
// (myShardFile.js)
// Use the code for either case of Regular (<2500 guilds) above
```
If you use your token for `DiscordRSS.Client` instead, it will create and login its own client instead of using your predefined one.

**If it's predefined, you must log in `DiscordRSS.Client` with the client!** Otherwise nothing will happen!