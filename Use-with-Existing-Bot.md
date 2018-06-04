## Simple Way

Use the same token

## Programmatically

To set config values, provide an object as the first parameter of `DiscordRSS.Client()` with the same config object as the one in the repo. Everything will be set at default unless you specify otherwise in this object.

For the most efficient use, follow the below formats.

#### Non-sharded (regular way)

```js
// If it's not defined
const DiscordRSS = require('module-name')
const drss = new DiscordRSS.Client()
drss.login('token')
```
OR

```js
// If it's already defined somewhere
const Discord = require('discord.js')
const DiscordRSS = require('module-name')
const client = new Discord.Client()
const drss = new DiscordRSS.Client()
drss.login(client) // Can be done before or after the client is 'ready'
client.login('token')
```

#### Sharded

```js
// If it's not defined. Shards will automatically be created if necessary.
const DiscordRSS = require('module-name')
const drss = new DiscordRSS.Client()
drss.login('token')
```
OR
```js
// If it's already defined (manager.js)
const Discord = require('discord.js')
const DiscordRSS = require('module-name')
const manager = new Discord.ShardingManager('./myShardFile.js')
const drss = new DiscordRSS.Client(manager)
```

You must log in `DiscordRSS.Client` with the `ShardingManager` after you define it! Its role is vital to the proper functioning of the shards (the code block below)! 

If you use your token for `DiscordRSS.Client` instead, it will create and login its own `ShardingManager` instead of using your predefined one.


```js
// (myShardFile.js)
const Discord = require('discord.js')
const DiscordRSS = require('module-name')
const client = new Discord.Client()
const drss = new DiscordRSS.Client() 
drss.login(client) // MUST login with the client! 
client.login('token')
```
If you use your token for `DiscordRSS.Client` instead, it will create and login its own client instead of using your predefined one.

If you do not use login the `DiscordRSS.Client` for your shard file, the bot will not do anything.