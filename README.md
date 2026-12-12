# Open-SteamDB

**This is not the official SteamDB repository.**

A public archive of Steam price history, player counts, review totals, and game updates.

After SteamDB was [acquired by Nexus Mods’ parent company](https://steamdb.info/blog/steamdb-nexus-mods/), I started this project to recreate its tracking system.

I want to keep these records public, so anyone can look them up for personal projects, research, or other non-commercial purposes.

## What you can find

This archive keeps records of:

- **Game details** — names in available languages, genres, features, release status, and links to Steam’s images and videos.
- **Player counts** — how many people are playing, along with recorded averages and peaks.
- **Reviews** — positive and negative review totals and how they change over time.
- **Prices** — regional prices, discounts, availability, and price history.
- **Game updates and Depots** — changes to Steam’s game information, builds, and download packages.

The tracker follows Demo releases, Early Access launches, and full releases. Each Steam AppID keeps its own history, including changes in release status.

## How to find a game

Every tracked game is listed in [`apps.csv`](apps.csv), with its AppID, English and Chinese names, release stage, whether it is free, and the folder that holds its records.

An AppID is the number in a game’s Steam store address. For example, [No Man’s Sky](https://store.steampowered.com/app/275850/No_Mans_Sky/) has this address:

```text
https://store.steampowered.com/app/275850/No_Mans_Sky/
```

Its AppID is **275850**.

Each game’s records are in `data/<folder>/<AppID>/`, where `<folder>` is the remainder of the AppID divided by 256, written as two hexadecimal digits. For AppID 753640 that is `data/e8/753640/`. The `folder` column in `apps.csv` gives the full path, so you don’t have to work it out.

## How to read the files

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
| `players.json.br` | Current player count, review totals, and daily and hourly summaries |
| `players/monthly.json.br` | Monthly average and peak player counts |
| `players/YYYY-MM-DD.json.br` | Every player count recorded on that day |
| `players/YYYY-MM.json.br` | The daily records of a finished month, merged into one file |
| `prices/<CURRENCY>.json.br` | Current price and price history for one region |
| `depots.json.br` | Depots and builds |

Prices are stored in hundredths of the currency: `2499` in `prices/USD.json.br` means $24.99.

### Monthly player archives

From the 8th of each month, the daily player files of the previous month (`players/YYYY-MM-DD.json.br`) are merged into one file per game (`players/YYYY-MM.json.br`), and the daily files are removed. The merged file has a `journals` list, and each entry is exactly what the daily file held. To read one day, open the daily file; if it is gone, open that month’s file and pick the entry whose `date` matches.

## API

Single-day records and current game information are also available from an API, so you don’t need to download whole files:

```text
https://steam.catjuly.dev/v1/
```

All dates are UTC and written as `YYYY-MM-DD`. Leaving out `date` means today.

| Request | Returns |
|---|---|
| `/players/<appid>?date=` | Player counts for one day, every 15 minutes |
| `/prices/<appid>?currency=USD&date=` | The price at the end of that day and any price changes during it |
| `/changes/<appid>?date=` | Changes to the game’s information on that day |
| `/apps/<appid>` | Current game details |
| `/apps/<appid>/appinfo` | Current Steam app information |
| `/depots/<appid>` | Current depots and builds |
| `/quota` | How many requests you have left |
| `/health` | Whether the service is up |

Examples:

```text
https://steam.catjuly.dev/v1/players/753640
https://steam.catjuly.dev/v1/players/753640?date=2026-12-10
https://steam.catjuly.dev/v1/prices/753640?currency=JPY&date=2026-11-20
```

```json
{
  "appid": 753640,
  "date": "2026-12-12",
  "interval_seconds": 900,
  "samples": [{ "at": "2026-12-12T12:03:32.000Z", "players": 926 }]
}
```

`players` is `null` when a count could not be read. In price responses, `source` is `steam` for prices recorded by this tracker and `itad` for prices imported from IsThereAnyDeal.

Player counts are recorded every 15 minutes from December 12, 2026. Earlier days have fewer records per game.

The API also has player counts for Steam’s 100 most played games, including games not listed in `apps.csv`. For those games, only player counts are available for now.

### Limits

| | Per hour | Per second |
|---|---|---|
| Without a key, per IP address | 500 | 2 |
| With a key | 7,200 | 20 |

Send a key in the `X-API-Key` header.

| Status | Meaning |
|---|---|
| 400 | A parameter is invalid, for example a date in the future |
| 401 | The key is not valid |
| 404 | The game is not tracked (`not_found`) or has no records for that request (`no_data`) |
| 429 | Too many requests; `retry_after` says how many seconds to wait |
| 503 | Requests without a key are paused for the rest of the month |

### Getting a key

Requests without a key work for light use. If you need more, email crafty.proms0b@icloud.com with:

- what you are building, with a link if there is one
- roughly how many requests per hour you expect

You will get a key by email, usually within a few days. Keys are personal: don’t share them or put them in public code. If a key is lost or leaked, ask for a new one and the old one will be turned off.

## Updates

| Records | Usual update schedule |
|---|---|
| Player counts in the API | Every 15 minutes |
| Player counts in this repository | Every few hours for each game |
| Review totals | Daily |
| Regional prices | Daily |
| Game details | Daily |
| Game updates and builds | Every 15 minutes |
| New release discovery | Every 15 minutes |

Daily price checks start at **10:05, 10:10, and 10:15 Pacific Time**.

New entries are added to price history only when the price, discount, or availability changes. Unchanged prices are not added again.

Update records are also saved when a change is found, rather than repeating the same information at every check.

## Where the history comes from

The tracker records current information directly from Steam.

Some games were already available before tracking began, so this archive does not have its own records of their earlier prices. Where available, those older Steam prices are imported from **IsThereAnyDeal**.

Imported prices are saved in the same price file as the tracker’s records, but in a separate list, so you can tell which source they came from.

Older player-count records may also come from **Steam Charts**. Their source is kept with the imported data.

## Acknowledgments

- Thank you to [SteamDB](https://steamdb.info/) for years of service to the Steam community and for inspiring this project.
- **Special thanks to [GitHub](https://github.com/) for providing the infrastructure that makes this archive possible.**
- Very special thanks to [IsThereAnyDeal](https://isthereanydeal.com/) for its historical price data and for generously sharing it with the community.
- Very special thanks to [Steam Charts](https://steamcharts.com/) for its historical player data and for generously sharing it with the community.

## Use and limitations

This archive is intended for **non-commercial use**.

I can’t guarantee that every change will be captured or that every record will be complete or accurate. All information is provided for reference.

A missing record does not mean that nobody was playing, that a game was free, or that nothing changed.

This archive contains information about games, not game files.

Steam and its related trademarks belong to Valve. Game titles, artwork, and other third-party content belong to their respective owners. This project claims no ownership of that content.
