# Pinterest photo downloader for Telegram

Send a link to a Pinterest pin in the bot chat to get the image. The bot looks for photos on the linked page. Only use it with content you have permission to download.

## Project layout

- [bot.py](bot.py) starts the Telegram bot.
- [handlers.py](handlers.py) handles incoming links and extracts image URLs.
- [database.py](database.py) connects to MySQL through aiomysql.

## Local configuration

The database settings in `config.json` include `DB_HOST` for the host, `DB_USER` for the account and `DB_NAME` for the database. Keep credentials private.

[Telegram channel](https://t.me/naumov_glav)
