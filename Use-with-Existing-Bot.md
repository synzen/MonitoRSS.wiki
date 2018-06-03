## Simple Way

Use the same token

## Programmatically

To set config values, provide an object as the first parameter of `DiscordRSS.Client()` with the same config object as the one in the repo. Everything will be set at default unless you specify otherwise in this object.

### Non-sharded Instance

```js
// If it's not defined
const DiscordRSS = require('module-name')
const drss = new DiscordRSS.Client()

drss.login("token")
```

```js
// If it's already defined somewhere
const Discord = require('discord.js')
const DiscordRSS = require('module-name')

const client = new Discord.Client()
const drss = new DiscordRSS.Client()
drss.login(client) // Can be done here. It'll start automatically when client is 'ready'

client.on('ready', () => {
    drss.login(client) // Can also be done here
})

client.login('token')
```

### Sharded Instance
```js
// Sharding will be automatically done
const DiscordRSS = require('module-name')

const drss = new DiscordRSS.Client()
drss.login("token")
```
```js
// Or you can input an already-defined Sharding Manager
const Discord = require('discord.js')
const DiscordRSS = require('module-name')

const manager = new Discord.ShardingManager('./file.js')
const drss = new DiscordRSS(manager)
```