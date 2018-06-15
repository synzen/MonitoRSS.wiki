If you're using FreeBSD, more specific instructions can be found [here](https://github.com/synzen/Discord.RSS/issues/26), provided by Ultima.

If you're using Docker, more specific instructions can be found [here](https://github.com/synzen/Discord.RSS/wiki/Docker).


1. Install [Node.js](https://nodejs.org/en/).
   * ***IMPORTANT: Check and make sure the version installed is not an outdated one. Do NOT neglect this step.***
2. Clone bot files into a directory.
3. Use `npm install` in the directory from console to install all dependencies/modules.
4. Create and get a bot token from https://discordapp.com/developers/applications/me.
    * "My Apps" -> "New App" -> Enter "App Name" and optionally add an app icon -> "Create App" -> "Create a Bot User"
5. Put your bot token and change whatever else you need to in [config.json](https://github.com/synzen/Discord.RSS/wiki/Configuration).
6. Click "Generate OAuth2 URL" on the same page where you got your token, check the Bot scope and check whatever permissions you want it to have to generate the invite link, and invite the bot to your server.
   * If you don't see the invite link, it means you do the previous step.
7. Configure whether the bot should use a MongoDB database. See [here](https://github.com/synzen/Discord.RSS/wiki/MongoDB-vs-Databaseless) for the difference.
   * **MongoDB** - Recommended (*only 64-bit systems are supported*)
       * Install [MongoDB](https://www.mongodb.com/download-center?jmp=nav#community).
       * Start the DB server in console by `mongod`, or automatically on bootup (ubuntu/debian `sudo systemctl enable mongod.service`). It must be constantly running in the background.
   * **Databaseless** (if MongoDB is not possible)
       * Set the [config.json](https://github.com/synzen/Discord.RSS/wiki/Configuration#database) value of `database.uri` to a folder path where server profiles will be stored.
8. Start the bot with `node server.js` or `nodejs server.js`. 


### Sharding

No need to worry about sharding unless your bot has 2500+ guilds.

1. Define how many shards in `config.advanced.shards`.
2. Start with `node server.js` or `nodejs server.js`. 


#### Security Notice

Do not *ever* post your bot token (or files containing your bot token) anywhere where anyone else can see or access it. With the token, your bot app can be accessed by anyone and might cause your account to be banned on behalf of someone else's actions. 

I am not responsible for what happens if someone gets a hold of the token that happens to be the same one you use to run this bot.

## Upgrading from v2.2

See [here](https://github.com/synzen/Discord.RSS/wiki/Upgrading-from-v2.2)

## Process Managers

See [here](https://github.com/synzen/Discord.RSS/wiki/Process-Managers)