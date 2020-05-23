# THIS WIKI REFERS TO v5 (OUTDATED)

See the README for updated documentation concerning the latest versions

***

Webhooks are basically custom bots anyone can create within 10 seconds with a custom avatar and username that the bot can redirect feed articles to so the bot won't be directly be sending messages! An example of what it can do:

![Webhook Example](https://cdn.discordapp.com/attachments/267436614110806024/529472223027658763/unknown.png)

Note that webhooks can only operate in the channel they are authorized to. Each webhook is specific to a particular feed. To first add a webhook:
1. Go to the feed's Discord channel, and Edit Channel
2. Click Webhooks
3. Create a new one.

Then to integrate this webhook with the bot, use the command `rsswebhook` in the same channel. 

Parameters can be added to `rsswebhook` as `--username="my custom name"` and/or `--avatar="my avatar URL"` to change the username/avatar of the webhook for that particular feed.

***

Note that if you change the name or avatar of the webhook, the bot will not see the changes unless you use `rsswebhook` and overwrite the old one in memory, or restart the bot.

