MongoDB is the database used to store guild profiles, guild profile backups, old articles (for comparisons to see what is old and new) and blacklists. 

Databaseless is when no database is used - allowing the bot to be deployed quicker with no database dependency, but at the expense of some features.

The differences are summarized below - otherwise, they are identical.

### MongoDB

Used by setting a [MongoDB URI](https://docs.mongodb.com/manual/reference/connection-string/) in `config.database.uri`.

   * Guild profiles stored in database
   * Blacklists supported
   * Articles missing during bot downtime are delivered upon next startup

### Databaseless

Used by setting a folder path in `config.database.uri`. Both relative and absolute paths are accepted.

   * Guild profiles stored as JSON files in the folder path specified in `config.database.uri`
   * Blacklists not supported
   * Articles missed during bot downtime are not delivered
   * Begins to destabilize once there are thousands of guild profile JSON files
