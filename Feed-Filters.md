# THIS WIKI REFERS TO v5 (OUTDATED)

Refer to https://docs.discordrss.xyz for updated documentation concerning v6

***

Filters can be added to control what feeds get sent to Discord. There are four categories for which filters can be applied to: title, description, summary, author and tag (AKA categories, set by feed author). Each article's content of these categories can be found via `rsstest`.

Categories are things set by the feed author for each article, and not by you. Setting a filter to a category that does not exist/is not identified by `rsstest` will cause all articles of the feed to fail the filter.

By default, filters are:

* "OR" Filters - if at least one of your filters are found in the feed in their respective categories, it will pass
* case insensitive
* are matched in the article when they have spaces around them (like english words)

## Modifiers

Add modifiers in front of words to change their behavior.

`~` - Broad modifier where if the word is found *anywhere* in the property it will pass (including inside words). Use `\~` to escape the tilde.

`!` - NOT modifier to negate what it normally does, and is essentially a blacklist. This will take priority over everything. Like the broad search, you may escape it by `\!` to interpret it as a normal exclamation mark.

`!~` - The negation of the broad modifier.

## Examples

Example filter words and their respective example contents to be searched for the filters are found below. BLOCKED means the article won't be sent with that content for that filter.

#### Filter: `test`

"Testing here" - BLOCKED

"Protest" - BLOCKED

"Test Me" - PASSED

#### Filter: `~test`

"Testing here" - PASSED

"Protest" - PASSED

"Test Me" - PASSED


#### Filter: `!test`

"Testing here" - PASSED

"Protest" - PASSED

"Test Me" - BLOCKED

#### Filter: `!~test`

"Testing here" - BLOCKED

"Protest" - BLOCKED

"Test Me" - BLOCKED

#### Filter: `test` `another`

"Testing here" - BLOCKED

"Protest Another" - PASSED

"Test Me" - PASSED

#### Filters: `!test`, `~her`

"Her Message" - PASSED

"Her Test" - BLOCKED

"Test Her" - BLOCKED

"Test Me" - BLOCKED

## Testing

To test your filters, use `rsstest` again to see the "Filter Results" in the test details.