***

**If your OS is not 64-bit, STOP!**

***

I suggest using `docker-compose` since it's much easier to deal with, but you may have to install it separately from `docker`. You should, of course, already [have it installed](https://www.docker.com/community-edition#/download).

Docker Image: https://hub.docker.com/r/synzen/discord.rss/

### Preparation

1. Clone bot files into a directory.
2. Create and get a bot token from https://discordapp.com/developers/applications/me.
    * "My Apps" -> "New App" -> Enter "App Name" and optionally add an app icon -> "Create App" -> "Create a Bot User"
3. Put your bot token and change whatever else you need to in [config.json](https://github.com/synzen/Discord.RSS/wiki/Configuration).
4. Click "Generate OAuth2 URL" on the same page where you got your token, check the Bot scope and check whatever permissions you want it to have to generate the invite link, and invite the bot to your server.
5. `cd` to active directory, and use Docker to start by one of two ways:

#### `docker`

1. `docker pull synzen/discord.rss`
2. `docker run -d --expose 27017 --name discord-rss-mongodb -v ./data:/data/db mongo`
3. Set environment variable `DRSS_BOT_TOKEN` to your token
4. `docker run -d --name discord-rss --link discord-rss-mongodb:mongo synzen/discord.rss`

#### `docker-compose`

1. Clone bot files
2. Set your `config.bot.token`
3. `cd` into it
4. `docker-compose up --build -d`


### Usage

(This part is more for myself than anything) Add `sudo` before every command if necessary, or give yourself permission. 

|Function|`docker`|`docker-compose`|
|-|-|-|
|Build*|`docker build -t discord-rss .`|`docker-compose build`|
|Build* & Run\*\*||`docker-compose up --build -d`|
|Run\*\*|`docker run -d --name discord-rss --link discord-rss-mongodb:mongo discord-rss`|`docker-compose up -d`
|Follow Log|`docker logs discord-rss -f`|`docker-compose logs -f`|

\* Building is necessary if you've updated files

\*\* mongoDB must be running in the background