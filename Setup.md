***

**A 64-bit OS is *required* for MongoDB unless you can find a workaround. If your OS is not 64-bit, you may use an older but stable version of the bot on the [sql-master](https://github.com/synzen/Discord.RSS/tree/sql-master) branch.**

***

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
   * If you don't see the invite link, it means you didn't go through step 6.
7. Configure the bot to be databaseless or use mongoDB (see below).
8. Start the bot with `node server.js` or `nodejs server.js`. 


#### mongoDB - Recommended

1. Install [MongoDB](https://www.mongodb.com/download-center?jmp=nav#community). Note that only 64-bit systems are supported by MongoDB.
2. Start the DB server in console by `mongod`, or automatically on bootup (ubuntu/debian `sudo systemctl enable mongod.service`). It must be constantly running in the background.

#### databaseless

1. Set the [config](https://github.com/synzen/Discord.RSS/wiki/Configuration) value of `database.uri` to a folder path where server profiles will be stored.

### Sharding

No need to worry about sharding unless your bot has 2500+ guilds.

1. Define how many shards in `config.advanced.shards`.
2. Start with `node server.js` or `nodejs server.js`. 

### Moving Over from [sql-master](https://github.com/synzen/Discord.RSS/tree/sql-master) Branch

1. Make a manual diff for the changes in the dev branch's version of config.json. See [here](https://github.com/synzen/Discord.RSS/wiki/Configuration) for config explanations.

2. Install [MongoDB](https://www.mongodb.com/download-center?jmp=nav#community) (only 64-bit OSs are officially supported, however there may be 32-bit workarounds). More detailed instructions are [here](https://docs.mongodb.com/manual/administration/install-community/).

3. Start the DB server in the background via `mongod` as a background service, or automatically on bootup (ubuntu/debian `sudo systemctl enable mongod.service`).

4. Run filesToMongo.js to convert all file-based sources in the sources dir to your MongoDB. If errors occur, change the variable at the top of the script to do a reset.

5. Overwrite files with dev branch files (careful with config.json).

6. `npm install` to install the additional requirement `mongoose`.

#### Security Notice

Do not *ever* post your bot token (or files containing your bot token) anywhere where anyone else can see or access it. With the token, your bot app can be accessed by anyone and might cause your account to be banned on behalf of someone else's actions. 

I am not responsible for what happens if someone gets a hold of the token that happens to be the same one you use to run this bot.

# Process Managers

Optionally use a process manager to keep the process running in the background (make sure you run it via Setup step 7 to resolve any issues *before* doing this):

   * [Process Manager 2 (pm2)](https://www.npmjs.com/package/pm2)
   * [forever](https://www.npmjs.com/package/forever)
   * systemd
   * Whatever other process manager you want

## PM2 / Forever

1. `npm install -g pm2` or `npm install -g forever` in terminal.
    * add `sudo` before npm if you have permission issues.
2. `cd Discord.RSS` assuming your folder is named Discord.RSS
3. `pm2 start server.js` or `forever start server.js`

#### Realtime Log Tracking
1. Use `pm2 list` or `forever list` to show the process ID.
2. `pm2 logs processID` or `forever logs processID -f` - you'll now be shown a short recent history of the bot logs, and any further

#### Complete History/Logs of Bot
1. Use `pm2 show processID`/`forever list` to show the `out log path`/`logfile` location.
2. `cat /my/location/<log name>.log`. This is not realtime tracking.

#### Clearing History
1. `pm2 flush`/`forever cleanlogs`

#### Stopping the Bot
1. `pm2 stop processID`/`forever stop processID`

#### Restarting
1. `pm2 restart processID`/`forever restart processID`

## systemd
(credited to [Danpiel](https://github.com/synzen/Discord.RSS/issues/4))

1. Create unit file in `/etc/systemd/system/discord-rss.service` with contents

```
[Unit]
Description=Discord RSS bot

[Service]
WorkingDirectory=/opt/discord-rss/
ExecStart=/usr/bin/node /opt/discord-rss/server.js
Type=simple
Restart=on-failure
StandardOutput=syslog
StandardError=syslog
SyslogIdentifier=discord-rss

[Install]
WantedBy=multi-user.target
```
2. Reload systemd to take new configuration `sudo systemctl daemon-reload`
3. Start it with `sudo systemctl start discord-rss`
4. Enable autostart with `sudo systemctl enable discord-rss`
5. Logs can be checked with `sudo journalctl -fu discord-rss`
