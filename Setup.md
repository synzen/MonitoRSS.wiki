***

**Since MongoDB only supports 64-bit systems, a 64-bit OS is required. If this is not applicable to you, you may use an older version of the bot on the [sql-master](https://github.com/synzen/Discord.RSS/tree/sql-master) branch.**

***

If you're using FreeBSD, more specific instructions can be found [here](https://github.com/synzen/Discord.RSS/issues/26), provided by Ultima.

1. Install [MongoDB](https://www.mongodb.com/download-center?jmp=nav#community). Note that only 64-bit systems are supported by MongoDB.
2. Install [Node.js](https://nodejs.org/en/).
   * ***IMPORTANT: Check and make sure the version installed is not an outdated one. Do NOT neglect this step.***
3. Clone bot files into a directory.
4. Use `npm install` in the directory from terminal/command prompt/etc to install all dependencies/modules.
5. Create and get a bot token from https://discordapp.com/developers/applications/me.
    * "My Apps" -> "New App" -> Enter "App Name" and optionally add an app icon -> "Create App" -> "Create a Bot User"
6. Put your bot token and change whatever else you need to in [config.json](https://github.com/synzen/Discord.RSS/wiki/Configuration).
7. Click "Generate OAuth2 URL" on the same page where you got your token, check the Bot scope and check whatever permissions you want it to have to generate the invite link, and invite the bot to your server.
8. Start the bot with `node server.js` or `nodejs server.js`. 


### Sharding

No need to worry about sharding unless your bot has an upwards of 2500 guilds.

1. Define how many shards in `config.advanced.shards`.
2. Instead of using server.js, use shards.js.

#### Security Notice

Do not *ever* post your bot token (or files containing your bot token) anywhere where anyone else can see or access it. With the token, your bot app can be accessed by anyone and might cause your account to be banned on behalf of someone else's actions. 

I am not responsible for what happens if someone gets a hold of the token that happens to be the same one you use to run this bot.

# Process Managers

Optionally use a process manager to keep the process running in the background (make sure you run it via Setup step 7 to resolve any issues *before* doing this):

   * [Process Manager 2 (pm2) module](https://www.npmjs.com/package/pm2)
   * systemd
   * Whatever other process manager you want

## PM2

1. `npm install -g pm2` in terminal.
    * add `sudo` before npm if you have permission issues.
2. `cd Discord.RSS` assuming your folder is named Discord.RSS
3. `pm2 start server.js`

#### Realtime Log Tracking
1. Use `pm2 list` to show the process ID.
2. `pm2 logs processID` - you'll now be shown a short recent history of the bot logs, and any further

#### Complete History/Logs of Bot
1. 1. Use `pm2 show processID` to show the `out log path` location, e.g. `/my/location/.pm2/server-out-0.log`.
2. `cat /my/location/.pm2/server-out-0.log`. This is not realtime tracking.

#### Clearing History
1. `pm2 flush`

#### Stopping the Bot
1. `pm2 stop processID`.

#### Restarting
1. `pm2 restart processID`.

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
