I have defined "global subscriptions" as roles that get mentioned on *every* article sent from a feed. Global subscriptions are set as such in config, or set through the command `rssroles`:

```javascript
"sources": {
	"namehere": {
		"link": "http://somewebsite.com/rss/",
		"channel": "12345",
	    "message": "My Message here!",
	    "roleSubscriptions": ["ID1", "ID2"]
	}
}
```

`roleSubscriptions` must be an array, with the elements being the role ID. This is probably not possible to directly edit the individual roles seeing that there is no easy way to get the role IDs without a bot, thus using the command `rssroles` is best.

**Adding a global subscription to a role will remove all of its filtered subscriptions, if they exist.**