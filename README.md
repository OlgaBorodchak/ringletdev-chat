# ringletdev-chat

The server behind the live chat on [ringletdev.ca](https://ringletdev.ca). Visitors write in a chat widget on the site, and the messages arrive in my Telegram. When I reply to a message in Telegram, the answer goes straight back to that visitor's chat window.

## How it works

```
Visitor on ringletdev.ca  ⇄  Socket.IO  ⇄  this server  ⇄  Telegram bot  ⇄  me
```

1. The widget on the site connects to the server with Socket.IO.
2. A visitor's message is sent to my Telegram through the bot.
3. The server remembers which Telegram message belongs to which visitor.
4. When I reply to that message in Telegram, the server sends the answer back to the right visitor.

## Stack

- Node.js 24, Express 5
- [Socket.IO](https://socket.io/)
- [node-telegram-bot-api](https://github.com/yagop/node-telegram-bot-api)
- Hosted on [Render](https://render.com/)

## Protection against spam

- Only allowed origins can connect (CORS)
- Rate limit: 5 messages per 10 seconds, 50 per connection
- At most 5 connections from one IP
- Messages are trimmed to 500 characters, and oversized packets are dropped
- `/health` endpoint for uptime checks

## Run locally

Create a `.env` file:

```
BOT_TOKEN=your-telegram-bot-token
OWNER_ID=your-telegram-user-id
```

Then:

```bash
npm install
npm run dev       # restarts on file changes
```

`get-id.js` helps find your Telegram user ID, and `test-client.js` sends test messages without the website.
