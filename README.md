![](assets/logo.png)

<div align="center">

<img alt="Logo" src=".github/assets/logo.png" width="200">

[![GitHub issues](https://img.shields.io/github/issues/Tricked-dev/lowestbins)](https://github.com/Tricked-dev/lowestbins/issues) [![GitHub forks](https://img.shields.io/github/forks/Tricked-dev/lowestbins)](https://github.com/Tricked-dev/lowestbins/network)
[![GitHub stars](https://img.shields.io/github/stars/Tricked-dev/lowestbins)](https://github.com/Tricked-dev/lowestbins/stargazers)
[![GitHub license](https://img.shields.io/github/license/Tricked-dev/lowestbins)](https://github.com/Tricked-dev/lowestbins/blob/master/LICENSE)
![Website](https://img.shields.io/website?url=https%3A%2F%2Flb.tricked.dev%2F)
[![Discord](https://img.shields.io/discord/748956745409232945)](https://discord.gg/mY8zTARu4g)
[![GitHub Sponsors](https://img.shields.io/github/sponsors/tricked-dev)](https://github.com/sponsors/Tricked-dev)

[![forthebadge](https://forthebadge.com/images/badges/ctrl-c-ctrl-v.svg)](https://forthebadge.com)
[![forthebadge](https://forthebadge.com/images/badges/made-with-rust.svg)](https://forthebadge.com)

# Lowestbins-rs

</div>

A fast and effecient lowestbins implementation this uses parrallel requests to fetch all lowestbins in less than **2.5 SECONDS** and uses the hyper server allowing for practically unlimited requests per second while only using 50mb of ram!
Lowestbins-rs is used by [Skytils](https://github.com/Skytils/SkytilsMod) for the lowestbins feature.

## Hosted Instance

- [lb.tricked.dev/](https://lb.tricked.dev/)
- [lb.noamm.org/](https://lb.noamm.org/)

If you are using this in a project please credit me!

## Using in your code

### Javascript

**node:**

```js
const fetch = require("undici"); // node-fetch also works
let json = await fetch("https://lb.tricked.dev/lowestbins").then((res) =>
  res.json()
);

console.log(json["ENCHANTMENT_ULTIMATE_SWARM_2"]);
```

**web/deno:**

```js
let json = await fetch("https://lb.tricked.dev/lowestbins").then((res) =>
  res.json()
);
console.log(json["ENCHANTMENT_ULTIMATE_SWARM_2"]);
```

### Python

```py
import requests
json = requests.get("https://lb.tricked.dev/lowestbins").json()
print(json["ENCHANTMENT_ULTIMATE_SWARM_2"])
```

### Api endpoints

#### `/lowestbins` | `/lowestbins.json`

> Returns a JSON object with lowest bins and bazaar prices. Supports `?type` and `?price` filters.

#### `/averages/{1-7}day`

> Returns the historical price average for the specified number of days (e.g., `/averages/7day`). Requires `ENABLE_HISTORY=1`.

> **Note on Compression:** All endpoints support robust Gzip compression to save bandwidth. Just append `.gz` to the path (e.g., `/lowestbins.json.gz`, `/averages/1day.json.gz`).

> **Query Parameters:**
> Most data endpoints support the following filters:
> - `?type=all|auction|bazaar` (Default: `all`) - Filters items by their market source.
> - `?price=historical|available` (Default: `historical`) - Filters auction items by their state (`available` means currently active on the Auction House).

#### Special handling

Some items are normalized into custom keys in `/lowestbins`.

- Pets: `PET-AMMONITE-LEGENDARY`, `PET-AMMONITE-LEGENDARY-100`
- Potions: `POTION-HASTE-4-ENHANCED`
- Runes: `RUNE-BITE-1`
- New Year Cake: `NEW_YEAR_CAKE`, `NEW_YEAR_CAKE-1`
- Perfect stats variants: `BOUNCY_BOOTS-PERFECT`

Regular items still use normal ids, for example: `HYPERION`.

#### `/lowestbins.txt`

> Returns a text file with all lowestbins easier to parse and smaller in size

#### `/auction/{item}` | `lowestbin/{item}`

> Returns the price of a item as number this endpoint can be used to get more up to date prices due to it not being cached as often

#### `/metrics`

> Returns prometheus metrics of the prices

#### `/`

> Returns basic data about the api and update time

## Usage

### Docker

```bash
docker run  --name lowestbins -p 8080:8080 -e HOST=0.0.0.0 -e UPDATE_SECONDS=120 -d ghcr.io/tricked-dev/lowestbins:latest
```

## Building

- If you're on Linux, you can go to releases and download the binary
- Windows/MacOS: you need to install cargo and run `cargo build --release` and the exe/binary should be in the `./target/release/lowestbins`.

## Config Options

Env variables

```env
PORT # The port to run the server on
HOST # The host to run the server on
SAVE_TO_DISK # set to 0 to not save the auctions to disk
OVERWRITES # Overwrite values format: `BLESSED_BAIT:200,ROCK_CANDY:6000,NON_EXISTENT_ITEM:200`
UPDATE_SECONDS # The amount of seconds to wait before updating the lowestbins
WEBHOOK_URL # The webhook url used for reporting the requests (discord/discord compatible)
RUST_LOG # The log level lowestbins=debug recommended
ENABLE_HISTORY # set to 1 to enable historical price tracking (default: 0)
ENABLE_COMPRESSION # set to 1 to request gzip/brotli compressed responses from the hypixel api (default: 0)
```

## Features

- NBT parsing
- Fetching auctions and returning the lowest bin
- hyper server
- skytils compatible
- metrics endpoint `/metrics`
- rust
- price history
- granular filtering (`?type` & `?price`)
- gzip compression

## Todo

- use quiche for faster requests
- use cargo pgo to optimize binaries

> Licensed under the [Apache 2](./LICENSE) License
