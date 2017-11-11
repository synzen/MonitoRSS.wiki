Webhooks are basically custom bots anyone can create within 10 seconds with a custom avatar and username that the bot can redirect feed articles to so the bot won't be directly be sending messages! An example of what it can do:

![Webhook Example](https://cdn.discordapp.com/attachments/282014867420872704/362047441626726411/unknown.png)

Note that webhooks can only operate in the channel they are authorized to. Each webhook is specific to a particular feed. To integrate a webhook, use the command `usewebhook`. Note that if you change the name or avatar of the webhook, the bot will not see the changes unless you use `usewebhook` and overwrite the old one in memory, or restart the bot.

Parameters can be added to `usewebhook` as `--username="my custom name"` and/or `--avatar="my avatar URL"` to change the username/avatar of the webhook for that particular feed.