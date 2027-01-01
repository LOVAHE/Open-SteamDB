# Open-SteamDB

**This is not the official SteamDB repository.**

A free API and public archive of Steam price history, player counts, review totals, and game updates.

After SteamDB was [acquired by Nexus Mods’ parent company](https://steamdb.info/blog/steamdb-nexus-mods/), I started this project to recreate its tracking system.

I want to keep these records public, so anyone can look them up for personal projects, research, or other non-commercial purposes.

You can use them in three ways:

- **[Website](https://steam.s-db.org/)**: look up a game in your browser.
- **[API](#api)**: request the records of one game. No key needed for light use.
- **[Files](#files)**: download the latest records from this repository, updated once a day.

## What you can find

This archive keeps records of:

- **Game details**: names in available languages, genres, features, release status, and links to Steam’s images and videos.
- **Player counts**: how many people are playing, along with recorded averages and peaks.
- **Reviews**: positive and negative review totals and how they change over time.
- **Prices**: regional prices, discounts, availability, and price history.
- **Game updates and Depots**: changes to Steam’s game information, builds, and download packages.

### Which games are here

Not every game on Steam is tracked. The tracker follows:

- new releases since October 2026, including Early Access and demos
- the 1,000 most played, best-selling, and most wishlisted games
- games sold in a bundle with them, if enough people play them
- games that visitors asked for

A game stays once it has been added. If one is missing, you can [request it](https://steam.s-db.org/request).

## API

```text
https://steam.s-db.org/v1/
```

By using the API you accept the [Terms of Service](https://steam.s-db.org/legal/tos).

Games are requested by AppID, the number in a game’s Steam store address. For example, the address of [Outer Wilds](https://store.steampowered.com/app/753640/Outer_Wilds/) is `https://store.steampowered.com/app/753640/Outer_Wilds/`, so its AppID is **753640**.

To get today’s player counts so far:

```sh
curl https://steam.s-db.org/v1/players/753640
```

```json
{
  "appid": 753640,
  "date": "2026-12-29",
  "average": 1492,
  "peak": 1983
}
```

### Requests

| Request | Returns |
|---|---|
| `/players/<appid>?date=` | Average and peak player count of that day |
| `/prices/<appid>?currency=USD&date=` | Price of a game or DLC at the end of that day, and any price changes during the day |
| `/prices/bundle/<bundleid>?currency=USD&date=` | Price of a bundle at the end of that day, and any price changes during the day |
| `/prices/sub/<packageid>?currency=USD&date=` | Price of an edition at the end of that day, and any price changes during the day |
| `/changes/<appid>?date=` | Changes to the game’s information on that day |
| `/apps/<appid>` | Current game details, review totals, and wishlist rank |
| `/apps/<appid>/appinfo` | Current Steam app information |
| `/depots/<appid>` | Current depots and builds |
| `/quota` | How many requests you have left |
| `/health` | Whether the service is up |

All dates are UTC and written as `YYYY-MM-DD`. A `date` stands for that one day, and leaving it out means today.

`/prices` always gives the price that applied at the end of the day, even if it last changed long before. `changes` lists the price changes on that day and is empty if there were none.

Player counts are recorded every 15 minutes from December 12, 2026. Earlier days have fewer records per game.

### Prices and currencies

Prices are in hundredths of the currency, also for currencies without decimals: `2499` in `USD` means $24.99, and `298000` in `JPY` means ¥2,980.

Leaving out `currency` means `USD`. These codes are available:

`AED`, `AUD`, `BRL`, `CAD`, `CHF`, `CLP`, `CNY`, `COP`, `CRC`, `EUR`, `GBP`, `HKD`, `IDR`, `ILS`, `INR`, `JPY`, `KRW`, `KWD`, `KZT`, `MXN`, `MYR`, `NOK`, `NZD`, `PEN`, `PHP`, `PLN`, `QAR`, `RUB`, `SAR`, `SGD`, `THB`, `TWD`, `UAH`, `USD`, `UYU`, `VND`, `ZAR`

Four more regions have their own prices in US dollars:

| Code | Region |
|---|---|
| `USD_CIS` | Commonwealth of Independent States |
| `USD_LATAM` | Latin America |
| `USD_MENA` | Middle East and North Africa |
| `USD_SASIA` | South Asia |

### Limits

Without a key, each IP address can make 500 requests per hour. You can ask for:

- player counts of any of the last 30 days
- prices as far back as the last 5 price changes of that game

Older records are in the [files](#files) and [Releases](https://github.com/LOVAHE/Open-SteamDB/releases).

| Status | Meaning |
|---|---|
| 400 | A parameter is invalid, for example a date in the future |
| 401 | The key is not valid |
| 404 | The game is not tracked (`not_found`) or has no records for that request (`no_data`), for example because they are older than the limits above |
| 429 | Too many requests; `retry_after` says how many seconds to wait |
| 503 | The server is busy (`busy`), or requests without a key are paused for the rest of the month (`anonymous_suspended`) |

### Getting a key

Requests without a key work for light use. If you need more, email support@s-db.org with:

- what you are building, with a link if there is one
- roughly how many requests per hour you expect

You will get a key by email, usually within a few days. Keys are personal: don’t share them or put them in public code. If a key is lost or leaked, ask for a new one and the old one will be turned off.

Send the key in the `X-API-Key` header.

## Files

This repository holds only the latest records, not the full archive. Each quarter is backed up separately in [Releases](https://github.com/LOVAHE/Open-SteamDB/releases). A file shows up here after its next change. Until then, it is in the latest release.

It has over a million files, so download the ones you need instead of cloning it.

### How to find a game

Every tracked game is listed in [`apps.csv`](apps.csv), with its AppID, English and Chinese names, release stage, whether it is free, and the folder that holds its records.

Each game’s records are in `data/<folder>/<AppID>/`, where `<folder>` is the remainder of the AppID divided by 256, written as two hexadecimal digits. For AppID 753640 that is `data/e8/753640/`. The `folder` column in `apps.csv` gives the full path, so you don’t have to work it out.

### How to read the files

Files ending in `.br` are JSON compressed with Brotli. Decompress them with any Brotli tool or library, for example:

```sh
curl -sL https://raw.githubusercontent.com/LOVAHE/Open-SteamDB/main/data/e8/753640/players.json.br | brotli -d
```

Files without `.br` are plain JSON.

| File | What it holds |
|---|---|
| `metadata.json` | Names, genres, features, release status, images |
| `appinfo.json` | Steam’s app information |
| `history/YYYY-MM.json` | Changes to the game’s information in that month |
| `players.json.br` | Latest player count, review totals, and daily and hourly summaries |
| `players/monthly.json.br` | Monthly average and peak player counts |
| `players/YYYY-MM-DD.json.br` | Every player count recorded on that day |
| `players/YYYY-MM.json.br` | The daily records of a finished month, merged into one file |
| `prices/<CURRENCY>.json.br` | Current price and price history for one region |
| `depots.json.br` | Depots and builds |

Prices and currency codes are the same as [in the API](#prices-and-currencies).

Prices of DLC, editions, and bundles are in `dlc/<folder>/<AppID>.json.br`, `editions/<folder>/<packageid>.json.br`, and `bundles/<folder>/<bundleid>.json.br`. Each file has the prices in all regions. `<folder>` is the remainder of that ID divided by 256, written as two hexadecimal digits. For bundle 22795 that is `bundles/0b/22795.json.br`.

### Monthly player archives

From the 8th of each month, the daily player files of the previous month are merged into one file per game, `players/YYYY-MM.json.br`, and the daily files are removed. The merged file has a `journals` list with one entry for each day.

## Updates

| Records | API and website |
|---|---|
| Player counts | Every 15 minutes |
| Game updates and builds | Every 15 minutes |
| New release discovery | Every 15 minutes |
| Regional prices | Daily |
| Review totals | Daily |
| Game details | Daily |

The files in this repository are updated once a day, at about 23:00 UTC. They include the player counts of every day up to the day before.

The daily price check starts at **10:05 Pacific Time**.

Price history and update records only get a new entry when something changes.

## Acknowledgments

- Thank you to [SteamDB](https://steamdb.info/) for years of service to the Steam community and for inspiring this project.
- **Special thanks to [GitHub](https://github.com/) for providing the infrastructure that makes this archive possible.**
- Very special thanks to [Steam Charts](https://steamcharts.com/) for its historical player data and for generously sharing it with the community.

## Use and limitations

This archive is intended for **non-commercial use**. The files in this repository are covered by the [Open-SteamDB Data License](LICENSE), and the API by the [Terms of Service](https://steam.s-db.org/legal/tos).

I can’t guarantee that every change will be captured or that every record will be complete or accurate. All information is provided for reference.

A missing record does not mean that nobody was playing, that a game was free, or that nothing changed.

This archive contains information about games, not game files.

Steam and its related trademarks belong to Valve. Game titles, artwork, and other third-party content belong to their respective owners. This project claims no ownership of that content.
