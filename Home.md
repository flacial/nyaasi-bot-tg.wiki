# Introduction
My friends and I always use nyaa.si to get the latest animes releases. Opening nyaa.si every while and then to look for the latest releases is hard and consumes a lot of energy (yes, we're lazy). The bot sends releases every 5 minutes on our [telegram channel](https://t.me/anime_nyaasi_releases) with the release's name, data, quality, episode, and category.

# Architecture & Research

The diagram below shows the general flow of the bot:

- cron-job sends a request to Heroku every 5 minutes
- Heroku get a response and run the bot
- Bot fetch nyassi RSS
- The feed gets formatted
- Update the hashes table
- Send to telegram

![[nyaasi-bot.drawio.png]]

## Relevant documentation

### Endpoints 

- Anime poster: https://kitsu.docs.apiary.io/ by the [npm package](https://www.npmjs.com/package/kitsu)
- [Nyaasi bot RSS](https://nyaa.si/?page=rss)

# Action Items

This step lists out what needs to be done:

- Send a request to the Heroku app every 5 minutes
- Fetch nyaasi RSS
- Get the anime poster
- Send to Telegram channel

## Send a request to Heroku app

For this, we'll be using [cron-job](https://cron-job.org/en/) to send a request every 5 minutes.

- Call the endpoint https://heroku.app/bot with a secret auth token

## Fetch nyaasi RSS

Use the [RSS-parser](https://www.npmjs.com/package/rss-parser) package to send a reequest and parse it. 

Example code:

```ts
parser.parseURL('https://nyaa.si/?page=rss').then(feed => feed.items)
// items[]
```

## Get the anime poster

Send a fetch request to [kitsu API](https://kitsu.docs.apiary.io/) through their [npm package](https://www.npmjs.com/package/kitsu).

Example code:

```ts
const api = new Kitsu()

api.fetch('anime', { params: { filter: { text: 'shadows house' } } }).then(anime => anime.titles.en)
// Shadows house
```

## Send to the telegram channel

Initiate a bot instance with [Telegram bot API package](https://www.npmjs.com/package/node-telegram-bot-api) and use `bot.sendImage(<chatId>, <imageStream>, { caption: <content> })` to send an image with a caption.

Example code: 

```ts
import TelegramBot from 'node-telegram-bot-api'

const bot = new TelegramBot(<botToken>)

bot.sendImage('-100214213', imageStream, { caption: 'Shadows house - Episdoe 20' })
// Promise unknown
```


### References
- Anime poster from https://kitsu.docs.apiary.io/ by the [npm package](https://www.npmjs.com/package/kitsu)
- [Nyaasi bot RSS](https://nyaa.si/?page=rss)
- [Telegram bot API](https://www.npmjs.com/package/node-telegram-bot-api)