# From an RSS feed to Telegram post

- Fetches the RSS feed from [nyaa.si RSS](https://nyaa.si/?page=rss) by [getItems](https://github.com/flacial/nyaasi-bot-tg/blob/0dfdafd7530f039b9715c08cb8b3ea62808db0c7/src/utils/feed.utils.ts#L19) method
- [Validate the feed](https://github.com/flacial/nyaasi-bot-tg/blob/0dfdafd7530f039b9715c08cb8b3ea62808db0c7/src/utils/validate.utils.ts#L5) by checking:
	- If the latest stored hash is similar to the latest RSS item hash
	- If the latest stored hash exists in the RSS items list
	- If the latest RSS item category is included in the [allowed categories](https://github.com/flacial/nyaasi-bot-tg/blob/cfa2a0e527aa7f4f421b582eaa5379959009b951/src/@types/data.type.ts#L26) 
		- If not, don't send the release
	- If the latest stored item isn't in the RSS items list OR there are many new RSS items
		- If so, return the RSS feed items lists, else return the first feed item only
- [Store the new feed item/items](https://github.com/flacial/nyaasi-bot-tg/blob/0dfdafd7530f039b9715c08cb8b3ea62808db0c7/src/utils/store.utils.ts#L7) in the database, as the hash is used to identify if a release in nyaasi is new or old
- [Send the release to Telegram channel](https://github.com/flacial/nyaasi-bot-tg/blob/0dfdafd7530f039b9715c08cb8b3ea62808db0c7/src/utils/send.utils.ts#L16)
	This step uses the feed items and stored item index from the validation step to either send multiple posts or a single post.
	If the stored feed item index is less than zero and `x` or feed item/items variable is an array, then [send multiple releases](https://github.com/flacial/nyaasi-bot-tg/blob/0dfdafd7530f039b9715c08cb8b3ea62808db0c7/src/utils/send.utils.ts#L4). 
	If the stored feed item index is less than zero and `x` or feed item/items variable is a single item (not an array), [send a single release](https://github.com/flacial/nyaasi-bot-tg/blob/0dfdafd7530f039b9715c08cb8b3ea62808db0c7/src/utils/sendPhoto.util.ts#L6)
