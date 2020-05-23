# THIS WIKI REFERS TO v5 (OUTDATED)

Refer to https://docs.discordrss.xyz for updated documentation concerning v6

***

**Do not follow these instructions if you're using this bot programmatically with `npm`. Follow [these](https://github.com/synzen/Discord.RSS/wiki/Use-with-Existing-Bot) instructions instead.**

***

If you're using FreeBSD, more specific instructions can be found [here](https://github.com/synzen/Discord.RSS/issues/26), provided by Ultima.

If you're using Heroku, see [here](https://github.com/synzen/Discord.RSS/issues/45) (provided by [Macley-Kun](https://github.com/Macley-Kun)) or [here (more complicated, but needs no credit card)](https://github.com/synzen/Discord.RSS/issues/95) (provided by [codeinteger6](https://github.com/codeinteger6)).

If you're using Docker, see [here](https://github.com/synzen/Discord.RSS/wiki/Docker).

1. Install [Node.js](https://nodejs.org/en/) (must be at least v7).
2. Clone bot files into a directory (**preferably [master branch](https://github.com/synzen/Discord.RSS/tree/master) - all documentation refers to master branch**. The default branch is dev.).
3. Use `npm install` in the directory from console to install all dependencies/modules.
4. Create and get a bot token from https://discordapp.com/developers/applications/.
    * "Create an Application" -> Click "Bot" on the left panel -> "Add Bot" -> Set icon and username -> "Save Changes" -> Click "Copy" under Token
5. Put the bot token and change whatever else you need to in [config.json](https://github.com/synzen/Discord.RSS/wiki/Configuration).
6. Click "OAuth2" on the left panel, check the "bot" scope on top, check whatever permissions at the bottom, and use the generated invite URL to invite the bot. 
7. Configure whether the bot should use a MongoDB database. See [here](https://github.com/synzen/Discord.RSS/wiki/MongoDB-vs-Databaseless) for the difference.
   * **MongoDB** - Recommended (*only 64-bit systems are supported*)
       * Install [MongoDB](https://www.mongodb.com/download-center/community).
       * Start the DB server in console by `mongod`, or automatically on bootup (ubuntu/debian `sudo systemctl enable mongod.service`). It must be constantly running in the background.
   * **Databaseless** (if MongoDB is not possible)
       * Set the [config.json](https://github.com/synzen/Discord.RSS/wiki/Configuration#database) value of `database.uri` to a folder path where guild profiles will be stored.
8. Start the bot with `node server.js` or `nodejs server.js`. 


### Sharding

No need to worry about sharding unless your bot has 2500+ guilds.

1. Define how many shards in `config.advanced.shards`.
2. Start with `node server.js` or `nodejs server.js`. 


#### Security Notice

Do not *ever* post your bot token (or files containing your bot token) anywhere where anyone else can see or access it. With the token, your bot app can be accessed by anyone and might cause your account to be banned on behalf of someone else's actions. 

I am not responsible for what happens if someone gets a hold of the token that happens to be the same one you use to run this bot.