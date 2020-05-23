# THIS WIKI REFERS TO v5 (OUTDATED)

Refer to https://docs.discordrss.xyz for updated documentation concerning v6

***

Optionally use a process manager to keep the process running in the background (make sure you manually run it after setting up to resolve any issues *before* doing this):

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
