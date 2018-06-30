***
**THIS PAGE IS OUTDATED.**
***


## Startup
Starting the bot for the first time (every time) will go through the initialization process. The database will be created if it doesn't already exist, either in the same directory as the main file for `sqlite3` or for `mysql` in its own directory. It will check for any changes in all of its guild profiles, and account for unseen feeds according to the configuration set in config.json. It will also clean the database, and remove any table entries that are not in any of the feeds' article list.

Once the initialization process has finished, the commands module will then be started as a child process and Discord commands can then be used.

## Feed Addition
A table will be created with the name `(randomNum)_(metaLink)`, and all the articles of that feed will be inserted into the table as "seen" since they are all old articles. The feed is also added into the guild's profile with `name`, `channel`, and `link`.

## Feed Grabbing
On each cycle, it will request the feed, look at *every* article link in the feed, cross reference the feed's table in the database and see if the article exists in the feed's table. 

It first checks the article's `pubdate` exists and is newer than what is defined in `config.feedSettings.cycleMaxAge` in days. If it is, then it will check the article's unique identifier which may be different for each feed depending on what properties are available but is usually the `guid`. If it has never seen the article, it will do a second check with the article's title if `config.feedSettings.checkTitles` is `true` or if it is individually enabled for a feed. If finally it passes all checks to determine it to be new, it will send to Discord. 

If the pubdate does not exist, it will not be sent. Turn off date checks via rssoptions - then it proceed as described above as a new article.

## Feed Removal
The feed's table entry will be deleted, and its source will be removed from its guild profile.

## Restarting
The bot will cross reference all the articles from the feed link with the stored links in the database, and account for new feeds:

If `sendOldMessages` in config is set to `true`, the new articles will be sent to Discord with respect to its `maxAge` or `defaultMaxAge` in config, then added into the feed's table.

If `sendOldMessages` is set to false, the new articles will just be added into the feed's table.