# THIS WIKI REFERS TO v5 (OUTDATED)

Refer to https://docs.discordrss.xyz for updated documentation concerning v6

***

To see the difference between MongoDB and databaseless, see [here](https://github.com/synzen/Discord.RSS/wiki/MongoDB-vs-Databaseless)

### MongoDB

1. Make a manual diff for the changes in the dev branch's version of config.json. See [here](https://github.com/synzen/Discord.RSS/wiki/Configuration) for config explanations.

2. Install [MongoDB](https://www.mongodb.com/download-center?jmp=nav#community) (only 64-bit OSs are officially supported, however there may be 32-bit workarounds). More detailed instructions are [here](https://docs.mongodb.com/manual/administration/install-community/).

3. Start the DB server in the background via `mongod` as a background service, or automatically on bootup (ubuntu/debian `sudo systemctl enable mongod.service`).

4. Run filesToMongo.js to convert all file-based sources in the sources dir to your MongoDB. If errors occur, change the variable at the top of the script to do a reset.

5. Overwrite files with dev branch files (careful with config.json).

6. `npm install` to install the additional requirement `mongoose`.


### Databaseless

1. Make a manual diff for the changes in the dev branch's version of config.json. See [here](https://github.com/synzen/Discord.RSS/wiki/Configuration) for config explanations.

2. Set config value `config.database.uri` to `"./sources"`

3. Overwrite files with dev branch files (careful with config.json).
