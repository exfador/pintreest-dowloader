![Pinterest · Telegram](https://raw.githubusercontent.com/exfador/exfador/fdb1a880080dd2e3558e6246f057c2256d9ee6ba/assets/cxh-pintreest-dowloader.png)

# Pinterest images in Telegram

Send a link to a Pinterest pin in the bot chat. The bot looks for photos on the linked page and returns the image in Telegram.

## First check

Use a pin you own or have permission to download. Open it in your browser and check that the page shows a photo. Send the pin link to the bot and compare the returned image with the original.

If the page opens but no image comes back, the [<kbd>link handler</kbd>](handlers.py) is the place to check how the page is read.

## Project layout

- [<kbd>bot.py</kbd>](bot.py) starts the Telegram bot.
- [<kbd>handlers.py</kbd>](handlers.py) handles incoming links and extracts image URLs.
- [<kbd>database.py</kbd>](database.py) connects to MySQL through aiomysql.

## Local configuration

The database settings in `config.json` include `DB_HOST` for the host, `DB_USER` for the account and `DB_NAME` for the database. Keep credentials private.

[<kbd>Telegram channel</kbd>](https://t.me/naumov_glav)
