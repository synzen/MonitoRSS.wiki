# THIS WIKI REFERS TO v5 (OUTDATED)

Refer to https://docs.discordrss.xyz for updated documentation concerning v6

***

Commands may be added via your own code in ./settings/commands.js. It is a module export to the `message` listener for the client. No reboot is required while modifying commands.js, as all changes are live as soon as the bot can read them, delete its cache, and rerequire. There will be logs notifying when it has been updated, or when it has failed to update due to syntax errors or misc.

**You _must_ know what you're doing when modifying this.**