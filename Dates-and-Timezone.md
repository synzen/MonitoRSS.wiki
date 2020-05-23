# THIS WIKI REFERS TO v5 (OUTDATED)

See the README for updated documentation concerning the latest versions

***

For each guild profile a property "timezone" can be set, as is shown below in the config. It can be added through the `rssdate` command. **It must be a valid timezone from https://en.wikipedia.org/wiki/List_of_tz_database_time_zones under the TZ column.** Invalid timezones will not resolve and will default back to the timezone set in config.json, or if it is not defined there then it will be UTC.

```javascript
"sources": {
	"name": {
            "link": "http://somewebsite.com/rss/",
            "channel": "12345",
	    "message": "{date}\nMy Message here!"
	    "timezone": "UTC"
	}
}
```

It will change the timezone of the `{date}` for that guild. Other customizations for dates include formatting and language.

These customizations are only usable if the `{date}` tag is used in any customizations (I often found that people would use this while not having *any* customizations despite clearly saying that it's useless in that case). If it does not find the tag anywhere, it will not allow the adjustment.