I suggest using `docker-compose` since it's much easier to deal with, but you may have to install it separately from `docker`. You should, of course, already [have docker installed](https://www.docker.com/community-edition#/download).

See [here](https://github.com/synzen/Discord.RSS/wiki/MongoDB-vs-Databaseless) for the difference between MongoDB and Databaseless.

### `docker` (from [image](https://hub.docker.com/r/synzen/discord.rss/))

#### MongoDB

1. `docker pull synzen/discord.rss`
2. `docker run -d --expose 27017 --name discord-rss-mongodb -v ./data:/data/db mongo`
3. Set environment variable `DRSS_BOT_TOKEN` to your token
4. `docker run -d --name discord-rss --link discord-rss-mongodb:mongo synzen/discord.rss`

#### Databaseless

1. `docker pull synzen/discord.rss`
2. Set environment variable `DRSS_BOT_TOKEN` to your token
3. Set environment variable `DRSS_DATABASE_URI` to a folder path
4. `docker run -d --name discord-rss synzen/discord.rss`

### `docker` (locally)

#### MongoDB

1. Clone bot files
2. Set your `config.bot.token`
3. `docker run -d --expose 27017 --name discord-rss-mongodb -v ./data:/data/db mongo`
4. `docker run build --tag=discord-rss .`
5. `docker run -d --name discord-rss --link discord-rss-mongodb:mongo discord-rss`

#### Databaseless

1. Clone bot files
2. Set your `config.bot.token`
3. Set your `config.database.uri` to a folder path
4. `docker run build --tag=discord-rss .`
5. `docker run -d --name discord-rss --link discord-rss`


### `docker-compose` (locally)

#### MongoDB

1. Clone bot files
2. Set your `config.bot.token` in config.json
3. `docker-compose up --build -d`

***

### Commands

(This part is more for myself than anything) Add `sudo` before every command if necessary, or give yourself permission. 

|Function|`docker`|`docker-compose`|
|-|-|-|
|Build*|`docker build -t discord-rss .`|`docker-compose build`|
|Build* & Run\*\*||`docker-compose up --build -d`|
|Run\*\*|`docker run -d --name discord-rss --link discord-rss-mongodb:mongo discord-rss`|`docker-compose up -d`
|Follow Log|`docker logs discord-rss -f`|`docker-compose logs -f`|

\* Building is necessary if you've updated files

\*\* MongoDB must be running in the background