**If your OS is not 64-bit, STOP!**

***

### Preparation

1. Clone bot files into a directory.
2. Create and get a bot token from https://discordapp.com/developers/applications/me.
    * "My Apps" -> "New App" -> Enter "App Name" and optionally add an app icon -> "Create App" -> "Create a Bot User"
3. Put your bot token and change whatever else you need to in [config.json](https://github.com/synzen/Discord.RSS/wiki/Configuration).
4. Click "Generate OAuth2 URL" on the same page where you got your token, check the Bot scope and check whatever permissions you want it to have to generate the invite link, and invite the bot to your server.
5. Use Docker to start by one of two ways:

### `docker`

1. Install [MongoDB](https://www.mongodb.com/download-center?jmp=nav#community). Note that only 64-bit systems are supported by MongoDB.
2. Start the DB server in terminal/command prompt manually by `mongod` as a background service, or automatically on bootup (ubuntu/debian `sudo systemctl enable mongod.service`).
3. `sudo docker build -t discord-rss`
4. `sudo docker run discord-rss`

### `docker-compose`

[This will not work on Windows.](https://stackoverflow.com/questions/42756776/how-do-i-configure-mongo-to-run-in-docker-to-using-an-external-drive-on-windows)

1. Install docker-compose
2. Set `config.database.uri` to `"mongodb://mongo:27018/rss"` 
2. `sudo docker-compose up --build`


### Usage

Add `sudo` before every command if necessary, or give yourself permission. (More for myself than anything)

|Function|`docker`|`docker-compose`|
|-|-|-|
|Build*|`docker build -t discord-rss .`|`docker-compose build`|
|Build* & Run||`docker-compose up --build`|
|Run|` docker run discord-rss`|`docker-compose up`
|Run in Background|`docker run discord-rss -d`|`docker-compose up -d`|

\* Building is necessary if you've updated files