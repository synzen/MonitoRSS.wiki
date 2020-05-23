# THIS WIKI REFERS TO v5 (OUTDATED)

See the README for updated documentation concerning the latest versions

***

Subscriptions are basically mentions for users who want to be notified when a new article for a feed has arrived. They make the use of roles by mentioning roles or users. There are two types of subscriptions: Global and Filtered. 

## Global

Global mentions subscribed roles on every new article.  Global subscriptions are set as such in config, or set through the command rssmention:


```json
"sources": {
	"namehere": {
		"link": "http://somewebsite.com/rss/",
		"channel": "12345",
	    "message": "My Message here!",
	    "subscribers": [{
                "type": "role" ,
                "id": "<role id here>"
             }, { 
                "type": "user",
                "id": "<user id here>"
             }]
	}
}
```

## Filtered

Filtered mentions subscribed roles on custom-defined filters specific to that role. The same filter categories as feed filters are used. The same JSON structure is used as global subscriptions, except the `filters` object is added.

```json
"sources": {
	"namehere": {
		"link": "http://somewebsite.com/rss/",
		"channel": "12345",
	    "message": "My Message here!",
	    "subscribers": [{
                "type": "role" ,
                "id": "<role id here>",
                "filters": {
                    "title": ["title here", "another"]
                 }
             }, { 
                "type": "user",
                "id": "<user id here>",
                "filters": {
                    "author": ["author here", "more"]
                 }
             }]
	}
}
```

***

### Important Notes
***


For the role mentions to show up on messages, the placeholder `{subscriptions}` must be used.


**Roles that are subscribed must be able to be mentioned by everyone for those roles to be mentioned properly - this is handled in role settings. Alternatively, you may enable role toggling via rssoptions, but the bot must have Manage Roles permission for this.**

Regular users can add these roles to themselves with [these commands](https://github.com/synzen/Discord.RSS/wiki/Discord-Commands#user-commands).