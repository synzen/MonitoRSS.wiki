# THIS WIKI REFERS TO v5 (OUTDATED)

See the README for updated documentation concerning the latest versions

***

MongoDB is the database used to store guild profiles, guild profile backups, old articles (for comparisons to see what is old and new) and blacklists. 

Databaseless is when no database is used - allowing the bot to be deployed quicker with no database dependency, but at the expense of some features.

## The Differences

The differences are summarized below - otherwise, they are identical.

### MongoDB

Used by setting a [MongoDB URI](https://docs.mongodb.com/manual/reference/connection-string/) in [`config.database.uri`](https://github.com/synzen/Discord.RSS/wiki/Configuration), or if you're using Docker, the env variable `DRSS_DATABASE_URI`.

   * Guild profiles stored in database
   * Blacklists supported and stored in database
   * Articles missing during bot downtime are delivered upon next startup

### Databaseless

Used by setting a folder path in [`config.database.uri`](https://github.com/synzen/Discord.RSS/wiki/Configuration), or if you're using Docker, the env variable `DRSS_DATABASE_URI`. Both relative and absolute paths are accepted. For example, `"./profiles"` or `"/data/drss/profiles"`.

   * Guild profiles stored as JSON files in the folder path specified in the database uri
   * Blacklists not supported
   * Articles missed during bot downtime are not delivered
   * Begins to destabilize once there are thousands of guild profile JSON files
   * The following configs have no effect:
      * `config.database.connection`
      * `config.database.clean`
      * `config.database.articlesExpire`
      * `config.database.guildBackupsExpire`
      * `config.feeds.sendOldMessages`
      * `config.feeds.defaultMaxAge`
      * `config.feeds.cycleMaxAge`

**Note that memory use will increase while more and more articles are sent since they are stored in memory for reference to decide whether future articles are new or old.**

## What should I use?

MongoDB as originally intended. However, because MongoDB only officially supports 64-bit OS, databaseless may be your only choice if your system is not 64-bit.