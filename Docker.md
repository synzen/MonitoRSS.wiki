***

**If your OS is not 64-bit, STOP!**

***

I suggest using `docker-compose` since it's much easier to deal with, but you may have to install it separately from `docker`. You should, of course, already [have it installed](https://www.docker.com/community-edition#/download).

#### `docker` (from [image](https://hub.docker.com/r/synzen/discord.rss/))

1. `docker pull synzen/discord.rss`
2. `docker run -d --expose 27017 --name discord-rss-mongodb -v ./data:/data/db mongo`
3. Set environment variable `DRSS_BOT_TOKEN` to your token
4. `docker run -d --name discord-rss --link discord-rss-mongodb:mongo synzen/discord.rss`

#### `docker` (locally)

1. Clone bot files
2. Set your `config.bot.token`
3. `docker run -d --expose 27017 --name discord-rss-mongodb -v ./data:/data/db mongo`
4. `docker run build -t discord-rss`
5. `docker run -d --name discord-rss --link discord-rss-mongodb:mongo discord-rss`

#### `docker-compose`

1. Clone bot files
2. Set your `config.bot.token` in config.json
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